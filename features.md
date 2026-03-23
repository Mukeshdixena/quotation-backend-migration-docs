# Feature Enhancements

## 1. Entirely New Features

### 1.1 Bulk CSV Import System

**What it is:** A complete asynchronous pipeline for importing vehicle inventory data from large CSV files.

**Components:**
- S3 multipart upload with presigned URLs (frontend uploads directly to S3)
- BullMQ job queue (Redis-backed, persistent)
- Standalone worker process (`worker/index.js`) with concurrency=4
- Unified processor (`unifiedProcessor.js`) that auto-detects data sections from CSV headers
- Database-level upsert via composite unique index on `vehicles`
- Real-time progress via Socket.IO + Redis pub/sub
- Job status tracking in `jobs` + `queues` tables
- Retry mechanism for failed jobs (up to 3 attempts)
- Error export: download per-job error report as CSV
- Slack dead-letter alerts for permanently failed jobs
- Internal cache invalidation after successful import

**Old system:** No bulk import. Stock data had to be entered manually or via direct DB inserts.

---

### 1.2 Real-Time WebSocket Support (Socket.IO)

**What it is:** A Socket.IO server initialized alongside the HTTP server, enabling bidirectional WebSocket communication.

**Use case:** Import progress notifications — when the BullMQ worker finishes processing a job, it publishes a Redis event that is forwarded to the connected frontend client via Socket.IO without any polling.

**Old system:** No real-time. Clients had to poll status endpoints.

---

### 1.3 System Health API

**Endpoints:**
```
GET /api/health           → Basic liveness check
GET /api/health/sync      → Trigger DB sync (protected)
GET /api/import/health    → Subsystem check: DB + Redis + Workers + Env
```

The import health endpoint returns a structured report:
```json
{
  "database": "OK",
  "redis": "OK",
  "workers": "OK (4 active)",
  "env": "OK"
}
```
Returns 503 if any subsystem is degraded — enabling PM2/Nginx to take the process out of rotation.

**Old system:** No health endpoint. Monitoring was manual.

---

### 1.4 Swagger / OpenAPI 3.0 Documentation

A complete interactive API reference is auto-generated at `/api-docs` using `swagger-jsdoc` + `swagger-ui-express`.

**Coverage:**
- 73+ schemas (User, Vehicle, Quotation, Payment, Invoice, Branch, Team, Role, etc.)
- Global Bearer auth scheme
- Server declarations
- Common error/success response schemas

**Old system:** No API documentation.

---

### 1.5 Server Log Viewer API

```
GET /api/admin/logs
```

Allows authorized admins to view application logs through the API — eliminating the need for SSH access to read logs in production.

**Old system:** Logs had to be viewed via SSH on the server.

---

### 1.6 Deal Calculator Module

A complete deal calculation engine with persistence:

- Stores deal configurations linked to quotations and vehicle models
- Supports custom finance terms, discount calculations
- Full CRUD exposed at `/api/deal-calculator`
- Associations: `Deal → Quotation`, `Deal → Vehicle`, `Deal → User`

---

### 1.7 Auto-Delete Quotation Settings

Per-dealer configurable retention policy:
```
AutoDeleteSettings: { dealer_id, retention_days, is_enabled }
```
A cron job reads these settings and purges old quotations automatically. Previously, old quotations accumulated indefinitely.

---

### 1.8 Role Visibility Matrix

The `RoleVisibility` model allows fine-grained control over which roles a member can see/manage:

```
RoleVisibility: { role_id, can_see_role_id, member_id }
```

**Old system:** Role visibility was hardcoded in controller logic.

---

### 1.9 Env Validator

`config/envValidator.js` — called before every import job start. Checks all required environment variables are set and returns a structured error if any are missing. Prevents confusing runtime crashes.

---

## 2. Enhanced Existing Features

### 2.1 Vehicle Model Management

| Feature | Legacy | New |
|---|---|---|
| Composite unique index for upsert | ❌ | ✅ 6-field composite index |
| Accessories normalized | JSON blob | Master table + junction |
| VAS (Value Added Services) | Mixed with accessories | Separate `vas` + `model_vas` tables |
| Insurance addons | Flat list | `insurance_addons` master + `model_insurance_addons` junction |
| HPN banks | Mixed | `hpns` master + `model_hpns` junction |
| Offers normalized | Ad-hoc fields | `addon_offers` master + `model_offers` junction |
| Minimum price constraints | None | `minimum_prices` table |
| Bulk import | None | Full CSV pipeline |
| Vehicle search caching | None | `node-cache` with 2-tier keys |
| Branch stock | String | `JSON` column type |
| Load capacity | String | `DECIMAL(10,2)` |

---

### 2.2 Quotation Module

| Feature | Legacy | New |
|---|---|---|
| `availability_status` | Boolean `is_sold` | 4-state: pending/booked/ordered/sold |
| `type` field | Implied from fields | Explicit: `Cash` or `Finance` |
| Deal linking | None | `Deal` model linked to quotation |
| Controller size | Mixed into route | Dedicated 36KB controller |

---

### 2.3 Payment & Subscription

| Feature | Legacy | New |
|---|---|---|
| Payment offer coupons | None | `PaymentOffer` + `PaymentOfferReport` models |
| Subscription via coupon | None | `Coupon` model in user backend |
| Route mounting | At `/` (root) | At `/api/payment` |
| Invoice ↔ Payment link | Loose | `Invoice.belongsTo(Payment)` via FK |

---

### 2.4 User Management (via User Backend)

| Feature | User Backend Adds |
|---|---|
| Refresh token rotation | `RefreshToken` model with `user_id` FK and cascade delete |
| Service-based access | Users subscribe to specific services (e.g., "Quotation Management") |
| Multi-service architecture | `UserSignupService` many-to-many linking user ↔ service |
| Auto-debit cron | `cron/autoDebit.js` — handles scheduled subscription renewals |
| Helmet security headers | `helmet` middleware applied on all responses |

---

### 2.5 S3 File Storage

| Aspect | Legacy | New |
|---|---|---|
| Upload method | `express-fileupload` → local `/uploads/` | Multipart presigned URL → S3 directly |
| Storage | Local disk (with redirect to DO Spaces) | DigitalOcean Spaces (S3-compatible) |
| Memory impact | Entire file buffered in RAM | Zero server memory usage |
| File size limit | 25MB body parser | 50MB body + multipart chunking for larger |
| Proxy support | Static redirect route | Proxy put + complete multipart endpoints |
| Archival | None | `s3Service.archiveFile()` after import |

---

## 3. Removed / Deprecated Features

| Feature | Reason |
|---|---|
| `ngrok` as runtime dependency | Development tunnel tool; not a production dependency |
| `express-session` | Session-based auth replaced by stateless JWT |
| `body-parser` (standalone) | Built into Express since 4.16 |
| `cluster` package | Listed but never used; removed |
| Local `/uploads/` folder | Replaced by DigitalOcean Spaces CDN |
| Direct `sequelize.sync({ alter: false })` | Now `alter: true` with async server start |
| `cleanupIndexes.js` root script | Index conflicts resolved by explicit model index definitions |
| Inline controller-in-route pattern | All logic moved to dedicated controller files |
| Typo-named directories (`Heirarchy`, `BranchManagament`) | Corrected in new module structure |
| Payment routes mounted at `/` | Now at `/api/payment` |
| Custom request logger middleware | Replaced by `morgan('tiny')` |
