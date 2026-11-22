*Updated November 2026. Known bugs and debt: [Known Issues and Tech Debt](Known-Issues-and-Tech-Debt).*

## In progress
- **Game UI** — a UI subsystem powered by [RmlUi](https://github.com/mikke89/RmlUi) (`.rml` / `.rcss` documents, UI widget assets, fonts, a `WidgetBehaviour` Lua base, a UI render stage, mouse cursor input). On the `ui` branch since 22 November 2026, **not merged** into `master` yet; this wiki documents `master`.

## Not started
- **Plugin system** — extending the engine without rebuilding it. Meteor already extends itself through self-registration (importers, entity types, menu items, inspector drawers, render stages all register from static initialisers — [Conventions and Style](Conventions-and-Style#self-registration)). A plugin system could load DLLs that run the same registrations, or expose those registries to Lua. Open questions: stable ABI vs source-only plugins, editor-only vs runtime plugins, packaging by the publisher.
- **Networking**

## Gaps in existing systems
| System | Missing |
|---|---|
| Input | Mouse, gamepad, action mapping |
| Animation | State machine / blend trees, layers and masks, root motion, retargeting, IK (beyond look-at), animation events, shared skeleton assets |
| Rendering | Tonemapping / colour grading, PBR, configurable shadow resolution, shadows from transparents, game UI stage |
| Particles | Timed bursts / looping / duration, random start ranges, collisions, sub-emitters, trails, opaque (shadow-casting) particles, GPU simulation |
| Threading | Work-stealing job queues, task graph, async jobs |
| Physics | Compound shapes, joints, character controller, shape casts, raycasts from Lua, easier kinematic movement |
| Audio | Mixer / buses, volume settings, effects |
| Scripting | Raycasts, spawning entities and compositions, timers / coroutines, more than one script per entity |
| Editor | Undo/redo, multi-select, geometry-accurate picking (skinned meshes are picked in bind pose), settings window (engine settings, physics layers) |
| Publishing | Ship GCC runtime DLLs, compression, scene preload pass, command-line builds |
| Assets | Unloading, async loading |

## Done (moved from this list)
- ~~Skeletal animation~~ — November 2026 ([Animation](Animation))
- ~~Scripting engine~~ — Lua 5.4 ([Scripting](Scripting))
- ~~Build pipeline~~ — publishing and packaged builds ([Player and Publishing](Player-and-Publishing))
