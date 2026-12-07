
Back to [Home](Home) · Prev: [Core Foundations](Core-Foundations) · Next: [Scene and Entities](Scene-and-Entities)

## Subsystems

`src/core/engine/subsystem/`

A subsystem is a long-lived engine service behind an interface:

```cpp
class IEngineSubSystem {
public:
    virtual void init() = 0;
    virtual void cleanup() = 0;
    virtual bool canTick() { return false; }
    virtual void tick(float deltaTime) {}
};
```

`MEngineSubsystemRegistry` stores one instance per **interface type** (`std::type_index`):

```cpp
// application startup: create concrete, store under the interface
MEngineSubsystemRegistry::registerSubsystem<IPhysicsEngineSubsystem, MJoltPhysicsEngine>();
MEngineSubsystemRegistry::registerSubsystem<IRenderPipelineManagerSubsystem, MRenderPipelineManager>(false); // no auto init()

// anywhere
auto* physics = MEngineSubsystemRegistry::getSubsystem<IPhysicsEngineSubsystem>();
```

- `registerSubsystem<I, C>(autoInit = true, args...)` returns the existing instance if one is already registered. The instance is stored **before** `init()` runs, so a subsystem can look itself up during init.
- `getSubsystem<I>()` returns `nullptr` if none — **always check**.
- `MEngineSubsystemRegistry::cleanup()` (end of `main`) calls `cleanup()` then deletes every subsystem in **reverse registration order**, removing each from the map before deleting it (a lookup during a later cleanup returns `nullptr`, not a dangling pointer). So **register a subsystem after the ones it uses**. `MEngineSubsystemRegistry::init()` registers the logging subsystem first (so it is cleaned up last and records every other cleanup), then the memory subsystem ([Memory Management](Memory-Management)). Then the applications register: input → jobs → asset manager → render pipeline → cameras (`MViewManagement`) → audio → physics → animation → domains → scripting → UI viewports → (editor: simulation manager, editor utility) → scene manager. The applications still close the scene at the start of their own `cleanup()` as a safety net.
- The registry does **not** tick anything. `canTick()`/`tick()` exist on the interface, but the applications call physics' `tick` themselves at the fixed rate, and the asset manager's `tick` (holders' clock and eviction, [Asset System](Asset-System#reference-counting-and-eviction)) at the start of every frame.

| Interface | Editor | Player |
|---|---|---|
| `MLoggingSubsystem` | same (registered by the registry, first; console + log file + `MLogger::onLog`, [Debugging Tools](Debugging-Tools#log-files)) | same |
| `IMemoryManagementSubsystem` | `MMemoryManagementSubsystem` (registered by the registry) | same |
| `IInputSubsystem` | `MSfmlInputSubsystem` | same |
| `MJobSystem` | same (worker threads for `MParallel::forEach`, [Job System](Job-System)) | same |
| `IAssetManagerSubsystem` | `MEditorAssetManager` | `MPlayerAssetManager` |
| `IRenderPipelineManagerSubsystem` | `MRenderPipelineManager` (also owns the render queue, skybox queues and light system) | same |
| `MViewManagement` | same (cameras) | same |
| `IAudioEngineSubsystem` | `MMiniAudioEngineSubsystem` | same |
| `IPhysicsEngineSubsystem` | `MJoltPhysicsEngine` | same |
| `MAnimationSubsystem` | same (instance pool, poses, skinning; `update()` called by the app, [Animation](Animation)) | same |
| `MViewportSubsystem` | same (game UI; the Scene view hosts the viewport during Play, [UI](UI)) | same (the window hosts it) |
| `MEngineDomainSubsystem` | same (2 domains during Play) | same (1 domain) |
| `IScriptingEngineSubsystem` | `MLuaScriptingEngineSubsystem` | same |
| `MSceneManager` | `MEditorSceneManager` | `MSceneManager` |
| `MEditorSimulationManagerSubsystem` | editor only | — |
| `MEditorUtilitySubsystem` | editor only: undo/redo, clipboard, delete ([Editor](Editor-Meteorite#undo-and-redo)) | — |

### Adding a subsystem
1. Define `IMySubsystem : public IEngineSubSystem` in core (the interface other code uses).
2. Implement it (`MMySubsystem : public MObject, public IMySubsystem`).
3. Register it (after every subsystem it uses: cleanup runs in reverse) in **both** `MEditorApplication::registerSubsystems()` and `MPlayerApplication::registerSubsystems()` (or only one, if it's editor/player-specific).
4. If it must be ticked, call it from the application's `run()` — nothing ticks it automatically.

## Engine domains

`src/core/engine/domain/`

A **domain** is the state that must not leak between edit time and play time. Today a domain holds exactly one thing: an `MLuaScriptContext` (a whole Lua VM with its bindings, modules and compiled-class cache).

`MEngineDomainSubsystem` is a **stack** (max 4). Systems always use the top one:

```
DOMAIN_1  ← runtime: pushed when the editor presses Play, removed on Stop
DOMAIN_0  ← default: created at init. The editor's sandbox, or the game itself in the player
```

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant SM as Simulation manager
    participant D as Domain stack
    participant S as Scene manager

    rect rgba(63, 167, 90, 0.12)
    Note over U,S: Play
    U->>SM: Play
    SM->>S: save scene snapshot to .engine_data/temp
    SM->>D: addNewDomain() → DOMAIN_1 (fresh Lua VM)
    SM->>S: close scene, load snapshot
    Note right of S: scripts instantiate in DOMAIN_1
    end

    rect rgba(212, 84, 79, 0.12)
    Note over U,S: Stop
    U->>SM: Stop
    SM->>S: close scene (onStop, instances released)
    SM->>S: reload snapshot, restore path, delete snapshot
    SM->>D: removeTopDomain() → DOMAIN_1 destroyed
    end
```

Why it matters:
- **DOMAIN_0 in the editor** compiles every script whenever one changes (the "script refresh") to show errors and to publish public fields for the inspector. It never runs game logic. Play is blocked while it reports errors.
- **DOMAIN_1** starts from a clean VM on every Play, so state left behind by the editor sandbox (or the previous play session) can't affect the game.
- Releasing a script instance always goes back to the context that created it, whichever domain is on top by then.

> **Scenes are not part of a domain**
>
> Play keeps using the snapshot file on disk. It doubles as a recovery copy if the game crashes during play.

## Strengths and weaknesses

**Strengths:** subsystems make every third-party library replaceable behind one interface; domains give clean play sessions without restarting the editor.

**Weaknesses:** the registry is a global service locator (dependencies are hidden, lookups can return `nullptr`); cleanup order depends on registration order, which nothing enforces; domains currently isolate only Lua — anything else with global state (static queues, the light manager, physics bodies) is shared between edit and play and relies on scene close/reload to reset.
