# UAT-HRM-003 — Run payroll from gross to net

@BABOK Related: UC-HRM-003-001, BR-HRM-03, BR-COM-04
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-003-001-run-payroll-gross-to-net.md`

## Objective

Prove gross-to-net is computed, posted and retained, and incomplete employees are flagged.

## Preconditions

- Salary structures, pay elements and approved leave exist.

## Test Cases

### TC1 — Compute gross-to-net

- **Given** a pay period with complete employees
- **When** payroll runs
- **Then** gross, deductions and net are computed per employee

### TC2 — Post to GL

- **Given** the payroll run completes
- **When** the GL is inspected
- **Then** balanced entries are posted

### TC3 — Missing structure

- **Given** an employee lacks a salary structure
- **When** payroll runs
- **Then** the employee is flagged and excluded, not paid zero

### TC4 — Re-run period

- **Given** the same period is run twice
- **When** the second run completes
- **Then** it is idempotent or explicitly versioned

### TC5 — History retained

- **Given** a run completes
- **When** history is opened
- **Then** the run is retained and reportable

## Traceability

- **Use Case(s):** UC-HRM-003-001
- **Business Requirements:** BR-HRM-03, BR-COM-04
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-003-001-run-payroll-gross-to-net.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-003-001-run-payroll-gross-to-net.md`
**Children:** _none_
**Requirements tested:** BR-HRM-03, BR-COM-04
