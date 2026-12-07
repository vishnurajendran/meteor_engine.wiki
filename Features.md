*Updated December 2026. Details live in the [bible](Home).*

### Core — [Architecture Overview](Architecture-Overview)
- Shared engine (`src/core`, compiled once as `meteor_core`) with separate editor and player applications
- Subsystem registry (assets, render, audio, physics, animation, UI, scripting, domains)
- Engine domains: isolated Lua state for edit vs play
- Object model with compile-time type info, ref-counted entity pointers, thread-safe delegates
- Memory subsystem: MObjects pooled per type (`mnew<T>`), C++ heap and Jolt usage tracking — [Memory Management](Memory-Management)
- Job system: fork-join thread pool and `MParallel::forEach` — [Job System](Job-System)
- Curves and gradients as serialisable field types — [Core Foundations](Core-Foundations#curves-and-gradients)
- Logging with source locations and stack traces, plus a log file per run — [Debugging Tools](Debugging-Tools#log-files); simple profiler with its own editor window

### Scene — [Scene and Entities](Scene-and-Entities)
- Scene tree of spatial entities with deterministic lifecycle (create → awake → start → tick → exit)
- Deferred, safe destruction; enable/disable through the hierarchy
- XML scene files driven by `DECLARE_FIELD`
- Compositions / prefabs with change tracking — [Compositions (Prefabs)](Compositions-Prefabs)

### Rendering — [Rendering](Rendering)
- Hybrid deferred pipeline: clear → prepass (depth/normal/surface) → shadow → skies → opaque → fullscreen lighting → resolve → post (opaque) → transparent → post → composite (+ editor gizmos)
- Linear colour, HDR buffers, sRGB encode at the end
- Ambient, directional, point and spot lights; Blinn-Phong specular (metallic/smoothness); up to 32 dynamic lights in view; light BVH for transparents
- Shadow maps: cascaded directional (up to 4 × 2048), 4 spot, 4 point (cube), with rolling cached updates; filter-aware normal offset
- Normal maps, emission, alpha cutout, double-sided materials
- Transparent materials: forward lit, sorted (stable for concentric shells), alpha or additive blend, optional depth write
- Post-process stack: SSAO, fog (with volumetric sun), depth of field, bloom, FXAA, vignette
- Sprites (cutout or transparent)
- Instanced draws (transparent stage)
- Frustum culling; buffer debug views (scene, albedo, lighting, depth, light mask, normals, surface, emission)
- `.mesl` shader format (sub-shaders on a base shader, standalone, or compute with `#COMPUTE_PASS`); lit, unlit, unlit-colour, toon templates
- Shader globals: game/real time, sin/cos time, frame index, screen size and UV scrolling in every shader — [Rendering](Rendering#shader-globals-meteor_frame_utilsglsl)
- Materials with lit/unlit modes; textures with import settings and DXT compression
- Procedural sky (with day/night cycle driving the sun and ambient) and cubemap skyboxes
- Static meshes via Assimp (glTF, OBJ, FBX) with import scale and pivot; gizmo drawing; thumbnail rendering

### Animation — [Animation](Animation)
- One model importer with `importAs`: Static Mesh, Skeletal Mesh or Animation Only (auto-detected on first import)
- Import settings: scale, pivot, max bone influences, clip sample rate
- `MSkeletalMeshEntity`: default clip, play on start, loop, speed; `playClip` with crossfades (up to 3 clips); additional animation sources with name overrides and per-clip status
- Culling modes: advance time only, pause, always animate
- Bone sockets (a bone drives an entity) and bone controls (an entity drives a bone: override/additive, look-at with max angle, turn speed, blend)
- `onPostAnimate` pose hook and pose API; `onClipFinished`
- Pose evaluation on the job system; GPU compute skinning (variable influences per vertex) with a CPU fallback
- Editor: clip preview and scrubbing in edit mode, skeleton/bounds debug draw, clip table, mesh-entity swap after an import type change

### Game UI — [UI](UI)
- RmlUi 6.1: `.rml` structure, `.rcss` styles, `.muia` widget assets with GUID references
- Lua `WidgetBehaviour`: `onCreate`, `onAddToViewport`, `onRemove`, `onWidgetTick`; `on<event>` attributes call behaviour methods with an `SUIEvent`
- Safe `MUIWidget` / `MUIElement` handles; z-ordered layers; nested widgets
- Font assets (`.ttf`/`.otf`) with family override and fallback; "Meteor Sans" default
- UI first in input order, `isUIConsumingMouse/Keyboard`; keeps running while paused
- Scaling to a reference resolution (`dp` units; constant, match width/height, shrink, expand) — [UI](UI#scaling-and-reference-resolution)
- Hot reload during Play; Create → UI Widget scaffolding; UI debugger in the Scene view

### Input — [Input](Input)
- Keyboard with edge detection
- Mouse position, delta, buttons (incl. side buttons), wheel
- Cursor visibility and Free / Confined / Locked states

### Particles — [Particles](Particles)
- `MParticleEmitter`: fixed pool, rate emission, bursts from code, Point/Square/Circle/Box/Sphere/Cone shapes, Local/Global space, live preview in edit mode
- Playback: play on start, play / pause / stop, looping or one-shot with a duration
- Modules: Velocity (direction, drag), Gravity, Noise, Size / Color / Rotation Over Lifetime — each may run multithreaded
- Sprite (billboard) and Mesh renderers, one instanced draw per emitter, back-to-front sorting; particle materials (shared, hot-reloaded); View / Velocity / Z-axis alignment
- Saved with the scene; inspector with curve and gradient editors; shape gizmo

### Physics — [Physics](Physics)
- Jolt Physics: box, sphere, capsule, cylinder, mesh, convex hull
- Static, dynamic and kinematic bodies; mass, damping, restitution, friction, freeze position/rotation per axis
- Kinematic bodies follow their entity; static bodies are fixed during play
- 32 named layers with a collision matrix and gravity, edited in Project Settings → Physics
- Triggers and collision events (opt-in, per body pair, stable for sleeping bodies) to C++ delegates and Lua callbacks
- Forces with Unity-style modes; raycasts with layer filters (C++)
- Fixed-step simulation with interpolation

### Audio — [Audio](Audio)
- miniaudio: sources and listener, 2D and spatial audio, roll-off, distance range, Doppler
- Streaming or preloaded clips; waveform preview in the editor

### Scripting — [Scripting](Scripting)
- Lua 5.4 behaviours with `onStart/onTick/onFixedTick/onLateTick/onStop` and physics messages
- `CLASS`/`MODULE` declarations, `import()`, class casting, `getScript()`
- Per-entity behaviour tuning in the inspector
- Bindings generated from annotated C++ headers; LuaLS definitions + per-project script index for VS Code
- Compile errors on save; Play blocked while scripts have errors

### Assets — [Asset System](Asset-System)
- GUID-based `.meta` references; path fallback with automatic upgrade
- Importers for scenes, shaders, materials, textures, cubemaps, meshes, audio, Lua, compositions, text, data tables (`.csv`) — [Data Tables](Data-Tables)
- Lazy loading: assets register from their `.meta` and load on first use; unused ones are unloaded again (ref-counted eviction) — [Asset System](Asset-System#two-step-loading)
- Reference map: which asset uses which, from GUIDs and paths in files and scripts — [Asset System](Asset-System#reference-map-editor)
- Asset sources: folders, routed engine/project folders, packages
- Background file watcher with hot reload and dependency rebuilds
- Create-menu templates (engine and per-project)

### Editor — [Editor (Meteorite)](Editor-Meteorite)
- Docking ImGui editor with themes and a splash screen; closable windows, Window menu, saved/switchable layouts (autosaved per project)
- Scene view: fly camera, ImGuizmo move/rotate/scale (Q/W/E), selection, drag-and-drop spawning
- Hierarchy: search, rename, drag reparent/reorder, context menu
- Undo / redo (up to 256 steps) for inspector edits, gizmo drags, add, delete, reparent, paste — [Editor](Editor-Meteorite#undo-and-redo)
- Cut / copy / paste (also as child) and delete entities through an internal clipboard
- Project Settings (Physics, UI, Engine, Product) and Editor Settings (General, About) windows — [Editor](Editor-Meteorite#settings-windows)
- References window: an imnodes graph of what an asset uses and what uses it
- Table Editor for `.csv` data tables
- Inspector with per-type drawers (incl. sprite, post-process stack, particle emitter) and a shared field-row layout; asset inspector (materials incl. render/blend mode, mesh import scale and pivot)
- Asset browser: tree, grid/list, thumbnails, search, create, rename, delete
- Console with filters and stack traces
- Memory window: pool, heap and Jolt usage, live objects per type
- Profiler window: per-key frame times and graphs
- Play mode with scene snapshot and isolated script domain
- Project management: `.mtproj`, launcher, VS Code integration

### Publishing — [Player and Publishing](Player-and-Publishing)
- Two-pane Publish window (Basic, Scenes, Assets, Packaging, Summary with checks) with a blocking progress popup and cancel
- Packs only what the ticked scenes need (via the reference map), plus always-pack folders; or everything
- `.manifest` + `.pak` package format with build-id checks and core assets
- Lazy asset loading in the player
- Read-only embedded project settings; editable `PlayerSettings.xml` (resolution, fps, fullscreen); the game renders at a fixed resolution however the window is sized
- Runtime DLLs (incl. the GCC runtime) shipped with the game
