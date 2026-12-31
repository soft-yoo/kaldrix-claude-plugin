# Building outline authoring

A project contains independent buildings, each with a stable UUID, name, description, type and an outer-face `baseOutline`. Floors belong to one building and inherit its footprint unless they have an `outlineOverride`. Coordinates use project plan metres (x, y); 3D plan coordinates are (x, z), with height on y.

## Required order

Prefer a [reviewed KBS plan](review-building-script.md) for supported geometry. Keep the outline,
floors, partitions and room labels in one preview. See [required order](house-building-workflow-03-required-order.md)
for the specialist tools below when a task falls outside KBS.

- Create floors with `create_building_floor` (`confirm=true`, `projects.write` + `projects.delete`: an upper storey can move and rebuild an existing roof) and the height rules below.
- For a saved floor, draw each shared partition once with KBS `wallPath`. Inspect the derived rooms before using `label_room` for room functions.
- For a saved floor use [KBS `roofEdit`](kbs-saved-edits.md#edit-a-roof-on-a-saved-building) with CREATE. Its footprint is the effective floor outline; room divisions do not define it. Roof heights are floor-local.
- Configure the existing shared floor and ceiling surfaces; never create a slab per room.
- Finish with `validate_project_geometry`; `render_floor_svg` when useful.

## Floor and room heights

In KBS, use `floor` with floor-to-floor height. Only for a single storey without a structural top slab,
append `ceiling surface`. A partition can take a positive literal height after its thickness.
For a shifted rectangle, append `origin 2.89m -2.77m` to `outline 12m 9m wall 24cm`.
Use plan coordinates for partitions and labels. Keep opening centers relative to the wall start.
For a new attic, use `floor Top "Attic" height 2.8m attic USABLE knee 1m` on the last floor only.
Use `NON_USABLE` for an unoccupied roof space. In a new model, put
`roof create on Top kind auto pitch auto ridge auto eaves auto parapet auto` after the floor blocks
to retain the outline-based roof choice. Check the resolved roof and knee wall in the preview.
For a new house, an optional `baseElevation 1.24m` at the end of `roof create` sets the roof base
above the top storey floor. Preserve this value in an imported KBS file when the framing was omitted.
Check the roof planes before confirming. Omit the field for automatic positioning.
For a clear-height request use the dedicated floor tool below.

- Floor `height` is floor-to-floor, including the ceiling slab; `clearHeight` is the alternative clear ceiling height for a regular storey. Send one, never both: creation requires one, an update can omit both. The backend converts the intent and returns `height`, `clearHeight`, `ceilingThickness` and `ceilingThicknessSource`; read that result instead of calculating or adding slab thickness yourself. There is no MCP floor-height preview tool (the separate GraphQL preview serves the app).
- Send `ceilingThickness` only when the user explicitly changes the managed ceiling slab's thickness; omission keeps its existing raw value or assumed profile. `DEFAULT_PROFILE` is an assumption to review, not a value to copy into a write: the backend leaves raw thickness unset. `BUILD_UP` means assigned layers control thickness; edit those layers instead of overriding thickness through the floor.
- Roof-dependent attic clear height is read-only: change the storey with gross `height`, or its roof geometry with the roof/attic tools. A clear height does not uniquely determine an attic's floor-to-floor height. SITE has no ceiling; do not send `clearHeight` or `ceilingThickness`. On a backend refusal, correct the intent; do not retry it through another tool.
- A room's returned `height` is resolved to its ceiling limit; `maximumHeight` is the nominal limit including the structure, attic and suspended ceiling. Roof slopes still clip quantities separately. `heightOverride=null` means AUTO. For a deliberate lower room ceiling send `label_room.height` ≤ `maximumHeight`; `resetHeight=true` restores AUTO. Do not combine them; omit both during a name/function edit so AUTO stays automatic.
- Own room height survives a taller storey. A change that lowers the ceiling limit below an own height is refused atomically; agree a lower height or reset with the user before retrying. Interior finishes and room volume follow each room's ceiling. The shared physical partition normally reaches the structural slab underside; lowering one room's ceiling does not shorten the wall of its taller neighbour.

## Editing and ownership

Envelope: `set_building_outline` / `set_floor_outline`. To edit wall properties or remove an internal partition use [a geometry batch](geometry-batch-example.md). Rules: [editing and ownership](house-building-workflow-04-editing-and-ownership.md).

## More than one building

Each building has its own footprint, floors and roof (on its own highest floor); keep `buildingId` explicit. Site floor, per-building reports and building removal: [more than one building](house-building-workflow-05-more-than-one-building.md).
