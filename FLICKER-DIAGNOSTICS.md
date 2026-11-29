# Columns / Details pane flicker diagnostics

This fork currently contains the upstream Explorer Extras 1.0.22 source plus bounded geometry logging. It does **not** contain a behavioral flicker fix yet.

## Build the diagnostic mod

Run these commands from the repository root in PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\ExplorerExtras" | Out-Null
python .\explorer-extras\dev\build.py --debug "$env:LOCALAPPDATA/ExplorerExtras/geometry.log"
```

The generated source is:

`explorer-extras\explorer-extras.debug.wh.cpp`

The log will be written to:

`%LOCALAPPDATA%\ExplorerExtras\geometry.log`

Open Windhawk, create a new mod, replace its source with the complete contents of the generated `explorer-extras.debug.wh.cpp`, and compile it (Ctrl+B). The diagnostic mod has a separate ID, `explorer-extras-flicker-diagnostic`, so it can coexist with the catalog entry. Disable the regular Explorer Extras mod before testing, then enable the diagnostic one and turn on Columns and Details pane.

## What to capture

1. Open a File Explorer window.
2. Enable Columns.
3. Enable the Explorer Extras Details pane.
4. Reproduce the flicker for about 10 seconds.
5. Disable the diagnostic mod and attach `geometry.log` from the path above.

The added `[geometry]` entries are bounded to 200 events per source:
- `source=DetailsTick.Columns`: the Columns island was repositioned by the Details timer's call to `PaneSyncPanel()`.
- `source=Columns.OnTick`: the Columns island was repositioned by the regular Columns timer.
- `source=DetailsPane.Island`: the Details island was repositioned because Explorer's native Details host rectangle changed.

Each entry records the relevant HWND, UI thread ID and old/new rectangle. This should tell us whether the native Details host repeatedly changes size, whether the file-list rectangle oscillates, or whether the two islands are being repositioned independently.

## Important

- This is a diagnostic build, not a fix.
- Keep the regular mod disabled while the diagnostic mod is active; do not run both against the same Explorer window.
- The diagnostic log is capped to avoid unbounded log growth.
