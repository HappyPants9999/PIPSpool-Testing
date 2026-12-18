## PipSpool 3.0.3-dev.6 retest on Windows (same INDX, dual-boot laptop)

Same tests as the Linux report, run from the Windows side of my dual-boot laptop, mainly to see whether the SliceSync file-path refusal is specific to the Flatpak build of Orca on Linux.

**Setup:** Windows 11 Home 26H2 (build 26300.10251), OrcaSlicer 2.5.4 (build 74449c73, **Microsoft Store** package `OrcaSlicer.OrcaSlicer_2.5.4.0_x64__3qd7h69xpne0g`, bundled Python), Spoolman 0.27.1, SV08 INDX with 8 tools (Klipper/Kalico + Moonraker v0.11.0). Wheel SHA-256 matches the README (`4151E8F1…C61D1`). Other PipSpool copies turned off.

**Spools on the printer:**

| Tool | Orca slot | Spool |
|---|---|---|
| T0 | 1 | #3 VOXELPLA PLA Silver |
| T4 | 5 | empty |
| T7 | 8 | #4 VOXELPLA PETG Dark Purple |

### 1. Install and permissions

![Orca 2.5.4 on Windows](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-01-orca-about.png)

Installing from **Plugins → Install local plugin** brought up two prompts in a row:

1. A Windows-only one: *Plugin "PipSpool" is requesting permission for the Python audit event "open". This operation does not expose a target the audit hook can display.* Linux never asked this.
2. The same combined prompt as on Linux: PipSpool's own files under `C:\Users\<me>\AppData\Roaming\OrcaSlicer\pipspool\`, the Spoolman host `http://10.10.2.176`, and a background thread.

![Python audit event "open" prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-02-audit-open-prompt.png)
![install permissions](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-03-install-permissions.png)

On the second Orca start the PipSpool tab opened clean, with the dev.6 banner and the gates read from Spoolman (#3 on gate 0 and #4 on gate 7 of the INDX), and **no printer prompts**.

![PipSpool tab, second start](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-04-pipspool-tab-clean.png)

**This Orca had no saved printer connection yet** (Printer connections opened on *New connection*), so no printer addresses had been requested at that point. PipSpool did pre-fill the printer URL and the **Sovol SV08 - INDX** preset.

**Display bug on Windows with Orca's default (light) theme:** in the Printer connections window, the field labels (*Saved connection, Printer name, Connection type, Printer URL, Orca printer preset, Manual toolhead count, API key*), the section heading *Connection*, and the checkbox labels are dark text on the dark-blue panel, so they're nearly invisible. The inputs themselves are white. Looks like the page's dark-theme text colours are kept while the panel and input colours follow the light theme.

![Printer connections labels unreadable on the light theme](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-05-printer-connections-unreadable-labels.png)

### 2. Printer connections

Each Orca install keeps its own PipSpool printer connections, so the INDX had to be added again on Windows: Spectacular Bastard, Klipper / Moonraker, `http://10.10.2.235:7125`, preset **Sovol SV08 - INDX**, 8 toolheads, all three boxes ticked, margin 10 g.

After **Save connection** the window says *"Connection saved locally. Approve its network access before refreshing."*, but **no permission prompt appeared**, so there was nothing to approve.

![saved, approve access, but no prompt](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-06-saved-approve-access.png)

Clicking **Refresh printer state** did nothing visible: no prompt, no new message.

(For context: this Windows Orca had an older PipSpool installed before, so its Spoolman settings were already there. That's why the gates showed the INDX spools before the printer connection existed; the gates come from Spoolman locations, not from Moonraker.)

After that, **the same pattern as Linux**: one printer address per Orca restart, four restarts in total, for `/server/info`, `/server/spoolman/status`, `/printer/objects/list` and `/printer/objects/query?print_stats`.

![the four printer permissions on Windows](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-07-four-printer-permissions.png)

### 3. Slot Sync

**First run on Windows: PipSpool goes into Error and is deactivated**, which dev.6 was meant to prevent. Running Slot Sync (▷ in the Plugins window) brought up a prompt for raw network access to **`('127.0.0.1', 0)`**, and the Plugins window shows *"PermissionError: Plugin attempted audited operation "socket.bind" without permission; audit permission required. At C:\Program Files\WindowsA…"* (cut off). PipSpool's status changed to **Error** and its box was unticked.

![socket.bind prompt for ('127.0.0.1', 0)](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-08-slotsync-socket-bind-prompt.png)
![PipSpool in Error after Slot Sync](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-09-slotsync-plugin-error.png)

The Diagnostics tab gives the full stack, which confirms it:

```
PermissionError: Plugin attempted audited operation "socket.bind" without permission: audit permission required
At:
  …\python\Lib\socket.py(632): _fallback_socketpair
  …\python\Lib\asyncio\proactor_events.py(787): _make_self_pipe
  …\python\Lib\asyncio\proactor_events.py(640): __init__
  …\python\Lib\asyncio\windows_events.py(316): __init__
  …\python\Lib\asyncio\events.py(720): new_event_loop
  …\python\Lib\asyncio\events.py(823): new_event_loop
```

(`…` = `C:\Program Files\WindowsApps\OrcaSlicer.OrcaSlicer_2.5.4.0_x64__3qd7h69xpne0g`)

![socket.bind traceback](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-10-socket-bind-traceback.png)

So it fails while **creating the event loop** for the async Slot Sync script, before any PipSpool code runs: Windows' `ProactorEventLoop` builds its self-pipe with `socket.socketpair()`, which Windows implements as `_fallback_socketpair` (a `bind` to `127.0.0.1:0`). Earlier reasoning, for reference: Slot Sync (`run_slot_sync`) is an `async` script that uses `asyncio.get_running_loop()` and `asyncio.Queue()`. On Windows, Python's asyncio event loops create their internal wake-up channel with `socket.socketpair()`, which on Windows is emulated by **binding a socket to `127.0.0.1:0`**. On Linux `socketpair()` is a native call with no `bind`, which would explain why Linux never asked for this. The `PermissionError` from Orca's audit hook seems to escape dev.6's new error handling, so it still takes the whole plugin down.

**After approving `('127.0.0.1', 0)`** and re-ticking PipSpool, the next Slot Sync run got past the event loop and asked for `…/server/database/item?namespace=lane_data`, with PipSpool **staying Activated** this time (*"This plugin is active and ready to be used."*). After that approval, Slot Sync opened and listed **T0 → slot 1, #3** and **T7 → slot 8, #4**, as on Linux.

![lane_data prompt, plugin stays active](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-11-lane-data-prompt.png)

**Forgetting to sync profiles first:** this Orca didn't have the #3/#4 PipSpool presets yet. **Preview loadout** handles it cleanly: both rows show *"Preset unavailable. Sync and restart if needed."* and **Apply slot assignments** stays disabled. Nothing gets changed.

![Preset unavailable](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-12-preset-unavailable.png)

| Tool | Slot | Spool | Preview status | Preset in Prepare after Apply |
|---|---|---|---|---|
| T0 | 1 | #3 | Ready: Generic PLA @Sovol SV08 → `(#3) PLA Silver - VOXELPLA - PipSpool` | **Applied** ✅ |
| T7 | 8 | #4 | Ready: Generic PLA @Sovol SV08 → `(#4) PETG Dark Purple - VOXELPLA - PipSpool` | **Applied** ✅ |

After **Synchronize now** (and an Orca restart), both rows show **Ready**, and **Apply slot assignments** sets slot 1 = #3 and slot 8 = #4 in Prepare. **Slot Sync works on Windows too**, once the `127.0.0.1` permission is approved.

![preview Ready](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-13-slotsync-preview-ready.png)
![Applied](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-14-slotsync-applied.png)

Side note (confirmed below): the profile names differ between the two installs. Windows creates `(#3) PLA Silver - VOXELPLA - PipSpool` (name, then vendor), Linux has `(#3) VOXELPLA PLA Silver - PipSpool` (vendor, then name). Probably each install's own naming setting (this Windows Orca had an older PipSpool before), but worth knowing since both point at the same Spoolman spools. Slot Sync matched both correctly.

**Confirmed cause:** the name format is a per-install PipSpool setting. I'd changed it on Linux; this Windows Orca still has the default `{spool_id} {material} {name} - {vendor}`. With both installs syncing against the same Spoolman (and Orca Cloud), each machine now creates its own differently-named profile for the same spool.

![PipSpool Settings, name format](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-15-settings-naming.png)

**Suggestion:** share PipSpool's settings, or at least the name format, between installs. Since every install already talks to the same Spoolman, Spoolman itself could be a natural place to keep them (PipSpool already stores data there). Failing that, when a new install finds existing ` - PipSpool` profiles for the same spool IDs (locally or in the user's Orca Cloud presets), it could offer to adopt their naming instead of creating a second, differently named profile.

The same light-theme readability problem shows in **PipSpool Settings** on Windows: section titles and field labels (*Language, Profile naming, Name format, Minimum spool ID digits*) are dark grey on the dark panels.

### 4. SliceSync

Printer connections window left open, small unpainted single-filament model on slot 1, slots 2–7 still **Generic PLA**: the Slice stock check shows **"Slice context unavailable: ambiguous selected filament identities"**, the same as Linux.

![ambiguous identities on Windows](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-16-ambiguous-identities.png)

**With a different preset in every slot** (1 #3, 2 Support For…, 3 FilAr PLA Am…, 4 AliZ PLA, 5 Numakers P…, 6 #5 ABS Basic, 7 #6 PLA Basic, 8 #4), same small `tool.stl` on slot 1, sliced with Printer connections open: the identity check passes, but SliceSync refuses with a **third** reason: **"This slice could not be verified from start to finish; slice again with PipSpool open"**. The same text shows in the PipSpool tab's SliceSync section, and it's kept after the automatic refresh.

![unique presets](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-17-unique-presets.png)
![could not be verified from start to finish](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-18-not-verified-start-to-finish.png)
![same refusal in the SliceSync tab](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-19-slicesync-tab-same-refusal.png)

So on Windows it fails **before** the native-path check that refused on Linux, which means this run can't say whether that check passes outside Flatpak.

A guess from the dev.6 code: `verify_context()` only records the start context if `"exported" not in job`. This test model is tiny (1.78 g, 4 min print), so the slice and G-code export may finish before the page answers the `start` verification request; the start context is then never stored, and the finish step refuses with exactly this message. (On Linux I sliced the much larger bed frame, which got past this step.) A retest would check that.

**Retest:** moved the same small model slightly and sliced again. This time the start-to-finish check passed and SliceSync stopped at the **same refusal as on Linux: "The slice file is not this model's verified native output"**. So the first refusal was intermittent (consistent with the timing guess), and **the native-path refusal isn't Flatpak-specific**: it also happens with the Microsoft Store build on Windows (`C:\Program Files\WindowsApps\OrcaSlicer.OrcaSlicer_2.5.4.0_x64__…`).

![not this model's verified native output, Windows](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev6-windows/win-20-not-verified-native-output.png)

On Linux the real slice output matched the expected layout (`…/orcaslicer_model/<date>/<time>#<pid>#<model id>/Metadata/.<pid>.<n>.gcode`), so the mismatch is probably in the values compared (`os.getpid()`, `model.id()`) or in the path Orca passes with `GCodeExportFinished`, rather than in where the file lives.

### Linux (Flatpak) vs Windows

| | Linux Mint, Orca Flatpak | Windows |
|---|---|---|
| Restarts for printer permissions | 4 | 4 (and *"Approve its network access"* appeared with no prompt after saving the connection) |
| Slot Sync T0/T7 | passes | passes after approving `('127.0.0.1', 0)`; first run took the plugin into Error |
| Repeated presets in slots | refused ("ambiguous selected filament identities") | same refusal |
| Unique presets, unpainted model | refused ("not this model's verified native output") | **same refusal** (first try: "could not be verified from start to finish", intermittent) |
