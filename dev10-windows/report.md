## PipSpool 3.0.3-dev.10: light-theme contrast check (Windows)

**Setup:** Windows 11 Home 26H2, OrcaSlicer 2.5.4 (Microsoft Store build 74449c73). Wheel SHA-256 matches the README (`C9327D24…0EABF2B7D497`). Other PipSpool copies turned off. PipSpool Classic selected.

### 1. Install

Installed locally and activated (*Activated "PipSpool"*), version **3.0.3.dev10**, with the stable PipSpool 2.2.18 subscription inactive.

![dev.10 installed](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-01-installed.png)

The PipSpool tab shows the amber **Development build · PipSpool 3.0.3-dev.10** banner.

![dev.10 banner](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-02-banner.png)

### 2. PipSpool Settings, light theme

**Fixed.** With Orca on the light theme (the dialog's title bar turns light), the Settings content now uses the same dark panel with light text as in the dark theme: *Spoolman connection, Server address, Language* and *Profile naming* headings, labels, help text and fields are all readable. In dev.6/dev.9 these were dark grey on the dark panel.

![Settings, light theme](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-05-settings-light.png)

### 3. Printer connections, light theme

**Fixed.** *Connection, Saved connection, Printer name, Connection type, Printer URL, Orca printer preset, Manual toolhead count, API key*, the help text and the first checkbox label are readable, and the input fields now match the dark panel instead of showing as white boxes.

![Printer connections, light theme](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-06-connections-light.png)

Further down, still on the light theme: the status text, the *Printer-reported state*, *Slice stock check*, *Recorded loadout* and *Recorded loadout preview* headings, all table headers (*Slot, Spool, Identity, Present, Loaded, Spool number*; *Spool, Needed, Available, Margin, Stock, Presence*; …), the *Replace occupied slots* checkbox label, the notes and the buttons are all readable.

![Printer connections, light theme, lower](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-07-connections-light-lower.png)
![Printer connections, light theme, bottom](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-08-connections-light-bottom.png)

(Side note: for this theme-only check I approved just the first printer prompt and didn't restart Orca for the rest, so the window shows *"OrcaSlicer did not grant access…"* and *"Refresh a saved connection to view its slots"*. That's expected here and not part of the check.)

### Result

**The light-theme contrast fix works.** Every heading, label, help text, field, checkbox and table header in PipSpool Settings and Printer connections is readable on Orca's light theme, and the dark theme still looks the same. PipSpool keeps its own dark styling inside the dialogs on both themes.

### 4. Dark theme, both dialogs

Both dialogs are fully readable in the dark theme: *Spoolman connection, Server address, Language, Profile naming* in Settings, and *Connection, Saved connection, Printer name, Connection type, Printer URL, Orca printer preset, Manual toolhead count, API key* and the checkbox labels in Printer connections.

![Settings, dark](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-03-settings-dark.png)
![Printer connections, dark](https://raw.githubusercontent.com/HappyPants9999/PIPSpool-Testing/main/dev10-windows/dev10-04-connections-dark.png)
