# Building outline authoring

A project contains independent buildings, each with a stable UUID, name, description, type and an outer-face `baseOutline`. Floors belong to one building and inherit its footprint unless they have an `outlineOverride`. Coordinates use project plan metres (x, y); 3D plan coordinates are (x, z), with height on y.

## Required order

project → building → outline → floors → partitions → room labels; steps: [required order](house-building-workflow-03-required-order.md). Relationships:

- Prefer [KBS](review-building-script.md) for supported outlines, storeys, partitions, names and openings. Storeys generate envelope walls and the initial interior. Partitions divide it into derived rooms.
- Each opening belongs to one physical wall. Room references only help placement.
- On the highest building floor the roof follows the effective floor outline, not room divisions.
  Heights are floor-local. For a saved building, KBS `roof default` can cover an eligible storey or its exposed part.
- Floors have existing shared floor and ceiling surfaces to configure; never a slab per room. `buildUps` are reusable layered construction definitions referenced by walls and slabs, not buildings or floors.
- Structures and installations are room- or floor-scoped and added with typed tools.

## Editing and ownership

- Envelope geometry: `set_building_outline` or `set_floor_outline`. Use KBS `wallEdit` and `wallRemove` for walls and `slabAdd`, `slabEdit` or `slabRemove` for slabs. Use `apply_geometry_batch` for a new wall path or a 3D slab surface. Removing a partition recalculates room division. Re-read IDs after splits and merges.
- There are no room creation/removal, room merge/split, wall joining, boundary repair or legacy blueprint-build tools. Shared partitions exist once. A room label does not move walls, installations or slabs; a room cannot be deleted as a physical element.
- Send the current `modelVersion` on every versioned mutation; on a conflict read the model and plan again. Inspect results for the current version, created IDs and validation feedback.

## More than one building

Repeat building metadata, footprint and floors in the same project for a garage or another house, with an explicit `buildingId`. Each roof uses the highest floor of its own building. Building-local risers and structural supports do not link independent buildings; site geometry stays outside their floor collections. Site floor, reports and removal: [more than one building](house-building-workflow-05-more-than-one-building.md).
