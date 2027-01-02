## Sockets and water in a kitchen

1. Read `get_floor_detail` for the kitchen, outline and wall behind the worktop.
2. Use a [reviewed KBS change](review-building-script.md) for all requested points on this floor.
   Substitute the inspected building, model version, floor and wall UUIDs. Place wall fixtures
   on the room side. The backend projects them onto the wall face and derives the facing.

```kbs
kbs 1
change building "9f624a51-e0ce-4f2c-8284-45eaa178a376" version 7 {
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind SOCKET_DOUBLE x 1.2m y 10cm height 1.1m wall "474a636a-a421-4d70-ab3e-a59560230606" label "Blat"
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind SOCKET_DOUBLE x 2.4m y 10cm height 1.1m wall "474a636a-a421-4d70-ab3e-a59560230606" label "Blat"
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind POWER_SOCKET_400V x 3m y 10cm wall "474a636a-a421-4d70-ab3e-a59560230606"
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind WATER_SINK x 1.8m y 10cm wall "474a636a-a421-4d70-ab3e-a59560230606"
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind DRAIN_SINK x 1.8m y 10cm wall "474a636a-a421-4d70-ab3e-a59560230606"
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind WATER_DISHWASHER x 2m y 10cm wall "474a636a-a421-4d70-ab3e-a59560230606"
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind LIGHT_POINT_CEILING x 2m y 1.8m
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind SWITCH x 30cm y 3.5m
}
```

   Omit `height` for the kind default (sockets 0.30 m, switches 1.10 m, ceiling kinds at the ceiling or the room's
   suspended ceiling). Without `wall` a wall within 0.5 m is attached automatically.
3. After `SAVED`, inspect snapped positions and `countsByKind` through `list_installation_points`.
4. For a later change use one [KBS `pointUpdate`](kbs-saved-edits.md) with one ID or a list of IDs to share a height,
   label or kind. Use `copy_to_floor` to copy to another storey. Use KBS `point remove` for approved deletions with `projects.delete`.
