# UC-HRM-008-001 — Provide the employee self-service portal

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-08, BR-HRM-01, BR-HRM-05, BR-HRM-07, BR-COM-03

## Use Case
Let an employee act on their own records — leave, payslip, onboarding/offboarding, certifications and inbox — inside the existing FA session.

## Actors
- **Primary:** Employee

## Preconditions
1. The FA user is associated with an employee id.
2. Existing session and security areas are used; no new auth.

## Flow
1. The employee signs in through the normal FA session.
2. They see their own leave requests, payslips, onboarding status and certifications.
3. They raise a leave request (UC-HRM-001-001).
4. They read their inbox/notifications (BR-COM-03).

## Alternative / Exception Flows
- A1 **User not linked to an employee** — portal access refused.
- A2 **Attempt to view another employee** — denied.
- A3 **No payslip yet** — explicit empty state.

## Acceptance
1. The portal shows only the signed-in employee’s data.
2. Leave requests route into the approval workflow.
3. Payslips/certifications are read-only.
4. No new authentication path is introduced.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-08`
**Children:** _none_
**Requirements covered:** BR-HRM-08, BR-HRM-01, BR-HRM-05, BR-HRM-07, BR-COM-03
**Tests:** UAT-HRM-008
