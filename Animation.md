
Back to [Home](Home) · Prev: [Job System](Job-System) · Next: [UI](UI) · User guide: [Animation Guide](Guide-Animation)

Skeletal animation landed in **November 2026** (PR #27). It covers importing rigged models and animation-only files, playing and crossfading clips, culling, bone sockets and bone controls (look-at), a scriptable pose hook, and skinning on the GPU (compute shader) with a CPU fallback.

Code lives in two places:

| Folder | What |
|---|---|
| `src/core/engine/3d/skeletal/` | Data and entities: `SSkeleton`, `MAnimClip`, `MSkeletalMesh`, `MSkeletalMeshAsset`, `MAnimClipAsset`, `MSkeletalModelLoader`, `MSkeletalMeshEntity`, `MBoneSocketEntity`, `MBoneControlEntity` |
| `src/core/engine/3d/model/` | `MModelAssetImporter` and `SModelImportSettings` — the one importer for every model file |
| `src/core/engine/3d/common/` | `MMeshEntityBase` (shared by static and skeletal mesh entities), `SVertex` |
| `src/core/engine/animation/` | Runtime: `MAnimationSubsystem`, `SAnimationPlayer`, pose evaluation, bone binding, bone modifiers, skinning backends |
| `post-build-copy-to-bin/common/meteor_assets/engine_assets/shaders/internal/skinning.mesl` | The compute skinning shader |

## Overview

```mermaid
flowchart LR
    subgraph import["Import — once per file"]
        direction TB
        F[/".gltf .glb .fbx .obj"/]:::data
        I{{"<b>MModelAssetImporter</b><br/>importAs from .meta"}}:::core
        SM["MStaticMeshAsset"]:::data
        SK["<b>MSkeletalMeshAsset</b><br/>meshes, skeleton, clips"]:::data
        AC["<b>MAnimClipAsset</b><br/>clips only"]:::data
        F --> I
        I -->|StaticMesh| SM
        I -->|SkeletalMesh| SK
        I -->|AnimationOnly| AC
    end

    subgraph scene["Scene"]
        direction TB
        E["<b>MSkeletalMeshEntity</b><br/>playback, clip table"]:::core
        SOC["MBoneSocketEntity"]:::core
        CTL["MBoneControlEntity"]:::core
        E --- SOC
        E --- CTL
    end

    subgraph frame["MAnimationSubsystem — every frame"]
        direction TB
        P["1 · advance clips, cull<br/><i>main thread</i>"]:::step
        J["2 · sample + blend poses<br/><i>MParallel::forEach</i>"]:::hot
        M["3 · bone modifiers<br/>+ onPostAnimate"]:::step
        W["4 · re-walk edited bones"]:::step
        S["5 · bone sockets"]:::step
        K["6 · skinning<br/>GPU compute / CPU"]:::hot
        P --> J --> M --> W --> S --> K
    end

    R(["Render pipeline<br/>draws skinned buffer"]):::app

    SK --> E
    AC -. animation source .-> E
    E -->|instance handle| P
    K --> R

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style import fill:transparent,stroke:#e0952a,stroke-dasharray:4 3
    style scene fill:transparent,stroke:#4a90d9,stroke-dasharray:4 3
    style frame fill:transparent,stroke:#3fa75a,stroke-width:1.5px
```

## Importing models

There is now **one importer for all model files**: `MModelAssetImporter` (it replaced `MStaticMeshAssetImporter`). It reads `importAs` from the asset's `.meta` and builds the matching asset class:

| `importAs` | Asset class | Contents |
|---|---|---|
| `Auto` | detected once, then written back | see below |
| `StaticMesh` | `MStaticMeshAsset` | Meshes only. Rigged files import in bind pose; bones are ignored |
| `SkeletalMesh` | `MSkeletalMeshAsset` | Skinned sub-meshes, the skeleton and the file's embedded clips |
| `AnimationOnly` | `MAnimClipAsset` | Every clip (take) in the file, no meshes |

`Auto` is resolved by `MSkeletalModelLoader::detect` on the first import: meshes with bones → `SkeletalMesh`; no meshes but animations → `AnimationOnly`; anything else (or an unreadable file) → `StaticMesh`. The result is written back to the `.meta`, so later loads skip detection. Read-only sources (published games) never write.

### Import settings

Saved in the `.meta` under `<meshImport>` (`SModelImportSettings`) and edited in the asset inspector (**Import Settings → Save & Reimport**):

```xml
<asset_id id="...">
    <meshImport>
        <importAs>Auto</importAs>               <!-- Auto | StaticMesh | SkeletalMesh | AnimationOnly -->
        <scaleFactor>0.01</scaleFactor>
        <pivot>FileOrigin</pivot>               <!-- FileOrigin | Center | BottomCenter (or 0 / 1 / 2) -->
        <maxBoneInfluences>8</maxBoneInfluences> <!-- 0 = no limit -->
        <sampleRate>30</sampleRate>             <!-- keys per second for resampled clips -->
    </meshImport>
</asset_id>
```

| Setting | Default | Notes |
|---|---|---|
| `scaleFactor` | 1.0 | Applied to vertex positions, bone translations, inverse-bind matrices and clip translation keys alike. FBX is already converted from centimetres by Assimp |
| `pivot` | `FileOrigin` | For skeletal meshes the pivot becomes `SSkeleton::rootOffset` instead of a vertex shift, so bind-space vertices stay untouched |
| `maxBoneInfluences` | 8 | Each vertex's influences are sorted by weight, cut to this count and renormalised. A vertex with none gets one at full weight on the node that holds its mesh |
| `sampleRate` | 30 | Every clip track is resampled to evenly spaced keys at this rate |

> **Changing importAs changes the C++ class**
>
> A plain reload can't turn an `MStaticMeshAsset` into an `MSkeletalMeshAsset`, so **Save & Reimport** calls `MAssetManager::reimportAsset`, which destroys and recreates the asset. Entities that pointed at the old class now resolve to nothing; the editor offers to **swap** them for the right entity type (`MMeshEntitySwapper`, `src/editor/editor_utils/`), keeping name, parent, transform, material slots, script and children.

### Loader rules (`MSkeletalModelLoader`)

- Vertices stay in **bind space** — node transforms are not baked in with `PreTransformVertices`.
- FBX pivots are not preserved, so no `$AssimpFbx$` helper bones appear.
- Bone names are kept **exactly** as authored (no prefix stripping, no case folding).
- Every node becomes a bone, stored **parent-first** in depth-first pre-order.
- A lone take with a generic name (`mixamo.com`, `Take 001`, …) is named after the file.

## Data model

### `SSkeleton` (`skeleton.h`)

Plain data owned by `MSkeletalMeshAsset`. Bones (`SBone`: name, parent, `subtreeEnd`, `inverseBind`, `bindPose`, `isDeformBone`) are stored parent-first, so:

- a bone's parent always has a lower index — walking `0..n` builds model space;
- a bone's subtree is the contiguous range `[i, subtreeEnd)`.

`rootOffset` (the import pivot) is applied in front of every root bone. `rootBone` is the first deform bone with no deform ancestor; a clip with no track for it can't play on this skeleton. Skeletons and clips get never-reused ids from `nextAnimationDataId()`, so caches key on ids rather than pointers (a reloaded asset at the same address never picks up a stale table).

### `MAnimClip` (`anim_clip.h`)

One clip: a track per animated bone, keyed by **bone name**, each with position / rotation / scale key arrays. Because tracks are resampled on import, sampling is an index (`i = t × rate`) plus a lerp (slerp for rotations) between two keys — no key search. A channel that never changes keeps a single key.

### Bone binding (`bone_binding.h`)

The first time a clip is used on a skeleton, `MBoneBinding::getBinding` builds a track → bone table and caches it per *(clip, skeleton)* pair (main thread only; jobs only read). Every name lookup goes through `resolveBoneIndex`, so retargeting/name mapping can be added there later without touching anything else. v1 matches names exactly: tracks with no bone are ignored; bones with no track stay in bind pose.

| `EClipStatus` | Meaning |
|---|---|
| `Available` | Every deform bone has a track |
| `Warning` | Some bones matched — normal for upper-body clips or extra socket/IK/face bones. Still playable |
| `Unavailable` | No bones matched, or the skeleton's root bone has no track |
| `Overridden` | A later animation source has a clip with the same name |

### Clip sources

Anything implementing `IAnimationClipSource` (`MSkeletalMeshAsset`, `MAnimClipAsset`) can feed clips to an entity. `MSkeletalMeshEntity` builds a **clip table** whenever the mesh or sources change (reloads included):

1. the mesh asset's own embedded clips,
2. each additional source in list order — a later clip with the same name **overrides** the earlier one.

Duplicate sources are skipped. Embedded clips are never saved in the scene; they are rebuilt from the mesh whenever it resolves, so a re-exported file's new clip shows up without editing the scene.

## Entities

### `MMeshEntityBase`

New abstract base for `MStaticMeshEntity` and `MSkeletalMeshEntity`. It owns material slots (including legacy serialisation formats and resizing to the sub-mesh count), `castsShadow`, world bounds, the error-material fallback and the bounds gizmo. Subclasses own the mesh reference and build render items.

### `MSkeletalMeshEntity`

| Field | Default | |
|---|---|---|
| `meshAsset` | — | `TAssetRef<MSkeletalMeshAsset>` |
| `defaultClip` | `""` | Kept even if the clip disappears (the inspector shows it red) |
| `playOnStart` | `true` | Plays `defaultClip` in `onStart` |
| `loop` | `true` | Whether the default clip loops |
| `speed` | `1.0` | Playback speed multiplier |
| `cullingMode` | `AdvanceTimeOnly` | See below |
| `castsShadow`, material slots | | From `MMeshEntityBase` |
| animation sources | | Ordered list of `TAssetRef<MAsset>` (clip or skeletal mesh assets) |

**Playback API** (all bound to Lua — the bindings don't carry C++ default arguments, so pass every argument from Lua): `playClip(name, blendTime = 0.2, loop = true)`, `stop(blendTime = 0.2)`, `setSpeed/getSpeed`, `isPlaying`, `getCurrentClip` (highest-weight clip), `getNormalizedTime/setNormalizedTime`, `hasClip`, `getClipNames`, `getCullingMode/setCullingMode`. Playing the clip that is already the newest entry is a no-op that returns `true`; an unknown or unavailable clip returns `false` and logs why.

**Bones:** `getBoneWorldPosition/Rotation(name)`, `getBoneCount`, `getBoneName(i)`, `findBoneIndex(name)`, `getBoneLocalTransform(i)`, `getBoneModelPosition/Rotation(i)`, and `setBoneLocalTransform(i, STransform)` — writes only take effect inside `onPostAnimate`; elsewhere they are ignored with a one-time warning (the next evaluation would overwrite them anyway). Look bone indices up once and cache them.

**Events:** `onClipFinished` (`TMulticastDelegate<const SString&>`) fires when a non-looping clip reaches its end. The entity's Lua script also receives `onClipFinished(clipName)` and `onPostAnimate(dt)` if it defines them (`scripting_call_symbols.h`).

#### Culling modes (`EAnimationCullingMode`)

| Mode | While outside every camera's view |
|---|---|
| `AdvanceTimeOnly` (default) | Clip time and `onClipFinished` keep going; no bones, modifiers, `onPostAnimate` or skinning |
| `Pause` | Nothing updates; playback resumes where it stopped |
| `AlwaysAnimate` | Full evaluation and skinning, as if visible |

Visibility uses last frame's bounds: the deform-joint box grown by a per-axis padding measured at import (`jointBoundsPadding`), so bounds follow the pose without touching vertices.

### `MBoneSocketEntity` — a bone drives an entity

Must be a **direct child** of an `MSkeletalMeshEntity`. Anything parented to the socket (a sword, hitbox, muzzle point) follows the bone. The socket's local transform is `bone_model × offset`; `followPosition` / `followRotation` / `followScale` choose which parts apply. `boneName` is saved by name so it survives reimports. `keepUpdatedOffscreen` forces bone evaluation (not skinning) while the character is culled, for gameplay like hitboxes. Works in edit mode too (bind pose or the preview clip), so offsets can be tuned without pressing Play.

### `MBoneControlEntity` — an entity drives a bone

Also a direct child of the skeletal mesh. Either copies its own rotation (relative to the mesh entity, i.e. skeleton model space) onto the bone, or aims the bone at a target.

| Field | Default | |
|---|---|---|
| `boneName` | | |
| `mode` | `Additive` | `Override`: the control's rotation replaces the animation. `Additive`: the change since the control was snapped to the bone is added on top of the animation |
| `weight` | 1.0 | Blend between animated and control rotation |
| `maxAngle` | 0 | Degrees from the animated rotation; 0 = no limit. ~70° makes a head look that keeps idle motion and holds at the limit when the target goes behind |
| `aimAxis` / `upAxis` | +Z / +Y | In the bone's frame; set on snap to the character's forward and up |
| `turnSpeed` | 0 | Degrees per second; 0 = instant |
| `blendTime` | 0.2 | Fade in/out on `setLookTarget` / `clearLookTarget` |

API: `lookAt(worldPoint)` (this frame only), `setLookTarget(entity)`, `clearLookTarget()`, `hasLookTarget()`, `snapToBone()` (called by the editor when a bone is picked), `isBoneValid()`. Two controls on one bone: the last in hierarchy order wins. Works in edit mode.

## The animation frame

`MAnimationSubsystem` is registered by both applications. Like physics, `canTick()` is false — the application calls `update(dt)` directly **between the scene's update and lateUpdate**:

```
onTick → animation → bone modifiers → onPostAnimate (pose editable)
       → sockets → skinning → onLateTick (pose read-only, final)
```

So a `playClip` from `onTick` shows the same frame, and `onLateTick` code (cameras, attached weapons) sees this frame's bones.

Inside `update`:

1. **Main thread** — resolve meshes, clip tables and clip pointers; advance clip times and crossfades; decide per instance what to do this frame (culling); report finished clips.
2. **Jobs** — one task per instance via `MParallel::forEach` ([Job System](Job-System)): sample, blend, walk bones parent-first to local / model / skinning matrices and the joint box. Each task writes only its own instance.
3. **Main thread** — bone modifiers (parent-first), then `onPostAnimate`.
4. **Main thread** — re-walk instances whose bones changed in step 3.
5. **Main thread** — bone sockets, so they see the edited pose.
6. **Main thread** — one upload of every instance's skinning matrices, one dispatch per visible sub-mesh, one barrier.

Skinning runs **once per frame, not per view**: the editor's scene view, game view and thumbnails all draw the same output buffers.

Runtime pose data lives in the subsystem's **instance pool** (`SAnimInstance`), not on the entity. The entity holds an `SAnimInstanceHandle` (index + generation), registering on construction and unregistering on exit/destruction — the same pattern as its render-queue registration.

### Playback and crossfades (`SAnimationPlayer`)

A plain struct holding up to **3** active entries (clip, time, weight, loop). `play()` adds an entry whose weight rises 0 → 1 over `blendTime` while the others fall proportionally; entries at weight 0 are dropped, and a fourth entry mid-blend drops the oldest. The player never dereferences clip pointers itself (it keeps name + duration), so it is safe to query while pointers are stale; the subsystem refreshes them before every evaluation. A future state machine is meant to be another driver of this same struct.

### Bone modifiers (`IBoneModifier`)

Anything that edits the evaluated pose before `onPostAnimate` and skinning. The subsystem gathers modifiers from the skeletal mesh entity's **direct children** each frame and runs them in parent-first bone order (`getModifierSortKey`), so a modifier sees its ancestors' edits. They write through `SPoseEditContext::setLocal`, which immediately re-walks that bone's subtree. `MBoneControlEntity` is the first implementation; two-bone IK is the intended next one.

## Skinning

`ISkinningBackend` turns bind-pose vertices plus this frame's skinning matrices (`model × inverseBind`) into each entity's own vertex buffer in `SVertex` layout, which every render pass then draws unchanged.

| Backend | How |
|---|---|
| `MGpuSkinningBackend` (default) | Compute shader `skinning.mesl`: one invocation per vertex, `local_size_x = 64`. Five SSBOs (bind pose, per-vertex influence offsets, influences, bones, output). Binding points are picked at runtime from the top of the range, clear of the lighting system's `LIGHT_INDEX_DYNAMIC`. Optional GPU timer queries feed the profiler |
| `MCpuSkinningBackend` | `MParallel::forEach` on the CPU, then an upload — a reference for when the GPU output looks wrong |

If the GPU backend can't initialise (e.g. not enough SSBO binding points), the subsystem logs a warning and switches to the CPU backend. `MAnimationSubsystem::setSkinningBackend` switches at runtime.

Influences are **variable-length** per vertex (an offsets buffer of `vertexCount + 1`), so a mesh authored for 4 influences costs the same as a fixed-4 layout and only vertices that use more pay more. Vertex buffers are indexed as raw `float[]` because std430 would pad a `vec3` to 16 bytes while `SVertex` is 8 packed floats.

## Shader classes (refactor)

To support compute skinning, `MShader` was split (`src/core/graphics/core/shader/`):

| Class | Is |
|---|---|
| `MShaderBase` | GL program, compile state, declared properties, uniform setters |
| `MStandardShader` | Vertex + fragment passes — what materials, render stages and post effects draw with (the old `MShader`) |
| `MComputeShader` | A `.mesl` with a `#COMPUTE_PASS` (GL 4.3+). Never drawn with: code binds it, sets buffers/uniforms (`setStorageBlockBinding`), and `dispatch()`es |

`MShaderAsset::getShader()` returns the `MStandardShader` (or null for a compute shader), `getComputeShader()` the reverse, `getShaderBase()` either. Compute shaders get their own asset-browser icon. See [Rendering](Rendering#shaders-mesl).

## Editor support

- **Add → 3D Object → New Skeletal Mesh**, **Add → Animation → Bone Socket / Bone Control**. Sockets and controls are created under the selected skeletal mesh (or at the root, with an inspector warning).
- Dragging a skeletal mesh asset into the scene spawns an `MSkeletalMeshEntity`.
- **Skeletal mesh inspector:** mesh, materials, Cast Shadow, *Playback* (Default Clip, Play On Start, Loop, Speed, Culling Mode), *Additional Animation Sources* (add/remove/reorder), *Available Clips* table with status, duration, source and the reason a clip is unavailable, an edit-mode **Preview** (pick a clip, Play/Stop, scrub — not saved), **Show Skeleton** and **Show Mesh Bounds**.
- **Bone socket / bone control inspectors** with a bone picker; picking a bone on a control calls `snapToBone()`. Controls draw their aim (blue) and up (yellow) axes as gizmos.
- **Model asset inspector:** Import Settings (Import As, Scale Factor, Pivot, Max Bone Influences, Sample Rate) with **Save & Reimport**; stats (sub-meshes, vertices, triangles, bones, influences/vertex, root bone) and the clip list (name, duration, tracks).
- Scene-view click picking also tests skeletal meshes.

## Strengths and weaknesses

**Strengths**
- Pose evaluation is data-oriented and parallel; skinning is one upload + one dispatch per sub-mesh per frame, shared by every view.
- Clean seams for what's next: name resolution in one function (retargeting), a playback struct a state machine can drive, a modifier interface for IK.
- Clip binding by name means animation-only files work without a shared skeleton asset.
- Edit-mode preview, sockets and controls make setup possible without pressing Play.

**Weaknesses / not yet**
- No animation state machine, blend trees, layers/masks or root motion; at most 3 clips blend at once.
- No retargeting — names must match exactly.
- No IK beyond the look-at bone control.
- No animation events/notifies other than `onClipFinished`.
- The skeleton is owned by the mesh asset (no shared skeleton assets).
