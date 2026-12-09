# UC-HRM-010-001 — Adopt the single front controller and the tab page pattern

Status: Draft — proposed
Scope : ksf_FA_HRM
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-HRM-010, FR-HRM-010-001, FR-HRM-010-002

## Use Case
Serve every HRM tab through one front controller with fail-closed security, and render each data tab as filter → summary → form.

## Actors
- **Primary:** Developer and administrator

## Preconditions
1. `ksfraser/ksf-fa-common` AbstractFrontController is available.
2. Security areas are declared in hooks.php.

## Flow
1. `hrm.php` routes through the front controller with a two-phase bootstrap and a required fallback security area.
2. Security is enforced once, before read/action routing, and fails closed.
3. Process, status, and page parameters are disambiguated (`tab`, `page`, `view` alias).
4. Each data tab renders filter, summary table and one entry form inside one `<form>`.
5. Mutations are POST (`save`/`delete`); `edit` is a GET pre-load; refusals re-render with values.

## Alternative / Exception Flows
- A1 **Bogus tab** — falls back to employees with HTTP 200.
- A2 **GET delete** — refused.
- A3 **Refused save** — re-renders with the message and rejected values.

## Acceptance
1. All tabs render with no fatal and enforce their own security area.
2. Hook-contributed tabs are checked against their own area.
3. `page` never selects a tab.
4. The four consolidated tabs show filter/summary/form; reports stays read-only.

## Relationships

**Parent:** `ksf_FA_HRM/ProjectDcs/BR-HRM-010`
**Children:** _none_
**Requirements covered:** BR-HRM-010, FR-HRM-010-001, FR-HRM-010-002
**Tests:** UAT-HRM-009
