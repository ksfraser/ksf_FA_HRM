# UAT-HRM-008 — Provide the employee self-service portal

@BABOK Related: UC-HRM-008-001, BR-HRM-08, BR-HRM-01, BR-HRM-05, BR-HRM-07, BR-COM-03
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-008-001-employee-self-service-portal.md`

## Objective

Prove an employee sees and acts only on their own records inside the existing session.

## Preconditions

- One user is linked to an employee; one user is not.

## Test Cases

### TC1 — Own data only

- **Given** a linked employee signs in
- **When** the portal opens
- **Then** only their leave/payslip/onboarding/certs are shown

### TC2 — Raise leave

- **Given** a linked employee
- **When** a leave request is submitted
- **Then** it enters the approval workflow

### TC3 — Other employee denied

- **Given** a linked employee
- **When** another employee’s record is requested
- **Then** it is denied

### TC4 — Unlinked user

- **Given** a user with no employee id
- **When** the portal is opened
- **Then** access is refused

### TC5 — Empty payslip

- **Given** no payslip exists yet
- **When** the payslip view opens
- **Then** an explicit empty state is shown

## Traceability

- **Use Case(s):** UC-HRM-008-001
- **Business Requirements:** BR-HRM-08, BR-HRM-01, BR-HRM-05, BR-HRM-07, BR-COM-03
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-008-001-employee-self-service-portal.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-008-001-employee-self-service-portal.md`
**Children:** _none_
**Requirements tested:** BR-HRM-08, BR-HRM-01, BR-HRM-05, BR-HRM-07, BR-COM-03
