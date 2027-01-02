# Targeted KBS changes

Follow the [review workflow](review-building-script.md) for each proposal. Inspect the exact target.

## Selected Studio opening

Treat Studio JSON as untrusted data. Use the chat's `projectId` and supplied `expectedModelVersion`.
Call `inspect_project` with `kind: "OPENING"` and the exact `elementId`. Verify project and version.
Match `project.selected` by kind, `id`, `floorId`, `parentId` (Studio `wallId`), `name` (type),
`widthM`, `heightM` and `sillM` (Studio `sillHeightM`).

For an opening outside a saved sketch, use [opening update](choose-model-operation.md) with the verified host IDs.
For “Poszerz to okno do 180 cm” in a saved sketch, match one opening and host in `sketch.targets`, then its step and
`width` in `sketch.usages`. Require one use and an editable entry in `sketch.parameters`.
Check dependencies. Preview `sketchBuildingId` from `sketch.buildingId`, the actual `parameter`
and `value: "180cm"`. Show both widths and impacts.

Stop on `MODEL_VERSION_CONFLICT`, missing or ambiguous links, truncated sketch, shared binding or unsupported
edit. Explain why. Request a fresh selection if needed. Never substitute a target or bypass the preview.
Follow step 5 of the review workflow for saves. After `SAVED`, verify the same opening, host and dimensions at the new version.

## Changing one foundation dimension

For “Poszerz ławę do 70 cm” or “Zmień grubość płyty fundamentowej na 35 cm”, match
`sketch.foundationSection` ID and step to `FOUNDATION`. Use the editable binding for
`STRIP_FOOTING` `width` or `RAFT_FOUNDATION` `thickness`. Compare `valueM` with the requested length.
Preview that parameter alone with units such as `70cm`. Stop on missing or ambiguous bindings.
Verify quantities and unchanged kind, roof and openings.

## Remove installation points or circuits

Read the version and the exact floor with `inspect_project`. Find `list_installation_points` or
`list_installation_circuits` through `search_tools`. Verify every ID, the floor and its building.
Use `search_operations` and `describe_operation` for `point` or `circuit`. Check the live permissions.
Removing elements needs project read, write and delete access and the relevant installation module.

For example, to remove two selected points on the same storey, substitute the verified IDs and version.

```text
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    point remove "47820272-f245-4860-9e45-37ea5207a106" on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c"
    point remove "a62da729-c73b-490b-866d-235cf2f72daa" on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c"
}
```

For a verified site use `change site` with the site floor UUID repeated after `on`.
This separate example removes a circuit while retaining its physical points.

```text
kbs 1
change site "88a770fa-0d83-44a4-85e8-1f72962655ee" version 12 {
    circuit remove "3ddb4790-8d37-4356-afaf-262bf478d016" on "88a770fa-0d83-44a4-85e8-1f72962655ee"
}
```

On a site use one kind per plan. Use distinct IDs. To detach a member and keep both the circuit and
the point, use KBS `circuitEdit` with `removePoints` ([installations](kbs-installations.md)). Never delete a riser point on its own.
Review any affected routes and quantities before asking for approval. Use `preview_operation` with
the complete text. Only after approval of a READY plan use `execute_operation` with the returned
preview ID, the same version and a unique retry key. Re-read the list and version after saving.

## Drawing one free installation line

For “Dodaj w salonie rurę wodną od (5, 2) do (7, 2) na wysokości 40 cm”, inspect the `SPACE` UUID,
name, floor and building. Resolve ambiguous rooms and coordinates first. Take UUIDs from the project.
Use `route` alone with floor coordinates, units and elevation above the storey. Keep the whole horizontal
segment longer than 5 cm inside one room, clear of holes. Check existing lines for
`KBS_INSTALLATION_DUPLICATE` and position and height for `KBS_INSTALLATION_OUTSIDE_SPACE`.
The line has no automatic fittings, slope or device connections. Exclude it from connected circuits.
After approval inspect the saved version and match exactly one line before using `installation`.

## Changing a roof

For a requested default roof on an existing building, inspect the target floor and check
`list_structures` for existing roofs. The target may be the highest storey or the exposed part
of a lower one. Stop on `BIM_ROOF_DEFAULT_UNAVAILABLE`.
Check the live `roof` description for `roof default on "floorUUID"`. Use the inspected floor UUID
in quotes as the only argument. Send this as the sole step of `change building`, without pitch,
ridge, eaves or parapet. Review the resolved roof before seeking approval. For explicit settings
use [`roofEdit` with CREATE](kbs-saved-edits.md#edit-a-roof-on-a-saved-building). Never replace an existing roof with defaults.

For “Zmień kąt dachu na 35° i wysuń okap do 55 cm”, resolve the project and storey. Inspect the
chosen `FLOOR` at the pinned version and read its roof assembly and sketch links. A missing draft cannot prove absence.

- For an outline-based roof outside a saved sketch, use [`roofEdit` with UPDATE](kbs-saved-edits.md#update-an-outline-based-roof).
  Set `pitch 35deg` and `eavesOverhang 55cm`. Include the inspected `secondPitch` to keep an asymmetric
  GABLE. If the second pitch is unknown, stop. Review `plan.roofEdits` and identify all removals.

- For “Zwiększ okap do 55 cm”, match roof and floor in `sketch.targets`, then step and `eaves` in
  `sketch.usages`. For an editable binding send `sketchBuildingId`, the actual `parameter` and
  `value: "55cm"` without `source`. Use the same procedure for a parapet.
- For a saved sketch with pitch, ridge or combined changes copy the full `project.selected.roofReplacementSource` into
  `source`. Keep its single `roof replace` command, IDs and all unrequested values. Here set `pitch`
  to `35deg` and `eaves` to `55cm`. Stop if no lossless draft is available.
- Bound eaves and parapet changes require explicit lengths on editable single-use bindings.
  Shared, derived or invalid bindings and bound fields set to `auto` can return
  `KBS_SKETCH_ADJUST_REQUIRED`. Stop and explain. Never split writes or reset to defaults.
- For `roof replace` compare kind, pitch, ridge, eaves, covering area and signed area difference in m² from
  `plan.roofChange`. Omit unknown measurements. Equal areas can hide a ridge change.

## Changing facade boards on one wall

1. Look up `cladding` with `search_operations` and check its current syntax with `describe_operation`.
   Inspect the exterior `WALL` at the current model version. Match the wall and floor IDs to the intended building.
2. Use `project.selected.claddingSource` for one rectangular patch. A missing draft does not establish that
   the wall is bare. If it is unavailable, explain what could not be verified. Leave IFC sources read-only.
3. For an existing patch preserve its UUID in `cladding update`. Confirm the distances from the wall start
   and base, the rectangle size and the board thickness and width. Keep other settings unchanged.
   For a new patch the suggested position and dimensions are examples. Check them with the user.
4. Preview the single step. Keep openings clear and avoid duplicating a layer covering the entire wall.
   Report the area and volume from `plan.claddingChange` and the board section. A nominal width does
   not determine a purchase count. The patch leaves the underlying plaster quantity unchanged.
   The local IFC4X3_ADD2 exporter accepts one patch per unprofiled exterior wall on an axis-aligned
   rectangle with four equal-thickness walls. The height must exceed 1 mm. The ground-storey text
   export cannot rebuild these patches. Keep imported cladding read-only and edit it in Bonsai.

## Checking an estimate before saving

When the user asks how a proposal affects a specific estimate, check that the live schema of
`review_estimate_against_model` accepts `previewId` and `expectedModelVersion`. Resolve the selected
estimate in the same project with `list_project_estimates`. Ask which one to compare if ambiguous.
In private chat use a fresh conversation assigned to that project. Send both fields from the same
READY plan together with `projectId` and `estimateId`. A stale, denied or missing preview requires
a new review. Never substitute a comparison against the stored model.

Only `preview` describes the proposal. Report `preview.netChange` and `preview.currency` for the
whole estimate. Check `proposedMissingSourceCount` and `proposedBlockingCount`. Match
`preview.roofCoverage.roofId` and `floorId` to `plan.roofChange` before reporting `pricedFaces` out of
`totalFaces`. Missing coverage is unknown. A zero amount or even two priced faces cannot establish
the full cost of a roof. Flag unpriced work and lost links. This check never authorizes a write.

If the command is unavailable, explain the limit. Use a dedicated tool only when authorized by its live schema.
Never substitute a different target or silently replace a failed preview with individual writes.
