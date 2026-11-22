
Back to [Home](Home) · Prev: [Repository Layout](Repository-Layout) · Next: [Core Foundations](Core-Foundations)

## The big picture

```mermaid
flowchart TB
    subgraph programs["Programs"]
        direction LR
        ED["<b>Meteorite</b><br/>editor<br/><i>MEditorApplication</i>"]:::editor
        PL["<b>MeteorPlayer</b><br/>runtime<br/><i>MPlayerApplication</i>"]:::app
    end

    APP(["<b>MApplication</b><br/>frame loop"]):::core
    REG{{"<b>MEngineSubsystemRegistry</b><br/>lookup by interface type"}}:::core

    subgraph engine["src/core — shared engine subsystems"]
        direction LR
        subgraph world["World"]
            direction TB
            SCN["Scene manager<br/>MScene + entities"]:::sub
            ANI["Animation<br/>poses + skinning"]:::sub
            UIV["Game UI<br/>viewports + widgets"]:::sub
        end
        subgraph content["Content"]
            direction TB
            AST["Asset manager"]:::data
            SRCE[("IAssetSource<br/>folder / package")]:::data
        end
        subgraph runtime["Runtime services"]
            direction TB
            RND["Render pipeline"]:::sub
            PHY["Physics"]:::sub
            AUD["Audio"]:::sub
        end
        subgraph script["Scripting"]
            direction TB
            LUA["Lua scripting"]:::sub
            DOM["Engine domains<br/>edit / play VMs"]:::sub
        end
    end

    subgraph libs["Third-party libraries"]
        direction LR
        GL["OpenGL 4.6"]:::ext
        JOLT["Jolt"]:::ext
        MA["miniaudio"]:::ext
        SOL["Lua 5.4 + sol2"]:::ext
        RMLUI["RmlUi"]:::ext
    end

    ED --> APP
    PL --> APP
    APP --> REG
    REG --> engine
    SCN --> AST
    AST --- SRCE
    ANI -. skinned buffers .-> RND
    LUA -. one VM per domain .- DOM
    RND --> GL
    PHY --> JOLT
    AUD --> MA
    LUA --> SOL
    UIV --> RMLUI

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style programs fill:transparent,stroke:#8c959f,stroke-dasharray:4 3
    style engine fill:transparent,stroke:#4a90d9,stroke-width:2px
    style world fill:transparent,stroke:#3fa75a,stroke-dasharray:3 3
    style content fill:transparent,stroke:#e0952a,stroke-dasharray:3 3
    style runtime fill:transparent,stroke:#3fa75a,stroke-dasharray:3 3
    style script fill:transparent,stroke:#3fa75a,stroke-dasharray:3 3
    style libs fill:transparent,stroke:#9467d6,stroke-dasharray:4 3
```

**Diagram colours** (used across this wiki): dark blue = applications and entry points, light blue = engine core, green = subsystems and render stages, amber = assets and data, purple = third-party libraries, red = editor-only, yellow = per-frame hot paths, grey = plain steps.

- **`src/core`** is the engine. It knows nothing about the editor.
- **`MApplication`** is the abstract application. The editor and the player each implement it.
- **Subsystems** (asset manager, renderer, physics, audio, scripting, domains, scene manager) are created by the application and looked up through `MEngineSubsystemRegistry` by interface type. The scene manager is registered under its own type: `getSubsystem<MSceneManager>()`.

> **The one hard rule**
>
> Code in `src/core` must never include anything from `src/editor`. The editor extends core by subclassing (e.g. `MEditorAssetManager : MAssetManager`, `MEditorSceneManager : MSceneManager`) and by registering things (render stages, menu items, inspector drawers).

## Entry point

`src/main.cpp` is shared by both programs. The application is chosen at link time: each program defines `getAppInstance()` behind `EDITOR_APPLICATION` / `PLAYER_APPLICATION`.

```cpp
int main(int argc, char** argv) {
    SMeteorPaths::initialise(argc, argv);   // ENGINE_PATH / PROJECT_PATH, cd into project
    MObjectPtr appInst = getAppInstance();
    MEngineSubsystemRegistry::init();       // registers the memory subsystem first
    appInst->initialise();
    while (appInst->isRunning()) appInst->run();
    appInst->cleanup();
    MEngineSubsystemRegistry::cleanup();    // cleanup() + delete every subsystem
}
```

`SMeteorPaths::initialise` decides two roots ([Core Foundations](Core-Foundations#paths)):
- **ENGINE_PATH**: folder of the running executable (engine data: `meteor_assets/`, templates, Lua modules)
- **PROJECT_PATH**: folder of the `.mtproj`; also becomes the **working directory**, so relative paths resolve inside the project.

## Application state

`MApplication` exposes three flags. Many systems check them:

| Query | Meaning | Editor | Player |
|---|---|---|---|
| `isSimulating()` | Scripts, physics and audio are live | Only between Play and Stop | Always |
| `isPlaying()` | Actively playing (not paused) | Simulating and not paused | Unless `pause(true)` |
| `isPaused()` | Simulation paused | Pause state | `pause(true)` |

Scripts only run while `isSimulating()` is true (`MSpatialEntity::scriptStart/scriptTick`). In the editor, scenes still `update()` while stopped. That is how editor previews (lights moving, gizmos, physics bodies following entities) work without running game code.

## Editor startup

1. `MEditorProjectManager::prepare()` — read `.mtproj`, create folders, sync engine Lua data, write `.vscode/settings.json`, seed `imgui.ini` (now unused).
2. Load settings: `MEditorSettings` from `.engine_data/settings/EditorSettings.xml`, physics layers from `.engine_data/settings/PhysicsSettings.xml`.
3. Register subsystems: `MEditorAssetManager`, `MRenderPipelineManager` (not auto-initialised), `MMiniAudioEngineSubsystem`, `MJoltPhysicsEngine`, `MAnimationSubsystem`, `MViewportSubsystem`, `MEngineDomainSubsystem`, `MLuaScriptingEngineSubsystem`, `MEditorSimulationManagerSubsystem` (initialised later).
4. Show the splash screen on a thread; create `MImGuiWindow`.
5. `loadPrerequisites()`:
   - project asset source → `assetManager->refresh()` (imports **every** asset)
   - `pipelineManager->init()` + the editor's `MGizmoStage`
   - `MEditorSceneManager` created and registered
   - simulation manager initialised
6. `MEditorSubWindowRegistry::init()`: create every registered editor window, add the Window menu entries, restore the session (or default) layout. Then build the menu bar.
7. Load the last opened scene (or the project's startup scene).

## Player startup

1. Try to mount a package: `MPackagedAssetManager::loadManifest(engineRoot)`. If there is no `.manifest`, run in development mode.
2. Settings: engine settings start from defaults. Project settings (render + physics) come from the manifest, or from the project's `EditorSettings.xml` in development. Then `PlayerSettings.xml` (resolution, fps, fullscreen) is applied.
3. Create the `MWindow` (fullscreen if requested).
4. Register subsystems: `MPlayerAssetManager` (given the package straight away, if any), render pipeline, audio, physics, animation, game UI (`MViewportSubsystem`), domains, scripting, and last `MSceneManager` (its `init()` opens an empty scene).
5. The asset manager `refresh()`es. Packaged: nothing is imported yet. Development: everything is imported.
6. Pipeline initialised, startup scene loaded.

See [Player and Publishing](Player-and-Publishing).

## The frame

### Player frame

```mermaid
flowchart LR
    A(["<b>startFrame</b><br/>dt since last frame"]):::step
    EV["<b>Window events</b><br/>game UI first"]:::step
    PL["<b>Pending scene load</b><br/>processPendingLoad"]:::step
    B["<b>Cursor lock + input poll</b><br/>or releaseAll<br/>when unfocused"]:::step

    subgraph fixed["tickPhysics — 0..n fixed steps (not while paused)"]
        direction TB
        F1["scene fixedUpdate<br/><i>onFixedTick</i>"]:::sub
        F2["physics tick<br/>Jolt step + contacts"]:::sub
        F3["scene postPhysicsStep"]:::sub
        F1 --> F2 --> F3
        F3 -. next step .-> F1
    end

    I["interpolatePhysics<br/>(alpha)"]:::sub
    D["<b>scene update</b><br/><i>onTick</i>"]:::core
    AN["<b>animation update</b><br/>poses, sockets, skinning<br/><i>onPostAnimate</i>"]:::hot
    E["<b>scene lateUpdate</b><br/><i>onLateTick</i>"]:::core
    U["<b>UI update</b><br/><i>onWidgetTick</i>, layout"]:::hot
    W(["<b>MWindow::update</b><br/>render pipeline incl. UI stage,<br/>display, sleep"]):::app

    A --> EV --> PL --> B --> fixed --> I --> D --> AN --> E --> U --> W
    W -. next frame .-> A

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style fixed fill:transparent,stroke:#3fa75a,stroke-width:1.5px,stroke-dasharray:4 3
```

`tickPhysics` runs zero or more fixed steps (rate from `physicsTickRate`, accumulator capped at 0.2 s). Each step:

1. `scene->fixedUpdate(step)` — scripts' `onFixedTick`
2. `physics->tick(step)` — Jolt steps, then queued contacts are dispatched
3. `scene->postPhysicsStep(step)` — collision bodies record the new pose

After the last step, `scene->interpolatePhysics(alpha)` blends each body between its last two poses, so rendering is smooth at any frame rate.

**Before physics:** window events are handled first so the game UI gets input before gameplay ([UI](UI#the-frame)); then a scene change a script asked for last frame is applied (`processPendingLoad`); then the cursor lock is updated and input is polled ([Input](Input)).

**After `lateUpdate`:** `MViewportSubsystem::update(dt)` runs widget ticks and RmlUi layout; the UI is drawn by the pipeline's last stage.

**While paused:** physics, `update` and `lateUpdate` are skipped. Animation keeps evaluating (its clocks stop on their own) and the UI keeps running, so a pause menu works.

Between the scene's `update` and `lateUpdate`, the application calls `MAnimationSubsystem::update(dt)` directly (like physics, the subsystem doesn't tick itself). A `playClip` from `onTick` therefore shows the same frame, and `onLateTick` sees this frame's bones. See [Animation](Animation#the-animation-frame).

### Editor frame

Same order (pending scene load, physics, scene, animation, UI update), but physics only ticks while simulating. Animation always updates, so edit-mode clip previews, sockets and bone controls work while stopped. Input differs: the editor polls from its ImGui window, and window events reach the game UI through the Scene view at the end of the previous frame. Then:

- `assetManager->tickHotReload()` — drain file-watcher events, render one thumbnail
- `projectManager.syncScriptIndex()` — rewrite the VS Code Lua index if scripts changed
- script refresh: the editor domain recompiles changed scripts within an 8 ms budget per frame
- `window->update()` → render pipeline (via the window's graphics callback), then ImGui (menus, popups, dock space, sub-windows, overlays), display, frame-rate sleep

While a publish runs, hot reload, script index sync, script refresh, shortcuts and Play are all paused ([Player and Publishing](Player-and-Publishing#publishing-from-the-editor)).

## Subsystems at a glance

| Interface | Implementation | Owns |
|---|---|---|
| `IAssetManagerSubsystem` | `MAssetManager` → `MEditorAssetManager` / `MPlayerAssetManager` | Every loaded asset, the asset source |
| `IRenderPipelineManagerSubsystem` | `MRenderPipelineManager` | The main `MRenderPipeline` |
| `IPhysicsEngineSubsystem` | `MJoltPhysicsEngine` | Jolt world, bodies, contact listener |
| `IAudioEngineSubsystem` | `MMiniAudioEngineSubsystem` | `ma_engine`, sources, listeners, clips |
| `IScriptingEngineSubsystem` | `MLuaScriptingEngineSubsystem` | Front door; Lua VMs live in domains |
| `MEngineDomainSubsystem` | itself | Stack of domains (script contexts) |
| `MEditorSimulationManagerSubsystem` | itself (editor) | Play/Stop: scene snapshot + runtime domain |
| `MJobSystem` | itself | Worker threads for data-parallel loops ([Job System](Job-System)) |
| `MAnimationSubsystem` | itself | Skeletal animation instance pool, pose evaluation, skinning backend ([Animation](Animation)) |
| `MViewportSubsystem` | itself | RmlUi, viewports, live widgets, fonts for the game UI ([UI](UI)) |

Details: [Subsystems and Domains](Subsystems-and-Domains).

## Global singletons and statics

Meteor uses static registries widely. Knowing them saves a lot of searching:

| Static | What it holds | Where |
|---|---|---|
| `MApplication::getAppInstance()` | The running app | `core/application` |
| `MEngineSubsystemRegistry` | Subsystems by interface type | `core/engine/subsystem` |
| `MEngineStatics` | Loaded engine / player / physics-layer settings | `core/engine/engine_statics.h` |
| `MAssetSources::getActive()` | Shortcut to the asset manager's active `IAssetSource` (thread-safe `shared_ptr`) | `assetmanagement/source` |
| `MAssetImporter::getImporters()` | Every registered importer | `assetmanagement/assetmanager` |
| `MEntityTypeRegistry::get()` | Entity factories by type name/hash | `core/engine/entities` |
| `MLuaScriptRegistry` | Every Lua script asset by full name | `scripting/lua` |
| `MLogger::onLog()` | Log event | `core/utils/logger.h` |
| Editor: `MEditorApplication::SelectedObject` | The current selection | `editor/app` |
| Editor: `MMenubarTreeNode`, `MInspectorDrawer`, `MShortcutListener` | Menu items, drawers, shortcuts | `editor/window`, `editorwindows` |

Most of these register themselves at static-initialisation time with the `static bool registered = []{ ... }();` idiom ([Conventions and Style](Conventions-and-Style#self-registration)).

## Threading model

Meteor is **mostly single-threaded**. The main thread runs the scene, scripts, rendering, the editor UI and asset imports. Big data-parallel loops (particle modules, animation poses) can fan out to the job system's workers *within* a call and come back before it returns. Other threads:

| Thread | Does | Talks to main thread through |
|---|---|---|
| `MJobSystem` workers (cores − 1) | Chunks of `MParallel::forEach` loops (particle modules, animation pose evaluation, CPU skinning) | Fork-join: the caller blocks until every chunk is done ([Job System](Job-System)) |
| Jolt job system | Physics solve + contact callbacks | `MContactListener` queues events; dispatched on main thread after `Update()` |
| miniaudio job threads | Audio decoding/streaming | Reads bytes through `MAssetSources::getActive()` (thread-safe sources, one stream per file) |
| Asset watcher (editor) | Polls the file system every second | `drainEvents()` once per frame |
| Splash screen (editor) | Startup splash | joined after init |
| Publisher (editor) | Builds a published game | Atomics + mutex; log lines are queued and printed on the main thread |

> **Rules**
>
> - `MLogger` is **not** thread-safe for its subscribers. The console window appends to a vector. Off the main thread, queue messages instead of logging (see `MGamePublisher`).
> - Asset sources are safe to read from any thread. The asset manager is **not**: never `getAsset` off the main thread.
> - Delegates (`TMulticastDelegate`) are thread-safe, but listeners run on the broadcasting thread.
> - Job-system tasks touch only their own items: no Lua, scene, GL, logging, `mnew` or `MObjectPtr` inside them.

## Profiling

`START_PROFILING_SAMPLE(key)` / `STOP_PROFILING_SAMPLE(key)` time a block and store the last duration in `MSimpleProfiler`. The editor shows them in the **Profiler** window (Window → Debug → Profiler, `MEditorProfilerWindow`): each key's time this frame plus a graph of recent frames, grouped by category. History is only recorded while the window is drawn. (Until November 2026 this was a scene-view overlay.) Default keys are in `core/profiling/default_profile_keys.h` and `editor/profiling/editor_profile_keys.h`.

## Strengths and weaknesses of this architecture

**Strengths**
- Engine/editor separation is real and enforced by the folder structure and build.
- Interfaces in front of every third-party library (physics, audio, scripting, asset source) keep Jolt/miniaudio/Lua/packaging swappable and contained.
- Self-registration makes adding importers, entity types, menu items and drawers a one-file change.
- Fixed-step physics with interpolation is correct by construction.

**Weaknesses**
- Many global statics make ownership and initialisation order implicit, and unit testing hard.
- Mixed ownership: entities are ref-counted through `MObjectPtr`, assets and most other objects are raw pointers. (Allocation itself is centralised: MObjects come from the memory subsystem's pools — [Memory Management](Memory-Management).)
- Frame timing: `MApplication::startFrame()` sets `deltaTime` to the wall-clock time (`std::chrono::steady_clock`) since the previous frame started, so work, the frame-limit sleep and vsync all count. It is 0 on the first frame and capped at `MAX_DELTA_TIME` (0.25 s), so a breakpoint or a window drag doesn't make the fixed-step physics loop catch up on seconds at once.
- Windows-only in practice (WPF launcher, `windows.h` in the editor, win-x64 binding generator).
