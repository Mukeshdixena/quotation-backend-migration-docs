# Architecture — Old vs New

## 1. Legacy System (`quotation-management-backend`)

### Overview

The legacy backend was a **flat monolith**: a single Express.js process where all 26+ feature modules lived at the same level under an `API/` folder. There was no structural separation between routing, business logic, data access, and utilities. Everything was wired together through a single `routes/index.js` and bootstrapped in `server.js`.

```
quotation-management-backend/
├── server.js               ← Single entry point; wires everything
├── API/
│   ├── Member/             ← User management (auth + CRUD)
│   ├── MttDealerManagement/← Dealer management
│   ├── Quotation/          ← Quotation logic
│   ├── Model/              ← Vehicle models
│   ├── Payment/            ← Payments, subscriptions, invoices (mixed)
│   ├── Offer/              ← Offers + report (same folder)
│   ├── Heirarchy/          ← Role management + associations
│   ├── ...23 more folders
├── config/
├── integrationManagement/
├── jobs/                   ← Billing cron only
├── middleware/
├── routes/index.js
├── scripts/
├── utils/
└── uploads/                ← Static file serving (local)
```

### Key Architectural Problems

| Problem | Description |
|---|---|
| **No domain isolation** | All 26 modules at identical depth; no grouping by subdomain |
| **Mixed concerns** | Controllers handling auth, DB queries, file ops, and response-shaping in single functions |
| **Monolithic user management** | Auth, user CRUD, dealer, roles, and member data all in `API/Member/` and `API/MttDealerManagement/` |
| **No job queue** | Background/async tasks run synchronously or not at all |
| **Flat routing** | A single enormous route list; no domain prefixes conceptually grouping endpoints |
| **Upload serving** | Local `uploads/` folder; files redirected to DO Spaces via a single redirect route |
| **No caching** | Every vehicle/quotation query hits the database |
| **No API documentation** | No Swagger or comparable tooling |
| **Hard-coded DB sync** | `sequelize.sync({ alter: false, force: false })` — no environment-aware control |
| **No real-time** | No WebSocket support for progress events |
| **`body-parser` (deprecated)** | Uses the old standalone `body-parser` package instead of `express.json()` |
| **`cluster` package in deps** | Listed but not used; dead dependency |

---

## 2. New System Architecture

The new system is split into **two independent microservices** connected via HTTP API calls, sharing a MySQL database:

```
┌─────────────────────────────────────────────────────────┐
│                     Frontend (React)                     │
└──────────┬──────────────────────────┬───────────────────┘
           │                          │
           ▼                          ▼
┌──────────────────────┐   ┌──────────────────────────────┐
│   Main Backend        │   │       User Backend            │
│   backend/            │   │       userbackend/            │
│   Port: 3000          │   │       Port: 4000              │
│                       │◄──┤  /user, /service, /otp       │
│  /api/vehicle         │   │  /plans, /payment, /company  │
│  /api/quotation       │   │  /business-info, /gst-hsn    │
│  /api/finance         │   │                              │
│  /api/import          │   │  Express v5                  │
│  /api/admin           │   │  Sequelize (separate DB/pool)│
│  /api/master          │   │  JWT Auth (own middleware)   │
│  /integration         │   │  Helmet, Morgan, CORS        │
│                       │   └──────────────────────────────┘
│  Express v4           │
│  Sequelize ORM        │
│  BullMQ + Redis       │
│  Socket.IO            │
│  Swagger (OpenAPI 3)  │
│  Zod Validation       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  BullMQ Worker        │
│  worker/index.js      │
│  (Separate Process)   │
│  Concurrency: 4       │
└──────────┬───────────┘
           │  Redis pub/sub
           ▼
┌──────────────────────┐
│  Redis (ioredis)      │
│  BullMQ queues        │
│  Socket.IO adapter    │
│  Node-cache (in-mem)  │
└──────────────────────┘
```

---

## 3. Component-Level Comparison

### Main Backend Modules vs Legacy API Folders

| New Module (`backend/src/modules/`) | Legacy Equivalent (`quotation-management-backend/API/`) |
|---|---|
| `auth/` | `Member/` (partial) + `OTP/` (partial) |
| `user/`, `user_backend/` | `Member/`, `MttDealerManagement/` |
| `vehicle/` | `Model/`, `PriceListManagement/` (partial) |
| `quotation/` | `Quotation/` |
| `finance/` | `Payment/`, `Invoice/`, `GST&HSN/` (partial), `dealCalculator/` |
| `master/` | `BrochureManagement/`, `PriceListManagement/`, `GST&HSN/`, `comparisonSheet/` |
| `import/` | *(did not exist)* |
| `notification/` | `NotificationWebManage/`, `LowOtpBalanceAlert/` |
| `marketing/` | `SEO/` |
| `support/` | `Support/`, `contactUs/` |
| `admin/` | `MTTAdminPanel/`, `autoDeleteQuotations/`, `logout/`, `company/` |
| `role/` | `Heirarchy/` |
| `branch/` | `BranchManagament/` |
| `integration/` | `integrationManagement/` |
| `health/` | *(did not exist)* |
| `common/` | Scattered across multiple `config/` files |

---

## 4. Architecture Diagrams

### 4.1 Legacy Monolith — Request Flow

```mermaid
graph TD
    A[HTTP Request] --> B[server.js]
    B --> C[CORS Middleware]
    C --> D[Body Parser]
    D --> E[routes/index.js]
    E --> F{Route Match}
    F --> G[API/Member/memberRoute]
    F --> H[API/Model/ModelRoute]
    F --> I[API/Quotation/QuotationRoute]
    F --> J[...23 other routes]
    G --> K[Controller Function Mixed Logic]
    K --> L[(MySQL DB sequelize.sync alter:false)]
    K --> M[Local uploads/]
```

### 4.2 New System — Request Flow (Main Backend)

```mermaid
graph TD
    A[HTTP Request] --> B[src/server.js]
    B --> C[CORS Inline Middleware]
    C --> D[Morgan Request Logger]
    D --> E[express.json / compression / cookieParser]
    E --> F[/api routes/index.js]
    F --> G[/api/vehicle → vehicle.routes.js]
    F --> H[/api/quotation → quotation.routes.js]
    F --> I[/api/import → import.routes.js]
    F --> J[/integration → integrationRoutes.js]
    F --> K[/api-docs → Swagger UI]
    G --> L[vehicle.controller.js]
    H --> M[quotation.controller.js]
    I --> N[import.controller.js]
    N --> O{BullMQ Queue}
    O --> P[worker/index.js - Separate Process]
    P --> Q[(MySQL DB)]
    P --> R[DigitalOcean S3]
    P --> S[Redis pub/sub → Socket.IO]
    L --> T[NodeCache in-memory]
    T -->|miss| Q
```

### 4.3 Service Communication (Main ↔ User Backend)

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant MB as Main Backend
    participant UB as User Backend
    participant DB as MySQL

    FE->>MB: POST /api/user/add-member (with JWT)
    MB->>MB: auth.middleware.js verifies JWT
    MB->>UB: POST /user/add-member-for-quotation (axios + Bearer token)
    UB->>DB: INSERT into users (user backend schema)
    UB-->>MB: { success: true, user: {...} }
    MB-->>FE: 201 Created

    FE->>MB: GET /api/user/profile
    MB->>MB: Check userCache (5-min TTL)
    alt Cache HIT
        MB-->>FE: Cached user data
    else Cache MISS
        MB->>UB: GET /user/:id
        UB->>DB: SELECT from users
        UB-->>MB: user object
        MB->>MB: Store in userCache
        MB-->>FE: user object
    end
```

---

## 5. Infrastructure Additions (New vs Legacy)

| Infrastructure | Legacy | New |
|---|---|---|
| **Message Queue** | None | BullMQ + Redis |
| **Real-time Events** | None | Socket.IO v4 |
| **In-memory Cache** | None | `node-cache` (vehicle search), `Map` (user cache) |
| **API Documentation** | None | Swagger UI (`/api-docs`) |
| **S3 Multipart Upload** | Basic redirect/proxy | Full multipart: presigned URLs, chunked PUT, complete |
| **Schema Validation** | None | Zod (new modules) |
| **Env Validation** | None | `envValidator.js` — checked at import start |
| **Health Endpoint** | None | `/api/health/` — DB, Redis, worker, env checks |
| **Slack Alerts** | None | Dead-letter job alerts via Slack webhook |
| **Connection Pooling** | Default | Explicit pool: max=20, acquire=60s, idle=10s |
| **Separate Knex layer** | None | `knex.js` for raw/performant bulk operations |
