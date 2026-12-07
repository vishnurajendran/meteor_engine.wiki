
Back to [Home](Home) · Next: [Scripting Guide](Guide-Scripting)

How to make a scene in **Meteorite**, the Meteor editor. For how the editor is built, see [Editor (Meteorite)](Editor-Meteorite).

## 1. Create or open a project

1. Run `MeteorLauncher.exe` (in the engine's `bin/` folder).
2. **New Project**: pick a name and a location. The launcher creates the folder and opens the editor.
3. Next time, pick it from the recent list.

Without the launcher: `Meteorite.exe --p D:/Games/MyGame/MyGame.mtproj`.

Your project folder:
```
MyGame/
├── MyGame.mtproj
├── assets/            ← your content goes here
├── .engine_data/      ← settings and caches (managed by the editor)
└── Builds/            ← published games (after File → Publish Game…)
```

## 2. The layout

| Panel | What it's for |
|---|---|
| **Scene** | The 3D view. Navigate, select, move things |
| **Hierarchy** | Every entity in the scene as a tree |
| **Inspector** | Properties of the selected entity or asset |
| **Assets** | Files in your project (plus engine assets) |
| **Console** | Logs, warnings and errors (click one to see where it came from) |
| **Memory** | What the engine is using: object pool, C++ heap, physics, and live objects per type (Window → Debug → Memory) |
| **References** | A graph of what the selected asset uses and what uses it (Window → References) |
| **Table Editor** | Edits `.csv` data tables as a spreadsheet ([Data Tables](Data-Tables)) |

Panels dock and can be rearranged. Close one with its **×**; bring it back from the **Window** menu (a check mark shows which are open).

**Layouts:** the editor remembers your arrangement per project and restores it next time. **Window → Layouts** lets you save named layouts, load them, or **Reset to Default**. Layouts are stored in `.engine_data/editor_layouts/` in your project.

## 3. Moving around the Scene view

| Do | To |
|---|---|
| Hold **right mouse** + move | Look around |
| Hold **right mouse** + `W A S D` | Fly forward/left/back/right |
| Hold **right mouse** + `Q` / `E` | Down / up |
| Hold **Shift** while flying | 4× faster |
| Hold **middle mouse** + move | Pan |
| **Mouse wheel** | Change fly speed |
| **F** | Focus the selected entity |
| **Q** / **W** / **E** (not flying) | Move / Rotate / Scale tool |
| **Left click** | Select the entity whose centre is nearest the cursor |

Scene-view navigation is disabled during Play, and gizmos hide until you stop (the eye button brings them back).

The toolbar at the top of the Scene view switches **Move / Rotate / Scale**, **Local / World** space, shows or hides gizmos, and has a buffer view dropdown (Final, Scene (HDR), Opaque, Lighting, Depth, Light Mask, Normals, Surface, Emission). During Play it also has a **UI Debugger** toggle. See [Debugging Tools](Debugging-Tools).

> **Selecting small or overlapping things**
>
> Clicking picks by entity centre, not by mesh surface. If a click selects the wrong thing, select it in the **Hierarchy** instead.

## 4. Building a scene

### Add entities
**Hierarchy → +** (or right-click → **Add**):

| Category | Entities |
|---|---|
| — | Empty Spatial (a plain transform, for grouping), Camera |
| 2D | Sprite (a textured quad — [Materials and Shaders Guide](Guide-Materials-and-Shaders#sprites)) |
| Meshes ▸ Primitives | Cube, Sphere, Cylinder, Plane, Cone, Capsule |
| 3D Object | New Static Mesh (assign your own mesh) |
| Light | Ambient, Directional, Point, Spot |
| Audio | Source, Listener |
| Physics | Box, Sphere, Capsule, Cylinder, Mesh, Convex Hull collision bodies |
| Rendering | Post Process Stack (bloom, fog, SSAO… — [Materials and Shaders Guide](Guide-Materials-and-Shaders#post-processing)) |
| Effects | Particle Emitter ([Particles Guide](Guide-Particles)) |
| Sky | Procedural Skybox |

You can also **drag an asset into the Scene view or Hierarchy**: a mesh becomes a Static Mesh entity, an audio clip becomes an Audio Source, a composition becomes an instance.

### Arrange them
- Drag entities in the Hierarchy to **parent** them (children follow their parent) or to reorder.
- Right-click an entity: **Enable/Disable**, **Rename**, **Duplicate** (`Ctrl+D`), **Paste**, **Paste As Child**, **Add** a child, **Create Empty Child**, **Delete**.
- **Edit → Cut / Copy / Paste** (`Ctrl+X / C / V`) move entities around. A cut entity is dimmed and only removed once you paste it.
- **Delete** (`Del`) removes the selected entity and its children.
- **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`) work for everything you do to the scene: inspector edits, gizmo drags, adding, deleting, pasting, reparenting, renaming. The Edit menu shows what the next undo will do. The history is cleared when you open another scene or enter or leave Play, and edits made during Play aren't recorded.
- Search the hierarchy with the box at the top.

> **Combining behaviours**
>
> Meteor has no "components". To make a physics crate, add a **Box Collision Body** and give it a child **Static Mesh**. Or make the mesh the parent and the collision body its child, depending on which should drive the other ([Physics Guide](Guide-Physics)).

### Edit properties
Select an entity and use the **Inspector**: name, enabled, transform (position, rotation, scale), script, and the entity's own settings. Assets (meshes, materials, textures) are assigned by dragging them from the Assets panel onto the slot, or by clicking the slot.

### A minimal lit scene
1. **Add → Camera**. Move it back a little and point it at the origin.
2. **Add → Light → Directional Light** and **Add → Light → Ambient Light**.
3. **Add → Meshes → Primitives → Plane** (scale it up) and a **Cube** above it.
4. Optional: **Add → Sky → Procedural Skybox**, then parent the directional and ambient lights under it so the sky drives them.
5. **File → Save Scene** (`Ctrl+S`), saving into `assets/scenes/`.

> **One ambient and one directional light**
>
> Only one of each is active at a time. Use point and spot lights for everything else; up to 32 of them light the scene at once (the ones nearest the camera).

## 5. Assets

- **Import:** copy files into your project's `assets/` folder (Assets panel → right-click → **Show in File Explorer**). The editor picks them up within about a second. Supported: `.glb`/`.gltf`/`.obj`/`.fbx` meshes (click a mesh to set its import **Scale Factor** and **Pivot**, then **Save & Reimport**), `.png`/`.jpg` textures, `.wav`/`.mp3`/`.flac` audio, `.lua` scripts, `.csv` data tables, `.txt`.
- **Create:** Assets panel → right-click → **Create** → Shader (Lit, Unlit Color, Toon), Material, Skybox, Lua Script, Data → Data Table, or **New Folder**.
- **Open:** double-click. Scripts open in VS Code, `.csv` tables in the Table Editor; other files open with their default program.
- **References:** right-click → **Show References** opens the References window on that asset: what it uses, what uses it, and any references to assets that no longer exist (red). Deleting an asset that others still use lists them in the confirmation dialog first.
- **Inspect:** single-click to see import settings (textures), a preview (audio), or editable properties (materials).
- **Edit outside the editor:** save the file and it reloads automatically (shaders, textures, scripts, materials…).
- **Memory:** textures and meshes load the first time something uses them, and ones nothing has used for a while are unloaded again, so big projects open fast. Tuning: Project Settings → Engine → `asset…` settings ([Asset System](Asset-System#reference-counting-and-eviction)).

> **Keep the `.meta` files**
>
> Every asset has a `.meta` file next to it holding its id. Move and rename assets **together with** their `.meta` (or from inside the editor), and commit them to version control. Deleting a `.meta` breaks every reference to that asset.

## 6. Play mode

Press **Play** (top of the editor). The editor:
1. saves a temporary copy of the scene,
2. starts scripts, physics and audio in a fresh scripting environment,
3. switches to the scene's own camera (the enabled camera with the lowest **Priority** value).

Press **Stop** to return. **Everything changed during play is thrown away.**

Play is unavailable while scripts compile (an overlay shows progress) or while any script has an error (check the Console).

## 7. Compositions (prefabs)

- **Make one:** drag an entity from the Hierarchy into a folder in the Assets panel. A `.comp` is created, and the entity becomes its first instance (tinted blue).
- **Use one:** drag the `.comp` into the scene.
- **Edit one:** change any instance. It shows as *Modified* in the Inspector. **Save** pushes the change to the asset and every unmodified instance; **Reset** discards your edits; **Unlink** turns the instance back into plain entities.

The root's name, position, rotation, scale and enabled flag are per instance; everything below the root comes from the asset.

## 8. Settings

| Window | Pages |
|---|---|
| **Edit → Project Settings…** | **Physics** (gravity, layer names, which layers collide — applies immediately), **UI** (how game UI scales with the screen), **Engine** (window, shadows, physics limits, asset memory), **Product** (game name, version, company, output folder) |
| **File → Editor Settings…** | **General** (editor theme colours, applied on the next start), **About** |

Each page has **Save** and **Revert**; a `*` marks unsaved edits, and pages that need a restart say so. The files behind them: [Settings and Project Files](Settings-and-Project-Files).

## 9. Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New scene |
| `Ctrl+O` | Open scene |
| `Ctrl+S` | Save scene |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+D` | Duplicate selection |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Cut / copy / paste entities |
| `Del` | Delete selection |
| `Q` / `W` / `E` (Scene view) | Move / rotate / scale tool |
| `F` (Scene view) | Focus selection |

## Next
- Make things move: [Scripting Guide](Guide-Scripting)
- Make things look good: [Materials and Shaders Guide](Guide-Materials-and-Shaders)
- Make things collide: [Physics Guide](Guide-Physics)
- Ship it: [Publishing Guide](Guide-Publishing)
- Add effects: [Particles Guide](Guide-Particles)
