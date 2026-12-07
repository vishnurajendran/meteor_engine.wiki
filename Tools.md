
Back to [Home](Home) · Prev: [Player and Publishing](Player-and-Publishing) · Next: [Build System](Build-System)

Both tools are C# projects under `src/tools/`, built and run by CMake.

## Lua binding generator

`src/tools/lua_binding_generator/` — produces `MeteorBindingGenerator.exe` (.NET 10, self-contained win-x64 publish, includes libclang via CppAst/ClangSharp).

**Inputs:** every `src/**/*.h`, the stub headers in `stubs/`.
**Outputs** (`cmake-build-*/generated/bindings/`): one `<Type>.binding.h` per bound class/struct/enum, `binding_shard_<n>.generated.cpp` (the bindings split over `--shard-count` files, compiled in parallel — see [Build System](Build-System#code-generation)), `binding_registry.generated.h`, `meteor_api.lua`. Files whose content didn't change are left untouched, so their dependents don't recompile.

| Source file | Role |
|---|---|
| `Program.cs` | CLI: `--source-dir`, `--output-dir`, `--stub-dir`, `--shard-count`; runs the passes |
| `AnnotationScanner.cs` | Pass 1: text scan for `SCRIPT_BIND_*` annotations, declarations, parents, enums |
| `AstTypeResolver.cs` | Pass 2: parse headers with libclang against the stubs to resolve exact types |
| `BindingValidator.cs` | Rejects invalid bindings (e.g. a ref prop to an unbound type) → non-zero exit stops the build |
| `CodeEmitter.cs`, `RegistryEmitter.cs` | Write the sol2 binding code and registry |
| `LuaTypeMap.cs`, `LuaTypeDefEmitter.cs` | C++ → LuaLS types; write `meteor_api.lua` |
| `Models.cs` | Data model |

**When it runs:** the tool rebuilds when its own sources change. The generation step reruns when **any** engine header changes, and both editor and player depend on it.

Annotation reference and limitations: [Scripting](Scripting#exposing-c-to-lua).

> **Debugging the generator**
>
> Run the published exe by hand with the same arguments (see `cmake/LuaBindingGenerator.cmake`) to see its full output. Failures are usually a new `#include` that doesn't resolve against `stubs/`.

## Project launcher

`src/tools/launcher/MeteorLauncher/` — WPF (.NET 10), Windows only, published as a single `MeteorLauncher.exe` into `bin/` (`cmake/MeteorLauncher.cmake`).

| File | Role |
|---|---|
| `MainWindow.xaml(.cs)` | Recent projects list, open / new |
| `NewProjectWindow.xaml(.cs)` | Name + location form |
| `Services/ProjectScaffolder.cs` | Creates the folder layout, `.gitignore` and `.mtproj` |
| `Services/ProjectFile.cs` | Reads/writes `.mtproj` |
| `Services/EditorProcess.cs` | Starts `Meteorite.exe --p <file>` in the project folder |
| `Services/LauncherStore.cs` | Persists recent projects |
| `Models/RecentProject.cs` | Recent project entry |

The scaffolder creates only the minimum (asset subfolders, `.engine_data/{settings,thumbnail_cache,temp}`, `.gitignore`, `.mtproj`). The editor fills in the rest on every open, so engine upgrades reach old projects.

> **Stale references**
>
> `ProjectScaffolder` mentions `docs/project_format.md` (doesn't exist — see [Settings and Project Files](Settings-and-Project-Files)). `MeteorLauncher.cmake` says the editor starts the launcher when opened without a project; the editor doesn't do that today.

## The `asset_packer` experiment

A separate repository, the prototype of a pak + path table. It's superseded by the engine's packaging ([Player and Publishing](Player-and-Publishing)) and kept only as a reference.
