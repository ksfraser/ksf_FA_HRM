# UAT-HRM-001 — Handle a leave request and its approval

@BABOK Related: UC-HRM-001-001, BR-HRM-01, BR-COM-01, BR-COM-02, BR-COM-03, BR-COM-04
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-001-001-handle-a-leave-request-and-approval.md`

## Objective

Prove leave requests route through the approval state machine, update balances on approval and accrue on schedule.

## Preconditions

- An employee with a leave balance and an approver exist.

## Test Cases

### TC1 — Submit and approve

- **Given** a valid leave request
- **When** the approver approves
- **Then** the balance is debited and history records the decision

### TC2 — Reject leaves balance

- **Given** a valid leave request
- **When** the approver rejects with a reason
- **Then** the balance is unchanged and the reason is recorded

### TC3 — Insufficient balance

- **Given** a request exceeding the balance
- **When** submission is attempted
- **Then** it is refused with the shortfall

### TC4 — Self-approval blocked

- **Given** the requester is also the approver
- **When** approval is attempted
- **Then** the guard blocks it

### TC5 — Accrual runs

- **Given** the accrual job is due
- **When** the scheduler runs
- **Then** entitlement is topped up and auditable

## Traceability

- **Use Case(s):** UC-HRM-001-001
- **Business Requirements:** BR-HRM-01, BR-COM-01, BR-COM-02, BR-COM-03, BR-COM-04
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-001-001-handle-a-leave-request-and-approval.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-001-001-handle-a-leave-request-and-approval.md`
**Children:** _none_
**Requirements tested:** BR-HRM-01, BR-COM-01, BR-COM-02, BR-COM-03, BR-COM-04
