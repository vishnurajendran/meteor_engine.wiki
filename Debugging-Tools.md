
Back to [Home](Home) · Prev: [Editor (Meteorite)](Editor-Meteorite) · Next: [Player and Publishing](Player-and-Publishing)

The editor has built-in tools for finding out what the engine is doing: **buffer views** in the Scene view (what each render pass wrote), the **Profiler** window (where frame time goes), the **Memory** window (what is allocated) and the **UI debugger** (the game UI's elements and events). Both the editor and published games also write **log files**. This page covers how to use each one and how they work inside.

```mermaid
flowchart LR
    subgraph render["Rendering"]
        direction TB
        BUF[("Pipeline buffers<br/>depth, normals, surface,<br/>albedo, lights, emission, scene")]:::data
        CMP["<b>MCompositeStage</b><br/>debugView"]:::sub
        BUF --> CMP
    end
    subgraph timing["Timing"]
        direction TB
        MAC["START / STOP_PROFILING_SAMPLE<br/>recordTimes"]:::step
        PRF[("<b>MSimpleProfiler</b><br/>key → last ms")]:::data
        MAC --> PRF
    end
    subgraph memory["Memory"]
        direction TB
        POOL["Object pool<br/><i>mnew</i>"]:::core
        EXT["External reporters<br/>C++ heap, Jolt"]:::ext
        MEM[("<b>IMemoryManagementSubsystem</b><br/>getStats, getExternalUsage")]:::data
        POOL --> MEM
        EXT --> MEM
    end
    SV(["<b>Scene view</b><br/>buffer dropdown"]):::editor
    PW(["<b>Profiler window</b><br/>Window → Debug → Profiler"]):::editor
    MW(["<b>Memory window</b><br/>Window → Debug → Memory"]):::editor
    SV -->|sets| CMP
    PRF --> PW
    MEM --> MW

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style render fill:transparent,stroke:#3fa75a,stroke-dasharray:4 3
    style timing fill:transparent,stroke:#bf8700,stroke-dasharray:4 3
    style memory fill:transparent,stroke:#4a90d9,stroke-dasharray:4 3
```

## Buffer views

Meteor's renderer is a hybrid deferred pipeline: the prepass and opaque passes write several full-screen buffers that the lighting pass then combines ([Rendering](Rendering#buffers)). A buffer view shows one of those buffers in the Scene view instead of the finished image, which is the quickest way to see whether a problem comes from geometry, materials, lighting or post-processing.

### Using them

The dropdown on the right of the Scene view toolbar (next to **Gizmos On/Off**) lists the views. Pick one and the viewport shows that buffer, live, in edit mode and in Play. Pick **Final** to go back.

| View | Buffer | What you see | Use it to check |
|---|---|---|---|
| **Final** | — | The normal image: the scene with post-processing, encoded to sRGB, plus gizmos | — |
| **Scene (HDR)** | `BUFFER_SCENE` | The lit linear HDR image including transparents, before the final encode. Values above 1 clip to white | Transparents and post effects before the composite |
| **Opaque** | `BUFFER_OPAQUE` | Unlit albedo of opaque geometry and skies | Textures and colours, with lighting taken out |
| **Lighting** | `BUFFER_LIGHTS` (rgb) | Light arriving at each pixel, without albedo | Light ranges, shadows, dark or blown-out areas |
| **Depth** | `BUFFER_DEPTH` | Prepass depth: near = white, far = black, contrast boosted (`pow(d, 128)`, since raw depth is mostly above 0.99) | Missing or extra geometry in the prepass, near/far planes |
| **Light Mask** | `BUFFER_LIGHTS` (alpha) | White where a pixel is lit, black where it is unlit | Materials that should or shouldn't be lit |
| **Normals** | `BUFFER_NORMAL` | View-space normals remapped from −1..1 to 0..1, normal maps applied. Black where nothing was drawn | Normal maps, flipped faces, double-sided materials |
| **Surface** | `BUFFER_SURFACE` | Raw data: red = metallic, green = smoothness, blue = lit flag | Material metallic/smoothness values |
| **Emission** | `BUFFER_EMISSION` | Material emission (added after lighting, so never shadowed) | Glowing materials, bloom sources |

Colour buffers (Scene, Opaque, Lighting, Emission) are linear, so they are sRGB-encoded for display. Depth, Light Mask, Normals and Surface are data and are shown as they are.

### How they work

- `EBufferDebugView` and `MCompositeStage::debugView` (`graphics/core/render-pipeline/stages/composite/composite_stage.h`). The Scene view's toolbar combo writes the static `debugView`; the default is `Final`.
- In `MCompositeStage::render`, when `debugView` isn't `Final` the stage skips the normal composite and calls `renderDebugView`: it looks up the buffer in the pipeline's buffer registry, binds its texture and draws a fullscreen quad with a small built-in shader (`buildDebugShader`). A uniform `uMode` picks the decoding: colour (sRGB encode), depth (power curve, inverted), alpha as grey, view normals, or raw data.
- Because `debugView` is a static on the composite stage, it applies to every pipeline that has a composite stage, not only the Scene view's.
- A buffer that doesn't exist in the pipeline (texture handle 0) draws nothing.

**Adding a view:** add an entry before `COUNT` in `EBufferDebugView`, a `case` in `renderDebugView` that picks the buffer and `uMode` (add a mode to `k_debugFrag` if none fits), and its label to `viewNames` in `MEditorSceneViewWindow` (same order as the enum).

## Profiler window

**Window → Debug → Profiler** (`MEditorProfilerWindow`). It replaced the old "Stats On/Off" overlay in the Scene view in November 2026.

### Reading it

- Every profiling key is listed with its time **this frame** in milliseconds and a line graph of its **last 128 samples**.
- Keys are grouped under collapsible headers by the part before the first dot: `Animation.Update` goes under **Animation**.
- The time is coloured against frame budgets: **green** up to 8.33 ms (120 fps), **yellow** up to 16.67 ms (60 fps), **red** above.
- Each graph scales to its own recent minimum and maximum, so compare the numbers, not the heights of two graphs.
- History is only recorded **while the window is drawn**: close it or hide its tab and the graphs stop; they pick up again when it's shown.

### Keys that exist today

| Key | What it times | Where |
|---|---|---|
| `Application.Run` | The whole frame's `run()` | editor app |
| `Application.PhysicsUpdate` | All fixed physics steps this frame | editor and player apps |
| `Application.SceneFixedUpdate` | Scene `fixedUpdate` (scripts' `onFixedTick`) | editor and player apps |
| `Application.SceneUpdate` | Scene update, animation and lateUpdate | editor and player apps |
| `Application.Render` | The editor's graphics callback (render pipeline) | editor window |
| `RenderPipeline.PreRender` / `.Render` / `.PostRender` | The three phases of the render pipeline | `render_pipeline.cpp` |
| `Animation.Update` | `MAnimationSubsystem::update` | animation subsystem |
| `Animation.Skinning` | CPU side of skinning (upload + dispatch) | animation subsystem |
| `Animation.SkinningGPU` | GPU time of compute skinning, from a timer query (reported a frame or two late) | `MGpuSkinningBackend` |
| `UI.Update` / `UI.Render` | Game UI update and draw | UI viewport subsystem ([UI](UI)) |
| `Editor.ImGui.Draw` | Drawing the editor's ImGui windows | editor |

### How it works

- `MSimpleProfiler` (`core/profiling/simple_profiler/`) is a static `std::map<SString, float>` of key → **last duration in ms**. It keeps no history; `recordTimes(key, ms)` overwrites.
- `START_PROFILING_SAMPLE(key)` opens a scope and takes a `high_resolution_clock` time; `STOP_PROFILING_SAMPLE(key)` measures and records, then closes the scope. The pair must be in the same block, and variables declared between them are scoped inside it.
- Keys are strings. Shared ones are constants in `core/profiling/default_profile_keys.h` (`DefaultProfileKeys`) and `editor/profiling/editor_profile_keys.h` (`EditorProfileKeys`); a literal like `"Animation.Update"` works too. Use `Category.Name` so the window groups it.
- Values that aren't CPU scope times (like GPU timer results) can be pushed with `MSimpleProfiler::recordTimes` directly.
- `MProfilerStatsDisplayer` (`editor/profiling/`) keeps a ring buffer (`SProfilerHistory`, `PROFILER_HISTORY_SIZE = 128`) per key, samples `MSimpleProfiler` once each time it draws, and draws the headers, numbers and graphs with the ImGui draw list. `MEditorProfilerWindow` (`editor/editorwindows/profiler/`) just hosts it.

```cpp
#include "core/profiling/profiler.h"

void MMySystem::update(float dt)
{
    START_PROFILING_SAMPLE("MySystem.Update")
    // ... work ...
    STOP_PROFILING_SAMPLE("MySystem.Update")
}
```

**Limits:** one sample per key per frame (a key timed twice in a frame shows the last one), main-thread scopes only (the map isn't thread-safe), and no export or capture-to-file. The player records the keys it runs through too, but has no UI to show them.

## Memory window

**Window → Debug → Memory** (`MEditorMemoryWindow`, `editor/editorwindows/memory/`). Not in the default layout; open it from the menu and dock it anywhere.

### Reading it

One table with **Name**, **Count** and **Bytes**, refreshed every **0.5 s**:

| Row | What it counts |
|---|---|
| **Object pool** | Live MObjects created with `mnew`. Count = live objects, bytes = pages in use × page size (8 KB pages) |
| **C++ heap** | Everything allocated through the global `operator new`: containers, strings, `std::function`, plain `new`, statically linked libraries |
| **Jolt Physics** | Every Jolt allocation, including its temp allocator |
| *Object types* | One row per MObject class with live objects: live count and live bytes (count × slot size), largest first |

Bytes are shown as B, KB or MB.

**Why it doesn't match Task Manager:** GPU driver memory (textures, buffers, shaders), libraries that call `malloc` directly (Lua, stb_image, miniaudio, assimp's DLL), thread stacks and heap overhead aren't counted. The editor also imports every asset at startup, so it uses far more memory than a published game, which loads assets lazily.

**Useful checks:**
- A type's count that keeps climbing while nothing is being created in the scene points to a leak (objects never `mdelete`d).
- Press Play and Stop a few times: counts should return to where they were.
- Opening a large scene and watching **C++ heap** and the per-type rows shows what the scene costs.

### How it works

- `refresh()` asks `IMemoryManagementSubsystem` for `getStats()` (object pool totals and one `SMemoryPoolStats` per type pool) and `getExternalUsage()` (every registered external reporter).
- The C++ heap row comes from `MHeapTracker`, which the memory subsystem registers as an external reporter at startup; the Jolt row is registered by `MJoltPhysicsEngine::init()` and removed in its `cleanup()`.
- A new row for another library is one `registerExternalReporter(name, callback)` call; see [Memory Management](Memory-Management#adding-a-reporter-for-another-library).

How the pools, the heap tracker and Jolt tracking work: [Memory Management](Memory-Management#what-is-tracked).

## Log files

`src/core/engine/logging/logging_subsystem.*` (`MLoggingSubsystem`)

Every message from `MLOG` / `MWARN` / `MERROR` / `MVERBOSE` goes to the console, to the editor's Console window (`MLogger::onLog()` listeners) and to a file, one per run:

```
<project root>/logs/2026-12-06_21-05-53_Editor.log    editor
<project root>/logs/2026-12-06_21-05-53_Player.log    player (next to the game in a published build)
<working directory>/logs/…                            when no project is open
```

Errors include a stack trace. The logging subsystem is registered first by `MEngineSubsystemRegistry::init()`, so it is cleaned up last and records every other subsystem's shutdown. `MLogger` handles messages logged before the subsystem starts (they are kept and written to the top of the file) and after it stops (console only). Code keeps using `MLogger` and the macros, never the subsystem directly ([Core Foundations](Core-Foundations#logging-mlogger)).

When something goes wrong in a published game, the `logs/` folder next to the exe is the first place to look: missing assets are reported there (`not in the package: …`, `failed to import …`).

## UI debugger

During Play, the Scene view toolbar has a **UI Debugger** toggle. It opens RmlUi's own debugger over the game UI: an element inspector (computed styles, box model), an event log and element outlines. It is only available in editor builds (`MViewportSubsystem::setDebuggerVisible`, a no-op otherwise) and only while playing, since that is when the Scene view hosts the game UI. See [UI](UI#editor-support).

## Related

- The **Console** window (log levels, search, stack traces) — [Editor (Meteorite)](Editor-Meteorite).
- **Show Skeleton** and **Show Mesh Bounds** on skeletal meshes, and bounds gizmos on mesh entities — [Animation](Animation#editor-support).
- Physics collision shapes are drawn as gizmos when **Gizmos On** — [Physics](Physics).
