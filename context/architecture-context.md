# MEIS — Architecture Context

Depends on: `project-overview.md` (invariants INV-*, assumptions A-*)

## 1. Architectural Principles

1. **PostgreSQL is the single source of truth** (INV-5). No cache, no derived store.
2. **Authorization is enforced on the server**, in services/policies, never only in the UI or proxy (INV-4, INV-9).
3. **Business rules live in a pure domain layer**, not in route handlers or React components.
4. **Every mutation is one DB transaction** containing the change **and** its audit record (INV-10, INV-6).
5. **Dashboards and reports share one query layer** so numbers cannot diverge.
6. **Modular monolith.** One Next.js app, clear internal module boundaries. No microservices.
7. Prefer explicit, boring, verifiable code over clever abstractions.

## 2. Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js 16 (App Router) + React 19 | Route Handlers for REST API; Server Components where useful |
| Language | TypeScript (strict) | |
| Styling | Tailwind CSS 4 | CSS-first config via `@theme` |
| UI | shadcn/ui + Base UI, Lucide React | |
| Database | PostgreSQL | |
| ORM | Prisma | Migrations via `prisma migrate` |
| Auth | JWT, `bcryptjs` (cost ≥ 12) | **Assumed:** `jose` for sign/verify |
| Validation | **Assumed:** Zod | Shared by API and forms |
| Client data | **Assumed:** TanStack Query | Server state only |
| Forms | **Assumed:** react-hook-form + `@hookform/resolvers/zod` | |
| PDF | jsPDF + jsPDF-AutoTable | Server-side generation (A-14) |
| Excel | `xlsx` + `xlsx-js-style` | Write-only; never parse untrusted spreadsheets with it |
| Logging | **Assumed:** pino (JSON) with redaction | |
| Tests | **Assumed:** Vitest, Testing Library, Playwright, axe | |
| Lint/format | ESLint, Prettier | |
| Package manager | **Assumed:** pnpm | |

> Version note: Next.js 16, React 19, Tailwind 4 and Prisma evolve quickly (e.g., async `params`, `proxy.ts` replacing `middleware.ts`, Prisma config/adapter changes). **Check the official docs for the installed version before using an API from memory.** Pin exact versions in `package.json` and commit the lockfile.

## 3. System Context

```mermaid
flowchart LR
  U[Browser: Admin / Editor / Viewer] -->|HTTPS| N[Next.js App]
  subgraph N[Next.js 16 App - single deployable]
    P[proxy.ts: cheap redirect only] --> UI[App Router pages / RSC]
    UI -->|fetch /api| API[Route Handlers]
    API --> POL[Auth + Policies]
    POL --> SVC[Services]
    SVC --> DOM[Domain rules - pure]
    SVC --> REP[Prisma queries]
  end
  REP --> DB[(PostgreSQL)]
  SVC --> AUD[Audit writer - same tx]
  AUD --> DB
```

No outbound integrations in R1 (no banks, no ID systems, no object storage).

## 4. Layering and Dependency Rules

```
Route Handler  →  (parse + authenticate + validate)
      ↓
Policy         →  (can this user do this to this resource?)
      ↓
Service        →  (orchestrate: load, check domain rules, write, audit — in one tx)
      ↓
Domain         →  (pure functions: state machines, guards; no I/O)
Repository/Prisma → only called from services/queries
```

Allowed imports (enforce with ESLint `no-restricted-imports`):

- `components/**`, `app/**/page.tsx` must **not** import `@/server/**` or Prisma.
- `domain/**` imports nothing from Next, Prisma, or React.
- Route handlers contain **no business logic** beyond wiring.
- Only `server/**` imports `@prisma/client`.

## 5. Authentication and Authorization

### 5.1 Session

- `POST /api/auth/signin` verifies bcrypt hash, returns user DTO, sets `meis_session` cookie (`httpOnly; Secure; SameSite=Lax; Path=/; Max-Age=28800`) containing a JWT with claims `sub` (user ID), `email`, `role`, `iat`, `exp` (PRD: user ID, email, role).
- `GET /api/auth/me` validates the JWT, **re-reads the user from the DB** (role and `isActive` are authoritative; the JWT role is advisory), returns the DTO. The client calls it on load to restore session.
- `POST /api/auth/signout` clears the cookie.
- `POST /api/auth/signup` creates EDITOR/VIEWER only (Zod enum rejects ADMIN), does **not** sign in, returns 201. Duplicate email → 409.
- Admin is created only by `prisma db seed` using `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD`.
- Sign-in throttling: per IP+email in a DB table or in-process limiter (no Redis in R1). Generic error messages (no user enumeration).

### 5.2 Request pipeline (every protected route handler)

```ts
export const POST = route({
  auth: "required",
  roles: ["ADMIN", "EDITOR"],            // coarse gate
  body: createPapSchema,                 // Zod
  handler: async ({ user, body, params }) =>
    papService.create(user, params.projectId, body), // fine-grained policy inside
});
```

`route()` wrapper: resolves user from cookie → loads DB user → role gate → Zod parse → handler → error mapping → response envelope.

### 5.3 Authorization helpers (single implementation, reused by APIs, dashboards, reports, search)

- `projectScope(user)` → Prisma `where` fragment: Admin/Viewer `{}`; Editor `{ assignedEditorId: user.id }`.
- `assertCanMutateProject(user, project)` → Editor must be assigned; Viewer always denied; project status must permit mutation (A-04).
- Unauthorized cross-project access returns **404** (not 403) to avoid leaking existence; role violations return 403.

### 5.4 proxy.ts / middleware

Used only to redirect unauthenticated users to `/signin` and authenticated users away from `/signin`, `/signup`. **Never treat it as an authorization boundary.** Real checks happen in handlers/services.

## 6. Data Model

### 6.1 Entity relationship overview

```mermaid
erDiagram
  User ||--o{ Project : creates
  User |o--o{ Project : "assigned editor"
  Project ||--o{ Pap : has
  Project ||--o{ ProjectCouncilReview : has
  Project ||--o{ ProjectFinanceReview : has
  Project ||--o{ ProjectPaymentReview : has
  Project ||--o{ Complaint : has
  Project ||--o{ Payment : has
  Pap ||--o{ CouncilReview : has
  Pap ||--o{ FinanceReview : has
  Pap ||--o{ Complaint : has
  Pap ||--o{ Payment : has
  Complaint |o--o{ Complaint : "appeal (parent)"
  User ||--o{ AuditLog : acts
```

### 6.2 Prisma schema (authoritative sketch — refine during M0, keep semantics)

```prisma
enum Role                 { ADMIN EDITOR VIEWER }
enum ProjectStatus        { DRAFT PENDING ACTIVE APPROVED COMPLETED CANCELLED }
enum PapStatus            { DRAFT NOT_YET_PAID COUNCIL_REVIEW FINANCE_PROCESSING PAID FAILED CANCELLED }
enum PaymentStatus        { PENDING PAID FAILED CANCELLED }
enum CouncilDecision      { PENDING APPROVED REVISION_NEEDED REJECTED }
enum FinanceDecision      { PENDING APPROVED DECLINED REVISION_NEEDED }
enum ComplaintCategory    { LAND_ISSUE VALUATION_ISSUE OWNERSHIP_ISSUE PAYMENT_ISSUE OTHER }
enum ComplaintStatus      { SUBMITTED UNDER_REVIEW RESOLVED REJECTED }
enum VerificationStatus   { PENDING VERIFIED REJECTED }              // A-17
enum CivilStatus          { SINGLE MARRIED DIVORCED WIDOWED OTHER }  // A-17
enum PropertyType         { RESIDENTIAL AGRICULTURAL COMMERCIAL INDUSTRIAL MIXED OTHER } // A-17

model User {
  id           String   @id @default(cuid())
  email        String   @unique
  name         String
  passwordHash String
  role         Role
  isActive     Boolean  @default(true)
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
  createdProjects  Project[] @relation("ProjectCreator")
  assignedProjects Project[] @relation("ProjectEditor")
  auditLogs    AuditLog[]
}

model Project {
  id               String   @id @default(cuid())
  name             String
  location         String
  description      String?
  budget           Decimal  @db.Decimal(18, 2)
  deadline         DateTime
  status           ProjectStatus @default(DRAFT)
  createdById      String
  assignedEditorId String?
  completedById    String?
  completedAt      DateTime?
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt
  createdBy        User  @relation("ProjectCreator", fields: [createdById], references: [id])
  assignedEditor   User? @relation("ProjectEditor", fields: [assignedEditorId], references: [id])
  paps             Pap[]
  complaints       Complaint[]
  payments         Payment[]
  councilReviews   ProjectCouncilReview[]
  financeReviews   ProjectFinanceReview[]
  paymentReviews   ProjectPaymentReview[]
  @@index([status])
  @@index([assignedEditorId])
  @@index([name])
  @@index([location])
}

model Pap {
  id                 String @id @default(cuid())
  projectId          String
  // owner
  ownerName          String
  ownerNationalId    String
  ownerPhone         String?
  ownerEmail         String?
  civilStatus        CivilStatus
  // beneficiary
  beneficiaryName         String
  beneficiaryNationalId   String
  beneficiaryPhone        String?
  beneficiaryEmail        String?
  beneficiaryRelationship String
  // land
  affectedUpi        String
  affectedAreaSqm    Decimal @db.Decimal(14, 2)   // > 0 (CHECK)
  propertyType       PropertyType
  sector             String
  cell               String
  village            String
  landRegistration   String?
  landDescription    String?
  // compensation
  status             PapStatus @default(DRAFT)
  compensationAmount Decimal? @db.Decimal(18, 2)
  valuationDate      DateTime?
  valuationComments  String?
  cancellationReason String?
  // verification
  landVerification        VerificationStatus @default(PENDING)
  landVerifiedById        String?
  landVerifiedAt          DateTime?
  titleVerification       VerificationStatus @default(PENDING)
  titleVerifiedById       String?
  titleVerifiedAt         DateTime?
  idVerification          VerificationStatus @default(PENDING)
  idVerifiedById          String?
  idVerifiedAt            DateTime?
  // signatures (independent, separately auditable)
  ownerSigned    Boolean   @default(false)
  ownerSignedAt  DateTime?
  cellSigned     Boolean   @default(false)
  cellSignedAt   DateTime?
  sectorSigned   Boolean   @default(false)
  sectorSignedAt DateTime?
  createdById String
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  project         Project @relation(fields: [projectId], references: [id])
  councilReviews  CouncilReview[]
  financeReviews  FinanceReview[]
  complaints      Complaint[]
  payments        Payment[]
  @@index([projectId, status])
  @@index([affectedUpi])
  @@index([ownerName])
  // DB CHECKs (raw SQL in migration): affectedAreaSqm > 0; compensationAmount >= 0;
  // ownerSigned => ownerSignedAt IS NOT NULL (same for cell/sector)
}

model CouncilReview {            // PAP-level
  id String @id @default(cuid())
  papId String
  reviewDate DateTime
  reviewerName String
  decision CouncilDecision
  feedback String?
  approvedAmount Decimal? @db.Decimal(18, 2)   // CHECK: only when decision = APPROVED
  createdById String
  createdAt DateTime @default(now())
  pap Pap @relation(fields: [papId], references: [id])
  @@index([papId, createdAt])
}

model FinanceReview {            // PAP-level
  id String @id @default(cuid())
  papId String
  reviewDate DateTime
  reviewerName String
  decision FinanceDecision
  reason String?
  approvedAmount Decimal? @db.Decimal(18, 2)   // stored separately from valuation
  createdById String
  createdAt DateTime @default(now())
  pap Pap @relation(fields: [papId], references: [id])
  @@index([papId, createdAt])
}

model ProjectCouncilReview  { id String @id @default(cuid()) projectId String reviewDate DateTime reviewerName String decision CouncilDecision feedback String? approvedAmount Decimal? @db.Decimal(18,2) createdById String createdAt DateTime @default(now()) project Project @relation(fields:[projectId], references:[id]) @@index([projectId, createdAt]) }
model ProjectFinanceReview  { id String @id @default(cuid()) projectId String reviewDate DateTime reviewerName String decision FinanceDecision reason String? approvedAmount Decimal? @db.Decimal(18,2) createdById String createdAt DateTime @default(now()) project Project @relation(fields:[projectId], references:[id]) @@index([projectId, createdAt]) }
model ProjectPaymentReview  { id String @id @default(cuid()) projectId String decision PaymentStatus notes String? createdById String createdAt DateTime @default(now()) project Project @relation(fields:[projectId], references:[id]) @@index([projectId, createdAt]) }
// (Expand to multi-line in the real schema; one-lined here for brevity.)

model Complaint {
  id          String @id @default(cuid())
  projectId   String
  papId       String
  category    ComplaintCategory
  description String
  status      ComplaintStatus @default(SUBMITTED)
  resolution  String?
  resolvedById String?
  resolvedAt  DateTime?
  parentComplaintId String?
  createdById String
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  project Project @relation(fields: [projectId], references: [id])
  pap     Pap     @relation(fields: [papId], references: [id])
  parent  Complaint?  @relation("Appeals", fields: [parentComplaintId], references: [id])
  appeals Complaint[] @relation("Appeals")
  @@index([projectId, status])
  @@index([papId])
  @@index([parentComplaintId])
}

model Payment {
  id        String @id @default(cuid())
  projectId String
  papId     String
  // beneficiary SNAPSHOT — copied at creation, never updated (INV-8)
  beneficiaryName       String
  beneficiaryNationalId String
  beneficiaryPhone      String?
  beneficiaryEmail      String?
  bankName      String
  accountNumber String
  amount        Decimal @db.Decimal(18, 2)
  paymentCode   String?
  status        PaymentStatus @default(PENDING)
  paidAt        DateTime?          // CHECK: status = PAID => paidAt NOT NULL
  notes         String?
  createdById   String
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  project Project @relation(fields: [projectId], references: [id])
  pap     Pap     @relation(fields: [papId], references: [id])
  @@index([projectId, status])
  @@index([papId])
}

model AuditLog {
  id            String   @id @default(cuid())
  actorId       String
  action        String             // e.g. PAP_CREATED, COMPENSATION_CHANGED, PAYMENT_STATUS_CHANGED
  entityType    String             // "Pap" | "Project" | "Complaint" | ...
  entityId      String
  projectId     String?            // for filtering/scoping
  previousValue Json?
  newValue      Json?
  description   String
  reason        String?
  createdAt     DateTime @default(now())
  actor         User @relation(fields: [actorId], references: [id])
  @@index([entityType, entityId])
  @@index([projectId, createdAt])
  @@index([actorId, createdAt])
  @@index([createdAt])
}
```

### 6.3 Database-level safeguards (defense in depth)

Add in a raw-SQL migration:

```sql
-- Audit immutability (INV-6)
CREATE OR REPLACE FUNCTION audit_log_immutable() RETURNS trigger AS $$
BEGIN RAISE EXCEPTION 'audit_log is append-only'; END; $$ LANGUAGE plpgsql;
CREATE TRIGGER audit_log_no_update BEFORE UPDATE OR DELETE ON "AuditLog"
  FOR EACH ROW EXECUTE FUNCTION audit_log_immutable();
-- Also: REVOKE UPDATE, DELETE, TRUNCATE ON "AuditLog" FROM <app_role>;

-- Payment signature guard (INV-1, minimal DB backstop)
-- Trigger on Payment BEFORE INSERT OR UPDATE: if NEW.status = 'PAID' then require the
-- PAP's ownerSigned AND cellSigned AND sectorSigned to be true, else RAISE EXCEPTION.

-- Complaint terminal immutability (INV-3)
-- Trigger on Complaint BEFORE UPDATE: if OLD.status IN ('RESOLVED','REJECTED') RAISE EXCEPTION.
```

Application code enforces the full rule set (A-05) with friendly messages; triggers are the backstop that makes bypass impossible.

### 6.4 Enforced invariants matrix

| Invariant | App layer | DB layer |
|---|---|---|
| INV-1 payment guard | `domain/payment-guard.ts` in tx | Trigger (signatures) |
| INV-2 completion | `domain/project-completion.ts`, locks project row | — |
| INV-3 complaint terminal | Transition map | Trigger |
| INV-4 Editor scope | `projectScope()` + `assertCanMutateProject()` | — |
| INV-6 audit append-only | Only `audit.write()` inserts | Trigger + REVOKE |
| INV-7 amount-change audit | PAP update requires `reason` when amount changes | — |
| INV-8 snapshot | Payment update schema omits beneficiary fields | — |

## 7. State Machines

Define once in `src/domain/transitions.ts` as typed maps; services call `assertTransition(machine, from, to)`.

```ts
export const projectTransitions: Record<ProjectStatus, ProjectStatus[]> = {
  DRAFT: ["PENDING", "CANCELLED"],
  PENDING: ["ACTIVE", "CANCELLED"],
  ACTIVE: ["APPROVED", "CANCELLED"],
  APPROVED: ["COMPLETED", "CANCELLED"],
  COMPLETED: [],
  CANCELLED: [],
};
export const complaintTransitions: Record<ComplaintStatus, ComplaintStatus[]> = {
  SUBMITTED: ["UNDER_REVIEW", "REJECTED"],
  UNDER_REVIEW: ["RESOLVED", "REJECTED"],
  RESOLVED: [],
  REJECTED: [],
};
export const paymentTransitions: Record<PaymentStatus, PaymentStatus[]> = {
  PENDING: ["PAID", "FAILED", "CANCELLED"],
  FAILED: ["PENDING", "CANCELLED"],
  PAID: [],
  CANCELLED: [],
};
```

PAP transitions follow `project-overview.md` §6.3; `PAID` is writable only by the payment service.

## 8. API Boundaries

### 8.1 Conventions

- Base path `/api`, JSON only, UTF-8. REST nouns; state changes via explicit `POST …/transition` actions.
- Success: `{ "data": …, "meta"?: { page, pageSize, total } }`. Error: `{ "error": { "code", "message", "details"?, "requestId" } }`.
- Status codes: 200/201, 400 validation (`VALIDATION_ERROR`), 401 (`UNAUTHENTICATED`), 403 (`FORBIDDEN`), 404, 409 (`CONFLICT`, e.g. duplicate email), 422 (`BUSINESS_RULE_VIOLATION` with machine-readable `details.violations[]`), 500 (`INTERNAL`).
- List endpoints: `?q=&status=&year=&page=&pageSize=&sort=field&dir=asc|desc`. Sort fields are allow-listed per resource. Max `pageSize` 100.
- Money serialized as **strings** (`"1250000.00"`); dates as ISO-8601 UTC.
- Never return `passwordHash`. DTO mappers use explicit field selection. Viewer DTOs mask IDs/accounts (A-03).

### 8.2 Endpoints

| Area | Method + Path | Roles |
|---|---|---|
| Auth | `POST /auth/signup`, `POST /auth/signin`, `POST /auth/signout`, `GET /auth/me` | public / any |
| Users | `GET /users`, `GET /users/:id`, `PATCH /users/:id/role` | Admin |
| Projects | `GET /projects`, `POST /projects` | list: all roles (scoped); create: Admin |
| | `GET /projects/:id`, `PATCH /projects/:id` | read: scoped; edit: Admin |
| | `PUT /projects/:id/editor`, `DELETE /projects/:id/editor` | Admin |
| | `POST /projects/:id/transition` `{to, reason?}` (incl. complete, cancel, approve) | Admin |
| Project reviews | `GET/POST /projects/:id/council-reviews`, `…/finance-reviews`, `…/payment-reviews` | read: scoped; write: Admin |
| PAPs | `GET /projects/:projectId/paps`, `POST /projects/:projectId/paps` | Admin, Editor(assigned) write |
| | `GET /paps` (cross-project search, scoped) | all |
| | `GET /paps/:id`, `PATCH /paps/:id` | write: Admin, Editor(assigned) |
| | `PATCH /paps/:id/signatures`, `PATCH /paps/:id/verification` | Admin, Editor(assigned) |
| | `POST /paps/:id/transition` | Admin, Editor(assigned) |
| PAP reviews | `GET/POST /paps/:id/council-reviews`, `GET/POST /paps/:id/finance-reviews` | read: scoped; write: Admin, Editor |
| Complaints | `GET /complaints`, `GET /complaints/:id` | scoped read |
| | `POST /paps/:id/complaints` | Admin, Editor |
| | `POST /complaints/:id/transition` `{to, resolution?}` | Admin, Editor |
| | `POST /complaints/:id/appeals` | Admin, Editor |
| Payments | `GET /payments`, `GET /payments/:id` | scoped read |
| | `POST /paps/:id/payments`, `PATCH /payments/:id` (non-beneficiary fields) | Admin, Editor |
| | `POST /payments/:id/transition` `{to, paidAt?, notes?}` | Admin, Editor (guarded) |
| Dashboard | `GET /dashboard/stats` | all (scoped) |
| Reports | `GET /reports` (JSON, paginated), `GET /reports/export?format=pdf|csv|xlsx&…filters` | scoped; Viewer per A-03 |
| Audit | `GET /audit?entityType=&entityId=&actorId=&from=&to=&page=` | Admin |

No `DELETE` endpoints for business records in R1 (except unassigning an Editor).

## 9. Key Data Flows

### 9.1 Mark payment PAID

```
POST /payments/:id/transition {to: "PAID"}
 → route(): authenticate → DB user → role gate → Zod
 → paymentService.transition():
     BEGIN TX
       SELECT payment + pap + project FOR UPDATE (lock pap row)
       policy: Editor assigned? project status ACTIVE/APPROVED?
       assertTransition(paymentTransitions, PENDING → PAID)
       paymentGuard(pap, latestCouncil, latestFinance, openComplaints, payment)
          → violations[] ? throw BusinessRuleViolation(422, violations)
       update payment (status=PAID, paidAt=now)
       update pap.status = PAID
       audit.write({ PAYMENT_STATUS_CHANGED, previous, new })
     COMMIT
 → 200 { data: payment }
```

### 9.2 Complete project (Admin)

Lock project row → load eligible PAPs (status ≠ CANCELLED-with-reason) → all must be PAID → count complaints in (SUBMITTED, UNDER_REVIEW) must be 0 → set COMPLETED, `completedById/At` → audit. Violations returned as itemized list (which PAPs unpaid, which complaints open).

### 9.3 Appeal

`POST /complaints/:id/appeals` → parent must be RESOLVED/REJECTED (A-12) → create child with `parentComplaintId`, same PAP/project, status SUBMITTED → audit. Parent is never modified.

### 9.4 Dashboard and reports

Both call `src/server/queries/stats.ts` and `src/server/queries/report-rows.ts`, which apply `projectScope(user)` internally. Exports call the same row query with filters, then format (PDF/CSV/XLSX) in `src/server/export/*`. Never re-query with different logic.

### 9.5 Audit

`audit.write(tx, entry)` is the **only** code path inserting `AuditLog`, always inside the caller's transaction. Values are redacted (no password hashes, tokens, full account numbers in descriptions).

## 10. Reporting and Export Design

- Filters: `year` (project `deadline` or `createdAt` year — pick `createdAt`, document in code), workflow status, text search, page, pageSize, sort, direction.
- **PDF:** cover page, executive summary, status summaries, project table, generation date, page numbers (jsPDF + AutoTable).
- **CSV:** UTF-8 **with BOM**, RFC-4180 escaping; neutralize formula injection (prefix cells starting with `= + - @` with `'`).
- **Excel:** Summary, Projects, PAPs, Payments sheets, styled (`xlsx-js-style`).
- Filename: `project_report_YYYY-MM-DD_HHmmss.ext` (Africa/Kigali time).
- Large exports stream or cap rows with a clear message; run server-side, return as attachment with correct `Content-Type`/`Content-Disposition`.
- The `xlsx` package is used for **writing only**; do not parse user-supplied spreadsheets.

## 11. Security Controls

- bcryptjs cost ≥ 12; password never logged or returned.
- JWT secret from env (≥ 32 bytes), `HS256` via `jose`; algorithm pinned on verify.
- CSRF: `SameSite=Lax` cookie, mutations are JSON `POST/PATCH/PUT/DELETE` only, verify `Origin`/`Host` on mutations.
- Security headers via `next.config`: CSP, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors 'none'`, HSTS in production.
- Input validation on **every** route (body, query, params). Prisma parameterization only; raw SQL only in reviewed migrations/queries.
- Logs: structured, redact `password`, `token`, `authorization`, `cookie`, `accountNumber`, national IDs.
- Dependency audit in CI; lockfile committed.

## 12. Configuration (environment variables)

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection (app role with no UPDATE/DELETE on AuditLog) |
| `JWT_SECRET` | JWT signing key |
| `JWT_EXPIRES_IN` | default `8h` |
| `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD` | Admin seeding only |
| `SIGNUP_ENABLED` | default `true` (A-15) |
| `VIEWER_EXPORT_ENABLED` | default `true` (A-03) |
| `LOG_LEVEL`, `NODE_ENV` | Logging/runtime |

Validate env at boot with a Zod schema (`src/server/env.ts`); fail fast. Never commit `.env`; commit `.env.example`.

## 13. Reliability, Performance, Operations

- Server-side pagination and filtering for all lists; indexes per §6.2; aggregate dashboards with grouped queries (`groupBy`), not in-memory loops.
- Transient DB failure: retry idempotent reads once with backoff; show clear error states; never silently swallow.
- Use `Serializable`/row-level locks (`FOR UPDATE`) for payment and completion transitions.
- Migrations: additive and backward-safe when feasible (expand → migrate → contract); review every generated SQL.
- Backups: daily PostgreSQL backup with tested restore; document RPO/RTO with the district.
- Health endpoint `GET /api/health` (DB ping) for hosting probes.
- Deployment target is unspecified: **assume** a Node.js host (container or VPS) with managed PostgreSQL; document final choice in `progress-tracker.md`.