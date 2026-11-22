
Back to [Home](Home) · Prev: [Editor Guide](Guide-Editor) · Next: [Materials and Shaders Guide](Guide-Materials-and-Shaders)

Game logic in Meteor is written in **Lua 5.4**. How the scripting system works internally: [Scripting](Scripting).

## Setup: VS Code
Double-clicking a script opens **VS Code** with your project as the workspace. Install the **Lua (sumneko / LuaLS)** extension. The editor writes `.vscode/settings.json` and keeps engine type definitions plus an index of your own scripts in `.engine_data/scripting/`, so you get autocomplete for engine classes, your classes and `import()`.

## Your first script

1. Assets → right-click → **Create → Script → Lua**, name it `Spinner`.
2. Open it and fill it in:

```lua
local Spinner = CLASS("Spinner", Behaviour) {
    degreesPerSecond = 90,          -- shows in the Inspector; tunable per entity

    onTick = function(self, dt)
        local e = self:myEntity()
        local turn = SQuaternion.fromEuler(0, self.degreesPerSecond * dt, 0)
        e:setRelativeRotation(turn * e:getRelativeRotation())
    end,
}

return Spinner
```

3. Select a cube, and in the Inspector drag `Spinner.lua` onto **Script**.
4. Press **Play**.

## The shape of a script

```lua
MODULE "game.player"                         -- optional; default "meteor.game"

local PlayerController = CLASS("PlayerController", Behaviour) {
    -- fields (defaults) --------------------------------------------
    speed = 5,              -- public: number/bool/string → shown in the Inspector
    _hits = 0,              -- leading underscore: private, not shown

    -- callbacks ------------------------------------------------------
    onStart     = function(self) end,
    onTick      = function(self, dt) end,
    onFixedTick = function(self, fdt) end,
    onLateTick  = function(self, dt) end,
    onStop      = function(self) end,

    -- your own methods -----------------------------------------------
    takeDamage = function(self, amount) self._hits = self._hits + amount end,
}

return PlayerController
```

Rules:
- The names in `MODULE "..."` and `CLASS("...")` must be **plain string literals**. The editor reads them from the file without running it.
- The file must **`return`** the class.
- Every method takes `self` first. Call methods with `:` — `self:takeDamage(5)`.
- Fields set through `self` belong to that entity; the defaults in the class table are shared.

| Callback | Runs |
|---|---|
| `onStart(self)` | Once, when the entity starts during play |
| `onTick(self, dt)` | Every frame (`dt` = seconds since last frame) |
| `onFixedTick(self, fdt)` | Every physics step (60 per second by default) — use for forces |
| `onLateTick(self, dt)` | Every frame after all `onTick`s — use for cameras that follow things |
| `onStop(self)` | When the entity is destroyed or play stops |
| `onPostAnimate(self, dt)` | Skeletal meshes only: edit the pose before it is drawn ([Animation Guide](Guide-Animation)) |
| `onClipFinished(self, clipName)` | Skeletal meshes only: a non-looping clip ended |

Scripts run **only in Play mode** (and always in a published game).

## Working with your entity

```lua
local e = self:myEntity()

local p = e:getWorldPosition()                  -- SVector3
e:setWorldPosition(p + SVector3(0, 1, 0) * dt)
e:setRelativeScale(SVector3(2))                 -- uniform scale
local fwd = e:getForwardVector()                -- note: "forward" is -Z
e:setEnabled(false)
e:getName(); e:getParent(); e:getChildren()
e:destroy()
```

## Input

```lua
if SInput.isDown(EKeyCode.W) then ... end              -- held
if SInput.pressedThisFrame(EKeyCode.Space) then ... end -- just pressed
if SInput.pressedAndReleased(EKeyCode.E) then ... end   -- just released
if SInput.isShiftDown() then ... end

local pos   = SInput.getMousePos()                    -- SVector2, game viewport pixels
local delta = SInput.getMouseDelta()                  -- movement since last frame
if SInput.mouseButtonPressedThisFrame(EMouseButton.Left) then ... end
local scroll = SInput.getMouseScrollDelta()           -- -1..1, positive = up

SCursor.setCursorState(ECursorState.Locked)           -- mouse-look (Escape unlocks in the editor)
if SInput.isUIConsumingMouse() then ... end            -- the game UI took this click
```
More in [Input](Input). HUDs and menus: [UI Guide](Guide-UI).

## Math

```lua
local v = SVector3(1, 2, 3)          -- also SVector3() and SVector3(5)
v = v:normalized() * 3
local d = SVector3.distance(a, b)
local up = SVector3.up()             -- also down/left/right/forward(-Z)/back, zero, one
local q = SQuaternion.fromEuler(0, 45, 0)      -- DEGREES
local q2 = SQuaternion.fromAxisAngle(SVector3.up(), 90)
local rotated = q * SVector3.forward()
MMath.clamp(x, 0, 1); MMath.DEG2RAD; MMath.approximately(a, b)
```

> **Quaternion constructor order**
>
> `SQuaternion(w, x, y, z)` — **w first**. Prefer `SQuaternion.fromEuler` / `fromAxisAngle` / `lookRotation` / `identity()`.

## Logging
```lua
MLogger.info("Spawned " .. self:myEntity():getName())
MLogger.warn("low health"); MLogger.error("something broke")
```
Messages show in the editor Console with your script's file and line.

## Talking to other entities

```lua
local scene  = MSceneManager.getSceneManagerInstance():getActiveScene()
local door   = scene:find("Level/Door")              -- path of names from the scene root
local camera = MCameraEntity(scene:find("Main Camera"))   -- cast: nil if it isn't a camera
if camera then camera:setFov(70) end
```

**Calling another script:**
```lua
local Health = import("game.combat.Health")    -- namespace.ClassName
local h = Health(other:getScript())            -- nil if that entity's script isn't a Health
if h then h:takeDamage(10) end
```

## Engine types you can use
Entities: `MSpatialEntity`, `MCameraEntity`, `MStaticMeshEntity`, `MSkeletalMeshEntity`, `MBoneSocketEntity`, `MBoneControlEntity`, `MPointLight`, `MSpotLight`, `MDirectionalLight`, `MAmbientLightEntity`, `MSkyboxEntity`, `MProceduralSkyboxEntity`, `MAudioSource`, `MAudioListener`, `MCollisionBodyEntity` and the shape bodies.
Others: `MAssetManager`, `MSceneManager`, `MScene`, `MApplication`, `SInput`, `MLogger`, math types, `SCollisionData`, `SOverlapData`.
The full list with every method is in `.engine_data/scripting/symbols/lua/meteor_api.lua` — or just let autocomplete show you.

## Audio
```lua
local src = MAudioSource(self:myEntity())
if src then src:play() end
local clip = MAssetManager.find("assets/audio/hit.wav")
if src and clip then src:playOneShot(clip) end
```

## Assets
Scripts get one handle type, `MAssetHandle`:
```lua
local handle = MAssetManager.find("assets/ui/logo.png")    -- or .findById(id), .findByReference("guid:…")
if handle:isValid() then
    local tex = MTextureAsset(handle:get())   -- cast to the concrete type; use it now, don't store it
end
```
Engine functions that take an asset (`setClip`, `playOneShot`, `setStaticMeshAsset`, …) accept an `MAssetHandle` directly. A handle to the wrong kind of asset becomes a null handle. `MAssetHandle.none()` clears a slot.

## Physics
```lua
local body = MCollisionBodyEntity(self:myEntity())
body:applyForce(SVector3(0, 10, 0), EForceMode.Impulse)
body.receiveCollisionEvents = true      -- or tick it in the Inspector

-- define any of these and the engine calls them:
onCollisionEnter = function(self, data)
    MLogger.info("hit " .. (data.otherEntity and data.otherEntity:getName() or "?"))
end,
onTriggerEnter = function(self, data) end,
```
More: [Physics Guide](Guide-Physics).

## Tuning per entity
Public fields (numbers, booleans, strings, names not starting with `_`) appear in the Inspector under **Behaviour Tuning** once the script compiles. Change them per entity; unchanged fields follow the script's default. Overrides are remembered per script, so switching an entity to another script and back keeps them.

## Errors
- **Compile errors** show in the Console as soon as you save, and **Play stays disabled** until they're fixed.
- **Runtime errors** (inside callbacks) are logged with file and line; the game keeps running.

## Limits to know
- One script per entity. To combine behaviours, use child entities or have one script `import` helpers.
- No raycasts, spawning entities or timers from Lua yet ([Roadmap](Roadmap)).
- `dt` is real (wall-clock) seconds since the previous frame, capped at 0.25 s. Very long frames (a hitch, dragging the window) are counted as 0.25 s.
