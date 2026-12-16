# ZoomIt (minimal hotkeys)

A small patched build of [ZoomIt](https://learn.microsoft.com/sysinternals/downloads/zoomit), taken from the
[Microsoft PowerToys](https://github.com/microsoft/PowerToys) source (`src/modules/ZoomIt`).
This is a personal fork and is **not affiliated with or endorsed by Microsoft**.

## Why

Newer ZoomIt versions register extra `Ctrl+Alt+<number>` hotkeys (record window, OCR, mirror window).
On many keyboard layouts (for example German) Windows reports **AltGr as Ctrl+Alt**, so these hotkeys
swallow characters such as `]` while typing code.

## What is different from upstream

Only three hotkeys remain:

| Hotkey | Function |
|--------|----------|
| `Ctrl+1` | Zoom |
| `Ctrl+2` | Draw without zoom |
| `Ctrl+3` | Live zoom (upstream default: `Ctrl+4`) |

- Break timer, DemoType, recording, snip, panorama, OCR, dictation and DemoMirror have no hotkeys.
  They are forced off at startup and when the options dialog is saved, even if an old settings registry still holds values.
- The three remaining hotkeys can still be changed in the options dialog, but combinations that use
  both `Ctrl` and `Alt` are rejected.
- The options dialog only shows the Zoom, Draw and LiveZoom tabs. The unused feature code and the other
  tabs are still in the source, just hidden and without hotkeys. The diff is small: see `src/modules/ZoomIt/ZoomIt/ZoomItSettings.h` and `Zoomit.cpp`.

## Getting a build

Windows only. The **Build ZoomIt** workflow (Actions tab, or *Run workflow*) builds `PowerToys.ZoomIt.exe`
for x64 and uploads it as the `ZoomIt-x64-Release` artifact.

Run the exe directly with no arguments for standalone behavior. Before the first start, close any running ZoomIt
(Sysinternals or the PowerToys module), because they share settings and hotkeys. Old settings live in
`HKCU\Software\Sysinternals\Zoomit`. Delete that key once if you want the new defaults (for example live zoom on `Ctrl+3`).

To build locally you need Visual Studio 2026 with the "Desktop development with C++" workload and the Windows SDK;
see the PowerToys developer docs in `doc/devdocs/readme.md`.

## Status

Personal tool, built from reading the source. Use at your own risk.

## License and credits

ZoomIt is by Mark Russinovich (Sysinternals). The source is part of PowerToys and licensed under the MIT license,
Copyright (c) Microsoft Corporation. See `LICENSE` and `NOTICE.md`, which are kept unchanged.
