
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

Who moves whom: in the editor (not playing) the body follows the entity, so you can place things freely. During play:
- **Dynamic** bodies drive the entity (physics moves them).
- **Kinematic** bodies follow the entity: move them by setting the entity's position/rotation from a script, and they push dynamic bodies out of the way.
- **Static** bodies stay where they were when play started. Moving one during play is ignored with a warning — make it kinematic instead.

## Settings on every body
Mass, gravity on/off and scale, linear/angular damping (drag), restitution (bounciness, 0–1), friction (0–1), **Is Sensor** (trigger), **Physics Layer**, and **Freeze Position / Freeze Rotation** X/Y/Z (lock that world axis — e.g. freeze rotation X and Z to keep a character upright).

## Triggers and collision events
Events are **off by default** for performance. Turn on **Receive Collision Events** / **Receive Trigger Events** on the body, then define the callbacks in the script **on that same entity**:

```lua
onCollisionEnter = function(self, data)      -- data.otherEntity, data.contactPoint, data.contactNormal, data.penetration
end,
onCollisionStay  = function(self, data) end,  -- once per physics step while touching
onCollisionExit  = function(self, data) end,  -- only data.otherEntity is filled in
onTriggerEnter   = function(self, data) end,  -- for sensors: data.otherEntity, data.overlapPoint
onTriggerStay    = function(self, data) end,
onTriggerExit    = function(self, data) end,
```
Events are per pair of bodies: touching a mesh collider with several triangles is still one Enter and one Exit. A body that falls asleep while touching (a crate resting on the floor) gets no Exit — it's still touching.

The editor warns at Play if a script defines these but the body has events switched off.

## Forces from scripts
```lua
local body = MCollisionBodyEntity(self:myEntity())
body:applyForce(SVector3(0, 0, -20), EForceMode.Force)          -- continuous, use in onFixedTick
body:applyForce(SVector3(0, 8, 0),  EForceMode.Impulse)         -- instant kick (jump)
body:applyTorque(SVector3(0, 5, 0), EForceMode.Acceleration)
body:setLinearVelocity(SVector3(0, 0, 0))
body:setRotationConstraints(false, true, false)                 -- only rotate around Y (true = free)
```
Modes: `Force`, `Impulse`, `Acceleration` (ignores mass), `VelocityChange` (ignores mass, instant).

> **Kinematic bodies**
>
> Move a kinematic body by moving its entity (`self:myEntity():setPosition(...)` in `onFixedTick` or `onTick`); the body follows every physics step.

## Physics layers
Each body is on one of 32 layers (default `Default`). Name layers and tick which layers collide in **Edit → Project Settings → Physics** (the grid shows layer 0 and every named layer; each pair appears once). Changes apply immediately, also during play; **Save** writes `.engine_data/settings/PhysicsSettings.xml`. Static bodies never collide with other static bodies.

## Tuning the simulation
**Gravity** is on the **Project Settings → Physics** page. `physicsTickRate` (steps per second, default 60) and the body/contact limits are in `.engine_data/settings/EditorSettings.xml`. All of these are baked into published games.
