# UC-HRM-005-001 — Onboard and offboard an employee

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-05, BR-COM-02, BR-COM-03

## Use Case
Run the onboarding lifecycle from hire through probation, and the offboarding lifecycle with a separation reason and access deactivation.

## Actors
- **Primary:** HR administrator and manager

## Preconditions
1. The person/employment record exists (hire_date, probation_end_date, separation_reason_id).

## Flow
1. A hire starts the onboarding checklist and probation window.
2. Milestones and probation end are tracked and notified.
3. On separation the reason is recorded and the offboarding steps run.
4. Access is deactivated and final pay/leave handled.
5. The lifecycle history is retained.

## Alternative / Exception Flows
- A1 **Rehire** — a new employment lifecycle is started without losing history.
- A2 **Missing separation reason** — blocked.
- A3 **Probation extension** — recorded with a reason.

## Acceptance
1. Onboarding and offboarding follow valid state transitions.
2. Notifications fire for milestones and separation.
3. Access is deactivated on offboarding.
4. Lifecycle history is retained.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-05`
**Children:** _none_
**Requirements covered:** BR-HRM-05, BR-COM-02, BR-COM-03
**Tests:** UAT-HRM-005
