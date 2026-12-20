# Slot 8 after a 3-tool slice (PipSpool dev.12, Linux, issue #29)

The 3-tool project ([`indx-3-tools.3mf`](../../dev11-windows/project)) was sliced once with objects on slots 1, 3 and 8. Then, **in the same project**, two objects were deleted and the remaining cube was moved to slot 8 and resliced. SliceSync refused: *"project and sliced nozzle assignments differ"*.

- `indx-3-tools-1.3mf`: the project saved after that reslice (one cube on slot 8)
- `indx-3-tools-1_PLA_0.2_28m50s.gcode`: the exported slice

```
saved project  filament_map = 1,1,1,1,1,1,1,1
sliced G-code  filament_map = 1,1,3,1,1,1,1,8
filament used [g] = 0.00, 0.00, 0.00, 0.00, 0.00, 0.00, 0.00, 13.31
```

Only slot 8 is used, yet the sliced map still has **3 for slot 3**, left over from the previous slice in this Orca session. dev.12 expects unused slots to keep the project value (1), so slot 3 fails the check. A fresh project doesn't have the leftover, which is why the Windows single-slot-8 test (new project) passed.

Checked before upload: no printer address, API key or other connection details in either file.
