## PipSpool 3.0.3-dev.9 retest on Windows (SV08 INDX)

**Setup:** Windows 11 Home 26H2, OrcaSlicer 2.5.4 (Microsoft Store build 74449c73), Spoolman 0.27.1, SV08 INDX with 8 tools. Wheel SHA-256 matches the README (`7EBB8F39…4E970589`). Other PipSpool copies turned off. Loopback permission `('127.0.0.1', 0)` removed before testing.

**Spools on the printer:**

| Tool | Orca slot | Spool |
|---|---|---|
| T0 | 1 | #3 VOXELPLA PLA Silver |
| T4 | 5 | empty |
| T7 | 8 | #4 VOXELPLA PETG Dark Purple |

### 1. Install

Installed from **Plugins → Install local plugin**: *Installed "PipSpool"*, version **3.0.3.dev9**, not yet activated. The Permissions tab starts completely empty (no files, no HTTP hosts, **no network sockets**, threading off, no audit events), so this is a clean run without the earlier `127.0.0.1` grant.

![installed, no permissions](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-01-installed-no-permissions.png)
![no network socket grants](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-02-no-network-sockets.png)

Ticking PipSpool brought up the usual combined prompt (PipSpool's files, the Spoolman host, a background thread). Opening the PipSpool tab for the first time then asked again for the Windows-only **Python audit event "open"** (*"This operation does not expose a target the audit hook can display."*), as with dev.6.

![audit event "open" on first PipSpool tab](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-03-audit-open-prompt.png)

After that the tab loaded with the amber **Development build · PipSpool 3.0.3-dev.9** banner and asked for `http://10.10.2.235:7125/server/info`. (Printer was off at this point; see below.)

![dev.9 banner and the only printer prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-04-banner-server-info-prompt.png)

The saved **Spectacular Bastard** printer connection carried over from dev.6 to dev.9 (on Linux too), so no re-entry was needed.

**Still present in dev.9:** with Orca's light theme, the Printer connections labels (*Connection, Saved connection, Printer name, Connection type, Printer URL, Orca printer preset, toolhead count, API key*, checkbox texts) are dark on the dark panel and nearly unreadable.

![connection kept, labels still unreadable](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-05-connection-kept-labels-unreadable.png)

Switching Orca to its **dark theme**, the same window is fully readable, which confirms it's the light-theme text colours. Most people will likely use dark mode, but not everyone does, and the light theme is Orca's default on Windows.

![same window, dark theme](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-06-dark-theme-readable.png)

**Retest pending: the printer was powered off** (via Home Assistant) during the first attempt, so the *"Could not read the printer link"* result and the single printer prompt aren't valid and have been dropped. With the printer unreachable, PipSpool can't get past the first Moonraker read, so it never reaches the later addresses that would prompt.

One thing that does hold regardless of the printer: after **Save connection** the message *"Connection saved locally. Approve its network access before refreshing."* appears with no prompt to approve (same as dev.6). In the dev.9 code, `_request_network_permissions()` asks for the printer's whole origin through `orca.request_permissions(...)`, and `_request_optional_permissions()` ignores the *"called outside plugin discovery context"* error, so outside discovery that request does nothing.

![approve its network access, no prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-08-approve-no-prompt.png)

**Retest with the printer on:** removed all of PipSpool's permissions, then removed and reinstalled the dev.9 wheel. The saved *Spectacular Bastard* connection survived the reinstall (it's kept in PipSpool's settings folder, not the plugin), as on Linux.

With the printer on: the same **four printer prompts over four Orca restarts** as dev.6 (`/server/info`, `/server/spoolman/status`, `/printer/objects/list`, `/printer/objects/query?print_stats`), one per restart. No change in dev.9.

### 2. Slot Sync without a saved loopback permission

**Passes: no `('127.0.0.1', 0)` prompt and no plugin Error.** The first Slot Sync run (no network-socket permissions saved) asked only for `…/server/database/item?namespace=lane_data`, with PipSpool staying **Activated** throughout. After approving it, Slot Sync opened on the next run and listed **T0 → slot 1, #3** and **T7 → slot 8, #4**. dev.9's synchronous Slot Sync avoids the asyncio loop that needed the loopback socket in dev.6.

![lane_data prompt, PipSpool stays active](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-10-lane-data-prompt-active.png)
![Slot Sync open](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-11-slotsync-open.png)

Slots 1 and 8 already held the right presets from the dev.6 test, so **Preview loadout** shows both rows as **Already selected** and **Apply slot assignments** stays disabled (correctly, there's nothing to change).

![Already selected](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-12-already-selected.png)

T4 has no spool and isn't listed; slot 5 keeps its preset (Numakers P…), as the README expects.

**Suggestion (repeat from the Linux report):** an option to reset slots whose tool has no spool to a generic preset would help on a tool changer, where spools move between tools and stale profiles otherwise stay behind.

| Tool | Slot | Spool | Preview status | Preset in Prepare |
|---|---|---|---|---|
| T0 | 1 | #3 | Already selected | `(#3) PLA Silver - VOXELPLA - PipSpool` |
| T4 | 5 | empty | not listed | unchanged |
| T7 | 8 | #4 | Already selected | `(#4) PETG Dark Purple - VOXELPLA - PipSpool` |

### 3. SliceSync

**Extra test, two-object model** (the DEMON Dock hat cover: base on slot 1, separate lettering object on slot 8, unpainted), sliced with Printer connections open. Orca: slot 1 22.31 g, slot 8 0.20 g, 3 tool changes. SliceSync got **past the native-output check that refused in dev.6** and stopped at a new reason:

**"Unsupported or incomplete Orca slice evidence: unverified physical routing shape"**

![unverified physical routing shape](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-13-routing-shape-refusal.png)

In dev.9's `orca_slice_evidence._routing()`, this is raised when `len(physical_extruder_map) != len(nozzle_diameter)` or `len(filament_map) != filament count`. On the INDX profile, `nozzle_diameter` has 8 entries (one per tool), so this looks like a check written around single-nozzle or Bambu-style two-nozzle routing that doesn't match an 8-extruder Klipper tool changer. Since it's read from the printer/print config rather than the model, a single-filament slice will probably hit it too.

**Single unpainted model on slot 1** (`cpap-gantry-coupler.stl`, 9.62 g), fresh slice with Printer connections open: **same refusal**, *"unverified physical routing shape"*. So it comes from the printer/print configuration, not from using two filaments.

![single model, same routing refusal](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-14-single-model-routing-refusal.png)

**README setup, slots 2–7 on the same Generic PLA** (slot 1 #3, slot 8 #4), same single model on slot 1. After changing the presets the Slice stock check reset to *"Slice with PipSpool open to check stock."*; after a fresh slice it shows **the same routing refusal**, and **not** *"ambiguous selected filament identities"*. So dev.9's change for shared generic presets in unused slots works, and the routing check is now the only thing in the way.

![generic slots, before slicing](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-15-generic-slots-before-slice.png)
![generic slots, routing refusal](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-16-generic-slots-routing-refusal.png)

**Refresh keeps the reason:** fresh slice (routing refusal shown), then **Refresh printer state** without touching the model. The status line changes to *"Printer state refreshed…"* and the Slice stock check **still shows** *"Unsupported or incomplete Orca slice evidence: unverified physical routing shape"*. (Moving the model clears it, as expected, since that discards the slice.)

![refusal kept after refresh](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-17-refusal-kept-after-refresh.png)

### Summary

| | dev.6 (Windows) | dev.9 (Windows) |
|---|---|---|
| Printer permissions | 4 prompts over 4 restarts | same |
| Slot Sync first run, no loopback grant | plugin Error on `socket.bind` to `127.0.0.1:0` | **no prompt, stays active**, T0 → 1 (#3), T7 → 8 (#4) |
| Generic preset shared by unused slots | refused: ambiguous identities | **accepted** |
| Native-output check | refused: not verified native output | **passed** |
| SliceSync result | no stock rows | no stock rows: *"unverified physical routing shape"* (single and two-filament plates); reason kept after refresh |
| Light theme labels | unreadable | unreadable (dark theme fine) |

### Follow-up: routing values (requested on #29)

Same single-filament plate (coupler on slot 1, slots 2–7 Generic PLA, slot 8 #4). On the next slice, with no PipSpool window open, dev.9 asked to **read the slice's G-code** at `C:\Users\<me>\AppData\Local\Temp\orcaslicer_model\Fri_Dec_18\19_43…` (the temp folder from when this Orca session started the evening before). After approving and slicing again, the result is still *"unverified physical routing shape"*.

![slice file read prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-18-slice-file-read-prompt.png)
![still routing refusal after approving](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev9-windows/dev9-19-routing-after-read-permission.png)

Values from the exported G-code:

```
; filament: 1                                   (header)
; nozzle_diameter = 0.4,0.4,0.4,0.4,0.4,0.4,0.4,0.4
; physical_extruder_map = 0
; filament_map = 1,1,1,1,1,1,1,8
; filament_map_mode = Auto For Flush
```

Plate Settings has no filament grouping/mapping option for this printer (only bed type, skirt start, print sequence, spiral vase and the filament sequence options), so `Auto For Flush` is Orca's default here.
