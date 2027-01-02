## Playbook: Woda i kanalizacja

1. Use `add_installation_point_presets_for_floor` with one entry in `presets` per selected kitchen or bathroom.
2. Sources via KBS `pointAdd`: water `WATER_MANIFOLD` (else `WATER_RISER` / `WATER_METER`), drains
   `DRAIN_STACK` (near the bathroom), heating `HEAT_SOURCE` / `UFH_MANIFOLD`, gas `GAS_METER`.
3. `suggest_installation_circuits` `system: "WATER"` then `"DRAINAGE"` → cold + hot per fixture to the manifold,
   drains to the nearest stack with 2 % fall (WC PVC-U 110, others 50).
4. `apply_installation_circuit_suggestions` per system; check `DRAIN_DEPTH_EXCEEDED` / `POINT_UNREACHABLE` in
   `list_installation_circuits`, fix with KBS [`circuitEdit`](kbs-installations.md) (`levelOffset`, `slope`).
5. Estimate: `CIRCUIT_LENGTH` filtered by spec + medium (e.g. `[PEX_AL_PEX_16, COLD_WATER, HOT_WATER]`, `[PVC_U_110]`),
   `CIRCUIT_FITTING_COUNT` (`ELBOW`, `TEE`, `END_CAP`), points via `INSTALLATION_POINT_COUNT`.
