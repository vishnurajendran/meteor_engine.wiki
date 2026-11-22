
Back to [Home](Home) · Prev: [Subsystems and Domains](Subsystems-and-Domains) · Next: [Asset System](Asset-System)

Code: `src/core/engine/scene/`, `src/core/engine/entities/`

## The model in one paragraph

A **scene** (`MScene`) is a tree of **spatial entities** (`MSpatialEntity`). There are no separate components. Every entity *is* its component: a camera is an `MCameraEntity`, a light is an `MPointLight`, a physics body is an `MBoxCollisionBody`. To combine behaviours you **parent entities** (a mesh with a child collision body and a child audio source). Every entity has a transform, can be enabled/disabled, can carry one Lua script, and serialises itself through `DECLARE_FIELD`s.

> **Why no ECS?**
>
> Simplicity and learnability: one class per thing, inheritance for shared behaviour, the hierarchy for composition. The cost is that "a mesh that is also a light" isn't possible as one entity, and per-frame iteration is pointer-chasing rather than cache-friendly arrays. See [Strengths and weaknesses](#strengths-and-weaknesses).

## Scene manager

`MSceneManager` is an engine subsystem, registered under its own type (`MEditorSceneManager` in the editor). Reach it with `MEngineSubsystemRegistry::getSubsystem<MSceneManager>()`; Lua uses `MSceneManager.getSceneManagerInstance()`, which does the same lookup. `init()` opens an empty scene (`loadEmptySceneImmediate`); the application drives the update calls in its own frame order and closes the scene in its `cleanup()`, before the registry deletes the other subsystems:

| Call | Does |
|---|---|
| `loadScene(path)` | **Deferred** (the one scripts use): queues the change for the start of the next frame (`processPendingLoad`, called by the applications before physics and the scene update), so the scene isn't torn down while its entities are still ticking. The last request in a frame wins. Returns false (logged) if no scene asset is at `path` |
| `loadEmptyScene()` | Deferred, like `loadScene` |
| `loadSceneImmediate(path)` | Engine only, not safe from inside a scene update. Closes the current scene, creates an empty one, looks up the `MSceneAsset`, then **re-reads the file through the asset source** and builds entities. Sets `currentScenePath`. |
| `loadEmptySceneImmediate()` | Closes the current scene and creates a new empty `MScene` (used by `init()`). Both immediate calls cancel a queued load |
| `closeActiveScene()` | `scene->close()` (destroys everything), then force-unregisters any leftover lights |
| `update / fixedUpdate / lateUpdate / postPhysicsStep / interpolatePhysics` | Forward to the active scene |
| `onSceneLoaded` | Delegate fired with the new scene |

`MEditorSceneManager` adds saving and the editor fly camera (`_EditorSceneCamera`, flagged `HideInEditor`).

## `MScene`

Holds:
- `rootEntities` — top-level entities, in hierarchy order
- `allAliveEntities` — every entity, as `MObjectPtr` (this is what keeps entities alive)
- `entityOrder` — cached depth-first walk (parents before children). Rebuilt lazily when the hierarchy changes (`markHierarchyDirty()`)
- `pendingAwake` — registered but not yet awoken
- `markedForDestroy` — freed at the start of the next `update()`

### Passes

| Pass | Each enabled-in-hierarchy entity, in walk order |
|---|---|
| `update(dt)` | free destroyed → awake pending → `onStart()` if not started → `onUpdate(dt)` if `canTick` |
| `fixedUpdate(dt)` | awake pending → `onStart()` if needed → `onFixedUpdate(dt)` if `canTick` |
| `lateUpdate(dt)` | `onLateUpdate(dt)` (skips entities not yet started) |
| `postPhysicsStep(dt)` | `onPhysicsStepped(dt)` (started entities) |
| `interpolatePhysics(a)` | `onPhysicsInterpolate(a)` (started entities) |

## Entity lifecycle

```mermaid
flowchart LR
    C(["constructor"]):::step
    R["<b>registerEntity</b><br/>add to root, onCreate"]:::core
    A["<b>onAwake</b><br/>engine setup"]:::core
    S["<b>onStart</b><br/><i>script onStart</i>"]:::sub
    U["<b>onUpdate / onFixedUpdate / onLateUpdate</b><br/><i>script ticks</i>"]:::hot
    X["<b>destroy → onExit</b><br/><i>script onStop</i>"]:::editor
    F(["freed next update"]):::step

    C --> R --> A --> S --> U
    U -->|every frame| U
    U --> X --> F

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
```

| Hook | When | Use it for |
|---|---|---|
| `onCreate()` | Immediately on registration (fields **not** loaded yet when deserialising) | Grabbing subsystems |
| `onDeserialise(node)` | After fields load from XML | Pushing loaded field values into internal state (GPU structs, draw calls) |
| `onAwake()` | Once, before any `onStart`. A loaded scene awakes everything at the end of the build; spawned entities awake at the next pass | Engine-side setup: physics bodies, registering lights |
| `onStart()` | Once, on first pass while enabled | Starting the script (`MSpatialEntity::onStart` calls `scriptStart`) |
| `onUpdate / onFixedUpdate / onLateUpdate` | Every pass while enabled and `canTick` | Per-frame logic; base versions tick the script |
| `onPhysicsStepped / onPhysicsInterpolate` | After each physics step / once per frame | Collision bodies smoothing their pose |
| `onEnable / onDisable` | When enabled-in-hierarchy flips | Toggling draw calls, physics bodies |
| `onDrawGizmo(res)` | Editor gizmo pass | Wireframes, icons |
| `onExit()` | On destroy (children first) or scene close | Releasing GPU/physics/audio resources; base stops the script |

**Always call the base implementation** when overriding — the base hooks drive scripting and the started/awake flags.

### Creating entities

```cpp
auto* cam = MCameraEntity::create("Main Camera");            // into the ACTIVE scene
auto* e   = MSpatialEntity::createInstance<MPointLight>("Lamp", scene);
e->setParent(cam);
```

`create`/`createInstance` always register with a scene (the active one by default). There's no "detached" entity.

### Destroying entities

`entity->destroy()` marks the subtree, calls `onExit()` children-first, and the scene frees it in two passes (unlink, then free) at the start of the next `update()`. Destroying during iteration is safe.

## Transforms

Each entity stores `relativePosition`, `relativeRotation` (quaternion), `relativeScale` and a cached `modelMatrix = parent.modelMatrix * local`. Setters update the matrix and cascade to children immediately.

- World getters read the matrix: `getWorldPosition/Rotation/Scale`, `getForward/Right/UpVector`.
- World setters convert to local: `setWorldPosition/Rotation`.
- Reparenting (`setParent`, `addChild`, `insertChildAt`) keeps the hierarchy and root list consistent.

## Enable / disable

`setEnabled(bool)` sets the local flag. `isEnabledInHierarchy()` is true only if the entity and every ancestor are enabled. Disabled entities are skipped by every pass and fire `onDisable` (cascading to children).

## Finding entities

```cpp
scene->find("Player/Weapon/Muzzle");     // '/'-separated names from the roots; "./" prefix allowed
entity->find("Weapon/Muzzle");           // relative to an entity
scene->findT<MCameraEntity>("Main Camera");   // depth-first by name and type
```

## Flags

`EEntityFlags::HideInEditor` hides an entity from the hierarchy, picking and scene saving. The editor camera uses it.

## Scene files (.scml)

Written by `MSceneSerializer::save`, read by `MSceneSerializer::load` (both through the asset source, so loading works from packages):

```xml
<scene name="Level01">
  <entity type="MStaticMeshEntity" enabled="true" name="Floor">
    <relativePosition><x>0</x><y>0</y><z>0</z></relativePosition>
    <relativeRotation><x>0</x><y>0</y><z>0</z><w>1</w></relativeRotation>
    <relativeScale><x>10</x><y>1</y><z>10</z></relativeScale>
    <scriptReference>guid:5f2c…</scriptReference>
    <meshAsset>guid:91ab…</meshAsset>
    <castsShadow>true</castsShadow>
    <children>
      <entity type="MBoxCollisionBody" name="Collider"> … </entity>
    </children>
  </entity>
</scene>
```

- `type` is the C++ class name. `MEntityTypeRegistry` maps it to a factory. Unknown types fall back to `MSpatialEntity` with an error.
- Child elements are the `DECLARE_FIELD`s plus whatever `onSerialise` writes (transform, behaviour tuning, composition hashes, material slots…).
- Asset references are `guid:<asset-id>` ([Asset System](Asset-System#handles-and-references)).
- Entities flagged `HideInEditor` are not saved.

Full grammar: [File Format Reference](File-Format-Reference#scene-scml).

Entities that own more than plain fields write extra child nodes from `onSerialise` / `onDeserialise`: static meshes their material slots, the post-process stack entity its effects (`<post_process>`), particle emitters their modules and renderer (`<particle_modules>`, `<particle_renderer>`). See [File Format Reference](File-Format-Reference#scene-scml).

> **Old serialisation path removed (November 2026)**
>
> `MScene::tryParse`, `MSceneEntityTypeMap`, `MSceneSerialiserMap`, `MSceneEntityTypeDeserializer` and the per-type `*deserialiser.cpp` classes were deleted. `MEntityTypeRegistry` + `DECLARE_FIELD` is the only path.

## Built-in entity types

| Class | Module | Note |
|---|---|---|
| `MSpatialEntity` | entities | Plain transform node ("empty") |
| `MCameraEntity` | camera | Priority, ortho/perspective, near/far, FOV |
| `MStaticMeshEntity` | 3d | Mesh asset + material slots; drawable. Derives `MMeshEntityBase` |
| `MSkeletalMeshEntity` | 3d/skeletal | Skinned mesh + animation playback; derives `MMeshEntityBase` ([Animation](Animation)) |
| `MBoneSocketEntity`, `MBoneControlEntity` | 3d/skeletal | Children of a skeletal mesh: a bone drives the entity / the entity drives a bone ([Animation](Animation#entities)) |
| `MAmbientLightEntity`, `MDirectionalLight` | lighting | One active of each |
| `MPointLight`, `MSpotLight` | lighting | Dynamic lights (up to 32 in view) |
| `MSpriteEntity` | sprite | Textured quad, opaque-cutout or transparent ([Rendering](Rendering#sprites)) |
| `MPostProcessStackEntity` | postprocess | The scene's post-processing settings, one per scene ([Rendering](Rendering#post-processing)) |
| `MParticleEmitter` | particles | CPU particle system with modules and an instanced renderer ([Particles](Particles)) |
| `MSkyboxEntity`, `MProceduralSkyboxEntity` | skybox | Cubemap or procedural sky |
| `MAudioSource`, `MAudioListener` | audio | |
| `MBoxCollisionBody`, `MSphereCollisionBody`, `MCapsuleCollisionBody`, `MCylinderCollisionBody`, `MMeshCollisionBody`, `MConvexHullCollisionBody` | physics | All derive `MCollisionBodyEntity` |

## Adding a new entity type

```cpp
// my_thing.h
SCRIPT_BIND_CLASS()                                   // optional: expose to Lua
class MMyThing : public MSpatialEntity
{
    DEFINE_SPATIAL_CLASS(MMyThing)
    DECLARE_FIELD(speed, float, 1.0f)                 // saved, loaded, shown in the inspector
public:
    MMyThing() = default;
    void onAwake() override        { MSpatialEntity::onAwake(); /* engine setup */ }
    void onUpdate(float dt) override { MSpatialEntity::onUpdate(dt); /* logic */ }
    void onExit() override         { MSpatialEntity::onExit(); /* release */ }
    SCRIPT_BIND_FUNC()
    float getSpeed() const { return speed.get(); }
};

// my_thing.cpp
IMPLEMENT_SPATIAL_CLASS(MMyThing)                     // registers the factory — exactly once, in the .cpp
```

Then:
1. Add it to the editor's **Add Entity** menu (`src/editor/window/menubar/default/add_entity/`).
2. Optionally add a hierarchy icon and a custom inspector drawer ([Editor (Meteorite)](Editor-Meteorite#custom-inspector-drawers)). Without one, the default drawer shows `float/int/bool/string/SVector2/SVector3` fields.
3. If it draws, also implement `IMeteorDrawable` and add itself to the render queue ([Rendering](Rendering#how-things-get-drawn)).

## Scripts on entities

Each entity has `scriptReference` (`TAssetRef<MLuaScriptAsset>`). The instance is created lazily (`ensureScript`) once simulating, which also sets `canTick = true`. Per-entity overrides of the script's public fields ("behaviour tuning") are stored per script asset id and saved with the entity. Details: [Scripting](Scripting#scripts-and-entities).

## Strengths and weaknesses

**Strengths**
- Very easy to learn and to extend: one class, two macros.
- Saving, loading, duplication, compositions and the inspector all reuse the same field serialisation — new types work everywhere automatically.
- Safe deferred destruction and a deterministic update order (hierarchy order).

**Weaknesses**
- No components: behaviours are combined only through the hierarchy, and an entity can carry only one script.
- Pointer-heavy tree walks every pass; no data-oriented layout. Fine for small scenes, not for tens of thousands of entities.
- Entities always join the *active* scene. There is no multi-scene or additive loading.
- `onCreate` runs before fields are deserialised, which is easy to forget.
