# Future Scope & Roadmap

## 1. Immediate Improvements (High Priority)

### 1.1 Move Hardcoded Values to Environment Variables

Currently hardcoded in source:
```js
// user_backend.service.js
const USER_BACKEND_BASE = "https://userbackend.mediatechtemple.com";

// server.js (main backend)
const INTERNAL_SECRET = 'dev-secret-change-me';

// worker/index.js
const apiBase = job.data.apiBaseUrl || 'https://staging.quotationmanage.com';
```

**Action:** Move all to `.env`:
```
USER_BACKEND_BASE=https://userbackend.mediatechtemple.com
INTERNAL_SECRET=<generate-strong-secret>
DEFAULT_API_BASE_URL=https://staging.quotationmanage.com
```

### 1.2 Replace In-Process Cache with Redis Cache

The current `node-cache` (vehicle) and `Map` (user) caches are **instance-local**. Multi-instance deployments (PM2 cluster mode, Docker replicas) will have cache inconsistency.

**Planned:** Replace with `ioredis`-backed cache (already have Redis configured):
```js
// Instead of: vehicleCache.set(key, data)
// Use:        await redis.setex(key, TTL_SECONDS, JSON.stringify(data))
```

**Benefit:** Shared cache across all Main Backend instances; cache bust works globally.

### 1.3 Input Validation via Zod

Zod is already a dependency but usage is limited. Expand Zod schemas to all controller entry points:

```js
// Example: Quotation creation
const CreateQuotationSchema = z.object({
    model_id: z.number().int().positive(),
    type: z.enum(['Cash', 'Finance']),
    customer_name: z.string().min(2).max(100),
    // ...
});
// In controller:
const parsed = CreateQuotationSchema.safeParse(req.body);
if (!parsed.success) return res.status(400).json({ errors: parsed.error.errors });
```

**Benefit:** Eliminates entire class of runtime errors from malformed payloads; provides type-safe controller bodies.

### 1.4 JWT Refresh Token in Main Backend

Currently, JWT refresh is handled only in the User Backend. A user whose token expires while performing operations in the Main Backend receives a 401 with no recourse until they re-authenticate via the User Backend.

**Planned:** Token refresh proxy endpoint in Main Backend that forwards to User Backend.

---

## 2. Medium-Term Improvements

### 2.1 Database Migration Runner

Replace `sequelize.sync({ alter: true })` with a formal migration tool:
- **Option A:** `sequelize-cli` migrations — one migration file per schema change
- **Option B:** `db-migrate` — language-agnostic migration runner
- **Option C:** Keep Knex (already a dependency) — use `knex.migrate`

**Benefit:** Deterministic, reversible, auditable schema changes. `alter: true` is not safe for production at scale.

### 2.2 Redis-Based Socket.IO Adapter

The current Socket.IO setup works for single-server deployments. When scaling to multiple Main Backend instances:

```js
// Already have @socket.io/redis-adapter in dependencies
const { createAdapter } = require('@socket.io/redis-adapter');
io.adapter(createAdapter(pubClient, subClient));
```

**Benefit:** WebSocket events (import progress) broadcast across all instances — clients connected to any instance receive updates.

### 2.3 API Rate Limiting

Neither service currently implements rate limiting. High-frequency endpoints (OTP, import start, vehicle search) should be protected:

```js
const rateLimit = require('express-rate-limit');
app.use('/api/import/start', rateLimit({
    windowMs: 60 * 1000,   // 1 minute
    max: 5,                 // 5 import starts per minute per IP
    message: { error: 'Too many import requests' }
}));
```

### 2.4 Dedicated Test Suite

Tests directory exists (`backend/tests/`) but coverage is minimal. Priority test coverage:
- Import controller: presigned URL generation, job enqueue, worker detection
- Vehicle upsert: duplicate handling via composite index
- User backend proxy: field mapping, cache behavior
- Auth middleware: JWT validation, missing token, expired token

**Tool recommendation:** `jest` + `supertest` for integration tests; `nock` for mocking external HTTP calls (User Backend, S3).

### 2.5 Structured Error Codes

Replace free-text error messages with machine-readable error codes:

```js
// Current:
{ error: "No active import workers detected." }

// Proposed:
{ error: "WORKER_OFFLINE", message: "No active import workers detected.", code: 5003 }
```

**Benefit:** Frontend can map error codes to localized UI messages; easier to write automated tests against error conditions.

---

## 3. Long-Term / Scalability Roadmap

### 3.1 Containerization (Docker)

Each service should be containerized:
```
Docker Compose (development):
  services:
    main-backend: node backend/src/server.js
    user-backend: node userbackend/app.js
    csv-worker: node backend/worker/index.js
    mysql: mysql:8
    redis: redis:7-alpine
```

**Benefit:** Consistent environments across development, staging, production; eliminates "works on WSL, fails in prod" class of bugs.

### 3.2 API Gateway

As the number of services grows, an API gateway layer (e.g., **Kong** or **Nginx** with configuration) should be introduced:
- Single public entry point for frontend
- JWT validation at the gateway (removes need for validation in each service)
- Rate limiting, request logging, and auth at the edge
- Traffic routing based on path: `/user/*` → User Backend, everything else → Main Backend

### 3.3 Horizontal Worker Scaling

The current BullMQ worker runs with `concurrency: 4`. Scale strategies:
1. **Vertical:** Increase `concurrency` per process (CPU-bound by row processing)
2. **Horizontal:** Run `N` worker processes — each connects to the same Redis queue; BullMQ distributes jobs automatically
3. **Auto-scaling:** Monitor Redis queue depth; spawn additional worker processes when queue backlog exceeds threshold

### 3.4 Dedicated Import Database

For very large catalogs, import write operations (upsert of 10,000+ vehicles) can saturate the MySQL connection pool and starve read queries (quotation creation, vehicle search).

**Long-term option:** Staging database (write-heavy import operations) → validated data promoted to production database via controlled sync.

### 3.5 GraphQL Gateway for the Frontend

The current REST API requires multiple round-trips for complex quotation views (one request for quotation, another for vehicle details, another for user info, another for insurance options). A **GraphQL layer** could consolidate these:

```graphql
query GetQuotationContext($quotationId: ID!) {
  quotation(id: $quotationId) {
    id
    type
    vehicle { model variant_name ex_showroom_price }
    creator { name mobile_no }
    accessories { name price }
    insurance { company amount }
  }
}
```

### 3.6 Event-Driven Sync (Webhooks / Message Bus)

Currently, Main Backend → User Backend communication is synchronous HTTP. For operations like user sync, this creates:
- Latency added to every user-touching API call
- Failure in User Backend causes failure in Main Backend operation

**Long-term pattern:** Publish domain events to a message bus (Redis Streams or Kafka); User Backend consumes events asynchronously:

```
Main Backend: user.updated event → Redis Stream
User Backend: consume event → update own model
```

This decouples the services further and provides event sourcing capabilities.

---

## 4. Extensibility Points

The current architecture has natural extension points for new features:

| Extension Point | Where to Add | Pattern |
|---|---|---|
| New data domain (e.g., `loans`) | `src/modules/loans/` | `loans.model.js` + `loans.controller.js` + `loans.routes.js` |
| New import data section | `worker/processor/unifiedProcessor.js` | Add section detector + batch processor |
| New notification channel | `src/modules/notification/` | New controller method; reuse `Notification` model |
| New user service type | `userbackend/api_modules/servicesManagement/` | Add service entry to `services` table |
| New admin report | `src/modules/admin/` | Controller + route; use Knex for complex aggregations |
| New integration | `src/modules/integration/routes/` | Add integration-specific route handler |
| New background job | `worker/processor/` | New processor function; register in `unifiedProcessor` or as standalone BullMQ queue |
