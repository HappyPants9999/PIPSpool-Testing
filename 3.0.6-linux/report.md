# PipSpool 3.0.6 Slot Sync, Linux retest (issue #31)

**Result:** Slot Sync Preview and Apply work on Linux. Starting from Generic PLA on T0, T5 and T7, Apply put the right preset on each slot. After I moved a spool from T5 to T4, it updated slot 5 and left the other slots alone.

**Three things to know:**

- Without the printer's address added by hand, it took **6 permission prompts** to reach Slot Sync.
- SliceSync seems to refuse any slice whose preset is also on another slot, including Generic PLA.
- Slot Sync showed *Preset unavailable* for spools whose presets were already selected, because the presets had been named with a different name format.

## Setup

- Linux Mint, OrcaSlicer 2.5.4 (Flatpak), build 74449c73, printer preset **Sovol SV08 - INDX** (8 tools), Klipper/Moonraker
- PipSpool - Spoolman Sync 3.0.6 (Subscribed), updated from 3.0.5; the old Slot Sync 0.5.0 is inactive
- Loaded: T0 = `#3` PLA Silver, T5 = `#8` TPU 95A Black, T7 = `#4` PETG Dark Purple. In your steps `#8` was on T2; I moved it to T5 during the Windows test.

## Permission prompts

I didn't add the printer's address first. After the update, the file, HTTP and socket lists were all empty.

| # | When | Request |
|---|---|---|
| 1 | Activating 3.0.6 | PipSpool's own files, `http://<spoolman>`, create a thread |
| 2 | Opening the PipSpool tab | `http://<printer>:7125/server/info` |
| 3 | PipSpool tab | `http://<printer>:7125/server/spoolman/status` |
| 4 | PipSpool tab | `http://<printer>:7125/printer/objects/list` |
| 5 | PipSpool tab | `http://<printer>:7125/printer/objects/query?print_stats` |
| 6 | Opening Slot Sync | `http://<printer>:7125/server/database/item?namespace=lane_data` |

**Orca restarts:** 4 for permissions. It took three before the PipSpool tab loaded, and one more after approving `lane_data` before Slot Sync worked. Each printer URL had its own prompt. The restart after the profile rename below is not counted.

Five of the six are for the same printer. Orca's prompt says a URL with a path, query or port is covered only for that exact URL, so each new endpoint asks again. The Spoolman request uses just the host. Asking for `http://<printer>` the same way should cover all five.

![No saved permissions after the update](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-01-no-saved-permissions.png)
![Prompt 1: activation](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-02-prompt-activation.png)
![Prompt 2: server/info](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-03-prompt-server-info.png)
![Saved permissions before opening Slot Sync](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-04-saved-permissions.png)
![Prompt 6: lane_data](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-05-prompt-lane-data.png)

## Preset unavailable: name format mismatch

The first Preview showed *"Preset unavailable. Sync and restart if needed."* on all three rows, although slots 1 and 8 already had the `#3` and `#4` presets selected.

| | Name for `#3` |
|---|---|
| Preset in Orca | `(#3) PLA Silver - VOXELPLA - PipSpool` |
| Name this install uses | `(#3) VOXELPLA PLA Silver - PipSpool` |

The name format is a per-install setting, and I use a different one on Linux than on Windows. The presets here had the Windows format, most likely through Orca Cloud. PipSpool's sync preview showed 7 renamed, 0 created and 0 updated. After applying it and restarting Orca, Slot Sync found all three presets. The slots that had used the old names (1, 3 and 8) came up as Generic PLA; I didn't change them.

Slot Sync seems to look for the full preset name. Matching on the spool number, `(#3)`, would avoid this.

![Preset unavailable](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-06-preset-unavailable.png)
![Sync preview: 7 renames](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-07-sync-preview-renames.png)

## Wrong presets on the loaded slots: works

After the rename and restart, slots 1, 6 and 8 were all on Generic PLA, so all three loaded tools started with the wrong preset.

| Tool | Orca slot | Spool | Preview | After Apply |
|---|---|---|---|---|
| T0 | 1 | `#3` | Ready | `(#3) VOXELPLA PLA Silver - PipSpool` |
| T5 | 6 | `#8` | Ready | `(#8) JAYO TPU-95A TPU 95A Black - PipSpool` |
| T7 | 8 | `#4` | Ready | `(#4) VOXELPLA PETG Dark Purple - PipSpool` |

The five empty slots stayed on Generic PLA.

![Preview: all Ready](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-08-preview-ready.png)
![Applied](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-09-applied.png)
![Prepare after Apply](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-10-prepare-after-apply.png)

## Moving `#8` from T5 to T4: works

1. **Preview:** slot 5 was *Ready*, slots 1 and 8 *Already selected*. Prepare was unchanged, with slot 5 still on Generic PLA.
2. **Apply:** slot 5 changed to `#8`. Slots 1 and 8 were unchanged.
3. **Emptied tool:** slot 6 kept `#8`, as you described, so the preset is now on slots 5 and 6.

As on Windows, the applied row still shows *Generic PLA* under Current preset, and Preview is disabled until Slot Sync is reopened.

![Spooltag move](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-11-spooltag-move.png)
![Preview after the move, Prepare unchanged](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-12-preview-after-move.png)
![Applied: #8 on slots 5 and 6](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-13-applied-after-move.png)

## Slot colour

Apply doesn't change it. Slot 5's number stayed green (`#26A69A`) with the black `#8` preset selected. This is the known plugin limit.

## Opening the Windows project on Linux

I opened [`Cube.3mf`](../3.0.6-windows/project) from the Windows test. It loaded the filament slots saved on Windows, including `#8` on slots 3 and 6, although `#8` is now on T4. Slot 1 came up as `#4`, although the project file has `#3` there. Slot Sync opened but couldn't be used:

> Save or discard your filament edits in Prepare before using Slot Sync.

I hadn't edited any filament. My own Slot Sync fork triggered Orca's *Transfer or discard changes* window, which shows unsaved changes to *Generic PLA @System*: vendor VOXELPLA, default colour `#AABCCF`, 215 °C. Those are the values saved for `#3` in the project, under its Windows preset name. It looks like Orca couldn't match that preset here and loaded its values as edits to the generic parent.

So the block looks correct, but the message is confusing right after opening a project. It could mention that a project can cause this.

**After Discard:** my fork finished its sync. It selected the right presets on slots 1, 5 and 8, and set the empty slots 3 and 6 to Generic PLA. I then deactivated the fork, and PipSpool's Slot Sync opened normally, with all three tools *Already selected*. I haven't tested clearing the edits with PipSpool alone.

![Slot Sync blocked after opening the Windows project](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-14-windows-project-blocked.png)
![Orca: unsaved changes to Generic PLA @System](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-15-unsaved-filament-edits.png)
![My fork: slots 3 and 6 set to Generic PLA](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-16-fork-resets-empty-slots.png)
![PipSpool Slot Sync after Discard](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-17-slotsync-after-discard.png)

## SliceSync

Tested in the same project, after the slots were corrected: `#8` only on slot 5, and Generic PLA on slots 2, 3, 4, 6 and 7.

| Cube on | Preset | Same preset on other slots | SliceSync |
|---|---|---|---|
| Filament 6 (as saved in the project) | Generic PLA | Yes, four | **Refused:** *ambiguous filament identities* |
| Filament 5 | `#8` | No | **Works:** 12.99 g required (Orca: 12.99 g), 478.13 g remaining, Enough stock |

The repeated Generic PLA on unused slots didn't matter in the second slice. Together with the Windows result, this suggests SliceSync refuses when the preset **used by the slice** is also on another slot, even an unused one.

For the Generic PLA slice, a message such as "this filament isn't a PipSpool preset" would be clearer. I didn't repeat the Windows case, with `#8` left on the old slot, in SliceSync on Linux.

![Cube on filament 6, Generic PLA](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-18-sliced-slot6-generic.png)
![SliceSync refused](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-19-slicesync-refused-generic.png)
![Cube on filament 5, #8](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-20-sliced-slot5.png)
![SliceSync works](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-linux/images/306l-21-slicesync-works.png)

## Summary

| Check | Result |
|---|---|
| Permission prompts, nothing added by hand | 6, five of them for the same printer; 4 Orca restarts for permissions |
| Tool to slot mapping (T0, T4, T5, T7) | **Works** |
| Preview leaves Prepare unchanged | **Works** |
| Apply over wrong presets | **Works** |
| Apply after a spool move | **Works** |
| Empty tool keeps its preset | As designed |
| Presets named with another name format | **Not found** until synced and Orca restarted |
| Project saved with other preset names | **Blocked** by unsaved filament edits; opens after they are discarded |
| Slot colour | Not changed by Apply |
| SliceSync, preset on one slot only | **Works**, 12.99 g, matches Orca |
| SliceSync, used preset repeated on other slots | **Refused** (tested with Generic PLA) |
