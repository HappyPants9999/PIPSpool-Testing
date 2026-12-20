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

For comparison, the sliced G-code of these setups has `filament_map = 1,1,1,1,1,1,1,8`, which may be what dev.11 flags as *"project and sliced nozzle assignments differ"* whenever a slot other than 1 is used.

Checked before upload: no printer address, API key or other connection details in the file (`host_type = octoprint`, no print host set).
