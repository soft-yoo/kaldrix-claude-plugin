# Combine changes in one plan

Put all changes of a saved building that belong to one request in one `change building` plan. Mix commands, storeys
and order freely. Steps run in order and each sees the previous result. The user reviews one preview, approves once
and gets one new model version. If any step fails, nothing is saved. Fix that step and preview the whole plan again.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    wallEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" wall "47820272-f245-4860-9e45-37ea5207a106" thickness 15cm
    window O2 on "474a636a-a421-4d70-ab3e-a59560230606" center 5m width 120cm height 140cm sill 90cm
    roofEdit on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" action UPDATE roof "a62da729-c73b-490b-866d-235cf2f72daa" eavesOverhang 60cm
}
```

## Look before you ask

After a `READY` preview call `render_floor_svg` with `projectId`, `previewId` and `expectedModelVersion`. It returns
an image of the changed floor. Green marks added, amber changed and dashed red removed elements. Compare the picture
with the request, then draw the other floors listed in `planFloors` as `CHANGED` or `NEW` by `floorId`. Codes such as
`W2` or `O1` match `elements`, which add sizes in metres, UUIDs and IFC ids. Name the code and size when you ask
which element the user means. For a new house, a roof or several floors also call `render_building_svg`: `EXTERIOR`
and `INTERIOR` are 3D views, `FLOORS` shows all plans together. Its `notDrawn` lists what the view leaves out. If
something is misplaced, correct the script and preview again. Check `changes` with `drawn: false` in the data, because the picture cannot show them. After saving draw the floor again
with `floorId` and `format: "PNG"`. An image does not replace geometry validation.

## Rules

- Use the same command on an element once. Combine its fields in one step.
- Use at most 64 steps. Only a plan of `pointAdd` steps for one circuit takes 200.
- `partition` gives its alias to later `door` and `window` steps. Point to everything else by a saved UUID.
- Do not remove a wall whose opening you add or change in the same plan.
- Give `resize`, `footing`, `raft`, `roof`, `rafters`, `chimney`, `cladding`, `surface`, `installation`, `route` and
  `outlet` their own plan. Use `roofEdit` and `routeAdd` inside a combined plan.
- In `change site "UUID"` send one edit, or a series of `pointAdd`, `point remove` or `circuit remove`. Use the site floor UUID
  also after `on`. In `change project "UUID"` repeat one survey room command.
