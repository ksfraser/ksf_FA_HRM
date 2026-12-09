# BR-HRM-012 — Employee type for Contacts

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002168
Status: Imported (new / open) — needs review
Module: ksf_FA_HRM

## Business Requirement

Employee type for Contacts

## Detail (from Mantis)

An Employee can be both a Supplier and a Customer. If we want to allow payroll deductions for purchases, then we need the link between the 2. Otherwise they can be separate entities.



As a supplier, the employee is providing "time" (a charge/service and therefore no inventory). However, the costs don't go into a COGS type account. As well, they may accrue Vacation, and there are other considerations such as EI, CPP, Income Taxes, etc.

## Relationships

**Tests:** UAT-HRM-011

**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-012-001-assign-an-employee-type-to-a-contact.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0002168](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2168) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-HRM-012-employee-type-for-contacts.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived requirement is promoted._
