# Circuits, lines, risers and underfloor heating in KBS

Read `inspect_project` and the live point, circuit or riser list at the same model version. Call `search_operations`, then `describe_operation` for the command. Circuits, risers and underfloor heating need the INSTALLATION_DESIGN module. Plain lines need only INSTALLATIONS.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    circuitAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" medium POWER points "47820272-f245-4860-9e45-37ea5207a106" source "a62da729-c73b-490b-866d-235cf2f72daa" spec YDYP_3X2_5 protection B16 name "Kitchen sockets"
}
```

Replace the sample IDs and version. Repeat one command for different elements of one storey. Keep riser commands single. Write fields in this order:

- `circuitAdd on FLOOR medium M points "ID,ID" [source ID] [spec S] [protection P] [rcd R] [topology T] [level L] [reserve 0.1] [name N]`
- `circuitEdit on FLOOR circuit ID [source ID] [addPoints "ID"] [removePoints "ID"] [spec S] [protection P] [name N]`. `points` replaces the whole list. `clearSource`, `clearProtection`, `clearRcd`, `clearTopology` and `clearRoute` take `on`.
- `circuitRoute on FLOOR circuit ID point ID path "1m 2m,5m 2m"` sets the bends to one point. `clearPath on` restores the automatic route.
- `routeAdd on FLOOR kind WATER_PIPE height 20cm path "1m 1m,3m 1m,3m 4m"`, `routeEdit on FLOOR line ID [height L] [path P] [name N]`, `routeRemove on FLOOR line ID`
- `riserAdd from FLOOR to FLOOR x L y L lines "COLD_WATER,DRAIN:PVC_U_110" name N`, `riserEdit riser ID [x L y L] [from FLOOR] [to FLOOR] [lines V]`, `riserRemove riser ID [keepPoints on]`
- `underfloorAdd on FLOOR room SPACE manifold POINT [pattern SPIRAL|MEANDER] [spacing L] [pipe PE_X_16] [loops N]`. The manifold is a `UFH_MANIFOLD` point on the same storey.
- `underfloorEdit on FLOOR room SPACE [circuit ID] [spacing L] [pipe S] [loops N] [length L]`. Without `circuit` it changes every loop of the room. `length` needs `circuit`.
- `underfloorRemove on FLOOR room SPACE` removes every loop of the room.

Use `slope` only for DRAIN. A hand-drawn network refuses `clearRoute`, `topology`, `level` and `faceOffset`. A line fixed to a wall refuses `path`. With `space`, keep every `routeAdd` point in that room. Disconnect the circuits of a storey before `riserEdit` cuts it off.

Every `*Remove`, `riserEdit` with `from`, `to` or `lines` and `underfloorEdit` with `loops` needs `projects.delete`. Delete only on explicit request and name what disappears. Loops used by an active estimate are protected.

Use the specialist tools for suggestions, RCD groups, explicit networks, bends at different heights, underfloor exclusions and site installations. Preview the whole plan, review lengths and warnings, then execute the approved READY preview with confirm=true. Read the saved circuits again before the next plan.
