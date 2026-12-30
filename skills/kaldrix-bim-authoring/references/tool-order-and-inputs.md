# Building model tool order

Follow live schemas, `nextTools` and `fixTools`. For supported changes use [KBS](review-building-script.md).

## Project, buildings and floors

- For a custom rectangular model, create the project without an outline and use its sole empty building
  for one KBS preview. Stop on `PROJECT_CREATE_FORBIDDEN`. For a polygon use `set_building_outline`
  with positive `wallThickness` in metres, then `create_building_floor`.
  Add or rename buildings with `save_project_building`.
- Check name uniqueness via `get_projects` before `duplicate_project`.
- Preview [KBS `resize`](review-building-script.md#resizing-a-building) for building dimensions.
- Supply the building ID. `set_floor_outline` changes one storey's footprint.
  See [heights](geometry-guide.md#floor-and-room-heights) for `create_building_floor`, `update_floor`
  and `label_room` AUTO/own ceiling. Use [KBS `attic`](review-building-script.md#building-shell-changes) for knee walls and `update_roof` for specialist roof edits.
- After `set_building_outline` or `move_building` read `get_project_detail` (source of `buildingId`). Project parts:
  `get_project_part_catalog` + `get_project_detail` `activeParts` + `set_project_parts`.

## Walls, rooms, slabs and openings

- Envelope walls (axes, types) only via `set_building_outline` / `set_floor_outline`.
- Use `get_floor_detail` for axes, `envelopeEdgeIndex` and wall IDs. Prefer KBS `partition` and
  `label` for straight divisions and names. Use `create_partition` for a polyline or another wall
  type. Reread room IDs before `label_room` for room functions or separate ceiling heights.
- Preview new openings on saved walls in one KBS change with only `door` and `window` steps.
- For mixed edits outside KBS use `apply_geometry_batch` (`kaldrix://projects/geometry-batch-example`). `labelRooms` =
  `label_room`, `updateSlabs` = part of `update_slab`, `createPartitions` = `create_partition`.
  Use `updateWalls` for wall changes, `createSlabs` for standalone slabs and `removals` for WALL and SLAB.
  Other removals: INSTALLATION_POINT = `remove_installation_points`, STRUCTURAL_MEMBER = `remove_structural_members`, FRAMING_SYSTEM
  = `remove_framing_system`, INSTALLATION_CIRCUIT = `remove_installation_circuits`.
- `add_balcony`: slab, railing and balcony door on an external wall in one write.
- Prefer KBS `roof` and `chimney` where supported. For a custom roof use `create_roof`. For individual
  roof windows, chimney holes or stairwells use `add_slab_opening`; their ids for
  `update_slab_opening` / `remove_slab_openings` from `list_elements` kind SLAB_OPENING. A roof slab
  goes only with its roof via `remove_roof`.
- Use KBS `takeoff` for one or more distinct shared floor or ceiling settings. Geometry stays fixed.
- Opening styles and ranges per type: `get_opening_catalog` (for `add_openings_by_intent`, `update_opening`). Use KBS
  `lintel` for a saved opening. Verify the opening and floor IDs before preview.
- `copy_to_floor` sources: `list_installation_points` (points), `list_structures` (members), `get_floor_detail` (walls).
- Measurements: ids from `get_floor_detail` measurements or `list_elements` (kind MEASUREMENT); paths as in
  `create_measurement`. `get_element` adds references to `list_elements` fields.

## Validation

- `validate_floor_geometry` after geometry changes; finish with `validate_project_geometry`.
- Use the action's `nextTools` and copy all `toolArguments` unchanged. For `execute_*_action` include `actionId`
  and any selector. For plain tools include the returned target IDs and flags. Send the action's
  `modelVersion` as `expectedModelVersion`.

## Structures and framing

- New system: `preview_framing_system` → `create_framing_system` (same intent, returned `modelVersion`). Saved
  system: `preview_framing_system` with `sourceSystemId` → `update_framing_system` (also spacing, sections, height,
  openings). Prefer it to `explode_framing_system`; explode only for single-member editing (then
  `transform_structural_members` / `update_structural_member`).
- Never delete and recreate an estimated plasterboard ceiling to bypass the estimate conversion check; show
  `suggestion.reason` and warnings.
- Ids: `systemId`, `memberIds` from `list_structures` (or `create_framing_system`); `spaceId` from `get_floor_detail`;
  `roofAssemblyId` from `create_roof` or `list_structures`. Kind defaults: `kaldrix://projects/framing-system-kinds`;
  roof recipes: `kaldrix://projects/roof-construction-recipes`; member roles:
  `kaldrix://projects/structural-member-roles`.
- Single members: `add_structural_members`; beam on two walls: `add_beam_between_walls`; post under a beam:
  `add_post_under_member` with the beam `memberId` (from `add_beam_between_walls`, or `beamId` from
  `support_purlin_with_beam`). Ceilings, joists, roof framing, timber post frames: `create_framing_system`; generated
  members change only via `update_framing_system` (never add generated rafters one by one). Post-and-girt frame
  (cabin, gazebo, carport) = kind TIMBER_POST_FRAME.
- Roof support plan: read `get_roof_support_plan` (stable purlin, post, wall-plate ids, `modelVersion`) before
  `update_roof_support_plan` or `support_purlin_with_beam`. `PURLIN_BEAM_NO_WALL`: add a post there or draw the beam
  with `add_beam_between_walls`. No wall plates: `params.wallPlates` off via `update_framing_system`.
- `update_framing_member`: ids and `modelVersion` from `get_framing_members` (never preview ids or list indices);
  reread afterwards. All physical timber incl. battens: `get_timber_schedule`; unsaved system:
  `preview_framing_system`. Removed sources show as SOURCE_REMOVED in `review_estimate_against_model`.
- Timber-frame house: `set_technology_build_ups` (or `create_build_up_from_template` + `assign_build_up`) →
  `get_wall_frame` / `get_slab_frame`. Templates: `list_build_ups` `includeTemplates=true` or
  `kaldrix://projects/build-up-templates`. Openings via `add_openings_by_intent`; the wall frame follows. Joist section,
  spacing, direction: `create_framing_system` for the floor or a room.
- Show stairs/chimney `preview_construction_system` → `create_construction_system` with its `modelVersion`.
  Managed systems: `list_construction_systems` → `update_construction_system` by `systemId`.
- Steel: `get_project_reinforcement` → `set_project_reinforcement`. Omit `elementId` only for project defaults.
- Foundation walls and bands: `get_foundation` or `add_foundation_wall`. Lowest walls: `get_floor_detail`.
  Check `FOUNDATION_OUTSIDE_WALLS`. Ground floor templates: `list_build_ups`.

## Installations

- Point sets: `add_installation_point_presets_for_floor` with `presets: [{spaceId}]` for one room,
  a nonempty list for selected rooms, or omit `presets` for every room. Verify `rooms[].pointIds` with
  `list_installation_points`;
  adjust with `update_installation_point` / `remove_installation_points`. Default mount/height per kind:
  `kaldrix://projects/installation-point-kinds`. Trade guide intents: PLACE_POINT = `add_installation_points`,
  PROPOSE_CIRCUITS = `suggest_installation_circuits`.
- Add source points (DISTRIBUTION_BOARD, WATER_METER, WATER_MANIFOLD, DRAIN_STACK, HEAT_SOURCE, UFH_MANIFOLD,
  GAS_METER…) before `suggest_installation_circuits`. `missingSources`: add a `missingSources.suggestedPointKind`
  point and suggest again; `missingSources.medium`: add that line with `update_installation_riser` or a compatible
  source. Save via `apply_installation_circuit_suggestions` with the returned `modelVersion`, same system filter and
  language.
- Manual circuits: `get_installation_circuit_selection` → its `modelVersion` in `create_installation_circuit` /
  `update_installation_circuit`; point ids from `list_installation_points`; `spec` from
  `get_installation_conduit_catalog` `allowedSpecs`. Whole floor: prefer suggest + apply. Adding points to an existing
  circuit: selection with `editingCircuitId`. Shared junctions and 3D edges: `update_installation_circuit`
  `nodeEdit`, previewed with `preview_installation_circuit_node` at the same `modelVersion`. One branch:
  `routeOverrides`. `explode_installation_circuit` makes plain lines and loses parametric behaviour. Summaries and ids:
  `list_installation_circuits`; geometry: `get_installation_circuit_layout`. Examples:
  `kaldrix://projects/installation-authoring`, `kaldrix://projects/structures-and-installations`.
- `get_installation_trade_guide` and `plan_floor_installations` take `expectedModelVersion` from `get_project_detail`.
- Risers: multi-floor points from `create_installation_riser`; route each floor to its riser points; change
  connection points with `update_installation_riser`.
- Ventilation: `suggest_ventilation` → `apply_ventilation_suggestions` with its `modelVersion` (diffusers) → add
  missing MVHR_UNIT / AIR_DISTRIBUTION_BOX / AIR_INTAKE / AIR_EXHAUST → circuit suggest + apply with
  `system=VENTILATION`. Duct lengths/warnings: `get_ventilation_route_report` with `list_installation_circuits` and
  `get_installation_circuit_layout`. Whole-project balance is in `suggest_ventilation`, not the room report.
- Underfloor heating: `preview_underfloor_heating` → `create_underfloor_heating` with the identical request (source
  UFH_MANIFOLD; never paired heating circuits). Rooms with loops: `preview_underfloor_heating_update` →
  `update_underfloor_heating`, or `reduce_underfloor_heating` (confirm=true) when the plan has `removedCircuitIds`.
  `pipeProductId` from `get_underfloor_pipe_products`.

## Scene and underlays

- Read `get_project_scene` before any scene write; its `sceneVersion` is `expectedSceneVersion` for
  `place_graphic_models`, `update_placed_model`, `remove_placed_model`, surface textures and wall texture regions.
  Reread after `SCENE_VERSION_CONFLICT`. Asset ids: `list_graphic_assets` (MODEL_3D / TEXTURE).
- Underlays: read `get_project_underlays` (no GRAPHICS module needed) or the scene first; viewpoints:
  `get_project_scene_viewpoints`. Details: `kaldrix://projects/scene-graphics`.

## Roofs, quick house and site

- After `create_quick_house` use KBS for supported edits, then `review_estimate_against_model`.
- Prefer KBS `roof` and `rafters`. For specialist cases see [roof framing](structures-and-installations-20-roof-framing.md).
  Check covering pitch with `validate_project_geometry`. Read `roofAssemblies[].id` with `list_structures`.
- Choose a pitched roof covering with `set_roof_covering` (omit `coveringType` for the default). It also sets the
  framing's covering (empty spacing follows it); each covering has its own service. Shingle, standing seam and slate
  lie on full OSB decking. A flat roof or slopes with a build-up are refused: change the build-up's covering layer.
- Roof options (off on a new roof) go through `set_roof_accessories`: `snowGuards` and `eaveComb` (always sent; priced
  on the eaves), optional `coveringRemoval` (strip the old covering), `soffitFinish` (`PVC`, `TIMBER`, `METAL`) and
  `chimneyAccess` (one walkway per chimney, steps every 40 cm). Omitted = kept. A flat roof allows only removal.
- Roof area for pricing (`SLAB_AREA` of roof slabs, the roof summary `area`) keeps openings up to 1 m² (roof windows,
  chimneys, hatches) and takes off larger ones; gutters follow the same eaves as `ROOF_EAVE_LENGTH`.
- Site location: a point chosen by the user or returned by `find_land_parcel` / `get_land_parcel_at`; never infer
  coordinates from an incomplete address. Read `get_project_detail` after `set_project_location`.
  Use `get_land_parcel_at` for the saved point only if the user authorized that registry lookup.
  Parcel boundaries use degrees. Never send them to outline tools that expect metres.
  A building site from `list_map_features`: `targetId` is its project; continue with `get_project_detail`.
- Renovation survey: room ids from `list_survey_rooms`.
