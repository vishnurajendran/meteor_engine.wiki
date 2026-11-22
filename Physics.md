
Back to [Home](Home) · Prev: [Rendering](Rendering) · Next: [Audio](Audio)

Code: `src/core/engine/physics/` — Jolt Physics v5.5.0. User-facing guide: [Physics Guide](Guide-Physics).

## Layers of the module

```
physics/
├── interface/      engine-facing API: IPhysicsEngineSubsystem, ICollisionBody + one interface per shape
├── data/           plain settings/results: body settings per shape, SRay, SRayCastHitResult,
│                   SCollisionData, SOverlapData, SLayerFilter, EShapeAxis, ECollisionBodyType
├── callback/       IPhysicsCallbackReceiver, MContactListener (Jolt → queued events)
├── entities/       scene entities: MCollisionBodyEntity + box/sphere/capsule/cylinder/mesh/convex hull
└── impl/           Jolt implementation: MJoltPhysicsEngine, Jolt body classes, layer filters
```

Only `impl/` includes Jolt. Everything else talks to `IPhysicsEngineSubsystem` and `ICollisionBody`.

## Shapes

| Entity | Shape fields | Notes |
|---|---|---|
| `MBoxCollisionBody` | `halfExtentX/Y/Z` | |
| `MSphereCollisionBody` | `radius` | |
| `MCapsuleCollisionBody` | `halfHeight`, `radius`, `axis` | X/Z axes via a rotated wrapper shape |
| `MCylinderCollisionBody` | `halfHeight`, `radius`, `axis` | same |
| `MMeshCollisionBody` | `meshAsset` | **Static/kinematic only** (dynamic is forced to static with a warning). Body created once the mesh asset is available |
| `MConvexHullCollisionBody` | `meshAsset` | Dynamic-capable hull from a mesh |

Compound shapes are **not** supported. Combine bodies through the hierarchy instead.

## Common body settings (`MCollisionBodyEntity`)

| Field | Default | Meaning |
|---|---|---|
| `bodyType` | Static | `StaticBody`, `DynamicBody`, `KinematicBody` |
| `mass` | 10 | kg |
| `affectedByGravity`, `gravityScale` | false, 1 | |
| `isSensor` | false | Trigger: reports overlaps, no collision response |
| `linearDamping`, `angularDamping` | 0 | |
| `restitution`, `friction` | 0.3, 0.6 | Jolt combines max(restitution) and sqrt(friction product) |
| `physicsLayer` | 0 | 0–31 |
| `receiveCollisionEvents`, `receiveTriggerEvents` | **false** | Opt-in contact events (performance) |

Runtime API (also in Lua): `get/setLinearVelocity`, `get/setAngularVelocity`, `applyForce(force, mode)`, `applyForceAtPosition`, `applyTorque`, `setMovementConstraints(x,y,z)`, `setRotationConstraints(x,y,z)`, damping accessors, `getCenterOfMass`, `isValidBody`.

`EForceMode` mirrors Unity: `Force`, `Impulse`, `Acceleration`, `VelocityChange`.

Field changes go straight to the live body through each field's on-change callback.

## Who moves whom

```mermaid
flowchart TB
    subgraph edit[Editor, not simulating]
        E1[Entity transform] -->|onUpdate: setPositionAndRotation| B1[Jolt body]
    end
    subgraph play[Simulating]
        B2[Jolt body steps] -->|onPhysicsStepped:<br/>snapshot prev/curr pose| S[pose history]
        S -->|onPhysicsInterpolate alpha:<br/>mix / slerp| E2[Entity transform]
    end
```

- **Not simulating:** the entity drives the body, so bodies follow edits in the editor.
- **Simulating:** the body drives the entity. After each fixed step the entity records the body's pose. Once per frame it sets its transform to a blend of the last two poses (`alpha` = accumulator / step), so motion is smooth at any frame rate.
- Axis locks (movement/rotation constraints) are applied by zeroing velocity components after each step.

> **⚠️ Moving kinematic bodies from scripts**
>
> While simulating, the entity's transform is overwritten from the body every frame. Setting an entity's position therefore doesn't move a kinematic body. Drive kinematic bodies through velocity, or extend the entity with a "move kinematic" call that uses `ICollisionBody::setPositionAndRotation`. See [Known Issues and Tech Debt](Known-Issues-and-Tech-Debt).

## The engine — `MJoltPhysicsEngine`

- `init()`: Jolt allocator (`MJoltMemoryTracker`: platform heap + byte counting, reported to the memory subsystem as "Jolt Physics" — [Memory Management](Memory-Management#jolt)), job system thread pool, `PhysicsSystem` (limits from engine settings: `maxPhysicsBodies`, `maxPhysicsBodyPairs`, `maxPhysicsContactConstraints`, `numPhysicsBodyMutexes`, `maxPhysicsTempAllocSize`), gravity from settings, collision matrix from the physics layer settings.
- `tick(step)`: `physicsSystem.Update`, then **dispatch queued contact events on the main thread**.
- Factories `createXCollider(settings)` / `releaseX(body)` per shape.
- `registerCallbackReceiver(body, receiver, layer)` maps a Jolt body index to its entity and layer (for events and raycasts).
- `rayCast(ray, layerFilter, outHit)` — closest hit in the allowed layers.

### Layers

Physics layers 0–31 have names and a 32×32 collision matrix in `MPhysicsLayersSettings` (`.engine_data/settings/PhysicsSettings.xml`). In Jolt:

- Object layers 0–31 = **static** bodies on physics layers 0–31; 32–63 = **dynamic/kinematic** bodies.
- Two broad-phase layers: static and dynamic.
- `MObjectLayerPairFilterImpl::ShouldCollide`: static never collides with static; otherwise both directions of the matrix must allow it (an asymmetric matrix takes the stricter answer).

`SLayerFilter` builds raycast masks: `createAll()`, `createDefault()`, `createFromIndex(i)`, `createFromName("Player")`, `addLayerIndex`, `addLayerByName`.

### Contacts and triggers

Jolt reports contacts on its worker threads. `MContactListener`:
1. checks the receiver's `wantsCollisionEvents()` / `wantsTriggerEvents()` (atomics) — bodies that opted out cost nothing
2. builds `SCollisionData` (thisEntity, otherEntity, contactPoint, contactNormal, penetration) or `SOverlapData` (thisEntity, otherEntity, overlapPoint)
3. queues the event

After `Update()` returns, the engine dispatches the queue on the main thread to `IPhysicsCallbackReceiver::dispatch*`. `MCollisionBodyEntity` then:
- broadcasts its C++ delegates `onCollisionStart/Stay/End`, `onTriggerStart/Stay/End`
- calls the script's `onCollisionEnter/Stay/Exit`, `onTriggerEnter/Stay/Exit` if defined

For **end** events only `otherEntity` is valid (Jolt gives no manifold on removal). Contact impulse isn't available.

## Raycasts

```cpp
SRay ray{ origin, glm::normalize(dir), 100.0f };           // direction MUST be normalised
SRayCastHitResult hit;
if (physics->rayCast(ray, SLayerFilter::createAll(), hit))
    MLOG(hit.hitEntity ? hit.hitEntity->getName() : "no entity");
```

Main thread only, never from a contact callback. **Not exposed to Lua yet.**

## Settings that affect physics

From engine settings (baked into the manifest for published games): `physicsTickRate` (default 60 Hz), `gravity`, `maxPhysicsBodies`, `maxPhysicsBodyPairs`, `maxPhysicsContactConstraints`, `numPhysicsBodyMutexes`, `maxPhysicsTempAllocSize`. Plus the layer names and matrix. See [Settings and Project Files](Settings-and-Project-Files).

## Strengths and weaknesses

**Strengths**
- Jolt is fully hidden behind interfaces; the rest of the engine never includes it.
- Correct fixed-step simulation with interpolation; contact events delivered safely on the main thread; opt-in events keep big scenes cheap.
- Named layers with a real collision matrix; Unity-style force modes and messages that are easy to pick up.

**Weaknesses**
- No compound shapes, joints/constraints, character controller, shape casts or overlap queries.
- Raycasts aren't available to scripts.
- Kinematic bodies are awkward to drive from scripts (see the warning above).
- Mesh colliders are static-only; convex hulls are built from the full mesh (no simplification).
