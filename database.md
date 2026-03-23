# Database & Schema Design

## 1. Overview

Both new services use **MySQL 8** via Sequelize v6, but with **separate connection pools** targeting either a shared or distinct schema. The connection is configured with `utf8mb4` charset, IST timezone (`+05:30`), and a generous pool for high-concurrency operations.

```js
// backend/src/config/database.js
pool: {
  max: 20,       // Maximum connections
  min: 0,
  acquire: 60000, // Wait up to 60s before throwing timeout
  idle: 10000,    // Release idle connections after 10s
}
```

Legacy used Sequelize's default pool (max: 5) with no explicit configuration.

---

## 2. Model Inventory — Main Backend

All models are registered and associated centrally in `src/modules/index.js` (241 lines). This ensures all Sequelize associations are defined exactly once before the server starts.

### Domain: User & Auth

| Model | Table | Key Fields |
|---|---|---|
| `User` | `users` | `id`, `user_type` (DEALER/MEMBER/MTT_ADMIN), `name`, `email`, `mobile_no`, `role_id`, `team_id`, `dealer_id`, `plan_id`, `active_plan_end`, `is_trial` |
| `OTP` | `otps` | `id`, `mobile_number`, `otp`, `expires_at` |
| `Role` | `roles` | `id`, `role_name`, `permissions` |
| `Team` | `teams` | `id`, `team_name`, `dealer_id`, `parent_team_id` |
| `RoleVisibility` | `role_visibilities` | `id`, `role_id`, `can_see_role_id`, `member_id` |

### Domain: Vehicle

| Model | Table | Key Fields |
|---|---|---|
| `Vehicle` | `vehicles` | `id`, `vc_code`, `model`, `variant_name`, `color_name`, `fuel_type`, `manufacturing_year`, `ex_showroom_price`, `dealer_id` + all RTO/AMC/TRC fields |
| `Accessory` | `accessories` | `id`, `name`, `dealer_id` |
| `ModelAccessory` | `model_accessories` | `id`, `model_id`, `accessory_id`, `price` |
| `VAS` | `vas` | `id`, `vas_name`, `dealer_id`, `vas_dm_post_gst` |
| `ModelVAS` | `model_vas` | `id`, `model_id`, `vas_id`, `price`, `duration` |
| `InsuranceCompany` | `insurance_companies` | `id`, `InsuranceCompany`, `dealer_id`, `is_self` |
| `ModelInsuranceCompany` | `model_insurance_companies` | `id`, `model_id`, `insurance_company_id`, `insurance_amount` |
| `InsuranceAddon` | `insurance_addons` | `id`, `name`, `dealer_id`, `dm_post_gst` |
| `ModelInsuranceAddon` | `model_insurance_addons` | `id`, `model_id`, `insurance_id`, `insurance_addon_id`, `price` |
| `AddonOffer` | `addon_offers` | `id`, `name`, `dealer_id`, `loyalty_offer_type` |
| `ModelOffer` | `model_offers` | `id`, `model_id`, `offer_id`, `price`, `visible` |
| `MinimumPrice` | `minimum_prices` | `id`, `model_id`, `min_price` |

### Domain: Finance

| Model | Table | Key Fields |
|---|---|---|
| `Payment` | `payments` | `id`, `dealer_id`, `plan_id`, `amount`, `status`, `transaction_id` |
| `Invoice` | `invoices` | `id`, `dealer_id`, `payment_id`, `invoice_number`, `amount` |
| `HPN` | `hpns` | `id`, `dealer_id`, `HPN_Name`, `mobile_no` |
| `ModelHPN` | `model_hpns` | `id`, `model_id`, `hpn_id`, `price` |
| `Deal` | `deals` | `id`, `quotationId`, `dealerId`, `modelId`, `calculation_data` (JSON) |
| `PaymentOffer` | `payment_offers` | `id`, `offer_code`, `discount_percentage`, `valid_until` |
| `PaymentOfferReport` | `payment_offer_reports` | `id`, `OfferId`, `dealerId` |

### Domain: Import / Queue

| Model | Table | Key Fields |
|---|---|---|
| `Job` | `jobs` | `id` (UUID), `status`, `file_name`, `s3_key`, `dealer_id`, `total`, `inserted`, `updated`, `failed`, `errors` (JSON) |
| `Queue` | `queues` | `id` (UUID), `job_id`, `status`, `payload` (JSON), `attempts`, `max_attempts`, `picked_at`, `completed_at`, `error` |
| `StagingImport` | `staging_imports` | `id`, `job_id`, + all CSV column data |

### Domain: Master & Marketing

| Model | Table | Key Fields |
|---|---|---|
| `Brochure` | `brochures` | `id`, `model_id`, `file_url`, `dealer_id` |
| `PriceList` | `price_lists` | `id`, `model_id`, `file_url`, `dealer_id` |
| `GstHsn` | `gst_hsns` | `id`, `hsn_code`, `gst_rate` |
| `GstHsnLog` | `gst_hsn_logs` | `id`, `gst_hsn_id`, `changed_by` |
| `ComparisonModel` | `comparison_models` | `id`, `dealer_id`, `model_name`, `file_url` |
| `Fuel` | `fuels` | `id`, `fuel_name` |
| `SEO` | `seos` | `id`, `page_name`, `title`, `description`, `keywords` |

### Domain: Admin / Support / Notification

| Model | Table | Key Fields |
|---|---|---|
| `Company` | `companies` | `id`, `company_name`, `address`, `email`, `contact` |
| `CompanyLog` | `company_logs` | `id`, `company_id`, `changed_by`, `changes` (JSON) |
| `AutoDeleteSettings` | `auto_delete_settings` | `id`, `dealer_id`, `retention_days`, `is_enabled` |
| `LogoutSetting` | `logout_settings` | `id`, `dealer_id`, `idle_timeout_minutes` |
| `Alert` | `alerts` | `id`, `dealer_id`, `threshold`, `last_alert_at` |
| `Support` | `supports` | `id`, `member_id`, `subject`, `message`, `status` |
| `ContactUs` | `contact_us` | `id`, `name`, `email`, `message` |
| `Notification` | `notifications` | `id`, `dealer_id`, `title`, `message`, `file_url` |

### Domain: Quotation

| Model | Table | Key Fields |
|---|---|---|
| `Quotation` | `quotations` | `id`, `code`, `type` (Cash/Finance), `model_id`, `dealer_id`, `member_id`, `team_id`, `status` (Pending/Rejected/Approved), `availability_status` (pending/booked/ordered/sold), `customer_name`, `customer_mobile_no`, all pricing fields |

---

## 3. Model Inventory — User Backend

| Model | Purpose |
|---|---|
| `User` | User auth & profile (separate schema from main backend) |
| `RefreshToken` | JWT refresh token storage |
| `Service` | Available services (e.g., "Quotation Management") |
| `UserService` | User-to-service subscription mapping |
| `UserSignupService` | Many-to-many join: User ↔ Service |
| `Plans` | Subscription plan definitions |
| `Coupon` | Discount coupons linked to services |

---

## 4. Key Schema Design Decisions

### 4.1 Composite Unique Index on `Vehicle`

```js
// vehicle.model.js
indexes: [
  {
    name: 'idx_vehicle_unique_variant',
    unique: true,
    fields: ['vc_code', 'model', 'variant_name', 'color_name', 'manufacturing_year', 'dealer_id'],
  },
]
```

**Rationale:** The CSV import worker uses this composite index for upsert operations — it detects existing variants by this 6-column combination and updates them rather than inserting duplicates. Without this index, the import would either fail or create duplicate records.

### 4.2 Normalized Master Tables (Accessories, VAS, HPN, Offers)

The legacy system stored accessories, VAS, and insurance data as JSON blobs or denormalized per-model columns. The new design normalizes these into:

```
Accessory (master) ──< ModelAccessory (junction with price) >── Vehicle
VAS (master)       ──< ModelVAS (junction with price)       >── Vehicle
HPN (master)       ──< ModelHPN (junction with price)       >── Vehicle
AddonOffer (master)──< ModelOffer (junction with visible)   >── Vehicle
InsuranceCompany   ──< ModelInsuranceCompany                >── Vehicle
InsuranceAddon     ──< ModelInsuranceAddon                  >── Vehicle + ModelInsuranceCompany
```

**Benefits:**
- Accessories / VAS / HPN defined once per dealer — reused across models
- Price changes on a master automatically reflected on all linked models
- Reduces data duplication significantly

### 4.3 Job/Queue Audit Trail

Two tables track every import job lifecycle:

```
Job (UUID PK)
  status: queued → processing → done | failed | dead
  inserted / updated / failed / errors (JSON)

Queue (UUID PK, FK → Job)
  status: waiting → active → completed | failed | dead
  attempts / max_attempts / picked_at / completed_at / error
  payload (JSON): full job parameters stored for retry
```

This provides full observability into every import operation — retries, errors, and partial successes are all queryable without inspecting BullMQ internals.

### 4.4 Quotation `availability_status` State Machine

```
pending → booked → ordered → sold
```

This four-state field replaced a simple boolean `is_sold`. It enables more granular pipeline tracking for vehicle inventory from initial quote to delivery.

### 4.5 `sequelize.sync({ alter: true })` vs Legacy `{ alter: false }`

| Parameter | Legacy | New |
|---|---|---|
| `alter: false` | Sequelize does NOT alter existing tables | — |
| `alter: true` | — | Sequelize syncs column additions, type changes to existing tables |

The new system uses `alter: true` which enables zero-downtime schema evolution for additive changes (new columns). For destructive changes (column removal), a manual migration is required.

---

## 5. Association Map

```mermaid
erDiagram
    User ||--o{ Quotation : "creates"
    User ||--o{ Vehicle : "owns"
    User ||--|| Plan : "subscribes to"
    User ||--o{ Branch : "has"
    User ||--o{ Payment : "makes"
    User ||--|| Role : "has"
    User ||--o{ Team : "belongs to"

    Quotation }o--|| Vehicle : "references"
    Quotation }o--|| Team : "linked to"

    Vehicle ||--o{ ModelAccessory : "has"
    Vehicle ||--o{ ModelVAS : "has"
    Vehicle ||--o{ ModelHPN : "has"
    Vehicle ||--o{ ModelOffer : "has"
    Vehicle ||--o{ ModelInsuranceCompany : "has"
    Vehicle ||--o{ MinimumPrice : "has"

    ModelInsuranceCompany ||--o{ ModelInsuranceAddon : "has addons"

    Payment ||--o| Invoice : "generates"
    Payment }o--|| Plan : "for plan"

    Job ||--o{ Queue : "tracked by"
    Job ||--o{ StagingImport : "staged in"
```

---

## 6. Migration Strategy

Since `sequelize.sync({ alter: true })` is used, **additive schema changes deploy automatically** on server restart. The migration approach is:

1. **Additive changes** (new column, new table): Deploy code → restart server → Sequelize auto-alters
2. **Destructive changes** (drop column, rename): Write a manual Knex/MySQL migration script in `scripts/`
3. **Data migrations** (backfill, transformation): Standalone scripts in `scripts/` run once after deploy
4. **Index changes**: Require DROP + CREATE INDEX; done manually to avoid Sequelize alter conflicts

> **Note:** The `cleanupIndexes.js` script at the root of the legacy backend was used to manually clean up duplicate/conflicting indexes. This is now handled through explicit `indexes` definitions in each model.
