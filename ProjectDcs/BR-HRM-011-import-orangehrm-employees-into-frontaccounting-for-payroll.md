# BR-HRM-011 — Import OrangeHRM employees into FrontAccounting for Payroll

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0000541
Status: Imported (open / open) — needs review
Module: ksf_FA_HRM

## Business Requirement

Import OrangeHRM employees into FrontAccounting for Payroll

## Detail (from Mantis)

OrangeHRM is a Human Resources Management Application. It does not handle payroll itself.



OHRM has extensive employee info. (Moreso than SuiteCRM. SuiteCRM should NOT be the authorative source of employee info).

How should FreeIPA and OHRM integrate?



How does this compare to Dolibarr?



OHRM has timesheets as well as time tracking.

Time tracking would be useful for generating invoices in FA.

Timesheets would be useful for Payroll in FA.

Want/Need to be able to xref timesheets and timetracking. Need a policy whether we allow discrepencies i.e. Punch-In/Out shows more hours than project time or if there should be a misc/idle project/category for billing.

## Relationships

**Tests:** UAT-HRM-010

**Use Cases:** `ksf_FA_HRM/ProjectDcs/UC-HRM-011-001-import-orangehrm-employees.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0000541](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=541) (project: Frontaccounting)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-HRM-011-import-orangehrm-employees-into-frontaccounting-for-payroll.md`
- **Original Mantis status:** open / open

## Acceptance

_To be defined when this archived requirement is promoted._
