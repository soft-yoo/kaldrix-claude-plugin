# KBS edits to a saved model

Use these commands inside KBS. If `search_tools` suggests `search_operations` for a former tool,
look up the command below and check `describe_operation`. Follow the [review workflow](review-building-script.md).
Each example is a separate proposal. Substitute the current building, floor, target UUIDs and version
from the project. Use literal measurements. Use one command kind for walls, openings, layers and installation points. Foundation steps can be grouped together. Show the complete
`preview_operation` result and obtain approval before `execute_operation`.

For a verified site use `change site "siteFloorUUID" version 7` instead of the building header.
Every target must belong to that site. Repeat its UUID after `on` when present.
`openingIntent`, `roofEdit` and foundation steps require a building. Leave IFC references read-only.

## Draw one wall path

Read the floor axes with `get_floor_detail`. Supply 2 to 512 axis points, each with X and Y in
length units. Draw each shared boundary once. Use `PARTITION`, `INTERNAL_LOAD_BEARING` or `VIRTUAL`.
Check the new rooms and their areas before saving.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    wallPath on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" type PARTITION thickness 12cm path "6m 12cm,6m 4m,9.88m 4m"
}
```

## Set a gap between parallel walls

Use one movable wall and a different reference wall on the same floor. `CLEAR` measures
the gap between faces and is the default. Choose `AXIS` for centreline distance.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    wallDistance on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" wall "474a636a-a421-4d70-ab3e-a59560230606" reference "a62da729-c73b-490b-866d-235cf2f72daa" distance 2.5m measure CLEAR
}
```

## Change, add or remove saved elements

Group one of these commands on one storey, each element once. Keep `storey*` commands single.
Omitted fields stay unchanged. Every `*Remove`, `roomEdit`, `stairsEdit` and `railingEdit` requires
`projects.delete`. Delete only on explicit request. List the doors and windows lost with `openings on`.

- `wallEdit on FLOOR wall WALL [type T] [thickness L] [height L] [name N]`
- `wallRemove on FLOOR wall WALL [openings on]`, `slabRemove on FLOOR slab SLAB`
- `roomEdit on FLOOR room SPACE [name N] [type T] [height L|auto]`
- `storeyAdd kind STOREY|ATTIC|BASEMENT name N [height L]`, plus `knee L` for `ATTIC`
- `storeyEdit on FLOOR [name N] [height L] [elevation L]`, `storeyRemove on FLOOR [models on]`
- `slabOpeningEdit on FLOOR opening ID [x L y L] [width L] [length L]`, `slabOpeningRemove on FLOOR opening ID`
- `dormerAdd on FLOOR slab SLAB x L y L width L [roofKind GABLE|SHED]`
- `slabAdd on FLOOR type PAVING name N thickness L path P`, `slabEdit on FLOOR slab SLAB [thickness L]`
- `balconyAdd on FLOOR wall WALL center L width L depth L [door DOOR_TERRACE]`
- `stairsAdd on FLOOR x L y L [shape U_LANDING] [width L]`, `stairsEdit on FLOOR system ID [width L]`
- `railingAdd on FLOOR path P|slab ID|stairs ID|stairwell ID [height L]`, `railingEdit on FLOOR system ID [height L]`
- `constructionRemove on FLOOR system ID`

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    wallEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" wall "474a636a-a421-4d70-ab3e-a59560230606" thickness 15cm
    wallEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" wall "a62da729-c73b-490b-866d-235cf2f72daa" name "Kitchen"
}
```

## Assign layers to walls or slabs

Find a compatible preset with `list_build_ups`. Use one `WALL` or `SLAB` command for up to
2,000 distinct IDs in this building. Supply `preset none` to detach and retain the thickness.
Both operations need `projects.delete` in addition to read and write access.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    buildUp type WALL ids "474a636a-a421-4d70-ab3e-a59560230606,a62da729-c73b-490b-866d-235cf2f72daa" preset "47820272-f245-4860-9e45-37ea5207a106"
}
```

## Place openings by intent

For each `WINDOW`, `DOOR` or `CUTOUT` identify a physical wall or a room with `space`.
Check the host and style against `get_opening_catalog`. Keep up to 40 intents on one floor.
For exact axis centres use the [saved wall form](kbs-forms.md#insert-openings-on-a-saved-wall) instead.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    openingIntent on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" type WINDOW wall "474a636a-a421-4d70-ab3e-a59560230606" width 120cm height 140cm sill 90cm style WINDOW_FIXED
}
```

## Add installation points

Verify the kind, mount and height. Group up to 200 points on one floor. If attaching them to a
circuit, use the same `circuit` and optional `node` on every step. Check routes as well as positions.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind SOCKET x 1.2m y 10cm height 30cm wall "474a636a-a421-4d70-ab3e-a59560230606"
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind LIGHT_POINT_CEILING x 2m y 1.8m
}
```

## Update installation points

Read `list_installation_points` and verify the IDs. Apply one shared change to up to 200 distinct
points on the same floor. Keep unrelated fields untouched. This also requires `projects.delete`.
Use a single ID for a move, wall change, location in a room or switch controls.
For disconnection only, use `update_installation_circuit` with `removePointIds`.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    pointUpdate on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" ids "47820272-f245-4860-9e45-37ea5207a106,a62da729-c73b-490b-866d-235cf2f72daa" height 110cm
}
```

## Review a group of foundation changes

Read `get_foundation` for the target building. Verify the current kind, version, levels,
quantities, warnings and wall IDs. If a sketch controls the requested dimension, use the
[bound parameter](kbs-changes.md) and its reviewed value. Leave imported IFC copies read-only.
Use up to 32 foundation steps for one existing building. Apply them in order. Include at most
one section, one outline and one edit per existing wall. Do not mix in other commands or bindings.
A failed step cancels the group. Present the full preview for approval and save it once.
Read `get_foundation` again to verify quantities and the IDs of newly drawn walls.

For a strip footing, take dimensions and reinforcement from the approved design. Use integer
diameters in mm without a suffix. Use lengths with units for spacing and concrete cover.
For `footingUnderWall`, use a load-bearing host from `runs[].hostWallId` when `wallControlled`.
Use `excluded on` to omit that footing and `excluded off` to restore one from `excludedWalls`.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    foundationSection footingWidth 65cm wallMaterial CONCRETE_BLOCK
    foundationWall action ADD path "4m 12cm,4m 7.88m"
    footingUnderWall wall "474a636a-a421-4d70-ab3e-a59560230606" footingWidth 75cm
}
```

For walls drawn directly on the foundation use `foundationWalls[].id`. Verify every target
before removal. Removing a wall also removes its footing and requires `projects.delete`.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 8 {
    foundationWall action UPDATE wallId "47820272-f245-4860-9e45-37ea5207a106" footingWidth 80cm
    foundationWallRemove wallId "a62da729-c73b-490b-866d-235cf2f72daa"
}
```

A raft uses different fields. `automatic` restores the inherited value for the named fields.
Keep omitted overrides. An outline change needs `projects.delete`. Use `linked on` to follow
the building or supply a simple perimeter with `path`. Never repeat the first vertex.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 9 {
    foundationOutline linked on
    foundationSection raftThickness 30cm automatic "RAFT_REINFORCEMENT_RATIO"
}
```

## Edit a roof on a saved building

Use `inspect_project` with FLOOR and the current version. Read `project.selected.roofOptions[]`.
Match `roofId`, `scopeType`, `recipe` and `secondPitchDegrees`. Check `framingSystemIds` against
`framingSystemCount` for FIT. A storey can already have a roof after an attic change.
Check [sketch bindings](kbs-changes.md#changing-a-roof) before editing a saved sketch.
Keep `roofCovering` and `roofAccessories` in a separate plan when only those settings change.

Check `describe_operation` for `roofEdit`. Use one step per floor, up to 16 different floors of one building
at the same version, and no other commands or bindings. Each step needs the floor UUID after `on`.
All actions need `projects.read` and `projects.write`. UPDATE, REMOVE and FIT also need `projects.delete`.

### Create from the floor outline

Use `action CREATE` without a roof ID. Omit shape fields to request the default. For a pitched roof,
provide at most one of `pitch` in degrees, `ridgeHeight` above the base or floor-local `ridgeElevation`.
Use `baseElevation` for a floor-local base. Supply units and keep the field order from the catalog.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    roofEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" action CREATE kind GABLE pitch 35deg secondPitch 42deg ridgeDirection X eavesOverhang 45cm
}
```

### Update an outline-based roof

Use `action UPDATE` and the inspected assembly UUID after `roof`. Omit unrelated settings.
For an asymmetric GABLE, setting `pitch`, `ridgeElevation` or `ridgeHeight` alone restores symmetry.
Include `secondPitch` with its verified angle to preserve asymmetry. This example changes the first
pitch and eaves while retaining a verified 42-degree second pitch.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 8 {
    roofEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" action UPDATE roof "474a636a-a421-4d70-ab3e-a59560230606" pitch 38deg secondPitch 42deg eavesOverhang 55cm
}
```

### Fit the roof to its wall plates

Use `action FIT` with the inspected `ROOF_RAFTERS` framing system UUID after `system`.
Check that the framing system belongs to this roof and STRUCTURES is available. Omit all shape fields.
`KBS_ROOF_FIT_UNCHANGED` means the plates are already aligned. No save is needed.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 9 {
    roofEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" action FIT system "47820272-f245-4860-9e45-37ea5207a106"
}
```

### Remove the entire assembly

Use `action REMOVE` only for explicit removal of the selected roof. Never delete and recreate
a roof to work around a rejected edit. Use the assembly UUID and omit all shape fields.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 10 {
    roofEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" action REMOVE roof "474a636a-a421-4d70-ab3e-a59560230606"
}
```

### Review each affected roof

For a validation action `REMOVE_ROOF` or `FIT_ROOF_TO_WALL_PLATES` that offers `preview_operation`,
use its `toolArguments` directly. Verify the target and version, then send the unchanged `source`
and `expectedModelVersion` with the same `projectId` to `preview_operation`. Never reconstruct the
suggestion from its label.

For every `roofEdit`, inspect `plan.roofEdits` before approval. Match each floor and roof, compare
kind, areas in m² and face IDs, and explain `removedOpeningIds`, `removedWallIds` and
`removedFramingIds`. Review `KBS_ROOF_SYMMETRY_RESTORED` and any other warnings. Check affected
estimate links. If any removal was unintended, stop. Retain the reviewed IDs before saving. The
SAVED receipt confirms the new version without repeating the full list of changes.
For a requested save, obtain approval for the exact READY preview, use `execute_operation` once,
then verify the saved version, roof and framing. A validation suggestion is not approval.
