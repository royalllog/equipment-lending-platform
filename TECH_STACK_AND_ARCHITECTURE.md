# Tech Stack, Architecture & Engineering Blueprint

**Project:** Community Equipment Lending and Rental Management Platform (Problem Statement M1)  
**Course:** 23CSE311 Software Engineering  
**Source of Truth:** [problemstatement.md](./problemstatement.md)  
**Audience:** Development team (5 engineers), reviewers/evaluators, and future maintainers adapting this platform for real-world deployments.

---

## 1. Executive Summary & Problem Understanding

This is **not** a basic CRUD inventory app. Reading [problemstatement.md](./problemstatement.md) carefully, the real engineering complexity sits in **correctness under concurrency, financial reproducibility, immutable auditability, and physical-to-digital custody tracking**:

| Core Requirement | Why It Is Technically Hard | Engineering Implication |
| :--- | :--- | :--- |
| **Conflict-free reservations** | Overlapping time windows under simultaneous requests | Must enforce exclusion constraints at the **database level**, not only in app code |
| **Append-only lending ledger** | Physical custody must never show two borrowers holding one unit; history must stay auditable | Immutable event table + transactional state projection (single source of truth) |
| **Configurable fee engine** | Daily/weekly rates, grace periods, late-fee caps, historical policy changes | Integer minor-unit money (`BIGINT`), immutable pricing policy snapshot per confirmed rental |
| **Payment verification & reconciliation** | Webhooks retry, users double-tap, deposits may be partially deducted | Server-side signature verification, idempotency keys, reconciled ledger entries |
| **Automated waitlists** | Exclusive time-limited holds must expire and advance without racing direct bookings | Transactional job queue + row-level locking + DB timestamp expiry checks |
| **QR checkout/return + manual fallback** | Damaged/missing labels must never bypass validation | Signed/opaque unit codes; single unified backend validation pipeline |
| **Condition & maintenance records** | Before/after photos, damage deductions, blocking loans on items in repair | Object storage via presigned URLs + maintenance state enforced in ledger |
| **Reuse & service life reporting** | SDG 12.5 requires honesty about what the data actually proves | Report completed loans, repairs, and retirements — **never** claim avoided waste/purchases |

### Real-World Alignment & Scale Strategy

The architecture below is designed as a **Modular Monolith in a TypeScript Monorepo**:
- **Today (5-person semester MVP):** Fast to build, runs locally with one `docker compose up`, zero unnecessary infrastructure (no Kafka, no Kubernetes, no microservices, no separate Redis cluster required for MVP).
- **Tomorrow (real-world community library, university, makerspace, or commercial rental chain):** Clean module boundaries, strict relational invariants, adapter interfaces for payments/notifications/storage, and documented horizontal scale-up triggers mean the system grows without a rewrite.

---

## 2. High-Level System Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Applications"]
        Mobile["Mobile App (React Native + Expo) - Borrowers & Managers"]
        Web["Admin Web Dashboard (React + Vite) - Admins & Operations"]
    end

    subgraph Backend["Backend Modular Monolith (Node.js + NestJS + Fastify)"]
        API["REST API (OpenAPI 3.1) - Auth, RBAC, Validation, Rate Limiting"]
        Modules["Domain Modules: Catalogue, Reservations, Ledger, Pricing, Payments, Waitlist, Maintenance, Reports"]
        Worker["Background Worker (pg-boss) - Hold Expiry, Reminders, Overdue, Outbox"]
    end

    subgraph Data["Data & Storage Layer"]
        PG[("PostgreSQL 16 - Ledger, GiST Constraints, pg-boss Queue, Transactional Outbox")]
        S3[("Object Storage - Cloudflare R2 (Prod) / MinIO (Local) - Photos & Media")]
    end

    subgraph External["External Services (Behind Adapters)"]
        Pay["Payment Gateway (Sandbox -> Live) - Razorpay / Stripe"]
        Push["Push Notifications - Expo Push (FCM / APNs)"]
        Email["Email Provider - Resend (Prod) / Mailpit (Local)"]
    end

    Mobile -->|"HTTPS JSON + JWT"| API
    Web -->|"HTTPS JSON + JWT"| API
    Mobile -->|"Presigned PUT/GET URLs"| S3
    Web -->|"Presigned PUT/GET URLs"| S3
    API --> Modules
    Modules --> PG
    Worker --> PG
    Modules -->|"Presign & Metadata"| S3
    Modules -->|"Create Order / Verify"| Pay
    Pay -->|"Signed Webhook (Idempotent)"| API
    Worker --> Push
    Worker --> Email
```

### Why a Modular Monolith (and NOT Microservices)?

For a 5-person team and even a mid-sized real-world rental organization:
- **Strong ACID transactions across domains** (e.g., claiming a waitlist hold creates a reservation, appends a ledger event, snapshots pricing, and schedules expiry **atomically** in one PostgreSQL transaction). Microservices would force distributed sagas and 3× the bug surface.
- **Single deployment & unified observability** while preserving strict module boundaries so any heavy module (e.g., reporting or notifications) can be extracted later if needed.
- **Zero network hops** between internal domain services and far fewer DevOps failure modes.

---

## 3. Complete Technology Stack & Justification

### 3.1 Summary Stack Table

| Layer | Selected Technology | Local Dev Equivalent | Why This Choice (Short) |
| :--- | :--- | :--- | :--- |
| **Language** | **TypeScript 5.x (strict mode)** | Same | One language across API, Mobile, Web, and shared contracts |
| **Monorepo** | **pnpm Workspaces + Turborepo** | Same | Fast installs, cached builds, shared types/schemas/fee logic |
| **Mobile App** | **React Native + Expo (managed workflow)** | Expo Go / Dev Client | Single iOS+Android codebase, built-in camera QR scanning & push notifications |
| **Web Dashboard** | **React 18/19 + Vite + Tailwind CSS + shadcn/ui** | Vite Dev Server | Fast SPA admin portal; no duplicated SSR/BFF layer alongside the REST API |
| **Web Data & UI** | **TanStack Query + TanStack Table + Recharts** | Same | Caching, server-paginated inventory/ledger tables, operational & reuse charts |
| **Backend API** | **Node.js 22 LTS + NestJS (Fastify adapter)** | Same | Clear module architecture, DI, RBAC guards, OpenAPI generation, high throughput |
| **Validation / Contracts** | **Zod** (`packages/contracts`) | Same | Runtime validation + static types shared across backend, mobile, and web |
| **Database** | **PostgreSQL 16** (+ `btree_gist`) | Docker Compose | Unmatched relational integrity, exclusion constraints, ACID ledger, `FOR UPDATE` |
| **ORM / Queries** | **Drizzle ORM + raw SQL migrations** | Same | Type-safe SQL, clean control over transactions, triggers, GiST & reporting queries |
| **Jobs & Outbox** | **pg-boss** (PostgreSQL-backed queue) | Same | Transactional job enqueueing with no Redis required; retries, cron & delayed holds |
| **Payments** | **Razorpay Test Mode** (via `PaymentGateway` adapter) | Sandbox API + Webhook tunnel | Strong UPI/card fit for India; adapter keeps **Stripe** drop-in compatible |
| **QR & Labels** | **`qrcode` + `@media print` / `@react-pdf/renderer`** | Same | Vector SVG/PNG labels with opaque unit tokens + printable multi-label sheets |
| **Object Storage** | **Cloudflare R2** (S3-compatible) | **MinIO** (Docker) | Zero egress fees, presigned URLs keep large photos out of API & DB |
| **Auth & Security** | **JWT + rotating refresh tokens + Argon2id** | Same | Zero vendor lock-in, works offline/locally, full RBAC (`BORROWER`/`MANAGER`/`ADMIN`) |
| **Notifications** | **Expo Push + Resend (Email)** | Expo + **Mailpit** (Docker) | Reliable reminders, overdue alerts, waitlist offers via transactional outbox |
| **Testing** | **Vitest + Testcontainers + Playwright + Maestro** | Same | Real PostgreSQL tests for concurrency/GiST constraints + UI/mobile smoke tests |
| **API Docs** | **OpenAPI 3.1 (Swagger UI) + Bruno** | Same | Auto-generated contracts, interactive testing, git-friendly API collections |
| **Code Quality** | **ESLint + Prettier (or Biome) + Husky + lint-staged** | Same | Consistent formatting and static checks across 5 developers |
| **CI/CD** | **GitHub Actions** | Local scripts | Automated typecheck, lint, tests (incl. Postgres container), and builds |
| **Logging & Errors** | **Pino + Sentry + OpenTelemetry hooks** | Console pretty logs | Structured JSON logs, request correlation IDs, crash tracking on mobile/web/API |
| **Hosting (Prod)** | **Vercel/CF Pages (Web) + Railway/Fly.io/Render (API) + Neon/RDS (PG) + EAS (Mobile)** | Docker Compose | Affordable for MVP, clean migration path to AWS/GCP for enterprise |

---

### 3.2 Detailed Rationale, Trade-Offs & Real-World Alternatives

#### A. Language & Monorepo — TypeScript + pnpm Workspaces + Turborepo
- **Why:** With 5 developers splitting mobile, web, and backend, **contract drift** (wrong enum value, mismatched date format, duplicated fee calculation) is the #1 productivity killer. A shared `packages/contracts` package gives end-to-end compile-time safety and lets the fee engine preview exact pricing identically on mobile/web/backend (while the server remains authoritative).
- **Trade-off:** Requires discipline around strict `tsconfig` and keeping Node-only dependencies out of shared packages.
- **Alternative considered:** Polyglot (Flutter + Spring Boot/Django). Stronger if the team already knows Java/Python deeply, but splits skill sets and forces manual OpenAPI codegen to stay in sync.

#### B. Mobile App — React Native + Expo
- **Why:** Borrowers and managers both need a mobile experience (`problemstatement.md`). Expo gives:
  - `expo-camera`: reliable QR/barcode scanning + photo capture at checkout/return.
  - `expo-image-manipulator`: client-side photo compression before uploading to object storage (crucial on weak campus/library cellular connections).
  - `expo-notifications`: push notifications for waitlist offers and overdue reminders.
  - `expo-secure-store`: encrypted storage for refresh tokens (never `AsyncStorage` for secrets!).
  - **One codebase** for Android and iOS, and instant device testing during demos.
- **Trade-off:** Slightly larger app binary than pure native Kotlin/Swift; negligible for this domain.
- **Real-world upgrade path:** EAS Build produces store-ready APK/AAB/IPA binaries; EAS Update enables OTA fixes for non-native changes; offline checkout queue (SQLite) can be added if a warehouse has dead zones.
- **Alternative considered:** Flutter (equally capable technically; React Native wins here because the team shares TypeScript & React with the web dashboard).

#### C. Web Management Dashboard — React + Vite + Tailwind CSS + shadcn/ui
- **Why:** The dashboard is an authenticated operations console (inventory, reservations, policy editor, maintenance queue, financial reconciliation, printable QR sheets, reuse reports). It does **not** need SEO SSR. A Vite SPA paired with **TanStack Query**, **TanStack Table**, and **Recharts** builds instantaneously, deploys to a free CDN, and cleanly consumes the same REST API as the mobile app.
- **Trade-off:** No server-side rendering for public discovery pages.
- **Real-world upgrade path:** If a public SEO-indexed equipment catalogue is needed later, add a lightweight Next.js/Astro storefront consuming the exact same read-only catalogue endpoints.

#### D. Backend API — Node.js 22 LTS + NestJS (Fastify Adapter)
- **Why:** The domain has 9–10 interacting bounded contexts. NestJS enforces modular structure, dependency injection, centralized exception handling, RBAC guards, middleware, and testability — preventing a 5-person Express codebase from collapsing into a messy `routes.js`. The Fastify adapter gives noticeably lower latency and memory overhead than Express while remaining compatible with the NestJS ecosystem.
- **Trade-off:** Slightly more boilerplate (modules/controllers/services) than plain Fastify or Express. Worth it immediately once >3 engineers work in parallel.
- **Alternative considered:** Django REST Framework or Spring Boot. Both are great for relational domains, but lose the shared TypeScript contracts and single-language velocity with React/Expo.

#### E. Database & Data Access — PostgreSQL 16 + Drizzle ORM
- **Why PostgreSQL 16 is non-negotiable for this problem:**
  1. **`btree_gist` + `EXCLUDE USING gist`:** Mathematically prevents two overlapping confirmed reservations for the same equipment unit even under 100 concurrent requests.
  2. **Database triggers & permissions:** Can physically block `UPDATE`/`DELETE` on `lending_ledger_events`, guaranteeing an append-only ledger even against buggy code.
  3. **`SELECT ... FOR UPDATE` & row-level locking:** Safely serializes checkout, return, and waitlist-offer claim operations.
  4. **Rich aggregations & window functions:** Powers financial reconciliation and period-scoped reuse/repair/retirement reports directly in SQL without dragging millions of rows into Node.js.
  5. **JSONB:** Stores immutable pricing policy snapshots cleanly alongside normalized foreign keys.
- **Why Drizzle ORM:** Generates predictable, readable SQL with zero hidden query-engine overhead, first-class transaction support, easy raw SQL for GiST/triggers, and fast cold starts.
- **Alternative considered:** MongoDB (poor fit — lacks native range-exclusion constraints and multi-entity ledger ergonomics); Prisma (good alternative if the team strongly prefers Prisma's schema DSL, though complex SQL/triggers still need raw SQL migrations).

#### F. Background Jobs & Reminders — `pg-boss` + Transactional Outbox
- **Why:** This platform needs:
  - Delayed jobs: **expire a waitlist offer** at `expires_at` and automatically promote the next eligible borrower.
  - Scheduled jobs: **return reminders** (e.g., 24h before due), **overdue alerts**, daily reconciliation checks.
  - Reliable notifications: **transactional outbox** ensures a reservation confirmation isn't dropped if the email/push API has a momentary outage.
- **Why `pg-boss` over Redis + BullMQ for MVP:**
  - Runs directly inside PostgreSQL using `SKIP LOCKED`.
  - **Eliminates dual-write bugs:** inserting a waitlist offer and scheduling its expiry job happen in the **same ACID transaction**.
  - One fewer service to host, pay for, monitor, and debug.
- **Real-world upgrade path:** Keep job handlers thin and behind a `JobScheduler` interface. If job throughput exceeds ~500 jobs/sec or you need complex DAG workflows, swap to **BullMQ + Redis** (or Temporal) without touching domain logic.

#### G. Payments — Razorpay Test Mode (Primary) behind a `PaymentGateway` Adapter
- **Why:** Great fit for sandbox testing with cards, UPI, and netbanking workflows, clear webhook events, and clean HMAC-SHA256 verification. Wrapping it in a `PaymentGateway` interface (`createIntent`, `verifySignature`, `fetchPaymentStatus`, `normalizeWebhookEvent`) means **Stripe** can be plugged in with zero changes to fee/reconciliation logic.
- **Note from problem statement:** Real financial transactions and automated gateway refunds are explicitly out of scope; deposit settlements may be simulated as ledger entries (`DEPOSIT_HELD`, `DEPOSIT_DEDUCTED`, `DEPOSIT_RELEASED`).

#### H. Object Storage — Cloudflare R2 (Prod) / MinIO (Local)
- **Why:** Storing checkout/return condition photos inside PostgreSQL bloats backups and destroys query performance. Routing image uploads through the Node.js API wastes RAM and bandwidth. Using **S3-compatible presigned URLs**:
  1. Client asks API for an upload slot (`POST /media/presign`).
  2. Client compresses the image and uploads directly to R2/MinIO.
  3. Client submits the inspection with the resulting `object_key` + `sha256` hash.
  4. API validates ownership/content-type/size metadata and records it immutably.
- **Real-world upgrade path:** Swap endpoint credentials to AWS S3 with lifecycle policies (e.g., archive old inspection photos to Glacier after 2 years).

#### I. Authentication & Authorization — Self-Contained JWT + Rotating Refresh Tokens + Argon2id
- **Why:** Cleanly supports 3 distinct roles (`BORROWER`, `MANAGER`, `ADMIN`), works identically in local Docker and cloud production with zero third-party auth fees or outages, and demonstrates real security fundamentals.
  - Access token: short-lived (15 min) signed JWT.
  - Refresh token: opaque random token stored hashed in DB (`auth_sessions`) so stolen tokens/logout revoke immediately; rotated on every use with reuse detection.
  - Passwords: **Argon2id** (OWASP recommended).
- **Real-world upgrade path:** Add an OIDC/SAML adapter (Google Workspace, Microsoft Entra, campus SSO) when deploying inside a university or enterprise.

#### J. Testing Strategy — Vitest + Testcontainers + Playwright + Maestro
- **Why Testcontainers matters more than usual here:** Mocking PostgreSQL hides every bug that matters in this project (overlapping `tstzrange` exclusions, trigger rejections on ledger updates, `FOR UPDATE` race conditions). Testcontainers spins up a real PostgreSQL 16 Docker container during CI and integration tests.
- **Required automated concurrency tests:**
  - Two simultaneous reservations for the same unit & overlapping dates → **exactly 1 succeeds, 1 returns `409 Conflict`**.
  - Two borrowers simultaneously claiming a waitlist hold (or hold claim racing direct booking) → **exactly 1 succeeds**.
  - Duplicate payment webhook replay (same `event_id` sent 5 times concurrently) → **recorded once, zero double credit**.
  - Checkout attempt using QR vs. manual code on a unit flagged `IN_MAINTENANCE` → **both rejected with identical validation error**.

---

## 4. Core Domain Architecture (The Hard Parts Done Right)

### 4.1 Append-Only Lending Ledger & Derived Custody

Every custody/availability/condition transition writes an immutable event row to `lending_ledger_events`. Updates and deletes are blocked at the database layer.

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE: UNIT_COMMISSIONED
    AVAILABLE --> RESERVED: RESERVATION_CONFIRMED
    AVAILABLE --> HOLD_OFFERED: WAITLIST_OFFER_CREATED
    HOLD_OFFERED --> RESERVED: WAITLIST_OFFER_ACCEPTED
    HOLD_OFFERED --> AVAILABLE: WAITLIST_OFFER_EXPIRED / DECLINED
    RESERVED --> AVAILABLE: RESERVATION_CANCELLED
    RESERVED --> CHECKED_OUT: CHECKED_OUT (QR or Manual)
    AVAILABLE --> CHECKED_OUT: WALK_IN_CHECKED_OUT (QR or Manual)
    CHECKED_OUT --> OVERDUE: OVERDUE_MARKED (past due + grace)
    CHECKED_OUT --> RETURNED_INSPECTING: RETURNED
    OVERDUE --> RETURNED_INSPECTING: RETURNED
    RETURNED_INSPECTING --> AVAILABLE: INSPECTION_PASSED
    RETURNED_INSPECTING --> MAINTENANCE_REQUIRED: MAINTENANCE_FLAGGED
    AVAILABLE --> MAINTENANCE_REQUIRED: MAINTENANCE_FLAGGED
    MAINTENANCE_REQUIRED --> IN_MAINTENANCE: MAINTENANCE_STARTED
    IN_MAINTENANCE --> AVAILABLE: REPAIRED_RETURNED_TO_SERVICE
    IN_MAINTENANCE --> RETIRED: UNIT_RETIRED
    RETIRED --> [*]
```

**Design Rule (Single Source of Truth + Fast Reads):**
- `lending_ledger_events` = **immutable source of truth** (PostgreSQL trigger raises an exception on `UPDATE` or `DELETE`).
- `equipment_units.current_status` and `current_loan_id` = **transactional read projection**, updated *only* inside the same database transaction as the ledger append.
- A **partial unique index** guarantees mathematically that one unit can never have two active loans:
  ```sql
  CREATE UNIQUE INDEX uniq_one_active_loan_per_unit
    ON loans (equipment_unit_id)
    WHERE status IN ('CHECKED_OUT', 'OVERDUE');
  ```

### 4.2 Conflict-Free Reservations (Database-Enforced)

Do **not** rely on `if (noOverlap) { insert() }` — that breaks under concurrent requests. Enforce it directly inside PostgreSQL:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE reservations (
  id                UUID PRIMARY KEY,
  equipment_unit_id UUID NOT NULL REFERENCES equipment_units(id),
  borrower_id       UUID NOT NULL REFERENCES users(id),
  rental_period     TSTZRANGE NOT NULL,
  status            TEXT NOT NULL CHECK (status IN (
                      'HOLD_OFFERED', 'CONFIRMED', 'CANCELLED',
                      'FULFILLED', 'EXPIRED'
                    )),
  policy_snapshot   JSONB NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT no_overlapping_active_reservations
    EXCLUDE USING gist (
      equipment_unit_id WITH =,
      rental_period WITH &&
    )
    WHERE (status IN ('HOLD_OFFERED', 'CONFIRMED'))
);
```

- **Note on buffer time:** If an organization requires cleaning/inspection turnaround time (e.g., 2 hours between rentals), expand the range upper bound by the configured buffer policy (`[start, end + buffer)`) when checking and persisting.
- **Note on unit vs. SKU booking:** Borrowers browse catalogue items (e.g., "Cordless Drill 18V") and the reservation allocator assigns an available **physical unit** (`DRL-0042`) inside the same transaction so the GiST constraint protects actual physical inventory.

### 4.3 Configurable Fee Engine & Reproducible Monetary Calculations

1. **No floating-point math ever:** Store every monetary amount as **`BIGINT` minor units** (e.g., paise for `INR`, cents for `USD`) plus explicit `currency` (`CHAR(3)` ISO 4217).
2. **Immutable policy snapshots:** On reservation confirmation, copy the exact active pricing rules (`daily_rate_minor`, `weekly_rate_minor`, `grace_period_minutes`, `late_fee_per_day_minor`, `late_fee_cap_minor`, `deposit_minor`, `billing_strategy`, `tax_rate_bps`, `policy_version_id`) into `reservations.policy_snapshot` (JSONB) and link to `pricing_policies`.
3. **Pure deterministic calculation function** in `packages/contracts`:
   - `calculateRentalQuote(policySnapshot, startAt, endAt)`
   - `calculateLateFee(policySnapshot, dueAt, returnedAt)` (respecting grace period & maximum cap)
   - Zero hidden `Date.now()` calls — timestamps are passed explicitly so every historical invoice can be reproduced identically years later and unit-tested deterministically.
4. **Free lending support:** Policies with `daily_rate_minor = 0`, `weekly_rate_minor = 0`, `deposit_minor = 0` flow through the **exact same engine** with zero special-case hacks (`FREE` vs `PAID` is simply a policy configuration).

### 4.4 Payment Verification, Idempotency & Reconciliation

```mermaid
sequenceDiagram
    actor B as Borrower (Mobile)
    participant API as Backend API
    participant DB as PostgreSQL
    participant PGW as Razorpay / Stripe (Sandbox)

    B->>API: POST /payments/checkout (reservationId, Idempotency-Key)
    API->>DB: Check idempotency key & authoritative balance
    API->>PGW: Create sandbox order/intent (amount_minor from server)
    API->>DB: Store payment_attempt (PENDING)
    API-->>B: Return gateway order/intent ID (never trust client amount)

    B->>PGW: Complete payment in gateway SDK / test modal
    PGW->>API: POST /webhooks/payments (signed payload + event_id)
    API->>API: Verify HMAC signature (reject if invalid)
    API->>DB: BEGIN -> INSERT webhook_events(event_id) ON CONFLICT DO NOTHING
    alt New Event
        API->>DB: Append payment ledger entry (CAPTURED)
        API->>DB: Recompute balance & confirm reservation if settled
        API->>DB: Enqueue confirmation notification (outbox)
    else Duplicate Event
        API->>DB: No-op (idempotent)
    end
    API->>DB: COMMIT
    API-->>PGW: 200 OK
```

**Reconciliation Invariant (queryable at any time):**
```text
outstanding_minor = total_charges_minor + late_fees_minor + damage_deductions_minor
                  - total_captured_payments_minor - deposit_applied_minor - waivers_minor
```
Every term is summed from immutable financial ledger records (`financial_ledger_entries`), never silently overwritten on a mutable `balance` column.

### 4.5 Automated Waitlist & Exclusive Holds

- Waitlist queue is ordered by `(equipment_type_id, priority DESC, joined_at ASC, id ASC)`.
- When a unit becomes free (return passed inspection, reservation cancelled, or prior offer expired/declined):
  1. Lock the unit and the head eligible waitlist entry using `SELECT ... FOR UPDATE SKIP LOCKED`.
  2. Verify no existing `CONFIRMED` reservation overlaps the requested window (respecting existing reservations!).
  3. Create a `HOLD_OFFERED` reservation for the offer duration (e.g., 2 hours, configurable).
  4. Atomically schedule a `pg-boss` delayed job `waitlist.expire_offer` for `expires_at`.
  5. Enqueue a push + email notification via the transactional outbox.
- When a borrower taps **Accept**, verify inside a transaction: `offer.status === 'HOLD_OFFERED' && offer.expires_at > now()`. Even if the background job is slightly delayed, an expired hold can **never** be accepted.
- When declined or expired, mark offer `DECLINED`/`EXPIRED`, release the `HOLD_OFFERED` reservation, and immediately promote the next eligible borrower.

### 4.6 QR Code Generation & Unified Identification Pipeline

- **QR payload:** Encode an opaque, non-sequential public URL or token (e.g., `eq:unit:01J...` or signed token) — **never** sensitive PII or raw sequential DB IDs.
- **Label design:** Vector SVG/PNG containing:
  1. High error-correction QR code (`ECL: Q` or `H` — survives scratches/wear on power tools!).
  2. Human-readable short code printed underneath (e.g., `DRL-0042`).
  3. Equipment name + organization name.
- **Printable sheets:** Web admin generates A4/Letter multi-label print grids (CSS `@media print` / PDF) for batch inventory labeling.
- **Identical validation invariant:** Both endpoints/methods feed one domain service:
  ```text
  executeCheckout({ identifier, identificationMethod: 'QR_SCAN' | 'MANUAL', actorId, ... })
  ```
  `identificationMethod` is saved for audit logging only — **never** used to skip eligibility, maintenance, custody, or reservation checks.

### 4.7 Condition Inspections & SDG 12.5 Honest Reuse Reporting

- **Checkout & Return Inspections:** Manager captures condition rating, checklist notes, and compressed photos (uploaded via presigned URLs with SHA-256 hash) linked to the loan & ledger event. Damage deductions write explicit financial ledger entries referencing the inspection record.
- **Maintenance Lock:** Flagging `MAINTENANCE_REQUIRED` immediately prevents lending until a manager/admin records an outcome: `REPAIRED_RETURNED_TO_SERVICE` (with repair cost/notes) or `RETIRED` (with retirement reason).
- **Reuse & Service Life Report (SDG 12.5 Guardrail):**
  - Over any selected date range `[from, to]`, report per unit and aggregate:
    - `completed_loans_count`
    - `repairs_completed_count`
    - `units_returned_to_service_count`
    - `units_retired_count`
    - `avg_service_life_loans_before_repair` (optional operational metric)
  - **Mandatory UI & Export Disclaimer:** Explicitly state that these figures measure *equipment reuse activity, repairs, and retirements* — they do **not** represent measured reductions in waste or avoided purchases.

---

## 5. Recommended Monorepo Structure

Designed so 5 engineers can own clear areas with minimal Git merge conflicts:

```text
equipment-lending-platform/
├── apps/
│   ├── api/                         # NestJS (Fastify) modular monolith + pg-boss worker
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── auth/            # JWT, refresh tokens, RBAC guards
│   │   │   │   ├── catalogue/       # Equipment types, units, search, specs, safety docs
│   │   │   │   ├── reservations/    # GiST-backed booking, conflicts, cancellation
│   │   │   │   ├── ledger/          # Append-only custody events & checkout/return core
│   │   │   │   ├── pricing/         # Configurable policies, snapshots, fee engine adapter
│   │   │   │   ├── payments/        # Razorpay/Stripe adapters, webhooks, reconciliation
│   │   │   │   ├── waitlist/        # Ordered queues, exclusive holds, expiry promotion
│   │   │   │   ├── maintenance/     # Inspections, photos, repairs, retirements
│   │   │   │   ├── notifications/   # Transactional outbox, push/email adapters
│   │   │   │   ├── qr/              # Label generation, opaque tokens, manual lookup
│   │   │   │   └── reports/         # Utilization, overdue, financial, reuse/SDG reports
│   │   │   ├── common/              # Filters, interceptors, logging, idempotency, health
│   │   │   └── db/                  # Drizzle schema, migrations (incl. raw SQL triggers/GiST)
│   │   └── test/                    # Integration & concurrency tests (Testcontainers)
│   ├── web/                         # React + Vite + Tailwind + shadcn/ui Admin Dashboard
│   │   └── src/features/            # Inventory, Reservations, Policies, QR Print, Finance, Reuse
│   └── mobile/                      # React Native + Expo (Borrower & Manager modes)
│       └── src/features/            # Catalogue, Bookings, Waitlist, QR Scan, Inspections
├── packages/
│   ├── contracts/                   # Zod schemas, API DTO types, enums, error codes
│   ├── pricing-engine/              # Pure deterministic fee & late-fee calculator
│   └── config/                      # Shared tsconfig, eslint/biome, prettier configs
├── infra/
│   ├── docker-compose.yml           # PostgreSQL 16 + MinIO + Mailpit (one-command local env)
│   └── scripts/                     # Seed data, backup/restore helpers, smoke checks
├── docs/
│   ├── problemstatement.md          # (or keep at repo root)
│   ├── TECH_STACK_AND_ARCHITECTURE.md
│   ├── adrs/                        # Architecture Decision Records
│   ├── data-model.md                # ERD & constraint specification
│   ├── api-spec.md                  # Endpoint conventions, errors, pagination, idempotency
│   ├── test-plan.md                 # Functional, concurrency, security & UAT matrix
│   └── runbook.md                   # Local setup, deployment, incident & backup steps
├── .github/workflows/ci.yml         # Lint, typecheck, unit, Testcontainers, build
├── package.json
├── pnpm-workspace.yaml
└── turbo.json
```

---

## 6. Non-Functional Requirements (NFRs), Security & Real-World Readiness

### 6.1 Reliability, Integrity & Performance Targets
- **Correctness over speed:** Zero double-bookings, zero duplicate active borrowers, zero double-charged webhook replays, zero float rounding errors.
- **API latency target (p95):** `< 250 ms` for catalogue search & reads; `< 500 ms` for checkout/return/reservation transactions (excluding external gateway calls).
- **Concurrency baseline:** Safely handle 50+ simultaneous requests targeting the same equipment unit without invariant violations.
- **Availability (real-world target):** 99.5%+ for community deployments (single region + automated backups); graceful degradation if email/push provider is temporarily down (via outbox retries).

### 6.2 Security & Compliance Checklist
- [ ] **HTTPS/TLS everywhere** in staging and production; HSTS enabled.
- [ ] **Argon2id password hashing**; refresh tokens stored hashed with rotation & reuse revocation.
- [ ] **Strict RBAC on every route** (default-deny): `BORROWER` cannot read other borrowers' loans/payments; only `MANAGER`/`ADMIN` can check out, return, inspect, or flag maintenance; only `ADMIN` can edit pricing policies, retire units, or issue waivers.
- [ ] **Rate limiting** on auth, webhook, search, and lookup endpoints.
- [ ] **Input validation** via Zod at every controller boundary (strictly strip unknown fields).
- [ ] **Signed webhook verification** using raw request body + constant-time HMAC comparison.
- [ ] **Presigned URL scoping:** strict MIME type (`image/jpeg`, `image/png`, `image/webp`), max file size (e.g., 5 MB), short expiry (5 min), private bucket by default.
- [ ] **Audit trail:** log actor, timestamp, IP/device metadata, and reason for manual ID overrides, policy changes, fee waivers, and unit retirements.
- [ ] **Secrets hygiene:** `.env` gitignored; `.env.example` committed with placeholders only; no API keys or credentials in mobile/web bundles or logs (Pino redaction rules).
- [ ] **Backups & DR:** automated daily PostgreSQL backups + PITR in production; quarterly test restore documented in `docs/runbook.md`.
- [ ] **Data privacy:** collect only needed borrower PII, allow account anonymization without breaking historical ledger referential integrity (soft-deactivate user, retain anonymized financial/loan records for accounting).
- [ ] **Accessibility:** WCAG AA contrast on web dashboard, keyboard-navigable admin tables, clear manual fallback when camera/QR fails on mobile.

---

## 7. Everything Else That Should Be Done (Deliverables & Engineering Artifacts)

To satisfy both **Software Engineering course grading** and **real-world production standards**, create/maintain these artifacts alongside code:

| # | Artifact / Task | Purpose | Priority |
| :- | :--- | :--- | :--- |
| 1 | **SRS / User Story Backlog** | Break [problemstatement.md](./problemstatement.md) into Role-based user stories + Given/When/Then acceptance criteria (link in `README.md`) | Must Have |
| 2 | **Data Model & ERD (`docs/data-model.md`)** | Mermaid `erDiagram` covering users, roles, equipment types/units, policies, reservations, loans, ledger events, financial entries, payments, webhooks, waitlists, inspections, maintenance, outbox | Must Have |
| 3 | **Architecture Decision Records (`docs/adrs/`)** | Short 1-page markdown notes justifying: (1) Modular Monolith, (2) PostgreSQL GiST & Ledger, (3) `pg-boss` vs Redis, (4) Integer Minor Units & Snapshots, (5) Presigned R2 Storage, (6) Razorpay Adapter | Must Have |
| 4 | **API Contract & Error Spec (`docs/api-spec.md` + OpenAPI)** | Standard pagination, ISO-8601 UTC timestamps, RFC 7807 error format, `Idempotency-Key` header rules, Swagger UI hosted at `/docs` | Must Have |
| 5 | **Test Plan & Concurrency Matrix (`docs/test-plan.md`)** | Unit tests (fee engine edge cases, grace periods, caps, leap years/timezones), integration tests (real PG), concurrency stress tests, RBAC negative tests, E2E flows | Must Have |
| 6 | **State Machine & Validation Spec** | Document every legal transition, actor permission, and required precondition (shared across QR & manual flows) | Must Have |
| 7 | **Seed Data & Demo Script (`infra/scripts/`)** | Realistic sample inventory (drills, cameras, projectors, 3D printers), printable QR sheet, overdue loan, active waitlist, pending maintenance, sample payment | Must Have |
| 8 | **Local Setup & Runbook (`docs/runbook.md`)** | 5-minute onboarding (`docker compose up`, migrate, seed, start API/web/mobile), webhook testing (ngrok/cloudflared), troubleshooting, backup/restore | Must Have |
| 9 | **Git Workflow & PR Policy** | Trunk-based / feature branches, PR review requirement (1 reviewer), conventional commits, CI must pass before merge, `CODEOWNERS` | Must Have |
| 10 | **Security & Threat Model Notes** | STRIDE summary covering double-booking races, webhook spoofing, IDOR on loans/photos, QR code enumeration, tampered client amounts | Should Have |
| 11 | **UI/UX Wireframes & Design System** | Figma/low-fi flows for Borrower Booking, Waitlist Offer Acceptance, Manager QR Checkout/Return + Photo Capture, Admin Reconciliation & Reuse Dashboard | Should Have |
| 12 | **CI/CD & Environment Parity** | `.env.example`, `dev` / `staging` / `prod` separation, automated migrations on deploy, smoke health checks | Should Have |
| 13 | **Observability Setup** | Structured logs, `/health` & `/ready` endpoints, Sentry DSNs, alert rules for failed jobs / dead-letter outbox / webhook errors | Should Have |
| 14 | **Real-World Operations Policy Guide** | Template rental agreement, privacy notice, deposit/damage policy wording, SDG 12.5 honest reporting notice | Nice to Have |

### Suggested 5-Person Team Ownership Split

Mapping cleanly onto the 5 team members listed in [README.md](./README.md) (adjust freely based on strengths):

| Track | Primary Modules Owned | Secondary / Support |
| :--- | :--- | :--- |
| **1. Core Domain & Ledger** | DB schema, migrations, GiST constraints, append-only ledger, checkout/return validation, QR tokens | API architecture, Testcontainers concurrency tests |
| **2. Pricing, Payments & Reconciliation** | `pricing-engine` package, policy snapshots, Razorpay/Stripe adapter, webhook verification, financial ledger & reconciliation | Security & idempotency tests |
| **3. Waitlist, Jobs & Notifications** | `pg-boss` worker, waitlist queue & hold expiry, transactional outbox, reminders/overdue alerts, Expo Push & email | Observability & runbook |
| **4. Mobile App (Expo)** | Role-based Borrower & Manager UX, catalogue search, bookings, waitlist claims, QR scanner + manual entry, photo capture | Mobile E2E smoke tests, EAS build |
| **5. Web Dashboard & Reporting** | Admin console (inventory, policies, reservations, maintenance, finance), printable QR sheets, utilization & SDG reuse reports | CI/CD, Docker Compose, seed/demo scripts |

> **Tip:** Everyone reviews PRs across boundaries (especially ledger, payment, and waitlist transitions) so no module becomes a single-person bottleneck.

---

## 8. Phased Implementation Roadmap (Risk-First)

Build the **hard invariants first**, not pretty UI screens on top of fragile data:

1. **Phase 0 — Foundations (Week 1)**
   - Monorepo setup, `docker-compose.yml` (Postgres 16 + MinIO + Mailpit), CI pipeline, `.env.example`.
   - Core ERD, ADRs, OpenAPI skeleton, auth + RBAC (`BORROWER`, `MANAGER`, `ADMIN`).
   - Seed script with realistic catalogue & units.
2. **Phase 1 — Domain Core & Conflict-Free Ledger (Weeks 2–3)**
   - Catalogue & search + safety instructions + equipment photos (presigned URLs).
   - GiST-constrained reservations + `lending_ledger_events` (immutability triggers).
   - QR label generation + unified checkout/return endpoint (`QR_SCAN` / `MANUAL`).
   - Testcontainers integration & concurrency tests passing in CI.
3. **Phase 2 — Fee Engine, Payments & Reconciliation (Weeks 4–5)**
   - Pure `pricing-engine` (daily/weekly, free lending, grace periods, late-fee caps, snapshots).
   - Razorpay sandbox adapter + HMAC webhook verification + idempotency + financial ledger.
   - Deposit simulation (`HELD`, `DEDUCTED`, `RELEASED`) + reconciliation API/view.
4. **Phase 3 — Waitlists, Inspections & Maintenance (Weeks 6–7)**
   - `pg-boss` setup, ordered waitlist queue, exclusive time-limited holds, expiry auto-promotion.
   - Condition inspection flow (compressed mobile photos, notes, damage deductions).
   - Maintenance lock → `REPAIRED_RETURNED_TO_SERVICE` or `RETIRED`.
   - Transactional outbox for confirmations, waitlist offers, reminders, overdue alerts.
5. **Phase 4 — Dashboards, Reporting & Hardening (Weeks 8–9)**
   - Complete Admin Dashboard views + printable QR sticker sheet generator.
   - Operational, financial, utilization, and **SDG 12.5 reuse/repair/retirement reports** (with required disclaimers).
   - E2E tests (Playwright + mobile smoke tests), security review, rate limiting, logging/Sentry.
6. **Phase 5 — Staging Deploy, UAT & Demo Polish (Week 10)**
   - Deploy to staging/prod free-tier cloud, test on real physical phones with printed QR stickers.
   - Dry-run demo script covering race conditions, damaged-QR fallback, overdue fee cap, webhook replay, waitlist expiry, and reuse report.

### Definition of Done (Every Feature PR)
- Input validation via Zod & RBAC guard enforced.
- Database migrations reversible/safe and tested against clean PostgreSQL.
- Unit + integration tests pass (concurrency tests added for any shared-state mutation).
- OpenAPI docs & shared `packages/contracts` updated.
- No secrets, floating-point money, or unlogged state mutations.
- Structured error handling & user-facing loading/error/empty states complete.

---

## 9. Scope Boundaries (from Problem Statement)

| Explicitly **In Scope** | Explicitly **Out of Scope** (Do Not Over-Engineer) |
| :--- | :--- |
| Role-based mobile app (Borrower & Manager) | Actual live financial settlements / real money processing |
| Web Admin Dashboard | Automated payment gateway refunds |
| Free & paid lending policies + snapshots | Peer-to-peer multi-vendor rental marketplace |
| Append-only lending ledger & custody derivation | Delivery / courier / route logistics |
| Sandbox payment gateway + server verification + reconciliation | AI/CV-based automated damage assessment |
| Automated waitlists with exclusive expiring holds | Blockchain / distributed ledger for custody |
| Printable QR labels + mobile scan + manual fallback | Full ERP accounting / tax-filing software |
| Mobile condition photos & maintenance/retirement outcomes | Claiming measured waste or purchase avoidance (SDG 12.5) |
| Notifications, operational/financial reports, reuse reports | Native-only separate Swift + Kotlin codebases |

---

## 10. Student MVP → Real-World Scale-Up Path

| Concern | Current Scenario (MVP / Small Library) | Real-World Growth (Multi-Site / Enterprise) |
| :--- | :--- | :--- |
| **Compute** | Single NestJS API + `pg-boss` worker container | Auto-scaled stateless API replicas + dedicated worker fleet (ECS / Cloud Run / K8s) |
| **Database** | Managed PostgreSQL 16 (single primary + daily backups) | RDS/Aurora Multi-AZ + read replicas for reporting + PITR + table partitioning on ledger events |
| **Jobs** | `pg-boss` in PostgreSQL | BullMQ + Redis Cluster (or Temporal) if throughput demands |
| **Search** | PostgreSQL `tsvector` + GIN indexes + trigram fuzzy match | Meilisearch / Typesense / OpenSearch for 100k+ SKU catalogues |
| **Payments** | Razorpay Test Mode (deposit simulation) | Live Razorpay/Stripe keys, automated refunds, multi-currency, payout webhooks |
| **Auth** | JWT + rotating refresh tokens + Argon2id | Add SSO (OIDC/SAML for universities/enterprises), MFA for Admins, SCIM |
| **Storage** | Cloudflare R2 / MinIO | S3/R2 with CDN, AV scan lambda on uploads, Glacier lifecycle archival |
| **Observability** | Pino JSON logs + Sentry + `/health` | OpenTelemetry Collector → Grafana/Tempo/Loki or Datadog + SLO alerting |
| **Multi-tenancy** | Single organization (`organization_id` column ready!) | Enforce `organization_id` via PostgreSQL Row-Level Security (RLS) for SaaS mode |
| **Offline Mobile** | Online-first with graceful retry & image compression | Local SQLite outbox queue for warehouse checkouts with zero connectivity |

> **Architectural Pro-Tip:** Include `organization_id` (and `location_id` for branches/labs) on core tables from **Day 1**. Adding them now costs almost nothing and turns a single-library project into a multi-branch or multi-tenant SaaS platform later without painful migrations.
