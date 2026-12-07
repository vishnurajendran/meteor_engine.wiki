
Back to [Home](Home) · Prev: [Audio](Audio) · Next: [Compositions (Prefabs)](Compositions-Prefabs)

Code: `src/core/engine/scripting/`, engine Lua modules in `post-build-copy-to-bin/common/.engine_data/scripting/modules/lua/`, generator in `src/tools/lua_binding_generator/`. Lua 5.4.7 + sol2 3.3.0.

How to *write* scripts: [Scripting Guide](Guide-Scripting). This note is about how the system works.

> **History**
>
> The original plan compared C#, AngelScript, Python and visual scripting ([Scripting-Engine](Scripting)). Lua won: tiny, embeddable, fast to iterate on, and sol2 makes binding easy. A visual graph is still an idea (`src/editor/scriptgraph/` is an empty placeholder).

## Layers

```
IScriptingEngineSubsystem        createScriptInstance(asset, entity) / releaseScriptInstance
  └─ MLuaScriptingEngineSubsystem   front door; owns no Lua state
       └─ MLuaScriptContext            one per engine domain: VM, bindings, modules, import(), class cache
            ├─ MLuaScriptRegistry        static index: full name → script assets (import resolution)
            ├─ MLuaScriptAsset           .lua source + parsed declaration (MODULE/CLASS)
            └─ MLuaScriptInstance        one entity's instance (IScriptInstance)
```

## A script file

```lua
MODULE "game.player"                                   -- optional; default namespace "meteor.game"

local PlayerMover = CLASS("PlayerMover", Behaviour) {
    speed = 5,                 -- public: shown in the inspector, tunable per entity
    _velocity = nil,           -- leading underscore: private

    onStart = function(self) end,
    onTick  = function(self, dt) end,
}

return PlayerMover
```

- `MODULE` and `CLASS` are injected by the engine while the file loads. The registry also **reads them from the file text, without running it**, so they must be **string literals**.
- `CLASS(name, Base) { members }` calls `Base:extend(members)` and makes the class importable as `<namespace>.<name>` (e.g. `game.player.PlayerMover`).
- The file must `return` the class.

## Classes, instances and casting

`Behaviour.lua` defines the base class:

- A **class** is a table whose metatable `__index`es its base. `Behaviour:extend(t)` creates one.
- Each entity gets an **instance**: `{ __entity = owner }` with the class as metatable. Fields written through `self` land on the instance; methods and defaults come from the class (shared).
- **Calling a class casts**: `PlayerMover(x)` returns `x` if it is an instance of that class or a subclass, otherwise `nil`. C++ types cast the same way: `MAudioSource(entity)` returns `nil` if the entity isn't an audio source.
- `self:myEntity()` returns the owning `MSpatialEntity`.

Default no-op lifecycle methods (`onStart`, `onTick`, `onFixedTick`, `onLateTick`, `onStop`) live on `Behaviour`. Physics messages are deliberately *not* defined there, so the engine only calls them on scripts that define them.

## Lifecycle

| Script function | Called from | When |
|---|---|---|
| `onStart(self)` | `MSpatialEntity::onStart` → `scriptStart` | Once, first scene pass while simulating |
| `onTick(self, dt)` | `onUpdate` | Every frame |
| `onFixedTick(self, fdt)` | `onFixedUpdate` | Every physics step |
| `onLateTick(self, dt)` | `onLateUpdate` | Every frame after all `onTick`s |
| `onStop(self)` | `onExit` | Entity destroyed, scene closed, play stopped |
| `onCollisionEnter/Stay/Exit(self, data)` | collision body dispatch | If the body has **Receive Collision Events** on |
| `onTriggerEnter/Stay/Exit(self, data)` | collision body dispatch | If the body has **Receive Trigger Events** on |
| `onPostAnimate(self, dt)` | `MAnimationSubsystem` via `MSkeletalMeshEntity` | Skeletal mesh scripts only, if defined: after the pose and bone modifiers, before skinning. The only place `setBoneLocalTransform` works |
| `onClipFinished(self, clipName)` | `MSkeletalMeshEntity` | Skeletal mesh scripts only, if defined: a non-looping clip reached its end |

Scripts only run while `MApplication::isSimulating()` (editor Play, or always in the player). Errors in script functions are logged with file:line and don't crash the engine.

## import()

```lua
local Enemy = import("game.enemies.Enemy")     -- full name: namespace.Class
local e = Enemy(other:getScript())             -- cast another entity's script instance
if e then e:takeDamage(10) end
```

`import(fullName)` looks the name up in `MLuaScriptRegistry`, compiles the script's class if needed, and returns the class table. Errors (unknown name, name clash, compile error, import cycle) are raised at the `import` call site with its file and line. Every script in one context sees the **same** class table, which is what makes casts reliable.

## The class cache and the script refresh

- Each script compiles **once per context** into a class table + its own environment (globals sandbox), cached by asset path. Compile failures are cached too.
- **Any** script added, changed or removed bumps the registry's generation, which flushes the whole cache. Live instances keep their old class until the next Play.
- **Editor script refresh:** whenever the generation moves, the editor domain (DOMAIN_0) recompiles every script within an 8 ms budget per frame. It:
  - reports compile errors (Play is blocked while any exist; a progress overlay shows for longer refreshes)
  - publishes each script's **public fields** to the registry for the inspector
- Play creates DOMAIN_1 with a fresh VM ([Subsystems and Domains](Subsystems-and-Domains)).

## Scripts and entities

- `MSpatialEntity::scriptReference` holds the script asset. The instance is created lazily by `ensureScript()` once simulating, which also turns on `canTick`.
- **Behaviour tuning:** the inspector lists a script's public fields (boolean, number, string defaults; names not starting with `_`). Per-entity overrides are stored **per script asset id** on the entity, so switching scripts and back keeps the tuning. They are applied with `IScriptInstance::setField` before `onStart`. Saved inside the entity's scene XML.
- `MSpatialEntity:getScript()` (hand-written binding) returns the entity's instance table, or `nil`.
- `setEnvVar` writes into the class environment, which is **shared by every entity using that script**.

## The Lua API

Available in every script:

| Global | What |
|---|---|
| `Behaviour`, `CLASS`, `MODULE`, `import` | Class system |
| `MMath` | Lua helpers: `PI`, `TAU`, `DEG2RAD`, `RAD2DEG`, `clamp`, `clamp01`, `sign`, `approximately`, … |
| `MLogger.info/verbose/warn/error` | Logging (shows in the editor console with the script's location) |
| `SVector2/3/4`, `SQuaternion`, `SColor`, `SMatrix4` | Math types with operators and helpers (`length`, `normalized`, `dot`, `cross`, `lerp`, `moveTowards`, `angle`, `reflect`, constants like `SVector3.up()`; **`forward()` is −Z**) |
| `eulerToQuaternion(x, y, z)` and friends | Math functions |
| `SInput` + `EKeyCode` | Keyboard ([Input](Input)) |
| `MAssetManager.find/findById/findByReference/getAssetPaths`, `MAssetHandle` | Assets |
| `MSceneManager.getSceneManagerInstance()`, `MScene` | Scenes, `find(path)` |
| `MApplication.getAppInstance()` | `isSimulating/isPlaying/isPaused`, `pause` |
| Entity types | `MSpatialEntity`, `MCameraEntity`, `MStaticMeshEntity`, `MSkeletalMeshEntity`, `MBoneSocketEntity`, `MBoneControlEntity`, lights, skyboxes, `MAudioSource/Listener`, collision bodies (`MCollisionBodyEntity` + shapes), … |
| Data types | `SCollisionData`, `SOverlapData`, `AABB`, `MTypeInfo` |
| Enums | `ECollisionBodyType`, `EForceMode`, `EShapeAxis`, `ELightType`, `EKeyCode` |

The authoritative list is the generated `meteor_api.lua` (LuaLS definitions), copied to `bin/.engine_data/scripting/symbols/lua/` and synced into each project's `.engine_data/scripting`. VS Code with LuaLS gets autocomplete from it, plus a per-project `script_index.lua` (one class block and a typed `import()` overload per script) that the editor rewrites whenever scripts change.

**Not available yet:** raycasts, spawning entities or composition instances from scripts, timers/coroutine helpers. (Loading a scene *is* available: `MSceneManager.getSceneManagerInstance():loadScene(path)`, applied at the start of the next frame.) Mouse and cursor: [Input](Input). Game UI and `WidgetBehaviour`: [UI](UI).

## Exposing C++ to Lua

Annotate headers. The macros expand to nothing in C++; the generator scans for them.

| Macro | Put before | Result |
|---|---|---|
| `SCRIPT_BIND_CLASS()` | a class | Lua usertype with inheritance (bases must also be bound to be visible) |
| `SCRIPT_BIND_STRUCT()` | a struct | Usertype for a value type |
| `SCRIPT_BIND_FUNC()` | a member function | Method (`obj:method()`) |
| `SCRIPT_BIND_FUNC_STATIC()` | a static function | `Class.func()` |
| `SCRIPT_BIND_PROP()` | a field or `DECLARE_FIELD` | Read/write property (fields go through `get/set`, so on-change callbacks fire) |
| `SCRIPT_BIND_REF_PROP()` | a pointer member | Reference property (target must be a bound class) |
| `SCRIPT_BIND_ENUM()` | an enum | Lua table of values |

```cpp
SCRIPT_BIND_CLASS()
class MTurret : public MSpatialEntity {
    DEFINE_SPATIAL_CLASS(MTurret)
    SCRIPT_BIND_PROP()
    DECLARE_FIELD(range, float, 20.0f)
public:
    SCRIPT_BIND_FUNC()
    void fire();
};
```

Rebuild: the generator runs before the C++ compile. Every bound class also gets a cast constructor (`MTurret(entity)`).

### The generator (MeteorBindingGenerator)

A .NET 10 tool run by CMake ([Tools](Tools#lua-binding-generator)):

1. **Text scan** of every `src/**/*.h` for the annotations.
2. **AST pass** with libclang (CppAst/ClangSharp) against **stub headers** (`src/tools/lua_binding_generator/stubs/`) to resolve exact types without the real third-party headers.
3. **Validation.** For example, a `SCRIPT_BIND_REF_PROP` to an unbound type **fails the build**.
4. **Emit:** one `<Class>.binding.h` per type, `binding_registry.generated.h`, and `meteor_api.lua`, into `cmake-build-*/generated/bindings/`.

Vector returns are copied into plain Lua tables. Things the generator can't express are bound by hand in `scripting/bindings/` (`log_bindings.h`, `math_bindings.h`, `asset_bindings.h`) and `lua/script_access_bingings.h` (`getScript()`), registered after the generated ones in `MLuaEngineBindings::BindEngineAPI`.

> **Stub headers**
>
> Anything included by an annotated header must resolve against the stubs. If you add a new include to a bound header and the generator fails, add a stub or move the include into the `.cpp` (see `lua_script_declaration.h` for why it is kept minimal).

## Published games

There is no engine folder next to a published game, so the Lua engine modules are stored in the package as **core assets** (`lua_modules/<file>.lua`). When the asset manager provides core assets, `loadEngineModulesFromCoreAssets()` reads them through `IAssetManagerSubsystem::loadCoreAsset`, runs them from memory (Behaviour first) and registers each in `package.preload` so `require` resolves them. User scripts are ordinary assets loaded through the package. See [Player and Publishing](Player-and-Publishing#core-assets).

## Strengths and weaknesses

**Strengths**
- The binding generator makes exposing C++ almost free and produces IDE type definitions at the same time.
- Clean domain isolation between edit and play; compile errors surface on save, not at play time.
- `import` + class casting give a typed-feeling, IDE-friendly workflow (LuaLS index per project).
- Behaviour tuning gives Unity-style per-entity script parameters.

**Weaknesses**
- One script per entity.
- Any script change flushes every compiled class (fine now, slower with hundreds of scripts).
- The generator depends on .NET, libclang and stubs, so a heavyweight toolchain is needed for every build; win-x64 only.
- `setEnvVar` is shared per class, which is easy to misuse.
- Gaps in the API (raycasts, spawning, timers).
