# PipSpool 3.0.5 (stable), Linux: reslicing an existing plate (issue #29)

## Setup

- Linux Mint, OrcaSlicer 2.5.4 (Flatpak), **Sovol SV08 - INDX** (8 tools)
- **PipSpool - Spoolman Sync 3.0.5** (Subscribed, Orca Cloud) the only active copy; dev builds removed; Slot Sync 0.5.0 inactive
- Loaded: slot 1 / T0 = #3 PLA Silver, slot 3 / T2 = #8 TPU 95A Black, slot 8 / T7 = #4 PETG Dark Purple
- One **new project** for the whole sequence; every step below is a reslice of the same plate, no New Project and no Orca restart in between

![Plugins: only 3.0.5 active](images/305l-01.png)

## Results: all pass

| Step | Plate | Orca (per used slot) | SliceSync |
|---|---|---|---|
| 1 | Cube on slot 3, cone on slot 8 | slot 3 **17.41 g**, slot 8 **9.04 g** | TPU 95A Black (#8) **17.41 g**, PETG Dark Purple (#4) **9.04 g** |
| 2 | Cube deleted, cone on slot 8 (slot 3 out of use) | slot 8 **5.05 g** | **only** PETG Dark Purple (#4) **5.05 g** |
| 3 | Cone switched to slot 3 | slot 3 **4.93 g** | **only** TPU 95A Black (#8) **4.93 g** |
| 4 | Cone switched to slot 1 | **4.83 g** total (line-type view) | _(SliceSync screenshot not captured)_ |

Every SliceSync result: Present **Unknown**, Stock *Enough stock*, Remaining compact (478.13 g / 570.69 g), **Apply recorded loadout disabled**, *"Physical tool routing could not be verified. Stock estimates only."*

**The dev.12 refusal ("project and sliced nozzle assignments differ") is fixed:** removing a slot from use and changing an object's filament on an already sliced plate now reslices cleanly, with only the used spool shown and grams matching Orca.

![Step 1: slots 3 and 8 sliced](images/305l-02.png)
![Step 1: SliceSync](images/305l-03.png)
![Step 2: cube deleted, cone on slot 8](images/305l-04.png)
![Step 2: Orca slice](images/305l-05.png)
![Step 2: SliceSync, slot 8 only](images/305l-06.png)
![Step 3: cone switched to slot 3](images/305l-07.png)
![Step 3: SliceSync, slot 3 only](images/305l-08.png)
![Step 4: cone on slot 1, Orca total 4.83 g](images/305l-09.png)
