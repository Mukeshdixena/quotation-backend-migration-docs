# Migration Impact Analysis

## 1. Summary

The migration from `quotation-management-backend` (monolith) to `backend` + `userbackend` (two services) represents a **fundamental architectural shift** — not a incremental refactor. The full scope includes:

- New codebase from scratch with clean module boundaries
- New infrastructure (Redis, BullMQ, Socket.IO, S3 multipart)
- Database schema evolution (new tables, indexes, normalization)
- Service split with HTTP-based cross-service communication
- API backward compatibility layer for smooth frontend migration

---

## 2. Measurable Improvements

### 2.1 Import Performance

| Metric | Legacy | New |
|---|---|---|
| Upload method | Synchronous body parse in RAM | S3 multipart, chunked, no server RAM |
| Max file size | ~25MB (memory constrained) | Unlimited (objects split into parts) |
| Import execution | Synchronous HTTP response (timeout risk) | Async BullMQ job (~50ms API response) |
| Concurrency | 1 import at a time | 4 concurrent worker threads |
| Retry on failure | Manual intervention | Auto-retry up to 3× with DB tracking |
| Error visibility | None | Per-row error log, downloadable CSV |
| Progress updates | None / polling | Real-time via Socket.IO |
| Post-import cache | No cache to invalidate | Automatic cache bust per dealer |

### 2.2 Vehicle Search Performance

| Metric | Legacy | New |
|---|---|---|
| DB query per search request | Yes (every request) | Only on cache miss |
| Cache | None | `node-cache` per dealer (`v2` + `v3` keys) |
| Cache hit latency | N/A | < 1ms |
| Cache miss latency | 200–500ms (heavy join) | 200–500ms → cached for TTL |
| Post-import staleness | N/A | Busted immediately after worker finishes |

### 2.3 User Operation Latency

| Metric | Legacy | New |
|---|---|---|
| User fetch mechanism | Direct DB query | HTTP call to User Backend |
| Repeated user lookup | DB hit every time | 5-min in-memory cache (Map) |
| Cross-service overhead | None (monolith) | Eliminated by cache after first fetch |

### 2.4 API Discoverability

| Metric | Legacy | New |
|---|---|---|
| API documentation | None | Swagger UI at `/api-docs` (73+ schemas) |
| Schema definitions | Implicit | OpenAPI 3.0 fully typed |
| Auth documentation | None | Bearer scheme globally defined |

### 2.5 Operational Observability

| Metric | Legacy | New |
|---|---|---|
| Health endpoint | None | `/api/health`, `/api/import/health` |
| Log format | Mixed | Structured `[module] action` prefix |
| Worker status | None | BullMQ dashboard + `getWorkers()` check |
| Dead-letter alerting | None | Slack webhook on 3rd failure |
| Log viewing | SSH required | `/api/admin/logs` endpoint |

---

## 3. Qualitative Benefits

### 3.1 Independent Deployability

- User Backend can be deployed, restarted, or scaled without affecting the Main Backend
- Main Backend can receive vehicle/quotation updates without touching user auth code
- CSV Worker can be scaled horizontally (more PM2 instances) without changing the API server

### 3.2 Fault Isolation

- A crash in the User Backend causes user operations to degrade, but quotation serving (from cache) continues
- A failed import job is tracked and retried — a crash during import doesn't corrupt the database
- DB connection failures are caught early via `sequelize.authenticate()` at startup

### 3.3 Team Scalability

- A developer working on vehicle import doesn't need to understand user auth code
- Module colocation (`model + controller + routes` per domain) reduces onboarding time
- Swagger docs mean new team members can explore the API without reading source code

### 3.4 Database Evolution

- `sequelize.sync({ alter: true })` enables additive schema changes to deploy automatically
- Explicit model indexes prevent duplicate index issues (replaced `cleanupIndexes.js`)
- Composite unique index on `vehicles` enables safe upsert without manual conflict handling
- Normalized master tables (Accessory, VAS, HPN, Offer) reduce data duplication

---

## 4. Trade-offs & Costs

### 4.1 Operational Complexity

| Trade-off | Detail |
|---|---|
| More processes to manage | 3 PM2 processes instead of 1 (main backend + user backend + worker) |
| Redis dependency | System requires Redis; additional infra to provision and monitor |
| Cross-service latency | User lookups now have HTTP overhead vs. direct DB query |
| More .env variables | Both services need separate env config |
| CORS complexity | Two origins to manage for cross-service requests |

### 4.2 In-Memory Cache Limitations

The `node-cache` (vehicle) and `Map` (user) caches are **in-process** — not shared across multiple instances:

- If Main Backend is scaled to 2 instances, each has its own cache
- A cache bust in Instance A does not invalidate Instance B's cache
- Workaround for multi-instance: replace with Redis-based cache (planned)

### 4.3 Stale User Data Window

User profile updates in the User Backend take up to 5 minutes to reflect in the Main Backend due to the `userCache` TTL. Not a problem for most fields (name, image), but could be an issue for:
- `active_plan_end` (plan expiry checks)
- `status` (account deactivation)

**Mitigation:** Critical status checks should call `getUserById()` directly (bypassing cache).

### 4.4 `alter: true` Risk

`sequelize.sync({ alter: true })` can cause issues with:
- Complex column renames (creates new column, doesn't migrate data)
- Constraint changes that Sequelize doesn't handle cleanly
- Environments where the DB user doesn't have `ALTER TABLE` permissions

**Mitigation:** Use manual migration scripts for any destructive or complex schema changes.

---

## 5. Risk Surface

| Risk | Mitigation |
|---|---|
| `x-internal-secret` hardcoded | Move to env var in production; rotate periodically |
| `USER_BACKEND_BASE` hardcoded in service | Move to `process.env.USER_BACKEND_URL` |
| BullMQ worker single point of failure | Multiple worker instances via PM2 cluster |
| In-memory cache lost on restart | Acceptable — cache is warm-up latency only |
| Redis single point of failure | Redis failover / Sentinel or ElastiCache |

---

## 6. Before/After Architecture Summary

```
BEFORE (Legacy Monolith)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• 1 process, 1 codebase, 1 start command
• 26+ flat modules, no domain grouping
• No queue, no real-time, no caching, no docs
• All concerns mixed: auth + billing + vehicles + quotations
• Single point of failure
• Manual DB index management
• Local file storage (uploads/)
• Typos in directory names, inconsistent casing
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AFTER (New Architecture)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• 2 microservices + 1 background worker (3 PM2 processes)
• Domain-driven modular structure (collocated model/controller/routes)
• BullMQ queue, Socket.IO real-time, node-cache, Swagger docs
• Clear separation: user lifecycle vs. business domain
• Fault isolation per domain
• DB indexes defined in model; Sequelize auto-syncs
• DigitalOcean Spaces + S3 multipart upload
• Consistent naming: snake_case files, domain.type.js pattern
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
