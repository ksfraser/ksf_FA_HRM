# UAT-HRM-012 — Classify employees vs contractors at a closed training

@BABOK Related: UC-HRM-007-001, BR-007, BR-HRM-07, FR-HRM-007-001
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-007-001-training-classification.md`

## Objective

Prove HRM correctly classifies employees vs contractors on the event-close hook and records read-only worked-window evidence.

## Preconditions

- A training event closes with 2 employees and 1 contractor.

## Test Cases

### TC1 — Employees as member

- **Given** 2 employee emails
- **When** classification is invoked
- **Then** both are classified member

### TC2 — Contractor as external

- **Given** 1 contractor email
- **When** classification is invoked
- **Then** it is classified external

### TC3 — Unknown unclassified

- **Given** an email not in CRM
- **When** classification is invoked
- **Then** it stays unclassified

### TC4 — Fault tolerance

- **Given** the responder throws
- **When** classification is invoked
- **Then** the caller continues

### TC5 — Append-only evidence

- **Given** the event closes
- **When** evidence is recorded
- **Then** worked-window rows are append-only

## Traceability

- **Use Case(s):** UC-HRM-007-001
- **Business Requirements:** BR-007, BR-HRM-07
- **Functional Requirements:** FR-HRM-007-001

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-007-001-training-classification.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-007-001-training-classification.md`
**Children:** _none_
**Requirements tested:** BR-007, BR-HRM-07, FR-HRM-007-001
