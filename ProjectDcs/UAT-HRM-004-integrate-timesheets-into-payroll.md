# UAT-HRM-004 — Integrate approved timesheets into payroll

@BABOK Related: UC-HRM-004-001, BR-HRM-04, BR-HRM-03, BR-COM-02
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-004-001-integrate-timesheets-into-payroll.md`

## Objective

Prove only approved hours reach payroll, map to elements, and reconcile.

## Preconditions

- Timesheets with approved and unapproved entries exist.

## Test Cases

### TC1 — Only approved hours

- **Given** mixed submitted/approved entries
- **When** payroll collects hours
- **Then** only approved entries are included

### TC2 — Invalid hours rejected

- **Given** an entry with 0 or >24 hours
- **When** validation runs
- **Then** it is rejected before payroll

### TC3 — Element mapping

- **Given** approved hours exist
- **When** payroll runs
- **Then** hours map to the configured pay elements

### TC4 — Reconcile

- **Given** payroll completes
- **When** totals are compared
- **Then** they reconcile to approved timesheets

## Traceability

- **Use Case(s):** UC-HRM-004-001
- **Business Requirements:** BR-HRM-04, BR-HRM-03, BR-COM-02
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-004-001-integrate-timesheets-into-payroll.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-004-001-integrate-timesheets-into-payroll.md`
**Children:** _none_
**Requirements tested:** BR-HRM-04, BR-HRM-03, BR-COM-02
