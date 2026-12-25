# Tinkle

Tinkle is a self-built Windows x64 external overlay for Counter-Strike 2. It provides a configurable native menu, combat-assistance features, visual overlays, movement utilities, grenade lineups, radar support, and a sandboxed Lua scripting API.

## Release contents

The release ZIP contains:

- `tinkle.exe` — the optimized Release executable.
- `tinkle.pdb` — matching Microsoft Program Database symbols for diagnostics and debugging.

The PDB is not required to run the executable. Keep it alongside the executable when collecting crash information or investigating a problem.

## Requirements

- 64-bit Windows.
- Counter-Strike 2 running before starting Tinkle.
- A current Microsoft Visual C++ runtime if Windows reports a missing runtime DLL.
- A display mode supported by the overlay. On Windows 10, use Fullscreen Windowed or Windowed mode.

## Getting started

1. Download the ZIP from the Releases page.
2. Extract both files to a folder you control.
3. Start Counter-Strike 2 and wait until the main menu is ready.
4. Run `tinkle.exe`.
5. Press `Insert` to open the Tinkle menu. Press `End` to close Tinkle.

Configuration files, hotkeys, cache, logs, and Lua data are stored below `%TEMP%\\vesta` for compatibility with the existing data layout. The executable does not require an installer.

## What the executable includes

- Native Windows x64 overlay and configurable menu.
- Combat profiles with aim, trigger, recoil-control, prediction, penetration, and timing controls.
- Visual profiles with player ESP, chams, radar, projectile prediction, bomb information, and effects.
- Movement and utility features, including grenade helpers and configurable overlay widgets.
- Local Lua runtime with documented UI, drawing, input, storage, and game-snapshot APIs.
- Release diagnostics and crash-report support.

## Safety and fair-use notice

This software interacts with a running game and may violate the game’s rules or result in account restrictions. Use it only where you have permission, understand the consequences, and accept responsibility for your account and system. Do not use it in competitive or online environments where it would harm other players or violate platform rules.

Only download releases from this repository. Treat third-party Lua scripts as untrusted code and review them before loading. Windows Defender or another security product may warn about unsigned self-built binaries; verify the release provenance before deciding whether to allow it.

## Building from source

The project uses CMake and Visual Studio 2022 on Windows:

```powershell
cmake -S . -B build/release -G "Visual Studio 17 2022" -A x64 `
  "-DCMAKE_POLICY_VERSION_MINIMUM=3.5" "-DVESTA_OUTPUT_NAME=tinkle"
cmake --build build/release --config Release --parallel
```

The resulting executable is written to `build/release/out/tinkle.exe`, with its matching PDB beside it.

## License and support

Review the source tree and project notices before redistributing modified builds. Issues should include the Windows version, CS2 build, Tinkle version, reproduction steps, and any relevant log or crash-report details. Never post personal information, access tokens, or private game data in an issue.
