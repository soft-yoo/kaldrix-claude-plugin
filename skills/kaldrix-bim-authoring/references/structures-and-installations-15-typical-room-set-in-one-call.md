## Typical room set in one call

`add_installation_point_presets_for_floor` takes `projectId`, `floorId`, the reviewed `expectedModelVersion`
and a stable `idempotencyKey`. For one room send `presets: [{spaceId, preset: "KITCHEN"}]` with the actual
room UUID. For a group send one entry per room. Never send an empty list. The tool plans points from
walls, doors and windows. Choose `KITCHEN`, `BATHROOM`, `ROOM`, `LIVING_ROOM`, `HALL`, `WC`,
`LAUNDRY`. Omit `preset` for the suggestion from room name and type (named WC or toaleta → `WC`, pralnia or laundry →
`LAUNDRY`). Every preset adds a switch beside the door and a ceiling light point; the rest depends on the preset
(worktop sockets, sink, shower, radiators under windows…). Use it first, then fine-tune.

For the whole floor omit `presets`. This is a separate choice. Without `presets`
every room gets its suggested preset (kitchen → `KITCHEN`, bathroom → `BATHROOM`, corridor/staircase → `HALL`, …)
in one atomic call with one model version bump — same contract as the app. Existing points are not duplicated, so
complete rooms are skipped. Read the returned presets, counts and `rooms[].pointIds`. Match these IDs
in `list_installation_points` for full point details. Over 200 points in total → call again
with `presets` for smaller room groups. Focused workflow: set `system` (ELECTRICAL, WATER, DRAINAGE, HEATING, GAS or
VENTILATION) and the rooms in `presets`; only matching point kinds are planned and saved. Presets do not guarantee
equipment for every branch in every room: use `add_installation_points` for individual equipment (e.g. gas
appliances). Then read the returned modelVersion and plan circuits from the saved source and receiver IDs.
