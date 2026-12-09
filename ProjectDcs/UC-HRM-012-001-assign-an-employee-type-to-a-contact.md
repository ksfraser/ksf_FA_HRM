# UC-HRM-012-001 — Assign an employee type to a contact

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-012

## Use Case
Let one contact be an employee, supplier and customer simultaneously, linking the entities where payroll deductions for purchases require it.

## Actors
- **Primary:** HR administrator

## Preconditions
1. Contacts/persons and supplier/customer records exist.

## Flow
1. Mark a contact as employee, supplier or customer (or several).
2. Where payroll deduction for purchases is wanted, link the employee to the supplier/customer.
3. Separate entities remain separate unless explicitly linked.
4. The type and links are visible to payroll and purchasing.

## Alternative / Exception Flows
- A1 **Conflicting/duplicate types** — merged or warned.
- A2 **Unlink** — removes the link without deleting either entity.
- A3 **Type not permitted** — rejected.

## Acceptance
1. A contact can hold multiple types.
2. Links are explicit and reversible.
3. Payroll can deduct for linked purchases.
4. Separate entities remain distinct by default.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-012`
**Children:** _none_
**Requirements covered:** BR-HRM-012
**Tests:** UAT-HRM-011
