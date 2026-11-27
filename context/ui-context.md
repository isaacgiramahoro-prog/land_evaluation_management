# MEIS — UI Context

Depends on: `architecture-context.md` (API), `project-overview.md` (roles, statuses)

## 1. UI Principles

- Clarity and accountability over decoration: this is an administrative tool used for legally sensitive records.
- **Never rely on color alone**: every status shows text + icon (WCAG; PRD §9.2/9.4).
- Hide controls a role cannot use, **and** assume the API will reject them anyway (server is the authority).
- Every data view has loading, empty, error, and success states.
- Consistent terminology, dates, and RWF formatting everywhere.

## 2. Routing and Access

| Route | Purpose | Admin | Editor | Viewer |
|---|---|:-:|:-:|:-:|
| `/signin`, `/signup` | Auth (redirect away if signed in) | public | public | public |
| `/` | Redirect → `/dashboard` | ✅ | ✅ | ✅ |
| `/dashboard` | Stats + charts (role-scoped) | ✅ | ✅ | ✅ (read-only) |
| `/projects` | List/search/filter projects | ✅ | assigned | ✅ |
| `/projects/[id]` | Project detail: overview, PAPs, reviews, complaints, payments, progress, history tabs | ✅ | assigned | ✅ (read-only) |
| `/projects/[id]/paps/[papId]` | PAP detail: owner/beneficiary/land, valuation, verifications, signatures, council/finance, complaints, payments | ✅ | assigned | ✅ (masked, read-only) |
| `/paps` | Cross-project PAP search | ✅ | assigned | ✅ |
| `/complaints` | Complaint list + appeal chain | ✅ | assigned | ✅ |
| `/payments` | Payment list/status | ✅ | assigned | ✅ |
| `/reports` | Filters, table, export | ✅ | assigned | ✅ if enabled |
| `/users` | User management / role change | ✅ | ❌ | ❌ |
| `/audit` | Immutable audit viewer | ✅ | ❌ | ❌ |

Rules:
- `proxy.ts` handles only auth redirects. Role pages additionally gate in the layout/server component (`notFound()`/redirect for forbidden pages) **and** the API denies independently.
- Sidebar items are derived from a single `navConfig` filtered by role (`lib/nav.ts`).
- Create/edit actions are **modal dialogs** (PRD §9.2); detail views are pages/tabs. Keep core workflows within one page or modal sequence (PRD §11.5).
- Filters/sort/page live in URL search params so views are shareable and survive reload.

## 3. Component Hierarchy

```
RootLayout (fonts, providers: QueryClient, AuthProvider, ToastProvider)
├─ (auth) layout
│  ├─ SignInPage → SignInForm
│  └─ SignUpPage → SignUpForm (role select: EDITOR | VIEWER only)
└─ (app) layout  [requires session; restores via GET /api/auth/me]
   ├─ AppShell
   │  ├─ Sidebar (collapsible desktop; off-canvas drawer on mobile)
   │  │   ├─ Brand
   │  │   ├─ NavList (role-filtered, active state, icon + label)
   │  │   └─ UserMenu (name, role badge, sign out)
   │  ├─ Topbar (menu toggle, page title, user menu on mobile)
   │  └─ <main id="main"> (adapts margin to sidebar state; skip link target)
   ├─ DashboardPage
   │  ├─ StatCardGrid → StatCard (title, value, icon, optional hint)
   │  └─ ChartGrid → BarChartCard | DonutChartCard | StatusProgressCard (each with labels/values + data-table fallback)
   ├─ ProjectsPage
   │  ├─ PageHeader (title, “New project” [Admin])
   │  ├─ FilterBar (search, status select)
   │  ├─ DataTable<Project> → StatusBadge, RowActions
   │  └─ ProjectFormDialog / AssignEditorDialog / TransitionDialog
   ├─ ProjectDetailPage
   │  ├─ ProjectHeader (name, status badge, creator, assigned editor, progress)
   │  └─ Tabs: Overview | PAPs | Reviews | Complaints | Payments | Audit(Admin)
   ├─ PapDetailPage
   │  ├─ PapSummary
   │  ├─ Sections: Owner | Beneficiary | Land | Valuation | Verification
   │  ├─ SignaturePanel (Owner/Cell/Sector toggles + dates)
   │  ├─ ReviewTimeline (Council + Finance, feedback visible)
   │  ├─ ComplaintList → ComplaintThread (appeal chain)
   │  └─ PaymentList → PaymentFormDialog, PaymentGuardChecklist
   ├─ ComplaintsPage / PaymentsPage / PapsPage (DataTable + FilterBar)
   ├─ ReportsPage
   │  ├─ ReportFilters (year, status, search)
   │  ├─ DataTable (sort, paginate)
   │  └─ ExportMenu (PDF | CSV | Excel; progress + disabled while running)
   ├─ UsersPage → DataTable + ChangeRoleDialog (Admin)
   └─ AuditPage → AuditFilters + DataTable + AuditDiffView (previous → new)
```

Shared (`components/common`): `PageHeader`, `DataTable`, `FilterBar`, `StatusBadge`, `ConfirmDialog`, `FormDialog`, `EmptyState`, `ErrorState`, `LoadingState` (skeletons), `MoneyText`, `DateText`, `MaskedValue`, `RoleGate` (hides UI by role — cosmetic only), `PaymentGuardChecklist`.

## 4. Design System and Styling Rules

### 4.1 Stack
Tailwind CSS 4 (CSS-first `@theme` tokens in `globals.css`), shadcn/ui + Base UI primitives, Lucide React icons. Use `cn()` helper (clsx + tailwind-merge). No inline styles except dynamic values; no ad-hoc hex colors in components — tokens only.

### 4.2 Tokens (assumed civic palette; adjust to district branding)

| Token | Use |
|---|---|
| `--background` | Application background (soft neutral gray) |
| `--surface` | White content surfaces/cards |
| `--primary` | Restrained civic blue (actions, active nav) |
| `--accent` | Secondary civic tone (charts, highlights) |
| `--success / --warning / --danger / --info / --neutral` | Status semantics (each with `-foreground` and `-subtle`) |
| `--border`, `--ring` | Borders; visible focus ring (≥ 3:1 contrast) |

All text/background pairs ≥ **4.5:1** (large text ≥ 3:1). Verify with axe/contrast checks. Support light theme at launch; dark mode is out of scope for R1.

### 4.3 Typography and spacing
System/Inter sans stack; base 16px; scale 12/14/16/18/20/24/30; tabular-nums for money and tables. 4px spacing grid; card padding 16–24px; content max-width ~1280px.

### 4.4 Component rules
- **Cards:** summary metrics only (`StatCard`).
- **Tables:** sticky header, zebra striping, `<caption>`/`aria-label`, `scope="col"`, sortable headers are real `<button>`s with `aria-sort`, server-side pagination, horizontal scroll container on small screens.
- **Modals:** shadcn `Dialog`; focus trapped, `Esc` closes, focus returns to trigger, destructive/irreversible actions use `ConfirmDialog` that states consequence (e.g., “Resolved complaints cannot be reopened”).
- **Forms:** labels always visible, errors beside/below fields linked via `aria-describedby`, submit button shows loading and disables during submit, preserve input on error.
- **Badges:** `StatusBadge` = icon + text label + semantic color; one mapping module for all statuses.
- **Charts:** bar, donut, and status-progress; each includes visible labels and numeric values, a legend with text, and an accessible table alternative (`<details>` or toggle). Library: **assumed** shadcn/ui chart (Recharts).
- **Toasts:** success/failure feedback for every mutation (`role="status"`/`aria-live`).

### 4.5 Status → presentation map

| Domain | Value | Label | Icon (Lucide) | Tone |
|---|---|---|---|---|
| Project | DRAFT | Draft | `FilePen` | neutral |
| | PENDING | Pending | `Clock` | warning |
| | ACTIVE | Active | `PlayCircle` | info |
| | APPROVED | Approved | `BadgeCheck` | success |
| | COMPLETED | Completed | `CheckCircle2` | success |
| | CANCELLED | Cancelled | `XCircle` | neutral |
| PAP | NOT_YET_PAID | Not yet paid | `Hourglass` | neutral |
| | COUNCIL_REVIEW | Council review | `Landmark` | info |
| | FINANCE_PROCESSING | Finance processing | `Calculator` | info |
| | PAID | Paid | `CheckCircle2` | success |
| | FAILED | Failed | `AlertTriangle` | danger |
| Payment | PENDING / PAID / FAILED / CANCELLED | Pending / Paid / Failed / Cancelled | `Clock` / `CheckCircle2` / `AlertTriangle` / `XCircle` | warning / success / danger / neutral |
| Complaint | SUBMITTED / UNDER_REVIEW / RESOLVED / REJECTED | Submitted / Under review / Resolved / Rejected | `Inbox` / `Search` / `CheckCircle2` / `Ban` | info / warning / success / neutral |
| Review | APPROVED / DECLINED / REVISION_NEEDED / PENDING | … | `ThumbsUp` / `ThumbsDown` / `RotateCcw` / `Clock` | success / danger / warning / neutral |

Labels live in `lib/status-labels.ts`; the database enum remains the source of truth.

## 5. State Management

| Concern | Tool | Rule |
|---|---|---|
| Server data (lists, details, stats) | TanStack Query | Keys from `lib/query-keys.ts`; no copying server data into global stores |
| Session/current user | `AuthProvider` (React context) seeded from `GET /api/auth/me`; cookie is `httpOnly` so JS never reads the token | On 401 anywhere → clear user, redirect `/signin` |
| Filters, sort, pagination, tabs | URL search params | Shareable and reload-safe |
| Form state | react-hook-form + Zod resolver (shared schemas) | Server `VALIDATION_ERROR.details` mapped back to fields |
| UI state (sidebar open/collapsed, dialogs) | Local state / small context; persist collapsed preference only if needed | No global store library in R1 |

Mutations: on success, **invalidate** affected keys (project, PAP, payments, complaints, `dashboard`, `reports`) so dashboards update after status changes (FR-11). Use optimistic updates only for trivial toggles; never for guarded actions (payment PAID, completion, complaint resolution) — wait for the server verdict.

## 6. Role-Based UI Behavior

- `RoleGate`/`useCan(action, resource)` derive from role + project assignment + project status (mirrors server policy for UX only).
- **Viewer:** no create/edit/delete/approve/resolve/status controls rendered; read-only badges and values; IDs/accounts masked via `MaskedValue`.
- **Editor:** only assigned projects ever appear; frozen (COMPLETED/CANCELLED) projects render read-only with an explanatory banner.
- **Guarded actions** show *why* they are blocked: `PaymentGuardChecklist` lists each guard (Owner signed ✔/✖, Cell signed, Sector signed, Council approved, Finance approved, No open complaints, Amount within approved) with text states; “Mark as Paid” remains enabled-by-server-verdict or disabled with the checklist visible — and server errors (422 violations) display itemized.
- Project completion dialog lists blocking PAPs/complaints returned by the server.
- Complaint detail: resolved/rejected complaints show **“File appeal”** instead of any reopen control; chain rendered parent → children.

## 7. Feedback and Empty/Error States

- Forms: loading on submit; inline validation; success toast; failure toast + inline server messages.
- Tables: skeleton loading, `EmptyState` with a helpful next step (role-aware), `ErrorState` with retry.
- Export: progress indicator, button disabled until complete, error toast on failure.
- Global: `error.tsx` boundary with clear message and “Try again”; never a blank/silent failure.
- Dashboard: loading skeletons while aggregating; empty state when there are no projects.

## 8. Responsive Behavior

- Breakpoints: mobile < 768, tablet 768–1023, desktop ≥ 1024.
- Sidebar: collapsible on desktop (icon-only mode with tooltips); on mobile hidden off-screen, opened via menu button as a dialog-like drawer (focus trap, `Esc`, backdrop click, restores focus).
- Main content margin adapts to sidebar state; no horizontal page scroll.
- Large tables scroll horizontally inside their container; consider card-style rows for primary lists on mobile.
- Touch targets ≥ 44×44px.

## 9. Accessibility Checklist (WCAG 2.2 AA target)

- [ ] Color contrast AA for all text, icons, and focus indicators
- [ ] Visible keyboard focus on all interactive elements (never `outline: none` without replacement)
- [ ] Skip-to-content link; landmarks (`header`, `nav`, `main`); one `h1` per page, logical heading order
- [ ] Sidebar and mobile menu fully keyboard-operable; `aria-expanded`, `aria-current="page"`
- [ ] Dialogs: focus trap, labelled (`aria-labelledby`), `Esc` closes, focus returns
- [ ] Forms: programmatic labels, required indicators in text, errors announced (`aria-live`/`aria-describedby`)
- [ ] Tables: proper header semantics, `aria-sort`, captions
- [ ] Status indicators: text + icon (never color alone); chart values visible with table alternative
- [ ] Toasts/async status announced to assistive tech; loading states use `aria-busy`
- [ ] Respect `prefers-reduced-motion`
- [ ] axe automated checks in E2E on every main route; manual keyboard + screen-reader pass before release

## 10. Formatting Standards

- Currency: `RWF 1,250,000` via `MoneyText` (no decimals shown unless non-zero).
- Dates: `dd MMM yyyy` (e.g., `28 Nov 2026`); date-time `dd MMM yyyy, HH:mm` in Africa/Kigali; a single `DateText` component.
- Area: `1,250.50 m²`. Identifiers (UPI, payment code) in monospace.
- Copy tone: plain, precise, non-technical; error text says what happened **and** what to do next.