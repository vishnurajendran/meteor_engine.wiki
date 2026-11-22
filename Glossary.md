
Back to [Home](Home) · Prev: [Conventions and Style](Conventions-and-Style)

| Term | Meaning |
|---|---|
| **Asset** | An `MAsset` created from one file by an importer ([Asset System](Asset-System)) |
| **Asset id / asset GUID** | Stable id in an asset's `.meta` file. Not the same as an `MObject` GUID |
| **Asset path** | Forward-slash path relative to the source root (`assets/…`, `meteor_assets/…`) |
| **Asset source** | `IAssetSource` — where asset bytes come from (folder, routed folders, package) |
| **Attachment (pipeline)** | `IPipelineAttachment`: a long-lived per-pipeline object that isn't a buffer or stage (e.g. `MPostProcessStack`) |
| **Base shader** | GLSL file a `.mesl` sub-shader plugs its functions into (`standard_shader.glsl`) |
| **Behaviour** | Lua base class for scripts; also "a script on an entity" |
| **Behaviour tuning** | Per-entity overrides of a script's public fields |
| **Billboard** | A quad turned to face the camera (sprite particles) |
| **Bind pose** | The pose a skeletal mesh was modelled (skinned) in; vertices are stored in bind space |
| **Bone control** | `MBoneControlEntity`: an entity that drives a bone's rotation (copy or look-at) ([Animation](Animation#mbonecontrolentity--an-entity-drives-a-bone)) |
| **Bone socket** | `MBoneSocketEntity`: an entity that follows a bone, so children (weapons, hitboxes) attach to it |
| **Buffer view** | Scene-view mode that shows one render buffer instead of the final image ([Debugging Tools](Debugging-Tools#buffer-views)) |
| **Build id** | Random GUID shared by a published `.manifest` and its paks |
| **Cascade** | One depth slice of the directional light's shadow; each has its own 2048² map ([Rendering](Rendering#shadows)) |
| **Chunk** | A slice of a `MParallel::forEach` range run as one job-system task |
| **Clip** | `MAnimClip`: one animation (take), a track per bone, resampled to evenly spaced keys |
| **Clip table** | A skeletal mesh entity's list of every clip from its mesh and animation sources, each with a status |
| **Composite stage** | Final render stage: encodes the linear HDR `BUFFER_SCENE` to sRGB in the render target (or a debug view) |
| **Composition** | A `.comp` prefab asset; an **instance** is an entity linked to one ([Compositions (Prefabs)](Compositions-Prefabs)) |
| **Compute shader** | `MComputeShader`: a `.mesl` with a `#COMPUTE_PASS`, dispatched by code (skinning) |
| **Core asset** | Engine file stored in a package by name, without meta (shader includes, Lua modules) |
| **Cursor lock** | `ECursorState.Locked`: cursor hidden and held at the viewport centre; mouse delta keeps reporting |
| **Curve / Gradient** | `SCurve` / `SGradient`: keyed float / colour over 0..1, linearly interpolated ([Core Foundations](Core-Foundations#curves-and-gradients)) |
| **Cutout** | Alpha test: pixels below `_cutoutThreshold` are discarded in every pass, shadows included |
| **Deferred load** | Second loading pass for assets that depend on others (materials, cubemaps) |
| **Domain** | Isolated engine state (a Lua VM) for edit time vs play time ([Subsystems and Domains](Subsystems-and-Domains)) |
| **Drawable** | `IMeteorDrawable` — something that submits render items |
| **Emission** | Light a material gives off by itself; written to `BUFFER_EMISSION`, added after lighting |
| **Engine project** | Running with the engine folder as the project (no separate project) |
| **ENGINE_PATH / PROJECT_PATH** | The executable's folder / the project root |
| **Entity** | `MSpatialEntity` or a subclass — a node in the scene tree |
| **Field** | A `DECLARE_FIELD` member: serialised and shown in the inspector |
| **HDR** | Colour values above 1, kept in RGBA16F buffers until the composite |
| **Heap tracker** | Replacement global `operator new`/`delete` that counts C++ heap bytes ([Memory Management](Memory-Management)) |
| **Hot reload** | Re-importing changed files while the editor runs |
| **Importer** | `MAssetImporter` subclass for one or more file extensions |
| **Inspector drawer** | Editor class that draws an entity type's inspector |
| **Instancing** | Drawing one mesh many times in one draw call, with per-instance attributes (`SRenderItem::instanceCount`) |
| **Job system** | `MJobSystem`: worker threads for fork-join parallel loops ([Job System](Job-System)) |
| **Layout** | `.layout` file: which editor windows are open plus ImGui's dock data; `_session.layout` is the autosaved one |
| **Linear colour** | Light maths done on linear values; authored sRGB colours and textures are converted on the way in, encoded once at the end |
| **Manifest** | `.manifest` — the binary index of a published game |
| **`.mesl`** | Meteor shader file (XML + GLSL passes) |
| **Meteorite** | The editor |
| **MeteorPlayer** | The runtime that runs games |
| **`mnew<T>`** | Creates an MObject in the memory subsystem's pools; pair with `delete`/`mdelete` |
| **Model space** | Relative to the skeletal mesh entity (the skeleton's root offset applied) |
| **`.muia`** | UI widget asset: a structure (`.rml`), styles (`.rcss`) and an optional behaviour ([UI](UI)) |
| **Page** | 8 KB block of a memory region, owned by one type pool and cut into equal slots |
| **Pak** | `NN.pak` — a data file of a published game |
| **Particle emitter** | `MParticleEmitter`: entity that spawns, simulates and draws particles ([Particles](Particles)) |
| **Particle module** | `IParticleSimulator`: one ordered behaviour of an emitter (Gravity, Noise, Size Over Lifetime…) |
| **Physics layer** | 0–31 category with a name and a collision matrix row |
| **Pool (particles)** | The emitter's fixed `std::vector<SParticleData>`; alive particles are the dense front `[0, aliveCount)` |
| **Pose** | Every bone's transform at one moment; evaluated per frame in `MAnimationSubsystem` |
| **Post-process effect / stack** | A fullscreen pass on the HDR image (`MPostProcessEffect`); the stack is the pipeline's ordered set of them, edited through `MPostProcessStackEntity` |
| **Prepass** | First geometry pass: writes depth, normals and surface data that lighting and post effects read |
| **RCSS / RML** | RmlUi's CSS-like style sheets and HTML-like documents |
| **Region** | 16 MB block the page allocator requests from the OS; never moves |
| **Render item** | `SRenderItem` — one draw's geometry, transform, material and bounds |
| **Render mode** | Material setting: Opaque (deferred path) or Transparent (forward, blended) |
| **Render stage** | One pass of the pipeline, ordered by sorting number |
| **Resolve** | Stage combining albedo × light + emission into `BUFFER_SCENE` |
| **RmlUi** | The UI library behind Meteor's game UI |
| **Script refresh** | The editor recompiling all scripts after any script changes |
| **Simulating** | Scripts, physics and audio are live (editor Play, or always in the player) |
| **Sub-shader** | `.mesl` with a `base` attribute that only provides vertex/fragment functions |
| **Sub-window registry** | `MEditorSubWindowRegistry`: creates editor windows registered with `EDITOR_REGISTER_SUBWINDOW`, owns the Window menu and layouts |
| **Subsystem** | Engine service registered by interface type ([Subsystems and Domains](Subsystems-and-Domains)) |
| **Swap-and-pop** | O(1) removal by moving the last element into the hole |
| **Transparent stage** | Forward-lit, back-to-front pass that blends transparent items into `BUFFER_SCENE` |
| **Type pool** | `MTypePool`: the allocator for one MObject class |
| **Viewport (UI)** | `MViewport`: a screen surface UI widgets are added to; the player window, or the Scene view during Play |
| **Widget** | A live UI element subtree with a behaviour, created from a `.muia` (`MUIWidget`) |
| **WidgetBehaviour** | Lua base class for UI widget scripts |
