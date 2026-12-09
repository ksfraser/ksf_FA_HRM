# UAT-HRM-005 — Onboard and offboard an employee

@BABOK Related: UC-HRM-005-001, BR-HRM-05, BR-COM-02, BR-COM-03
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-005-001-onboard-and-offboard-an-employee.md`

## Objective

Prove onboarding/offboarding transitions, notifications, and access deactivation.

## Preconditions

- A person/employment record exists.

## Test Cases

### TC1 — Onboard

- **Given** a new hire
- **When** onboarding starts
- **Then** the checklist and probation window are set

### TC2 — Probation milestone

- **Given** probation end approaches
- **When** the scheduler runs
- **Then** a notification fires

### TC3 — Offboard with reason

- **Given** an employee separates
- **When** offboarding runs
- **Then** the reason is required and recorded

### TC4 — Access deactivated

- **Given** offboarding completes
- **When** access is inspected
- **Then** the account is deactivated

### TC5 — Rehire keeps history

- **Given** a former employee returns
- **When** a new lifecycle starts
- **Then** history is retained

## Traceability

- **Use Case(s):** UC-HRM-005-001
- **Business Requirements:** BR-HRM-05, BR-COM-02, BR-COM-03
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-005-001-onboard-and-offboard-an-employee.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-005-001-onboard-and-offboard-an-employee.md`
**Children:** _none_
**Requirements tested:** BR-HRM-05, BR-COM-02, BR-COM-03
