
Back to [Home](Home) · Prev: [Conventions and Style](Conventions-and-Style) · Next: [Glossary](Glossary)

Found while writing this bible (October 2026), updated November 2026 (incl. the skeletal animation merge, PR #27). Each item names the code so it can be picked up.

## Bugs

| # | Issue | Where | Impact | Fix idea |
|---|---|---|---|---|
| B1 | ~~`deltaTime` uses `std::clock()` (CPU time)~~ **Fixed:** wall-clock `steady_clock`, frame start to frame start, capped at 0.25 s | `MApplication::startFrame` | — | — |
| B2 | `MScene::fixedUpdate` logs `"NON TICK: <name>"` for every non-ticking entity, every fixed step | `scene.cpp` | Log spam, console and perf cost | Delete the log line |
| B3 | `lit_default.material` uses `type="col"`, which `parsePropertyType` doesn't recognise | `post-build-copy-to-bin/.../materials/lit_default.material` | Primitive colour silently dropped | Use `color`, or accept `col` in `MShaderUtility` |
| B4 | ~~Static mesh importer claims `obj`/`fbx`, but Assimp is built with only glTF~~ **Fixed:** the OBJ and FBX importers are enabled | `CMakeLists.txt` | — | — |
| B5 | `shadowResolution` setting is ignored; cascades are fixed at 2048, spot/point maps at 1024 | `SShadowBuffer::CASCADE_RESOLUTION`, `initDynamicShadows(1024)` in `MShadowStage::init` | Setting does nothing | Read the setting in `MShadowStage::init` |
| B8 | No tonemapping: the composite clamps HDR to 0..1 before encoding, so bright light, emission and additive particles clip to white | `final_composite.mesl`, `EPostProcessOrder::Tonemapping` (reserved, no effect) | Harsh highlights, bloom carries the only HDR detail | Add a tonemapping post effect at order 500 (ACES / Reinhard + exposure) |
| B6 | Published games don't ship the GCC runtime DLLs | `MGamePublisher::copyRuntime` | Builds only run where MSYS2 UCRT64 is on `PATH` | Copy `libstdc++-6`, `libgcc_s_seh-1`, `libwinpthread-1`, or link `-static-libgcc -static-libstdc++` |
| B7 | Kinematic bodies can't be moved by setting the entity transform while simulating (the body pose overwrites it) | `MCollisionBodyEntity::onUpdate/onPhysicsInterpolate` | Moving platforms are awkward | Add `moveKinematic(pos, rot)` that calls `ICollisionBody::setPositionAndRotation` |

## Missing features (commonly needed)

- **Input:** mouse, gamepad, action mapping.
- **Scripting API:** raycasts, spawning entities / composition instances, timers/coroutines.
- **Editor:** undo/redo, multi-select, geometry-accurate picking, a settings window (engine settings, physics layers + matrix).
- **Rendering:** tonemapping / colour grading, game UI, PBR (lighting is Blinn-Phong), shadows from transparents, instancing outside the transparent stage.
- **Particles:** bursts / looping / duration, random start ranges, collisions, sub-emitters, trails, GPU simulation ([Particles](Particles#strengths-and-weaknesses)).
- **Physics:** compound shapes, joints, character controller, shape casts/overlaps.
- **Audio:** mixer/buses, volume settings, effects.
- **Publishing:** compression, a preload pass (first-use hitches), command-line builds, cleanup of stale output folders.
- **Animation:** state machine / blend trees, layers and masks, root motion, retargeting (names must match exactly), IK beyond look-at, animation events ([Animation](Animation#strengths-and-weaknesses)).
- **Plugins, networking:** not started. **Game UI:** in progress on the `ui` branch (RmlUi), not merged ([Roadmap](Roadmap)).

## Tech debt

| # | Item | Where |
|---|---|---|
| D1 | ~~Legacy serialisation path nobody calls~~ **Done:** deleted in November 2026 | — |
| D2 | `src/core/tools/lua_binding_generator/` holds only IDE files | — |
| D3 | Dependencies tracking `master` (GLM, ImGuizmo, ImGuiFileDialog, serialized_class) | `CMakeLists.txt` |
| D4 | Editor and player compile `src/core` twice; no shared engine library | `CMakeLists.txt` |
| D5 | Global statics remain for the static-init catalogs (importers, entity types, menu items, drawers, shortcuts), `MLuaScriptRegistry`, `MShaderCompiler` and the one-ambient / one-directional light instances. Render state, cameras, input, the scene manager and the asset source are subsystems now | many |
| D6 | Mixed ownership: `MObjectPtr` (non-thread-safe global ref map) for entities, raw pointers elsewhere. Allocation is now pooled ([Memory Management](Memory-Management)), but lifetimes are not: no handles, so a deleted object can't be detected through a stale pointer | `object/gc.*`, `memory/` |
| D7 | Assets never unload; the editor imports every asset at startup | asset manager |
| D8 | Raw `MAsset*` still handed out (`internal_unsafe_*`, retired shaders kept until asset destruction) | asset manager, `MShaderAsset` |
| D9 | One ambient and one directional light via static instances | lighting |
| D10 | Stale docs: launcher mentions `docs/project_format.md`; `MeteorLauncher.cmake` says the editor starts the launcher; README's stage order and script syntax (`Behaviour:extend`) are outdated (scripts use `CLASS(...)`) | launcher, README |
| D11 | Project render/physics settings live in `EditorSettings.xml` next to editor-only state | settings |
| D12 | No automated tests | — |
| D13 | Very large source files mixing UI and logic (`editorassetwindow.cpp` ~1800 lines, `spatialentityinspectordrawer.cpp`) | editor |
| D14 | `MObject` costs a GUID string for every object, including small helpers (the logged delete is gone: it read members after destruction) | `object.cpp` |
| D15 | Windows-only bits in shared code paths (`windows.h` in the editor app, `ShellExecute`, win-x64 tool publishing) | editor, tools |
| D16 | The project manager still seeds `imgui.ini` into projects, and `post-build-copy-to-bin/common/imgui.ini` is still shipped, but the editor no longer reads either (layouts live in `.layout` files) | `editor_project_manager.cpp`, `post-build-copy-to-bin/common/` |
| D17 | `editor_window_ids.h` is unused since windows are keyed by type name | `editorwindows/` |
| D18 | Memory pool: one mutex for all allocations; regions never returned to the OS before shutdown; every type with a live object holds at least one 8 KB page | `core/memory/` |
| D19 | Memory reporting gaps: GPU driver, Lua, miniaudio, stb_image and assimp memory are not tracked; the C++ heap count drifts when blocks cross module boundaries. `MProcessMemory` exists but nothing uses it | `core/memory/` |
| D20 | Subwindow registry has no duplicate-key check: a window class missing `DEFINE_OBJECT_SUBCLASS` shares its parent's key and ImGui ID (planned fix: IDE file templates) | `editorwindows/registry/` |
| D21 | Instanced items are only understood by `MTransparentStage`; the prepass, opaque and shadow stages (and their shaders) would draw one copy | `render_item.h`, stages |
| D22 | The particle emitter's gizmo finds the Velocity module by name and casts to the concrete class (the emitter knows one module type) | `particle_emitter.cpp` |
| D23 | `MJobSystem` uses one mutex for all batches; workers aren't coordinated with Jolt's thread pool | `engine/jobs/` |
| D24 | `BUFFER_TRANSPARENT` and `BUFFER_COMPOSITE` names exist but are unused | `buffer_names.h` |
| D25 | Scene-view picking tests skeletal meshes in **bind pose** (the skinned pose only exists on the GPU) | `scene_raycast.cpp` |
| D26 | `MAnimationSubsystem::setSkinningBackend` has no UI or setting; the CPU backend is only reached as a fallback or from code | `engine/animation/` |
| D27 | Lua bindings are generated from member pointers, so C++ default arguments (e.g. `playClip(name, blendTime = 0.2, loop = true)`) are required from Lua | `lua_binding_generator` |

## Performance notes
- Every opaque object is drawn 2× (prepass, opaque) plus once per shadow pass that sees it (each cascade, each spot map, 6× per point map); lighting itself is one fullscreen pass.
- Alpha particles are sorted on the CPU every frame (O(n log n) per emitter).
- Transparent items query the light BVH and rebind material state per item.
- Scene passes walk a pointer tree five times per frame (update, fixed, late, post-physics, interpolate).
- `MCompositionUtility::getState` serialises a subtree every time it's called (the inspector calls it for the selected entity each frame).
- Any Lua script change flushes every compiled class.
