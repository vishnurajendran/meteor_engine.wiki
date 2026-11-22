
Back to [Home](Home) · Prev: [Particles Guide](Guide-Particles) · Next: [UI Guide](Guide-UI)

How to bring an animated character into Meteor, play its clips, attach things to its bones and make it look at things. How it works inside: [Animation](Animation).

## 1. Import the character

1. Drop a rigged `.glb` / `.gltf` / `.fbx` into your project's `assets/` folder (Mixamo exports work).
2. Select it in the **Assets** window. The asset inspector shows **Import Settings**:
   - **Import As** — leave on **Auto (detect)** the first time. A file with skinned meshes becomes a **Skeletal Mesh**; a file with only animations becomes **Animation Only**; anything else is a **Static Mesh**.
   - **Scale Factor** — e.g. `0.01` for a centimetre-scale glTF. (FBX is already converted from centimetres.)
   - **Pivot** — *File Origin*, *Center* or *Bottom Center*.
   - **Max Bone Influences** — 8 by default; 0 keeps them all.
   - **Sample Rate** — keys per second for clips (30 default; higher is smoother for fast motion but uses more memory).
3. Click **Save & Reimport**. The inspector then lists the bones, root bone, influences per vertex and every clip in the file.

> **Animations in separate files**
>
> Export each extra animation (or a pack of them) as its own file and set **Import As → Animation Only**. Clips match bones **by exact name**, so they work on any character whose bone names are the same.

> **Changing Import As later**
>
> Switching a model between Static and Skeletal changes what kind of asset it is. Entities in the open scene that used it would break, so the editor asks whether to **Swap** them for the right entity type. It keeps their name, parent, transform, materials, script and children.

## 2. Put it in the scene

Drag the skeletal mesh asset into the Scene view or Hierarchy, or use **Add → 3D Object → New Skeletal Mesh** and assign the mesh in the inspector. Assign materials to its slots like a static mesh.

In the inspector:

| Setting | What it does |
|---|---|
| **Default Clip** | The clip that plays when the game starts |
| **Play On Start** | Start the default clip automatically |
| **Loop** | Whether the default clip loops |
| **Speed** | Playback speed (1 = normal) |
| **Culling Mode** | What happens off-screen: *Advance Time Only* (default — time keeps running, nothing is computed), *Pause*, or *Always Animate* |
| **Additional Animation Sources** | Animation-only files (or other skeletal meshes) whose clips this character can play. Later sources override clips of the same name |
| **Available Clips** | Every clip the character can play, with its status. *Warning* is normal for upper-body clips; *Unavailable* says why (e.g. no bones match) |

**Preview without pressing Play:** pick a clip under **Preview**, press Play, and scrub the time slider. Preview isn't saved. **Show Skeleton** draws the bones.

## 3. Play clips from Lua

Put a script on the skeletal mesh entity:

```lua
local Hero = CLASS("Hero", Behaviour) {
    runSpeed = 4,

    onStart = function(self)
        self._mesh = MSkeletalMeshEntity(self:myEntity())
    end,

    onTick = function(self, dt)
        local mesh = self._mesh
        if mesh == nil then return end

        if SInput.isDown(EKeyCode.W) then
            mesh:playClip("Run", 0.2, true)       -- crossfade over 0.2 s, loop
        else
            mesh:playClip("Idle", 0.3, true)
        end

        if SInput.pressedThisFrame(EKeyCode.Space) then
            mesh:playClip("Jump", 0.1, false)     -- plays once
        end
    end,

    -- called when a non-looping clip reaches its end
    onClipFinished = function(self, clipName)
        if clipName == "Jump" then
            self._mesh:playClip("Idle", 0.2, true)
        end
    end,
}

return Hero
```

Calling `playClip` every frame with the clip that's already playing does nothing, so the pattern above is fine.

> **Pass every argument from Lua**
>
> In C++ `playClip(name, blendTime = 0.2, loop = true)` and `stop(blendTime = 0.2)` have defaults, but the Lua bindings don't carry them over. Always pass them: `mesh:playClip("Run", 0.2, true)`, `mesh:stop(0.2)`.

Other useful calls: `mesh:stop(0.2)` (fade back to the bind pose), `mesh:setSpeed(1.5)`, `mesh:isPlaying()`, `mesh:getCurrentClip()`, `mesh:getNormalizedTime()` / `setNormalizedTime(t)`, `mesh:hasClip("Run")`, `mesh:getClipNames()`, `mesh:setCullingMode(EAnimationCullingMode.AlwaysAnimate)`.

## 4. Attach things to bones — Bone Socket

To hold a sword in the right hand:

1. Select the character, then **Add → Animation → Bone Socket**. It's created as a direct child of the character (it must stay one).
2. In the socket's inspector, pick the bone (e.g. `mixamorig:RightHand`).
3. Parent the sword under the socket. Tune **Offset Position / Rotation / Scale** to seat it in the palm — this works in edit mode with the preview clip playing.
4. **Follow Position / Rotation / Scale** choose what the socket copies from the bone. Turn on **Keep Updated Offscreen** if gameplay (hitboxes, muzzle points) needs the bone while the character isn't visible.

From Lua you can read bones directly too: `mesh:getBoneWorldPosition("mixamorig:Head")`. Do it in `onLateTick` to get this frame's pose.

## 5. Make a bone look at something — Bone Control

1. Select the character, **Add → Animation → Bone Control**, and pick a bone (e.g. the head). Picking snaps the control to the bone and sets its aim and up axes; the gizmo shows them (blue = aim, yellow = up).
2. Set **Mode** to *Additive* (keeps the idle motion, adds the look on top) and **Max Angle** to ~70 so the head stops at a natural limit. **Turn Speed** smooths the motion; **Blend Time** fades the look in and out.
3. From a script:

```lua
-- on the character's script
onStart = function(self)
    local scene  = MSceneManager.getSceneManagerInstance():getActiveScene()
    local head   = MBoneControlEntity(scene:find("Hero/HeadLook"))   -- the control under the character
    local target = scene:find("Player")
    if head and target then head:setLookTarget(target) end
end,
```

`head:clearLookTarget()` fades back to the animation; `head:lookAt(point)` aims for one frame only. Without a target, rotating the control entity itself rotates the bone (in *Override* mode it replaces the animation).

## 6. Edit the pose yourself — onPostAnimate

For custom procedural tweaks, define `onPostAnimate` on the character's script. It runs after the clip and bone controls, before the mesh is drawn — the only time pose writes are accepted.

```lua
onStart = function(self)
    self._mesh  = MSkeletalMeshEntity(self:myEntity())
    self._spine = self._mesh:findBoneIndex("mixamorig:Spine1")   -- look up once
end,

onPostAnimate = function(self, dt)
    local t = self._mesh:getBoneLocalTransform(self._spine)
    t.rotation = SQuaternion.fromEuler(0, 20, 0) * t.rotation      -- twist the torso
    self._mesh:setBoneLocalTransform(self._spine, t)
end,
```

## Tips and limits

- Clips match bones **by exact name**. A clip from a rig with different bone names shows as *Unavailable* — there's no retargeting yet.
- Up to 3 clips blend at once (during crossfades). There's no state machine, blend tree, layers or root motion yet — drive transitions from your script.
- Characters off-screen cost almost nothing with the default culling mode; use *Always Animate* only when you need the pose every frame.
- Click-selecting a character in the Scene view uses its bind pose, not the animated pose.
