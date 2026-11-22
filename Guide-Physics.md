
Back to [Home](Home) · Prev: [Materials and Shaders Guide](Guide-Materials-and-Shaders) · Next: [Publishing Guide](Guide-Publishing)

How physics works internally: [Physics](Physics).

## Collision bodies
**Add → Physics →** Box, Sphere, Capsule, Cylinder, Mesh or Convex Hull Collision Body. A collision body is an entity: give it a child mesh to see it, or make it the child of what it should collide for.

| Body type | Moves by | Use for |
|---|---|---|
| **Static** | Never | Floors, walls, level geometry |
| **Dynamic** | Physics (gravity, forces, collisions) | Crates, balls, debris |
| **Kinematic** | You (velocity) — not pushed by others | Moving platforms, doors |

- **Mesh** bodies use the exact mesh, but can only be static or kinematic.
- **Convex Hull** bodies wrap a mesh in a convex shape and can be dynamic.
- Compound shapes aren't supported. Use several bodies.

## Making a falling crate
1. Add → Physics → **Box Collision Body**. Set **Body Type: Dynamic**, tick **Affected By Gravity**, set the half extents (half the size per axis).
2. Right-click it → Add → Meshes → Primitives → **Cube** (a child, so it follows the body).
3. Add a static Box Collision Body under your floor.
4. Press Play.

Who moves whom: in the editor (not playing) the body follows the entity, so you can place things freely. During play, the body drives the entity.

## Settings on every body
Mass, gravity on/off and scale, linear/angular damping (drag), restitution (bounciness, 0–1), friction (0–1), **Is Sensor** (trigger), **Physics Layer**, and per-axis movement/rotation locks.

## Triggers and collision events
Events are **off by default** for performance. Turn on **Receive Collision Events** / **Receive Trigger Events** on the body, then define the callbacks in the script **on that same entity**:

```lua
onCollisionEnter = function(self, data)      -- data.otherEntity, data.contactPoint, data.contactNormal, data.penetration
end,
onCollisionStay  = function(self, data) end,  -- every physics step while touching
onCollisionExit  = function(self, data) end,  -- only data.otherEntity is filled in
onTriggerEnter   = function(self, data) end,  -- for sensors: data.otherEntity, data.overlapPoint
onTriggerStay    = function(self, data) end,
onTriggerExit    = function(self, data) end,
```
The editor warns at Play if a script defines these but the body has events switched off.

## Forces from scripts
```lua
local body = MCollisionBodyEntity(self:myEntity())
body:applyForce(SVector3(0, 0, -20), EForceMode.Force)          -- continuous, use in onFixedTick
body:applyForce(SVector3(0, 8, 0),  EForceMode.Impulse)         -- instant kick (jump)
body:applyTorque(SVector3(0, 5, 0), EForceMode.Acceleration)
body:setLinearVelocity(SVector3(0, 0, 0))
body:setRotationConstraints(false, true, false)                 -- only rotate around Y
```
Modes: `Force`, `Impulse`, `Acceleration` (ignores mass), `VelocityChange` (ignores mass, instant).

> **⚠️ Kinematic bodies**
>
> During play, setting a kinematic body's entity position is overwritten by the body. Move kinematic bodies with `setLinearVelocity` / `setAngularVelocity` for now.

## Physics layers
Each body is on one of 32 layers (default `Default`). Layer names and which layers collide are set in `.engine_data/settings/PhysicsSettings.xml` (no editor window yet). Each `<item>` row of `collisionMatrix` is a layer; a `1` in column N means "collides with layer N". Static bodies never collide with other static bodies.

## Tuning the simulation
In `.engine_data/settings/EditorSettings.xml`: `physicsTickRate` (steps per second, default 60), `gravity`, and the body/contact limits. These are baked into published games.
