# MEIS — Project Overview

**Product:** Municipal Enterprise Information System for Land Evaluation and Expropriation
**Client:** Nyanza District, Rwanda
**Source of truth for requirements:** `MEIS_PRD.md` v1.0 (baseline, 27 Nov 2026)
**This document:** product scope, goals, features, non-goals, business rules, assumptions
**Related docs:** `architecture-context.md` · `code-standards.md` · `ui-context.md` · `ai-workflow-rules.md` · `progress-tracker.md`

> If this file and the PRD disagree, the PRD wins for business intent. This file wins for resolved assumptions (Section 9), which are decisions made where the PRD was silent or listed open items.

---

## 1. Purpose

MEIS is a secure, internal, web-based system that replaces spreadsheet tracking of land expropriation and compensation. It is a single, auditable record of every Project Affected Person (PAP), land parcel, valuation, council decision, finance decision, signature, complaint, appeal, and payment record for each expropriation project.

MEIS **records** payment status. It never moves money.

## 2. Problems Being Solved

- Project, PAP, valuation, complaint, and payment data are scattered across spreadsheets.
- Progress is hard to summarize or verify.
- Compensation changes lack previous value, new value, reason, and actor.
- No reliable proof that all signatures exist before payment.
- Resolved complaints are reopened or lose appeal history.
- Editors can see projects outside their responsibility.
- Reports are assembled by hand.

## 3. Goals

| ID | Goal | Measurable outcome |
|---|---|---|
| G1 | Centralize project and PAP data | All release-1 entities live in PostgreSQL; no spreadsheet is required for day-to-day work |
| G2 | Digitize PAP registration, land info, valuation | PAP form captures every field in FR-04 with validation |
| G3 | Real-time progress | Dashboard figures match DB records and role filters exactly |
| G4 | Block incomplete/unauthorized payment completion | Payment cannot become PAID unless all guards pass (INV-1) |
| G5 | Preserve complaint and appeal history | Resolved complaints are immutable; appeals form a linked chain |
| G6 | Accurate filtered reports | PDF, CSV, Excel exports respect filters and role visibility |
| G7 | Append-only audit trail | Every auditable event recorded with actor, time, before/after |
| G8 | Role- and assignment-scoped access | Cross-project Editor access and Viewer mutations are denied server-side |

## 4. Users and Roles

| Role | Description | Creation |
|---|---|---|
| **ADMIN** | System-wide configuration and project lifecycle; may perform Editor operations | System-seeded only; never via sign-up |
| **EDITOR** | Operational work on **assigned** projects only | Self sign-up (role selectable: EDITOR/VIEWER) |
| **VIEWER** | Read-only district stakeholder | Self sign-up |

### 4.1 Permission matrix

| Capability | Admin | Editor | Viewer |
|---|:-:|:-:|:-:|
| Manage users / change roles | ✅ | ❌ | ❌ |
| Create / edit / cancel / approve / complete projects | ✅ | ❌ | ❌ |
| Assign / reassign / remove Editor | ✅ | ❌ | ❌ |
| View projects | All | Assigned only | All (read-only, masked PII — A-03) |
| Register / update PAPs, land, valuation | ✅ | ✅ (assigned) | ❌ |
| Record PAP-level council & finance reviews | ✅ | ✅ (assigned) | ❌ |
| Record project-level council / finance / payment decisions | ✅ | ❌ (Admin per PRD §4.1) | ❌ |
| Record signatures & verifications | ✅ | ✅ (assigned) | ❌ |
| Create / manage complaints, create appeals | ✅ | ✅ (assigned) | ❌ |
| Create / update payments, mark PAID/FAILED/CANCELLED | ✅ | ✅ (assigned, guarded) | ❌ |
| Dashboard | Org-wide | Assigned only | Read-only permitted stats |
| Reports & exports | All | Assigned only | Allowed if enabled (A-03) |
| Audit log | ✅ | ❌ | ❌ |

## 5. Core Features (Release 1)

| ID | Feature | PRD ref |
|---|---|---|
| F-01 | Sign-in / sign-up, JWT session, session restore, logout | FR-01 |
| F-02 | Role-based access (navigation **and** API) | FR-02 |
| F-03 | Project CRUD, lifecycle, Editor assignment, search, progress | FR-03 |
| F-04 | PAP registration: owner, beneficiary, land, valuation, verifications | FR-04 |
| F-05 | Council review (PAP- and project-level) with revision feedback | FR-05 |
| F-06 | Owner / Cell / Sector approval-signature tracking | FR-06 |
| F-07 | Finance review (PAP- and project-level) | FR-07 |
| F-08 | Complaints and linked appeal chains | FR-08 |
| F-09 | Payment records with beneficiary snapshot and status | FR-09 |
| F-10 | Guarded project completion (Admin) | FR-10 |
| F-11 | Role-filtered dashboard and charts | FR-11 |
| F-12 | Search, filter, sort, paginate; PDF/CSV/Excel export | FR-12 |
| F-13 | Immutable audit logging and Admin audit viewer | FR-13 |
| F-14 | Responsive, accessible UI (desktop + mobile) | PRD §9 |

## 6. Business Workflow and Lifecycles

### 6.1 End-to-end flow

1. Admin creates a project → 2. Admin assigns an Editor → 3. Editor registers PAPs and land data → 4. Editor records valuation/compensation → 5. Editor records council review → 6. Editor records owner/cell/sector signatures → 7. System applies complaint, finance, and approval rules → 8. Editor records payment info and bank details → 9. Payment becomes PAID only when all guards pass → 10. Admin completes the project when completion rules pass.

### 6.2 Project status (database enum is the source of truth)

`DRAFT → PENDING → ACTIVE → APPROVED → COMPLETED`; `CANCELLED` is reachable from any non-terminal status. `COMPLETED` and `CANCELLED` are terminal.

| From | Allowed to | Who | Extra condition |
|---|---|---|---|
| DRAFT | PENDING, CANCELLED | Admin | — |
| PENDING | ACTIVE, CANCELLED | Admin | ACTIVE requires an assigned Editor (A-04) |
| ACTIVE | APPROVED, CANCELLED | Admin | — |
| APPROVED | COMPLETED, CANCELLED | Admin | COMPLETED requires INV-2 |
| COMPLETED / CANCELLED | — | — | Terminal and read-only |

### 6.3 PAP compensation status

`DRAFT → NOT_YET_PAID → COUNCIL_REVIEW → FINANCE_PROCESSING → PAID`; `FAILED` and `CANCELLED` as side states.

- `PAID` is **set only by the payment service** when a payment reaches PAID (never by direct PAP edit).
- `FAILED` may return to `FINANCE_PROCESSING` for a retry.
- `CANCELLED` requires a recorded reason (A-06).
- Council `REVISION_NEEDED` returns the PAP to `NOT_YET_PAID` for Editor correction.

### 6.4 Payment status

`PENDING → PAID | FAILED | CANCELLED`. `FAILED → PENDING` is allowed (retry). `PAID` is terminal. `CANCELLED` is terminal. FAILED/CANCELLED never count as completed payments.

### 6.5 Complaint status

`SUBMITTED → UNDER_REVIEW → RESOLVED | REJECTED` (SUBMITTED → REJECTED also allowed). `RESOLVED` and `REJECTED` are terminal (INV-3). Disagreement creates a **new child complaint** (appeal) linked via `parentComplaintId`.

## 7. Non-Goals (Release 1 — do not build)

- Direct bank processing, banking APIs, automatic transfers
- Digital signature capture (signatures are boolean flags + dates)
- File/photo upload or storage (IDs, titles, forms, receipts)
- Government identity-system integration
- Public PAP self-service; external council or beneficiary accounts
- Native mobile apps (responsive web only)
- GIS mapping or satellite parcel measurement
- Automatic valuation calculation
- AI recommendations
- Redis (or any cache) as a source of truth; caching at all in R1 (A-10)
- Password reset, account deactivation UI, multi-Editor projects (A-08, A-09)
- Hard deletes of business records (use CANCELLED states)

## 8. Business Invariants (must hold at all times)

| ID | Invariant |
|---|---|
| INV-1 | A payment becomes PAID only if `ownerSigned`, `cellSigned`, `sectorSigned` are all true **and** the additional guards in A-05 pass |
| INV-2 | A project becomes COMPLETED only if every *eligible* PAP is PAID and no complaint in the project is SUBMITTED or UNDER_REVIEW; only Admin may do this |
| INV-3 | A RESOLVED or REJECTED complaint is never mutated back to an open state; appeals create children |
| INV-4 | Editors can read/write only data under projects assigned to them |
| INV-5 | PostgreSQL is authoritative; dashboards and reports read the same data through the same query layer |
| INV-6 | Audit records are append-only and Admin-readable only |
| INV-7 | Every compensation-amount change records previous value, new value, actor, and reason |
| INV-8 | A payment's beneficiary snapshot never changes after creation |
| INV-9 | Viewers can never cause a mutation |
| INV-10 | A failed mutation leaves no partial workflow state (single DB transaction) |

## 9. Assumptions and Resolved Open Items

PRD §16 lists open items. These are the working decisions. Changing one requires updating this table and `progress-tracker.md`.

| ID | Assumption / decision | Source |
|---|---|---|
| A-01 | JWT is delivered in an `httpOnly`, `Secure`, `SameSite=Lax` cookie; `GET /api/auth/me` restores the session on reload; logout clears the cookie. Token lifetime 8h, no refresh token in R1. | PRD FR-01 ("local session") ambiguous |
| A-02 | Input validation uses Zod, shared by API and forms. | PRD requires validation; library unspecified |
| A-03 | Viewers see **all** projects read-only. National IDs and bank account numbers are masked (last 4 digits) for Viewers in UI, API, and exports. Viewer export is **enabled** behind `VIEWER_EXPORT_ENABLED` (default `true`). | Resolves OD "Viewer export" (provisional) |
| A-04 | Editor operational mutations (PAPs, reviews, signatures, complaints, payments) are allowed only while the project is `ACTIVE` or `APPROVED`. `DRAFT`/`PENDING` are Admin-prep; `COMPLETED`/`CANCELLED` are fully frozen. | PRD silent |
| A-05 | PAID guard = PRD signatures **plus**: latest PAP council review is APPROVED, latest PAP finance review is APPROVED, payment amount ≤ latest approved finance amount, and the PAP has no SUBMITTED/UNDER_REVIEW complaint. All failures return a clear, itemized explanation. | PRD §6.1 step 7, FR-07 |
| A-06 | A PAP is excluded from completion eligibility only if `status = CANCELLED` **and** a non-empty `cancellationReason` is recorded with an audit entry. | Resolves OD "exclusion rules" (provisional) |
| A-07 | Council/finance/complaint outcomes **never** change `compensationAmount` directly. Approved amounts are stored on the review. Amount changes happen only via an explicit PAP update with a mandatory reason (audited, INV-7). | Resolves OD "amount changes" (provisional) |
| A-08 | No password reset or deactivation UI in R1. `User.isActive` exists (default true) and auth rejects inactive users, so deactivation can be added without migration. | Resolves OD (deferred) |
| A-09 | One Editor per project (nullable `assignedEditorId`). | Resolves OD (R1) |
| A-10 | No Redis and no response caching in R1. | PRD §5.2, §16 |
| A-11 | "Finance reviewers" are Editors/Admins; there is no fourth role. Project-level council/finance/payment decisions are Admin-only. | PRD §4 role model |
| A-12 | Appeals may be filed only against terminal complaints (RESOLVED/REJECTED). | PRD FR-08 |
| A-13 | Money: `Decimal(18,2)` RWF, never floats. Timestamps stored UTC, displayed in `Africa/Kigali`. | PRD §11.5 |
| A-14 | Exports are generated **server-side** from the same query layer as dashboards. | PRD INV-5, FR-12 |
| A-15 | **Risk:** self sign-up creates an active Viewer/Editor account per PRD, and Viewers see district-wide data. Mitigated by `SIGNUP_ENABLED` flag; recommend the business confirm whether Admin approval of new accounts is required before go-live. | PRD FR-01 vs data sensitivity |
| A-16 | Password policy: ≥ 10 characters, bcrypt cost ≥ 12, sign-in throttled per IP+email. | PRD sets only bcrypt rounds |
| A-17 | Enumerations not defined in the PRD (`CivilStatus`, `PropertyType`, `VerificationStatus`) use the values in `architecture-context.md`; confirm with the district before data entry begins. | PRD silent |

### Open decisions still needing business answers

1. Confirm A-03 (Viewer visibility and masking) and A-15 (account approval).
2. Confirm A-05 extra payment guards are acceptable.
3. Confirm A-17 enumeration values.
4. Future releases: uploads, banking integration, external council accounts, Redis.

## 10. Glossary

| Term | Meaning |
|---|---|
| PAP | Project Affected Person — owner of land affected by the project |
| UPI | Unique Parcel Identifier for the affected land |
| Beneficiary | Person who receives compensation (may differ from owner) |
| RWF | Rwandan Franc |
| Sector / Cell / Village | Rwandan administrative levels (sector > cell > village) |
| Appeal | New complaint linked to a terminal parent complaint |

## 11. Release 1 Success Criteria

1. Admin creates projects and assigns Editors.
2. Editors register complete PAP and land records.
3. Council, finance, complaint, signature, and payment stages link to the correct PAP.
4. Payments cannot be PAID with missing required signatures.
5. Editors cannot access or modify unassigned projects.
6. Viewers can view but never change data.
7. Resolved complaints cannot be reopened; appeals preserve the parent link.
8. Completion is blocked by unpaid eligible PAPs or unresolved complaints.
9. Important changes appear in an append-only audit history.
10. Dashboards and exports reflect accurate, role-filtered DB records.
11. Reports export as PDF, CSV, and Excel.
12. Production build and lint pass; accessibility and mobile checks pass.