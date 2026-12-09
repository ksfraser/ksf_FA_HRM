# UAT-HRM-010 — Import OrangeHRM employees for payroll

@BABOK Related: UC-HRM-011-001, BR-HRM-011
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-011-001-import-orangehrm-employees.md`

## Objective

Prove OrangeHRM employees import without duplication and become payroll-ready, with rollback on failure.

## Preconditions

- An OrangeHRM extract and matching FA structures exist.

## Test Cases

### TC1 — Import creates employees

- **Given** a clean extract
- **When** the import runs
- **Then** employees are created and payroll-ready

### TC2 — Duplicate linked

- **Given** an employee already exists
- **When** the import runs
- **Then** it links, not duplicates

### TC3 — Missing field

- **Given** an extract row lacks a required field
- **When** the import runs
- **Then** the row is rejected with a reason

### TC4 — Rollback

- **Given** a partial failure occurs
- **When** the import runs
- **Then** it rolls back atomically

### TC5 — Reconcile counts

- **Given** the import completes
- **When** counts are compared
- **Then** they match the extract and exceptions are reported

## Traceability

- **Use Case(s):** UC-HRM-011-001
- **Business Requirements:** BR-HRM-011
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-011-001-import-orangehrm-employees.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-011-001-import-orangehrm-employees.md`
**Children:** _none_
**Requirements tested:** BR-HRM-011
