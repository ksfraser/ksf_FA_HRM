# UC-HRM-004-001 — Integrate approved timesheets into payroll

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-04, BR-HRM-03, BR-COM-02

## Use Case
Feed approved timesheet hours into the payroll run as pay-element inputs without direct cross-table reads.

## Actors
- **Primary:** Payroll officer

## Preconditions
1. Timesheets exist with submitted/approved/rejected states.
2. Payroll element engine (UC-HRM-003-001) is available.

## Flow
1. Collect only approved timesheet entries for the period.
2. Validate hours (0 < h ≤ 24) and dates.
3. Map hours to the configured pay elements.
4. Include them in the payroll run and reconcile to the timesheet totals.

## Alternative / Exception Flows
- A1 **Unapproved entries** — excluded.
- A2 **Invalid hours** — rejected before payroll.
- A3 **Duplicate period import** — de-duplicated.

## Acceptance
1. Only approved hours reach payroll.
2. Hours map to the correct elements.
3. Payroll totals reconcile to approved timesheets.
4. No direct cross-module table reads.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-04`
**Children:** _none_
**Requirements covered:** BR-HRM-04, BR-HRM-03, BR-COM-02
**Tests:** UAT-HRM-004
