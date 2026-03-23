# Backend Split — Main Backend & User Backend

## 1. Why Two Services?

The legacy `quotation-management-backend` handled **everything**: user authentication, dealer onboarding, OTP, subscription billing, quotation generation, vehicle catalog management, brochure uploads, SEO, support tickets, and more. This created several problems:

| Problem | Impact |
|---|---|
| A bug in billing code could take down the entire quotation system | Zero fault isolation |
| User-related DB changes forced regression testing of vehicle/quotation logic | Tight coupling |
| Scaling vehicle catalog read performance required scaling all other features too | Inefficient scaling |
| The `Member/` folder mixed authentication, profile management, OTP, and dealer onboarding | Impossible to reason about |
| Password reset, JWT, and OTP were all in one file without reuse strategy | Duplicated auth code |

**Decision:** Separate **user lifecycle** (registration, authentication, OTP, subscription, services) into a dedicated User Backend. Keep all transactional domain logic (quotations, vehicles, finance) in the Main Backend.

---

## 2. Service Responsibilities

### 2.1 Main Backend (`backend/`)

The Main Backend owns the **core product domain**:

| Domain | Responsibility |
|---|---|
| **Quotation** | Create, approve, reject, share quotations; PDF generation; availability tracking |
| **Vehicle** | Vehicle model CRUD; accessories, VAS, insurance, offers, minimum prices |
| **Finance** | Payments, invoices, HPN management, deal calculator, subscription offers |
| **Import** | CSV bulk import via BullMQ; multipart S3 upload; job tracking, retry, error export |
| **Master** | Brochures, price lists, GST/HSN, comparison sheets, fuel types |
| **Admin** | Company profile, auto-delete settings, logout policies, role visibility, log viewing |
| **Notification** | Push notification management, low-OTP balance alerts |
| **Support** | Ticket management, contact-us form |
| **Marketing** | SEO metadata per page |
| **Integration** | Third-party integration routes |
| **Auth** | OTP verification (for internal operations) |
| **Branch** | Dealer branch management |
| **Role** | Role-based access control configuration |
| **Health** | System health checks (DB, Redis, workers, env) |

### 2.2 User Backend (`userbackend/`)

The User Backend owns the **user lifecycle and subscription domain**:

| Domain | Responsibility |
|---|---|
| **User Management** | Registration, login, profile update, delete user, list users by admin |
| **Authentication** | JWT issuance and refresh token rotation |
| **MTT Admin** | Super-admin operations for MTT platform management |
| **OTP Management** | OTP generation, delivery (SMS), verification |
| **Services Management** | Service catalog; user-service subscription tracking |
| **Plans** | Subscription plan definitions and assignments |
| **Payment** | Razorpay webhook handling; coupon management |
| **Business Information** | Dealer business profile (GSTIN, address, etc.) |
| **Company** | Company-level configuration for users |
| **GST & HSN** | Tax code management (user-specific views) |
| **Auto Debit Cron** | Scheduled subscription renewal job (`cron/autoDebit.js`) |

---

## 3. Communication Between Services

### 3.1 Main Backend → User Backend (HTTP via `user_backend.service.js`)

The Main Backend communicates with the User Backend exclusively through an **internal HTTP client** (`src/modules/user_backend/user_backend.service.js`). The JWT token from the original request is forwarded as an `Authorization` header.

```js
const USER_BACKEND_BASE = "https://userbackend.mediatechtemple.com";
```

#### Available operations:

| Function | Method | Endpoint |
|---|---|---|
| `getUserById(userId)` | GET | `/user/:id` |
| `getCachedUser(userId)` | GET | `/user/:id` (with 5-min in-memory cache) |
| `getUsersByAdminId(adminId)` | GET | `/user/get/all/:adminId` |
| `getUserServicesById(userId)` | GET | `/user/profile` |
| `updateExternalUser(userId, data, file?)` | PUT | `/user/:id` (multipart/form-data if file) |
| `deleteExternalUser(userId)` | DELETE | `/user/:id` |
| `addExternalMember(data, file?)` | POST | `/user/add-member-for-quotation` |

#### Request forwarding pattern:

```js
// auth header from frontend is forwarded verbatim
const res = await axios.get(`${USER_BACKEND_BASE}/user/${userId}`, {
    headers: { Authorization: authHeader }  // "Bearer <token>"
});
```

### 3.2 Caching Layer (In-Memory, Main Backend)

To reduce HTTP latency on high-traffic user lookups, the Main Backend caches user data in memory:

```js
const userCache = new Map();       // Map<userId, { data, expiresAt }>
const CACHE_TTL = 5 * 60 * 1000;  // 5 minutes

async function getCachedUser(userId, authHeader) {
    const cached = userCache.get(userId);
    if (cached && cached.expiresAt > Date.now()) return cached.data;  // HIT
    const user = await getUserById(userId, authHeader);                 // MISS
    userCache.set(userId, { data: user, expiresAt: Date.now() + CACHE_TTL });
    return user;
}
```

**Trade-off:** If a user's profile changes in the User Backend, the Main Backend may serve stale data for up to 5 minutes. This is acceptable for non-critical fields (name, profile image) but callers that need real-time status should bypass the cache.

### 3.3 Data Synchronization

When the Main Backend creates, updates, or deletes a user, it calls the User Backend APIs. Specific field mapping conventions:

| Main Backend Field | User Backend Field |
|---|---|
| `mobile_no` | `mobile` |
| `pin_code` | `pincode` |
| `status` | *(not synchronized)* |
| `profile_image` | *(synced on create only)* |

> See conversation history for full sync rules in `updateUser` and `updateDealer` controllers.

### 3.4 BullMQ Worker → Main Backend (Internal Cache Bust)

After a CSV import completes, the worker calls an **internal-only endpoint** on the Main Backend to invalidate the vehicle search cache for the affected dealer:

```
DELETE /api/internal/cache/:dealerId
Header: x-internal-secret: <INTERNAL_SECRET>
```

```js
// worker/index.js — post-import cache bust
await axios.delete(`${apiBase}/api/internal/cache/${dealerId}`, {
    headers: { 'x-internal-secret': 'dev-secret-change-me' }
}).catch(() => {});  // non-fatal; cache will expire naturally
```

This endpoint is **not exposed publicly** — it validates the internal secret before taking action.

---

## 4. Service Deployment Model

```
┌─────────────────────────────────────────────┐
│             Production Server                │
│                                             │
│   ┌───────────────┐   ┌───────────────┐    │
│   │ PM2: backend  │   │ PM2: user_be  │    │
│   │ Port 3000     │   │ Port 4000     │    │
│   └───────────────┘   └───────────────┘    │
│                                             │
│   ┌───────────────────────────────────┐    │
│   │ PM2: csv-worker                    │    │
│   │ (node worker/index.js)            │    │
│   │ No HTTP port — Redis only         │    │
│   └───────────────────────────────────┘    │
│                                             │
│   ┌───────────────┐   ┌───────────────┐    │
│   │ Redis 6379    │   │ MySQL 3306    │    │
│   └───────────────┘   └───────────────┘    │
└─────────────────────────────────────────────┘
```

- **Main Backend** and **User Backend** are independent PM2 processes with separate crash recovery
- **CSV Worker** does not bind any HTTP port; it communicates exclusively via Redis (BullMQ queue + pub/sub)
- Both services share the **same MySQL instance** but can be configured with separate databases
- **Redis** is shared between the main backend (BullMQ queue producer + Socket.IO adapter) and the worker (BullMQ consumer)

---

## 5. Security Boundary

| Concern | Implementation |
|---|---|
| JWT validation | Each service validates JWT independently with the same secret |
| Cross-service requests | Bearer token forwarded from original request; no internal trust without token |
| Internal cache-bust endpoint | Protected by `X-Internal-Secret` header |
| CORS | Both services enforce `Access-Control-Allow-Origin` per environment |
| Helmet | User Backend uses `helmet` middleware; Main Backend uses inline CORS (no helmet) |

> **Improvement opportunity:** Replace the `x-internal-secret` header with mTLS or a signed internal token for stronger endpoint security between services.
