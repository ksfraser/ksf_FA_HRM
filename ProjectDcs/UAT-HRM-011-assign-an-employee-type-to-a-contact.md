# UAT-HRM-011 — Assign an employee type to a contact

@BABOK Related: UC-HRM-012-001, BR-HRM-012
Status: Draft — not executed
Module: ksf_FA_HRM

## Use Cases

- `ksf_FA_HRM/ProjectDcs/UC-HRM-012-001-assign-an-employee-type-to-a-contact.md`

## Objective

Prove a contact can be employee/supplier/customer and linked for payroll deductions.

## Preconditions

- A contact and supplier/customer entities exist.

## Test Cases

### TC1 — Multiple types

- **Given** a contact
- **When** employee and supplier types are set
- **Then** both types persist

### TC2 — Link for deduction

- **Given** an employee who is also a supplier
- **When** the link is created
- **Then** payroll can deduct for linked purchases

### TC3 — Unlink

- **Given** a linked pair
- **When** the link is removed
- **Then** neither entity is deleted

### TC4 — Separate by default

- **Given** two entities
- **When** no link is made
- **Then** they remain separate

## Traceability

- **Use Case(s):** UC-HRM-012-001
- **Business Requirements:** BR-HRM-012
- **Functional Requirements:** _none_

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/UC-HRM-012-001-assign-an-employee-type-to-a-contact.md`
**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-012-001-assign-an-employee-type-to-a-contact.md`
**Children:** _none_
**Requirements tested:** BR-HRM-012
