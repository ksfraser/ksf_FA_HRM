# UAT-HRM-009 — Front controller and filter/summary/form tab pattern

@BABOK Related: UC-HRM-010-001, BR-HRM-010, FR-HRM-010-001, FR-HRM-010-002
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-010-001-adopt-single-front-controller-and-tab-pattern.md`

## Objective

Prove the front controller enforces security fail-closed and the data tabs follow the page pattern.

## Preconditions

- The module is deployed with the shared front controller.

## Test Cases

### TC1 — All tabs render

- **Given** an authorized user
- **When** each tab is opened
- **Then** all twelve render with no fatal

### TC2 — Bogus tab

- **Given** an invalid tab value
- **When** the page is requested
- **Then** it falls back to employees with HTTP 200

### TC3 — GET delete refused

- **Given** a delete is requested via GET
- **When** the request is made
- **Then** it is refused

### TC4 — Refused save re-renders

- **Given** an invalid save
- **When** the save is submitted
- **Then** the message shows and values are preserved

### TC5 — Filter/summary/form

- **Given** the four consolidated tabs
- **When** each is opened
- **Then** filter, summary and entry form appear; reports stays read-only

## Traceability

- **Use Case(s):** UC-HRM-010-001
- **Business Requirements:** BR-HRM-010
- **Functional Requirements:** FR-HRM-010-001, FR-HRM-010-002

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-010-001-adopt-single-front-controller-and-tab-pattern.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-010-001-adopt-single-front-controller-and-tab-pattern.md`
**Children:** _none_
**Requirements tested:** BR-HRM-010, FR-HRM-010-001, FR-HRM-010-002
