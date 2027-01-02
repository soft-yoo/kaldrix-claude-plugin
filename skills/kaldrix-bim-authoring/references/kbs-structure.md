# Saved framing systems and independent members

Read `inspect_project` and `list_structures` at the same model version. Call `search_operations` with the project and the intended change, then `describe_operation` for `structure`. Use the building, floor and saved system or member UUIDs. Check STRUCTURES and the active project parts.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    structure on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" action CREATE kind TIMBER_FLOOR_JOISTS spacing 60cm width 8cm height 20cm
}
```

Replace the sample IDs and version. Keep one floor per plan. For CREATE choose the floor, a room with `space "<roomId>"`, or a custom polygon with `outline "0m,0m;4m,0m;4m,6m;0m,6m"`. Use one host. UPDATE takes `system "<systemId>"` and only the settings to change.

- `TIMBER_FLOOR_JOISTS` takes bearingLength and the main section. For `TIMBER_POST_FRAME` set postHeight, girtCount, plates and braces.
- `CEILING_GK_SINGLE`, `CEILING_GK_DOUBLE` and `CEILING_TIMBER` take spacing, boardType and layers. Use secondarySpacing on a double grid. Check the net board area.
- For a separate beam or post, write `structure on "<floorId>" action ADD role BEAM from "1m,2.4m,2m" to "5m,2.4m,2m" width 8cm height 20cm`. Y is vertical. Use EDIT or DELETE with `member "<id>"`.
- Use `rafters` to create or update roof framing. For any system, including roof framing, use `structure on "<floorId>" action REMOVE system "<id>"` or EXPLODE. The latter keeps independent members and discards boards, connectors, fixings and parametric editing. Review lost estimate sources. REMOVE, EXPLODE and DELETE require projects.delete in addition to read and write.

Use `preview_operation` with the full script and the reviewed version. Check `structureChanges` for IDs, counts, timber m³ and board m² before and after. On EXPLODE retain the proposed member IDs. Check estimate impact before approval. Only execute the approved READY preview with `execute_operation`, confirm=true and a stable retry key. Re-read the saved model and review estimates.

For custom supports, generated member overrides, roof attachment, reset options, full BOM or detailed drawings, check the specialist catalog. A revised IFC part is a reference. Apply changes to the native system in KBS after reviewing the geometry and quantities. A new copy has new native IDs.
