
Back to [Home](Home) · Prev: [Build System](Build-System) · Next: [Conventions and Style](Conventions-and-Style)

Every format Meteor reads or writes. All XML is pugixml. Asset references are `guid:<asset-id>`, or a bare asset path in hand-written/older files (upgraded to `guid:` on the next save).

## Project (.mtproj)
```xml
<project formatVersion="1" name="MyGame" id="{guid}" engineVersion="">
  <assetFolders><folder path="assets/"/></assetFolders>
  <alwaysPackFolders><folder path="assets/resources/"/></alwaysPackFolders>
  <startupScene path="assets/scenes/main.scml"/>
  <publish version="1.0.0" buildNumber="1" publisher="" outputDirectory="Builds" maxPakSizeMB="512"
           packEverything="false">
    <scenes><scene path="assets/scenes/main.scml"/></scenes>   <!-- ticked on the Publish window's Scenes page -->
  </publish>
</project>
```
Only `name` is required. `alwaysPackFolders` defaults to `assets/resources/` (an empty element means none). Without `<scenes>` (a project never published with the Publish window) every scene counts as ticked. → [Settings and Project Files](Settings-and-Project-Files)

## Meta (.meta)
```xml
<?xml version="1.0"?>
<asset_id id="e255740e-247b-4c46-bf7a-000018197c9ebf6697cf">
  <textureImport>          <!-- textures only -->
    <filterMin>Linear</filterMin><filterMag>Linear</filterMag>
    <wrapS>Repeat</wrapS><wrapT>Repeat</wrapT>
    <maxSize>0</maxSize><compression>None</compression>   <!-- None | DXT1 | DXT5 -->
    <srgb>true</srgb>
    <type>default</type>   <!-- default | ui (premultiplied alpha, no sRGB decode, for game UI) -->
  </textureImport>
</asset_id>
```
Audio clips use `<audioclip><preload>true</preload></audioclip>`, fonts `<fontImport><familyOverride/><fallback>false</fallback></fontImport>`, and model files `<meshImport>` with `importAs` (`Auto`/`StaticMesh`/`SkeletalMesh`/`AnimationOnly`), `scaleFactor`, `pivot` (`FileOrigin`/`Center`/`BottomCenter`, or the older `0`/`1`/`2`), `maxBoneInfluences` (0 = all) and `sampleRate` ([Animation](Animation#import-settings)) in the same document (written by `save()`). Folders also get `.meta` files. → [Asset System](Asset-System#guids-and-meta-files)

## Scene (.scml)
```xml
<scene name="Level01">
  <entity type="MStaticMeshEntity" name="Floor" enabled="true" flags="0"
          compSourceHash="…" compStateHash="…">              <!-- hashes only on composition instance roots -->
    <relativePosition><x>0</x><y>0</y><z>0</z></relativePosition>
    <relativeRotation><x>0</x><y>0</y><z>0</z><w>1</w></relativeRotation>
    <relativeScale><x>1</x><y>1</y><z>1</z></relativeScale>
    <scriptReference>guid:…</scriptReference>               <!-- every entity -->
    <compAssetReference></compAssetReference>               <!-- every entity; set on instance roots -->
    <behaviourTuning>                                       <!-- only if overrides exist -->
      <script id="<script asset id>">
        <field name="speed" type="float" value="7.5"/>       <!-- bool | int | float | string -->
      </script>
    </behaviourTuning>
    <meshAsset>guid:…</meshAsset>                           <!-- type-specific DECLARE_FIELDs -->
    <castsShadow>true</castsShadow>
    <materialSlots><slot index="0">guid:…</slot></materialSlots>   <!-- static mesh only -->
    <children>
      <entity type="…"> … </entity>
    </children>
  </entity>
</scene>
```
Entity-specific extra nodes (written by `onSerialise`):
```xml
<!-- MPostProcessStackEntity -->
<post_process>
  <effect type="Bloom"><enabled>true</enabled><intensity>0.5</intensity>…</effect>
</post_process>

<!-- MParticleEmitter (after its DECLARE_FIELDs) -->
<particle_modules>
  <module type="Velocity"><enabled>true</enabled><direction>…</direction><drag>0</drag></module>
  <module type="Color Over Lifetime"><enabled>true</enabled>
    <colorGradient><key t="0" r="1" g="1" b="1" a="1"/><key t="1" r="1" g="1" b="1" a="0"/></colorGradient>
  </module>
</particle_modules>
<particle_renderer type="Sprite"><texture></texture><blendMode>0</blendMode><lit>false</lit><sortByDistance>true</sortByDistance></particle_renderer>
```
Effect, module and renderer `type`s are registered names (`REGISTER_POST_EFFECT`, `REGISTER_PARTICLE_SIMULATOR`, `REGISTER_PARTICLE_RENDERER`) — don't rename them. Unknown ones are skipped with a warning. `SCurve` fields are `<key t v/>` lists, `SGradient` fields `<key t r g b a/>` lists.

- `type` = C++ class name (must be registered with `IMPLEMENT_SPATIAL_CLASS`).
- Field elements are named after the `DECLARE_FIELD`. Vectors are `<x>/<y>/<z>`, quaternions add `<w>`, enums are integers, bools `true`/`false`.
- Unknown elements are ignored; missing ones keep defaults.

→ [Scene and Entities](Scene-and-Entities#scene-files-scml)

## Composition (.comp)
```xml
<composition formatVersion="1">
  <entity type="…" name="House" …> … same as a scene entity … </entity>
</composition>
```
The root is at the origin; nested composition links are stripped. → [Compositions (Prefabs)](Compositions-Prefabs)

## Shader (.mesl)
```xml
<shader name="MyShader" version="440 core" base="meteor_assets/shader_base/standard_shader.glsl">
  <properties>
    <property key="_color" type="color" default="(1,1,1,1)"/>
  </properties>
  #VERTEX_PASS
  void meteorVertexPass(inout vec3 position, inout vec3 normal, inout vec2 uv) { }
  #END_VERTEX_PASS
  #FRAGMENT_PASS
  vec4 meteorFragmentPass(vec3 position, vec3 normal, vec2 uv) { return vec4(1); }
  #END_FRAGMENT_PASS
</shader>
```
- `base` omitted → **independent** shader: the vert/frag sections hold complete GLSL programs.
- Engine bases: `meteor_assets/shader_base/standard_shader.glsl` (meshes, sprites, fullscreen passes) and `meteor_assets/shader_base/particle_shader.glsl` (instanced particles, adds `getParticleColor()`).
- Property types: `int`, `bool`, `float`, `float2`, `float3`, `float4`, `color`, `tex`, `tex2d`, `mat4` (case-insensitive). Defaults: numbers, `True`/`False`, `"(x,y,z)"` tuples, asset references for textures.
- **Compute shader:** a file with `#COMPUTE_PASS` … `#END_COMPUTE_PASS` and no vertex/fragment pass or `base` becomes an `MComputeShader` (compiled with `#define COMPILE_COMPUTE`), e.g. `shaders/internal/skinning.mesl`.
- The pass markers must appear **inside** the `<shader>` element; they're turned into CDATA before XML parsing, so GLSL needs no escaping.

→ [Rendering](Rendering#shaders-mesl)

## Material (.material)
Written by the editor:
```xml
<material name="Brick">
  <shaderPathField>guid:…</shaderPathField>
  <shadingModeStr>lit</shadingModeStr>                 <!-- lit | unlit -->
  <renderModeStr>opaque</renderModeStr>               <!-- opaque | transparent -->
  <blendModeStr>alpha</blendModeStr>                  <!-- alpha | additive (transparent only) -->
  <doubleSided>false</doubleSided>
  <writeDepth>false</writeDepth>                      <!-- transparent only -->
  <properties>
    <property key="_color"  type="color" value="(1,0.8,0.8,1)"/>
    <property key="_albedo" type="tex2d" value="guid:…"/>
  </properties>
</material>
```
Also read (legacy / hand-written): `<material name="…" mode="lit"><shader path="…"/>…</material>`.
Property `type` uses the shader property type names. Non-texture properties with empty values are skipped. Missing render/blend/double-sided/write-depth elements default to opaque / alpha / false / false.

## Cubemap (.skybox)
```xml
<cubemap name="Space">
  <right  src="guid:…"/>  <left src="guid:…"/>
  <top    src="guid:…"/>  <bottom src="guid:…"/>
  <back   src="guid:…"/>  <front src="guid:…"/>
</cubemap>
```

## UI widget (.muia)
```xml
<widget version="1" tickWhenPaused="true">
    <structure>guid:...</structure>     <!-- .rml -->
    <style>guid:...</style>             <!-- .rcss, one or more, applied in order -->
    <behaviour>guid:...</behaviour>     <!-- optional .lua extending WidgetBehaviour -->
</widget>
```
Paths are accepted when reading and rewritten as GUIDs on save. `.rml` and `.rcss` are RmlUi's own formats; a `.rml` may nest widgets with `<widget src="guid:..." id="name"/>`. → [UI](UI)

## Data table (.csv)
```text
Name,Damage,Weight
Sword,12,3.5
"Bow, long",8,1.2
```
RFC 4180 CSV: header line of column names, then one row per line; the first column is the row key. Quoted fields may hold commas, line breaks and doubled quotes. Written back with CRLF line endings. → [Data Tables](Data-Tables)

## Lua script (.lua)
```lua
MODULE "game.player"          -- optional, string literal
local Name = CLASS("Name", Behaviour) { … }   -- name must be a string literal
return Name
```
→ [Scripting](Scripting), [Scripting Guide](Guide-Scripting)

## Settings files
All `<root>` documents written by `SerializedClassBase`:

**EditorSettings.xml / engine settings**
```xml
<root>
  <resX>1920</resX><resY>1080</resY><fps>144</fps>
  <shadowResolution>4096</shadowResolution>              <!-- read but unused -->
  <maxPhysicsTempAllocSize>10485760</maxPhysicsTempAllocSize>
  <physicsTickRate>60</physicsTickRate>
  <maxPhysicsBodies>1024</maxPhysicsBodies><numPhysicsBodyMutexes>0</numPhysicsBodyMutexes>
  <maxPhysicsBodyPairs>1024</maxPhysicsBodyPairs><maxPhysicsContactConstraints>1024</maxPhysicsContactConstraints>
  <assetEvictionEnabled>true</assetEvictionEnabled><assetEvictionInterval>30</assetEvictionInterval>
  <assetEvictionIdleTime>60</assetEvictionIdleTime><assetMemoryBudgetMB>4096</assetMemoryBudgetMB>
  <uiScaleMode>0</uiScaleMode><uiReferenceWidth>1920</uiReferenceWidth><uiReferenceHeight>1080</uiReferenceHeight>
  <!-- editor only: -->
  <editorTheme>me::midnight</editorTheme><lastOpenedScene>assets/scenes/main.scml</lastOpenedScene>
  <lastEdCameraPos>…</lastEdCameraPos><lastEdCameraRot>…</lastEdCameraRot>
</root>
```
Gravity moved to `PhysicsSettings.xml`; a `<gravity>` left in an older engine settings file is migrated there once.

**PhysicsSettings.xml**
```xml
<root>
  <gravity>0 -9.8 0</gravity>
  <layerNames><item>Default</item><item>Player</item> … 32 items … </layerNames>
  <collisionMatrix>
    <item>1 1 1 … 32 values …</item>     <!-- row i: does layer i collide with layer N -->
    … 32 rows …
  </collisionMatrix>
</root>
```

**PlayerSettings.xml**
```xml
<root><resX>1280</resX><resY>720</resY><fps>60</fps><fullscreen>false</fullscreen></root>
```
`resX` × `resY` is the published game's **render resolution**: the window opens at that size and resizing it only scales the picture ([Player and Publishing](Player-and-Publishing#render-resolution)).

**EditorThemeColors.xml** (`<engine>/editor_settings/`, editor-wide; Editor Settings → General)
```xml
<theme_colors>
  <color name="WindowBg" value="0.086 0.090 0.098 1.000"/>   <!-- matched by ImGui style colour name -->
</theme_colors>
```

## Templates (templates.xml)
```xml
<templates>
  <template id="shader.lit" name="Lit Shader" menu="Shader/Lit"
            file="shader_lit.mesl" extension=".mesl" defaultName="New_LitShader"/>
</templates>
```
Tokens in template files: `__ASSET_NAME__`, `__CLASS_NAME__`, `__PROJECT_NAME__`, `__DATE__`, `__<PARAM>__`. An entry with an existing id replaces it (project templates override engine ones).

## Editor layouts (.layout)
```xml
<?xml version="1.0"?>
<layout version="1">
  <window type="MEditorSceneViewWindow" />          <!-- one per open window, by MTypeInfo name -->
  <window type="MEditorHierarchyWindow" />
  <imgui><![CDATA[[Window][###MEditorSceneViewWindow]
Pos=347,30
Size=1714,908
DockId=0x0000000C,0
...
[Docking][Data]
DockSpace ID=0xAFC85805 ... ]]></imgui>         <!-- ImGui::SaveIniSettingsToMemory() text -->
</layout>
```
Windows not listed start closed; unknown types are ignored. ImGui keys windows by the part after `###`, which is the type name. Locations: `<project>/.engine_data/editor_layouts/` (`_session.layout` + saved layouts; names starting with `_` are hidden from Load Layout) and `<engine>/editor_layouts/default.layout`. → [Editor (Meteorite)](Editor-Meteorite#layouts)

## Reference map (references.map)
`<project>/.engine_data/references.map` — the editor's asset reference map ([Asset System](Asset-System#reference-map-editor)). Plain text, one line per asset, sorted by GUID:
```text
# meteor asset reference map v2
<guid>\t<stamp>\t<path>\t<guid>,<guid>,...
```
The last field lists the GUIDs the asset uses (empty if none). The stamp is a hash of the file's and its `.meta`'s modification time and size; an asset whose stamp changed is rescanned. A different header (an older version) makes the editor rescan every asset once. Derived data: safe to delete.

## Log files
`<project>/logs/<YYYY-MM-DD_HH-MM-SS>_Editor.log` or `_Player.log` (`<working directory>/logs/` with no project open). One file per run, written by the logging subsystem ([Debugging Tools](Debugging-Tools#log-files)).

## Published game (.manifest and .pak)
Binary. Full layout in [Player and Publishing](Player-and-Publishing#the-package-format).

## Generated and cache files
| File | What | Commit? |
|---|---|---|
| `.engine_data/thumbnail_cache/<guid>.png` | Asset thumbnails | No |
| `.engine_data/temp/<scene>.scml` | Play-mode snapshot | No |
| `.engine_data/scripting/**` | Synced engine Lua data, `symbols/lua/script_index.lua` | No (regenerated) |
| `.vscode/settings.json` | LuaLS configuration (written once) | Optional |
| `.engine_data/editor_layouts/_session.layout` | Last editor layout (autosaved) | No (per user) |
| `.engine_data/editor_layouts/<name>.layout` | Saved editor layouts | Optional |
| `imgui.ini` | Legacy editor layout: still seeded by the project manager, no longer read | No |
| `<output>/.publish_staging/` | Publisher's temporary folder (removed when done) | No |
| `.engine_data/references.map` | Asset reference map | No (rebuilt on demand) |
| `logs/*.log` | Editor / player log files | No |
