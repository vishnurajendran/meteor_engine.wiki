
Back to [Home](Home) · Prev: [Data Tables](Data-Tables) · Next: [Physics](Physics)

Code: `src/core/graphics/core/` (pipeline, stages, post-processing, shaders, materials), `src/core/engine/{camera,lighting,skybox,texture,3d,sprite,postprocess,particles,gizmos}`, `src/core/window/`

OpenGL 4.6 core through GLEW, with an SFML window and context. Shaders use `GL_ARB_shading_language_include` for `#include`.

> **What changed in November 2026**
>
> The pipeline was rebuilt around a **depth/normal/surface prepass** and a **fullscreen (screen-space) lighting pass**, the frame moved to **linear HDR colour**, and transparents, cascaded sun shadows, emission, normal maps, specular, alpha cutout, a post-process stack, sprites and instanced particles were added. The old `MDepthRenderStage` / `depth.mesl` are gone.

## Overview

```mermaid
flowchart TB
    D["<b>IMeteorDrawable</b>"]:::core -->|submitRenderItem| Q[("<b>MRenderQueue</b>")]:::data
    Q -->|collectAll| P{{"<b>preRender</b><br/>collect, frustum cull,<br/>split opaque / transparent"}}:::app

    subgraph geo["Geometry"]
        direction LR
        C["Clear<br/><i>0</i>"]:::step --> PP["Prepass<br/><i>100</i>"]:::sub --> SH["Shadow<br/><i>200</i>"]:::sub --> SK["Skyboxes<br/><i>300</i>"]:::sub --> O["Opaque<br/><i>1000</i>"]:::sub
    end
    subgraph light["Lighting"]
        direction LR
        L["Lighting<br/><i>4000</i>"]:::hot --> R["Resolve<br/><i>4100</i>"]:::sub --> PO["Post: opaque<br/><i>4200</i>"]:::sub
    end
    subgraph final["Transparency and output"]
        direction LR
        T["Transparent<br/><i>4500</i>"]:::sub --> PE["Post: final<br/><i>6000</i>"]:::sub --> CO["Composite<br/><i>8000</i>"]:::app --> G["Gizmos<br/><i>8500, editor</i>"]:::editor --> UIS["Game UI<br/><i>8600</i>"]:::hot
    end

    P --> C
    O --> L
    PO --> T

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style geo fill:transparent,stroke:#3fa75a,stroke-dasharray:4 3
    style light fill:transparent,stroke:#bf8700,stroke-dasharray:4 3
    style final fill:transparent,stroke:#4a90d9,stroke-dasharray:4 3
```

## Colour space

Meteor renders in **linear** space (`core/graphics/core/color_space.h`):
- Colour textures are uploaded as sRGB and decoded by the GPU when sampled.
- Colours authored in the editor (material colours, light colours) are sRGB and converted to linear before they reach a shader (`SShaderPropertyValue` colours are converted inside `setPropertyValue`).
- Every stage writes linear values into **HDR** (RGBA16F) buffers.
- `MCompositeStage` encodes linear → sRGB **once**, at the very end.

Anything drawn to the screen outside the pipeline (ImGui, gizmos after the composite) stays sRGB. `MColorSpace::srgbToLinear / linearToSrgb` are the exact piecewise functions.

> **No tonemapping yet**
>
> The composite clamps to 0..1 before encoding, so HDR values above 1 (bright lights, emission × intensity) clip to white. `EPostProcessOrder::Tonemapping` is reserved, but no tonemapping effect exists yet.

## The pipeline

`MRenderPipeline` (`render-pipeline/render_pipeline.h`) contains **no drawing logic**. It:
- owns the **stages** (sorted by `getSortingOrder()`), the **buffer registry** and the **attachments**
- collects **render items** each frame
- runs `preRender → render → postRender` on every stage

`MRenderPipelineManager` is the subsystem that wraps the main pipeline. The editor adds `MGizmoStage`. Secondary pipelines (thumbnails) use `initManual()` + `addStage<T>()` + **manual item mode** (items submitted by the caller instead of collected from the queue) and can set a **light override** (fixed ambient + directional light, no point/spot lights).

### Per-frame flow
1. **`preRender`**: clear items, `renderQueue.collectAll(this)`. Every drawable whose `canDraw()` is true submits `SRenderItem`s. Each item's AABB is tested against the first active camera's frustum (`cameraVisible`; degenerate bounds are never culled). Items are sorted by `sortOrder` and **split once** into `getOpaqueItems()` and `getTransparentItems()` (by the material's render mode). Then every stage's `preRender`.
2. **`render`**: every stage's `render`, in order. Stages set **composite flags** (`ECF_Prepass`, `ECF_Opaque`, `ECF_Lights`, `ECF_Shadow`, `ECF_Transparent`, `ECF_Scene`) to say what they produced.
3. **`postRender`**: every stage's `postRender`, then GL state is reset.

Stages that need the camera call `resolveViewData(pipeline)` (`view_data.h`): the pipeline's camera override if set, otherwise the first active camera. It returns view, projection, their inverses and the camera position, so every stage reconstructs positions from depth with exactly the projection the prepass used.

### Render items

`SRenderItem` (`render_item.h`) is plain data:

| Field | Meaning |
|---|---|
| `vao`, `ebo`, `indexCount`, `vertexCount` | Geometry (`ebo != 0` → `glDrawElements`) |
| `instanceCount` | `0` = normal draw. `> 0` = draw that many instances in one call (`glDraw*Instanced`); the VAO carries per-instance attributes. **Only `MTransparentStage` draws instanced items** |
| `transform` | World matrix (stages set it as the `model` uniform) |
| `material` | `MMaterial*` (may be null → treated as unlit) |
| `castsShadow` | Drawn into shadow maps |
| `cameraVisible` | Set by frustum culling; camera stages skip invisible items, the shadow stage culls per light instead |
| `bounds` | World AABB — frustum culling, transparent sorting and the dynamic-light query |
| `sortOrder` | Sorting hint (`RS_Opaque` / `RS_Transparent`) |

Helpers: `isTransparent()`, `isDoubleSided()`, `getShadingMode()` read the material.

### How things get drawn

```cpp
class IMeteorDrawable {
    virtual void submitRenderItem(IRenderItemCollector* collector) = 0;  // build + submit SRenderItem(s)
    virtual bool canDraw() = 0;                                           // false = skip this frame
};
// register:   renderer->getRenderQueue().addToSubmitables(this);   unregister in onExit: removeFromSubmitables(this)
// where renderer = MEngineSubsystemRegistry::getSubsystem<IRenderPipelineManagerSubsystem>() (null-check it)
```

| Drawable | Submits |
|---|---|
| `MStaticMeshEntity` | One item per mesh in its asset, with the matching material slot |
| `MSkeletalMeshEntity` | One item per sub-mesh, drawing the entity's **skinned** output buffer (written by the skinning backend once per frame, before any view renders) — [Animation](Animation#skinning) |
| `MSpriteEntity` | One quad item with its own material instance — see [Sprites](#sprites) |
| Particle renderers | One **instanced** item per emitter (per sub-mesh for mesh particles) — see [Particles](Particles) |

Skyboxes use their own queues (`getSkyboxQueue()`, `getProceduralSkyboxQueue()`) because they don't fit the item model.

All world render state (render queue, both skybox queues, the light system) is owned by the render pipeline manager subsystem rather than by globals. Every pipeline, including the editor's thumbnail pipeline, reads the same state through it.

### Attachments

`IPipelineAttachment` (`attachments/`) is a long-lived object owned by a pipeline that isn't a buffer or a stage — one per type: `addAttachment<T>()`, `getAttachment<T>()`, `removeAttachment<T>()`. Lifecycle: `onAttach` (GL available), `onResize`, `onDetach` (free GPU resources). Stages usually look an attachment up once in `init()`. The main pipeline has one: **`MPostProcessStack`**.

## Buffers

`MBufferRegistery` creates and owns named buffers (`createBuffer<T>(name)`, `getBuffer<T>(name)`) and resizes them with the render target (except fixed-size ones such as shadow maps). Canonical names (`MBufferNames`):

| Name | Type | Holds |
|---|---|---|
| `BUFFER_DEPTH` | `SDepthBuffer` | Prepass hardware depth. Shared as the depth attachment of `BUFFER_OPAQUE` and `BUFFER_SCENE` |
| `BUFFER_NORMAL` | `STextureBuffer` RGBA16F | Prepass: rgb = view-space normal (normal map applied), a = 1 where geometry was drawn |
| `BUFFER_SURFACE` | `STextureBuffer` RGBA8 | Prepass: r = metallic, g = smoothness, b = lit (1) / unlit (0), a = drawn |
| `BUFFER_OPAQUE` | `SFrameBuffer` | Albedo of opaque geometry + skies |
| `BUFFER_EMISSION` | `STextureBuffer` RGBA16F | Material emission (`meteorSetEmission`), added after lighting |
| `BUFFER_LIGHTS` | `SFrameBuffer` | Light per pixel (no albedo); alpha = lit mask |
| `BUFFER_SHADOW` | `SShadowBuffer` | Cascade array + spot maps + point cubemaps |
| `BUFFER_SCENE` | `SFrameBuffer` RGBA16F | The lit linear HDR image: resolve + transparents + post |
| `BUFFER_POST_A` / `_B` | `SFrameBuffer` RGBA16F | Post-process ping-pong |
| `BUFFER_COMPOSITE` | — | Final |
| `BUFFER_TRANSPARENT` | — | Unused (transparents blend into `BUFFER_SCENE`) |

Other buffer types: `SRenderBuffer` (the final target: SFML window or the editor's render texture), `SHeadlessRenderBuffer` (thumbnails), `STextureBuffer` (`buffers/texture/`, a texture attached to another FBO).

## Stages

| Order | Stage | Writes | What it does |
|---|---|---|---|
| 0 `RS_Clear` | `MClearStage` | `BUFFER_OPAQUE` | Clears colour + depth (the shared prepass depth too) |
| 100 `RS_Prepass` | `MPrepassStage` | `BUFFER_DEPTH`, `BUFFER_NORMAL`, `BUFFER_SURFACE` | Every camera-visible **opaque** item once with `internal/prepass.mesl` into one MRT framebuffer. The only camera pass that needs per-material lighting inputs; alpha cutout discards here |
| 200 `RS_Shadow` | `MShadowStage` | `BUFFER_SHADOW` | Directional **cascades**, spot (≤4) and point (≤4, cubemap) maps — see [Shadows](#shadows) |
| 300 `RS_Skybox` | `MSkyboxStage`, `MProceduralSkyboxStage` | `BUFFER_OPAQUE` | Skies, only where the prepass left the far plane |
| 1000 `RS_Opaque` | `MOpaqueStage` | `BUFFER_OPAQUE`, `BUFFER_EMISSION` | Every visible opaque item with its material (`bindMaterial()`). Reuses the prepass depth with `GL_LEQUAL`, so each pixel is shaded once. Writes **albedo** + emission |
| 4000 `RS_Lighting` | `MLightingStage` | `BUFFER_LIGHTS` | **One fullscreen pass**, no mesh loop: `lighting_pass.mesl` rebuilds world position from depth, reads normal + surface, and writes light intensity (diffuse + specular, shadows) with a lit mask in alpha |
| 4100 `RS_Resolve` | `MResolveStage` | `BUFFER_SCENE` | `albedo × light + emission` (unlit pixels and sky: albedo as-is) → linear HDR |
| 4200 `RS_PostOpaque` | `MPostProcessOpaqueStage` | `BUFFER_SCENE` | Post effects that must only see opaque surfaces (SSAO) |
| 4500 `RS_Transparent` | `MTransparentStage` | `BUFFER_SCENE` | Transparent items, sorted back to front, **forward lit**, blended — see [Transparents](#transparents) |
| 6000 `RS_PostProcessing` | `MPostProcessStage` | `BUFFER_SCENE` | Post effects on the finished image (fog, DOF, bloom, FXAA, vignette) |
| 7000 `RS_UserInterface` | — | — | Reserved for UI drawn into the HDR scene (world-space panels, later) |
| 8000 `RS_Composite` | `MCompositeStage` | render target | Encodes `BUFFER_SCENE` to sRGB (or combines opaque × lights directly in pipelines without a resolve), or draws a debug view; copies the prepass depth into the target |
| 8500 | `MGizmoStage` (editor) | render target | Draws gizmos and icons, depth-tested against the scene |
| 8600 | `MUIRenderStage` | render target | Screen-space game UI (RmlUi) over the final sRGB image. Only in pipelines that show a viewport (player window, editor scene pipeline) — [UI](UI#the-frame) |

> **What kind of renderer is this?**
>
> A **hybrid deferred** renderer. Opaque geometry is drawn twice (prepass for depth/normal/surface, opaque pass for albedo/emission); all lighting is then one fullscreen pass over those buffers, so the cost of lights no longer scales with the number of meshes. Transparents can't go through the buffers (one surface per pixel), so they are forward lit with the same lighting function.

**Debug views** (scene-view dropdown → `MCompositeStage::debugView`, `EBufferDebugView`): Final, Scene (HDR before encode), Opaque (albedo), Lighting, Depth, Light mask, Normals, Surface, Emission. What each shows and how to add one: [Debugging Tools](Debugging-Tools#buffer-views).

### Adding a render stage

```cpp
class MMyStage : public MRenderStage {
public:
    int  getSortingOrder() override { return ERenderStageOrder::RS_UserInterface; }
    void init(IRenderPipeline* const p) override { /* look up / create buffers via p->getBufferRegistry() */ }
    void cleanup(IRenderPipeline* const p) override {}
    void preRender(IRenderPipeline* const p) override {}
    void render(IRenderPipeline* const p) override { for (auto& item : p->getOpaqueItems()) { /* draw */ } }
    void postRender(IRenderPipeline* const p) override {}
};
// add it in MRenderPipeline::init(), or from the application: pipeline->addStage<MMyStage>();
```

Shared helpers for stages: `SFullscreenQuad` (`fullscreen_quad.h`), `MShadowInputs::bind(pipeline, program)` (binds this frame's shadow maps for any shader that calls `meteorSurfaceLighting()`; other textures go from `MShadowInputs::UNIT_COUNT` up), `bindCutoutInputs(item, program, texUnit)` (`cutout_inputs.h`: uploads `_useCutout`/`_cutoutThreshold`/`_albedo` so depth-only passes discard the same pixels), `MDefaultTextures::bindWhite(unit)` (empty texture slots sample white, never a stale texture).

## Cameras

`MCameraEntity`: `priority`, `isOrthographic`, `nearPlane`, `farPlane`, `fov`. Cameras register with `MViewManagement` (a subsystem: `getSubsystem<MViewManagement>()`), sorted by priority. **The enabled camera with the lowest priority value renders.** In the editor, the scene camera is disabled during Play so the game's camera takes over. A pipeline can also take a temporary camera override (thumbnails).

## Lighting

`MLightSystemManager` (`render-pipeline/stages/lighting/`, owned by the pipeline manager: `getLightSystem()`) tracks lights. Lights register in `onAwake`/constructor and unregister in `onExit`.

| Light | Class | Count | GPU |
|---|---|---|---|
| Ambient | `MAmbientLightEntity` | One active | UBO binding 1 |
| Directional | `MDirectionalLight` (`shadowDistance`, `cascadeCount`, `cascadeSplit`) | One active | UBO binding 2 |
| Point | `MPointLight` | Any number | SSBO binding 3, up to **32** at once |
| Spot | `MSpotLight` (`spotAngle`, degrees in the API) | Any number | same |

- **Opaque (lighting stage):** `prepareViewDynamicLights(frustum, cameraPos)` uploads **one list for the whole view**: point/spot lights in the frustum, nearest to the camera first, up to `MAX_DYN_LIGHTS = 32`.
- **Transparents:** `prepareDynamicLights(item.bounds)` queries the **BVH of light spheres** (`MLightScene`) per item, as before.
- Shading (`meteor_lighting_utils.glsl`, `meteorSurfaceLighting(worldPos, N, cameraPos, metallic, smoothness)`): diffuse + **Blinn-Phong specular**. `smoothness` sets the highlight size, `metallic` shifts diffuse into specular (tinted by the base colour). Not physically based.
- Common light fields: `color`, `intensity`, `range` (dynamic), `castsShadow`, `smoothShadow`.
- With **no** ambient or directional light in the scene, the manager binds a static "disabled" UBO at that binding point. (Before, shaders read whatever was bound last — after a material thumbnail render that was the thumbnail's studio light, which then lit the scene.)

### Shadows

- **Directional — cascaded shadow maps.** The view up to `shadowDistance` is split into `cascadeCount` (1–4) depth ranges; `cascadeSplit` blends between equal (0) and logarithmic (1) splits (default 0.75). Each cascade gets a **2048²** layer of one `GL_TEXTURE_2D_ARRAY` (`SShadowBuffer::CASCADE_RESOLUTION`, `MAX_CASCADES = 4`, must match the shader).
- **Spot (≤4) and point (≤4, cubemaps)**, **1024²** each (`initDynamicShadows(1024)` in `MShadowStage::init`). Maps are **cached and updated on a rolling basis**: a light keeps its slot while it stays selected, and only `SPOT_UPDATES_PER_FRAME = 2` spot and `POINT_UPDATES_PER_FRAME = 1` point maps (6 scene passes each) re-render per frame — new owners first, then lights that moved/turned/changed range, then the oldest. A light waiting for its first render casts no shadow; moving objects' shadows in cached maps lag by a few frames.
- Alpha-cutout materials cut out of shadow maps too (`bindCutoutInputs`), so a leaf quad doesn't cast a solid square.
- **Normal offset** (`meteor_lighting_utils.glsl`): the lookup point is pushed off the surface along the normal by `texel × footprint × (1 + 2·sinθ)`, where `footprint` is the filter's reach in texels (the soft-shadow Poisson disk's spread, or 1 for hardware PCF) and θ is the light's angle to the surface. Every filter tap stays above the surface that cast it, so curved surfaces don't shadow themselves in texel-sized steps (worst at the day/night line of a sphere), while surfaces facing the light keep tight contact shadows.

## Transparents

`MTransparentStage` draws `getTransparentItems()` into `BUFFER_SCENE` after the resolve:
- Sorted **back to front** by bounds centre distance from the camera, every frame (per item, not per triangle). The sort is **stable against float noise**: distances are compared coarsely (low mantissa bits dropped, ~0.01%), ties draw the **smaller** item first, then keep the original order. Concentric shells (a planet's clouds and atmosphere), whose centres jitter as they rotate, no longer swap order and flicker.
- **Forward lit**: the material's shader calls `meteorSurfaceLighting()` with this frame's shadow maps (`MShadowInputs`) and the point/spot lights near the item (BVH query). The stage sets `_lit`, `_cameraPos`, `view`, `projection`, `model`.
- Depth-tested against the prepass depth (`GL_LEQUAL`), **no depth write** by default. Materials with **Write Depth** on write it, so effects in the `RS_PostProcessing` slot (DOF, fog) treat them as surfaces; SSAO never sees them.
- Blend per material: **Alpha** (`src·a + dst·(1−a)`) or **Additive** (`src·a + dst`). Double-sided materials disable culling.
- Transparents cast **no shadows** and aren't in the prepass, so SSAO, the lighting stage and the deferred buffers never see them.
- Instanced items (`instanceCount > 0`) are drawn with `glDrawElementsInstanced` / `glDrawArraysInstanced`.

## Post-processing

Code: `render-pipeline/postprocess/`, `stages/postprocess/`, entity `engine/postprocess/post_process_stack_entity.*`.

```mermaid
flowchart LR
    E["<b>MPostProcessStackEntity</b><br/>in the scene"]:::core
    S[("<b>MPostProcessStack</b><br/>pipeline attachment")]:::data
    subgraph stages["Post-process stages"]
        direction TB
        A["<b>MPostProcessOpaqueStage</b> · 4200<br/>BeforeTransparent<br/><i>SSAO</i>"]:::sub
        B["<b>MPostProcessStage</b> · 6000<br/>AfterTransparent<br/><i>fog, DOF, bloom, FXAA, vignette</i>"]:::sub
    end
    E -->|edits / saves| S
    S --> A
    S --> B

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style stages fill:transparent,stroke:#3fa75a,stroke-dasharray:4 3
```

- **`MPostProcessStack`** (attachment of the main pipeline) owns the effects and their settings. One effect per type, sorted by `(slot, order)`.
- **`MPostProcessEffect`** = the GPU half: `getSlot()`, `getOrder()`, `init/cleanup/resize`, `apply(ctx)` (draw into `ctx.target`, reading `ctx.sourceTexture`; return false if nothing was written). `TPostProcessEffect<TSettings>` gives each effect its own settings type. Helpers: `beginFullscreen`, `bindFullscreenShader`, `drawFullscreen`, `loadShader`.
- **`SPostProcessEffectSettings`** = the data half: `DECLARE_FIELD`s (bool, int, float, SVector3) plus `enabled`, and `getFieldMeta(name)` for inspector hints (range, speed, tooltip, combo options, colour picker).
- **Registry:** `REGISTER_POST_EFFECT(MVignetteEffect, "Vignette")` in the effect's `.cpp`. The name is what scene files save.
- **Execution:** each post stage runs the enabled effects of its slot in order, ping-ponging through `BUFFER_POST_A/B`, and copies the result back into `BUFFER_SCENE`. Pipelines without the attachment skip post entirely.
- **Scene side:** `MPostProcessStackEntity` (Add → Rendering → Post Process Stack) claims the stack for its scene, turns it on/off with its own enabled state, and saves effects + settings in `<post_process><effect type="…">…</effect></post_process>`. One per scene — a second takes over with a warning. Leaving the scene clears the stack (unless a newer entity owns it).

| Effect | Slot | Order | What it does |
|---|---|---|---|
| SSAO | BeforeTransparent | 100 | Hemisphere AO from depth + normals, depth-aware blur, multiplies the scene (direct light too — a simplification) |
| Fog | AfterTransparent | 100 | Linear / exp / exp² distance fog in HDR; optional **volumetric** sun scattering ray-marched against the shadow cascades |
| Depth of Field | AfterTransparent | 200 | Bokeh gather (CoC → prefilter → half-res disc → postfilter → combine) |
| Bloom | AfterTransparent | 300 | HDR bloom: thresholded prefilter, up to 6 downsamples, tent upsamples, add |
| FXAA | AfterTransparent | 700 | Lottes FXAA 3.11 quality |
| Vignette | AfterTransparent | 800 | Darkens the edges |

Reserved orders: `Tonemapping = 500`, `ColorGrading = 600` (no effects yet). Shaders: `engine_assets/shaders/internal/postprocess/*.mesl`.

### Adding a post effect
```cpp
class SMySettings : public SPostProcessEffectSettings { DECLARE_FIELD(strength, float, 1.0f) };
class MMyEffect : public TPostProcessEffect<SMySettings> {
    DEFINE_OBJECT_SUBCLASS(MMyEffect)
public:
    EPostProcessSlot getSlot()  const override { return EPostProcessSlot::AfterTransparent; }
    int              getOrder() const override { return 650; }
    void init(IRenderPipeline*) override { shader = loadShader("meteor_assets/engine_assets/shaders/internal/postprocess/my.mesl"); }
    bool apply(const SPostProcessContext& ctx) override {
        const GLuint prog = beginFullscreen(shader, ctx);           // binds _source
        glUniform1f(glGetUniformLocation(prog, "_strength"), settings.strength.get());
        drawFullscreen(ctx);
        return true;
    }
private: MStandardShader* shader = nullptr;
};
// .cpp: REGISTER_POST_EFFECT(MMyEffect, "My Effect")
```
The inspector draws the settings generically; nothing else needs registering.

## Shaders (.mesl)

`MShaderAsset` (`graphics/core/shader/`). A `.mesl` file is XML with GLSL sections. Since November 2026 the program classes are split:

| Class | Is |
|---|---|
| `MShaderBase` | Common: GL program, compile state, declared properties, uniform setters |
| `MStandardShader` | Vertex + fragment passes — materials, stages, post effects (`MShaderAsset::getShader()`) |
| `MComputeShader` | A `#COMPUTE_PASS` … `#END_COMPUTE_PASS` file (GL 4.3+), bound and dispatched by code (`getComputeShader()`); e.g. `shaders/internal/skinning.mesl` |

Draw shaders come in two kinds:

**Sub-shader (normal case):** names a base file and provides two functions:

```glsl
<shader name="MyLit" version="440 core" base="meteor_assets/shader_base/standard_shader.glsl">
    <properties>
        <property key="_color"  type="color" default="(1,1,1,1)"/>
        <property key="_albedo" type="tex2d" default=""/>
        <property key="_useAlbedoTex" type="bool" default="False"/>
    </properties>

    #VERTEX_PASS
    void meteorVertexPass(inout vec3 position, inout vec3 normal, inout vec2 uv) { }
    #END_VERTEX_PASS

    #FRAGMENT_PASS
    uniform vec4 _color; uniform sampler2D _albedo; uniform int _useAlbedoTex;
    vec4 meteorFragmentPass(vec3 pos, vec3 normal, vec2 uv) {
        return _useAlbedoTex == 1 ? texture(_albedo, uv) * _color : _color;
    }
    #END_FRAGMENT_PASS
</shader>
```

At load, `#VERTEX_PASS…` / `#FRAGMENT_PASS…` become CDATA, the base source is read **through the asset source**, and the shader is compiled twice (with `#define COMPILE_VERTEX` / `COMPILE_FRAGMENT`). The base owns `main()`, includes the engine utilities and calls your functions. A missing pass gets a fallback: identity vertex pass, magenta fragment.

| Base | Used by | Adds |
|---|---|---|
| `shader_base/standard_shader.glsl` | every mesh / sprite / internal fullscreen shader | — |
| `shader_base/particle_shader.glsl` | particle shaders (`particle.mesl`; required by particle renderer materials) | Per-instance attributes 3–7, alignment, `getParticleColor()` — see [Particles](Particles#rendering) |

In opaque materials the fragment pass returns the **albedo**; `meteorSetEmission(vec3)` writes `BUFFER_EMISSION` (added after lighting, so it isn't shadowed and keeps HDR values for bloom). Transparent shaders light themselves (`meteorSurfaceLighting`) and return the final colour; they add emission to their result.

**Independent shader:** no `base` attribute; provides complete vertex and fragment GLSL.

**Engine include files** (`meteor_assets/shader_utils/*.glsl`): `meteor_vertex_utils`, `meteor_projection_utils`, `meteor_fragment_utils` (outputs, `meteorSetEmission`, `meteorFaceForwardNormal` for double-sided lighting), `meteor_lighting_utils` (`meteorSurfaceLighting`, shadows), `meteor_frame_utils` (per-frame globals, below; included by the vertex and fragment utils, so every scene shader has it). `MShaderCompiler::initialiseEngine()` registers them as GL named strings (`#include </meteor_lighting_utils.glsl>`). It reads them from the engine folder, or from the package's core assets in a published game.

**Property types:** `int`, `bool`, `float`, `float2`, `float3`, `float4`, `color`, `tex`/`tex2d`, `mat4`. Properties become uniforms of the same name.

### Shader globals (`meteor_frame_utils.glsl`)

`MShaderGlobals` (`render-pipeline/shader_globals.h`, owned by the application) uploads one std140 uniform block, `MeteorFrameData`, at **binding 4** (`SHADER_GLOBALS_BINDING`; lights use 1–3). The render pipeline binds it before drawing, for the size of the target being drawn. Clocks advance **once per application frame**, however many pipelines (scene view, game view, thumbnails) render in it.

| Function | Value |
|---|---|
| `meteorTime()` | Game time in seconds. Stops while the game is paused; in the editor it also runs outside Play, so animated materials move in the scene view |
| `meteorDeltaTime()` | This frame's game step (0 while paused) |
| `meteorRealTime()` | Wall-clock seconds since start; never stops |
| `meteorFrameIndex()` | Frame number (per-frame noise, dithering) |
| `meteorSinTime()`, `meteorCosTime()` | sin/cos of t/8, t/4, t/2, t (t = game time), computed on the CPU in **double**, so they stay smooth after hours (a shader's `sin` of a large float gets steppy) |
| `meteorScreenSize()`, `meteorTexelSize()` | Target size in pixels, and its reciprocal |
| `meteorScrollUV(uv, speed)` | `uv + fract(speed · meteorTime())`: scrolling at `speed` UV/s (only the offset wraps; needs Repeat wrapping) |
| `meteorScrollUVAt(uv, speed, time)` | The same at a given time, e.g. `meteorRealTime()` to keep moving while paused |

Shaders compile on first use. A hot reload that fails keeps the last good program (old programs are retired, not deleted, because materials may still point at them).

Shipped shaders: `engine_assets/shaders/default/{lit,unlit,unlit_color,toon,transparent,sprite,particle}.mesl`; internal ones under `shaders/internal/` (prepass, shadow pass, lighting pass, resolve, final composite, skybox, procedural sky, gizmo, line, error shader, `postprocess/*`).

### The standard lit shader (`lit.mesl`)

| Property | Meaning |
|---|---|
| `_color`, `_albedo`, `_useAlbedoTex` | Base colour (× texture) |
| `_useCutout`, `_cutoutThreshold` | Alpha cutout: drop pixels below the threshold (prepass, opaque and shadows agree) |
| `_normalMap`, `_useNormalMap` | Tangent-space normal map (applied in the prepass via screen-space derivatives — no mesh tangents needed) |
| `_metallic`, `_smoothness` | Specular inputs, written to `BUFFER_SURFACE` |
| `_useEmission`, `_emissionTex`, `_emissionColor`, `_emissionIntensity`, `_useEmissionMask`, `_emissionMask` | Emission (HDR — intensity > 1 blooms) |

`transparent.mesl` has the same colour / normal / metallic / smoothness / emission properties, with alpha from `_color.a × texture`.

## Materials (.material)

`MMaterialAsset` (deferred asset, depends on its shader) builds an `MMaterial`:

| Setting | Values | Effect |
|---|---|---|
| Shading mode | `lit` / `unlit` | A bool `_lit` shader property, when present, overrides it (`getShadingMode()`) |
| **Render mode** | `opaque` / `transparent` | Opaque: prepass + opaque + deferred lighting, casts shadows. Transparent: `MTransparentStage` only |
| **Blend mode** | `alpha` / `additive` | Transparent only |
| **Double sided** | bool | Draw back faces (both modes); the prepass / transparent shader flips the normal to the visible side (`meteorFaceForwardNormal`) |
| **Write depth** | bool | Transparent only — see [Transparents](#transparents) |

```xml
<material name="Glass">
    <shaderPathField>guid:…</shaderPathField>
    <shadingModeStr>lit</shadingModeStr>
    <renderModeStr>transparent</renderModeStr>     <!-- opaque | transparent -->
    <blendModeStr>alpha</blendModeStr>             <!-- alpha | additive -->
    <doubleSided>false</doubleSided>
    <writeDepth>false</writeDepth>
    <properties>
        <property key="_color" type="color" value="(0.6,0.8,1,0.3)"/>
    </properties>
</material>
```
Missing elements default to opaque / alpha / false / false. The older form `<material mode="lit"><shader path="…"/>…` is still read. See [File Format Reference](File-Format-Reference#material-material).

- When the shader changes, the material keeps its overrides and picks up new shader properties (`MMaterial::updateShader`).
- A static mesh with no valid material uses `engine_assets/materials/error_material.material`.
- Unassigned texture properties sample **white** (`MDefaultTextures`), so "texture × colour" reduces to the colour.

## Sprites

`MSpriteEntity` (`engine/sprite/`, Add → 2D → Sprite) draws a texture on a quad in its local XY plane, facing +Z, sized `texture px / pixelsPerUnit` (1×1 without a texture); the transform's scale applies on top.

| Field | Meaning |
|---|---|
| `texture`, `color` (tint), `opacity` | Colour = texture × tint, alpha × opacity |
| `lit` | Receive scene lighting |
| `transparent` | **Off:** opaque + alpha cutout (`sprite.mesl`): deferred-lit, fogged, can cast shadows, hard edges. **On:** alpha-blended (`transparent.mesl`): soft edges, sorted, no shadows |
| `cutoutThreshold` | Opaque mode only |
| `pixelsPerUnit`, `flipX`, `flipY` | Size and mirroring |
| `castsShadow` | Opaque mode only |

Each sprite builds its **own material instance** from these fields every frame (no material asset), always double-sided. All sprites share one unit quad mesh.

## Particles

Particle emitters draw through instanced render items in the transparent stage, with a material asset whose shader uses the particle base (default `engine_assets/materials/particles.material`). See [Particles](Particles#renderers).

## Textures

`MTextureAsset` wraps an `sf::Texture`. Import settings live in the `.meta` (`<textureImport>`): min/mag filter, wrap S/T, max import size, compression (`None`, `DXT1`, `DXT5`). Colour textures are sampled as sRGB (decoded to linear by the GPU while the pipeline renders; `MTextureAsset::endRenderingDecode()` hands them back to the UI undecoded). `MCubemapAsset` (`.skybox`, deferred) builds a GL cubemap from six face texture paths in the order right, left, top, bottom, back, front.

## Skyboxes

- `MSkyboxEntity`: draws a cubemap asset (`cubemapAssetPath`) through `MSkyboxDrawCall` / the skybox queue.
- `MProceduralSkyboxEntity`: analytic atmosphere with sun elevation/azimuth, day/night cycle speed, sun size, atmosphere thickness, sky tint, ground colour and exposure. It drives a child `MDirectionalLight` (sun direction) and `MAmbientLightEntity` if present.

Both draw at `RS_Skybox` (300), after the prepass, only where it left the far plane.

## Gizmos

`MGizmos` (`engine/gizmos/`): `drawLine`, `drawRay`, `drawWireCube/Sphere/Circle/Cylinder/Capsule/Frustum`, `drawTextureRect` (icons). During the editor's gizmo pass, lines are batched by colour/thickness/depth mode into one draw per batch. Entities draw their gizmos in `onDrawGizmo` (editor only, every enabled entity, not just the selection). Particle emitters draw their emission shape — [Particles](Particles#gizmo).

## Window

`MWindow` (`core/window/simple/`) creates the SFML window and OpenGL 4.6 context, initialises GLEW, creates the window render buffer, pumps events, runs the pipeline and caps the frame rate by sleeping. `setFullscreen(true)` before `initialiseWindow` opens fullscreen (falls back to the desktop resolution if the requested size isn't a valid fullscreen mode). The editor uses `MImGuiWindow`, which adds ImGui and renders the scene view into an `sf::RenderTexture`.

## Strengths and weaknesses

**Strengths**
- Clean stage architecture: stages are isolated, ordered by number, easy to add and debug, with many buffer debug views.
- Lighting cost is per pixel, not per mesh × light; up to 32 point/spot lights in view.
- Linear HDR frame, emission, specular, normal maps, cutout, transparents and a pluggable post-process stack.
- Cached, rolling spot/point shadow updates and cascaded sun shadows.
- Frustum culling, a light BVH (transparents) and per-light shadow culling.
- `.mesl` hides boilerplate: a material shader is two small functions plus a property list.
- The same pipeline class renders thumbnails through manual mode.

**Weaknesses**
- Opaque geometry is still drawn twice (prepass + opaque) plus once per shadow pass.
- No tonemapping: HDR clips at 1.
- Specular is Blinn-Phong, not PBR. SSAO darkens direct light too.
- Transparents are sorted per item, not per triangle; they don't cast shadows or get SSAO.
- Instancing is only supported by the transparent stage.
- One ambient and one directional light; max 32 dynamic lights in view; max 4+4 shadowed spot/point lights; fixed shadow resolutions (2048 cascades, 1024 spot/point).
- Raw GL calls are spread across stages. No render-state abstraction or GL resource wrapper.
- Skinned meshes are drawn like static ones from a pre-skinned buffer; there is no per-draw vertex skinning ([Animation](Animation#skinning)).
