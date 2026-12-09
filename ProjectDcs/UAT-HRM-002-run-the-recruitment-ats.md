# UAT-HRM-002 — Run the recruitment applicant-tracking flow

@BABOK Related: UC-HRM-002-001, BR-HRM-02, BR-COM-01, BR-COM-02, BR-COM-03
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-002-001-run-the-recruitment-ats.md`

## Objective

Prove applicants advance through ATS stages, events notify, and a hire hands off to onboarding.

## Preconditions

- A position and an applicant pool exist.

## Test Cases

### TC1 — Advance stages

- **Given** an applicant at screening
- **When** the recruiter advances them
- **Then** the stage is valid and history is recorded

### TC2 — Interview notify

- **Given** an interview is scheduled
- **When** the event fires
- **Then** the relevant parties are notified

### TC3 — Duplicate applicant

- **Given** an applicant already exists
- **When** a new applicant is created
- **Then** it links to the existing person

### TC4 — Hire to onboarding

- **Given** an applicant is hired
- **When** the hire is recorded
- **Then** the employment is created/linked and onboarding starts

### TC5 — Reject with reason

- **Given** an applicant is rejected
- **When** the rejection is saved
- **Then** the reason is required and recorded

## Traceability

- **Use Case(s):** UC-HRM-002-001
- **Business Requirements:** BR-HRM-02, BR-COM-01, BR-COM-02, BR-COM-03
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-002-001-run-the-recruitment-ats.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-002-001-run-the-recruitment-ats.md`
**Children:** _none_
**Requirements tested:** BR-HRM-02, BR-COM-01, BR-COM-02, BR-COM-03
