## Building Scope

Read `get_project_detail` and select a building UUID. Set `buildingId` in `create_project_estimate`; omit
it only to price the whole project (including site floors). The estimate returns its fixed `buildingId`;
copying preserves it. Send this `estimateId` to `get_estimate_scope_proposals`,
`list_estimate_quantity_sources`, `list_element_service_quantities` and `plan_estimate_position_quantity`:
they use only the selected building's floors, roof, envelope walls and installation risers. Position writes
and model review enforce the same scope. Never substitute a whole-project source for a building source.

For supported model changes use the [reviewed KBS workflow](../../kaldrix-bim-authoring/references/review-building-script.md).
Refresh `modelVersion` and inspect derived rooms after saving. Use `save_project_building` only when
another building is needed or its metadata changes.
