# Moved-spool test project (PipSpool 3.0.6, issue #31)

- `Cube.3mf`: OrcaSlicer 2.5.4 project on **Sovol SV08 - INDX**. One cube on filament 6 (`#8` TPU 95A Black), saved after the spool moved from T2 to T5 and Slot Sync was applied. The same `#8` preset is still on the unused slot 3.
- `Cube_PLA_0.2_54m49s.gcode`: the exported slice of it.

```
sliced filament_map = 1,1,1,1,1,6,1,1
filament used [g] = 0.00, 0.00, 0.00, 0.00, 0.00, 12.99, 0.00, 0.00
```

SliceSync 3.0.6: *"Unsupported or incomplete Orca slice evidence: ambiguous filament identities"*. Setting slot 3 to Generic PLA and reslicing fixes it.

Checked before upload: no printer address, API key or other connection details in either file.
