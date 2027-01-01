## Editing and ownership

- Envelope geometry: `set_building_outline` or `set_floor_outline`. For wall type, thickness, height or name use KBS `wallEdit`. Remove a partition with KBS `wallRemove`. For a new path, base elevation or sloped top use `apply_geometry_batch` with `operations.updateWalls`. Review attached openings and routes before confirming. Room division is recalculated. Re-read room IDs after splits and merges.
- There are no room creation/removal, room merge/split, wall joining, boundary repair or legacy blueprint-build tools. Shared partitions exist once. A room label does not move walls, installations or slabs; a room cannot be deleted as a physical element.
- Send the current `modelVersion` on every versioned mutation; on a version conflict read the model and plan again. Inspect results for the current version, created IDs and validation feedback.
