
Back to [Home](Home) · Prev: [Tools](Tools) · Next: [File Format Reference](File-Format-Reference)

Everything is in the root `CMakeLists.txt` (CMake 3.26+, C++20), plus `src/tools/lua_binding_generator/cmake/LuaBindingGenerator.cmake` and `src/tools/launcher/cmake/MeteorLauncher.cmake`. Setup and options: [Getting Started](Getting-Started).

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

> **Floating versions**
>
> GLM, ImGuizmo, ImGuiFileDialog and serialized_class track `master`. A fresh clone can pull breaking changes.

## Targets

| Target | Sources | Defines |
|---|---|---|
| `Meteorite` (if `BUILD_EDITOR`) | `CORE_SOURCES` + `EDITOR_SOURCES` + `resource.rc` | `METEOR_EDITOR=1`, `EDITOR_APPLICATION`, `SOL_ALL_SAFETIES_ON=1` |
| `MeteorPlayer` (if `BUILD_PLAYER`) | `CORE_SOURCES` + `PLAYER_SOURCES` + `resource.rc` | `METEOR_PLAYER=1`, `PLAYER_APPLICATION`, `SOL_ALL_SAFETIES_ON=1` |
| `BuildLuaBindingGenerator` → `GenerateLuaBindings` | C# tool | runs before both executables |
| `CopyCommonAssets` | — | copies `post-build-copy-to-bin/common` → `bin/` once, before both executables |
| Launcher | C# WPF | copies `MeteorLauncher.exe` to `bin/` |

- Sources come from `file(GLOB_RECURSE ... CONFIGURE_DEPENDS ...)` over `src/core`, `src/editor`, `src/player` (+ `src/main.cpp`). `CONFIGURE_DEPENDS` re-runs the globs on every build, so a file added inside an existing subfolder is picked up. (Before, only the top-level folders were watched and such files were silently left out until a manual re-configure.)
- `SOL_ALL_SAFETIES_ON` makes sol2 type-check every value a script passes to C++, in every build type. A wrong argument raises a Lua error instead of crashing.
- `-Wl,--allow-multiple-definition` is passed to the linker for both executables.
- The editor also copies `post-build-copy-to-bin/editor/` (templates, `editor_layouts/default.layout`) after linking.
- `src/core/memory/heap_tracker.cpp` replaces the global `operator new`/`delete` for each executable. No other file may define them ([Memory Management](Memory-Management#the-c-heap-tracker)).
- macOS / Linux branches exist (CoreGraphics / X11 linking), but nothing is tested outside Windows.

> **Why `CopyCommonAssets` is its own target**
>
> Both executables used to copy `common/` in their post-build steps. When both finished linking together, two copies wrote the same files at once and one failed on Windows. Now one target copies once (`copy_directory_if_different`) and both executables depend on it.

## Code generation
1. `BuildLuaBindingGenerator` publishes the C# tool into `cmake-build-*/tools/binding-generator/` when its sources change.
2. `GenerateLuaBindings` runs it whenever any header in `src/` changes. A validation error stops the build.
3. After generation, `meteor_api.lua` is copied to `bin/.engine_data/scripting/symbols/lua/`.

## Output layout

`CMAKE_RUNTIME_OUTPUT_DIRECTORY` = `<repo>/bin`, shared by every build type. Debug and release builds overwrite each other's executables there.

## Strengths and weaknesses
**Strengths:** one-command build with no manual dependency setup; generated bindings stay in sync with headers automatically.
**Weaknesses:** heavyweight first build; needs two .NET SDKs; Windows/MinGW only in practice; several dependencies float on `master`; editor and player recompile all of `src/core` separately (no shared engine library); debug and release share `bin/`.
