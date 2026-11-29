# Columns / Details pane flicker diagnostics

This fork contains the Explorer Extras 1.0.22 source, bounded geometry logging, and an initial behavioral change for the Columns/Details interaction. The Details timer no longer repositions the Columns island on every tick; the regular Columns timer in `09-input.cpp` is now the sole owner of recurring Columns geometry updates. `PaneLeave()` retains its one-shot final synchronization.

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
- `source=Columns.OnTick`: the Columns island was repositioned by the regular Columns timer. This is now the only recurring Columns geometry update.
- `source=DetailsPane.Island`: the Details island was repositioned because Explorer's native Details host rectangle changed.

Each entry records the relevant HWND, UI thread ID and old/new rectangle. This should tell us whether the native Details host repeatedly changes size or whether the file-list rectangle oscillates. The old `DetailsTick.Columns` source should no longer appear.

## Important

- The initial change is a testable fix attempt, not a confirmed resolution. It removes the redundant periodic geometry update; verify whether the flicker disappears with both Columns and the custom Details pane enabled.
- Keep the regular mod disabled while the diagnostic mod is active; do not run both against the same Explorer window.
- The diagnostic log is capped to avoid unbounded log growth.
