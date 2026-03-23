# Folder & Code Structure

## 1. Legacy Structure (`quotation-management-backend/`)

```
quotation-management-backend/
├── server.js                          ← App bootstrap (48 lines)
├── package.json
├── .env
├── .prettierrc
├── config/
│   ├── db.js                          ← Sequelize singleton
│   └── cors.js                        ← CORS config
├── API/                               ← All feature modules (flat, 26 folders)
│   ├── BranchManagament/              [sic — typo in original]
│   │   └── branchRoute.js             ← Route + controller mixed
│   ├── BrochureManagement/
│   ├── GST&HSN/
│   ├── Heirarchy/                     [sic — typo: "Hierarchy"]
│   │   ├── association.js             ← Sequelize associations (global)
│   │   └── roleManageRoute.js
│   ├── Invoice/
│   ├── LowOtpBalanceAlert/
│   ├── MTTAdminPanel/
│   ├── MTTPlanManagement/
│   ├── Member/                        ← User auth + CRUD (mixed)
│   ├── Model/
│   │   ├── ModelRoute.js
│   │   └── Inputs/                    ← Sub-module inside Model
│   ├── MttDealerManagement/
│   ├── NotificationWebManage/
│   ├── OTP/
│   ├── Offer/
│   ├── Payment/
│   │   ├── paymentController.js       ← Routes mounted at '/'
│   │   ├── subscription.js
│   │   └── oneTimePayment.js
│   ├── PriceListManagement/
│   ├── Quotation/
│   ├── SEO/
│   ├── Support/
│   ├── Utils/
│   ├── autoDeleteQuotations/
│   ├── company/
│   ├── comparisonSheet/
│   ├── contactUs/
│   ├── dealCalculator/
│   └── logout/
├── integrationManagement/
│   └── routes/integrationRoutes.js
├── jobs/
│   └── billingCron.js
├── middleware/
├── routes/
│   └── index.js                       ← 69-line flat route list
├── scripts/
├── sitemap/
├── uploads/                           ← Local file storage (now redirected)
└── utils/
    └── logger.js
```

### Issues with Legacy Structure

- **Typos in directory names**: `BranchManagament` (missing 'e'), `Heirarchy` (misspelled Hierarchy) — propagated into route paths and imports
- **Inconsistent casing**: Some folders `PascalCase`, others `camelCase`, others `lowercase`
- **No colocation**: Route, controller, model files scattered; no consistent file-per-concern pattern
- **Circular / global concerns**: `API/Heirarchy/association.js` defined all model associations globally — loaded at startup via `server.js` directly
- **Mixed route mounting**: `Payment/paymentController.js` mounted at `/` — pollutes root namespace
- **Uploads folder in repo**: `uploads/` was tracked in the repo; static file serving is now CDN-based

---

## 2. New Main Backend Structure (`backend/`)

```
backend/
├── src/
│   ├── server.js                       ← App bootstrap (106 lines, async)
│   ├── config/
│   │   ├── database.js                 ← Sequelize with pool config
│   │   ├── redis.js                    ← ioredis singleton factory
│   │   ├── knex.js                     ← Knex for raw/bulk queries
│   │   ├── logger.js                   ← Winston logger
│   │   ├── swagger.js                  ← OpenAPI 3.0 spec + Swagger UI
│   │   ├── razorpay.js                 ← Razorpay instance
│   │   ├── do.js                       ← DigitalOcean Spaces config
│   │   ├── defaultRoles.js             ← Seed data for roles
│   │   └── envValidator.js             ← Runtime env key validation
│   ├── middleware/
│   │   └── auth.middleware.js          ← JWT verify, role injection
│   ├── services/
│   │   ├── s3Service.js                ← S3 multipart upload helpers
│   │   └── progressService.js          ← Socket.IO progress emit helper
│   ├── socket/
│   │   └── socketServer.js             ← Socket.IO server init
│   ├── routes/
│   │   └── index.js                    ← Master router (79 lines)
│   └── modules/                        ← Feature modules (domain-driven)
│       ├── index.js                    ← All Sequelize models + associations
│       ├── admin/                      ← Company, settings, logs
│       │   ├── admin.controller.js
│       │   ├── admin.routes.js
│       │   ├── auto_delete_settings.routes.js
│       │   ├── company.model.js
│       │   ├── company_log.model.js
│       │   ├── logs.routes.js
│       │   └── logout_setting.routes.js
│       ├── auth/
│       │   ├── auth.routes.js
│       │   ├── otp.controller.js
│       │   └── otp.model.js
│       ├── branch/
│       │   ├── branch.model.js
│       │   ├── branch.controller.js
│       │   └── branch.routes.js
│       ├── common/                     ← Shared models (Role, Team, Plan, Branch)
│       │   ├── role.model.js
│       │   ├── team.model.js
│       │   ├── plan.model.js
│       │   └── role_visibility.model.js
│       ├── finance/                    ← Payment, Invoice, HPN, Deal Calculator
│       │   ├── finance.controller.js
│       │   ├── finance.routes.js
│       │   ├── hpn.controller.js
│       │   ├── hpn.model.js
│       │   ├── hpn.routes.js
│       │   ├── payment.controller.js
│       │   ├── payment.model.js
│       │   ├── payment.routes.js
│       │   ├── deal_calculator.controller.js
│       │   ├── deal_calculator.model.js
│       │   ├── invoice.model.js
│       │   ├── payment_offer.controller.js
│       │   └── ...
│       ├── health/
│       │   └── health.routes.js
│       ├── import/                     ← BullMQ job management
│       │   ├── import.controller.js
│       │   ├── import.routes.js
│       │   ├── csvQueue.js
│       │   ├── job.model.js
│       │   ├── queue.model.js
│       │   └── staging.model.js
│       ├── integration/
│       │   └── routes/integrationRoutes.js
│       ├── marketing/
│       │   ├── marketing.routes.js
│       │   └── seo.model.js
│       ├── master/                     ← Brochure, PriceList, GST/HSN, Comparison
│       │   └── master.routes.js + models
│       ├── notification/
│       │   ├── notification.model.js
│       │   ├── notification.routes.js
│       │   └── low_otp_alert.model.js
│       ├── quotation/
│       │   ├── quotation.controller.js ← 36KB; core business logic
│       │   ├── quotation.model.js
│       │   └── quotation.routes.js
│       ├── role/
│       │   └── role.routes.js
│       ├── support/
│       │   ├── contact_us.routes.js
│       │   ├── support.model.js
│       │   └── support.routes.js
│       ├── user/
│       │   └── user.model.js + user.routes.js
│       ├── user_backend/               ← HTTP proxy to User Backend service
│       │   ├── user_backend.controller.js
│       │   ├── user_backend.routes.js
│       │   └── user_backend.service.js ← axios client + 5-min in-memory cache
│       └── vehicle/                    ← Vehicle, accessories, insurance, VAS, offers
│           ├── vehicle.controller.js   ← 65KB; most complex controller
│           ├── vehicle.model.js
│           ├── vehicle.routes.js
│           ├── accessory.controller.js
│           ├── insurance_company.controller.js
│           └── ...
├── worker/                             ← BullMQ worker (standalone process)
│   ├── index.js
│   ├── processor/
│   │   └── unifiedProcessor.js        ← CSV auto-detection + insert/update
│   ├── queues/
│   ├── helpers/
│   │   └── redisPublish.js
│   └── package.json
├── tests/
├── scripts/
├── docs/                               ← This documentation
└── package.json
```

---

## 3. New User Backend Structure (`userbackend/`)

```
userbackend/
├── app.js                              ← Bootstrap (45 lines)
├── routes.js                           ← Module route registration
├── config/
│   ├── dataSource-db.js                ← Sequelize (separate instance)
│   ├── associations.js                 ← User backend model associations
│   ├── digitalOceanConfig.js
│   └── razorpay.js
├── middlewares/
│   └── index.js                        ← Helmet, Morgan, CORS, compression
├── api_modules/                        ← Feature modules
│   ├── userManagement/
│   │   ├── userAuth/
│   │   │   ├── userModel.js
│   │   │   ├── refreshTokenModel.js
│   │   │   └── authController.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   └── mttAdminRoutes.js
│   │   ├── mttAdmin/
│   │   └── adminPanel/
│   ├── servicesManagement/
│   │   ├── models/
│   │   │   ├── serviceModel.js
│   │   │   ├── userServiceModel.js
│   │   │   └── userSignupServiceModel.js
│   │   └── routes/
│   │       ├── serviceRoutes.js
│   │       └── userServiceRoutes.js
│   ├── otpManagement/
│   ├── businessInformation/
│   ├── payment/
│   │   └── models/coupon.js
│   ├── plans/
│   ├── company/
│   └── GST&HSN/
├── cron/
│   └── autoDebit.js                   ← Auto-debit subscription cron
├── utils/
│   └── logger.js
└── package.json
```

---

## 4. Naming Convention Improvements

| Concern | Legacy Convention | New Convention |
|---|---|---|
| Module folders | `PascalCase` (e.g. `BranchManagament`) | `camelCase` (e.g. `branch/`) |
| File naming | Inconsistent (e.g. `DealerRoute.js`, `branchRoute.js`) | `domain.type.js` (e.g. `branch.routes.js`, `vehicle.controller.js`) |
| Model names | Inconsistent suffixes | `domain.model.js` always |
| Typos | `Heirarchy`, `BranchManagament` | Corrected: `role/`, `branch/` |
| Entry points | `server.js` (root) | `src/server.js` (under `src/`) |
| Config | `config/db.js`, `config/cors.js` | `src/config/database.js`, inline CORS |

## 5. Colocation Pattern (New)

Every feature module in `src/modules/<domain>/` follows a consistent 3-file pattern:

```
<domain>/
├── <domain>.model.js       ← Sequelize model definition only
├── <domain>.controller.js  ← Business logic, no SQL unless via model
└── <domain>.routes.js      ← Route definitions + middleware application
```

This pattern ensures:
- A developer can navigate to any feature in ≤2 steps
- Model changes don't require touching controller or route files
- Routes are kept thin (no inline logic)
