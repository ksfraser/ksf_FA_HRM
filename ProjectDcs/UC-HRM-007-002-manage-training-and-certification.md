# UC-HRM-007-002 — Manage the training and certification catalog

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-07, BR-COM-02, BR-COM-04

## Use Case
Maintain a course catalog, enroll employees, capture attendance evidence, and track certification expiry with reminders.

## Actors
- **Primary:** HR administrator and employee

## Preconditions
1. A course catalog model is introduced (content, duration, mode, cost).
2. Event-window attendance evidence (BR-007) is available.

## Flow
1. HR maintains courses in the catalog.
2. Employees are enrolled and their enrollment advances through the state machine.
3. Attendance is evidenced from the event window.
4. A completed course issues a certification with an expiry.
5. Expiry reminders fire on schedule (BR-COM-04).

## Alternative / Exception Flows
- A1 **Course full** — enrollment refused/waitlisted.
- A2 **No attendance evidence** — certification not issued.
- A3 **Expired certification** — flagged and reported.

## Acceptance
1. Courses, enrollments and certifications are persisted.
2. Attendance evidence is required to certify.
3. Expiry reminders fire.
4. Expired certifications are reportable.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-07`
**Children:** _none_
**Requirements covered:** BR-HRM-07, BR-COM-02, BR-COM-04
**Tests:** UAT-HRM-007
