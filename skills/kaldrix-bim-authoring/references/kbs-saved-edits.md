# KBS edits to a saved model

Use these commands inside KBS. If `search_tools` suggests `search_operations` for a former tool,
look up the command below and check `describe_operation`. Follow the [review workflow](review-building-script.md).
Each example is a separate proposal. Substitute the current building, floor, target UUIDs and version
from the project. Use literal measurements. Use one command kind for walls, openings, layers and installation points. Foundation steps can be grouped together. Show the complete
`preview_operation` result and obtain approval before `execute_operation`.

For a verified site use `change site "siteFloorUUID" version 7` instead of the building header.
Every target must belong to that site. Repeat its UUID after `on` when present.
`openingIntent` and foundation steps require a building. Leave IFC references read-only.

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
