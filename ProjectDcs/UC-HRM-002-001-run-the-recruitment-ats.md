# UC-HRM-002-001 — Run the recruitment applicant-tracking flow

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-02, BR-COM-01, BR-COM-02, BR-COM-03

## Use Case
Open a position, track applicants through the ATS stages, schedule interviews/offers, and hand a hire to onboarding.

## Actors
- **Primary:** Recruiter and hiring manager

## Preconditions
1. A position exists in `hrm_positions`.
2. Applicants are CRM persons tagged `job_applicant`.

## Flow
1. The recruiter opens a vacancy against a position.
2. Applicants are created or linked as `job_applicant` CRM persons.
3. The applicant advances through the ATS stages of the state machine.
4. Interview and offer events notify the relevant parties.
5. A hired applicant is handed to onboarding (UC-HRM-005-001).

## Alternative / Exception Flows
- A1 **Duplicate applicant** — linked to the existing person.
- A2 **Stage skipped** — refused by the state machine.
- A3 **Rejection** — recorded with a reason.

## Acceptance
1. Applicants move only through valid stages.
2. Interview/offer events generate notifications.
3. A hire creates/link the employment and starts onboarding.
4. Rejections are recorded with a reason.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-02`
**Children:** _none_
**Requirements covered:** BR-HRM-02, BR-COM-01, BR-COM-02, BR-COM-03
**Tests:** UAT-HRM-002
