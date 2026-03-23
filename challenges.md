# Challenges & Solutions

## 1. Challenge: BullMQ Worker Not Detected (503 on Import Start)

### Problem
After implementing the BullMQ queue, the import start endpoint returned:
```json
{
  "error": "Workflow Error: No active import workers detected.",
  "check": "worker"
}
```
This occurred even when the worker process appeared to be running.

### Root Cause
The worker was being started in a **different environment** (e.g., Windows PowerShell) while the backend was running **inside WSL**. BullMQ workers register with Redis using the Redis instance accessible in their environment. A worker in PowerShell connects to `127.0.0.1:6379` in the Windows network stack, while the backend in WSL uses its own `127.0.0.1`. They connect to **different Redis instances** even if both appear to work independently.

Additionally, `csvQueue.getWorkers()` only returns workers registered in the **same Redis node namespace** — so the backend legitimately saw zero workers.

### Solution
1. Worker must be started **inside the same WSL instance** as the backend
2. Both processes must use the **same Redis connection string**
3. Added explicit detection message noting the WSL issue:
   ```js
   details: 'The background worker process is likely offline. If you are using WSL, ensure the worker is running INSIDE the same WSL instance as the backend.'
   ```
4. Added a dedicated `/api/import/health` endpoint for pre-flight infrastructure checks

### Lesson
When adopting Redis-based queuing in development on Windows + WSL, environment boundaries must be treated as network boundaries.

---

## 2. Challenge: Sequelize Association Order & Circular Dependencies

### Problem
Placing model associations in individual module files caused circular `require()` errors. E.g., `User.hasMany(Vehicle)` in `user.model.js` would require `vehicle.model.js`, which required its own associations, which required `user.model.js` again.

### Solution
Moved **all associations** to a single central file — `src/modules/index.js`. This file:
1. Imports all models first (each model file has no associations)
2. Defines all associations after all models are loaded
3. Exports all models as named exports

```js
// index.js
const User = require('./user/user.model');        // no associations
const Vehicle = require('./vehicle/vehicle.model'); // no associations
// ...all models loaded...

// Now define associations safely
User.hasMany(Vehicle, { foreignKey: 'dealer_id', as: 'vehicles' });
// ...
module.exports = { User, Vehicle, ... };
```

This pattern is the Sequelize-recommended approach for large applications.

---

## 3. Challenge: CSV Auto-Detection Without Job Types

### Problem
Initial import design required the frontend to specify a `job_type` field telling the worker which tables to populate (e.g., `vehicles`, `accessories`, `insurance`). This was fragile — the frontend needed to know the internal data model.

### Solution
The `unifiedProcessor.js` was redesigned to **auto-detect data sections** from the CSV headers. The CSV format uses section headers (e.g., `[VEHICLE]`, `[ACCESSORIES]`, `[VAS]`) to separate data blocks within a single file. The processor:
1. Parses the full CSV in one streaming pass
2. Identifies section markers from column header rows
3. Routes each block to the appropriate table processor
4. Returns aggregated `{ inserted, updated, failed, errors }`

This eliminated the `job_type` parameter entirely — the backend comment in `import.controller.js` reflects this:

```js
// The worker auto-detects all data sections from the CSV headers —
// no job_type needed from the frontend.
```

---

## 4. Challenge: S3 Multipart Upload CORS Restrictions

### Problem
The frontend couldn't directly PUT file chunks to the S3/DigitalOcean Spaces endpoint due to CORS restrictions on the storage bucket.

### Solution
Added **proxy endpoints** on the backend:

```
POST /api/import/proxy-upload     → Receives chunk from browser → PUTs to S3
POST /api/import/proxy-complete   → Browser calls backend → backend calls S3 complete
```

The backend has no CORS restrictions on requests it makes to S3 (server-to-server), so the proxy approach works without any S3 CORS configuration changes.

For clients that can make direct requests (e.g., configured S3 CORS), the presigned URL direct PUT path is also supported.

---

## 5. Challenge: Vehicle Cache Staleness After Import

### Problem
After a successful CSV import updated vehicle data, the in-memory `node-cache` still served the old vehicle list for that dealer. Frontend users saw stale prices and availability.

### Solution
A two-step cache invalidation system:

1. Worker calls `DELETE /api/internal/cache/:dealerId` after successful import
2. The endpoint deletes both the summary cache key and all per-vehicle detail cache keys:
   ```js
   cache.del(`v2:searchDealerModel:${dealerId}`);
   const detailKeys = allKeys.filter(k => k.startsWith(`v3:details:${dealerId}:`));
   if (detailKeys.length > 0) cache.del(detailKeys);
   ```

The internal endpoint is protected by `X-Internal-Secret` header to prevent unauthorized cache busting.

---

## 6. Challenge: User Data Synchronization Across Services

### Problem
When a user is updated in the Main Backend (e.g., by a dealer admin), the User Backend needs to reflect those changes. But the field names differ between the two data models:

- Main Backend: `mobile_no`, `pin_code`
- User Backend: `mobile`, `pincode`

Additionally, some fields should **not** synchronize:
- `status` — managed independently by each service
- `profile_image` — synced only on initial create, not on updates

### Solution
The `user_backend.service.js` implements explicit field mapping:

```js
// updateExternalUser: Transforms Main Backend fields → User Backend fields
const mappedData = {
    mobile: data.mobile_no,     // renamed
    pincode: data.pin_code,     // renamed
    // status intentionally excluded
    // profile_image excluded on update
};
```

Field exclusion rules are documented in the service layer and enforced in the relevant controllers (`updateUser`, `updateDealer`).

---

## 7. Key Technical Decisions

### 7.1 Why BullMQ over `bull`?

BullMQ is the successor to `bull`, written in TypeScript with:
- Better Lua scripting for atomic queue operations
- Built-in `getWorkers()` API for worker introspection (used in health check)
- Native flow support for job dependencies
- Active maintenance and first-class `ioredis` support

### 7.2 Why Two Databases (vs Shared Schema)?

Both services can point to the same MySQL instance with **different connection pools**. The User Backend's Sequelize instance is a separate connection pool configured in `userbackend/config/dataSource-db.js`. This provides:
- Independent connection pool tuning
- Ability to migrate to separate databases in the future without code changes
- Reduced contention on heavy-write operations (imports) from impacting user login queries

### 7.3 Why `node-cache` (In-Process) over Redis Cache?

For the vehicle search cache, `node-cache` was chosen over Redis caching because:
- Zero network round-trip (in-process Map lookup)
- Vehicle data changes infrequently (only on import)
- Cache busting is handled explicitly via the internal endpoint
- No Redis dependency for read operations (reduces Redis load from write queue)

**Trade-off acknowledged:** Multi-instance deployments require Redis-backed cache.

### 7.4 Why Knex for Import, Sequelize for Everything Else?

Sequelize ORM adds overhead per row: model instantiation, hook execution, datatype coercion. For bulk import of 1000–100,000 rows, this is significant. Knex generates bare `INSERT ... ON DUPLICATE KEY UPDATE` SQL, which is orders of magnitude faster in batch scenarios.

Using Knex only for the import path keeps the optimization targeted — all other CRUD operations retain the Sequelize model API benefits (type safety, eager loading, instances).

### 7.5 Why `constraints: false` on Most Associations?

```js
User.hasMany(Vehicle, { foreignKey: 'dealer_id', as: 'vehicles', constraints: false });
```

`constraints: false` tells Sequelize **not to create foreign key constraints** at the database level. This is intentional because:
- The `alter: true` sync can fail or misbehave with complex FK chains
- The application enforces referential integrity at the controller layer
- Allows more flexible deletion without cascade issues
- Enables cross-shard or cross-service references in the future

**Trade-off:** Loss of DB-level referential integrity — orphaned records are possible if controller logic has bugs.
