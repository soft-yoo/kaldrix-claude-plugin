# Outlines, storey copies, layers and route groups in KBS

Use these commands for a saved building. Call `search_operations`, then `describe_operation`. They can share [one plan](kbs-combined-plan.md) with other changes. Replace the sample IDs and version.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    buildingOutline path "0m 0m,12m 0m,12m 6m,7m 6m,7m 10m,0m 10m"
    buildingMove x 2m y -1.5m
}
```

- `buildingOutline path P` sets any polygon. List the corners in order and do not repeat the first. Wall thickness stays. An edge with openings or installations cannot disappear. Move them first when the preview returns `BUILDING_OUTLINE_ATTACHED_ELEMENTS`.
- `buildingMove x L y L` takes signed offsets, not a position.
- `storeyOutline on FLOOR path P` gives one storey its own outline. `linked on` restores the building outline.
- `storeyCopy on FLOOR to FLOOR [walls "ID"] [points "ID"] [members "ID"]`. Without lists it copies the whole storey. Circuits and riser points stay behind.
- `layersAdd name N target WALL|SLAB|ROOF layers "MATERIAL L,MATERIAL L"` or `layersAdd template T`. Read `list_build_ups` for templates and saved IDs.
- `layersEdit id ID [name N] [layers V]` replaces all layers and changes every wall and slab that uses them. `layersRemove id ID` keeps the thickness.
- `groupAdd on FLOOR name N [color "#2f7fd1"] [lines "ID,ID"]`, `groupEdit on FLOOR group ID [name N] [color C] [lines V]`, `groupRemove on FLOOR group ID`

Write a frame layer as `TIMBER_FRAME 145mm STUD 45mm 60cm MINERAL_WOOL`: thickness, role, member width, spacing and optional fill. Write `KIND:OTHER_MATERIAL L` for a material outside the list.

A new layer set gets its ID when the plan is saved. Assign it with `buildUp` in the next plan. `KBS_LAYERS_SHARED` means another building uses the same layers, so ask before using `update_build_up`.

`storeyOutline`, `layersRemove` and `groupRemove` need `projects.delete`. Use them only on explicit request. Check lost elements and changed quantities in the preview, then execute the approved READY preview with confirm=true.
