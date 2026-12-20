# Painted test project (PipSpool dev.12, issue #29)

- `cpap-gantry-coupler.3mf`: OrcaSlicer 2.5.4 project on **Sovol SV08 - INDX**. One object on filament 8 (#4 PETG Dark Purple), base **multi-material painted with filament 3** (#8 TPU 95A Black), supports (base and interface) on filament 1 (#3 PLA Silver).
- `cpap-gantry-coupler_PLA_0.2_2h45m.gcode`: the exported slice of it.

```
project  filament_map = 1,1,1,1,1,1,1,1
sliced   filament_map = 1,1,3,1,1,1,1,8
filament used [g] = 15.20, 0.00, 5.26, 0.00, 0.00, 0.00, 0.00, 17.00
```

SliceSync dev.12: *"Slice context unavailable: painted model data is not exposed by this API"*.

Checked before upload: no printer address, API key or other connection details in either file.
