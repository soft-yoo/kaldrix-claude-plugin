## Units and coordinates (read once)

- In a [KBS plan](kbs-saved-edits.md) include units with each length, for example `height 30cm`.
- For specialist tool inputs use metres and degrees (0 = +X, counter-clockwise). A 14×14 cm post is `width 0.14, height 0.14`.
- Plan X/Y = shared project coordinate system of room outlines and wall paths (`get_floor_detail`, `get_space_detail`, `get_wall_detail`).
- For an installation point use KBS `x` and `y` for the plan coordinates (returned as `planX` and `planY`), and `height` above the floor.
- Members and generated geometry: `{x, y, z}`, `x`/`z` = plan X/Y, **`y` = height above the floor** (post: `y = 0` → `y = 2.7`; roof members may exceed floor height).
- Ids: `spaceId`, `wallId`, slab ids from `get_floor_detail` (or `list_elements`); `roofAssemblyId` from `list_structures` after saving the reviewed KBS plan; `memberId` / `systemId` from `list_structures`; `pointId` from `list_installation_points`; `circuitId` from `list_installation_circuits`; `buildUpId` from `list_build_ups`.
- Every write returns new ids and `modelVersion`; reads are cheap — re-read instead of guessing.

Reference values: `kaldrix://projects/installation-point-kinds`, `kaldrix://projects/structural-member-roles`,
`kaldrix://projects/framing-system-kinds`, `kaldrix://projects/build-up-templates`, `kaldrix://estimation/quantity-rules`.
