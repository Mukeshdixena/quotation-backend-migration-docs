# Quotation Management System — Backend Migration & Redesign

> **Version:** 2.0.0 · **Last Updated:** March 2026 · **Status:** Production

---

## 📖 Overview

This documentation covers the **complete migration and redesign** of the Quotation Management backend — from a legacy monolithic Express.js server (`quotation-management-backend`) to a modern, two-service architecture consisting of:

| Service | Repository Folder | Purpose |
|---|---|---|
| **Main Backend** | `backend/` | Core quotation, vehicle, finance, import, admin logic |
| **User Backend** | `userbackend/` | User lifecycle, authentication, subscription, OTP |

The redesign was driven by the need for **scalability**, **separation of concerns**, **maintainability**, and the introduction of production-grade infrastructure (Redis, BullMQ, Socket.IO, Swagger, S3 multipart uploads).

---

## 📂 Documentation Index

| File | Description |
|---|---|
| [architecture.md](./architecture.md) | High-level system design — old vs new, component diagrams |
| [structure.md](./structure.md) | Folder & code structure comparison, naming conventions |
| [database.md](./database.md) | Schema design, model definitions, indexing, associations |
| [backend-split.md](./backend-split.md) | Why two services? Responsibilities, communication, sync |
| [api.md](./api.md) | Route inventory, endpoint design (old vs new), Swagger |
| [performance.md](./performance.md) | Caching, BullMQ workers, connection pooling, optimizations |
| [code-quality.md](./code-quality.md) | Refactoring strategies, standards, error handling |
| [features.md](./features.md) | New features, enhancements, removed capabilities |
| [migration-impact.md](./migration-impact.md) | Benefits, trade-offs, measurable improvements |
| [challenges.md](./challenges.md) | Problems faced, solutions, key technical decisions |
| [future-scope.md](./future-scope.md) | Roadmap, extensibility, planned improvements |

---

## 🏁 Quick Start

### Main Backend (`backend/`)
```bash
cd backend
cp .env.example .env          # fill in DB, Redis, S3, JWT values
npm install
npm run dev                   # starts on PORT (default: 3000)
```

### CSV Import Worker (separate process)
```bash
cd backend
node worker/index.js          # or: pm2 start worker/index.js --name csv-worker
```

### User Backend (`userbackend/`)
```bash
cd userbackend
cp .env.example .env          # fill in DB, JWT, Razorpay values
npm install
npm run dev                   # starts on PORT (e.g. 4000)
```

---

## 🌐 Live Endpoints (After Deployment)

| Environment | Main Backend | User Backend |
|---|---|---|
| Staging | `https://staging.quotationmanage.com` | `https://userbackend.mediatechtemple.com` |
| API Docs | `/api-docs` (Swagger UI) | — |

---

## 🔑 Key Technologies

| Layer | Technology |
|---|---|
| Runtime | Node.js (v18+) |
| Framework | Express.js v4 (Main) / Express.js v5 (User) |
| ORM | Sequelize v6 |
| Database | MySQL 8 |
| Queue | BullMQ + Redis (ioredis) |
| Real-time | Socket.IO v4 |
| Storage | DigitalOcean Spaces (S3-compatible) |
| Auth | JWT (jsonwebtoken) |
| API Docs | Swagger / OpenAPI 3.0 |
| Validation | Zod (Main Backend) |
| Logging | Winston |
| Process Manager | PM2 (production) |

---

## 📌 Legacy System Reference

The original monolithic backend is preserved at `quotation-management-backend/` for reference. It is **deprecated** and should not receive new feature development.

> See [architecture.md](./architecture.md) for a side-by-side comparison.
