# UAT-HRM-007 — Manage the training and certification catalog

@BABOK Related: UC-HRM-007-002, BR-HRM-07, BR-COM-02, BR-COM-04
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-007-002-manage-training-and-certification.md`

## Objective

Prove catalog, enrollment, attendance-evidenced certification and expiry reminders work.

## Preconditions

- Courses, employees and event-window evidence exist.

## Test Cases

### TC1 — Maintain catalog

- **Given** an HR admin
- **When** a course is created/edited
- **Then** it persists with content/duration/mode/cost

### TC2 — Enroll and advance

- **Given** an employee and course
- **When** enrollment advances
- **Then** valid states and history are recorded

### TC3 — Attendance required

- **Given** no attendance evidence
- **When** certification is attempted
- **Then** it is not issued

### TC4 — Issue certification

- **Given** attendance evidence exists
- **When** the course completes
- **Then** a certification with expiry is issued

### TC5 — Expiry reminder

- **Given** a certification nears expiry
- **When** the scheduler runs
- **Then** a reminder fires

## Traceability

- **Use Case(s):** UC-HRM-007-002
- **Business Requirements:** BR-HRM-07, BR-COM-02, BR-COM-04
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-007-002-manage-training-and-certification.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-007-002-manage-training-and-certification.md`
**Children:** _none_
**Requirements tested:** BR-HRM-07, BR-COM-02, BR-COM-04
