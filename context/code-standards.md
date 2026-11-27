# MEIS — Code Standards

Depends on: `architecture-context.md` (layering), `project-overview.md` (invariants)

## 1. Language and Tooling

- TypeScript `strict: true`, plus `noUncheckedIndexedAccess`, `noImplicitOverride`, `exactOptionalPropertyTypes` (relax only with a documented reason).
- **No `any`.** Use `unknown` + narrowing/Zod. `@ts-expect-error` requires a comment and ticket reference. No `@ts-ignore`.
- ESLint (Next + TypeScript + `eslint-plugin-jsx-a11y` + import rules) and Prettier. CI fails on any warning.
- Path alias `@/` → `src/`.
- Node and package manager versions pinned (`.nvmrc`, `packageManager` field).

## 2. Folder Structure

```
.
├─ prisma/
│  ├─ schema.prisma
│  ├─ migrations/                 # never edit an applied migration
│  └─ seed.ts                     # seeds Admin only (+ optional dev fixtures behind NODE_ENV check)
├─ src/
│  ├─ app/
│  │  ├─ (auth)/signin/ signup/
│  │  ├─ (app)/                   # authenticated shell (sidebar layout)
│  │  │  ├─ dashboard/ projects/ paps/ complaints/ payments/ reports/ users/ audit/
│  │  │  └─ layout.tsx
│  │  ├─ api/                     # route handlers: thin wiring only
│  │  │  ├─ auth/ users/ projects/ paps/ complaints/ payments/
│  │  │  └─ dashboard/ reports/ audit/ health/
│  │  ├─ layout.tsx  globals.css  not-found.tsx  error.tsx
│  ├─ domain/                     # PURE: no Next/Prisma/React imports
│  │  ├─ transitions.ts  payment-guard.ts  project-completion.ts  permissions.ts  money.ts
│  ├─ server/                     # server-only (add `import "server-only"`)
│  │  ├─ auth/        (jwt.ts, session.ts, password.ts, route.ts wrapper)
│  │  ├─ services/    (project.service.ts, pap.service.ts, complaint.service.ts, payment.service.ts, …)
│  │  ├─ queries/     (stats.ts, report-rows.ts, scoped finders)
│  │  ├─ export/      (pdf.ts, csv.ts, xlsx.ts, filename.ts)
│  │  ├─ audit/       (audit.ts)
│  │  ├─ db.ts  env.ts  errors.ts  logger.ts
│  ├─ schemas/                    # Zod schemas shared by API + forms (no server imports)
│  ├─ components/
│  │  ├─ ui/                      # shadcn/ui primitives (generated; minimal edits)
│  │  ├─ common/                  # StatusBadge, DataTable, ConfirmDialog, PageHeader, EmptyState…
│  │  └─ features/<domain>/       # project/, pap/, complaint/, payment/, report/, dashboard/, audit/
│  ├─ hooks/                      # useAuth, useProjects, … (TanStack Query wrappers)
│  ├─ lib/                        # api-client.ts, format.ts (RWF/date), utils.ts, query-keys.ts
│  ├─ types/                      # DTO types inferred from schemas
│  └─ proxy.ts                    # (or middleware.ts per installed Next version) redirects only
├─ tests/
│  ├─ unit/  integration/  e2e/  fixtures/  helpers/
├─ docs/                          # the six spec .md files
├─ .env.example  .editorconfig  eslint.config.mjs  prettier.config.mjs  vitest.config.ts  playwright.config.ts
```

Rules: colocate a feature's components under `components/features/<domain>`; no barrel files that create import cycles; one exported primary symbol per file where practical.

## 3. Naming and Style

| Item | Convention |
|---|---|
| Files/folders | `kebab-case` (`pap-form.tsx`, `payment.service.ts`); route folders follow Next conventions |
| React components, types, enums | `PascalCase` |
| Functions, variables | `camelCase`; booleans read as questions (`isPaid`, `hasOpenComplaints`) |
| Constants | `UPPER_SNAKE_CASE` only for true constants/env keys |
| Prisma models | `PascalCase` singular; enum values `UPPER_SNAKE_CASE` |
| API JSON fields | `camelCase` |
| Audit `action` | `ENTITY_VERB` e.g. `PAP_CREATED`, `COMPENSATION_CHANGED`, `COMPLAINT_RESOLVED` |

- Prefer named exports; default exports only where Next requires (`page.tsx`, `layout.tsx`).
- Prefer small pure functions; avoid files > ~300 lines and functions > ~50 lines without reason.
- Comments explain **why**, not what. Business rules cite the ID (`// INV-1`, `// A-05`).

## 4. Layering Rules (enforced by lint)

1. Route handlers: `route({ auth, roles, body, query, handler })` only — **no business logic**.
2. Services own transactions, policy checks, domain-rule calls, and audit writes.
3. `domain/` is pure and 100% unit-tested.
4. Only `server/**` imports Prisma; client components never import `server/**`.
5. DTO mapping is explicit: never return a Prisma entity directly. Use `select`/mappers; never expose `passwordHash`.
6. Authorization (`projectScope`, `assertCanMutateProject`) is applied in **every** query/service touching project-owned data, including search, dashboard, reports, exports.

## 5. Validation

- Zod schemas in `src/schemas/*`, reused by API (`safeParse`) and forms (resolver).
- Validate body, query, and path params. Coerce query numbers/dates explicitly. Strip unknown keys (`.strict()` for mutations).
- Domain-specific: `affectedAreaSqm > 0`; `affectedUpi` required; amounts non-negative with ≤ 2 decimals; national ID, phone, account number formats validated with documented regexes in `schemas/common.ts` (confirm Rwanda formats with the district).
- Reason strings required for: compensation amount change, PAP cancellation, project cancellation, complaint rejection/resolution.

## 6. Error Handling

```ts
// src/server/errors.ts
export class AppError extends Error {
  constructor(public code: ErrorCode, public status: number, message: string, public details?: unknown) { super(message); }
}
export class ValidationError extends AppError {}          // 400
export class UnauthenticatedError extends AppError {}     // 401
export class ForbiddenError extends AppError {}           // 403
export class NotFoundError extends AppError {}            // 404 (also used to hide cross-project resources)
export class ConflictError extends AppError {}            // 409
export class BusinessRuleViolation extends AppError {     // 422
  constructor(message: string, public violations: { rule: string; message: string }[]) { super("BUSINESS_RULE_VIOLATION", 422, message, { violations }); }
}
```

- The `route()` wrapper maps `ZodError` → 400, `AppError` → its status, Prisma `P2002` → 409, `P2025` → 404, anything else → 500 with a generic message + `requestId`. Log the real error server-side (redacted).
- **Never** swallow errors or return `200` with an error body. Never leak stack traces, SQL, or internals.
- Business-rule failures must be **actionable**: e.g. `"Payment cannot be marked PAID: sector signature is missing; finance review is not APPROVED."`
- Client: the API client throws typed `ApiError`; mutations surface toasts + inline field errors; query errors render an error state with retry (never a blank screen). Add `error.tsx` boundaries per route group.

## 7. Transactions and Audit Pattern

```ts
export async function transitionPayment(user: AuthUser, id: string, input: TransitionInput) {
  return prisma.$transaction(async (tx) => {
    const payment = await lockPaymentWithPap(tx, id);               // FOR UPDATE
    assertCanMutateProject(user, payment.project);                 // INV-4/9, A-04
    assertTransition(paymentTransitions, payment.status, input.to);
    if (input.to === "PAID") {
      const ctx = await loadPaymentGuardContext(tx, payment);
      const violations = evaluatePaymentGuard(ctx);                // domain/payment-guard.ts (INV-1, A-05)
      if (violations.length) throw new BusinessRuleViolation("Payment cannot be marked PAID", violations);
    }
    const updated = await tx.payment.update({ where: { id }, data: { status: input.to, paidAt: input.to === "PAID" ? new Date() : null } });
    if (input.to === "PAID") await tx.pap.update({ where: { id: payment.papId }, data: { status: "PAPID" as never } }); // use PapStatus.PAID
    await audit.write(tx, { actor: user, action: "PAYMENT_STATUS_CHANGED", entityType: "Payment", entityId: id,
      projectId: payment.projectId, previousValue: { status: payment.status }, newValue: { status: updated.status },
      description: `Payment ${id} changed ${payment.status} → ${updated.status}`, reason: input.notes });
    return toPaymentDto(updated, user);
  });
}
```

Rules: no mutation without audit where the PRD lists it as auditable; audit inside the same transaction; never fire-and-forget; no `await` of external I/O inside a transaction.

## 8. Money, Dates, Formatting

- Money: Prisma `Decimal`; compute with `decimal.js` (Prisma's type) — **never** `number` arithmetic on currency. Serialize as string. Display via one helper `formatRwf()` (`Intl.NumberFormat("en-RW", { style: "currency", currency: "RWF", maximumFractionDigits: 0 })`).
- Dates: store UTC; display via one helper in `Africa/Kigali`; API uses ISO-8601. Date-only fields (valuation date) are handled as dates, not timestamps, to avoid off-by-one-day bugs.
- Status labels come from a single mapping module (`lib/status-labels.ts`) so dashboard, records, and reports match (PRD §11.5).

## 9. Security Coding Rules

- No secrets in code, logs, or client bundles; only `NEXT_PUBLIC_*` is client-exposed and nothing sensitive uses it.
- Check authorization **before** loading detail data where possible; return 404 for out-of-scope resources.
- Never log request bodies for auth routes; redact configured keys in the logger.
- No `dangerouslySetInnerHTML` without sanitization and review. Escape CSV formula-leading characters.
- Rate-limit sign-in and sign-up.
- Run dependency audit in CI; review new dependencies (license, maintenance, size) before adding.

## 10. Database and Prisma

- Schema changes only via `prisma migrate dev` → committed migration → reviewed SQL. Never `db push` against shared/prod databases. Never edit applied migrations.
- Hand-written SQL (triggers, CHECKs) lives in migrations with explanatory comments.
- Avoid N+1: use `include/select` deliberately; paginate; use `groupBy` for stats.
- Use one Prisma client singleton (`server/db.ts`).
- `$queryRaw` allowed only with tagged templates (parameterized) and a review comment.

## 11. Testing

**Tools (assumed):** Vitest (unit/integration), Testing Library (components), Playwright (E2E), `@axe-core/playwright` (a11y). Integration tests run against a **real PostgreSQL** (Docker/Testcontainers) with migrations applied — do not mock Prisma for business-rule tests.

| Level | Scope | Target |
|---|---|---|
| Unit | `domain/**`, formatters, schemas, export formatters | ≥ 95% lines in `domain/` |
| Integration | Services + route handlers against test DB | Every invariant and permission cell |
| Component | Forms, DataTable, StatusBadge, role-conditional UI | Key states: loading/empty/error/success |
| E2E | Critical journeys (Section 11.2) | Run in CI on PR to `main` |

### 11.1 Mandatory test cases (map to PRD acceptance criteria)

- **Auth:** valid sign-in; wrong password/email message; duplicate email 409; ADMIN role rejected on sign-up; password not in any response; unauthenticated redirect; authenticated user blocked from `/signin`.
- **Access:** Editor ↔ unassigned project denied (page + API + search + dashboard + export); Viewer every mutating endpoint denied; only Admin manages users/audit.
- **Payment:** PAID blocked per missing signature (3 cases), missing council/finance approval, open complaint, amount > approved; PAID stores `paidAt`; beneficiary snapshot unchanged after PAP edit; FAILED/CANCELLED not counted as completed.
- **Complaints:** RESOLVED/REJECTED cannot transition; appeal creates linked child; parent untouched; chain visible.
- **Completion:** blocked by unpaid eligible PAP; blocked by open complaint; allowed with excluded (cancelled+reason) PAP; non-Admin denied; audit entry exists.
- **Audit:** entry for each listed event; compensation change stores previous/new; UPDATE/DELETE on AuditLog fails at DB level.
- **Reports:** filtered export excludes filtered-out rows; Editor export scoped; CSV BOM + escaping + formula neutralization; XLSX has 4 sheets; PDF page numbers; filename pattern; dashboard totals == report totals.
- **Atomicity:** forced failure mid-transaction leaves no partial state.

### 11.2 E2E journeys

1. Admin seeds → creates project → assigns Editor. 2. Editor registers PAP → valuation → council → signatures → finance → payment PAID. 3. Complaint → resolve → appeal. 4. Admin completes project. 5. Viewer read-only walk-through. 6. Export all three formats.

Test hygiene: deterministic fixtures, no shared mutable state between tests, no sleeping — use proper awaits.

## 12. Git and PR Guidelines

**Branching:** trunk-based. `main` is always releasable and protected (no direct pushes, required checks, ≥ 1 review). Short-lived branches (< 3 days ideal):
`feat/<scope>-<short-desc>`, `fix/…`, `chore/…`, `docs/…`, `refactor/…`, `test/…`.

**Commits:** Conventional Commits — `feat(payments): block PAID when sector signature missing`. Types: `feat fix refactor test docs chore build ci perf`. One logical change per commit; imperative mood; reference milestone/task ID (`M6-T03`) in body or PR.

**PR rules:**
- Small, single-purpose PRs (aim < 400 changed lines excluding generated/migrations).
- Title in Conventional Commit format. Link the progress-tracker task(s).
- Must include tests for behavior changes and note migrations explicitly.
- Squash-merge.

**PR template checklist:**
```
## What / Why
## Related tasks (progress-tracker IDs) / PRD refs (FR-xx, INV-x)
## Changes
## Migration? (Y/N — SQL reviewed, backward-safe?)
## Authorization impact (roles/scope reviewed?)
## Audit impact (events added/changed?)
## Screenshots (UI) / a11y notes
## Verification
- [ ] typecheck  - [ ] lint  - [ ] unit/integration  - [ ] e2e (if flows changed)  - [ ] build
## Risks / rollback
```

**CI gates (required to merge):** install with frozen lockfile → `prisma validate` → typecheck → lint → unit+integration (with Postgres service) → build → E2E smoke → dependency audit (non-blocking warn → blocking for high/critical).

**Review checklist:** server-side authz present? scope applied? audit written in same tx? invariants intact? no PII in logs? errors actionable? a11y respected? tests meaningful? migration safe?