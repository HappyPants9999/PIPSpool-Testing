# PipSpool 3.0.3-dev.13, Linux (issue #29): weight display check

## Setup

- Linux Mint, OrcaSlicer 2.5.4 (Flatpak), **Sovol SV08 - INDX** (8 tools)
- Wheel `pipspool-3.0.3.dev13-py3-none-any.whl`, SHA-256 `94b3c1db0e5442974c4db3cb8df14d205bbd7aef53f0e964271caadb418c7298` (matches)
- dev.12 removed, stable copy unticked; amber **DEVELOPMENT BUILD · PIPSPOOL 3.0.3-DEV.13** notice, footer 3.0.3-dev.13
- Compared with dev.12, only `workspace_ui.py` and the version changed (the routing check is identical)

![dev.13 notice](images/dev13l-01-dev13-notice.png)
![SliceSync waiting](images/dev13l-02-slicesync-waiting.png)

## Result: 3-tool plate (slots 1 / 3 / 8), fresh: works

| Spool | Required | Orca total | Remaining | Reserve | Stock | Present |
|---|---|---|---|---|---|---|
| Silver (#3) | 23.27 g | 23.27 g | 1000 g | 10 g | Enough stock | Unknown |
| TPU 95A Black (#8) | 11.61 g | 11.61 g | **478.13 g** | 10 g | Enough stock | Unknown |
| PETG Dark Purple (#4) | 16.07 g | 16.07 g | 570.69 g | 10 g | Enough stock | Unknown |

- **Fixed:** TPU Remaining now shows **478.13 g** (dev.12: `478.13052577568305 g`).
- Estimates still match Orca's totals; Present Unknown; *"Slice checked. Estimates include known purge; no loadout, inventory or printer write was made."*

![3-tool plate sliced](images/dev13l-03-three-tool-sliced.png)
![SliceSync estimate with rounded Remaining](images/dev13l-04-three-tool-estimate.png)

Not retested here: the "change filament on an already sliced plate" refusal from the [dev.12 Linux report](../dev12-linux/report.md). The routing check is unchanged in dev.13, so it's expected to still apply.
