# MANTIS-IMPORT — Imported Mantis items for ksf_FA_HRM

**Repo:** `ksf_FA_HRM`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 2 total (2 active, 0 resolved historical) — Business Requirement 2

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Business Requirements

### Mantis #0000541 — [Breq] Import OrangeHRM employees into FrontAccounting for Payroll
- **Type:** Business Requirement (BR)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0000541 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=541
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> OrangeHRM is a Human Resources Management Application. It does not handle payroll itself.
> 
> OHRM has extensive employee info. (Moreso than SuiteCRM. SuiteCRM should NOT be the authorative source of employee info).
> 
> How should FreeIPA and OHRM integrate?
> 
> How does this compare to Dolibarr?
> 
> OHRM has timesheets as well as time tracking.
> 
> Time tracking would be useful for generating invoices in FA.
> 
> Timesheets would be useful for Payroll in FA.
> 
> Want/Need to be able to xref timesheets and timetracking. Need a policy whether we allow discrepencies i.e. Punch-In/Out shows more hours than project time or if there should be a misc/idle project/category for billing.


### Mantis #0002168 — [BReq] Employee type for Contacts
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002168 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2168
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> An Employee can be both a Supplier and a Customer. If we want to allow payroll deductions for purchases, then we need the link between the 2. Otherwise they can be separate entities.
> 
> As a supplier, the employee is providing "time" (a charge/service and therefore no inventory). However, the costs don't go into a COGS type account. As well, they may accrue Vacation, and there are other considerations such as EI, CPP, Income Taxes, etc.

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000541](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=541) | BR | [`BR-HRM-011-import-orangehrm-employees-into-frontaccounting-for-payroll.md`](BR-HRM-011-import-orangehrm-employees-into-frontaccounting-for-payroll.md) |
| [#0002168](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2168) | BR | [`BR-HRM-012-employee-type-for-contacts.md`](BR-HRM-012-employee-type-for-contacts.md) |
