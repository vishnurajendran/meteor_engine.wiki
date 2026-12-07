
Back to [Home](Home) · Prev: [Getting Started](Getting-Started) · Next: [Architecture Overview](Architecture-Overview)

## Top level

```
meteor_engine/
├── CMakeLists.txt              the whole build (see [Build System](Build-System))
├── cmake/                      CheckSharedCore, CopyRuntimeDlls, FindFreetype
├── src/
│   ├── main.cpp                entry point shared by editor and player
│   ├── default_engine_icon_paths.h
│   ├── core/                   THE ENGINE — compiled once into meteor_core, linked into editor and player
│   ├── editor/                 Meteorite only
│   ├── player/                 MeteorPlayer only
│   └── tools/                  C# tools: lua_binding_generator, launcher
├── post-build-copy-to-bin/
│   ├── common/                 copied to bin/ for editor and player (meteor_assets, Lua modules, legacy imgui.ini)
│   └── editor/                 copied to bin/ for the editor only (templates/, editor_layouts/default.layout)
├── bin/                        build output (do not edit by hand)
├── cmake-build-*/              build folders; _deps/ holds fetched dependencies,
│                               generated/bindings/ holds generated Lua bindings
└── docs/                       empty — documentation lives in this vault
```

## `src/core/` — the engine

| Folder | What it holds | Note |
|---|---|---|
| `application/` | `MApplication`, the abstract app the editor/player implement | [Architecture Overview](Architecture-Overview) |
| `object/` | `MObject`, `MTypeInfo`, `MObjectPtr`, ref-count "GC" | [Core Foundations](Core-Foundations) |
| `memory/` | Memory subsystem, pooled allocator (`mnew<T>`), C++ heap tracker, process memory query | [Memory Management](Memory-Management) |
| `engine_version.h` | `ENGINE_VERSION`, from `project(... VERSION ...)` | [Build System](Build-System#engine-version) |
| `utils/` | `SString`, logger, delegates, GUIDs, paths, file IO, math (glm aliases), AABB, frustum, curves/gradients, `parallel_for.h` | [Core Foundations](Core-Foundations) |
| `window/simple/` | `MWindow` (SFML window + GL context) | [Rendering](Rendering) |
| `project/` | `SProjectDescriptor` (`.mtproj`) | [Settings and Project Files](Settings-and-Project-Files) |
| `package/` | Published-game format, reader, `IAssetSource` over a package | [Player and Publishing](Player-and-Publishing) |
| `profiling/` | `MSimpleProfiler`, `START/STOP_PROFILING_SAMPLE` | [Architecture Overview](Architecture-Overview) |
| `engine/subsystem/` | `IEngineSubSystem`, `MEngineSubsystemRegistry` | [Subsystems and Domains](Subsystems-and-Domains) |
| `engine/domain/` | Engine domains (edit vs play isolation) | [Subsystems and Domains](Subsystems-and-Domains) |
| `engine/jobs/` | `MJobSystem` thread pool | [Job System](Job-System) |
| `engine/logging/` | `MLoggingSubsystem` — log files | [Debugging Tools](Debugging-Tools#log-files) |
| `engine/entities/` | `MSpatialEntity`, entity type registry, class macros | [Scene and Entities](Scene-and-Entities) |
| `engine/scene/` | `MScene`, `MSceneManager`, scene asset + serialiser | [Scene and Entities](Scene-and-Entities) |
| `engine/assetmanagement/` | Assets, importers, manager (lazy loading, eviction), handles, sources | [Asset System](Asset-System) |
| `engine/data/data_assets/` | `MDataAsset`, `MTableDataAsset` (`.csv`) and importer | [Data Tables](Data-Tables) |
| `engine/3d/common/` | `MMeshEntityBase` (material slots, bounds, shadows), `SVertex` | [Animation](Animation#entities) |
| `engine/3d/model/` | `MModelAssetImporter`, `SModelImportSettings` — one importer for every model file | [Animation](Animation#importing-models) |
| `engine/3d/staticmesh/` | Static mesh asset (Assimp) and entity | [Rendering](Rendering) |
| `engine/3d/skeletal/` | Skeleton, clips, skeletal mesh / clip assets, loader, skeletal mesh / bone socket / bone control entities | [Animation](Animation) |
| `engine/ui/` | Game UI: `MViewportSubsystem`, `MViewport`, widget/element handles, UI assets, RmlUi interfaces, `MUIRenderStage` | [UI](UI) |
| `engine/font/` | `MFontAsset` and its importer | [UI](UI#styles-and-fonts) |
| `engine/animation/` | `MAnimationSubsystem`, playback, pose evaluation, bone binding, bone modifiers, GPU/CPU skinning | [Animation](Animation) |
| `engine/camera/` | Camera entity, `MViewManagement` | [Rendering](Rendering) |
| `engine/lighting/` | Light entities (ambient, directional, point, spot) | [Rendering](Rendering) |
| `engine/skybox/` | Cubemap asset/skybox entity, procedural sky | [Rendering](Rendering) |
| `engine/sprite/` | `MSpriteEntity` | [Rendering](Rendering#sprites) |
| `engine/postprocess/` | `MPostProcessStackEntity` (the scene's handle on the post stack) | [Rendering](Rendering#post-processing) |
| `engine/particles/` | Particle emitter, data, registry, `renderers/`, `simulators/` | [Particles](Particles) |
| `engine/texture/` | Texture + texture asset with import settings | [Rendering](Rendering) |
| `engine/gizmos/` | Debug line/shape drawing | [Rendering](Rendering) |
| `engine/physics/` | Physics interfaces, Jolt implementation, collision entities | [Physics](Physics) |
| `engine/audio/` | Audio interfaces, miniaudio implementation, entities, clips | [Audio](Audio) |
| `engine/scripting/` | Lua runtime, bindings, script assets/instances | [Scripting](Scripting) |
| `engine/composition/` | `.comp` prefab assets + utility | [Compositions (Prefabs)](Compositions-Prefabs) |
| `engine/input/` | `SInput` keyboard state | [Input](Input) |
| `engine/settings/` | Engine, player, physics settings classes | [Settings and Project Files](Settings-and-Project-Files) |
| `engine/engine_statics.*` | Global access to loaded settings | [Settings and Project Files](Settings-and-Project-Files) |
| `graphics/core/render-pipeline/` | Pipeline, stages, buffers, render items, lighting system, `shader_globals` (per-frame shader UBO), `attachments/`, `postprocess/` (stack, registry, `effects/`), view data, shadow/cutout inputs | [Rendering](Rendering) |
| `graphics/core/color_space.h` | sRGB ⇄ linear | [Rendering](Rendering#colour-space) |
| `graphics/core/shader/` | `MShaderBase` / `MStandardShader` / `MComputeShader`, `.mesl` asset, shader compiler, default (white) textures | [Rendering](Rendering) |
| `graphics/core/material/` | `MMaterial`, `.material` asset | [Rendering](Rendering) |

> **Leftover folder**
>
> `src/core/tools/lua_binding_generator/` contains only IDE files. The real generator is `src/tools/lua_binding_generator/`.

## `src/editor/` — Meteorite

| Folder | What it holds |
|---|---|
| `app/` | `MEditorApplication`, play-mode `MEditorSimulationManagerSubsystem`, shortcut listener |
| `window/imgui/` | `MImGuiWindow` (the editor window), sub-window base, play/stop buttons |
| `window/menubar/` | Menu bar tree + every menu item (File, Edit, Add Entity, Help) |
| `editorwindows/` | Scene view, hierarchy, inspector (+ per-type drawers, incl. sprite, post-process, particles; `controls/` for field rows, asset pickers, curve/gradient editors), asset browser, console, memory, profiler; `references/` (References graph), `tableeditor/` (Table Editor), `settings/` (Project/Editor Settings windows and `pages/`); `registry/` holds `MEditorSubWindowRegistry` (window registration, Window menu, layouts) |
| `editorassetmanager/` | Editor asset manager: lazy loading, file watcher, templates and asset creators, thumbnails, directory tree; `references/` holds `MAssetReferenceMap` (`references.map`) |
| `editorscenemanager/` | Editor scene manager + the fly camera |
| `editorrenderstages/` | Editor-only render stages (gizmos) |
| `project/` | `MEditorProjectManager` — opens/prepares projects |
| `publishing/` | `MGamePublisher` (builds a published game), the publish plan (what gets packed) and the two-pane Publish window |
| `editor_utils/` | `MEditorUtilitySubsystem`: undo/redo (entity snapshots + `diff_patch`), internal clipboard, delete; duplication, drag-drop spawning, mesh swapping |
| `helper/` | VS Code / explorer helpers, scene IO |
| `settings/` | `MEditorSettings` |
| `themes/` | ImGui themes |
| `profiling/` | Profiler stats drawing (used by the Profiler window) |
| `audio_helpers/` | Waveform generation for the audio inspector |
| `scriptgraph/` | Empty — placeholder for a future visual scripting graph |

See [Editor (Meteorite)](Editor-Meteorite).

## `src/player/` — MeteorPlayer

| File | What it holds |
|---|---|
| `app/playerapplication.*` | `MPlayerApplication`: startup, package mounting, frame loop |
| `assets/player_asset_manager.*` | `MPlayerAssetManager`: lazy asset loading from a package |

See [Player and Publishing](Player-and-Publishing).

## Where does my new code go?

| You are adding… | Put it in… | Read |
|---|---|---|
| A new entity type (component) | `src/core/engine/<system>/` | [Scene and Entities](Scene-and-Entities#adding-a-new-entity-type) |
| A new asset type | `src/core/engine/<system>/` (asset + importer) | [Asset System](Asset-System#adding-a-new-asset-type) |
| A render pass | `src/core/graphics/core/render-pipeline/stages/<name>/` | [Rendering](Rendering#adding-a-render-stage) |
| A post-process effect | `src/core/graphics/core/render-pipeline/postprocess/effects/` + a shader in `shaders/internal/postprocess/` | [Rendering](Rendering#adding-a-post-effect) |
| A particle module or renderer | `src/core/engine/particles/simulators/` or `renderers/` | [Particles](Particles#adding-a-module) |
| Something editor-only | `src/editor/…` — **never** include editor headers from core | [Conventions and Style](Conventions-and-Style) |
| A custom inspector | `src/editor/editorwindows/inspectordrawer/<system>/` | [Editor (Meteorite)](Editor-Meteorite#custom-inspector-drawers) |
| A menu item | `src/editor/window/menubar/default/<menu>/<item>/` | [Editor (Meteorite)](Editor-Meteorite#menu-bar) |
| An editor window | `src/editor/editorwindows/<name>/` + `EDITOR_REGISTER_SUBWINDOW` | [Editor (Meteorite)](Editor-Meteorite#windows) |
| Something only the player needs | `src/player/` | [Player and Publishing](Player-and-Publishing) |
| Engine data files (shaders, default assets) | `post-build-copy-to-bin/common/meteor_assets/` | [Build System](Build-System) |
| A Lua-visible API | Annotate the C++ header | [Scripting](Scripting#exposing-c-to-lua) |
