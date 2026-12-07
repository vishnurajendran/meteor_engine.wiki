
Back to [Home](Home) · Prev: [Memory Management](Memory-Management) · Next: [Job System](Job-System)

Code: `src/core/engine/particles/` (emitter, data, registry, renderers, simulators), `src/core/utils/curve.*`, `src/core/utils/parallel_for.h`, shaders `meteor_assets/shader_base/particle_shader.glsl` + `engine_assets/shaders/default/particle.mesl`, editor `inspectordrawer/particles/`, `controls/curve_gradient_controls.*`

A **CPU-simulated**, **GPU-instanced** particle system. One entity, `MParticleEmitter`, owns a fixed pool of particles, a list of **simulator modules** (behaviours) and one **renderer**. Modules and the renderer are chosen by name, saved with the scene and edited in the inspector, like the post-process stack.

User-facing guide: [Particles Guide](Guide-Particles). Threading: [Job System](Job-System).

## Overview

```mermaid
flowchart LR
    E(["<b>MParticleEmitter</b><br/>onUpdate → simulate"]):::app

    subgraph sim["Simulate — CPU"]
        direction TB
        AK["age + kill<br/><i>serial</i>"]:::step
        SP["spawn<br/>shape sampling + onSpawn"]:::step
        M["modules in order<br/><i>may use MParallel::forEach</i>"]:::hot
        AK --> SP --> M
    end

    POOL[("<b>particle pool</b><br/>std::vector&lt;SParticleData&gt;")]:::data

    subgraph draw["Draw — GPU"]
        direction TB
        R["renderer.submitRenderItem<br/>sort, pack, upload"]:::sub
        T["<b>MTransparentStage</b><br/>one instanced draw"]:::sub
        R --> T
    end

    E --> sim
    M <--> POOL
    POOL --> R

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style sim fill:transparent,stroke:#bf8700,stroke-dasharray:4 3
    style draw fill:transparent,stroke:#3fa75a,stroke-dasharray:4 3
```

## Data

### `SParticleData` (`particle_data.h`)

One particle, stored **by value** — about 108 bytes.

| Field | Meaning |
|---|---|
| `position`, `velocity` | Simulation space (see [Simulation space](#simulation-space)) |
| `rotation` | Quaternion; written by Rotation Over Lifetime |
| `startSize`, `size` | `startSize` is set at spawn and never changes; modules derive `size` from it every frame, so effects never compound |
| `startColor`, `color` | Same idea; `SVector4` RGBA, authored (sRGB) values |
| `age`, `invLifetime` | Seconds alive, `1 / lifetime` (a multiply instead of a divide per particle) |
| `seed` | Per-particle random number, stable for its whole life |
| `normalizedAge()` | `age * invLifetime`: 0 at birth, 1 at death |

### The pool

`std::vector<SParticleData>` sized to `maxParticles` **is** the pool: `[0, aliveCount)` are alive and always contiguous.

- **Spawn:** write into slot `aliveCount`, then `++aliveCount`. A full pool drops new spawns.
- **Kill:** swap the last alive particle into the hole (swap-and-pop), `--aliveCount`. O(1), keeps the array dense, but doesn't preserve order.
- **Resize:** only when `maxParticles` changes (inspector or script). Survivors keep their state; overflow is dropped.

No allocation per particle or per frame. There is no free list: pointers into the vector would dangle on resize, and holes would force every module to check an "alive" flag.

### `SParticleSimContext`

Built once per frame per emitter and passed (read-only) to every module:

| Field | Meaning |
|---|---|
| `space` | `Local` or `Global` |
| `emitterToWorld` | The emitter's world matrix |
| `emitterRotation` | The emitter's world rotation (no scale) |
| `worldToSimulation` | Rotates a world direction (gravity) into simulation space — inverse emitter rotation for Local, identity for Global |
| `time` | Seconds the emitter has simulated (noise scrolling) |

## The emitter

`MParticleEmitter : MSpatialEntity` (Add → Effects → Particle Emitter). Ticks every frame (`setCanTick(true)`), **including in edit mode** — the editor's scene update runs while stopped, so effects preview live.

### Fields

| Field                                       | Default       | Meaning                                                           |
| ------------------------------------------- | ------------- | ----------------------------------------------------------------- |
| `maxParticles`                              | 100           | Pool size                                                         |
| `autoSimulate`                              | true          | Simulate in `onUpdate`; off = only `simulate(dt)` from a script   |
| `playOnStart`                               | true          | Start playing when the scene starts                               |
| `looping`                                   | true          | Off: emit for one cycle of `duration`, then stop by itself        |
| `duration`                                  | 5             | Seconds per cycle                                                 |
| `emissionRate`                              | 10            | Particles per second                                              |
| `emissionShape`                             | Cone          | `EParticleEmitterShape`: Point, Square, Circle, Box, Sphere, Cone |
| `simulationSpace`                           | Local         | `EParticleSimulationSpace`                                        |
| `startLifetime`, `startSpeed`, `startSize`  | 2, 2, 0.5     | Start values                                                      |
| `startColor`, `startAlpha`                  | white, 1      | Start colour                                                      |
| `shapeRadius`, `shapeAngle`, `shapeExtents` | 0.5, 25°, 0.5 | Shape parameters                                                  |

### Frame — `simulate(dt)`
1. `ensurePoolSize()` — one compare; reallocates only if `maxParticles` changed.
2. `ageAndKill(dt)` — **serial** (swap-and-pop reorders the pool).
3. Spawn — **serial**. A rate accumulator carries the fraction (10/s at 60 fps = 0.166 per frame). Each new particle is reset, gets a seed (`hashSeed(spawnCounter++)`), start values and a shape sample, then every enabled module's `onSpawn` sees the new range.
4. Every **enabled** module's `simulate(dt, alive, ctx)`, in `getSortingOrder()` order.

### Shapes

Shapes are authored around the emitter's local **+Y**; 2D shapes lie in the XZ plane. Random numbers come from a tiny PCG generator seeded by the particle's seed — no shared RNG.

| Shape | Position | Direction |
|---|---|---|
| Point | origin | random on the sphere |
| Square | uniform in `shapeExtents.x × shapeExtents.z` | +Y |
| Circle | uniform in a disc of `shapeRadius` (√ for even density) | +Y |
| Box | uniform in `shapeExtents` (half sizes) | +Y |
| Sphere | uniform in the ball (∛ for even density) | outward |
| Cone | uniform in the base disc | tilted outward in proportion to distance from the centre, up to `shapeAngle` at the rim |

The **Velocity** module's `direction` rotates the whole shape (positions and velocities) in `onSpawn`, so the emission axis isn't fixed to +Y — see [Built-in modules](#built-in-modules).

### Playback

`EParticlePlayState`: **Playing**, **Paused**, **Stopped**. `play()` resumes after a pause, or starts a new cycle from stopped. `pause()` freezes the particles where they are (no ageing, moving or spawning). `stop()` only ends emission: live particles finish their lifetime. Looping emitters emit for as long as they play; with `looping` off an emitter emits for one cycle of `duration` seconds, then stops. In edit mode the inspector's **Playback** row previews it (Play/Resume, Pause, Stop, Restart).

### Simulation space
- **Local:** positions are in the emitter's space. Particles move with the emitter. The renderer draws with `model = emitterToWorld`.
- **Global:** particles are born at the emitter's current world pose and then left behind. The renderer draws with `model = identity`. Changing the space clears the particles (old positions are in the wrong space).

### API

| C++ / Lua | Meaning |
|---|---|
| `simulate(float dt)` | Step manually (Lua-bound) |
| `emit(int count)` | Burst on top of the rate (Lua-bound) |
| `clear()` | Kill everything (Lua-bound) |
| `play()`, `pause()`, `stop()`, `isPlaying()`, `isPaused()`, `isStopped()`, `getPlayState()` | Playback (Lua-bound) |
| `get/setLooping`, `get/setDuration` | Lua-bound |
| `getAliveCount()`, `get/setEmissionRate`, `get/setAutoSimulate` | Lua-bound |
| `attachSimulator<T>()`, `addSimulator(name)`, `removeSimulator(name)`, `getSimulator(name)`, `getSimulators()` | Modules (one per type) |
| `attachRenderer<T>()`, `setRenderer(name)` (empty = none), `getRenderer()` | Renderer |
| `getAliveParticles()`, `getSimContext()` | For renderers / tools |

A new emitter starts with **Velocity** + **Sprite**. Loading a scene replaces those with what was saved.

## Simulator modules

`IParticleSimulator : IParticleSettings : SerializedClassBase` (`particle_simulator.h`). Concrete modules are `MObject`s too.

```cpp
class IParticleSimulator : public IParticleSettings {
    DECLARE_FIELD(enabled, bool, true)
public:
    virtual int  getSortingOrder() const = 0;
    virtual void onSpawn(std::span<SParticleData> spawned, const SParticleSimContext& ctx) const {}   // serial
    virtual void simulate(float dt, std::span<SParticleData> particles, const SParticleSimContext& ctx) const = 0;
};
```

- **One virtual call per module per frame**, never per particle.
- `simulate` is **const**: a module can't write its own members while worker threads run it.
- **Threading lives inside each module.** A module decides whether to go parallel with `MParallel::forEach` ([Job System](Job-System)): cheap memory-bound modules barely benefit, compute-heavy ones (noise, rotation) lower the threshold. The lambda may only touch the particle it's given.
- Settings are `DECLARE_FIELD`s (drawn generically in the inspector); `getFieldMeta(name)` gives ranges, tooltips, combo options and curve ranges (`SParticleFieldMeta`).

### Ordering

`EParticleModuleOrder` — lower runs first:

| Band | Order | Modules |
|---|---|---|
| Forces (write velocity) | 100–899 | Gravity 100, Noise 200 |
| Integration | 1000 | Velocity |
| Visuals (read age) | 1100+ | Size 1100, Color 1200, Rotation 1300 |

Velocity is a user-attached module, so integration is just another ordered step: forces must sort before it. Without a Velocity module particles don't move (the inspector warns).

### Built-in modules

| Name (saved) | Class | Fields | Per particle per frame |
|---|---|---|---|
| `Velocity` | `MParticlesVelocitySimulator` | `direction` (emission axis, local space, default +Y), `drag` (fraction of speed lost per second) | `v *= damping; p += v·dt` (explicit Euler). `onSpawn` rotates new particles from +Y onto `direction` (Global: undo emitter transform, rotate, redo) |
| `Gravity` | `MParticlesGravitySimulator` | `gravity` (world, default −9.81 Y) | `v += (worldToSimulation · g)·dt` |
| `Noise` | `MParticlesNoiseSimulator` | `strength`, `frequency`, `scrollSpeed` | 3 lookups of 3D gradient (Perlin-style) noise at position × frequency, scrolled by time; adds to velocity. Parallel from 512 particles, chunks of 256 |
| `Size Over Lifetime` | `MParticlesSizeOverLifetimeSimulator` | `sizeCurve` (`SCurve`, default 1 → 0) | `size = startSize × curve(age)` |
| `Color Over Lifetime` | `MParticlesColorOverLifetimeSimulator` | `colorGradient` (`SGradient`, default white → transparent) | `color = startColor × gradient(age)` |
| `Rotation Over Lifetime` | `MParticlesRotationOverLifetimeSimulator` | `speedX/Y/Z` (`SCurve`, degrees per second; default Z = 90) | builds a small rotation from the three speeds × dt, multiplies on the right (particle's own axes), renormalises. Parallel from 1024, chunks of 256 |

Curves and gradients: [Core Foundations](Core-Foundations#curves-and-gradients).

### Adding a module
```cpp
class MParticlesWindSimulator : public MObject, public IParticleSimulator {
    DEFINE_OBJECT_SUBCLASS(MParticlesWindSimulator)
    DECLARE_FIELD(wind, SVector3, SVector3(1, 0, 0))
public:
    int getSortingOrder() const override { return 300; }          // a force — before Velocity
    void simulate(float dt, std::span<SParticleData> ps, const SParticleSimContext& ctx) const override {
        const SVector3 dv = (ctx.worldToSimulation * wind.get()) * dt;   // hoist per-call work
        MParallel::forEach(ps, [dv](SParticleData& p) { p.velocity += dv; });
    }
};
// .cpp:
REGISTER_PARTICLE_SIMULATOR(MParticlesWindSimulator, "Wind")   // name is saved in scenes
```
It then appears in the inspector's **Add Module** list. Include `core/utils/field_engine_types.h` for `SVector3` fields and `core/utils/curve.h` for curves.

## Renderers

`IParticleRenderer : IParticleSettings` (`particle_renderer.h`): `setEmitter`, `prepare(particles)`, `cleanup()`. Renderers are **`IMeteorDrawable`s**: they register with the render queue themselves and submit render items; the pipeline does the drawing (there is no `draw()`).

`MParticleRendererBase` does everything except geometry:

| Field | Meaning |
|---|---|
| `material` | `TAssetRef<MMaterialAsset>`: the surface — shader, texture, colour, blend mode, lighting. Must use a **particle shader** (its `.mesl` has `base="…particle_shader.glsl"`). Empty: `meteor_assets/engine_assets/materials/particles.material` |
| `sortByDistance` | Alpha only: sort back to front every frame |
| `alignment` | `EParticleAlignment`: **View** (sprites face the camera; meshes use the particle rotation), **Velocity** (sprites: up axis along the movement, still turned toward the camera; meshes: +Z along the movement), **ZAxis** (face simulation-space +Z, turned by the particle rotation) |

The default `particles.material` uses `particle.mesl` (unlit, transparent, alpha, double-sided, no depth write) with `_color`, an optional `_albedo` texture, optional emission (`_emissionColor`, `_emissionIntensity`, `_emissionTex`, `_emissionUseParticleColor`), and `_lit` / `_metallic` / `_smoothness` for lit particles. Make your own particle materials by copying it or by creating a material on a shader with the particle base.

Each frame in `submitRenderItem`:
1. `syncMaterial()` — resolves the assigned material, or `particles.material` (kept loaded by a handle) when it's empty or **not a particle material** (warned once: a non-particle shader would draw every particle at the emitter). Each renderer owns an `MMaterial` instance that copies the asset's material every frame (`MMaterial::copyFrom` — shader, properties, modes), so material edits show live and emitters can share one `.material`; the renderer then sets `_alignment`.
2. `syncGeometry()` (subclass) — build or refresh VAOs.
3. `prepare(particles)`:
   - **Sort** (alpha + `sortByDistance`): squared distance to the first active camera (in simulation space), `std::sort` of an index array, farthest first. Additive skips it (order-independent).
   - **Pack** into `SParticleInstance` (68 bytes: position, rotation, size, colour, velocity) in draw order, computing bounds (padded by the largest particle, transformed to world for Local).
   - **Upload:** the instance VBO is sized to at least `maxParticles` once, then **orphaned** (`glBufferData(nullptr)`) and refilled with `glBufferSubData` every frame, so the CPU never waits for last frame's draw.
4. One `SRenderItem` per geometry piece with `instanceCount = alive`, `transform = model`, `castsShadow = false`, `sortOrder = RS_Transparent`.

| Renderer (saved name) | Class | Geometry |
|---|---|---|
| `Sprite` | `MSpriteParticleRenderer` | Own unit quad (not shared with `MSpriteEntity`: our VAO carries instance attributes). Billboards |
| `Mesh` | `MMeshParticleRenderer` | `mesh` field (`TAssetRef<MStaticMeshAsset>`): one VAO per sub-mesh reading the mesh's VBO/EBO (`MStaticMesh::getVBO()`), rebuilt when the sub-mesh buffers change (swap or hot reload). Rotated by the particle |

`createInstancedVAO(vbo, ebo)` sets up `SVertex` attributes 0–2 and instance attributes 3–7 (divisor 1).

### Rendering

`particle_shader.glsl` is a shader **base** like `standard_shader.glsl`:
- Instance attributes: `iParticlePosition` (3), `iParticleRotation` (4, quaternion xyzw), `iParticleSize` (5), `iParticleColor` (6), velocity (7, for velocity alignment).
- `_alignment` (set by the renderer from its field) picks how the geometry is turned: camera-facing (0, 1) or by the particle rotation / along +Z (2); see the table above.
- The colour is converted sRGB → linear per vertex; fragment passes read it with `getParticleColor()`.
- `particle.mesl`: colour = particle colour × `_color` × texture (or the soft dot), optional emission, optional lighting through `meteorSurfaceLighting`.

`MTransparentStage` draws it like any transparent item, but with `glDrawElementsInstanced`. Sorting **between** emitters uses each item's bounds; sorting **within** an emitter is the renderer's job.

## Saving

```xml
<entity type="MParticleEmitter" name="Sparks" …>
  <maxParticles>500</maxParticles> … <!-- DECLARE_FIELDs -->
  <particle_modules>
    <module type="Velocity"><enabled>true</enabled><direction>…</direction><drag>0</drag></module>
    <module type="Size Over Lifetime"><enabled>true</enabled>
      <sizeCurve><key t="0" v="1"/><key t="1" v="0"/></sizeCurve>
    </module>
  </particle_modules>
  <particle_renderer type="Sprite"><texture>guid:…</texture><blendMode>1</blendMode>…</particle_renderer>
</entity>
```
Unknown module types are skipped with a warning. Missing `<particle_modules>` (older files) keeps the constructor defaults; present modules with no `<particle_renderer>` means "no renderer".

## Gizmo

`onDrawGizmo` (editor only, always — not just when selected) draws the shape in light blue through `emitterToWorld × directionRotation`: a cross (Point), rectangle, circle, box edges, three circles (Sphere), or a cone 1 unit long, plus an arrow along the emission axis (except Point/Sphere). The emitter looks up the Velocity module by name to get the direction.

## Inspector

`MParticleEmitterInspectorDrawer`: Particle Emitter (alive count, Clear, Burst 10, Playback row with Play/Resume, Pause, Stop, Restart, emission and start values), Shape (only the parameters the shape uses), Renderer (type combo + settings), Modules (enable box, settings, Remove, **Add Module** listing types not yet added). Settings are drawn generically from fields: bool, int (or combo), float (slider if a range is given), SVector3 (or colour), `SCurve`, `SGradient`, material, texture and mesh asset references.

## Costs

| What            | Cost                                                                                                 |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| Memory          | ~108 B × `maxParticles` per emitter, allocated up front; + 56 B × `maxParticles` GPU instance buffer |
| Per frame (CPU) | Age/kill O(n) serial; each module O(n) (parallel above its threshold)                                |
| Alpha sorting   | O(n log n) per emitter per frame — the main cost of alpha particles; additive skips it               |
| Upload          | 56 B × alive per frame                                                                               |
| Draw calls      | One per emitter (per sub-mesh for mesh particles)                                                    |

## Strengths and weaknesses

**Strengths**
- Contiguous pool, no per-frame allocation, one virtual call per module per frame.
- Modules are small, ordered, individually threaded and easy to add (one class + one macro).
- One instanced draw per emitter; HDR colours bloom.
- Saved, inspectable, previewable in edit mode (with play / pause / stop).
- Surfaces are ordinary material assets: shared, hot-reloaded, edited in the material inspector.

**Weaknesses**
- CPU simulation: fine for thousands of particles, not hundreds of thousands (that needs GPU compute).
- Always transparent: no shadows, no opaque/cutout particles (the prepass and shadow shaders aren't instance-aware).
- No timed bursts, prewarm, random ranges for start values, random start rotation, collisions, sub-emitters or trails yet.
- One module per type; the emitter's gizmo knows the Velocity module by name.
- Many small emitters never reach the parallel threshold; parallelising *across* emitters isn't done.
