# UAT-HRM-006 — Produce HRM dashboards and reports

@BABOK Related: UC-HRM-006-001, BR-HRM-06, BR-COM-01, BR-COM-04
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-006-001-produce-hrm-dashboards-and-reports.md`

## Objective

Prove the five reports render real data from the shared schema and respect read-only RBAC.

## Preconditions

- Employee/payroll/leave/benefit data exists; a read-only user and an unauthorized user exist.

## Test Cases

### TC1 — Five reports render

- **Given** data exists
- **When** each report is opened
- **Then** all five show real output, not a stub list

### TC2 — Schema consistency

- **Given** reports are opened
- **When** fields are inspected
- **Then** figures come from the shared get_dto schema

### TC3 — Empty result

- **Given** no matching data
- **When** a report is run
- **Then** an explicit empty result is shown

### TC4 — RBAC

- **Given** an unauthorized user
- **When** reports are opened
- **Then** access is denied

### TC5 — Refresh indicator

- **Given** an aggregate is stale
- **When** the report is opened
- **Then** a refresh indicator is shown

## Traceability

- **Use Case(s):** UC-HRM-006-001
- **Business Requirements:** BR-HRM-06, BR-COM-01, BR-COM-04
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-006-001-produce-hrm-dashboards-and-reports.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-006-001-produce-hrm-dashboards-and-reports.md`
**Children:** _none_
**Requirements tested:** BR-HRM-06, BR-COM-01, BR-COM-04
