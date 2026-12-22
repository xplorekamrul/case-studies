![HRplus — Musea Foods case study](./assets/hero.svg)

<sub>[← Turf](../05-turf/README.md) · [All case studies](../README.md) · Case study 06 of 12 · [EduPlus →](../07-eduplus/README.md)</sub>

<p align="center"><img src="./assets/icon.svg" alt="Project icon" width="110"/></p>

# 👥 HRplus — Musea Foods

> HRIS where hardware punches, shifts and page-wise permissions must agree

## 🎯 At a glance

| | |
|---|---|
| **Status** | Live (login-walled) |
| **Live** | https://hris.museafoods.com/ |
| **Role** | Solo full-stack — architecture, build, deploy, operate |
| **Stack** | Next.js · TypeScript · Prisma · MySQL · Next-Auth |
| **Users** | HR team, managers, employees |
| **Domain** | HR information system for Musea Foods — attendance, shifts, leave, permissions and reporting |
| **Core promise** | Attendance, leave and payroll-facing reports agree because they are derived from the same immutable punches and rules |
| **Case-study scope** | Sanitised engineering case study — architecture and decisions only, no client code or data |

---

## ⚠️ The problem

Factory/office HR runs on device punches, rotating shifts and timezone-sensitive calculations. When attendance, leave and payroll reports disagree, HR loses trust in the system and returns to spreadsheets.

### Why HR systems lose trust

- **Punches are edited to fix reports.** Once a raw punch can be quietly changed, no later number can be explained or audited.
- **Shifts cross midnight and timezones.** A punch that looks "late" in server time may be on time in the shift's local context, and grace rules decide which side of the line it falls on.
- **Permissions are role names, not capabilities.** "Manager" means different page access for different teams; hiding a button is not the same as denying the data behind it.
- **Reports are cached snapshots.** A fast report that disagrees with today's corrected roster is worse than a slower report that is right.
- **Spreadsheets become the real system.** Every disagreement pushes HR back to a parallel spreadsheet, and then there are two sources of truth.

### Constraints that shape the design

- Hardware devices produce the punches; the system must ingest what devices send, not what HR wishes they sent.
- Rotating shifts and grace rules are business rules, so they must be explicit data and logic, not hard-coded assumptions.
- HR, managers and employees need different visibility, enforced where data is served, not only where buttons are drawn.
- Reports must be exportable (PDF / Excel) because HR work continues outside the system.

---

## 👤 Users and personas

| Persona | Goal | Main frustrations today | What the system must give them |
|---|---|---|---|
| **HR team** | Run attendance, leave and reporting for the whole organisation | Disputed numbers, spreadsheet reconciliation, permission requests | Explainable results, page-wise permission control, trustworthy PDF/Excel reports |
| **Manager** | See and manage their team's attendance and leave | Seeing too much or too little; reports that disagree with HR's | Manager-scoped visibility that matches HR's numbers |
| **Employee** | Have their punches, shifts and leave recorded correctly | Being marked late/absent by a calculation nobody can explain | Correct shift assignment and results derived from their actual punches |

---

## 🛠️ What was built

### 🕐 Attendance

- Hardware device punch ingestion
- Shift assignment, grace rules, timezone-correct calculation
- Raw punches stored immutably; attendance results derived from punches plus rules, never hand-edited
- Corrections handled as new records with a reason, preserving the original punch (see ADR 0001)
- Recalculation from rules when rosters or grace rules change, instead of patching results one by one

### 🔑 Access

- Page-wise permission model (RBAC beyond role names)
- Manager-scoped visibility
- The same permission map checked server-side for pages and APIs (see ADR 0002)
- Permissions granted per page/capability, so two people with the same role title can hold different access where the business needs it

### 📊 Reporting

- PDF / Excel report generation
- Attendance, leave and shift reports from one source of truth
- Reports always computed from source data at generation time, even where lists are cached for speed
- Export formats that fit how HR already shares and files reports outside the system

---

## 🎬 Use cases

### 1. Device punch becomes an attendance result

- **Actor:** Employee (punching), system (calculation)
- **Precondition:** Employee is assigned to a shift through the roster.
- **Flow:**
  1. Hardware device records the punch and it is ingested.
  2. Punch is stored as an immutable raw record.
  3. System applies shift assignment, grace rules and timezone-correct calculation.
  4. Attendance result is derived and visible to HR and the scoped manager.
- **Edge cases:**
  - Punch near midnight on a rotating shift — assigned to the correct shift day by rule, not by server date.
  - Duplicate or repeated punches — raw records are kept; derivation decides which punches count.
  - Punch arrives late from a device — result recalculates from the full raw set.

### 2. HR corrects a disputed attendance day

- **Actor:** HR team
- **Precondition:** An employee disputes a late/absent result.
- **Flow:**
  1. HR opens the day and inspects raw punches, shift, roster and grace rules together.
  2. If an input was wrong, HR corrects the input or adds a correction record with a reason.
  3. Attendance result is recalculated from source data.
  4. Reports regenerated afterwards reflect the corrected derivation.
- **Edge cases:**
  - The punch itself was wrong — it is not edited; a correction record explains the adjustment.
  - Roster was wrong for a whole team — recalculation fixes the group consistently, not person by person.
  - Payroll-facing report already exported — a fresh export is generated from source; the old file is understood as a snapshot.

### 3. Manager views only their team

- **Actor:** Manager
- **Precondition:** Manager holds page permissions scoped to their team.
- **Flow:**
  1. Manager signs in with Next-Auth.
  2. Pages and APIs check the same page-wise permission map server-side.
  3. Attendance and leave views return only the manager's scope.
- **Edge cases:**
  - Manager requests another team's data directly via API — denied by the same server-side check, not merely hidden in UI.
  - Permission is revoked — subsequent requests fail the check immediately.
  - Two managers share a role title but different pages — grants differ per person/page as configured.

### 4. HR generates attendance, leave and shift reports

- **Actor:** HR team
- **Precondition:** Punches, rosters, shifts and leave are recorded for the period.
- **Flow:**
  1. HR selects report type and period.
  2. System computes the report from source data at generation time.
  3. HR exports PDF or Excel for filing/sharing.
- **Edge cases:**
  - Cached list data is stale — report still computes from source, so numbers do not inherit cache staleness.
  - Large period requested — generation may take longer; correctness is not traded for speed.
  - Leave and attendance overlap — both derive from the same records, so the reports agree.

### 5. HR grants page-wise access to a new user

- **Actor:** HR team / administrator
- **Precondition:** New user account exists and needs defined access.
- **Flow:**
  1. Administrator grants the specific pages the user needs.
  2. Grants are stored as page permissions, beyond a role name.
  3. Every page and API request for that user is checked against the grants server-side.
- **Edge cases:**
  - User needs one sensitive page but not its neighbours — page-wise grants allow exactly that.
  - Access needs auditing later — grants are explicit records, not inferred from a title.

---

## 🏗️ Architecture

![HRplus — Musea Foods architecture](./assets/architecture.svg)

**Core flow:** Device punch → immutable raw record → shift/timezone calculation → attendance result → reports

### Architecture layers

| Layer | Responsibility | Notes |
|---|---|---|
| **Presentation** | HR, manager and employee screens; report and roster views | Next.js + TypeScript; UI hiding is convenience, never the security boundary |
| **Application / domain** | Punch ingestion, shift/grace/timezone calculation, leave and roster logic, report generation | Results are derived; inputs are corrected, outputs are recalculated |
| **Identity & access** | Authentication and page-wise permission checks | Next-Auth for sign-in; one permission map checked server-side on pages and APIs |
| **Persistence** | Employees, devices, punches, shifts, rosters, leave, roles, page permissions, reports | Prisma over MySQL; raw punches are append-only |
| **External touchpoints** | Hardware attendance devices; PDF/Excel consumers in HR workflows | Devices are data producers, not trusted editors of results |

---

## 🔄 Data flow, step by step

1. An employee punches on a hardware device.
2. The punch is ingested and stored as an immutable raw record tied to the employee and device.
3. The system resolves the employee's shift from the roster for that period.
4. Grace rules and timezone-correct calculation are applied to the raw punches.
5. An attendance result is derived — present, late, absent or on leave — from punches, shift and leave records together.
6. HR and scoped managers view results through pages guarded by page-wise permissions.
7. Any correction changes an input or adds a reasoned correction record, then triggers recalculation.
8. Report generation recomputes from source data and renders PDF or Excel.
9. Exported reports are snapshots of a derivation that can be re-run and explained at any time.

---

## 🗂️ Key entities and data model

**Key entities:** Employee · Device · Punch · Shift · Roster · LeaveRequest · Role · PagePermission · Report

| Entity | Represents | Important relationships / invariants |
|---|---|---|
| **Employee** | A person whose attendance and leave are managed | Has punches, roster entries and leave requests |
| **Device** | A hardware punch source | Produces punches; never edits results |
| **Punch** | One raw device record | Immutable and append-only; corrections are separate records with reasons |
| **Shift** | A work pattern with timing and grace rules | Assigned through rosters; drives calculation |
| **Roster** | Which employee works which shift, when | Input to derivation; fixing a roster recalculates results |
| **LeaveRequest** | Approved/recorded leave | Reconciled with attendance so absence and leave agree |
| **Role** | A grouping of users | Starting point only — real access is page-wise |
| **PagePermission** | A grant of access to a specific page/capability | Checked server-side on every page and API request |
| **Report** | A generated attendance/leave/shift output | Computed from source data at generation time; PDF/Excel export |

---

## ⚔️ Engineering conflicts — and how they were resolved

| Conflict | Resolution | Trade-off accepted |
|---|---|---|
| Raw punches vs truth | Punches stored immutably; results recalculated from rules, never hand-edited. | Recalculation cost; every number explainable. |
| Flexible permissions vs safety | Page-wise grants checked server-side on every request, not hidden buttons. | Permission admin is heavier; audit is straightforward. |
| Cache speed vs report freshness | Cached lists, reports always computed from source data. | Report generation slower; numbers never stale. |

### Conflict 1: Raw punches vs truth

- **Options considered:**
  - Let HR edit punches/results directly — quick fixes, destroyed auditability.
  - Lock everything with no correction path — auditable, but real device/roster errors become permanent.
  - Immutable punches, reasoned correction records, derived results — corrections stay possible and explainable.
- **Resolution:** Punches are append-only; results are recalculated from rules and never hand-edited (ADR 0001).
- **Trade-off accepted:** Recalculation cost and growing storage; every number explainable and disputes resolvable.

### Conflict 2: Flexible permissions vs safety

- **Options considered:**
  - Role names only — simple, but too coarse for real HR/manager differences.
  - Hide buttons in the UI — looks restricted, leaks through APIs.
  - Page-wise grants checked server-side on pages and APIs from one map — heavier admin, real enforcement.
- **Resolution:** Page-wise permission model beyond role names, enforced server-side on every request (ADR 0002).
- **Trade-off accepted:** Permission administration is heavier; audit is straightforward.

### Conflict 3: Cache speed vs report freshness

- **Options considered:**
  - Cache everything including reports — fast, but stale numbers destroy HR trust.
  - Cache nothing — always fresh, but everyday lists pay the full computation cost.
  - Cache lists, compute reports from source — speed where staleness is tolerable, freshness where numbers are filed and paid on.
- **Resolution:** Cached lists; attendance, leave and shift reports always computed from source data.
- **Trade-off accepted:** Report generation is slower; numbers are never stale.

---

## 🔐 Security

- **Authentication:** sign-in handled with Next-Auth; the live system is login-walled at https://hris.museafoods.com/.
- **Authorisation:** page-wise permissions checked server-side on every page and API request — hidden UI is never the control.
- **Scoped visibility:** managers see their scope only, enforced where data is served.
- **Auditability:** immutable punches and reasoned corrections make silent tampering detectable.
- **Sensitive data:** employee attendance and leave data stay inside the login-walled system; this case study contains no real employee data.
- **Secrets handling:** credentials and connection details stay in environment configuration, never in the repository or case-study material. `[Md to confirm any additional controls to publish]`

---

## 🧪 Testing

The highest-value test areas for this system are the calculations and the permission boundary:

- **Timezone and grace-rule calculation:** punches around shift start, grace boundaries and midnight resolve to the expected result.
- **Derivation correctness:** known punch/roster/leave sets produce known attendance results; recalculation after an input correction changes exactly the affected results.
- **Immutability:** raw punches cannot be edited through application paths; corrections create new reasoned records.
- **Permission enforcement:** page and API requests without the required grant are denied, including direct API access and out-of-scope manager requests.
- **Report agreement:** attendance, leave and shift reports for a period agree with a fresh derivation from source data.
- **Export generation:** PDF and Excel outputs render the computed report faithfully.
- Test counts, coverage and CI details: `[Md to confirm]`

---

## 🚀 Deployment and operations

- **Status:** live and login-walled at https://hris.museafoods.com/.
- **Role:** solo full-stack — architecture, build, deploy, operate.
- **Runtime shape:** Next.js application with Prisma over MySQL; hardware devices feed punches into the system.
- **Operational concerns:** device punch ingestion health, roster/shift configuration changes, permission administration, and report generation load.
- **Releases and backups:** `[Md to confirm deployment platform, release process and backup cadence to publish]`
- **Change discipline:** rule changes (shifts, grace, rosters) are data changes followed by recalculation, not code edits to past results.

---

## 📈 Observability and failure handling

| Failure | Expected behaviour | Why it matters |
|---|---|---|
| Device stops sending punches | Missing punches surface as attendance gaps for HR to investigate, not as silently edited results | HR can distinguish device failure from absence |
| Punch arrives late | Result recalculates from the full immutable raw set | Late data improves truth instead of conflicting with it |
| Roster or grace rule was wrong | Correct the input, recalculate affected results, regenerate reports | Group fixes stay consistent |
| Permission misconfigured | Server-side checks deny access until grants are corrected | Misconfiguration fails closed, not open |
| Report generation is slow | Report still computes from source; lists remain cached and usable | Freshness is protected where numbers are filed |

- **What to watch:** punch ingestion gaps, recalculation outcomes, denied permission attempts, report generation time. `[Md to confirm monitoring tooling to publish]`
- **Guiding rule:** fail closed on access and fail explainable on numbers — never silently patch a result.

---

## 📊 Metrics

> Numbers are published only when verified. Placeholders stay until Md confirms them — no invented metrics.

| Metric | Value |
|---|---|
| Employees managed | `[Md to confirm]` |
| Punches processed / day | `[Md to confirm]` |
| Report generation time | `[Md to confirm]` |
| Attendance dispute rate | `[Md to confirm]` |
| Devices connected | `[Md to confirm]` |
| Reports generated / month | `[Md to confirm]` |

---

## 📸 Screenshots

Capture sanitised screens only: demo/test data, no real names, phone numbers, payments or credentials.

| Screen | File | Status |
|---|---|---|
| Attendance dashboard | `screenshots/01.png` | To capture — sanitised, no real user data |
| Shift roster | `screenshots/02.png` | To capture — sanitised, no real user data |
| Permission matrix | `screenshots/03.png` | To capture — sanitised, no real user data |
| Report export | `screenshots/04.png` | To capture — sanitised, no real user data |

### Screenshot checklist

- [ ] Attendance dashboard with demo employees and derived results
- [ ] Shift roster showing rotating-shift assignment
- [ ] Permission matrix showing page-wise grants
- [ ] Report export (PDF/Excel) with demo data
- [ ] Confirm no real employee names, IDs or credentials are visible
- [ ] Use consistent width and crop browser chrome, per [screenshots/README.md](screenshots/README.md)

---

## 🗺️ Roadmap

- [Md to confirm roadmap items]
- Candidate themes to confirm before publishing: `[Md to confirm]` — which HR workflows, if any, are planned next and safe to name publicly.

---

## 📐 Architecture decisions

- [ADR 0001 — Immutable punches, derived results](docs/adr/0001-immutable-punches-derived-results.md)
- [ADR 0002 — Server-checked page permissions](docs/adr/0002-server-checked-page-permissions.md)

---

<sub>Production code is private. Sanitised engineering case study — architecture and decisions only, no client code or data. · [← Turf](../05-turf/README.md) · [All case studies](../README.md) · [EduPlus →](../07-eduplus/README.md)</sub>
