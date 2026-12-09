# UC-HRM-001-001 — Handle a leave request and its approval

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-01, BR-COM-01, BR-COM-02, BR-COM-03, BR-COM-04

## Use Case
Submit a leave request, route it through the approval state machine, apply the decision to the balance, and accrue entitlement on schedule.

## Actors
- **Primary:** Employee (requester) and approver/HR manager

## Preconditions
1. The employee and leave type exist with a current balance.
2. BR-COM-02 state machine and BR-COM-03 notifications are available.

## Flow
1. The employee submits a leave request (type, dates, reason).
2. The approval state machine validates the transition and checks balance and overlaps.
3. The approver is notified and approves or rejects with a reason.
4. On approval the balance is debited and the decision is recorded in history.
5. A scheduled accrual job (BR-COM-04) tops up entitlement on its cadence.
6. Both employee and approver see the current state and history.

## Alternative / Exception Flows
- A1 **Insufficient balance** — submission is refused with the shortfall.
- A2 **Overlapping request** — rejected.
- A3 **Self-approval** — blocked by the state machine guard.

## Acceptance
1. Requests only move through valid states.
2. Approval debits the balance; rejection leaves it unchanged.
3. History records every transition with actor and reason.
4. Accrual runs on schedule and is auditable.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-01`
**Children:** _none_
**Requirements covered:** BR-HRM-01, BR-COM-01, BR-COM-02, BR-COM-03, BR-COM-04
**Tests:** UAT-HRM-001
