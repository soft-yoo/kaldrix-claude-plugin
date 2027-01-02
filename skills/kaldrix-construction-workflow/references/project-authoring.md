## Project Authoring step by step

Use `create_quick_house` for a new standard house with a priced estimate. For a custom model,
resolve the project first. When the live catalog supports the task, follow the
[reviewed KBS workflow](../../kaldrix-bim-authoring/references/review-building-script.md).
Inspect, describe, preview the complete change and ask the user to approve that exact preview
before saving. Verify the resulting version and geometry.

For existing geometry follow [saved model edits](../../kaldrix-bim-authoring/references/kbs-saved-edits.md).
Use `buildUp` to assign wall or slab layers. Use `pointAdd` and `pointUpdate` for installation points.
For geometry outside KBS, read the matching section of `kaldrix://projects/house-building-workflow`.
Use only the relevant steps below. Do not repeat work already saved through KBS.

1. `create_project`, or inspect an existing project (`get_projects`, `get_project_detail`).
2. Reuse `created.buildingId` returned by `create_project`.
3. For a polygon use `set_building_outline` with the outer-face `outline` polygon and positive `wallThickness` in metres.
4. For a separate floor or a clear height use `create_building_floor` explicitly in that building.
5. `get_floor_detail`: the floor outline is the outer wall faces; each wall summary has exact `axis` points and `envelopeEdgeIndex`.
6. Use KBS `wallPath` for a polyline or another wall type. Set the gap between parallel walls with `wallDistance`. Keep every segment within the floor outline.
7. Inspect generated rooms. Use `label_room` for functions or a separate ceiling height.
8. Use KBS `openingIntent` for cut-outs or placement by room or style. For existing wall openings use a reviewed KBS plan with `opening update` or `opening remove`.
9. For custom geometry on a saved floor use [KBS `roofEdit`](../../kaldrix-bim-authoring/references/kbs-saved-edits.md#edit-a-roof-on-a-saved-building) with CREATE. For the default on a saved building, prefer KBS `roof default` when available.

No independent room polygons or duplicate shared walls. For proportional building resizing use [KBS `resize`](../../kaldrix-bim-authoring/references/review-building-script.md#resizing-a-building). Send the reviewed `modelVersion` as `expectedModelVersion` to physical writes; re-read after intervening edits.
