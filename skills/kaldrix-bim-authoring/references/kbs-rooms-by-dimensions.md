# Rooms without a drawing

Show the complete `preview_operation` result and obtain approval before `execute_operation`.

For rooms measured on site, a flat or a renovation, use `change project` with the project UUID. No
building or storey is needed. Use these commands only, up to 64 steps and each saved room once.
Openings are `WIDTH*HEIGHT` or `WIDTH*HEIGHT*COUNT`, comma-separated.

```kbs
kbs 1
change project "5f0d7c1e-6b0a-4d3c-9a38-2f0d5f7b8e11" version 7 {
    surveyRoomAdd name "Living room" length 5m width 4.2m height 2.6m windows "1.5m*1.4m*2" doors "90cm*2.05m" sockets 6 switches 2 lights 1
    surveyRoomAdd name "Bathroom" length 3m width 2m height 2.5m type BATHROOM doors "80cm*2.05m" reveal 15cm
}
```

`surveyRoomEdit room ID` takes the same fields. Omitted fields stay. A windows or doors list replaces
every opening of that kind and empty quotes clear it. `surveyRoomRemove room ID` requires delete access.
Read room IDs and quantities with `list_survey_rooms`. These rooms have no position, so they do not
appear on the plan or in IFC. Do not draw the same room as well, or the estimate counts it twice.
