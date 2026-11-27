# MEIS Product Requirements Document

**Document title:** MEIS - Municipal Enterprise Information System for Land Evaluation and Expropriation  
**Product:** Land Evaluation and Expropriation Management System  
**Organization:** Nyanza District, Rwanda  
**Document status:** Approved baseline for product documentation  
**Version:** 1.0  
**Prepared:** 27 November 2026

---

## 1. Executive Summary

MEIS is a secure, web-based system for managing expropriation and land compensation projects for Nyanza District. It replaces spreadsheet-based project tracking with one centralized, auditable record of each Project Affected Person (PAP), land parcel, valuation, council decision, finance decision, complaint, signature, and payment.

The system must provide a single source of truth for:

- Expropriation projects and assigned editors.
- PAP and beneficiary registration.
- Land, title, identity, and parcel verification.
- Valuation and compensation amounts.
- Council and finance review decisions.
- Owner, cell, and sector approval signatures.
- Complaints and appeal chains.
- Payment instructions and payment status.
- Dashboards, reports, exports, and immutable audit history.

The first release is an internal administrative system. It does not process direct bank transactions, capture digital signatures, upload documents, integrate with government identity or banking systems, provide PAP self-service, use GIS, or calculate valuations automatically.

---

## 2. Problem Statement

Land expropriation workflows involve many stakeholders and sensitive records. Manual spreadsheet-based tracking creates inconsistent records, incomplete handoffs, weak accountability, delayed reporting, and a risk that payments may occur without complete approvals.

MEIS addresses these problems by enforcing a controlled workflow, role-based access, status traceability, and approval gates.

### 2.1 Current Problems

- Project, PAP, valuation, complaint, and payment information is not maintained in one system.
- Progress is difficult to summarize and verify.
- Compensation changes may lack a clear previous value, new value, reason, and actor.
- It is difficult to confirm that all required signatures exist before payment.
- Resolved complaints may be reopened or lose their appeal history.
- Editors may see projects outside their assigned responsibility.
- Reports require manual collection and spreadsheet formatting.

### 2.2 Proposed Outcome

- One authoritative PostgreSQL record for all expropriation activities.
- Clear role-based navigation and permissions.
- Traceable state changes for projects, PAP records, complaints, reviews, and payments.
- Automated safeguards for payment and project-completion decisions.
- Role-filtered dashboards and downloadable reports.
- Searchable audit records for accountability.

---

## 3. Product Goals

1. Centralize expropriation project and PAP data.
2. Digitize PAP registration, land information, and valuation tracking.
3. Provide real-time project and compensation progress.
4. Prevent incomplete or unauthorized payment completion.
5. Maintain complaint and appeal history.
6. Produce accurate, filtered PDF, CSV, and Excel reports.
7. Record important data changes in an append-only audit history.
8. Restrict data changes according to user role and project assignment.

---

## 4. Target Users

### 4.1 Admin

The Admin manages system-wide configuration and project lifecycle.

The Admin can:

- Manage users and update user roles.
- Create, edit, approve, and cancel projects.
- Assign and reassign project Editors.
- View all projects and all reports.
- Record project-level council, finance, and payment decisions.
- Complete projects.
- View immutable audit records.
- Export reports.

The Admin may perform Editor operations.

### 4.2 Editor

The Editor performs operational work for assigned projects.

The Editor can:

- View and manage assigned projects.
- Register and update PAP records.
- Update valuation and compensation information.
- Record council and finance reviews.
- Record approval signature status.
- Create and manage complaints.
- Record and update payment information.
- View dashboards and reports for assigned projects.
- Export reports for assigned projects.

An Editor must not create or complete projects, assign other Editors, manage users, or access projects outside assignment.

### 4.3 Viewer

The Viewer is a read-only district stakeholder.

The Viewer can:

- View projects, PAPs, complaints, payments, dashboards, and reports.
- Search and filter permitted records.
- Export reports if report access is provided.

The Viewer must not create, edit, delete, approve, resolve, or change status.

---

## 5. System Scope

### 5.1 In Scope

- Authentication and JWT session management.
- Three-role access control.
- Project creation and lifecycle management.
- Project assignment to Editors.
- PAP registration and beneficiary information.
- Land parcel and property information.
- Compensation valuation and status tracking.
- Owner, cell, and sector signature tracking.
- Council review processing.
- Finance review processing.
- Complaint creation, review, resolution, rejection, and appeals.
- Payment record creation and status tracking.
- Role-filtered dashboards and charts.
- Search, filtering, sorting, and pagination.
- PDF, CSV, and Excel report exports.
- Immutable audit history.
- Desktop and mobile-responsive interfaces.

### 5.2 Out of Scope

- Direct bank payment processing.
- Banking API integrations.
- Automatic financial transfers.
- Digital signature capture.
- Upload or storage of IDs, land titles, forms, receipts, or photographs.
- Identity-system integration.
- Public PAP self-service.
- Mobile-native applications.
- GIS mapping or satellite-based parcel measurement.
- Automatic valuation calculation.
- Artificial intelligence recommendations.
- External council or beneficiary accounts.
- Redis as a source of truth.

---

## 6. Core Business Workflow

### 6.1 End-to-End Flow

1. An Admin creates a project.
2. The Admin assigns an Editor.
3. The Editor registers PAPs and land data.
4. The Editor records valuation and compensation information.
5. The Editor records the council review.
6. The Editor records owner, cell, and sector signature status.
7. The system applies complaint, finance, and approval rules.
8. The Editor records payment information and beneficiary bank details.
9. The payment is changed to Paid only after all required signatures are complete.
10. The Admin marks the project complete when completion requirements are satisfied.

### 6.2 Project Lifecycle

The project lifecycle is represented by:

| Status | Meaning |
|---|---|
| DRAFT | Project is being prepared |
| PENDING | Project is registered but not fully active |
| ACTIVE | Project is in operational processing |
| APPROVED | Required project-level approval has been granted |
| COMPLETED | Eligible PAP payments are complete and complaints are resolved |
| CANCELLED | Project has been cancelled |

The project status values visible to users may be mapped to workflow labels, but the database remains the source of truth.

### 6.3 PAP Compensation Lifecycle

| Status | Meaning |
|---|---|
| DRAFT | PAP record is being prepared |
| NOT_YET_PAID | PAP is registered and not in an advanced review stage |
| COUNCIL_REVIEW | PAP is awaiting or undergoing council review |
| FINANCE_PROCESSING | PAP is undergoing financial review |
| PAID | PAP payment has been completed |
| FAILED | PAP payment attempt failed |
| CANCELLED | PAP payment or record was cancelled |

### 6.4 Payment Lifecycle

| Status | Meaning |
|---|---|
| PENDING | Payment record is prepared but not paid |
| PAID | Payment is recorded as paid |
| FAILED | Payment was unsuccessful |
| CANCELLED | Payment was cancelled |

---

## 7. Functional Requirements

## FR-01: Authentication

### Requirements

- The system shall provide sign-in and sign-up pages.
- Passwords shall be hashed with bcrypt using at least 12 rounds.
- Sign-in shall return a signed JWT containing user ID, email, and role.
- Protected routes shall require a valid JWT.
- The current-user endpoint shall validate and return the active session user.
- The authenticated user shall be restored automatically when a page reload occurs.
- Logout shall remove the local authentication session.
- Sign-up shall not automatically sign in the user.

### Role Creation

- Admin users shall be system-seeded and shall not be created through public sign-up.
- Editors and Viewers may use the sign-up form.
- The sign-up form shall allow only EDITOR or VIEWER role selection.
- Email addresses shall be unique.

### Acceptance Criteria

- A valid user can sign in and receive an authenticated session.
- An invalid email or password returns a clear validation error.
- An unauthenticated user is redirected to `/signin`.
- An authenticated user cannot access sign-in or sign-up pages.
- A duplicate email cannot be registered.
- The stored password is never retained as plain text.

---

## FR-02: Access Control

### Requirements

- The system shall apply role-based authorization to both navigation and API routes.
- Admin data access shall include all projects and records.
- Editor data access shall include assigned projects and their related records.
- Viewer access shall be read-only.
- A Viewer shall receive no create, edit, delete, approve, resolve, or status-change controls.

### Acceptance Criteria

- An Editor cannot access an unassigned project through a page or API.
- A Viewer cannot call a mutating endpoint successfully.
- An Admin is the only role that can manage users.
- The sidebar hides modules that the role cannot use.

---

## FR-03: Project Management

### Requirements

- Admin shall create projects with name, location, budget, deadline, and optional description.
- Admin shall assign one Editor to a project.
- Admin shall reassign or remove the project Editor.
- Admin shall edit project details.
- Admin shall approve, cancel, or complete projects where allowed.
- Admin and Editor shall search projects by name or location.
- The system shall display project status and completion progress.

### Acceptance Criteria

- A project cannot be assigned to a role other than EDITOR.
- A project displays its creator and assigned Editor.
- Search results contain matching project names or locations.
- A project status change is recorded in audit history.
- An Editor cannot create or delete a project.

---

## FR-04: PAP Registration

### Requirements

The system shall store:

- Project association.
- Owner name and ID.
- Optional owner phone and email.
- Civil status.
- Beneficiary name and ID.
- Optional beneficiary phone and email.
- Relationship of beneficiary to owner.
- Affected UPI.
- Affected land area in square meters.
- Property type.
- Sector, cell, and village.
- Optional land registration information.
- Optional land description.

Compensation data shall include:

- Compensation status.
- Compensation amount.
- Valuation date.
- Valuation comments.

Verification data shall include:

- Land verification status, verifier, and date.
- Land-title verification status, verifier, and date.
- ID verification status, verifier, and date.

### Acceptance Criteria

- A PAP can be created only within an accessible project.
- Affected UPI is a required value.
- Affected area must be a positive number.
- PAP status defaults to DRAFT.
- Required compensation and identity fields are validated.
- PAP updates show an audit trail for important changes.

---

## FR-05: Council Review

### Requirements

- Editor or Admin shall record a project-level council decision.
- Editor or Admin shall record PAP-level council decisions.
- A council review shall contain review date, reviewer name, decision, feedback, and approved amount where applicable.
- Council decisions shall be PENDING, APPROVED, REVISION_NEEDED, or REJECTED as applicable at project/PAP level.
- An Editor shall be able to revise PAP information after revision feedback.
- Important PAP corrections shall be recorded in audit history.

### Acceptance Criteria

- A PAP cannot receive an approved council amount without an approved or valid council review record.
- Revision feedback is retained and visible.
- Project council review decisions use project-level decision rules.
- Council decisions are scoped to the correct PAP or project.

---

## FR-06: Approval Signatures

### Requirements

- The system shall track three independent approvals:
  - Owner signature.
  - Cell signature.
  - Sector signature.
- Each signature shall store completion status and, where completed, the completion date.
- The system shall expose signature completion clearly on PAP records and payment screens.

### Acceptance Criteria

- Payment status cannot become PAID unless ownerSigned, cellSigned, and sectorSigned are all true.
- Missing approvals block the action with a clear explanation.
- Each approval status remains separate and auditable.

---

## FR-07: Finance Review

### Requirements

- Finance reviewers shall record PAP-level and project-level finance decisions.
- A finance decision shall include reviewer name, decision, review date, feedback or reason, and approved amount where applicable.
- Supported PAP/project decisions shall include PENDING, APPROVED, DECLINED, or REVISION_NEEDED.

### Acceptance Criteria

- Declined or revision-needed decisions do not imply payment approval.
- Approved finance amount is stored separately from the original valuation amount.
- Finance decisions are visible in the relevant PAP or project workflow.

---

## FR-08: Complaint Management

### Requirements

- A complaint shall belong to one PAP and one project.
- A complaint shall support categories:
  - LAND_ISSUE
  - VALUATION_ISSUE
  - OWNERSHIP_ISSUE
  - PAYMENT_ISSUE
  - OTHER
- Supported complaint statuses shall be SUBMITTED, UNDER_REVIEW, RESOLVED, or REJECTED.
- A complaint shall store category, description, status, resolution, resolver, and resolution date.
- Multiple complaints may exist for one PAP.
- A resolved complaint shall not be reopened.
- A PAP or stakeholder disagreement shall create a new complaint linked to the previous complaint as an appeal.

### Acceptance Criteria

- A resolved complaint cannot be returned to SUBMITTED or UNDER_REVIEW.
- The system creates a linked child complaint for appeal instead of mutating the resolved complaint.
- Appeal chains are visible to Editors and Viewers.
- Resolution records the resolving user and date.
- A rejected complaint may be retained as historical information.

---

## FR-09: Payment Management

### Requirements

- The system shall record beneficiary snapshot information at payment creation:
  - Beneficiary name.
  - Beneficiary ID.
  - Optional phone and email.
- The system shall record bank name, account number, amount, optional payment code, optional paid date, and notes.
- The system shall support PENDING, PAID, FAILED, and CANCELLED statuses.
- The system shall not integrate directly with banks or execute transfers.

### Acceptance Criteria

- Payment data cannot mark PAID while any required PAP signature is incomplete.
- A completed payment stores a paid date.
- The payment beneficiary snapshot remains unchanged when later PAP information changes.
- Failed or cancelled payments do not count as completed payments.
- Amount, account number, bank name, and beneficiary identity are validated.

---

## FR-10: Project Completion

### Requirements

- Only Admin shall mark a project COMPLETED.
- The system shall prevent completion unless all eligible PAPs are paid.
- The system shall prevent completion while unresolved complaints remain.
- The project shall retain a record of the action and actor.

### Eligible PAP Exception

PAP records with CANCELLED or otherwise documented excluded status shall not prevent completion if the cancellation or exclusion is approved and recorded.

### Acceptance Criteria

- A project with unpaid eligible PAPs cannot be completed.
- A project with SUBMITTED or UNDER_REVIEW complaints cannot be completed.
- A project is marked COMPLETED only after all eligibility and complaint conditions pass.
- The project completion action is included in audit history.

---

## FR-11: Dashboard

### Requirements

The system shall provide dashboard statistics for:

- Total projects.
- Active PAPs.
- Completed payments.
- Pending council or finance reviews.
- Total complaints.
- Resolved complaints.
- Total project budget.
- Paid amount.
- Project status distribution.
- PAP compensation status distribution.
- Payment status distribution.
- Complaint status distribution.

Editors shall receive statistics only for assigned projects. Admins shall receive organization-wide statistics. Viewers shall receive read-only permitted statistics.

### Acceptance Criteria

- Dashboard figures correspond to database records and role filters.
- Loading, empty, and error states are clearly displayed.
- Charts include labels and values, not color alone.
- Dashboard values update after relevant status changes.

---

## FR-12: Search, Filtering, and Reporting

### Requirements

- Projects, PAPs, complaints, and payments shall support search and relevant filtering.
- Reports shall support year, status, and text search filters.
- Reports shall support pagination and sorting.
- Report exports shall respect active filters and role-based project visibility.
- PDF exports shall contain a cover page, executive summary, status summaries, project table, generation date, and page numbers.
- CSV exports shall use UTF-8 encoding and valid escaping.
- Excel exports shall contain Summary, Projects, PAPs, and Payments worksheets.

### Acceptance Criteria

- Search is case-insensitive and does not expose restricted records.
- Sorting is reflected in result order.
- Exporting a filtered report excludes records excluded by active filters.
- Editor exports include only assigned projects.
- Export filenames use a consistent `project_report_YYYY-MM-DD_HHmmss.ext` convention.

---

## FR-13: Audit Logging

### Requirements

All important changes shall record:

- Acting user.
- Timestamp.
- Entity affected.
- Previous value.
- New value.
- Human-readable description.
- Relevant reason where supplied.

Minimum auditable events include:

- PAP creation.
- PAP updates.
- Compensation amount changes.
- Council decisions.
- Finance decisions.
- Complaint status and resolution changes.
- Payment status changes.
- Project status and assignment changes.
- User role changes.

### Acceptance Criteria

- Audit records are append-only.
- Users cannot edit or delete audit records.
- The audit page is accessible only to Admin.
- Compensation changes record both previous and new amounts.
- Audit entries include the actor and timestamp.

---

## 8. Data Model

### 8.1 Core Entities

| Entity | Purpose |
|---|---|
| User | Authentication identity, role, and profile |
| Project | Expropriation project and assigned Editor |
| Pap | Project Affected Person, land, valuation, signatures, and verification |
| CouncilReview | PAP-level council review |
| ProjectCouncilReview | Project-level council review |
| FinanceReview | PAP-level finance decision |
| ProjectFinanceReview | Project-level finance decision |
| Complaint | PAP complaint and optional appeal link |
| Payment | Payment and beneficiary information snapshot |
| ProjectPaymentReview | Project-level paid, failed, or cancelled payment decision |

### 8.2 Core Relationships

- A User creates and may be assigned to Projects.
- A Project has many PAPs, complaints, payments, and reviews.
- A PAP belongs to one Project.
- A PAP has many council reviews, finance reviews, complaints, and payments.
- A Complaint belongs to one PAP and one Project.
- A Complaint may reference one parent complaint and have many child appeals.
- A Payment belongs to one PAP and one Project.
- Audit information links important actions to the responsible User.

### 8.3 Key Integrity Rules

1. Payment can become PAID only if all required PAP signatures are complete.
2. Project completion requires eligible PAPs to be paid and unresolved complaints to be absent.
3. Resolved complaints cannot be reopened.
4. Editors are limited to assigned project relationships.
5. Database records are authoritative over cache and derived reports.
6. Audit records are append-only.
7. Compensation changes retain previous and new values.

---

## 9. User Experience Requirements

### 9.1 Layout

- The application shall use a collapsible left sidebar.
- The sidebar shall be hidden off-screen on mobile and opened by a menu control.
- The main content area shall adapt to sidebar state.
- The interface shall use an application background, white content surfaces, and restrained civic branding.

### 9.2 Components

- Use shadcn/ui and Base UI components.
- Use Lucide icons.
- Use cards for summary metrics.
- Use bar, donut, and status progress charts for dashboards.
- Use tables with sticky headers and zebra striping for large datasets.
- Use modal dialogs for create and edit actions.
- Use badges and text labels for status, never color alone.

### 9.3 Feedback

- Form submission shall show loading states.
- Validation errors shall appear beside or below relevant fields.
- Mutating operations shall show success or failure feedback.
- Tables shall show loading, empty, and error states.
- Export actions shall show progress and disable repeated submission.

### 9.4 Accessibility

- Text contrast shall meet WCAG AA.
- Interactive elements shall have visible keyboard focus.
- Status indicators shall include text and icons.
- Modals and menus shall support keyboard navigation.
- Table headers and form labels shall be accessible.
- Mobile navigation shall be operable by keyboard and touch.

---

## 10. Interface and Technical Requirements

### 10.1 Technology

| Layer | Technology |
|---|---|
| Frontend framework | React 19 |
| Full-stack framework | Next.js 16 App Router |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| UI components | shadcn/ui and Base UI |
| Icons | Lucide React |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT |
| Password hashing | bcryptjs |
| PDF export | jsPDF and jsPDF-AutoTable |
| Excel export | xlsx and xlsx-js-style |
| Linting | ESLint |

### 10.2 API Organization

The application shall expose REST API routes for:

- Authentication.
- Users.
- Projects.
- PAPs.
- Council reviews.
- Finance reviews.
- Complaints.
- Payments.
- Dashboard statistics.
- Reports.
- Audit records.

### 10.3 Database and Security

- PostgreSQL shall remain the authoritative data source.
- Prisma shall manage the schema and migrations.
- JWT secrets shall be environment-configured.
- Database credentials shall be environment-configured.
- Passwords shall not be returned by API responses.
- APIs shall validate all request inputs and authorization.
- Sensitive production logs shall not contain passwords or JWT values.

---

## 11. Non-Functional Requirements

### 11.1 Performance

- The dashboard shall display loading feedback while aggregating data.
- Listings shall use server-side filtering or pagination where datasets are large.
- Report export shall process active filters and return a downloadable file.
- Cache, if introduced, shall not alter critical business decisions.

### 11.2 Reliability

- Mutating workflow actions shall validate all prerequisite states.
- Failed mutations shall not leave partial or inconsistent workflow status.
- Database migrations shall be backward-safe when feasible.
- Report calculations shall use the same database data as dashboards.

### 11.3 Security

- Authentication shall be required for all application modules.
- Authorization shall be enforced server-side, not only by UI hiding.
- Role changes shall require Admin authorization.
- Cross-project Editor access shall be denied.
- Viewer mutations shall be denied.

### 11.4 Availability

- The application shall support recovery from transient database request failures.
- Upload functionality is not required in release 1.
- A clear system error state shall be shown instead of silent failure.

### 11.5 Usability

- Core workflows shall be achievable with a maximum of one clear page or modal sequence.
- Status terminology shall be consistent across dashboard, records, and reports.
- Dates and currencies shall be formatted consistently.
- Compensation values shall use Rwandan Franc (RWF).

### 11.6 Compatibility

- The web application shall support current major desktop browsers.
- The interface shall be responsive for mobile and tablet viewport sizes.
- The sidebar shall adapt to mobile navigation.

---

## 12. Reporting Requirements

### 12.1 Report Filters

Reports shall support:

- Year.
- Workflow status.
- Search text.
- Page number.
- Page size.
- Sort field.
- Sort direction.

### 12.2 Export Formats

| Format | Requirements |
|---|---|
| PDF | Formatted summary report with project tables and page numbering |
| CSV | UTF-8 BOM, escaped values, filtered result data |
| Excel | Styled Summary, Projects, PAPs, and Payments worksheets |

### 12.3 Report Data

Report data shall include relevant project, PAP, payment, status, budget, and compensation information. Editor and Viewer visibility shall never exceed role permissions.

---

## 13. Success Criteria

The product shall be considered successful when:

1. Admin can create projects and assign Editors.
2. Editors can register complete PAP and land records.
3. Council, finance, complaint, signature, and payment stages are linked to the correct PAP.
4. Payments cannot be marked Paid with missing required signatures.
5. Editors cannot access or modify unassigned projects.
6. Viewers can view but not change data.
7. Resolved complaints cannot be reopened and appeals preserve the parent relationship.
8. Project completion is blocked by unpaid eligible PAPs or unresolved complaints.
9. Important changes are available in an append-only audit history.
10. Dashboards and exports reflect accurate role-filtered database records.
11. Reports can be exported as PDF, CSV, and Excel.

---

## 14. Acceptance and Quality Gates

Before release, the team shall verify:

- Authentication and password security.
- Admin, Editor, and Viewer authorization.
- Project creation and assignment.
- PAP validation and update history.
- Council and finance review decisions.
- Signature-gated payment behavior.
- Complaint resolution and appeal behavior.
- Project-completion eligibility.
- Dashboard calculations.
- Search, filter, sort, pagination, and export behavior.
- Mobile and desktop layouts.
- Keyboard and accessibility behavior.
- PDF, CSV, and Excel file validity.
- Audit immutability.
- Production build and lint status.

---

## 15. Assumptions

- The system is used initially for internal Nyanza District administration.
- Editors are district users who are assigned to specific projects.
- PAP and beneficiary identity details are entered from official records by authorized staff.
- The system records payment status but is not responsible for funds transfer.
- A complaint remains unresolved until RESOLVED or REJECTED.
- Rejected complaints may remain in historical records.
- Project and PAP status values will be validated against the Prisma enum model.
- PostgreSQL is available and is the authoritative source of truth.

---

## 16. Open Items for Future Releases

The following items require explicit business decisions before implementation:

- Whether Viewers may export reports.
- The exact rules for excluding cancelled or exceptional PAPs from project completion.
- Whether complaint resolution or finance approval may change compensation amounts directly or only by a separate Editor action.
- Whether users require password reset or account deactivation.
- Whether two or more Editors may share a project.
- Whether uploaded supporting documents will be introduced later.
- Whether direct banking integration will be added later.
- Whether external council users require accounts and separate approval authority.
- Whether Redis caching will be introduced and, if so, how cache invalidation is validated.

---

## 17. Release Boundary Summary

MEIS release 1 delivers a complete administrative compensation workflow: authentication, role-based access, project and Editor assignment, PAP and land records, review processes, complaints and appeals, signature and payment tracking, dashboards, reports, exports, and audit history.

Release 1 explicitly excludes financial execution, digital signatures, uploaded documents, GIS, external systems, and public PAP access.
