# ZoomIt minimal

ZoomIt with three hotkeys and nothing else: **zoom**, **draw** and **live zoom**.

It's a patched build of [Sysinternals ZoomIt](https://learn.microsoft.com/sysinternals/downloads/zoomit),
made from the ZoomIt source in [Microsoft PowerToys](https://github.com/microsoft/PowerToys).
This is a personal project and is **not affiliated with or endorsed by Microsoft**.

## Why

Newer ZoomIt versions register `Ctrl+Alt+<number>` hotkeys. On layouts such as German, Windows treats
**AltGr as Ctrl+Alt**, so those hotkeys swallow characters like `]` while you type code.
This build keeps only the three features most people use for presenting, on hotkeys that never collide with AltGr.

## Hotkeys

| Hotkey | Feature |
|--------|---------|
| `Ctrl+1` | Zoom (draw by clicking the left mouse button while zoomed) |
| `Ctrl+2` | Draw without zooming |
| `Ctrl+3` | Live zoom (`Ctrl+Shift+3` for live draw) |

Press `Esc` or right-click to leave any mode. Inside zoom and draw, the usual ZoomIt keys still work:
mouse wheel or arrow keys to zoom, `R` `G` `B` `O` `Y` `P` `W` `K` for pen colors, `Ctrl+Z` to undo, `E` to erase,
`T` to type text, `Ctrl+C` to copy and `Ctrl+S` to save.

You can change all three hotkeys under **Options**. Combinations with both `Ctrl` and `Alt` are rejected,
so AltGr characters keep working.

## Install

1. Download the newest zip from [Releases](../../releases). Builds are currently marked **beta**.
2. Unpack it anywhere and run `ZoomIt.exe`. There's no installer.
3. On first start, accept the Sysinternals license and check the hotkeys in the options window.

ZoomIt then lives in the tray. Right-click the tray icon for Options, the three features and Exit.
Tick **Run ZoomIt when Windows starts** in Options to start it automatically.

Notes:

- Close any other ZoomIt first (the Sysinternals download or the PowerToys module). They share settings and
  would compete for the same hotkeys.
- Settings are stored in `HKCU\Software\Sysinternals\Zoomit`. If you used ZoomIt before, delete that key once to
  get the defaults above. Any hotkeys an old install set for removed features are ignored.
- The exe isn't code-signed, so Windows SmartScreen or company security software may warn about it.

## What was removed

Break timer, recording, snip and OCR, panorama, dictation, DemoType and DemoMirror. They have no hotkeys,
no tray entries and no options tabs. Their source code is still in the repository, unused, which keeps the
patch small and easy to update from upstream.

## Building

Every push to the `zoomit-minimal` branch builds the app with GitHub Actions
([workflow](.github/workflows/build-zoomit.yml)) and publishes the zip as a beta release.

To build locally you need Windows, Visual Studio 2026 with the *Desktop development with C++* workload and
the Windows SDK. Follow the restore and build steps in the workflow.

The repository contains only what ZoomIt needs to build: `src/modules/ZoomIt` plus a few shared libraries from
`src/common` and the PowerToys build configuration.

## License and credits

ZoomIt is by Mark Russinovich (Sysinternals). The source comes from PowerToys and is MIT-licensed,
Copyright (c) Microsoft Corporation. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md), both unchanged.
