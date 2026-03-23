# API Documentation — Endpoint Design (Old vs New)

## 1. API Design Philosophy

### Legacy
- No consistent prefix convention — some routes at `/api/*`, some at `/` (e.g., Payment mounted at root)
- Folder names used directly in paths (including typos): `/api/brochure`, not `/api/master/brochure`
- No Swagger or OpenAPI spec — undiscoverable without reading source
- No versioning strategy
- Route files mixed route definitions with inline controller logic

### New
- All routes under `/api/<domain>/<resource>` — clean, predictable hierarchy
- Backward-compatible aliases registered so frontend migration can be gradual
- **Swagger UI** available at `/api-docs` with full OpenAPI 3.0 spec
- JWT Bearer auth enforced globally via `security: [{ bearerAuth: [] }]`
- Routes are slim — delegate entirely to controller functions

---

## 2. Route Prefix Comparison

### Legacy (`quotation-management-backend/routes/index.js`)

| Legacy Mount | Module |
|---|---|
| `/api/member` | Member routes |
| `/api/dealer` | Dealer routes |
| `/api/branch` | Branch routes |
| `/api/model` | Vehicle model routes |
| `/api/input` | Model inputs |
| `/api/quotation` | Quotation routes |
| `/api/role` | Role management |
| `/api/support` | Support |
| `/api/notifications` | Notifications |
| `/api` | Comparison sheet (no sub-path!) |
| `/api/MTT` | MTT Admin panel |
| `/api/quotation-auto-delete-settings` | Auto-delete config |
| `/api/plan` | Plan management |
| `/` | Payment controller (ROOT mount!) |
| `/api/gst_hsn` | GST & HSN |
| `/api/company` | Company |
| `/api/invoice` | Invoice |
| `/api/seo` | SEO |
| `/api/contactUs` | Contact Us |
| `/api/brochure` | Brochure |
| `/api/subscription` | Subscription |
| `/api/payment` | Payment |
| `/api/pricelist` | Price list |
| `/api/offer` | Offers |
| `/api/offerReport` | Offer reports |
| `/api/logout` | Logout settings |
| `/api/alert-admins` | OTP balance alerts |
| `/integration` | Integration routes |
| `/api/deal-calculator` | Deal calculator |

### New (`backend/src/routes/index.js`) — Primary Prefixes

| New Mount | Module | Notes |
|---|---|---|
| `/api/health` | Health checks | New — DB, Redis, worker status |
| `/api/vehicle` | Vehicle management | Replaces `/api/model` |
| `/api/quotation` | Quotation management | Same prefix |
| `/api/finance` | Financial ops | Unifies invoice, HPN, GST inputs |
| `/api/payment` | Payment & subscription | |
| `/api/offer` | Payment offers | |
| `/api/offerReport` | Offer reports | |
| `/api/deal-calculator` | Deal calculator | |
| `/api/master` | Brochure, pricelist, comparison, GST | New aggregate domain |
| `/api/auth` | OTP + authentication | |
| `/api/admin` | Company, plans, settings | |
| `/api/marketing` | SEO routes | |
| `/api/notification` | Push notifications | |
| `/api/alert-admins` | OTP balance alerts | |
| `/api/support` | Support tickets | |
| `/api/contactUs` | Contact form | |
| `/api/branch` | Branch management | |
| `/api/import` | CSV import jobs | New — bulk data import |
| `/api/role` | Role configuration | |
| `/api/user` / `/api/dealer` | Proxied to User Backend | |
| `/api/admin/logs` | Server log viewer | New |
| `/integration` | Integrations | |
| `/api-docs` | Swagger UI | New |

### Backward Compatibility Aliases

The new backend registers **legacy path aliases** so the frontend can migrate gradually without a cutover:

```js
router.use('/member', userRoutes);         // was /api/member
router.use('/MTT', authRoutes);            // was /api/MTT
router.use('/model', vehicleRoutes);       // was /api/model
router.use('/plan', adminRoutes);          // was /api/plan
router.use('/gst_hsn', masterRoutes);      // was /api/gst_hsn
router.use('/company', adminRoutes);       // was /api/company
router.use('/invoice', financeRoutes);     // was /api/invoice
router.use('/seo', marketingRoutes);       // was /api/seo
router.use('/brochure', masterRoutes);     // was /api/brochure
router.use('/pricelist', masterRoutes);    // was /api/pricelist
router.use('/notifications', notificationRoutes);
router.use('/input', financeRoutes);
router.use('/', masterRoutes);             // comparison sheet (was /api)
```

---

## 3. Key Endpoint Groups (New System)

### 3.1 Import API (`/api/import`)

The most significant new API surface — enables bulk CSV import of vehicle data via S3 multipart upload + BullMQ.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/import/presigned-url?fileName=&parts=` | Get S3 presigned URLs for multipart upload |
| `POST` | `/api/import/complete-multipart` | Complete multipart upload on S3 |
| `POST` | `/api/import/proxy-upload` | Proxy a single part to S3 (CORS workaround) |
| `POST` | `/api/import/proxy-complete` | Proxy completion call |
| `POST` | `/api/import/start` | Enqueue import job (validates Redis, DB, workers first) |
| `GET` | `/api/import/status/:jobId` | Poll job status |
| `POST` | `/api/import/retry/:jobId` | Retry a failed/dead job |
| `GET` | `/api/import/errors/:jobId` | Download error report as CSV |
| `GET` | `/api/import/health` | Import subsystem health (DB, Redis, workers, env) |
| `GET` | `/api/import/jobs` | List all jobs for authenticated dealer |

### 3.2 Vehicle API (`/api/vehicle`)

Comprehensive vehicle model management with normalization.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/vehicle/search/:dealerId` | Vehicle search with caching (V2) |
| `GET` | `/api/vehicle/details/:vehicleId` | Vehicle detail with all associations (V3 cache) |
| `POST` | `/api/vehicle/` | Create vehicle model |
| `PUT` | `/api/vehicle/:id` | Update vehicle |
| `DELETE` | `/api/vehicle/:id` | Delete vehicle |
| `GET/POST/PUT/DELETE` | `/api/vehicle/accessory/*` | Accessory master + model mapping |
| `GET/POST/PUT/DELETE` | `/api/vehicle/vas/*` | VAS master + model mapping |
| `GET/POST/PUT/DELETE` | `/api/vehicle/offer/*` | Offer master + model mapping |
| `GET/POST/PUT/DELETE` | `/api/vehicle/insurance/*` | Insurance company + model mapping |
| `GET/POST/PUT/DELETE` | `/api/vehicle/insurance-addon/*` | Insurance addon + model mapping |
| `GET/POST/PUT/DELETE` | `/api/vehicle/minimum-price/*` | Minimum price constraints |

### 3.3 Health API (`/api/health`)

```
GET /api/health          → Basic up/down check
GET /api/health/sync     → Trigger sequelize.sync({ alter:true }) (protected by X-Internal-Secret)
```

The health endpoint is the operational pulse check — used by PM2/Nginx health probes and monitoring tools.

### 3.4 Internal Cache Endpoint

```
DELETE /api/internal/cache/:dealerId
Header: X-Internal-Secret: <secret>
```

Called by the BullMQ worker after import completion. Invalidates both:
- `v2:searchDealerModel:<dealerId>` — vehicle list cache
- All `v3:details:<dealerId>:<vehicleId>` keys — per-vehicle detail cache

---

## 4. User Backend API (`userbackend/`)

| Prefix | Module |
|---|---|
| `/user` | Auth: login, register, profile, update, delete |
| `/mtt-admin` | MTT admin operations |
| `/service` | Service catalog CRUD |
| `/user-service` | User-service subscriptions |
| `/otp` | OTP generation & verification |
| `/business-info` | Business profile management |
| `/plans` | Plan management |
| `/payment` | Razorpay payment + webhook |
| `/company` | Company configuration |
| `/gst-hsn` | GST & HSN management |
| `/mtt/admin/` | Admin panel operations |

---

## 5. API Response Design

### Standard Success Pattern
```json
{
  "message": "Operation completed successfully",
  "status": true,
  "data": { ... }
}
```

### Standard Error Pattern
```json
{
  "error": "Descriptive error message",
  "details": "Technical detail (development only)",
  "check": "redis | database | worker | env"
}
```

### Import Status Response
```json
{
  "jobId": "uuid-v4",
  "status": "done | failed | dead | processing | queued",
  "inserted": 150,
  "updated": 23,
  "failed": 2,
  "errors": [
    { "row": 14, "vc_code": "VHC001", "reason": "Duplicate variant" }
  ]
}
```

---

## 6. Authentication

### JWT Strategy

Both services use JWT Bearer tokens. The Main Backend validates tokens in `auth.middleware.js` and injects `req.dealer_id`, `req.user_id`, `req.user_type` for controller use.

```
Authorization: Bearer <jwt_token>
```

#### Token flow:
1. User authenticates via User Backend (`/user/login`)
2. User Backend returns signed JWT
3. All subsequent requests to **both** services carry the same JWT in the `Authorization` header
4. Main Backend simply forwards the header through to User Backend for cross-service calls

### Public Endpoints (No Auth Required)

- `GET /` — Health ping
- `GET /api/health`
- `DELETE /api/internal/cache/:id` — Protected by `X-Internal-Secret`, not JWT

---

## 7. API Documentation (Swagger)

The Main Backend ships with a full **OpenAPI 3.0 specification** at `/api-docs`:

- **73+ schemas** defined across all domains
- Bearer auth scheme configured globally
- Servers block references both `localhost:3000` and production domain
- Schemas cover all major models: User, Vehicle, Quotation, Payment, Invoice, Branch, Team, Role, Plan, etc.
- Common response schemas: `CommonError`, `CommonSuccess`, `UnauthorizedError`, `ServerError`

Access in development: `http://localhost:3000/api-docs`

---

## 8. Versioning Strategy

The current system does not implement explicit path-level versioning (e.g., `/v1/`, `/v2/`). The backward-compatibility approach uses **path aliasing** — legacy paths remain functional while new canonical paths are introduced.

Future versioning plan:
- Introduce `/api/v2/<domain>` prefixes for breaking API changes
- Deprecate old paths with `X-Deprecated: true` response headers
- Maintain both versions for at least one release cycle before removal
