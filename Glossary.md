
Back to [Home](Home) · Prev: [Conventions and Style](Conventions-and-Style)

| Term | Meaning |
|---|---|
| **Always-pack folder** | A project folder (`alwaysPackFolders`, default `resources`) whose files are packed into every published game, for assets that scripts load by path ([Player and Publishing](Player-and-Publishing#what-gets-packed)) |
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
| **Data table** | A `.csv` asset loaded as an `MTableDataAsset`: a header row of column names and rows of cells, read by key from code or Lua ([Data Tables](Data-Tables)) |
| **Deferred load** | Second loading pass for assets that depend on others (materials, cubemaps) |
| **Domain** | Isolated engine state (a Lua VM) for edit time vs play time ([Subsystems and Domains](Subsystems-and-Domains)) |
| **Dormant pair** | Two bodies whose contacts Jolt removed only because one fell asleep; kept without an End event until they wake up somewhere else ([Physics](Physics#contacts-and-triggers)) |
| **dp** | RmlUi's density-independent pixel; scaled from the UI reference resolution by the UI scale mode ([UI](UI#scaling-and-reference-resolution)) |
| **Drawable** | `IMeteorDrawable` — something that submits render items |
| **Emission** | Light a material gives off by itself; written to `BUFFER_EMISSION`, added after lighting |
| **Engine project** | Running with the engine folder as the project (no separate project) |
| **ENGINE_PATH / PROJECT_PATH** | The executable's folder / the project root |
| **Entity** | `MSpatialEntity` or a subclass — a node in the scene tree |
| **Eviction** | Unloading a lazy asset's data when nothing holds it (no live handles) for long enough; it reloads on next use ([Asset System](Asset-System#reference-counting-and-eviction)) |
| **Field** | A `DECLARE_FIELD` member: serialised and shown in the inspector |
| **HDR** | Colour values above 1, kept in RGBA16F buffers until the composite |
| **Heap tracker** | Replacement global `operator new`/`delete` that counts C++ heap bytes ([Memory Management](Memory-Management)) |
| **Holder** | A live `TAssetHandle` or `TAssetRef` pointing at an asset; an asset with holders is never evicted |
| **Hot reload** | Re-importing changed files while the editor runs |
| **Importer** | `MAssetImporter` subclass for one or more file extensions |
| **Inspector drawer** | Editor class that draws an entity type's inspector |
| **Instancing** | Drawing one mesh many times in one draw call, with per-instance attributes (`SRenderItem::instanceCount`) |
| **Job system** | `MJobSystem`: worker threads for fork-join parallel loops ([Job System](Job-System)) |
| **Layout** | `.layout` file: which editor windows are open plus ImGui's dock data; `_session.layout` is the autosaved one |
| **Lazy asset** | An asset registered from its `.meta` alone; its file is read the first time it is used ([Asset System](Asset-System#two-step-loading)) |
| **Linear colour** | Light maths done on linear values; authored sRGB colours and textures are converted on the way in, encoded once at the end |
| **Log file** | `logs/<date>_<time>_<app>.log`, one per run, written by `MLoggingSubsystem` ([Debugging Tools](Debugging-Tools#log-files)) |
| **Manifest** | `.manifest` — the binary index of a published game |
| **`.mesl`** | Meteor shader file (XML + GLSL passes) |
| **`meteor_core`** | The CMake object library holding the engine code shared by editor and player, compiled once ([Build System](Build-System#the-shared-core)) |
| **Meteorite** | The editor |
| **MeteorPlayer** | The runtime that runs games |
| **`mnew<T>`** | Creates an MObject in the memory subsystem's pools; pair with `delete`/`mdelete` |
| **Model space** | Relative to the skeletal mesh entity (the skeleton's root offset applied) |
| **`.muia`** | UI widget asset: a structure (`.rml`), styles (`.rcss`) and an optional behaviour ([UI](UI)) |
| **Page** | 8 KB block of a memory region, owned by one type pool and cut into equal slots |
| **Pak** | `NN.pak` — a data file of a published game |
| **Particle emitter** | `MParticleEmitter`: entity that spawns, simulates and draws particles ([Particles](Particles)) |
| **Particle material** | A material whose shader uses `particle_shader.glsl` as its base; required by particle renderers ([Particles](Particles#renderers)) |
| **Particle module** | `IParticleSimulator`: one ordered behaviour of an emitter (Gravity, Noise, Size Over Lifetime…) |
| **Physics layer** | 0–31 category with a name and a collision matrix row |
| **Pool (particles)** | The emitter's fixed `std::vector<SParticleData>`; alive particles are the dense front `[0, aliveCount)` |
| **Pose** | Every bone's transform at one moment; evaluated per frame in `MAnimationSubsystem` |
| **Post-process effect / stack** | A fullscreen pass on the HDR image (`MPostProcessEffect`); the stack is the pipeline's ordered set of them, edited through `MPostProcessStackEntity` |
| **Prepass** | First geometry pass: writes depth, normals and surface data that lighting and post effects read |
| **Publish plan** | What a publish will pack: the ticked scenes, everything they reference (from the reference map), always-pack folders and engine files, each with a reason ([Player and Publishing](Player-and-Publishing#what-gets-packed)) |
| **RCSS / RML** | RmlUi's CSS-like style sheets and HTML-like documents |
| **Reference map** | `.engine_data/references.map`: which asset uses which, built by scanning files for GUIDs and paths; drives the References window and the publish plan ([Asset System](Asset-System#reference-map-editor)) |
| **Reference resolution** | The screen size UI is designed at (default 1920×1080) |
| **Region** | 16 MB block the page allocator requests from the OS; never moves |
| **Render item** | `SRenderItem` — one draw's geometry, transform, material and bounds |
| **Render mode** | Material setting: Opaque (deferred path) or Transparent (forward, blended) |
| **Render resolution** | The fixed size of the player's game image, from Player Settings; the window shows it scaled ([Player and Publishing](Player-and-Publishing#render-resolution)) |
| **Render stage** | One pass of the pipeline, ordered by sorting number |
| **Resolve** | Stage combining albedo × light + emission into `BUFFER_SCENE` |
| **RmlUi** | The UI library behind Meteor's game UI |
| **Script refresh** | The editor recompiling all scripts after any script changes |
| **Settings page** | One page of the Project or Editor Settings window, registered with `EDITOR_REGISTER_SETTINGS_PAGE` ([Editor](Editor-Meteorite#settings-windows)) |
| **Shader globals** | `MShaderGlobals`: per-frame time and screen size every shader can read (`meteorTime()`, …) ([Rendering](Rendering#shader-globals-meteor_frame_utilsglsl)) |
| **Simulating** | Scripts, physics and audio are live (editor Play, or always in the player) |
| **Sub-shader** | `.mesl` with a `base` attribute that only provides vertex/fragment functions |
| **Sub-window registry** | `MEditorSubWindowRegistry`: creates editor windows registered with `EDITOR_REGISTER_SUBWINDOW`, owns the Window menu and layouts |
| **Subsystem** | Engine service registered by interface type ([Subsystems and Domains](Subsystems-and-Domains)) |
| **Swap-and-pop** | O(1) removal by moving the last element into the hole |
| **Transparent stage** | Forward-lit, back-to-front pass that blends transparent items into `BUFFER_SCENE` |
| **Type pool** | `MTypePool`: the allocator for one MObject class |
| **Undo step** | One entry of the editor's undo history: the changed entities stored as diff-match-patch patches of their serialised XML ([Editor](Editor-Meteorite#undo-and-redo)) |
| **Viewport (UI)** | `MViewport`: a screen surface UI widgets are added to; the player window, or the Scene view during Play |
| **Widget** | A live UI element subtree with a behaviour, created from a `.muia` (`MUIWidget`) |
| **WidgetBehaviour** | Lua base class for UI widget scripts |
