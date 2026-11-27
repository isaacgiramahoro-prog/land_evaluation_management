# MEIS — Progress Tracker

**Last updated:** 28 Nov 2026
**Source baseline:** `MEIS_PRD.md` v1.0 (27 Nov 2026)
**Current phase:** **M0 — Foundation and Decisions** (not started)
**Overall status:** 🟡 Planning complete, implementation not started

Legend: `[ ]` todo · `[~]` in progress · `[x]` done · `[!]` blocked
Task IDs are stable (`M3-T04`); reference them in commits and PRs. Dates are targets set by the team — **TBD** until the team confirms capacity.

---

## Milestone Roadmap

| # | Milestone | Outcome | PRD refs | Status | Target |
|---|---|---|---|---|---|
| M0 | Foundation and decisions | Repo, tooling, CI, DB, design tokens, assumptions signed off | §10, §15, A-* | 🔵 Current | TBD |
| M1 | Auth, users, access control, audit core | Secure sign-in/up, roles, scoped access, audit writer | FR-01, FR-02, FR-13 (core) | ⚪ | TBD |
| M2 | Projects and assignment | Project CRUD, lifecycle, Editor assignment, search | FR-03 | ⚪ | TBD |
| M3 | PAP registration and verification | PAP/land/valuation records, validations, audit on changes | FR-04 | ⚪ | TBD |
| M4 | Council, finance reviews, signatures | PAP- and project-level reviews; signature tracking | FR-05, FR-06, FR-07 | ⚪ | TBD |
| M5 | Complaints and appeals | Complaint lifecycle, immutable terminal states, appeal chains | FR-08 | ⚪ | TBD |
| M6 | Payments and guards | Payment records, snapshot, PAID guard (app + DB) | FR-09, INV-1 | ⚪ | TBD |
| M7 | Project completion | Admin completion with eligibility checks | FR-10 | ⚪ | TBD |
| M8 | Dashboard | Role-scoped stats and accessible charts | FR-11 | ⚪ | TBD |
| M9 | Search, reports, exports | Filter/sort/paginate; PDF/CSV/XLSX | FR-12 | ⚪ | TBD |
| M10 | Audit viewer, hardening, release | Audit UI, a11y/mobile pass, security review, UAT, release | FR-13, §9, §14 | ⚪ | TBD |

Dependency chain: M0 → M1 → M2 → M3 → (M4, M5 can overlap) → M6 → M7; M8 and M9 can begin after M6 data exists; M10 last.

---

## M0 — Foundation and Decisions  ← CURRENT

**Exit criteria:** app boots, CI green on an empty feature, DB migrates from scratch, Admin seed works, all blocking decisions recorded.

### Decisions (business sign-off)
- [ ] M0-T01 Confirm A-03 Viewer visibility, masking, and export default
- [ ] M0-T02 Confirm A-15 self sign-up vs Admin-approved accounts (`SIGNUP_ENABLED`)
- [ ] M0-T03 Confirm A-05 payment guard rules (council + finance approval, no open complaints, amount ≤ approved)
- [ ] M0-T04 Confirm A-06 PAP exclusion rule and A-07 amount-change policy
- [ ] M0-T05 Confirm A-17 enum values (civil status, property type, verification status)
- [ ] M0-T06 Confirm Rwandan formats: national ID, phone, account number, UPI
- [ ] M0-T07 Decide hosting target, backup policy, and RPO/RTO

### Project setup
- [ ] M0-T10 Initialize Next.js 16 + React 19 + TypeScript strict + Tailwind 4 (pin exact versions, commit lockfile)
- [ ] M0-T11 ESLint (+ jsx-a11y, import-boundary rules), Prettier, `.editorconfig`, `.nvmrc`
- [ ] M0-T12 Folder structure per `code-standards.md` §2; `import "server-only"` guards
- [ ] M0-T13 Env validation (`server/env.ts`) and `.env.example`
- [ ] M0-T14 Prisma + PostgreSQL (local Docker Compose); initial schema from `architecture-context.md` §6
- [ ] M0-T15 Raw-SQL migration: CHECKs and AuditLog immutability trigger; app DB role without UPDATE/DELETE on AuditLog
- [ ] M0-T16 Seed script for Admin (env-driven; refuses to run with default password in production)
- [ ] M0-T17 Vitest + test-DB harness (Testcontainers or CI service); Playwright + axe setup
- [ ] M0-T18 CI pipeline: frozen install → prisma validate → typecheck → lint → test → build
- [ ] M0-T19 Branch protection, PR template, Conventional Commit lint
- [ ] M0-T20 shadcn/ui + Base UI init, Lucide, design tokens (`@theme`), `cn()` helper
- [ ] M0-T21 Core server scaffolding: `route()` wrapper, `AppError` hierarchy, response envelope, pino logger with redaction
- [ ] M0-T22 `domain/transitions.ts` state machines with unit tests

---

## M1 — Auth, Users, Access Control, Audit Core

**Exit criteria:** FR-01/FR-02 acceptance criteria pass; audit writer in use by role changes.

- [ ] M1-T01 Zod auth schemas; password policy (A-16)
- [ ] M1-T02 `POST /auth/signup` (EDITOR/VIEWER only, unique email, no auto sign-in)
- [ ] M1-T03 `POST /auth/signin` (bcrypt ≥ 12, JWT cookie, throttling, generic errors)
- [ ] M1-T04 `GET /auth/me` (DB re-read of role/isActive), `POST /auth/signout`
- [ ] M1-T05 `proxy.ts` redirects (`/signin` ↔ app); `AuthProvider` session restore
- [ ] M1-T06 `projectScope()`, `assertCanMutateProject()`, permission policies + exhaustive unit tests
- [ ] M1-T07 `audit.write(tx, …)` + audit action catalog
- [ ] M1-T08 Users API (Admin): list, role change (audited)
- [ ] M1-T09 UI: sign-in, sign-up, AppShell (collapsible sidebar, mobile drawer), role-filtered nav, Users page
- [ ] M1-T10 Tests: FR-01 and FR-02 acceptance criteria (incl. Viewer mutation denial across routes)

## M2 — Projects and Assignment

- [ ] M2-T01 Project schemas, DTOs, service (create/edit)
- [ ] M2-T02 Editor assignment/reassign/remove (role must be EDITOR; audited)
- [ ] M2-T03 Project transitions API with state machine (Admin; reason on cancel; audited)
- [ ] M2-T04 Project list: server-side search (name/location, case-insensitive), status filter, sort, pagination, role scoping
- [ ] M2-T05 UI: Projects list, ProjectFormDialog, AssignEditorDialog, TransitionDialog, ProjectDetail shell with progress
- [ ] M2-T06 Tests: FR-03 acceptance criteria; Editor cannot create/delete/see unassigned

## M3 — PAP Registration and Verification

- [ ] M3-T01 PAP schemas with validation (UPI required, area > 0, IDs/contacts formats)
- [ ] M3-T02 PAP create/update service (project-status gate A-04; audit; amount change requires reason → INV-7)
- [ ] M3-T03 Verification fields (land, title, ID) with verifier/date
- [ ] M3-T04 PAP list/search/filter (per-project and cross-project) with scoping
- [ ] M3-T05 PAP status transitions (excluding PAID); cancellation reason (A-06)
- [ ] M3-T06 UI: PAP form (sectioned), PapDetail page, masked values for Viewer
- [ ] M3-T07 Tests: FR-04 criteria; PAP creation only in accessible project; audit trail on updates

## M4 — Council, Finance Reviews, Signatures

- [ ] M4-T01 PAP council review service/API (decision, feedback, approved amount rule: only if APPROVED)
- [ ] M4-T02 Revision flow: `REVISION_NEEDED` → PAP editable; feedback retained and visible
- [ ] M4-T03 PAP finance review service/API (approved amount stored separately)
- [ ] M4-T04 Project-level council, finance, payment-review services (Admin)
- [ ] M4-T05 Signature endpoints (owner/cell/sector independent, dates, audited)
- [ ] M4-T06 UI: ReviewTimeline, review dialogs, SignaturePanel
- [ ] M4-T07 Tests: FR-05, FR-06, FR-07 criteria

## M5 — Complaints and Appeals

- [ ] M5-T01 Complaint create (category, description; belongs to one PAP + project)
- [ ] M5-T02 Transition endpoint (UNDER_REVIEW, RESOLVED, REJECTED; resolver/date/resolution required)
- [ ] M5-T03 DB trigger blocking updates of terminal complaints
- [ ] M5-T04 Appeal endpoint (terminal parent only; child linked; parent untouched)
- [ ] M5-T05 UI: ComplaintList/Thread with appeal chain, “File appeal” action, no reopen control
- [ ] M5-T06 Tests: FR-08 criteria incl. DB-level immutability

## M6 — Payments and Guards

- [ ] M6-T01 Payment create with beneficiary snapshot (immutable fields; validation of amount/bank/account)
- [ ] M6-T02 `domain/payment-guard.ts` (signatures + A-05) with exhaustive unit tests
- [ ] M6-T03 Payment transition service (row lock, guard, `paidAt`, PAP → PAID, audit, atomic)
- [ ] M6-T04 DB trigger backstop for signature gating
- [ ] M6-T05 FAILED/CANCELLED semantics and retry path
- [ ] M6-T06 UI: PaymentFormDialog, PaymentGuardChecklist, itemized 422 display, Payments list
- [ ] M6-T07 Tests: FR-09 criteria; concurrency/double-submit; snapshot immutability

## M7 — Project Completion

- [ ] M7-T01 `domain/project-completion.ts` (eligibility, exclusion rule A-06)
- [ ] M7-T02 Complete action (Admin only; lock; itemized blockers; audit with actor)
- [ ] M7-T03 UI: completion dialog listing blockers; progress indicator
- [ ] M7-T04 Tests: FR-10 criteria incl. exception path

## M8 — Dashboard

- [ ] M8-T01 `queries/stats.ts` using `groupBy` with `projectScope` (all FR-11 metrics)
- [ ] M8-T02 `GET /dashboard/stats`
- [ ] M8-T03 UI: StatCards, bar/donut/status-progress charts with labels, values, and table alternative; loading/empty/error states
- [ ] M8-T04 Tests: figures == DB under each role; updates after status changes

## M9 — Search, Reports, Exports

- [ ] M9-T01 `queries/report-rows.ts` (filters: year, status, text; sort; pagination)
- [ ] M9-T02 `GET /reports` JSON + Reports page (filters in URL)
- [ ] M9-T03 CSV export (UTF-8 BOM, escaping, formula neutralization)
- [ ] M9-T04 Excel export (Summary/Projects/PAPs/Payments, styled)
- [ ] M9-T05 PDF export (cover, executive summary, status summaries, project table, date, page numbers)
- [ ] M9-T06 Filename convention; export progress UI, repeat-submit disabled
- [ ] M9-T07 Viewer export flag (A-03) and masking in exports
- [ ] M9-T08 Tests: FR-12 criteria; Editor-scoped exports; totals match dashboard; validate files open correctly

## M10 — Audit Viewer, Hardening, Release

- [ ] M10-T01 Audit API + page (Admin): filters, previous → new diff view
- [ ] M10-T02 Audit immutability verification (app + DB role + triggers)
- [ ] M10-T03 Security review: authz matrix sweep, headers/CSP, rate limits, log redaction, dependency audit
- [ ] M10-T04 Accessibility pass: axe on all routes, keyboard-only and screen-reader checks, contrast
- [ ] M10-T05 Responsive pass (mobile/tablet/desktop), sidebar behavior
- [ ] M10-T06 Performance pass: indexes verified with `EXPLAIN`, large-list pagination, export limits
- [ ] M10-T07 Backup/restore drill; health check; deployment runbook
- [ ] M10-T08 UAT with district stakeholders; defect triage
- [ ] M10-T09 Run PRD §14 quality-gate checklist end to end; production build + lint clean
- [ ] M10-T10 Release tag, seed production Admin, handover docs

---

## PRD §14 Release Gate (tick before release)

- [ ] Authentication and password security
- [ ] Admin / Editor / Viewer authorization
- [ ] Project creation and assignment
- [ ] PAP validation and update history
- [ ] Council and finance review decisions
- [ ] Signature-gated payment behavior
- [ ] Complaint resolution and appeal behavior
- [ ] Project-completion eligibility
- [ ] Dashboard calculations
- [ ] Search, filter, sort, pagination, export behavior
- [ ] Mobile and desktop layouts
- [ ] Keyboard and accessibility behavior
- [ ] PDF, CSV, Excel file validity
- [ ] Audit immutability
- [ ] Production build and lint status

---

## Decision Log

| Date | ID | Decision | Decided by | Notes |
|---|---|---|---|---|
| 28 Nov 2026 | A-01…A-17 | Working assumptions adopted from spec generation | (pending sign-off) | See `project-overview.md` §9 |

## Risks and Blockers

| ID | Risk | Impact | Mitigation | Owner |
|---|---|---|---|---|
| R-1 | Open self sign-up exposes district-wide PAP data to any registrant (Viewer) | High | A-15: `SIGNUP_ENABLED` flag; decide on Admin approval (M0-T02) | TBD |
| R-2 | Payment rules stricter than PRD (A-05) may block real workflows | Medium | Confirm in M0-T03; guard rules centralized in one module | TBD |
| R-3 | Rapid framework changes (Next 16, Prisma, Tailwind 4) cause doc/API drift | Medium | Pin versions; verify against installed docs | TBD |
| R-4 | `xlsx` package maintenance/security posture | Low–Med | Use write-only; evaluate alternatives at M9 | TBD |
| R-5 | Rwandan identifier formats unconfirmed | Low | M0-T06 | TBD |

## Changelog

- **28 Nov 2026** — Initial roadmap and task checklist created from PRD v1.0.