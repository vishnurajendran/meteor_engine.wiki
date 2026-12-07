*Updated December 2026.*

## Not started
- **Plugin system** — extending the engine without rebuilding it. Meteor already extends itself through self-registration (importers, entity types, menu items, inspector drawers, render stages all register from static initialisers — [Conventions and Style](Conventions-and-Style#self-registration)). A plugin system could load DLLs that run the same registrations, or expose those registries to Lua. Open questions: stable ABI vs source-only plugins, editor-only vs runtime plugins, packaging by the publisher.
- **Networking**

## Gaps in existing systems
| System | Missing |
|---|---|
| Input | Gamepad, action mapping and rebinding, horizontal scroll |
| UI | World-space UI, more than one viewport, render-to-texture |
| Animation | State machine / blend trees, layers and masks, root motion, retargeting, IK (beyond look-at), animation events, shared skeleton assets |
| Rendering | Tonemapping / colour grading, PBR, configurable shadow resolution, shadows from transparents, world-space UI |
| Particles | Timed bursts, prewarm, random start ranges, collisions, sub-emitters, trails, opaque (shadow-casting) particles, GPU simulation |
| Threading | Work-stealing job queues, task graph, async jobs |
| Physics | Compound shapes, joints, character controller, shape casts, raycasts from Lua |
| Audio | Mixer / buses, volume settings, effects |
| Scripting | Raycasts, spawning entities and compositions, timers / coroutines, more than one script per entity |
| Editor | Multi-select, geometry-accurate picking (skinned meshes are picked in bind pose), undo for asset and settings edits (only scene/entity edits are recorded) |
| Publishing | Compression, scene preload pass, command-line builds, detecting assets that scripts build paths for at runtime (use always-pack folders) |
| Assets | Async / background loading (lazy loads are synchronous and can hitch on first use), preloading a scene's dependencies |

## Done (moved from this list)
- ~~Editor undo/redo and settings windows~~ — December 2026 ([Editor](Editor-Meteorite#undo-and-redo))
- ~~Asset unloading, reference tracking, packing only what's used, shipping runtime DLLs~~ — December 2026 ([Asset System](Asset-System#reference-counting-and-eviction), [Player and Publishing](Player-and-Publishing#what-gets-packed))
- ~~Particle looping / duration, easier kinematic movement~~ — December 2026 ([Particles](Particles#playback), [Physics](Physics#who-moves-whom))
- ~~Game UI and mouse input~~ — November 2026 ([UI](UI), [Input](Input))
- ~~Skeletal animation~~ — November 2026 ([Animation](Animation))
- ~~Scripting engine~~ — Lua 5.4 ([Scripting](Scripting))
- ~~Build pipeline~~ — publishing and packaged builds ([Player and Publishing](Player-and-Publishing))
