# PipSpool 3.0.6 Slot Sync, Windows retest (issue #31)

**Result:** Slot Sync Preview and Apply work on Windows. I moved a spool from T2 to T5, and Slot Sync put the right preset on slot 6 without touching the other slots.

**One problem:** the emptied slot keeps its old preset, as designed, but SliceSync then refuses to check the moved spool until that slot is changed by hand.

## Setup

- Windows 11, OrcaSlicer 2.5.4, build 74449c73 (Microsoft Store), printer preset **Sovol SV08 - INDX** (8 tools), Klipper/Moonraker
- PipSpool - Spoolman Sync 3.0.6 (Subscribed)
- The printer's IP address was added to the plugin's permissions by hand before testing, so this run says nothing about the default number of permission prompts. I'll leave it out on Linux.

## Before the move

| Tool | Orca slot | Spool | Preview status |
|---|---|---|---|
| T0 | 1 | `#3` PLA Silver | Already selected |
| T2 | 3 | `#8` TPU 95A Black | Already selected |
| T7 | 8 | `#4` PETG Dark Purple | Already selected |

The other five slots were Generic PLA. Slot Sync suggested the right slot for each tool, and Apply stayed disabled because there was nothing to change.

These three slots already had the right presets, so Apply was tested through the move below, not by starting with wrong presets on T0, T2 and T7.

![Prepare before the move](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-01-baseline-prepare.png)
![Preview before the move](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-02-baseline-preview.png)

## Moving `#8` from T2 to T5: works

I moved the spool with Spooltag, which updated `lane_data` and the Spoolman location.

![Spooltag move](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-03-spooltag-move.png)

1. **Open Slot Sync:** it listed T5 → slot 6 → `#8`. T2 was no longer listed.
2. **Preview:** slot 6 was *Ready*, and slots 1 and 8 were *Already selected*. Nothing changed in Prepare.
3. **Apply:** slot 6 changed from Generic PLA to `#8`, with status *Applied*. Slots 1 and 8 were unchanged.
4. **Emptied tool:** slot 3 kept `#8`, as you described. The preset is now on both slot 3 and slot 6, and Slot Sync doesn't mention slot 3.

![Slot Sync opened after the move](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-04-slotsync-open-after-move.png)
![Preview: T5 ready](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-05-preview-t5-ready.png)
![Applied](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-06-applied.png)
![Prepare after Apply: #8 on slots 3 and 6](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-07-prepare-after-apply.png)

**Small display issue:** after Apply, the slot 6 row still shows *Generic PLA* under Current preset, and Preview is disabled.

## SliceSync after the move: refused

I sliced a cube on filament 6 (`#8`). SliceSync showed no rows, only:

> Unsupported or incomplete Orca slice evidence: ambiguous filament identities

Moving the cube and reslicing gave the same result.

![SliceSync refusal](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-08-slicesync-ambiguous.png)

**Cause:** the leftover `#8` on slot 3. I set slot 3 to Generic PLA, resliced the same cube, and SliceSync worked: **`#8`, 12.99 g required** (Orca: 12.99 g), 478.13 g remaining, Enough stock.

![Slot 3 set to Generic PLA](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-11-slot3-cleared.png)
![SliceSync works](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-12-slicesync-works.png)

The exported G-code from the refused slice uses only slot 6:

```
; filament: 6
; filament used [g] = 0.00, 0.00, 0.00, 0.00, 0.00, 12.99, 0.00, 0.00
```

Project and G-code: [`3.0.6-windows/project`](https://github.com/HappyPants9999/PIPSpool-Testing/tree/main/3.0.6-windows/project).

So a normal spool move followed by Slot Sync stops SliceSync from checking that spool. Either of these would fix it:

- Slot Sync offers to reset the emptied slot.
- SliceSync accepts a repeated preset when only one of the slots using it has any filament usage.

## Slot colour

Apply doesn't change the slot colour, which is the known plugin limit. Slot 6 stayed `#121D24` until I ran Orca's own filament sync, which set it to `#000000` and kept the `#8` preset. It didn't clear slot 3.

Orca warned that `B2 (TPU-95A)` may not be compatible and that a generic preset would be used, but it kept the PipSpool preset. That message comes from Orca, not PipSpool.

![Orca filament sync warning](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-09-orca-sync-warning.png)
![Prepare after Orca's filament sync](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.6-windows/images/306-10-prepare-after-orca-sync.png)

## Summary

| Check | Result |
|---|---|
| Tool to slot mapping (T0, T2, T5, T7) | **Works** |
| Preview leaves Prepare unchanged | **Works** |
| Apply after a spool move | **Works** |
| Empty tool keeps its preset | As designed |
| SliceSync after a move | **Refused** until the old slot is cleared by hand |
| SliceSync after clearing the old slot | **Works**, 12.99 g, matches Orca |
| Slot colour | Not changed by Apply; Orca's filament sync fixes it |

Linux results to follow.
