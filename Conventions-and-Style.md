
Back to [Home](Home) · Prev: [File Format Reference](File-Format-Reference) · Next: [Known Issues and Tech Debt](Known-Issues-and-Tech-Debt)

## Naming

| Prefix | Means | Examples |
|---|---|---|
| `M` | Class deriving from `MObject` (engine object) | `MScene`, `MAssetManager`, `MCameraEntity` |
| `S` | Struct / value type, or a static utility | `SString`, `SRenderItem`, `SInput`, `SMeteorPaths`, `SGuid` |
| `I` | Interface (pure virtual) | `IAssetSource`, `IPhysicsEngineSubsystem`, `IMeteorDrawable` |
| `T` | Template | `TAssetHandle<T>`, `TAssetRef<T>`, `TMulticastDelegate<...>` |
| `E` | Enum | `ECollisionBodyType`, `EKeyCode`, `EPublishState` |
| `F` | Function type alias | `FTemplateGenerator` |

- Methods and members: `camelCase`, no member prefix. Constants: `UPPER_SNAKE_CASE`. Namespaces: `PascalCase` (`ScriptinCallSymbols`). A pass on namespace usage is planned; until then new code doesn't add named namespaces (anonymous ones for file-local helpers are fine).
- Strings: `SString`, not `std::string` (see [Core Foundations](Core-Foundations#strings-sstring)).
- `internal_` prefix = engine-internal API that's public for technical reasons (`internal_SetAssetId`, `internal_OverrideCurrentScenePath`). `internal_unsafe_` = returns raw pointers that can dangle.
- File names are mostly `snake_case` (`render_pipeline.h`). Older files are lowercase-concatenated (`scenemanager.h`) or PascalCase (`MMaterialAsset.cpp`). Use `snake_case` for new files.

## Formatting
`.clang-format` at the repo root: LLVM base, 4-space indent, **braces on their own line** (Allman) for classes, functions and control statements, 120 columns, access modifiers at −4, constructor initialisers broken after the colon.

## Headers
- `#pragma once` and/or classic include guards (`#ifndef NAME_H`).
- Include paths are rooted at `src/`: `#include "core/engine/scene/scene.h"`.
- Start important headers with a **comment block**: what the file is for, usage, guarantees, threading. The existing headers (`delegate.h`, `asset_source.h`, `composition_utility.h`, `package_format.h`) are the model to follow.
- Keep third-party headers out of interface headers. Only `impl/` folders include Jolt/miniaudio. GL headers go in `.cpp` files where possible.
- Headers parsed by the binding generator must resolve against its stubs ([Scripting](Scripting#the-generator-meteorbindinggenerator)).

## Patterns

### Self-registration
```cpp
bool MMyImporter::registered = []{ addImporter(mnew<MMyImporter>()); return true; }();
```
Used for importers, entity types (`IMPLEMENT_SPATIAL_CLASS`), menu items, inspector drawers, editor windows (`EDITOR_REGISTER_SUBWINDOW`). One definition per class, in the `.cpp`. A registration that runs at static init must only store data or a factory: no ImGui, GL or subsystem calls.

### Interfaces in front of libraries
Engine code depends on `I...` interfaces. Concrete implementations wrap the library (`MJoltPhysicsEngine`, `MMiniAudioEngineSubsystem`, `MLuaScriptingEngineSubsystem`, `MPackageAssetSource`).

### Events
`TMulticastDelegate` for events; `SScopedCallbackDelegateHandle` members for subscriptions. `std::function` for single callbacks.

### Errors
No exceptions in engine code: functions return `bool` / `nullptr` and log with `MERROR` / `MWARN`. Exceptions appear only inside Lua bindings (turned into Lua errors) and are caught at thread boundaries (publisher).

### Comments that explain fixes
Many comments start with "Was …" or explain a bug that was fixed ("Was `if(asset)`: that bailed out whenever…"). Keep doing this when a line looks odd but is deliberate.

## Rules
1. **`src/core` never includes `src/editor` or `src/player`.**
2. **Read assets through the asset source** (`MAssetSources::getActive()` / the asset manager), never `FileIO`/`ifstream`, or packaged games break.
3. **Main thread only** for scene, entities, the asset manager, GL and logging subscribers. Worker threads queue work back ([Architecture Overview](Architecture-Overview#threading-model)). Code inside `MParallel::forEach` / `parallelFor` tasks only reads shared data and writes its own item ([Job System](Job-System#rules-for-tasks)).
4. **Call the base implementation** in entity lifecycle overrides.
5. **Release what you acquire in `onExit`** (render queue entries, lights, physics bodies, audio sources).
6. **Don't store raw `MAsset*` across frames.** Use `TAssetHandle` / `TAssetRef`.
7. **Use `DECLARE_FIELD`** for anything that should be saved or shown in the inspector.
8. **Normalise asset paths** that come from users or libraries (`MAssetPath::normalize`).
9. **Create MObjects with `mnew<T>(...)`**, not `new`. Plain structs and third-party types keep `new`. Free with `delete`/`mdelete`, never `free()` ([Memory Management](Memory-Management)).
10. **Don't define a global `operator new`/`delete`** — `heap_tracker.cpp` owns them.

## Logging
`MLOG` for milestones, `MWARN` for recoverable problems the user should know about, `MERROR` for failures, `MVERBOSE` for noisy tracing. Prefix messages with the class: `"MAssetManager:: …"`.

## Git and project hygiene
- Branches like `feat-<name>` and `publishing`, merged through PRs.
- Commit `.meta` files with their assets. Ignore `.engine_data/{thumbnail_cache,temp,scripting}`.
- Engine data lives in `post-build-copy-to-bin/`, never in `bin/`.
