# UC-HRM-011-001 — Import OrangeHRM employees into FrontAccounting for payroll

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-011

## Use Case
Import employees from OrangeHRM into FA persons/employment so they can be paid, without losing or duplicating records.

## Actors
- **Primary:** HR administrator

## Preconditions
1. An OrangeHRM export/extract is available.
2. FA person/employment tables and payroll structures exist.

## Flow
1. Extract employees from OrangeHRM.
2. Map fields to FA persons and employment rows.
3. Import, creating or linking each employee and recording provenance.
4. Reconcile counts against the extract and report exceptions.

## Alternative / Exception Flows
- A1 **Duplicate employee** — linked, not duplicated.
- A2 **Missing required field** — rejected with a reason.
- A3 **Partial failure** — transactional rollback, resumable.

## Acceptance
1. Employees are created/linked without duplication.
2. Provenance and exceptions are recorded.
3. Imported employees are payroll-ready.
4. A failed import rolls back atomically.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-011`
**Children:** _none_
**Requirements covered:** BR-HRM-011
**Tests:** UAT-HRM-010
