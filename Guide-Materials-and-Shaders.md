
Back to [Home](Home) · Prev: [Scripting Guide](Guide-Scripting) · Next: [Physics Guide](Guide-Physics)

How rendering works internally: [Rendering](Rendering).

## The pieces

```
Texture (.png/.jpg) ──┐
                      ├─► Material (.material) ──► Static Mesh entity (material slot)
Shader (.mesl) ───────┘
```

- A **shader** decides *how* a surface is drawn and which **properties** it has.
- A **material** picks a shader and sets its property values (colour, textures, numbers).
- A **static mesh entity** has one **material slot** per part of its mesh.

Sprites and particles don't use material assets: they build their own from the fields in their inspector.

## Using materials

1. Assets → **Create → Material**. Pick a shader (e.g. the engine's `lit.mesl`) and **Lit** or **Unlit** mode.
2. Click the material: the Inspector shows its settings and properties. Set `_color`, tick `_useAlbedoTex` and drop a texture onto `_albedo`. Click **Save**.
3. Select a Static Mesh entity and drop the material onto a material slot.

**Lit** materials receive light (ambient, directional, point, spot, shadows). **Unlit** materials show their colour as-is: good for UI-like objects, signs, debug shapes.

### Material settings

| Setting | Use |
|---|---|
| **Render Mode: Opaque** | Normal solid surfaces. Casts shadows, gets SSAO and all post effects |
| **Render Mode: Transparent** | Glass, water, smoke. Use the engine's `transparent.mesl`; alpha comes from `_color.a` × the texture. Sorted back to front, casts no shadows |
| **Blend Mode** (transparent) | **Alpha** for normal see-through surfaces, **Additive** for glows, fire, sparks |
| **Double Sided** | Draw the back faces too (leaves, cloth, thin planes) |
| **Write Depth** (transparent) | Let depth of field and fog treat the surface as solid. On for thick glass or ice, off for smoke and thin glass |

### What the lit shader can do

| Property | Effect |
|---|---|
| `_color`, `_albedo` | Base colour × texture |
| `_useCutout`, `_cutoutThreshold` | Cut holes where the texture's alpha is below the threshold (foliage, fences). Shadows get the same holes |
| `_normalMap`, `_useNormalMap` | Surface detail from a normal map |
| `_metallic`, `_smoothness` | Shininess: smoothness makes highlights small and sharp, metallic makes them take the base colour |
| `_useEmission`, `_emissionTex`, `_emissionColor`, `_emissionIntensity`, emission mask | Light given off by the surface. Not darkened by shadows; intensity above 1 glows with **Bloom** |

A mesh with no valid material renders with the magenta **error material**.

## Textures
Click a texture to set its import settings: filtering (min/mag), wrapping, max size, compression (None, DXT1, DXT5). Click **Save & Reimport** to store them (in the `.meta` file) and reload the texture.

Colours are authored as normal (sRGB) colours; the engine converts them and renders in linear light. You don't need to do anything special, but it's why lighting and blending look more natural than in a plain OpenGL demo.

## Writing a shader

Assets → **Create → Shader → Lit / Unlit Color / Toon**. A shader is XML with two GLSL functions:

```glsl
<shader name="Wobble" version="440 core" base="meteor_assets/shader_base/standard_shader.glsl">
    <properties>
        <property key="_color"     type="color" default="(1,1,1,1)"/>
        <property key="_amplitude" type="float" default="0.1"/>
    </properties>

    #VERTEX_PASS
    uniform float _amplitude;
    void meteorVertexPass(inout vec3 position, inout vec3 normal, inout vec2 uv)
    {
        position.y += sin(position.x * 10.0) * _amplitude;   // deform in object space
    }
    #END_VERTEX_PASS

    #FRAGMENT_PASS
    uniform vec4 _color;
    vec4 meteorFragmentPass(vec3 position, vec3 normal, vec2 uv)
    {
        meteorSetEmission(vec3(0.0));                          // optional: glow (opaque materials)
        return _color;                                         // the surface colour (albedo)
    }
    #END_FRAGMENT_PASS
</shader>
```

- Each `<property>` becomes a uniform with the same name **and** a field in every material using the shader. Declare the uniform in the pass that uses it.
- Property types: `int`, `bool`, `float`, `float2`, `float3`, `float4`, `color`, `tex2d`, `mat4`. Booleans arrive as `int` (`1`/`0`) — see `_useAlbedoTex` in the templates.
- For **opaque** materials `meteorFragmentPass` returns the **albedo**; lighting is applied afterwards by the engine. `meteorSetEmission(rgb)` adds light on top.
- For **transparent** materials the shader lights itself: copy `transparent.mesl`, which calls `meteorSurfaceLighting(...)` and returns the final colour with alpha.
- Save the file and every material using it updates immediately. If the shader fails to compile, the error goes to the Console and the last working version stays in use.

### Time and animation

Every shader can read the engine's clock and screen size without declaring anything:

| Function | Gives |
|---|---|
| `meteorTime()` | Game time in seconds. Freezes when the game is paused; runs in the editor too, so you see the animation without pressing Play |
| `meteorDeltaTime()` | Time since last frame (0 while paused) |
| `meteorRealTime()` | Seconds since start; keeps running while paused |
| `meteorFrameIndex()` | Frame number |
| `meteorSinTime()` / `meteorCosTime()` | `vec4` of sin/cos of time/8, time/4, time/2, time. Use these for loops (`meteorSinTime().w` instead of `sin(meteorTime())`): they stay smooth however long the game runs |
| `meteorScreenSize()` / `meteorTexelSize()` | Size of the image being drawn, in pixels, and 1 / that |
| `meteorScrollUV(uv, speed)` | Scrolling UVs — conveyor belts, flowing water, lava. The texture needs **Repeat** wrapping |
| `meteorScrollUVAt(uv, speed, time)` | The same with your own clock |

```glsl
vec4 meteorFragmentPass(vec3 position, vec3 normal, vec2 uv)
{
    vec2 flow = meteorScrollUV(uv, vec2(0.0, 0.25));            // a quarter of the texture per second
    float pulse = 0.5 + 0.5 * meteorSinTime().w;                 // 0..1, once per 2π seconds
    meteorSetEmission(_glow.rgb * pulse);
    return texture(_albedo, flow) * _color;
}
```

> **What you can't do (yet)**
>
> Custom lighting models: opaque lighting happens in one shared pass that only knows metallic and smoothness (Blinn-Phong, not PBR). There's no tonemapping either, so very bright values clip to white.

## Lights and shadows
| Light | Use | Notes |
|---|---|---|
| Ambient | Base brightness everywhere | One active |
| Directional | The sun | One active. **Shadow Distance** = how far shadows reach; **Cascades** (1–4) and **Cascade Split** trade sharpness near the camera for coverage |
| Point | Bulbs, fires | Range, intensity, colour, optional shadows |
| Spot | Torches, lamps | + cone angle |

Up to **32** point/spot lights light the scene at once (the ones nearest the camera); up to 4 spot and 4 point lights cast shadows. Their shadow maps are refreshed a couple per frame, so a fast-moving object's shadow from a point/spot light can trail by a few frames. **Casts Shadow** on a mesh entity removes it from shadow maps; **Smooth Shadow** on a light softens its edges.

## Sprites
**Add → 2D → Sprite**, then drop a texture on it. The quad is sized from the texture (**Pixels Per Unit**) and can be tinted, flipped, lit or unlit.
- **Transparent off** (default): hard-edged cutout (**Cutout Threshold**), fully lit, can cast shadows — best for foliage and pixel art.
- **Transparent on**: soft alpha edges, blended, no shadows — best for smoke, glows, UI-like decals.

## Post-processing
**Add → Rendering → Post Process Stack** (one per scene). In its inspector, **Add Effect**:

| Effect | Use | Key settings |
|---|---|---|
| SSAO | Contact shadows in corners and creases | Radius, Intensity, Bias, Show AO |
| Fog | Distance haze; **Volumetric** adds sun shafts through the air | Mode, Color, Density / Start / End, Max Opacity, Sky Amount, volumetric density and scattering |
| Depth of Field | Blur near and far, keep the focus sharp | Focus Distance, Focus Range, Bokeh Radius, Show Focus |
| Bloom | Bright light and emission glow | Intensity, Threshold, Soft Knee, Scatter |
| FXAA | Smooth jagged edges | Contrast / Relative Threshold, Subpixel Blending |
| Vignette | Darken the corners | Intensity, Smoothness |

Each effect has an enable box; right-click or **Remove** to delete it. Settings save with the scene. Disabling the entity turns post-processing off.

## Particles
**Add → Effects → Particle Emitter**. Particles are drawn with a **particle material** — a material on `particle.mesl` (or another shader with the particle base). See [Particles Guide](Guide-Particles#renderers).

## Skies
- **Procedural Skybox**: Add → Sky → Procedural Skybox. Set sun elevation/azimuth, day-night cycle speed, sun size, atmosphere thickness, tint, ground colour, exposure. Put the directional and ambient lights under it and it drives them.
- **Cubemap skybox**: Assets → Create → Skybox, assign six face textures, then use a Skybox entity.

## Checking your work
The Scene view's debug dropdown shows the separate buffers: **Scene** (lit image before display), **Opaque** (albedo — what your shader returned), **Lighting** (light reaching each pixel), **Depth**, **Light mask** (lit vs unlit), **Normals**, **Surface** (metallic / smoothness / lit), **Emission**. Handy when something looks wrong.
