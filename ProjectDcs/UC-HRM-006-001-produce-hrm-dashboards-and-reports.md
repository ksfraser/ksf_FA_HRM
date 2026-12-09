# UC-HRM-006-001 — Produce HRM dashboards and reports

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-06, BR-COM-01, BR-COM-04

## Use Case
Render the employee directory, department summary, payroll summary, benefits summary and leave-balance reports from consistent `get_dto` schemas.

## Actors
- **Primary:** HR manager (read-only reporting area)

## Preconditions
1. Underlying employee/payroll/leave/benefit data exists.
2. The reports tab uses the module-wide read-only security area.

## Flow
1. Open the reports tab.
2. Choose one of the five reports.
3. The report queries via the `get_dto` schema.
4. Optional refresh jobs (BR-COM-04) keep aggregates current.
5. The user views or exports the report.

## Alternative / Exception Flows
- A1 **No data** — an explicit empty result.
- A2 **Unauthorized** — denied by the read-only area.
- A3 **Stale aggregate** — refresh indicator shown.

## Acceptance
1. All five reports render real data (no stub list).
2. Figures come from the shared `get_dto` schema.
3. Access is read-only and RBAC-scoped.
4. Empty results are explicit.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-06`
**Children:** _none_
**Requirements covered:** BR-HRM-06, BR-COM-01, BR-COM-04
**Tests:** UAT-HRM-006
