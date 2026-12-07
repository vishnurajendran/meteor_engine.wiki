
Back to [Home](Home) · Prev: [Publishing Guide](Guide-Publishing) · Next: [Animation Guide](Guide-Animation)

How particles work internally: [Particles](Particles).

## Your first effect

1. **Add → Effects → Particle Emitter.** It starts with a **Velocity** module and a **Sprite** renderer, so you immediately see soft white dots rising out of a cone. It runs in the editor too — no need to press Play.
2. In the **Particle Emitter** section set **Emission Rate**, **Lifetime**, **Speed**, **Size** and **Color**.
3. **Modules → Add Module → Color Over Lifetime**: particles now fade out.
4. **Add Module → Size Over Lifetime**: they shrink as they die.
5. Save the scene: modules and the renderer are saved with the emitter.

The light-blue wireframe in the Scene view shows the emission shape and an arrow for the emission direction.

## The emitter

| Setting | Meaning |
|---|---|
| Particles | Alive / pool size, with **Clear** and **Burst 10** buttons for testing |
| Playback | **Play / Pause / Stop / Restart** to preview in the editor. Stop ends emission; live particles finish their lifetime |
| Play On Start | Start playing when the scene starts (off: a script calls `play()`) |
| Looping, Duration | Looping emitters run for as long as they play; with Looping off the emitter runs for one **Duration** (seconds), then stops |
| Auto Simulate | Off = only moves when a script calls `simulate(dt)` |
| Max Particles | The pool. Memory is reserved for this many; new particles are dropped while it's full |
| Emission Rate | New particles per second |
| Simulation Space | **Local**: particles move with the emitter (a jet flame). **Global**: they stay where they were born (a smoke trail) |
| Start: Lifetime / Speed / Size / Color | What every new particle starts with |

### Shapes
Particles are emitted along the emitter's **up** axis (or the Velocity module's **Direction**).

| Shape | Particles start | Settings |
|---|---|---|
| Point | At the centre, flying in every direction | — |
| Square | Anywhere on a flat rectangle | Extents (X and Z) |
| Circle | Anywhere on a flat disc | Radius |
| Box | Anywhere inside a box | Extents |
| Sphere | Anywhere inside a ball, flying outwards | Radius |
| Cone | On a disc, spreading outwards | Radius, Angle (0 = straight up) |

Rotate the emitter entity to aim the whole effect, or set the Velocity module's Direction.

## Modules

Each module has an enable box, its settings and a **Remove** button. They always run in a fixed order (forces → movement → looks), whatever order you add them in.

| Module | Does | Settings |
|---|---|---|
| **Velocity** | Moves particles. **Without it nothing moves** (the inspector warns you) | **Direction** (emission axis), **Drag** (slows them down) |
| **Gravity** | Pulls particles in a world direction | Gravity (default Earth, −9.81 down) |
| **Noise** | Swirling, turbulent motion | Strength, Frequency (swirl size), Scroll Speed |
| **Size Over Lifetime** | Changes size as particles age | Size Curve (× start size) |
| **Color Over Lifetime** | Changes colour and alpha as particles age | Color Gradient (× start colour) |
| **Rotation Over Lifetime** | Spins particles | Speed X / Y / Z curves, in degrees per second |

### Editing curves and gradients
Click the small preview to open the editor. The left edge is a particle's birth, the right edge its death.

| | Curve | Gradient |
|---|---|---|
| Add a key | Double-click the graph | Double-click the bar |
| Move a key | Drag the dot | Drag the marker under the bar |
| Remove a key | Right-click the dot | Right-click the marker |
| Exact values | Time / Value boxes for the selected key | Colour picker + Time for the selected key |
| Presets | Flat, Rise, Fall | Fade Out, Solid White |

Curves also have **Min / Max** to change the graph's vertical range (e.g. negative spin speeds).

## Renderers

| Renderer | Draws | Extra settings |
|---|---|---|
| **Sprite** | A camera-facing quad per particle | — |
| **Mesh** | A mesh per particle, rotated by the particle | Mesh |
| None | Nothing (simulation only) | — |

Shared settings:
- **Material** — how particles look: a material asset whose shader is a **particle shader**. Empty uses the engine's `particles.material`. To make your own, duplicate that material (or create one on `particle.mesl`) and set, in the material inspector:
  - **Texture** (`_albedo`, with *Use Albedo Tex*) — multiplied with the particle colour. Without one, sprites are soft round dots.
  - **Blend mode** — **Alpha** for smoke and dust; **Additive** for fire, sparks and magic (brightens, never darkens, needs no sorting).
  - **Emission** — glow, optionally tinted by the particle colour.
  - **Lit** — receive scene lighting. Usually off for glowing effects, on for dust and debris.
  
  A material whose shader isn't a particle shader is ignored with a warning (it would draw every particle at the emitter). Emitters can share one material; edits show immediately.
- **Sort By Distance** — alpha only; keeps near particles drawn over far ones. Costs CPU; turn off for faint effects where it doesn't show.
- **Alignment** — **View** (face the camera), **Velocity** (stretch along the direction of travel — sparks, rain), **Z Axis** (face the emitter's +Z — ground decals, shockwave rings).

Particles are always see-through: they don't cast shadows. Colours above 1 (e.g. bright additive sparks) glow with **Bloom** from the Post Process Stack ([Materials and Shaders Guide](Guide-Materials-and-Shaders#post-processing)).

## Recipes

**Fire** — Cone (angle 10), rate 40, lifetime 1, speed 1.5, size 0.4. Modules: Velocity, Noise (strength 1), Size Over Lifetime (1 → 0), Color Over Lifetime (yellow → orange → dark red, alpha to 0). Renderer: Sprite, with an additive particle material.

**Smoke trail** — Simulation Space Global, Circle, rate 20, lifetime 3, speed 0.5, size 0.6. Modules: Velocity (drag 0.5), Noise, Size Over Lifetime (0.5 → 2), Color Over Lifetime (grey, alpha 0.5 → 0). Renderer: Sprite, with an alpha particle material using a soft smoke texture.

**Debris burst** — Sphere, rate 0, Looping off, script calls `emit(30)`. Modules: Velocity, Gravity, Rotation Over Lifetime (X/Y/Z 180). Renderer: Mesh (a small rock), with a lit particle material.

**One-shot explosion** — Looping off, Duration 0.3, Play On Start off; the script calls `play()` when something blows up.

## From a script

```lua
local Burst = CLASS("Burst", Behaviour) {
    onStart = function(self)
        -- cast: nil if "Sparks" isn't a particle emitter
        self.emitter = MParticleEmitter(self:myEntity():find("Sparks"))
    end,

    onTick = function(self, dt)
        if self.emitter and SInput.pressedThisFrame(EKeyCode.Space) then
            self.emitter:emit(50)
        end
    end,
}

return Burst
```

Available: `play()`, `pause()`, `stop()`, `isPlaying()` / `isPaused()` / `isStopped()`, `getLooping()` / `setLooping(on)`, `getDuration()` / `setDuration(seconds)`, `simulate(dt)`, `emit(count)`, `clear()`, `getAliveCount()`, `getEmissionRate()` / `setEmissionRate(rate)`, `getAutoSimulate()` / `setAutoSimulate(on)`.

## Performance tips
- **Max Particles** costs memory even when unused (about 160 bytes per particle). Keep it close to `rate × lifetime`.
- Alpha particles are sorted every frame; prefer **Additive** or turn off **Sort By Distance** for big, faint effects.
- Noise and Rotation Over Lifetime are the most expensive modules; large emitters spread them over several CPU cores automatically.
