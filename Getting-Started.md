
Back to [Home](Home) · Next: [Repository Layout](Repository-Layout)

## What you are building

One CMake build produces three programs, all into `bin/`:

| Program | What it is | Source |
|---|---|---|
| `Meteorite.exe` | The editor | `src/editor/` + `src/core/` |
| `MeteorPlayer.exe` | The runtime that runs a game | `src/player/` + `src/core/` |
| `MeteorLauncher.exe` | WPF project browser / creator (optional) | `src/tools/launcher/` |

The editor and the player are the **same engine** (`src/core/`) compiled twice with a different application on top. See [Architecture Overview](Architecture-Overview).

## Requirements

Meteor is developed and tested on **Windows** only.

- **MinGW-w64 GCC** with C++20, from [MSYS2](https://www.msys2.org/) **UCRT64**:
  `pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja`
- **CMake 3.26+** and **Ninja** (CLion bundles both)
- **Git** — CMake fetches every C++ dependency itself
- **.NET 10 SDK** — builds and runs the Lua binding generator on **every** build (without it the build fails), and builds the launcher (skip that with `-DMETEOR_BUILD_LAUNCHER=OFF`).

You do **not** install SFML, Jolt, Assimp, etc. yourself. See [Build System](Build-System) for the full list and versions.

## Building

```sh
git clone https://github.com/vishnurajendran/meteor_engine.git
cd meteor_engine
cmake -S . -B cmake-build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build cmake-build-debug
```

Or open the folder in CLion with the MinGW (UCRT64) toolchain and build.

The first configure + build takes a while because every dependency is downloaded and compiled. After that they are cached in the build folder.

> **New source files**
>
> Sources are collected with `GLOB_RECURSE ... CONFIGURE_DEPENDS`, so CMake re-checks the source folders on every build and new files anywhere under `src/core`, `src/editor` or `src/player` are picked up automatically.

### Build options

| Option | Default | Meaning |
|---|---|---|
| `BUILD_EDITOR` | `ON` | Build `Meteorite` |
| `BUILD_PLAYER` | `ON` | Build `MeteorPlayer` |
| `METEOR_BUILD_LAUNCHER` | `ON` | Build the WPF launcher (needs .NET 10) |
| `METEOR_LAUNCHER_SELF_CONTAINED` | `OFF` | Bundle the .NET runtime into the launcher (~70 MB) |
| `METEOR_PRECOMPILED_HEADERS` | `ON` | Precompiled headers for engine code ([Build System](Build-System#precompiled-headers)) |
| `METEOR_BINDING_SHARDS` | `16` | Number of files the generated Lua bindings are split into, built in parallel |

## What ends up in `bin/`

```
bin/
├── Meteorite.exe, MeteorPlayer.exe, MeteorLauncher.exe
├── glew32.dll, libassimp-6.dll         shared dependencies
├── libstdc++-6.dll, libgcc_s_seh-1.dll, libwinpthread-1.dll   MinGW runtime (copied by the build)
├── Meteorite.dlls, MeteorPlayer.dlls   the DLLs each executable needs (read by the publisher)
├── meteor_assets/                      engine assets (shaders, default materials, icons, fonts)
├── .engine_data/scripting/             Lua engine modules + generated LuaLS API (meteor_api.lua)
├── templates/                          "Create" menu templates (editor only)
├── editor_layouts/default.layout       default editor layout (editor only)
└── imgui.ini                           legacy, no longer read by the editor
```

Everything except the executables and DLLs is copied from `post-build-copy-to-bin/` by the build. Edit engine assets **there**, not in `bin/` — `bin/` is overwritten.

> **Running outside MSYS2**
>
> The build copies every DLL the executables need into `bin/`, including the GCC runtime (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll`), so `bin/` runs without MSYS2 on `PATH`. Published games get the same DLLs ([Build System](Build-System#runtime-dlls)).

## Running

### With the launcher
Start `MeteorLauncher.exe`. Create or pick a project; it starts `Meteorite.exe --p <project>.mtproj` with the project folder as the working directory.

### Directly
```sh
Meteorite.exe --p D:/Games/MyGame/MyGame.mtproj
Meteorite.exe                     # no project: uses a single *.mtproj in the working dir,
                                  # or treats the working dir itself as the project
```
Running the editor straight from `bin/` with no project makes the engine folder the project ("engine project"). That is handy for engine work but not for games.

### The player
- **Development:** run `MeteorPlayer.exe` from a project folder (or with `--p`). It loads loose files, imports every asset up front and starts the project's startup scene.
- **Published game:** the player finds a `.manifest` next to itself and runs from the package. See [Player and Publishing](Player-and-Publishing).

## Your first project
1. Launcher → **New Project**. It creates `assets/{scenes,materials,shaders,scripts,textures}`, `.engine_data/{settings,thumbnail_cache,temp}`, a `.gitignore` and `<Name>.mtproj`.
2. The editor fills in the rest on open: copies engine Lua data into `.engine_data/scripting`, writes `.vscode/settings.json` (LuaLS), seeds `imgui.ini` (no longer used; the editor saves its layout to `.engine_data/editor_layouts/`).
3. Follow [Editor Guide](Guide-Editor).

## Where to go next
- Understanding the code: [Repository Layout](Repository-Layout) → [Architecture Overview](Architecture-Overview)
- Making a game: [Editor Guide](Guide-Editor) → [Scripting Guide](Guide-Scripting) → the other guides in the sidebar (materials, physics, particles, animation, publishing)
- Full reference: the Tech Bible pages in the sidebar
