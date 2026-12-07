# Meteor Engine

Meteor is an experimental 3D game engine and editor written in **C++20** on **OpenGL 4.6**. It started as a learning project about how engines work under the hood — render pipelines, asset pipelines, physics and scripting integration, multithreading and editor tooling — and now covers the whole loop: build a game in the **Meteorite** editor, script it in **Lua**, and **publish** a standalone build that runs on **MeteorPlayer**.

This wiki is both the **getting-started guide** and the **tech bible**: how to build and use the engine, and how every part of it works inside.

> **Still experimental**
>
> Breaking changes are expected, and some systems a typical game needs (gamepad input, input mapping, a character controller) are still missing. See the [Roadmap](Roadmap).

![Meteorite editor](https://i.postimg.cc/BnStPZv6/Screenshot-2026-11-10-005517.png)

## Where things stand (December 2026)

Editor, player, rendering, particles, physics, audio, Lua scripting, compositions (prefabs), publishing, skeletal animation and game UI (RmlUi) all work end to end. New since late November:
- **Editor:** undo/redo, internal copy/cut/paste, Project and Editor Settings windows, a splash screen, Q/W/E gizmo keys, a References window, and a two-pane **Publish** window.
- **Assets:** lazy loading in the editor, a project-wide **reference map**, unloading of unused assets (ref-counted eviction), and **data tables** (`.csv`) with a Table Editor.
- **Publishing:** packs only what the chosen scenes need, plus always-packed folders. Fixed render resolution from Player Settings.
- **Runtime:** particle materials and play/pause/stop, physics freeze axes, kinematic bodies that follow their entity and per-pair contact events, UI scaling to a reference resolution, shader time/scroll globals, and log files.
- **Build:** a shared core library, precompiled headers and sharded bindings for much faster builds. The tools now use .NET 10.

| Area | Status |
|---|---|
| Editor (Meteorite) | Yes: Docking UI, scene view + gizmos + buffer views, hierarchy, inspectors, asset browser with thumbnails, console, memory and profiler windows, UI debugger, play mode, hot reload, templates, compositions, undo/redo, settings windows, references graph, table editor, publishing |
| Rendering | Yes: Hybrid deferred pipeline, linear HDR, ambient/directional/point/spot lights (32 in view), cascaded + cached shadows, normal maps, emission, cutout, transparents, post-processing (SSAO, fog + volumetrics, DOF, bloom, FXAA, vignette), sprites, procedural + cubemap skies, `.mesl` draw and compute shaders with time/scroll globals; missing: tonemapping, PBR |
| Animation | Yes: Skeletal meshes, animation-only files, crossfades, culling modes, bone sockets, bone controls (look-at), `onPostAnimate` pose hook, GPU compute skinning with CPU fallback, edit-mode preview; missing: state machine, blend trees, root motion, retargeting, IK |
| Particles | Yes: CPU-simulated, GPU-instanced emitters, 6 shapes, modules, sprite and mesh renderers with particle materials and alignment, play/pause/stop, looping/duration, curve/gradient editors, multithreaded modules; missing: timed bursts, collisions, GPU simulation |
| Physics (Jolt) | Yes: 6 shapes, static/dynamic/kinematic, freeze axes, layers + matrix (Project Settings), triggers, per-pair collision events, forces, raycasts (C++); missing: compound shapes, joints, character controller |
| Audio (miniaudio) | Yes: 2D/3D sources, listener, streaming/preload, Doppler; missing: mixer, effects |
| Scripting (Lua 5.4) | Yes: Behaviours and widget behaviours, lifecycle + physics + animation + UI callbacks, `import`, casting, per-entity tuning, generated bindings + VS Code autocomplete |
| Assets | Yes: GUID `.meta` references, importers, hot reload, dependency rebuilds, one model importer with Static / Skeletal / Animation-only modes, lazy loading, reference map, ref-counted eviction, data tables (`.csv`) |
| Prefabs | Yes: Compositions (`.comp`) with sync/modified/out-of-date tracking |
| Publishing | Yes: Packaged builds (`.manifest` + `.pak`) holding only what the chosen scenes reference, lazy loading, embedded read-only settings, player settings incl. fullscreen and fixed render resolution, runtime DLLs included |
| Input | Yes: Keyboard, mouse (position, delta, buttons, wheel), cursor visibility and lock, UI-consumption queries; missing: gamepads, action mapping |
| Game UI (RmlUi) | Yes: `.muia` widgets (`.rml` + `.rcss` + Lua `WidgetBehaviour`), nested widgets, events, fonts, z-ordered layers, scaling to a reference resolution, hot reload, pause-friendly, UI debugger; missing: world-space UI, multiple viewports |
| Plugins, networking | No: Not started |

Full lists: [Features](Features) · [Roadmap](Roadmap).

## Getting started in five minutes

1. Install **MSYS2 UCRT64** (`gcc`, `cmake`, `ninja`), **Git** and the **.NET 10 SDK** (binding generator — required; launcher).
2. Build:
   ```sh
   git clone https://github.com/vishnurajendran/meteor_engine.git
   cd meteor_engine
   cmake -S . -B cmake-build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
   cmake --build cmake-build-debug
   ```
3. Run `bin/MeteorLauncher.exe`, create a project, and the editor opens it.
4. Follow the [Editor Guide](Guide-Editor), then the [Scripting Guide](Guide-Scripting).

Details, options and troubleshooting: **[Getting Started](Getting-Started)**.

## User guides — how to make a game

- [Editor Guide](Guide-Editor) — projects, the editor, building a scene, play mode
- [Scripting Guide](Guide-Scripting) — writing Lua behaviours
- [Materials and Shaders Guide](Guide-Materials-and-Shaders) — making things look right
- [Physics Guide](Guide-Physics) — collision bodies, triggers, forces
- [Publishing Guide](Guide-Publishing) — shipping a build
- [Particles Guide](Guide-Particles) — fire, smoke, sparks
- [Animation Guide](Guide-Animation) — importing characters, playing clips, sockets, look-at
- [UI Guide](Guide-UI) — HUDs and menus with widgets

## Tech bible — how the engine is built

If you are new to the code, read the first three in order, then jump to whatever module you are touching.

**Start here**
1. [Getting Started](Getting-Started) — toolchain, building, running, first project
2. [Repository Layout](Repository-Layout) — what lives where, and where new code goes
3. [Architecture Overview](Architecture-Overview) — the programs, the frame loop, subsystems, threading

**Foundations**
- [Core Foundations](Core-Foundations) — object model, type info, strings, delegates, logging, paths, serialisation, curves
- [Subsystems and Domains](Subsystems-and-Domains) — the service registry and edit/play isolation
- [Memory Management](Memory-Management) — `mnew`, the pooled allocator, memory tracking
- [Job System](Job-System) — the thread pool and `MParallel::forEach`

**Runtime modules**
- [Scene and Entities](Scene-and-Entities) — scenes, spatial entities, lifecycle, scene files
- [Asset System](Asset-System) — assets, importers, GUIDs, handles, sources, hot reload, lazy loading, reference map, eviction
- [Data Tables](Data-Tables) — `.csv` data assets and the Table Editor
- [Rendering](Rendering) — pipeline, stages, lighting, shadows, transparents, post-processing, sprites, shaders, materials
- [Animation](Animation) — skeletal meshes, clips, playback, sockets, bone controls, skinning
- [Particles](Particles) — emitters, modules, instanced particle rendering
- [UI](UI) — RmlUi game UI: widgets, viewports, behaviours, fonts
- [Physics](Physics) — Jolt integration, bodies, layers, contacts, raycasts
- [Audio](Audio) — miniaudio integration, sources, listeners, clips
- [Scripting](Scripting) — Lua runtime, classes, import, bindings, the generator
- [Compositions (Prefabs)](Compositions-Prefabs) — `.comp` assets and instances
- [Input](Input) — keyboard, mouse and cursor
- [Settings and Project Files](Settings-and-Project-Files) — engine, editor, player, physics settings, settings windows; `.mtproj`

**Applications and tooling**
- [Editor (Meteorite)](Editor-Meteorite) — windows, layouts, inspectors, menus, undo/redo, settings windows, play mode, project management
- [Debugging Tools](Debugging-Tools) — buffer views, Profiler window, Memory window, UI debugger, log files
- [Player and Publishing](Player-and-Publishing) — the Publish window, what gets packed, the `.manifest`/`.pak` format, lazy loading, render resolution
- [Tools](Tools) — Lua binding generator, project launcher
- [Build System](Build-System) — CMake, dependencies, shared core, precompiled headers, code generation, runtime DLLs

**Reference**
- [File Format Reference](File-Format-Reference) — every file format Meteor reads or writes
- [Conventions and Style](Conventions-and-Style) — naming, macros, threading rules, logging
- [Glossary](Glossary)

## Tech stack

| Category | Technology |
|---|---|
| Language | C++20 (MinGW-w64 GCC, MSYS2 UCRT64) |
| Rendering | OpenGL 4.6, GLEW, GLM, stb |
| Windowing / input | SFML 3 |
| Editor UI | Dear ImGui (docking), ImGui-SFML, ImGuizmo, ImGuiFileDialog, imnodes |
| Undo history | diff-match-patch (C++ STL port) |
| Game UI | RmlUi 6.1 (FreeType from SFML) |
| Physics | Jolt Physics 5.5 |
| Audio | miniaudio 0.11 |
| Scripting | Lua 5.4 + sol2 3.3 |
| Model loading | Assimp 6 (glTF, OBJ, FBX) |
| Serialisation | pugixml, [Serialized Class](https://github.com/vishnurajendran/serialized_class) |
| Logging | spdlog |
| Tooling | .NET 10 (binding generator with libclang; WPF launcher) |

## Goals

Meteor is primarily a **learning and experimentation** project, focused on a modular rendering architecture, clean separation between engine and editor, a scalable asset pipeline and a tooling-first workflow. Performance and memory use are not fully optimised yet, and APIs change as systems are rewritten.

*This wiki documents the engine as of 6 December 2026: `master` after PR #30, plus the `bug-fixes` branch up to commit `cde6cc9` (lazy loading, reference map, eviction, the new Publish window, fixed render resolution).*
