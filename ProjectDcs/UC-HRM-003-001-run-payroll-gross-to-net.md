# UC-HRM-003-001 — Run payroll from gross to net

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-03, BR-COM-04

## Use Case
Compute gross-to-net for a pay period from the salary structure, pay elements and leave, post the result, and retain history.

## Actors
- **Primary:** Payroll officer

## Preconditions
1. Salary structures and pay elements exist.
2. Leave/absence inputs are available (UC-HRM-001-001).

## Flow
1. Select the pay period and employees.
2. Gather salary structure, pay elements (BASIC/HRA/TAX/SS/HI/RF) and approved leave.
3. Compute gross, deductions and net per employee.
4. Run the batch job and post the payroll to the GL.
5. Store the run in payroll history and make it reportable.

## Alternative / Exception Flows
- A1 **Missing salary structure** — the employee is flagged and excluded, not silently paid zero.
- A2 **Negative net** — refused for correction.
- A3 **Re-run same period** — idempotent or explicitly versioned.

## Acceptance
1. Gross, deductions and net are computed per employee.
2. The run posts balanced GL entries.
3. History is retained and reportable.
4. Incomplete employees are flagged, not silently dropped.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-03`
**Children:** _none_
**Requirements covered:** BR-HRM-03, BR-COM-04
**Tests:** UAT-HRM-003
