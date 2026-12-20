# PipSpool 3.0.3-dev.12, Windows retest (issue #29)

## Setup

- Windows 11, OrcaSlicer 2.5.4 (Microsoft Store build), printer preset **Sovol SV08 - INDX** (8 tools), Klipper/Moonraker on the printer
- Wheel `pipspool-3.0.3.dev12-py3-none-any.whl`, SHA-256 `ba6a84e6c558b1a0cc4450d0825f6dbda02b413b5229a61f89e6e81d296c201d` (matches)
- Stable PipSpool - Spoolman Sync 3.0.4 (Subscribed) disabled
- Loaded: slot 1 / T0 = #3 PLA Silver, slot 3 / T2 = #8 TPU 95A Black, slot 8 / T7 = #4 PETG Dark Purple

## Install

Installed 3.0.3.dev12 as a local plugin.

**Permissions:** to save four Orca restarts, I added the printer's base address (`http://<printer>`, no path) under HTTP network myself before PipSpool asked. A bare host covers every path and port, so that one entry should cover all four printer requests.

> Suggestion (repeat from earlier rounds): make PipSpool's first request to a newly added printer the **base address**, so the first prompt grants the host and the later `/server/info`, `/server/spoolman/status`, `/printer/objects/...` requests don't each need a restart.

![Installed, base-address permission added](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-01-installed-permissions.png)

**Activation prompt:** as expected, one prompt appears as soon as the plugin is activated. It asks for the PipSpool settings and calibration files under `%APPDATA%\OrcaSlicer\pipspool\`, network access to the Spoolman host, and thread creation.

> Suggestion: this first prompt is the natural place to also ask for the slice temp folder `%LOCALAPPDATA%\Temp\orcaslicer_model\*` (and the printer base address, if one is already configured). Then the first SliceSync slice isn't refused while waiting for a per-file approval.

![Activation permission prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-02-activation-prompt.png)

## Results

### Three-tool plate (slots 1, 3 and 8): works

Used the 3-tool test project from last night ([`indx-3-tools.3mf`](https://github.com/HappyPants9999/PIPSpool-Testing/tree/main/dev11-windows/project)): cube on slot 1 / #3, sphere on slot 3 / #8, cylinder on slot 8 / #4.

1. Opened the PipSpool tab, enabled/opened SliceSync, went back to Prepare and sliced.
2. Back on the PipSpool tab, Orca asked to read the single generated slice file (`…\orcaslicer_model\…\.gcode`). Approved. (The folder permission from dev.11 did not carry over to this install, and I hadn't re-added it.)
3. Back to Prepare, moved the wipe tower and resliced.
4. SliceSync now shows all three spools:

| Spool | Required | Orca total | Remaining | Reserve | Stock | Present |
|---|---|---|---|---|---|---|
| Silver (#3) | 23.26 g | 23.27 g | 1000 g | 10 g | Enough stock | Unknown |
| TPU 95A Black (#8) | 11.61 g | 11.61 g | 478.13052577568305 g | 10 g | Enough stock | Unknown |
| PETG Dark Purple (#4) | 16.07 g | 16.07 g | 570.69 g | 10 g | Enough stock | Unknown |

Notice: *"Physical tool routing could not be verified. Stock estimates only."* Present is Unknown for every spool and **Apply recorded loadout** stays disabled (no loadout preview).

- **The dev.11 refusal is fixed**: slots 3 (T2) and 8 (T7) are accepted, no *"project and sliced nozzle assignments differ"*.
- Grams match Orca's totals. Silver is 0.01 g lower (23.26 vs 23.27), presumably rounding.
- **Small display bug:** the TPU's Remaining isn't rounded: `478.13052577568305 g` (the gate tile shows 478.1 g).

![3-tool plate](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-03-three-tool-plate.png)
![Printer gates: #3 on T0, #8 on T2, #4 on T7](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-04-gates.png)
![SliceSync with all three spools](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-05-slicesync-3-tools.png)

### Single object on slot 8 (#4), new project: works

File → New Project, loaded an STL, set it to filament 8 (#4 PETG Dark Purple) and sliced.

- This time the slice-file permission prompt appeared **right after slicing**, not when I switched to the PipSpool tab as on the 3-tool plate.
- After approving, SliceSync showed *"Allow PipSpool to read this plate's G-code in Orca, then slice the same plate again."* A **reslice is still required** even though the prompt came up during the slice.
- After reslicing: **PETG Dark Purple (#4), 10.05 g required** (Orca: 10.05 g), 570.69 g remaining, 10 g reserve, Enough stock, Present Unknown. No refusal.

![Slice-file prompt right after slicing](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-06-slot8-file-prompt.png)
![Waiting for a reslice after approval](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-07-slot8-waiting.png)
![Slot 8 estimate](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-08-slot8-estimate.png)

### Same object with support on slot 1: works

Same STL on slot 8 (#4 PETG), supports enabled with **Support/raft base and interface on filament 1** (#3 PLA). This is a common real-world setup (PLA supports under PETG for easy removal), so slot 1 is used only for support and the prime tower, not for any model.

| Spool | SliceSync required | Orca total (model + support + tower) |
|---|---|---|
| Silver (#3) | 12.22 g | 12.22 g (0 + 5.73 + 6.50) |
| PETG Dark Purple (#4) | 17.26 g | 17.26 g (10.03 + 0 + 7.23) |

Both Enough stock, Present Unknown, no refusal. A slot that's used only for support is counted correctly, including its prime-tower share.

![Support set to filament 1](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-09-support-setup.png)
![Preview with support/tower usage](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-10-support-preview.png)
![SliceSync estimate with support](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-11-support-estimate.png)

### Same object, multi-material painted: not supported

Same object and support settings, with the base **painted with filament 3** (#8 TPU) on the slot 8 model. Orca slices it fine:

| Filament | Model | Support | Tower | Total |
|---|---|---|---|---|
| 1 (#3) | 0.00 g | 5.73 g | 9.48 g | 15.20 g |
| 3 (#8) | 1.90 g | 0.00 g | 3.36 g | 5.26 g |
| 8 (#4) | 9.37 g | 0.00 g | 7.63 g | 17.00 g |

Project and exported G-code: [`cpap-gantry-coupler.3mf`](https://github.com/HappyPants9999/PIPSpool-Testing/blob/main/dev12-windows/project/cpap-gantry-coupler.3mf) and [`cpap-gantry-coupler_PLA_0.2_2h45m.gcode`](https://github.com/HappyPants9999/PIPSpool-Testing/blob/main/dev12-windows/project/cpap-gantry-coupler_PLA_0.2_2h45m.gcode) (sliced `filament_map = 1,1,3,1,1,1,1,8`; [folder](https://github.com/HappyPants9999/PIPSpool-Testing/tree/main/dev12-windows/project)).

SliceSync shows: *"Slice context unavailable: painted model data is not exposed by this API"*, with no rows.

From the dev.12 code (`orca_slice_context.py`), SliceSync refuses any object for which Orca reports `is_mm_painted`, `is_fdm_support_painted`, `is_seam_painted` or `is_fuzzy_skin_painted`. Orca's plugin API only says *whether* an object is painted, not the paint data itself, so PipSpool can't fingerprint the project for its start-to-finish check.

> Question: painted models are common, and so are painted supports or seams, which have nothing to do with filament use but trigger the same refusal. The sliced G-code still has per-filament grams. Could SliceSync fall back to the G-code totals for painted models, marked as unverified, rather than showing nothing? Or at least allow seam/support/fuzzy-skin painting, which doesn't change which filaments are used?

![Painting the base with filament 3](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-12-painted-setup.png)
![Orca's per-filament totals for the painted slice](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-13-painted-preview.png)
![SliceSync: painted model data is not exposed](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev12-windows/images/dev12-14-painted-refused.png)

### Permission prompts: usability

Across this round the slice-file prompt appeared at **different times** (once when opening the PipSpool tab, once immediately after slicing), and each approval still needed a manual reslice before SliceSync showed anything. Together with the printer prompts (one per Orca restart without a base-address grant) and the folder grant being lost on reinstall, I think most users would find this confusing. Suggestions:

1. Request `%LOCALAPPDATA%\Temp\orcaslicer_model\*` in the activation prompt (or the first time SliceSync is enabled), so no per-file prompt is ever needed.
2. Request the printer **base address** first, so one approval covers all printer requests.
3. If a per-file prompt can't be avoided, re-read the G-code automatically after approval instead of asking for a reslice.

## Summary

| Case | dev.11 | dev.12 |
|---|---|---|
| Object on slot 1 (#3) | Works | Works (3-tool plate) |
| Object on slot 3 (#8, T2) | Refused: nozzle assignments differ | **Works**, 11.61 g |
| Object on slot 8 (#4, T7) | Refused | **Works**, 10.05 g alone / 16.07 g on the plate |
| 3-tool plate, slots 1/3/8 | Refused | **Works**, grams match Orca |
| Support-only slot (slot 1 support under slot 8) | n/a | **Works**, 12.22 g + 17.26 g, matches Orca |
| Multi-material painted model | n/a | Refused: *painted model data is not exposed by this API* |
| Present / loadout preview | n/a | Unknown / Apply disabled, as expected |
| Remaining display | n/a | TPU shows `478.13052577568305 g` (unrounded) |
| Slice-file permission | Needed per file; folder grant worked | Folder grant lost on reinstall; prompt timing varies; reslice needed after each approval |

