
Back to [Home](Home) · Prev: [Tools](Tools) · Next: [File Format Reference](File-Format-Reference)

Everything is in the root `CMakeLists.txt` (CMake 3.26+, C++20), plus `cmake/CheckSharedCore.cmake`, `cmake/CopyRuntimeDlls.cmake`, `src/tools/lua_binding_generator/cmake/LuaBindingGenerator.cmake` and `src/tools/launcher/cmake/MeteorLauncher.cmake`. Setup and options: [Getting Started](Getting-Started).

## Dependencies (all via `FetchContent`)

| Library | Version | Linked | Used for |
|---|---|---|---|
| SFML | 3.0.2 | static | Window, context, input, textures |
| Dear ImGui | 1.91.9-docking | static | Editor UI |
| ImGui-SFML | 3.0 | static | ImGui backend |
| ImGuizmo | git | static | Transform handles |
| ImGuiFileDialog | master | static | File/folder pickers |
| GLEW | release tarball | **shared** (`glew32.dll`) | GL loading |
| GLM | master | header-only | Math |
| stb | git | header-only | Images |
| pugixml | v1.15 | static | XML everywhere |
| serialized_class | master (author's library) | static | `DECLARE_FIELD` serialisation |
| spdlog | v1.12.0 | static | Logging |
| Assimp | v6.0.2 | **shared** (`libassimp-6.dll`) | Mesh import (**glTF, OBJ and FBX importers** only — add `ASSIMP_BUILD_<FMT>_IMPORTER` + the extension in `MModelAssetImporter` for more) |
| miniaudio | 0.11.25 | header/static | Audio |
| Jolt Physics | v5.5.0 | static | Physics |
| Lua | 5.4.7 (tarball) | static (`lua_static`) | Scripting |
| sol2 | v3.3.0 | header-only | Lua binding |
| RmlUi | 6.1 (release zip) | static | Game UI. FreeType font engine; samples, Lua bindings, SVG and Lottie off. Its GL3 renderer is compiled as an engine source |
| FreeType | SFML's copy | static | Font rasterising for RmlUi. `cmake/FindFreetype.cmake` points RmlUi's `find_package(Freetype)` at SFML's target, so only one FreeType is linked |
| imnodes | master (shallow) | static, **editor only** | The References window's node graph. Downloaded only (its own CMake can't find our ImGui); `imnodes.cpp` is built here against our ImGui |
| diff-match-patch | master (leutloff/diff-match-patch-cpp-stl) | header-only, **editor only** | Undo history: entity edits stored as text patches ([Editor](Editor-Meteorite#undo-and-redo)). Downloaded only, so its test programs aren't built |

> **Floating versions**
>
> GLM, ImGuizmo, ImGuiFileDialog, serialized_class, imnodes and diff-match-patch track `master`. A fresh clone can pull breaking changes.

## Engine version

`project(meteor_engine VERSION 0.1.0)` sets the version. It reaches code as the `METEOR_ENGINE_VERSION` define, and `core/engine_version.h` exposes it as `ENGINE_VERSION` (`"dev"` when built without CMake). The splash screen, the About page and the log header show it. Bump it in `CMakeLists.txt`.

## Targets

| Target | Sources | Defines |
|---|---|---|
| `meteor_core` (OBJECT library) | `CORE_SHARED_SOURCES` + the generated binding shards | `SOL_ALL_SAFETIES_ON=1` (PUBLIC). Links every third-party library core uses, PUBLIC |
| `CheckSharedCore` | — | runs before `meteor_core`; see below |
| `Meteorite` (if `BUILD_EDITOR`) | `meteor_core` + `CORE_PER_TARGET_SOURCES` + `EDITOR_SOURCES` + `resource.rc` | `METEOR_EDITOR=1`, `EDITOR_APPLICATION`. Also links imguizmo, imnodes, ImGuiFileDialog, diff_match_patch |
| `MeteorPlayer` (if `BUILD_PLAYER`) | `meteor_core` + `CORE_PER_TARGET_SOURCES` + `PLAYER_SOURCES` + `resource.rc` | `METEOR_PLAYER=1`, `PLAYER_APPLICATION` |
| `BuildLuaBindingGenerator` → `GenerateLuaBindings` | C# tool | runs before `meteor_core` |
| `CopyCommonAssets` | — | copies `post-build-copy-to-bin/common` → `bin/` once, before both executables |
| Launcher | C# WPF | copies `MeteorLauncher.exe` to `bin/` |

### The shared core

The editor and the player both contain all of `src/core`. It used to be compiled once **per executable**; now everything that is the same for both is compiled once into `meteor_core` and linked into both.

- At configure time every core `.cpp` is scanned for `METEOR_EDITOR`, `METEOR_PLAYER`, `EDITOR_APPLICATION` or `PLAYER_APPLICATION`. Files that mention one differ per executable, so they go to `CORE_PER_TARGET_SOURCES` and are compiled into each executable. The rest (`CORE_SHARED_SOURCES`) go into `meteor_core`.
- **`CheckSharedCore`** (`cmake/CheckSharedCore.cmake`) re-scans the shared files whenever one changes and **stops the build** if a shared file has started using those defines, until CMake is re-run (which moves it to the per-target list).
- **Rule for headers:** no data members or virtual functions under those defines — shared and per-executable code would disagree on the class layout. Inline helpers under `#if METEOR_EDITOR` are fine.
- The target defines are per target (`target_compile_definitions`), never `add_compile_definitions` — that once compiled the player with `METEOR_EDITOR=1`.

### Precompiled headers

`METEOR_PRECOMPILED_HEADERS` (option, default ON). `meteor_use_pch(target [extra…])` precompiles `METEOR_PCH_HEADERS`: `GL/glew.h` first, then common standard headers, GLM, spdlog and pugixml — only headers that never change, because editing one rebuilds everything. `meteor_core` and the editor use it (the editor adds `<imgui.h>`); the player compiles only a handful of files itself, so it doesn't. GCC only uses a PCH that is the first include, so for PCH targets the global `-include GL/glew.h` force-include is removed and glew comes in as the PCH's first header instead.

### Link options

`METEOR_EXE_LINK_OPTIONS` for both executables: `-Wl,--allow-multiple-definition`, `-mwindows` (no console window), and in Release `-flto=auto` — Jolt is built with LTO in Release, so the executable link runs GCC's LTO backend, which otherwise runs on one core.

- Sources come from `file(GLOB_RECURSE ... CONFIGURE_DEPENDS ...)` over `src/core`, `src/editor`, `src/player` (+ `src/main.cpp`). `CONFIGURE_DEPENDS` re-runs the globs on every build, so a file added inside an existing subfolder is picked up. (Before, only the top-level folders were watched and such files were silently left out until a manual re-configure.)
- `SOL_ALL_SAFETIES_ON` makes sol2 type-check every value a script passes to C++, in every build type. A wrong argument raises a Lua error instead of crashing.
- The editor also copies `post-build-copy-to-bin/editor/` (templates, `editor_layouts/default.layout`) after linking.
- `src/core/memory/heap_tracker.cpp` replaces the global `operator new`/`delete` for each executable. No other file may define them ([Memory Management](Memory-Management#the-c-heap-tracker)).
- macOS / Linux branches exist (CoreGraphics / X11 linking), but nothing is tested outside Windows.

> **Why `CopyCommonAssets` is its own target**
>
> Both executables used to copy `common/` in their post-build steps. When both finished linking together, two copies wrote the same files at once and one failed on Windows. Now one target copies once (`copy_directory_if_different`) and both executables depend on it.

## Code generation
1. `BuildLuaBindingGenerator` publishes the C# tool into `cmake-build-*/tools/binding-generator/` when its sources change.
2. `GenerateLuaBindings` runs it whenever any header in `src/` changes. A validation error stops the build.
3. The bindings are compiled through **`METEOR_BINDING_SHARDS`** (cache variable, default 16) files, `binding_shard_<n>.generated.cpp`, which build in parallel — they used to be one ~20-minute file. The shards are part of `meteor_core`, so they compile once for both executables, with `-g1` (line tables only) in Debug/RelWithDebInfo and without the PCH (glew is force-included instead).
4. The generator only rewrites files whose content changed, and CMake marks the step `restat`, so a header edit that doesn't affect the bindings recompiles nothing.
5. After generation, `meteor_api.lua` is copied to `bin/.engine_data/scripting/symbols/lua/`.

## Runtime DLLs

On Windows, `meteor_copy_runtime_dlls(target)` adds a post-build step running `cmake/CopyRuntimeDlls.cmake` after each executable links. It reads the executable's imports with `objdump`, follows them recursively, and copies every DLL that isn't part of Windows next to the executable: the ones built here (`$<TARGET_RUNTIME_DLLS>`: glew, assimp) and the MinGW runtime from the compiler's folder (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll`). Windows DLLs (System32/SysWOW64, `api-ms-win-*`/`ext-ms-*`) are skipped. Nothing is listed by hand, so a new dependency is found automatically, and `bin/` runs on a machine without MSYS2.

It also writes `<exe>.dlls` next to the executable — the names of the DLLs it needs. The publisher ships exactly the ones in `MeteorPlayer.dlls` with a game ([Player and Publishing](Player-and-Publishing)).

> **Why not link the C++ runtime statically?** Assimp is a DLL with its own copy of it — two C++ runtimes across one DLL boundary.

## Output layout

`CMAKE_RUNTIME_OUTPUT_DIRECTORY` = `<repo>/bin`, shared by every build type. Debug and release builds overwrite each other's executables there.

## Strengths and weaknesses
**Strengths:** one-command build with no manual dependency setup; generated bindings stay in sync with headers automatically; core and bindings compile once for both executables, with precompiled headers and parallel binding shards; `bin/` is self-contained (runtime DLLs copied automatically).
**Weaknesses:** heavyweight first build; needs the .NET 10 SDK; Windows/MinGW only in practice; several dependencies float on `master`; core files that use the editor/player defines are still compiled twice; adding such a define to a shared file needs a CMake re-run; debug and release share `bin/`.
