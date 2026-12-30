## Manual examples

For one gas endpoint, use a [reviewed KBS change](review-building-script.md) with the verified building,
version and floor. Confirm that the point is in the requested room and check the snapped coordinates.

```kbs
kbs 1
change building "9f624a51-e0ce-4f2c-8284-45eaa178a376" version 7 {
    pointAdd on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" kind GAS_POINT x 2m y 1m height 50cm label "Cooker"
}
```

Heating source to a manifold (`create_installation_circuit`; obtain both point IDs first):

```json
{"projectId":"<project>","floorId":"<floor>","medium":"HEATING_SUPPLY_RETURN","sourcePointId":"<heat-source>","pointIds":["<ufh-manifold>"],"topology":"TREE","expectedModelVersion":7,"idempotencyKey":"qa-installation-authoring-2"}
```

Separate cold/hot runs to one fixture = two `create_installation_circuit` calls, each with the latest returned version:

```json
{"projectId":"<project>","floorId":"<floor>","medium":"COLD_WATER","sourcePointId":"<water-manifold>","pointIds":["<water-sink>"],"topology":"STAR","expectedModelVersion":7,"idempotencyKey":"qa-installation-authoring-3"}
```

Repeat with HOT_WATER and the new version; the two calls are not one atomic batch. For a whole floor prefer reviewed circuit suggestions.

Drain branch (`create_installation_circuit`):

```json
{"projectId":"<project>","floorId":"<floor>","medium":"DRAIN","sourcePointId":"<stack>","pointIds":["<wc-drain>"],"spec":"PVC_U_110","slope":0.02,"expectedModelVersion":7,"idempotencyKey":"qa-installation-authoring-4"}
```

Ventilation: `suggest_ventilation` → review → `apply_ventilation_suggestions` at its version; create MVHR_UNIT, distribution boxes, AIR_INTAKE and AIR_EXHAUST individually; then suggest/apply circuits with system VENTILATION. `get_ventilation_route_report` gives actual room flows and flexible duct runs (ducts are also empty for connected rigid Spiro routes; take their lengths from list_installation_circuits and get_installation_circuit_layout). Run `suggest_ventilation` again for whole-project balance; a room flow report alone does not establish it.
