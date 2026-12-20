## PipSpool 3.0.3-dev.11: INDX stock-check retest (Windows)

**Setup:** Windows 11 Home 26H2, OrcaSlicer 2.5.4 (Microsoft Store build 74449c73), Spoolman 0.27.1, SV08 INDX with 8 tools. Wheel SHA-256 matches the README (`A326CAA9…F2F84B6E`). Other PipSpool copies turned off. *Check stock after slicing (experimental)* on.

**Slots:** 1 = #3 VOXELPLA PLA Silver, 8 = #4 VOXELPLA PETG Dark Purple, 2–7 = Generic PLA.

### 1. Install

Installed locally, amber **Development build · PipSpool 3.0.3-dev.11** banner, footer *PipSpool 3.0.3-dev.11*, printer state refreshed.

![dev.11 banner](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-01-banner.png)

### 2. Single object on slot 1 (#3)

**Works.** Same unpainted coupler plate on slot 1. SliceSync shows *"Physical tool routing could not be verified. Stock estimates only."* and one row:

| Spool | Required | Remaining | Reserve | Stock | Present |
|---|---|---|---|---|---|
| Silver (#3) | 9.62 g | 1000 g | 10 g | Enough stock | Unknown |

9.62 g matches Orca's slice summary (Total filament 9.62 g). Presence is **Unknown**, as expected.

**The Printer connections window didn't need to be open:** I sliced normally and the result appeared in the PipSpool tab's SliceSync section afterwards. That's a big usability improvement; having to keep a PipSpool window open for every slice would have kept most people from using it.

![single object on slot 1: stock row](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-02-single-slot1-stock.png)

### 3. Separate objects on slot 1 (#3) and slot 8 (#4)

Coupler on slot 1 (#3) and a separate cube on slot 8 (#4), both unpainted. Orca's summary: slot 1 9.29 g model + 5.15 g tower = **14.44 g**, slot 8 13.34 g + 5.14 g = **18.48 g**, 175 tool changes.

![two objects, Orca filament summary](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-03-two-objects-orca.png)

**Refused:** *"Unsupported or incomplete Orca slice evidence: project and sliced nozzle assignments differ"*. No stock rows, and the recorded loadout preview stays empty.

![project and sliced nozzle assignments differ](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-04-two-objects-refusal.png)

In dev.11's `parse_orca_slice_gcode()`, this comes from comparing the routing captured from the project at slice start (`expected["project_routing"]`) with the sliced config. With one filament they matched; with two, Orca's `Auto For Flush` seems to rewrite `filament_map` during slicing (the earlier one-filament slice already had `filament_map = 1,1,1,1,1,1,1,8`), so the captured project map and the sliced map no longer agree.

(The status line above SliceSync also showed *"Could not read the printer link…"* at this point; the printer was on and the single-object slice just before had refreshed fine.)

Values from this slice's exported G-code:

```
; filament: 1,8                                 (header)
; nozzle_diameter = 0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.4
; physical_extruder_map = 0
; filament_map = 1,1,1,1,1,1,1,8
; filament_map_mode = Auto For Flush
; enable_filament_dynamic_map = 0
; gcode_flavor = klipper
; single_extruder_multi_material = 0
```

These sliced routing values are **identical to the one-filament slice** that passed (same `filament_map = 1,1,1,1,1,1,1,8`). So the mismatch must be on the other side: the routing PipSpool captured from the project when this two-filament slice started differs from what Orca wrote, not the G-code itself.

### 4. Extra observations (folder permission, when the check runs, slot 8)

**Folder-wide read permission.** PipSpool asks to read each slice file by its exact path, e.g. `C:\Users\<me>\AppData\Local\Temp\orcaslicer_model\Sat_Dec_19\19_14_01#12076#32\Metadata\.12076.0.gcode`. The folder name includes the date, start time and process ID, and the file name the plate index, so the permission stops matching after every Orca restart (and for other plates), and the slice that triggers the prompt is refused and has to be redone. Replacing it with `C:\Users\<me>\AppData\Local\Temp\orcaslicer_model\*` (Orca accepts a trailing `\*` for the folder and everything below) fixed that: across several Orca restarts, every slice was read without a prompt. Suggestion: request that folder once instead of each file.

**SliceSync has to be opened before slicing.** If the **SliceSync** section of the PipSpool tab hasn't been opened since Orca started, a slice isn't picked up: it stays on *"Waiting for a supported slice."* and the plate has to be changed and resliced after opening it. If SliceSync is opened first, even the first slice after a fresh Orca start is picked up. (The Printer connections window doesn't need to be open.) If there's no way around this, it should be clearly documented.

![Waiting for a supported slice when SliceSync wasn't opened first](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-05-waiting-not-activated.png)

With SliceSync opened first: *"Slice checked. Estimates include known purge; no loadout, inventory or printer write was made."* and Silver (#3) 12.74 g required, 1000 g remaining, Enough stock, Present Unknown.

![slot 1 result after a fresh restart](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-06-slot1-after-folder-grant.png)

**Slot 8 alone fails too.** Right after that successful slot 1 slice, changing the same single object to filament 8 (#4) and slicing again gives *"project and sliced nozzle assignments differ"*. So the refusal in test 3 isn't about using two filaments: it happens whenever slot 8 is used.

![slot 8 only: nozzle assignments differ](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-07-slot8-only-refusal.png)

**Slot 8 on a fresh start, no earlier slice:** restarted Orca, added a primitive, set it straight to filament 8 (#4) and sliced, with no previous slice of that plate. **Same refusal:** *"project and sliced nozzle assignments differ"*. So it doesn't depend on an earlier slot 1 slice; any slice that uses slot 8 is refused, while slot 1 works.

![fresh start, slot 8 only](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev11-windows/dev11-08-fresh-start-slot8-refusal.png)

**The refusal sticks.** Once a slot 8 slice has been refused, switching the object back to filament 1 (#3) and slicing again **does not clear it**: SliceSync keeps showing *"project and sliced nozzle assignments differ"* instead of the slot 1 estimate that worked before. It's cleared by **restarting Orca** or by **File → New Project**, so the stale routing seems to be kept per project.

**Not specific to slot 8: any tool other than T0 is refused.** Loaded a spool into T2 with Spooltag and sliced an object on slot 3: same *"project and sliced nozzle assignments differ"*. So far only slot 1 / T0 slices get a stock estimate.

### Summary

| Case | Result |
|---|---|
| Object on slot 1 (#3) | **Works**: stock estimate, Present Unknown, grams match Orca |
| Object on slot 3 (T2) | Refused: nozzle assignments differ |
| Object on slot 8 (#4), incl. fresh Orca start | Refused: nozzle assignments differ |
| Slot 1 + slot 8 objects | Refused: nozzle assignments differ |
| Back to slot 1 after a refusal | Still refused, until Orca restart or New Project |
| SliceSync not opened before slicing | "Waiting for a supported slice" until the plate is changed and resliced |
| Folder permission `orcaslicer_model\*` | Works across restarts, no per-slice prompts |

### Test project

A 3-tool project (cube on slot 1 / #3, cylinder on slot 3 / #8, sphere on slot 8 / #4) is available at https://github.com/HappyPants9999/PIPSpool-Testing/tree/main/dev11-windows/project.

| | `filament_map` |
|---|---|
| Saved project | `1,1,1,1,1,1,1,1` |
| Sliced G-code | `1,1,3,1,1,1,1,8` |

Orca writes each used slot's own number into the sliced `filament_map` (slot 3 → 3, slot 8 → 8) but the project keeps 1 everywhere. Slot 1 matches in both, so it passes. Every other used slot differs, which lines up with *"project and sliced nozzle assignments differ"* for any tool other than T0. Tool changes in the G-code: T0 x175, T2 x88, T7 x88.
