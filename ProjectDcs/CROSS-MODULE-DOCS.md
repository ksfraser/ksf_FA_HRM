# Cross-module documents (moved out of ksf_FA_HRM)

During the 2026 BABOK traceability pass the following exact-duplicate
cross-module documents were removed from this repo. Their canonical copies live
in the owning module:

| Removed from here | Owning module (canonical) |
|---|---|
| `BR-CRM-01..08-*.md` | `ksf_FA_CRM/ProjectDcs/` |
| `BR-006_cross-module-ddl-caching.md` | `ksf_FA_ProjectManagement/ProjectDcs/` |
| `BR-007_cross-module-event-close-hook.md` | `ksf_FA_ProjectManagement/ProjectDcs/` |
| `FR-006-001..007_*.md` | `ksf_FA_ProjectManagement/ProjectDcs/` |

`BR-007` in this repo carried newer table names; they were merged into the
ProjectManagement canonical copy before removal.

`BR-COM-01..04` remain here because this is currently their only dev-tree home;
HRM requirements reference them as the shared substrate.
