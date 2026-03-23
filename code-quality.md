# Code Quality & Consistency

## 1. Module Structure Standardization

### Legacy: Inconsistent File Organization

In the legacy backend, each of the 26 API folders had a completely different internal structure:

```
API/Member/             → memberRoute.js (routes + controller + model in one file)
API/Quotation/          → QuotationController.js, QuotationModel.js, QuotationRoute.js
API/Model/              → ModelRoute.js, ModelController.js + Inputs/ subfolder
API/Payment/            → paymentController.js (mounted at /), subscription.js, oneTimePayment.js
API/Heirarchy/          → association.js + roleManageRoute.js (associations in route file!)
```

### New: Enforced 3-File Pattern Per Domain

Every module in `src/modules/<domain>/` follows:

```
<domain>.model.js       → Sequelize model (define only, no logic)
<domain>.controller.js  → Business logic (no SQL, no route definitions)
<domain>.routes.js      → Route definitions (no inline logic)
```

**Benefits:**
- Any developer can locate any feature in ≤2 steps
- Adding a new field: edit model only
- Changing business logic: edit controller only
- Adding a route: edit routes only
- PRs are smaller and more reviewable

---

## 2. Sequelize Model Class Syntax

### Legacy
```js
// Inline object syntax — no class, no instanceof checks
const Vehicle = sequelize.define('vehicles', { ... });
module.exports = Vehicle;
```

### New
```js
// ES6 Class syntax with Model inheritance
class Vehicle extends Model {}
Vehicle.init({ ... }, { sequelize, modelName: 'Vehicle', tableName: 'vehicles' });
module.exports = Vehicle;
```

**Benefits:**
- `instanceof Vehicle` checks work correctly
- Cleaner `init()` separation of field definitions and model options
- Consistent with Sequelize v6 best practices
- Easier to add static/instance methods later

---

## 3. Centralized Association Registry

### Legacy Problem
```js
// API/Heirarchy/association.js — loaded in server.js at startup
// Single file for ALL associations — 100+ lines of random associations
// Wrong location (inside Heirarchy module, not a shared concern)
require('./API/Heirarchy/association');
```

### New Approach
```js
// src/modules/index.js — central, explicit, grouped by domain
// All models imported → all associations defined → exported as named exports

// User Associations
User.belongsTo(Role, { foreignKey: 'role_id', as: 'user_role', constraints: false });
Role.hasMany(User, { foreignKey: 'role_id', as: 'users', constraints: false });
// ...

// Vehicle Module Associations
Vehicle.hasMany(ModelAccessory, { foreignKey: 'model_id', as: 'accessories' });
// ...

// Finance Module Associations
// ...

module.exports = { User, Vehicle, Quotation, ... };
```

**Benefits:**
- Single source of truth for all model relationships
- Grouped by domain — easy to find and audit
- Models available as named exports for destructured import: `const { User, Vehicle } = require('../modules')`

---

## 4. Error Handling Standardization

### Legacy Pattern (inconsistent)
```js
// Some routes returned strings:
res.send('error');

// Some returned objects without structure:
res.json({ msg: 'Something went wrong' });

// Some crashed silently:
const data = await Model.findAll();
res.json(data);  // No try/catch
```

### New Pattern (consistent)
```js
// All controller functions follow this pattern:
exports.someAction = async (req, res) => {
    try {
        // ... logic
        return res.status(200).json({ message: 'Success', data: result });
    } catch (err) {
        logger.error('[module] someAction error:', err);
        return res.status(500).json({ 
            error: err.message,
            details: process.env.NODE_ENV === 'development' ? err.stack : undefined
        });
    }
};
```

**Import-specific error granularity:**
```js
// import.controller.js — specific HTTP status codes per error type
return res.status(400).json({ error: 'Missing required params' });         // Client error
return res.status(503).json({ error: '...', check: 'redis' });             // Infrastructure error
return res.status(503).json({ error: '...', check: 'worker' });            // Worker offline
return res.status(503).json({ error: '...', check: 'database' });          // DB unreachable
return res.status(500).json({ error: 'Internal Server Error' });             // Unexpected
```

---

## 5. Logging Strategy (Winston)

### Legacy
```js
// utils/logger.js — basic Winston setup, no consistent usage
logger.http(`${req.method} ${req.url}`)  // Called inline in server.js
```

### New
```js
// config/logger.js — structured Winston logger
// Named prefixes per module in logs:
logger.info(`[import] Received startImport request for job ${jobId}`);
logger.error(`[worker] job ${jobId} failed:`, err.message);
logger.info(`[cache] busted ${targets.length} keys for dealer ${dealerId}`);
```

All log messages follow `[module] action message` format. This makes log filtering and debugging in production trivially easy:

```bash
# Find all import failures:
grep '\[import\].*error' backend.log

# Find worker issues:
grep '\[worker\]' backend.log | grep 'failed\|dead'
```

---

## 6. Environment Validation

### Legacy
No environment validation — missing `.env` variables caused runtime crashes with obscure errors.

### New
```js
// config/envValidator.js — called before every import job
const REQUIRED = ['DB_HOST', 'DB_NAME', 'DB_USER', 'DB_PASSWORD',
                  'REDIS_HOST', 'S3_IMPORT_BUCKET', /* ... */];

exports.validateEnv = () => {
    const missing = REQUIRED.filter(key => !process.env[key]);
    if (missing.length > 0) {
        return { valid: false, error: `Missing: ${missing.join(', ')}` };
    }
    return { valid: true };
};
```

Called at import start — returns a clear `503` with details if any infrastructure config is missing.

---

## 7. Refactoring Highlights

### 7.1 Payment Route Mount Fixed
**Before:** `{ path: '/', route: require('../API/Payment/paymentController') }` — payment routes polluted root namespace, causing accidental route shadowing.

**After:** `router.use('/payment', paymentRoutes)` — explicit, collision-free mount.

### 7.2 Body Parser Updated
**Before:** `const bodyParser = require('body-parser')` — deprecated standalone package.

**After:** `app.use(express.json({ limit: '50mb' }))` — built into Express 4.16+.

### 7.3 Unused `cluster` Dependency Removed
The legacy `package.json` listed `"cluster": "^0.7.7"` as a dependency but it was never imported. Removed in new system.

### 7.4 Async Server Start
**Before:** `app.listen(port, ...)` called synchronously without waiting for DB connection.

**After:** `await sequelize.authenticate()` → `await sequelize.sync()` → `httpServer.listen()` — fail-fast on misconfiguration.

### 7.5 Modular CORS
**Before:** `const cors = require('./config/cors')` — custom module returning configured `cors()` result.

**After:** Inline CORS middleware with explicit header control, allowing per-origin reflect and OPTIONS preflight handling.

---

## 8. Code Reusability

### Shared Services
- `s3Service.js` — Reused by import controller (presigned URLs) and worker (archive after processing)
- `progressService.js` — Socket.IO emit helper reused by multiple async operations
- `user_backend.service.js` — Centralized HTTP client for all User Backend calls; prevents scattered `axios` calls across controllers

### Shared Config
- `config/logger.js` — Single Winston instance imported across all modules and the worker
- `config/redis.js` — Factory functions (`getRedisClient()`, `getRedisSubscriber()`) prevent multiple Redis connections
- `config/database.js` — Single Sequelize instance with pool; same connection shared across all modules

### Shared Models via Index
```js
// Any controller needs just:
const { Vehicle, User, Quotation } = require('../modules');
// Instead of:
const Vehicle = require('../Model/vehicleModel');
const User = require('../Member/userModel');
```

---

## 9. Dependency Upgrades

| Package | Legacy Version | New Version | Notes |
|---|---|---|---|
| `express` | `^4.21.1` | `^4.21.1` (main) / `^5.1.0` (user) | User backend on Express v5 |
| `sequelize` | `^6.37.5` | `^6.37.8` | Minor patch |
| `mysql2` | `^3.11.5` | `^3.19.0` | Significant upgrade |
| `multer` | `^2.0.0` | `^2.1.1` | |
| `bcryptjs` | `^2.4.3` | `^3.0.2` (user) | Major version upgrade in user backend |
| `bullmq` | *(not present)* | `^5.70.4` | **New** |
| `ioredis` | *(not present)* | `^5.10.0` | **New** |
| `socket.io` | *(not present)* | `^4.8.3` | **New** |
| `swagger-jsdoc` | *(not present)* | `^6.2.8` | **New** |
| `zod` | *(not present)* | `^4.3.6` | **New** |
| `knex` | *(not present)* | `^3.1.0` | **New** |
| `uuid` | *(not present)* | `^13.0.0` | **New** |
| `helmet` | *(not present)* | `^8.1.0` | **New** (user backend) |
| `morgan` | *(not present)* | `^1.10.1` | **New** (replaces custom logger middleware) |
| `body-parser` | `^1.20.3` | *(removed)* | Deprecated; use `express.json()` |
| `cluster` | `^0.7.7` | *(removed)* | Unused |
| `ngrok` | `^5.0.0-beta.2` | *(removed)* | Development tool; not a runtime dep |
| `express-session` | `^1.18.1` | *(removed)* | Replaced by JWT |
