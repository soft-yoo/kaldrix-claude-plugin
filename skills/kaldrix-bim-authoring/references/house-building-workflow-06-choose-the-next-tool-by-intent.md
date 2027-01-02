## Choose the next tool by intent

| User intent | Tool sequence and IDs |
| --- | --- |
| Change width or length proportionally | For a building, use [KBS `resize`](review-building-script.md#resizing-a-building) with a versioned preview and approval. For an independent storey, use `set_floor_outline` with `width` and `depth`. Heights, wall thickness and equipment sizes stay fixed. |
| Change the footprint shape | `set_building_outline` with an outer-face `outline` polygon and positive `wallThickness` in metres. Use `set_floor_outline` for a storey override. |
| Place another building | Metadata with a new UUID; its first outline goes beside existing buildings with a 10 m gap by default. For exact site coordinates set `placeBesideBuildings=false` and verify the stored outline. Later placement: `move_building`. |
| Divide or merge the interior | KBS `partition` for a straight division and `label` for a name. For a polyline use KBS `wallPath`. For spacing between parallel walls use KBS `wallDistance`. For removal use KBS `wallRemove`. For another wall path use `apply_geometry_batch` with `updateWalls`. Re-read room IDs. |
| Floor or ceiling structure | `preview_framing_system` then `create_framing_system`; omit `spaceId` and `outline` for the current whole-storey footprint, `spaceId` for one room, explicit `outline` for a custom field. Do not copy the floor polygon when the structure should follow later resizing. |
| Layered wall or slab | `list_build_ups` / `create_build_up_from_template`, then KBS `buildUp` to real wall or slab IDs. Read `get_wall_frame` or `get_slab_frame`; do not price the same material again as a framing system. |
| Roof covering and framing | Prefer KBS `roof` and `rafters` for supported cases. For saved roof geometry use [`roofEdit`](kbs-saved-edits.md#edit-a-roof-on-a-saved-building). Use `preview_framing_system` / `create_framing_system` for specialist layouts. |
| Connected installations | Read `kaldrix://projects/installation-authoring`: place equipment/endpoints, read compatible conduit media and source/target selection, preview and save circuits. A standalone route is a different element. |
| Room underfloor heating | Needs an existing `UFH_MANIFOLD` and current room IDs. `preview_underfloor_heating`, inspect loops and warnings, then `create_underfloor_heating`; edit loops with `update_underfloor_heating`. |
| Price this building | `create_quick_house` already prices a new house. Existing model: `create_project_estimate` with its `buildingId`, then `price_estimate_from_model`. Read `kaldrix://estimation/service-flow`. |
