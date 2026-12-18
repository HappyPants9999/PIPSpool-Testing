## PipSpool 3.0.3-dev.6 retest on the SV08 INDX

**Setup:** OrcaSlicer 2.5.4 (Flatpak, Linux Mint), Spoolman 0.27.1, SV08 INDX with 8 tools (Klipper/Kalico + Moonraker v0.11.0). Wheel SHA-256 matches the README (`4151e8f1…c61d1`). Stable PipSpool and my own Slot Sync plugin are turned off. Tested remotely: the printer can't print yet, but spools can be assigned and plates sliced.

**Spools on the printer (Spooltag → Moonraker `lane_data` and Spoolman location):**

| Tool | Orca slot | Spool |
|---|---|---|
| T0 | 1 | #3 VOXELPLA PLA Silver |
| T4 | 5 | empty (#8 JAYO TPU-95A Black moved to Transit on 12-17 19:57) |
| T7 | 8 | #4 VOXELPLA PETG Dark Purple |

![Spooltag tools](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-03-spooltag-tools.png)
![Spooltag history](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-04-spooltag-history.png)

### 1. Install

Installed from **Plugins → Install local plugin**; Orca shows *Installed Version 3.0.3.dev6*. On activation, one permission prompt listed PipSpool's own files, the Spoolman host (`http://10.10.2.176`) and a background thread. The printer wasn't in this first prompt.

![install permissions](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-01-install-permissions.png)

Opening the PipSpool tab the first time: the amber **Development build · PipSpool 3.0.3-dev.6** banner shows, and Orca asks for `http://10.10.2.235:7125/server/info` while the page already shows *"OrcaSlicer did not grant access for this network operation…"* underneath, the same one-address-at-a-time pattern as dev.3 and 3.0.2.

![banner and first printer prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-02-banner-first-printer-prompt.png)

After restarting Orca, the second visit to the PipSpool tab asked for `http://10.10.2.235:7125/server/spoolman/status`, again with the "did not grant access" message already showing. So dev.6 still needs one Orca restart per printer address.

![second printer prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-05-second-prompt.png)

Third restart: `http://10.10.2.235:7125/printer/objects/list`.

![third printer prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-06-third-prompt.png)

Fourth restart: `http://10.10.2.235:7125/printer/objects/query?print_stats`. Same four addresses in the same order as dev.3 and 3.0.2.

![fourth printer prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-07-fourth-prompt.png)

Fifth restart: no prompt. Getting the Overview page working took **four Orca restarts**, one per printer address.

### 2. Printer connections

Saved connection *Spectacular Bastard*: Klipper / Moonraker at `http://10.10.2.235:7125`, Orca preset **Sovol SV08 - INDX**, 8 toolheads, *uses PipSpool's Spoolman server* ticked, *Refresh while PipSpool is open* and *Check stock after slicing (experimental)* on, stock margin 10 g. Status: *"Printer state refreshed."*

![printer connections](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-08-printer-connections.png)

### 3. Slot Sync

Starting slots in Prepare: slots 1 and 8 set to **Generic PLA**; slot 5 left on **`(#8) JAYO TPU-95A TPU 95A Black - PipSpool`** although T4 is now empty (a leftover profile); all other slots Generic PLA.

![Prepare before Slot Sync](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-09-prepare-before.png)

**First run:** Slot Sync now reaches the printer. Orca asked for `http://10.10.2.235:7125/server/database/item?namespace=lane_data` (the dev.3 build never got this far), and the Plugins window shows *"OrcaSlicer did not grant access for this network operation…"* while **PipSpool stays Activated**, as the README says. 

![Slot Sync lane_data prompt, plugin still active](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-10-slotsync-lane-data-prompt.png)

**Second run** (after Yes, no Orca restart needed): the Slot Sync window opens for *Spectacular Bastard*, with the dev.6 banner. It lists **T0 → slot 1, spool #3** and **T7 → slot 8, spool #4**. **T4 isn't listed at all**, since it has no spool in `lane_data`.

![Slot Sync opened](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-11-slotsync-open.png)

| Tool | Slot | Spool | Preview status | Preset in Prepare after Apply |
|---|---|---|---|---|
| T0 | 1 | #3 | Ready: Generic PLA @Sovol SV08 → `(#3) VOXELPLA PLA Silver - PipSpool` | **Applied:** `(#3) VOXELPLA PLA Silver - PipSpool` ✅ |
| T4 | 5 | none | not listed | unchanged: still `(#8) JAYO TPU-95A TPU 95A Black - PipSpool` |
| T7 | 8 | #4 | Ready: Generic PLA @Sovol SV08 → `(#4) VOXELPLA PETG Dark Purple - PipSpool` | **Applied:** `(#4) VOXELPLA PETG Dark Purple - PipSpool` ✅ |

![Preview loadout](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-12-slotsync-preview.png)

After **Apply slot assignments**, both rows show **Applied**, and Prepare shows slot 1 = #3 and slot 8 = #4. **T0 and T7 work end to end.**

![Applied, with Prepare behind it](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-13-slotsync-applied.png)

Two observations:

- **Empty tools are skipped silently.** T4 has no spool, so it isn't listed, and slot 5 keeps the leftover `(#8) JAYO TPU-95A` profile with nothing to say it's stale. My standalone plugin resets slots whose tool has no spool to a generic profile; an option for that, or at least a row saying *"T4: no spool, slot 5 still has (#8)…"*, would help on a tool changer where spools move around.
- The *"OrcaSlicer did not grant access…"* line from the first (refused) run stays at the bottom of the Plugins window after Slot Sync succeeds.

### 4. SliceSync

Printer connections window left open, *Check stock after slicing (experimental)* on.

**Before slicing**, after **Refresh printer state**: *Slice stock check* says *"Slice with PipSpool open to check stock."* with no rows. *Printer-reported state* lists a single slot, `tracker`, *"Spool identity unknown"*, Present/Loaded *Unknown*. Like Live Link last night, it doesn't pick up the T0/T7 spools from Moonraker `lane_data` that Slot Sync just used.

![Printer connections before slicing](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-14-printer-connections-before-slice.png)

**While slicing** (unpainted model, all on slot 1), the status line under *Connection* shows **"Slice context unavailable: ambiguous selected filament identities"**. When the automatic refresh runs, that line changes to *"Printer state refreshed…"*, but the refusal **stays in the Slice stock check section**, so it's preserved as intended.

![ambiguous selected filament identities](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-15-ambiguous-identities.png)
![refusal kept in Slice stock check after refresh](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-16-refusal-kept-in-stock-check.png)

From the dev.6 code (`orca_slice_context.py`), this refusal is raised when the selected filament preset names aren't unique (`len(set(names)) != len(names)`). In this project five of the eight slots (2, 3, 4, 6, 7) hold the same **Generic PLA @Sovol SV08** preset, which is the normal state for unused tools on a tool changer, and what my Slot Sync plugin resets them to. So SliceSync refuses every slice on this printer unless every slot has a different preset, even though slots 2–4 and 6–7 aren't used by the plate.

The same function also refuses any model with painted multi-material regions (*"painted model data is not exposed by this API"*), which is how last night's three-tool test plate was made.

**Second try, every slot a different preset** (slot 1 #3, 2 3D-Fuel Standard…, 3 Generic PLA, 4 EverLoop rPLA…, 5 #8, 6 Elas PLA Basic, 7 Elegoo PLA Gala…, 8 #4), same unpainted model on slot 1. Before slicing, the Slice stock check still showed the previous *ambiguous* refusal:

![unique presets, previous refusal still shown](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-17-unique-presets-stale-refusal.png)

After slicing, the identity check passes and SliceSync gets further, but refuses with a new reason: **"The slice file is not this model's verified native output"**. It also stays in the Slice stock check section after the automatic refresh.

![not this model's verified native output](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-18-not-verified-native-output.png)

In dev.6, `_native_slice_path()` raises this when the G-code path Orca reports doesn't match the exact default layout it expects (`…/orcaslicer_model/…/<…#pid#model id>/Metadata/.<pid>.<n>.gcode`).

The only slice output on disk right after slicing (Orca is the **Flatpak** build, so the sandbox's `/tmp` lives under `/run/user/1000/.flatpak/com.orcaslicer.OrcaSlicer/tmp` on the host):

```
/run/user/1000/.flatpak/com.orcaslicer.OrcaSlicer/tmp/orcaslicer_1000/orcaslicer_model/Fri_Dec_18/07_22_31#2#32/Metadata/.2.0.gcode
```

Inside the sandbox that's `/tmp/orcaslicer_1000/orcaslicer_model/Fri_Dec_18/07_22_31#2#32/Metadata/.2.0.gcode`. The layout itself matches the check (`Metadata` parent, four levels up is `orcaslicer_model`, `.gcode`). Running the dev.6 check on this path passes only if **PID = 2** and **model id = 32**:

| pid | model id | passes |
|---|---|---|
| 2 | 32 | yes |
| 2 | 33 | no |
| 12345 | 32 | no |

Two things that may differ under Flatpak or in this session:

- **PID:** Flatpak runs Orca in its own PID namespace, so Orca is PID 2 inside the sandbox. `os.getpid()` in the plugin should also be 2, since it runs inside Orca, but it's worth confirming.
- **Model id:** the folder `07_22_31#2#32` was created when Orca started at 07:22:31 and keeps that id for the session. If `model.id()` at slice time isn't 32 (for example after clearing the plate or loading objects), the check fails even though this is the right file.

Logging the path and the expected pid/model id when this refusal happens would show which one it is.

**Retest after a fresh Orca start**, loading the model and slicing immediately with nothing cleared or added: **same refusal**, *"The slice file is not this model's verified native output"*. So it isn't caused by editing the plate during the session. The slice output after this restart:

```
/run/user/1000/.flatpak/com.orcaslicer.OrcaSlicer/tmp/orcaslicer_1000/orcaslicer_model/Fri_Dec_18/08_03_08#2#32/Metadata/.2.0.gcode
```

The folder gets the same `#2#32` on every start (only the time changes), so for the check to fail, the plugin's own PID, `model.id()`, or the path Orca hands it in `GCodeExportFinished` must differ from these.

![fresh restart, same refusal](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6/dev6-19-fresh-restart-same-refusal.png)

### Notes

_(anything else)_
