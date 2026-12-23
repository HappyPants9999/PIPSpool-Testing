# PipSpool 3.0.7, Linux: SliceSync after a spool move (issue #32)

**Result: fixed.** After a spool move, with the same preset still on the old slot, SliceSync now shows the stock estimate for the slot the slice uses. In 3.0.6 on Windows, the same situation was refused with "ambiguous filament identities".

## Setup

- Linux Mint, OrcaSlicer 2.5.4 (Flatpak), build 74449c73, printer preset **Sovol SV08 - INDX** (8 tools), Klipper/Moonraker
- PipSpool - Spoolman Sync 3.0.7 (Subscribed); my old Slot Sync 0.5.0 is inactive
- Loaded before the move: T0 = `#3` PLA Silver, T4 = `#8` TPU 95A Black, T7 = `#4` PETG Dark Purple
- `#8` was already on T4, so I moved it from **T4 to T1** instead of T2 to T5
- I added the printer's base address to the plugin's permissions by hand before activating it (see Permissions)

![PipSpool 3.0.7 and saved permissions](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.7-linux/images/307l-01-permissions.png)

## Steps

1. **Move:** `#8` from T4 to T1 with Spooltag.
2. **Preview:** T1 → slot 2 → `#8` was *Ready*. Slots 1 and 8 were *Already selected*.
3. **Apply:** slot 2 changed from Generic PLA to `#8`. Slot 5 kept `#8`, so the preset was on slots 2 and 5.
4. **Slice:** I sliced a cube once to get the slice file permission prompt, then changed it to filament 2 and resliced. Only filament 2 was used, and I left slot 5 as it was.
5. **SliceSync:** `#8`, **12.99 g required** (Orca: 12.99 g), 478.13 g remaining, Enough stock, Present Unknown.

![Spooltag move](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.7-linux/images/307l-02-spooltag-move.png)
![Preview](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.7-linux/images/307l-03-preview.png)
![Applied](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.7-linux/images/307l-04-applied.png)
![Prepare: #8 on slots 2 and 5](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.7-linux/images/307l-05-prepare-after-apply.png)
![Cube sliced on filament 2](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.7-linux/images/307l-06-sliced-slot2.png)
![SliceSync estimate](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/3.0.7-linux/images/307l-07-slicesync-works.png)

## Current preset after Apply: fixed

The applied row now shows `(#8) JAYO TPU-95A TPU 95A Black - PipSpool` under Current preset. In 3.0.6 it still showed Generic PLA.

## Permissions

With the printer's base address added by hand, there were no prompts for the printer at all. The only prompt was for reading the slice file, because I hadn't added the slice folder to the file permissions.

On 3.0.6, without the base address, PipSpool asked for five printer URLs separately ([3.0.6 Linux report](../3.0.6-linux/report.md)). If PipSpool asked for the base address itself, one approval would cover them all.

## Summary

| Check | 3.0.6 | 3.0.7 (Linux) |
|---|---|---|
| SliceSync after a move, old slot unchanged | Refused (Windows) | **Works**, 12.99 g, matches Orca |
| Current preset after Apply | Showed the old preset | **Shows the applied preset** |
| Slot Sync Preview and Apply after a move | Works | **Works** |
| Printer prompts with the base address added by hand | Not tested on Linux | **None** |
| Empty tool keeps its preset | As designed | As designed |

Not retested: Windows, and slicing with a Generic PLA preset that is also on other slots.
