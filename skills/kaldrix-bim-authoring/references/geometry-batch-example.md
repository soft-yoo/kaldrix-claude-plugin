# Batch editing

For one kind of change use KBS first: `wallEdit`, `wallRemove`, `slabAdd`, `slabEdit`, `slabRemove` or `roomEdit`. `apply_geometry_batch` accepts a typed `operations` object and edits one floor atomically. Use it for what KBS does not cover: a new wall path, base elevation or vertical profile, a 3D slab surface, or different edits that must be saved together.

- `updateWalls` takes `wallId` and only the requested fields from `name`, `type`, `path`, `height`, `thickness`, `baseElevation` and `verticalProfile`. Use `{x,y}` points for the path or profile. Appearance is separate.
- `createSlabs` takes `name`, `type` and a 3D `surface` of `{x,y,z}` points. Optional fields include `thickness`, `baseElevation` and `holes` as arrays of plan points. Read the resulting `createdSlabIds`.
- Other groups include `labelRooms` (names and functions), `updateSlabs` (name, type, thickness or 3D surface), `createPartitions` (internal path, type and thickness) and `removals`.

Room labels and removals require `projects.delete` and `confirm=true`; wall/slab updates require `confirm=true`. Add-only batches need only `projects.write`, without confirmation. Get the user's approval of the described changes before setting the flag.

Read the current tool schema for each entry. Example arguments:

```json
{
  "projectId": "<project-uuid>",
  "floorId": "<floor-uuid>",
  "expectedModelVersion": 12,
  "confirm": true,
  "operations": {
    "updateWalls": [{"wallId": "<wall-uuid>", "path": [{"x": 5, "y": 0.24}, {"x": 5, "y": 8.76}]}],
    "labelRooms": [{"spaceId": "<room-uuid>", "name": "Kitchen", "type": "KITCHEN"}],
    "createPartitions": [{"type": "PARTITION", "thickness": 0.12, "path": [{"x": 2, "y": 1}, {"x": 2, "y": 4}]}]
  },
  "idempotencyKey": "reviewed-floor-edit-1"
}
```

`operationsJson` is no longer accepted; unknown fields are rejected. Keep raw installation routes, room dimensions and appearance changes out of this batch. Use a reviewed KBS `pointUpdate` for fixture changes. For a structural member use `update_structural_member`.

Removals accept only WALL, SLAB, INSTALLATION_POINT, STRUCTURAL_MEMBER, FRAMING_SYSTEM and INSTALLATION_CIRCUIT. Each entry takes `elementType` and `elementId`. Inspect the dependencies and obtain approval for the complete effect. Require `projects.write`, `projects.delete` and `confirm=true`.

- Removing a partition with openings or attached routes also removes those elements. Include `confirmOpeningRemoval: true` on that entry only after approval of those losses.
- Removing a roof slab removes the whole roof assembly. Include `confirmRoofRemoval: true` on that entry only after approval of the entire roof removal.

A stale `expectedModelVersion` or invalid operation rejects the whole batch.

Use outline tools for building footprints. After the mutation, re-read `get_floor_detail` for derived room IDs and the current modelVersion; label derived rooms with `label_room`. Retry with the same input and idempotency key; never substitute a fresh model version into a previously reviewed edit.
