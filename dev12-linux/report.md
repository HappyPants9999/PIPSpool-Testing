# PipSpool 3.0.3-dev.12, Linux retest (issue #29)

## Setup

- Linux Mint, OrcaSlicer 2.5.4 (Flatpak), printer preset **Sovol SV08 - INDX** (8 tools), Klipper/Moonraker on the printer
- Wheel `pipspool-3.0.3.dev12-py3-none-any.whl`, SHA-256 `ba6a84e6c558b1a0cc4450d0825f6dbda02b413b5229a61f89e6e81d296c201d` (matches)
- Stable PipSpool disabled
- Loaded: slot 1 / T0 = #3 PLA Silver, slot 3 / T2 = #8 TPU 95A Black, slot 8 / T7 = #4 PETG Dark Purple
- Same tests as the [Windows dev.12 report](https://github.com/HappyPants9999/PIPSpool-Testing/blob/main/dev12-windows/report.md)

## Install

Installed and activated dev.12; the amber **DEVELOPMENT BUILD · PIPSPOOL 3.0.3-DEV.12** notice shows and the footer reads 3.0.3-dev.12. Connection OK, 7 active spools, gates show #3 on T0, #8 on T2 and #4 on T7. SliceSync opened before the first slice: *"Waiting for a supported slice."*

![Overview, dev.12 notice and gates](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-01-overview.png)
![SliceSync waiting for a slice](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-02-slicesync-waiting.png)

## Results

### Three-tool plate (slots 1, 3 and 8)

Opened [`indx-3-tools.3mf`](https://github.com/HappyPants9999/PIPSpool-Testing/tree/main/dev11-windows/project) and sliced. Orca totals: slot 1 **23.27 g**, slot 3 **11.61 g**, slot 8 **16.07 g** (same as on Windows). No slice-file permission prompt appeared right after slicing.

![3-tool plate sliced](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-03-three-tool-sliced.png)

Switched to the PipSpool tab: **no slice-file permission prompt** (unlike Windows), and SliceSync showed *"Unsupported or incomplete Orca slice evidence: empty or unsafe identity"*. Moving the wipe tower and reslicing gave the same result, still with no prompt.

In dev.12 that message comes from parsing an empty or invalid entry in `filament_ids`. The same parser runs both on the project snapshot taken at slice start (`orca_slice_context.py`) and on the G-code, so this may have failed before the G-code was ever read, which would explain the missing prompt.

![Empty or unsafe identity](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-04-unsafe-identity.png)

### Orca restart

Restarted Orca to see whether a restart brings up the slice-file prompt. Instead, at startup Orca showed the **full activation permission prompt for "PipSpool - Spoolman Sync"**, the stable 3.0.4 plugin, which was **not activated** in the Plugins dialog. After getting past the prompt, the Plugins dialog showed dev.12 active and stable inactive, but in an **error state**, and the PipSpool tab was a **blank page**. Restarted Orca again.

![Stable plugin asking for permissions while inactive](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-05-stable-permission-prompt.png)

After a second restart the state was the same: dev.12 **Activated**, stable 3.0.4 **Error** (not ticked), and the PipSpool tab **blank**.

![Plugins: dev.12 activated, stable in Error](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-06-plugins-stable-error.png)
![Blank PipSpool tab](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-07-blank-tab.png)

**Recovery:**

1. Unticked dev.12 and restarted Orca. A PipSpool tab was still present, though nothing should have been active.
2. In Plugins, the **stable 3.0.4 had activated itself**.
3. Unticked stable, re-ticked dev.12. Now dev.12 is Activated (Diagnostics: *"This plugin is active and ready to be used."*), stable inactive, and the PipSpool tab works again.

So the subscribed stable copy re-activated itself across restarts even though it had been left unticked, and while it was in Error it seemed to take over the shared "PipSpool" tab (blank page). **Likely cause:** earlier I had let Orca update the stable plugin to its latest version while it was disabled; the update seems to have re-enabled it. I think that's Orca's plugin/subscription behaviour, not PipSpool.

![dev.12 active again](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-08-dev12-diagnostics.png)

After the recovery, slicing the 3-tool plate brought up the slice-file prompt **immediately after slicing**. On Linux (Flatpak) the slice is under `/tmp/orcaslicer_1000/orcaslicer_model/<date>/<time>#…`, so the folder to grant there is `/tmp/orcaslicer_1000/orcaslicer_model/*`.

![Slice-file prompt after recovery](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-09-file-prompt-after-recovery.png)

> **The results above (the "empty or unsafe identity" refusal and the missing prompt) may not be valid:** the stable copy was very likely running at the same time and the two copies may have been interfering. Starting over from a clean state below.

## Clean retest

Removed dev.12, left the stable copy unticked and not updated, restarted, then reinstalled and activated dev.12. Amber dev.12 notice, Connection OK, gates as before, SliceSync *"Waiting for a supported slice."*

![Clean dev.12 install](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-10-clean-install.png)

### Three-tool plate (slots 1, 3 and 8)

Sliced the 3-tool plate: the slice-file prompt appeared **immediately after slicing** (`/tmp/orcaslicer_1000/orcaslicer_model/<date>/<time>#…`). Approved.

![Slice-file prompt on slice](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-11-clean-file-prompt.png)

SliceSync then asked: *"Allow PipSpool to read this plate's G-code in Orca, then slice the same plate again."* After reslicing: **works**, same as Windows.

| Spool | Required | Orca total | Remaining | Reserve | Stock | Present |
|---|---|---|---|---|---|---|
| Silver (#3) | 23.27 g | 23.27 g | 1000 g | 10 g | Enough stock | Unknown |
| TPU 95A Black (#8) | 11.61 g | 11.61 g | 478.13052577568305 g | 10 g | Enough stock | Unknown |
| PETG Dark Purple (#4) | 16.07 g | 16.07 g | 570.69 g | 10 g | Enough stock | Unknown |

Status line: *"Slice checked. Estimates include known purge; no loadout, inventory or printer write was made."* Apply recorded loadout disabled. Same unrounded TPU Remaining as on Windows. (Silver shows 23.27 g here vs 23.26 g on Windows.)

With a clean single install, **"empty or unsafe identity" did not come back**, so that earlier refusal was most likely the two PipSpool copies interfering.

![Reslice needed after approval](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-12-reslice-needed.png)
![3-tool estimate on Linux](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-13-three-tool-estimate.png)

### Same project, reduced to one object on slot 8: refused

In the same 3-tool project (not a new project), deleted the sphere and cylinder, changed the remaining cube from slot 1 to **slot 8** and resliced. Orca: slot 8 13.31 g, slot 1 0.00 g.

SliceSync: *"Unsupported or incomplete Orca slice evidence: **project and sliced nozzle assignments differ**"*, the dev.11 refusal, back again.

Exported G-code and saved project: [`dev12-linux/project/`](https://github.com/HappyPants9999/PIPSpool-Testing/tree/main/dev12-linux/project)

```
saved project  filament_map = 1,1,1,1,1,1,1,1
sliced G-code  filament_map = 1,1,3,1,1,1,1,8
filament used [g] = 0.00, 0.00, 0.00, 0.00, 0.00, 0.00, 0.00, 13.31
```

Only slot 8 is used, but the sliced `filament_map` still has **3 for slot 3**, a leftover from the earlier 3-tool slice in the same Orca session. dev.12 expects unused slots to keep the project value (1), so slot 3 fails. On Windows the single-object slot 8 test was in a **new project**, which has no leftover, and passed.

> Suggestion: for unused slots, accept either the project value **or** the slot's own index (Orca seems to keep a previously used slot's index for the rest of the session).

![Cube on slot 8 in the same project](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-14-slot8-same-project.png)
![Refused: nozzle assignments differ](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-linux/images/dev12l-15-slot8-refused.png)

_(in progress)_
