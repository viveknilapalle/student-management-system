# Student Lifecycle and Admissions — Branch-Aware Copilot Implementation Plan

> **Plan updated:** 2026-12-02  
> **Target implementation branch:** `vivek`  
> **Repository:** `viveknilapalle/student-management-system`  
> **Audit type:** Read-only GitHub branch and source inspection  
> **Current next feature:** Part 4 — Student and enrollment lifecycle management  
> **Rule:** Implement one phase at a time on `vivek`. Do not merge, rebase, cherry-pick, or push feature code to other branches unless the project owner explicitly asks.

---

## 1. Branch audit — 2026-12-02

The repository exposes exactly three branches: `main`, `dev`, and `vivek`.

| Branch | Compared with | Result | Interpretation |
|---|---|---|---|
| `main` | `dev` | Identical; 0 ahead / 0 behind | These two branches currently point to the same commit. |
| `vivek` | `main` | 3 commits ahead / 0 behind | Personal `vivek` contains all of `main` plus three additional commits. |
| `vivek` | `dev` | 3 commits ahead / 0 behind | Personal `vivek` contains all of `dev` plus three additional commits. |

**Audit conclusion:** `vivek` is currently the most up-to-date branch. `main` and `dev` are identical to each other and are three commits behind `vivek`. There is no branch divergence to resolve before continuing on `vivek`.

The latest commit inspected on `vivek` is `a251f724f28c19d1139586da7aa0c20529149e80` — **“simple ui modifications”**. The common `main`/`dev` commit is `22dc07b090f02c082957b0fd6e6c5d013fab14a6`.

The `vivek` branch's additional changes include the repository Copilot instructions, updated README and development documentation, documentation restructuring, the lifecycle implementation plan, the decision log, database inventory guidance, security/role changes, academic catalog and enrollment implementation, student-number generation, Docker setup, UI changes, and additional tests.

### Branch policy from this audit

1. Continue development on `vivek` only.
2. Do not merge `main` or `dev` into `vivek` now; they are already ancestors of `vivek`.
3. Do not treat `main` or `dev` as the current implementation baseline.
4. After the lifecycle increment is implemented and reviewed, prepare a deliberate PR from `vivek` to the agreed integration branch. Do not automatically update both `main` and `dev`.
5. Re-run branch comparisons before any future merge.
6. The audit was read-only. No branch, code, pull request, or database was changed during the audit.

**Verification limitation:** The repository's tracker documents 30 tests passing in an isolated MySQL/Maven container on 2026-11-29. This audit did not execute Maven tests or a local Docker build. The GitHub Actions lookup for the inspected merge commit returned no workflow runs, so current CI status is not certified here. Copilot must establish a fresh baseline before changing code.

---

## 2. Verified current implementation on `vivek`

The following is based on source and documentation inspected on the `vivek` branch, not assumptions from the older `main` README.

### 2.1 Existing stack — preserve it

- Java 17
- Spring Boot 4.1.0
- Spring MVC
- Thymeleaf
- Bootstrap 5.3.3
- Existing local CSS and vanilla JavaScript
- Spring Security form login, BCrypt, role authorization and CSRF
- Spring Data JPA / Hibernate
- MySQL 8.4 in the documented Docker Compose environment
- Maven Wrapper
- Flyway SQL migrations
- Docker Compose
- One layered Spring Boot monolith

Do not introduce another framework, language, frontend, database, ORM, migration tool, microservice, message broker, cache, or infrastructure platform. Do not add dependencies without explicit approval. Follow the root `copilot-instructions.md`.

### 2.2 Implemented foundation

| Capability | Status on `vivek` | Evidence / current boundary |
|---|---|---|
| Application and layered architecture | Implemented | Existing Spring Boot application and package structure. |
| Login and account bootstrap | Implemented | Spring Security form login, BCrypt, environment-driven bootstrap credentials. |
| Role/security foundation | Implemented | ADMIN, REGISTRAR and USER rules; CSRF enabled; API uses authenticated session and DTOs. |
| Student CRUD | Implemented | MVC and REST student operations. |
| Student number | Implemented | `YYYY{branchCode}{sequence}`, branch normalized uppercase, separate year/branch counter, unique constraint; V4 migration. |
| Program catalog | Implemented | `Program` entity and ADMIN catalog UI. |
| Academic-period catalog | Implemented, but structurally basic | `AcademicPeriod` currently has name and active flag only. No year/period ordering or per-program duration model was found. |
| Enrollment creation/history list | Implemented, but not lifecycle history | Enrollment links Student, Program and AcademicPeriod and stores enrolled date. It has no status or immutable transition history. |
| Student lifecycle | Not implemented | Student status remains a free-text field; no lifecycle transition service/history found. |
| Admission entity / admission number | Not implemented | Student has an original admission date and student number, but no separate course-admission record or admission number allocator. |
| Course transfer | Not implemented | No transfer workflow/history found. |
| Approval requests | Not implemented | No request workflow or request-event history found. |
| Scheduled transitions | Not implemented | No scheduled transition processor or failure notifications found. |
| Corrections/reversals | Not implemented | No append-only correction/reversal workflow found. |
| Academic course-completion automation | Not implemented | No program duration/required-period model or automatic completion service found. |

### 2.3 Existing schema and constraints

The inspected `vivek` branch contains Flyway migrations V1–V4 and documents six tables:

- `students`
- `users`
- `programs`
- `academic_periods`
- `enrollments`
- `student_number_sequences`

Important current facts:

- `Student.status` is a free-text field.
- `Student.course` is still free text and is not backfilled into the program catalog.
- `Enrollment` currently has no lifecycle status.
- `Enrollment` has a unique constraint on `(student_id, academic_period_id)`, so it currently prevents repeat attempts in the same period regardless of prior outcome.
- `Program` currently has code, name and active flag.
- `AcademicPeriod` currently has name and active flag.
- No admission, student lifecycle history, enrollment lifecycle history, request, scheduled transition, transfer or notification tables were found.
- `application.properties` uses Flyway and Hibernate `ddl-auto=validate`.
- The existing V1–V4 migrations must be treated as immutable.

### 2.4 Existing test and database claims

The project tracker reports 30 tests passing in a container against an isolated MySQL database and documents local V1–V4 migration/backup validation. Those are existing project-documentation claims; rerun the tests and verify the actual database before using them as a current release gate.

---

## 3. What is already completed versus what remains

The older project lifecycle plan divides work into Parts 0–8. On the current `vivek` branch:

| Existing part | Current status | Copilot action |
|---|---|---|
| Part 0 — readiness/security foundation | Implemented according to tracker and checked-in code | Do not redo. Run regression tests only. |
| Part 1 — Flyway and legacy-data inventory/runbook | Implemented according to tracker and checked-in files | Do not redo. Preserve the inventory and backup process for every future migration. |
| Part 2 — program/academic-period catalog and enrollment foundation | Implemented according to tracker and checked-in code | Do not rebuild. Extend the existing entities/services/migrations. |
| Part 3 — student registry and student-number generation | Implemented according to tracker and checked-in code | Do not rebuild. Preserve student number and current profile behavior. |
| Part 4 — lifecycle transitions and history | Not implemented; this is the next feature | Begin here after the baseline gate in Phase 0 below. |
| Part 5 — guardian/contact relationships | Not implemented | Out of scope for the current lifecycle increment. |
| Part 6 — student documents | Not implemented | Out of scope for the current lifecycle increment. |
| Part 7 — advanced search/import | Partially limited; not this increment | Defer unless separately requested. |
| Part 8 — full cutover/release | Not complete for the new lifecycle capability | Complete after the new lifecycle phases pass their gates. |

**Do not interpret “enrollment history” as “enrollment lifecycle history”.** The current app lists enrollment records, but does not record previous/new status, effective date, actor, reason or immutable status transitions.

---

## 4. Approved product rules for the next increment

These rules reflect the project owner's decisions made after the repository's existing D-020 decision log. The current checked-in decision log only contains D-001–D-020; it must be updated so Copilot and future developers do not rely on stale rules. The approved rules below supersede conflicting older text, especially the original one-enrollment-per-student/period rule.

### 4.1 Student status

Built-in student statuses:

- `ACTIVE`
- `INACTIVE`
- `WITHDRAWN`
- `COMPLETED`
- `DISCONTINUED`

Student status and enrollment status are separate lifecycles.

- ADMIN and REGISTRAR can perform ordinary student lifecycle changes.
- `INACTIVE → ACTIVE` is direct for ADMIN/REGISTRAR; reason optional.
- Student withdrawal is direct for ADMIN/REGISTRAR; reason mandatory.
- Discontinuation requires REGISTRAR request and ADMIN approval; reason mandatory.
- Reactivation from `WITHDRAWN` or `DISCONTINUED` requires REGISTRAR request and ADMIN approval; reason mandatory.
- Pending requests do not change student status.
- ADMIN rejection requires a mandatory reason and does not change student status.
- A rejected request can be edited/resubmitted once. If the resubmission is rejected, that request is closed; a new request is required for another attempt.
- REGISTRAR can cancel their own pending request; ADMIN can cancel any pending request. Cancellation reason mandatory.
- No student-initiated request or student portal is included.
- No active enrollment by itself does not make a student `INACTIVE`.

### 4.2 Configurable statuses

ADMIN can create custom student and enrollment statuses and configure permitted incoming/outgoing transitions, terminal behavior, and whether a reason is mandatory.

- A custom status can be deleted only if it has never been used.
- A used status can only be deactivated.
- Deactivation does not change existing student/enrollment records, but blocks new transitions into that status.
- Built-in statuses cannot be deleted.
- Custom status configuration must never bypass role checks, immutable history, transaction safety or other lifecycle invariants.
- Copilot must explicitly design and test how custom statuses interact with automatic completion and student-withdrawal cascades; do not guess.

### 4.3 Enrollment status and repeat attempts

Built-in enrollment statuses:

- `ACTIVE`
- `COMPLETED`
- `WITHDRAWN`
- `CANCELLED`
- `ON_HOLD`

Rules:

- Completing one semester/academic period completes that enrollment only; it does not by itself complete the student's whole course or profile.
- A withdrawn enrollment cannot be reactivated.
- `WITHDRAWN → CANCELLED` is allowed for ADMIN/REGISTRAR with mandatory reason.
- `COMPLETED` and `CANCELLED` are terminal in the built-in model.
- A new attempt for the same student and academic period is allowed after a prior attempt is `WITHDRAWN` or `CANCELLED`.
- A new attempt is blocked while an attempt for that student/period is `ACTIVE`, `ON_HOLD`, or `COMPLETED`.
- Multiple historical attempts are allowed. The current V3 unique key must therefore be replaced by a safe forward migration implementing the approved conditional uniqueness rule. Do not attempt an application-only check; handle concurrent requests at the database/service boundary.
- When student status becomes `WITHDRAWN` or `DISCONTINUED`, all `ACTIVE` and `ON_HOLD` enrollments become `WITHDRAWN` in one transaction, each with its own immutable history entry and the same reason.
- `COMPLETED`, `CANCELLED`, and already `WITHDRAWN` enrollments remain unchanged.
- When student profile becomes `COMPLETED`, any `ON_HOLD` enrollment remains `ON_HOLD`.

### 4.4 Program duration and whole-course completion

- Program duration is defined using years and academic periods.
- Default two periods per year; ADMIN can configure the number of periods per program year.
- ADMIN can decide whether a program-structure change affects future admissions only or existing students too, with confirmation.
- Historical program structure and enrollment context must be preserved.
- When a period enrollment becomes `COMPLETED`, check whether all required periods of the relevant course/program are completed.
- If the full course is complete, check for other `ACTIVE` enrollments.
- Any other `ACTIVE` enrollment keeps the student profile `ACTIVE`.
- `ON_HOLD` enrollments do not block automatic student completion and remain `ON_HOLD`.
- If no other `ACTIVE` enrollment exists, automatically change the student profile to `COMPLETED`.
- Completion is for the whole course/program, not a semester.
- Subjects, credits, failed-subject carry-forward, exams, marks, grades and results are outside this increment.

### 4.5 Further education after full course completion

This is a **new admission of an existing student**, not reactivation of the old admission.

- Retain the same student profile and original student number.
- Create a new admission record for the new course.
- ADMIN or REGISTRAR can create it directly; no extra ADMIN approval.
- Generate a unique admission number using the existing number pattern `YYYY{branchCode}{sequence}`, but with a separate admission sequence.
- Use the new admission year and the branch code of the new course.
- Admission number is system-generated and immutable.
- Preserve all previous admission/course/enrollment/completion history.
- Ordinary enrollment creation must not bypass a `COMPLETED` student profile. The distinct new-admission workflow is the approved route.

### 4.6 Course transfer before full course completion

A transfer is not a new admission.

- Keep the same admission and admission number.
- ADMIN and REGISTRAR can transfer directly.
- Mandatory transfer reason.
- Preserve original admission date; record transfer date separately.
- Destination course may already have started if eligible academic periods are available.
- Do not transfer back to a course previously attended under the same admission.
- Do not transfer into a course already completed under the same admission.
- Preserve old course enrollment rows; do not rewrite their course/program/period context.
- Change source-course `ACTIVE` and `ON_HOLD` enrollments to `WITHDRAWN`, each with reason `Course transfer` and its own history.
- Update the existing admission to the destination course and create destination-course initial enrollment record(s).
- Perform the whole transfer in one database transaction; partial transfer is not allowed.
- Returning to a previously attended/completed course requires a separate new admission, subject to institutional admission rules.

### 4.7 Approval requests and audit history

Use three distinct but connected records/concepts:

1. Operational request record — current request state.
2. Append-only request-event history — every submission, version, rejection, resubmission, cancellation, invalidation and decision.
3. Student lifecycle history — approval outcomes and actual student status changes.

Preserve full details of every request version, including reason, actor, timestamps, previous/revised values, changes, rejection details and decision.

- Pending requests are locked; neither ADMIN nor REGISTRAR can edit.
- REGISTRAR must cancel a pending request with a mandatory reason and submit a new independent request if changes are needed.
- A rejected request may be revised/resubmitted once within its workflow; preserve the full original and revised versions.
- A wholly new request is an independent record.
- Invalidate a pending request if the underlying student status changes; ADMIN cannot approve/reject an invalidated request.
- Apply the same invalidation principle to future approval workflows when their underlying record changes in a way that makes the request invalid.
- Rejection, cancellation and invalidation reasons are mandatory.
- History is append-only. Never update/delete old history rows to represent later decisions.

### 4.8 Scheduled transitions

- User-selected effective date and actual recorded date/time are separate.
- Future effective dates are allowed.
- ADMIN/REGISTRAR can schedule ordinary valid transitions.
- Discontinuation/reactivation must use approval workflows; do not schedule them directly to bypass approval.
- Approval requests may specify future effective dates. ADMIN can approve/reject before that date; approved transition executes on the future date.
- ADMIN/REGISTRAR can modify or cancel a schedule before effective date; all revisions are preserved and do not need additional approval.
- At most one pending scheduled transition per student and per enrollment.
- Revalidate original status and transition conditions at execution.
- If student status changes before an approved future transition executes, invalidate that scheduled transition.
- If automatic course completion becomes due before future discontinuation, automatic completion takes precedence and invalidates discontinuation.
- A conflicting new approval request can be accepted, but flag it for ADMIN. Neither action executes until resolved.
- ADMIN can cancel one action or adjust effective dates; if incompatible, cancel one request with mandatory reason. Preserve both original records.

### 4.9 Failure handling, notifications, corrections and reversals

- Check overdue scheduled transitions at application startup and periodically.
- Record failed executions.
- ADMIN receives in-application dashboard notifications only; no email/SMS.
- ADMIN can manually retry a failed scheduled transition; retry revalidates current status and transition conditions.
- If the manual retry also fails, mark that schedule permanently failed. ADMIN must create a new schedule for another attempt.
- Corrections and reversals are new immutable actions referencing the original event and carrying a mandatory explanation.
- REGISTRAR may request correction/reversal; ADMIN approves and executes.
- ADMIN may request, approve and execute their own correction/reversal; no second ADMIN approval.
- Never silently undo later valid transitions. If later events make a correction/reversal unsafe or ambiguous, block it and surface the conflict.

### 4.10 History fields

Student lifecycle history must include at least: student ID, previous/new status, effective date, recorded date/time, actor, reason, action type, and approval details when applicable.

Enrollment lifecycle history must include at least: enrollment ID, student ID, previous/new status, effective date, recorded date/time, actor, reason, action type, approval details when applicable, and program/academic-period context as it existed at transition time.

Course transfer and admission history must preserve the source/destination context, actor, date/time, reason, and immutable links to related enrollments/admissions.

---

## 5. Updated implementation sequence for `vivek`

**Start with Phase 0. Do not repeat Parts 0–3.** Every phase must be completed and reviewed before the next phase begins.

### Phase 0 — Fresh baseline and branch safety (first task)

**Purpose:** Confirm the checked-out local `vivek` matches the audited GitHub branch and establish a test baseline.

Tasks:
1. Confirm `git branch --show-current` is `vivek`.
2. Confirm clean/dirty working tree; do not discard local changes.
3. Fetch remote refs and confirm `origin/vivek`, `origin/main`, and `origin/dev` relationships match this audit.
4. Do not merge/rebase/cherry-pick any branch.
5. Run `./mvnw test` using the documented MySQL/Docker test setup.
6. Run `./mvnw -DskipTests package` after tests if the project workflow requires it.
7. Record test count, failures, database used, and whether the current source is exactly the audited commit.
8. Review the existing lifecycle plan, decision log, tracker and Copilot instructions.

**Gate:** No feature code changes. If the branch is not `vivek`, the working tree is dirty, or tests fail, report the condition and stop for owner direction.

### Phase 1 — Domain design and migration proposal (no implementation until approved)

**Purpose:** Design the minimum compatible data model before creating tables.

Tasks:
1. Map current `Student`, `Program`, `AcademicPeriod`, and `Enrollment` to the approved lifecycle/admission concepts.
2. Propose the smallest model for Admission, student/enrollment status configuration, lifecycle histories, request records/events, scheduled transitions/events, transfer history and notifications.
3. Define which admission is current and how historical admissions are represented.
4. Define immutable snapshots/context for historical program and academic period.
5. Design a database-safe conditional uniqueness strategy for repeat enrollment attempts. MySQL does not provide PostgreSQL-style partial unique indexes; propose a MySQL-compatible solution and test concurrency.
6. Design how custom statuses interact with built-in cascades/completion.
7. Define scheduler retry count/interval and periodic scan interval as proposals only.
8. Identify legacy `Student.course` and `Student.status` migration/backfill implications. Do not infer values.
9. Update the decision log with the approved D-021 onward decisions; clearly mark old D-018 one-enrollment-per-period behavior as superseded.

**Gate:** Submit entity/table diagram, migration plan, constraints, compatibility risks and unresolved technical questions. Wait for explicit owner approval before writing migrations or application code.

### Phase 2 — Student and enrollment status configuration + immutable histories

**Purpose:** Implement status definitions and the core transition engine.

Tasks:
1. Add the five built-in student statuses and five built-in enrollment statuses.
2. Add ADMIN-only custom status configuration and delete-if-unused/deactivate-if-used rules.
3. Implement transition validation and reason requirements in services.
4. Prevent arbitrary lifecycle status edits through generic student profile updates.
5. Add immutable student and enrollment lifecycle history.
6. Record effective date separately from recorded timestamp.
7. Preserve enrollment program/period context in history.
8. Add service, persistence, MVC and security tests.

**Gate:** Invalid transitions and missing reasons fail server-side; history is append-only; ADMIN/REGISTRAR/USER permissions match the approved matrix.

### Phase 3 — Enrollment lifecycle and repeat attempts

**Purpose:** Add enrollment state and change the existing one-enrollment constraint safely.

Tasks:
1. Add enrollment status and built-in transition rules.
2. Allow `WITHDRAWN → CANCELLED` with mandatory reason; do not allow withdrawn enrollment reactivation.
3. Implement repeat attempt after prior `WITHDRAWN` or `CANCELLED`.
4. Block new attempt if a prior attempt for the same student/period is `ACTIVE`, `ON_HOLD`, or `COMPLETED`.
5. Replace V3 uniqueness using a forward-only migration; do not edit V3.
6. Add concurrency-safe enforcement and database tests.
7. Implement atomic student withdrawal/discontinuation cascade for ACTIVE and ON_HOLD enrollments.
8. Keep COMPLETED/CANCELLED/previously WITHDRAWN enrollments unchanged.

**Gate:** Multiple historical attempts work; prohibited duplicate active/held/completed attempts are blocked even under concurrent requests; cascade is atomic and audited.

### Phase 4 — Student discontinuation/reactivation approval workflow

**Purpose:** Implement the request lifecycle.

Tasks:
1. Add operational request record and append-only request-event history.
2. Implement REGISTRAR submission for discontinuation and reactivation.
3. Keep student status unchanged while pending.
4. Implement ADMIN approve/reject; rejection reason mandatory.
5. Implement one-time edit/resubmission after rejection, preserving complete versions/events.
6. Implement cancellation by REGISTRAR (own pending) and ADMIN (any pending), reason mandatory.
7. Lock pending requests against editing.
8. Invalidate requests when student status changes.
9. Record approved outcomes in student lifecycle history.
10. Add role and state-transition tests.

**Gate:** No unauthorized approval, editing, cancellation or status mutation; pending/rejected/cancelled/invalidated/resubmitted request histories remain immutable and complete.

### Phase 5 — Scheduled transitions and failure dashboard

**Purpose:** Implement future-effective transitions and conflict handling.

Tasks:
1. Add scheduled transition records and append-only schedule event/revision history.
2. Schedule ordinary transitions by ADMIN/REGISTRAR.
3. Route discontinuation/reactivation through approval requests only.
4. Support future effective dates on approved requests.
5. Modify/cancel before effective date with full revision history.
6. Enforce one pending schedule per student and per enrollment.
7. Revalidate before execution.
8. Invalidate scheduled transitions when student status changes.
9. Apply completion-over-future-discontinuation precedence.
10. Implement conflict detection and ADMIN resolution.
11. Implement startup and periodic overdue scans using existing Spring/runtime facilities only.
12. Add in-app ADMIN dashboard notifications.
13. Implement ADMIN manual retry and permanent failure after a failed manual retry.

**Gate:** No conflicting or invalid transition executes; scheduler is idempotent; retry does not bypass validation; failure and notification are auditable.

**Still needs owner approval:** automatic retry count/interval and periodic scan interval. Do not invent these values.

### Phase 6 — Academic structure and whole-course completion

**Purpose:** Make the current catalog capable of expressing program duration and semester progression.

Tasks:
1. Extend the existing Program/AcademicPeriod model only as needed to represent program years and configurable periods per year.
2. Default to two periods per year.
3. Add ADMIN configuration and future-only vs existing-student structure-change choice.
4. Preserve historical structure and enrollment context; use explicit version/snapshot semantics.
5. Implement required-period completion checks for an admission/course.
6. Distinguish period enrollment COMPLETED from whole-course student COMPLETED.
7. Check other ACTIVE enrollments; ON_HOLD does not block completion and remains ON_HOLD.
8. Automatically complete the student profile only when the whole course is complete and no other ACTIVE enrollment exists.
9. Invalidate conflicting approved future discontinuation.
10. Add idempotency/concurrency tests.

**Gate:** Semester completion alone never completes the student; whole-course completion follows configured periods; historical structure remains readable and unchanged.

### Phase 7 — Further-education admission and admission number

**Purpose:** Allow a completed student to return for a different course without creating a duplicate person.

Tasks:
1. Add a separate Admission model under the existing Student profile.
2. Implement independent admission-number sequence using `YYYY{branchCode}{sequence}`.
3. Use the new admission year and destination course branch code.
4. Keep student number unchanged.
5. Allow ADMIN/REGISTRAR to create a new admission directly.
6. Block ordinary enrollment creation for a COMPLETED student; do not use generic profile reactivation.
7. Preserve all previous admissions, completed course history and enrollment history.
8. Add uniqueness, concurrency, role and regression tests.

**Gate:** A returning student retains one profile/student number and gets a new admission number; old admissions are immutable; ordinary enrollment cannot bypass the new-admission flow.

### Phase 8 — Course transfer inside an existing admission

**Purpose:** Support a student changing courses before full course completion.

Tasks:
1. Validate source admission, destination course and eligible academic periods.
2. Prevent transfer back to a course previously attended under the same admission.
3. Prevent transfer into a course already completed under that admission.
4. Allow transfer into an already-started course when eligible periods exist.
5. Require mandatory transfer reason.
6. Preserve original admission date and record transfer date separately.
7. Withdraw source-course ACTIVE and ON_HOLD enrollments with reason `Course transfer`.
8. Preserve old enrollment rows and source course/period context.
9. Update the same admission to the destination course and create destination enrollments.
10. Record immutable course-transfer history.
11. Make the entire operation one transaction.

**Gate:** No partial transfer; old enrollment history is not rewritten; same admission number remains; ADMIN and REGISTRAR can transfer, USER cannot.

### Phase 9 — Corrections, reversals and audit review

**Purpose:** Allow safe correction without changing past facts.

Tasks:
1. Implement correction/reversal as new events referencing original history.
2. Require mandatory explanation.
3. REGISTRAR requests; ADMIN approves/executes.
4. ADMIN may request/approve/execute their own; no second ADMIN approval.
5. Block corrections that silently contradict later legitimate events.
6. Provide readable history across student, enrollment, admission, transfer, request and scheduled-transition records.

**Gate:** Original events are never changed/deleted; every correction/reversal is traceable and permission-tested.

### Phase 10 — UI integration, regression and documentation

**Purpose:** Deliver the workflows through the existing application UI and verify the complete increment.

Tasks:
1. Use existing Thymeleaf, Bootstrap and vanilla JavaScript only.
2. Add lifecycle controls, admission list/new admission, course transfer, approval queues, schedule management, conflict resolution, history views and ADMIN failure dashboard.
3. Preserve CSRF, server-side validation and role checks.
4. Add/update DTOs only where API exposure is approved; do not assume new public endpoints.
5. Run all tests and build; test clean database migration and upgrade from a representative V4 database.
6. Reconcile data; do not backfill free-text course/status values without an approved mapping.
7. Update README, Copilot instructions only if needed, decision log, lifecycle plan, tracker, database structure and architecture diagrams.
8. Mark a feature Implemented only after its tests and migration gates pass.

**Gate:** All relevant tests/builds pass; migrations are verified; no existing data is lost or silently reinterpreted; docs match actual code.

---

## 6. Required Copilot workflow for every phase

Copilot must:

1. State the phase goal and out-of-scope items.
2. Inspect the exact current files and callers before editing.
3. List intended file changes, migration changes and tests before coding.
4. Identify unresolved business/technical decisions and ask before making assumptions.
5. Implement only the approved phase.
6. Add tests for success, validation, authorization, conflicts, rollback and relevant concurrency.
7. Run focused tests, then the full test suite where possible.
8. Review the diff for unrelated changes, dependency additions, security regressions, destructive migrations and historical-data mutation.
9. Update documentation.
10. Report changed files, migration versions, commands/results, manual checks, unresolved risks and next phase.
11. Stop and wait for project-owner approval before beginning the next phase.

### Required phase report

```text
Phase:
Status: Complete / Blocked / Partially complete

Implemented:
- ...

Files changed:
- ...

Database:
- Migration(s):
- Legacy-data impact:

Tests:
- Command:
- Exact result:

Security:
- ...

Documentation:
- ...

Unresolved decisions / risks:
- ...

Next phase:
- ...
```

---

## 7. Technical and product questions that must not be guessed

Raise these at the relevant phase gate:

1. Scheduler retry count/interval and periodic scan interval.
2. MySQL-compatible strategy for enforcing conditional uniqueness of enrollment attempts.
3. Exact program-year/academic-period schema and historical structure versioning.
4. Definition of an “available academic period” for transfer into an already-started course.
5. How custom statuses interact with built-in completion and withdrawal/discontinuation cascades.
6. Complete transition matrix and reason requirements for any transition not explicitly approved.
7. Legacy mapping for existing free-text `Student.course` and `Student.status`; do not infer.
8. Whether new workflows require REST endpoints or remain MVC-only in the first implementation.
9. Exact representation of admission history/current admission when one student has multiple admissions.
10. Any institution-specific admission/transfer eligibility rule not stated above.

For each, propose the smallest solution compatible with the current stack and wait for approval if it changes business behavior or historical semantics.

---

## 8. Explicitly out of scope

Do not implement subjects, credits, failed-subject carry-forward, exams, marks, grades, results, GPA/CGPA, attendance, fees, payments, guardian portal, student portal, document uploads, CSV import, email/SMS, external integrations, SSO, microservices, separate frontend, React/Angular/Vue, Node tooling, new databases, message brokers, caches, AI features, or any new dependency without a separate approval.

---

## 9. Definition of done

The lifecycle increment is complete only when:

- All approved lifecycle, enrollment, approval, scheduling, completion, admission, transfer and audit rules are implemented.
- All phases pass their acceptance gates.
- V1–V4 remain unchanged; new schema changes use forward-only Flyway migrations.
- Existing data is preserved and legacy mapping is explicitly approved.
- All lifecycle/request/schedule/admission/transfer histories are append-only through application workflows.
- Atomic operations are transactional and concurrency-sensitive rules are database-protected.
- ADMIN/REGISTRAR/USER permissions are enforced server-side.
- Existing student CRUD, student-number generation, catalogs, enrollments, login and Docker workflow continue to work.
- Full tests and build pass.
- UI remains Thymeleaf/Bootstrap/vanilla JavaScript.
- Documentation accurately reflects shipped behavior.
- No unapproved technology or out-of-scope feature is introduced.

**Final instruction:** The audited `vivek` branch already contains Parts 0–3. Do not repeat them. Start with Phase 0 baseline verification, then implement Part 4 onward on `vivek` only, one phase at a time, with explicit owner approval at each gate.
