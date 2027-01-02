## Playbook: Instalacja elektryczna

1. `add_installation_point_presets_for_floor` (sockets, switches, light points per room type); adjust with
   KBS `pointUpdate` for edits and a reviewed KBS `point remove` plan for deletion.
2. KBS `pointAdd`: one `DISTRIBUTION_BOARD` (e.g. hall, wall-mounted).
3. `suggest_installation_circuits` `system: "ELECTRICAL"` → show circuits (lighting ≤ 12 points B10 3×1,5, sockets ≤ 10
   per room B16 3×2,5, 400 V hob 5×2,5, LAN / TV home runs). `missingSources` names the missing source kind; with
   `medium`, existing trade sources lack that line: add the medium to a suitable riser (`update_installation_riser`) or
   add a compatible source point. Sources are chosen per medium (separate supply/extract or cold/hot risers work). A
   local MVHR unit feeds risers even when it also serves local diffusers.
4. `apply_installation_circuit_suggestions` with the same `system`.
5. `list_installation_circuits` → metres per cable (`totalLength` with reserve), fittings, warnings; fix with
   KBS [`circuitEdit` or `circuitRoute`](kbs-installations.md).
6. Estimate: `INSTALLATION_POINT_COUNT` per point kind + `CIRCUIT_LENGTH` per cable spec + `CIRCUIT_COUNT` per
   protection (B10/B16) + `CIRCUIT_FITTING_COUNT` (`BOX`).
