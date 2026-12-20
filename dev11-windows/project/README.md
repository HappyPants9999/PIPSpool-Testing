# INDX 3-tool test project (PipSpool dev.11, issue #29)

`indx-3-tools.3mf`: OrcaSlicer 2.5.4 project on the **Sovol SV08 - INDX** preset (8 tools), `0.20mm Standard @Sovol SV08 0.4 nozzle`, three unpainted primitives:

| Object | Filament slot | Tool | Preset |
|---|---|---|---|
| Cube | 1 | T0 | `(#3) PLA Silver - VOXELPLA - PipSpool` |
| Cylinder | 3 | T2 | `(#8) TPU-95A TPU 95A Black - JAYO - PipSpool` |
| Sphere | 8 | T7 | `(#4) PETG Dark Purple - VOXELPLA - PipSpool` |

Slots 2 and 4–7 are `Generic PLA @Sovol SV08`.

Routing saved in the project (`Metadata/project_settings.config`):

```
filament_map = 1,1,1,1,1,1,1,1
filament_map_mode = Auto For Flush
physical_extruder_map = 0
nozzle_diameter = 0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.4
```

Sliced and exported from this project: [`indx-3-tools_PLA_0.2_3h14m.gcode`](indx-3-tools_PLA_0.2_3h14m.gcode). Key values:

```
filament_map = 1,1,3,1,1,1,1,8
filament used [g] = 23.27, 0.00, 11.61, 0.00, 0.00, 0.00, 0.00, 16.07
tool changes: T0 x175, T2 x88, T7 x88
(physical_extruder_map, nozzle_diameter, mode, flavour unchanged)
```

In the slice, Orca sets each **used** slot's `filament_map` entry to its own number (slot 3 → 3, slot 8 → 8), while the saved project has 1 for every slot. Slot 1 is 1 in both, which matches slot 1 being the only one that passes. Any other used slot differs, which matches *"project and sliced nozzle assignments differ"*.

Checked before upload: no printer address, API key or other connection details in either file (`host_type = octoprint`, no print host set).
