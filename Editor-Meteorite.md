
Back to [Home](Home) · Prev: [Settings and Project Files](Settings-and-Project-Files) · Next: [Debugging Tools](Debugging-Tools)

Code: `src/editor/`. User-facing guide: [Editor Guide](Guide-Editor).

Dear ImGui 1.91.9 (docking) on SFML 3 through ImGui-SFML, with ImGuizmo for transform handles and ImGuiFileDialog for file pickers.

## Application

`MEditorApplication` ([Architecture Overview](Architecture-Overview#editor-startup)):
- **Simulation state:** `Stopped`, `Simulating`, `SimulationPaused`. `startSimulation()` (refused while scripts compile, have errors, or a publish runs), `stopSimulation()`, `pauseSimulation()`. `onSimulationStateChanged` delegate.
- **Selection:** the static `MEditorApplication::SelectedObject` (an `MObject*` — an entity or an asset). Cleared on scene load; moved when a composition instance is reset.
- **Project:** `getProjectManager()` → `MEditorProjectManager`.

## The window and the frame

`MImGuiWindow::update` each frame:
1. Pump SFML events into ImGui.
2. **Graphics callback** → `pipelineManager->preRender/render/postRender` (into the scene view's render texture).
3. `drawGUI`: `MEditorSubWindowRegistry::beginFrame()` (applies a pending layout, autosaves the session) → ImGui new frame → input subsystem `poll()` → shortcuts (unless typing or publishing) → menu bar → menu-item popups → dock space → every sub-window → script-compile overlay.
4. Display; sleep to the target fps.

## Windows

All derive `MImGuiSubWindow` (`onGui`, `handleInput`) and register themselves with one line in their `.cpp`:

```cpp
EDITOR_REGISTER_SUBWINDOW("Memory", "Window/Debug/Memory", MEditorMemoryWindow)   // title, menu path, type
```

`MEditorSubWindowRegistry` (`editorwindows/registry/`) does the rest — the application only calls `init()` and `shutdown()`:
- **Creation:** at static init the macro only stores a description. `init()` (after the ImGui context exists, before `MMenubarTreeNode::buildTree()`) creates **one instance of every window**, sets its title, and adds its menu entry.
- **Identity:** a window's key is its `MTypeInfo` name, which is also its ImGui ID: `"Memory###MEditorMemoryWindow"`. Titles can change without breaking saved layouts. (There is no duplicate check: a window class that forgets `DEFINE_OBJECT_SUBCLASS` would share its parent's key.)
- **Open / closed:** every window has an × button. Closing only hides it: the instance stays alive with its state, and the console keeps capturing logs. `MImGuiSubWindow::isOpen()/setOpen()`; the registry's `isOpen/setOpen(typeName)`, `find(typeName)` and `get<T>()`.
- **Drawing** is unchanged: every `MImGuiSubWindow` is drawn by `MImGuiSubWindowManager`; a closed one returns immediately.
- **Layouts:** see [Layouts](#layouts).

| Window | Class | Highlights |
|---|---|---|
| Scene | `MEditorSceneViewWindow` | Renders the pipeline into an `sf::RenderTexture`; fly camera; click-select; ImGuizmo handles; toolbar (translate/rotate/scale, local/world, gizmo visibility, buffer view, UI Debugger during Play); **game UI viewport host during Play** (mouse and keys go to the UI and `SInput`, cursor lock, Escape unlocks); FPS and scene info overlays; drag-and-drop asset spawning |
| Hierarchy | `MEditorHierarchyWindow` | Tree with per-type icons, search, inline rename, drag to reparent/reorder, context menu (enable/disable, rename, duplicate, Add ▸, create empty child, delete), **+** create button, composition instances tinted blue |
| Inspector | `MEditorInspectorWindow` | Entity → inspector drawer for its type; asset → `MAssetInspector` |
| Assets | `MEditorAssetWindow` | Sources panel, folder tree, breadcrumbs, grid/list views with thumbnails, search, Create menu (templates), new folder, rename/delete with confirmation, show in explorer, copy path, double-click to open, drag source (into scene/hierarchy/inspector), drop target (entity → new composition) |
| Console | `MEditorConsoleWindow` | Subscribes to `MLogger::onLog`; level filters with counts, search, auto-scroll, detail pane with file/line/function and stack trace |
| Profiler | `MEditorProfilerWindow` | Each profiling key's time this frame plus a graph of recent frames, grouped by category. Window → Debug → Profiler. Replaced the scene-view stats overlay |
| Memory | `MEditorMemoryWindow` | One table: object pool, C++ heap, Jolt, then live objects per MObject type ([Memory Management](Memory-Management)). Not in the default layout: Window → Debug → Memory |

## Layouts

A layout is which windows are open plus ImGui's dock/position data (`ImGui::SaveIniSettingsToMemory`). The registry sets `io.IniFilename = nullptr`, so ImGui no longer writes `imgui.ini`; layouts replace it. Format: [File Format Reference](File-Format-Reference#editor-layouts-layout).

| File | Role |
|---|---|
| `<project>/.engine_data/editor_layouts/_session.layout` | Autosaved ~2 s after any change (dock/size changes, opening/closing a window) and when the editor window closes; restored on the next start |
| `<project>/.engine_data/editor_layouts/<name>.layout` | Saved with **Window → Layouts → Save Layout…** |
| `<engine>/editor_layouts/default.layout` | Shipped default (from `post-build-copy-to-bin/editor/editor_layouts/`). Used when there is no session file, and by **Reset to Default** |

Startup: session layout → default layout → every registered window open (floating). Loading a layout from the menu is deferred to `beginFrame()`, before ImGui's next frame; ImGui then re-docks the existing windows.

> **Changing the shipped default**
>
> Arrange the editor, save a layout, then copy that `.layout` file over `post-build-copy-to-bin/editor/editor_layouts/default.layout`. Writing into `bin/` doesn't stick: the build copies the source folder over it.

### Scene view controls
| Input | Action |
|---|---|
| Hold RMB/MMB + mouse | Look around / pan |
| Hold RMB + `W A S D Q E` | Fly (Shift ×4 speed) |
| `F` | Focus the selection |
| Mouse wheel | Fly speed (0.5–200) |
| LMB click | Select (nearest entity **pivot** within 12 px of the ray, not mesh geometry) |
| Toolbar | Translate / rotate / scale, local / world |

Camera input is ignored while simulating.

## Inspector drawers

`MInspectorDrawer` (`editorwindows/inspectordrawer/`):

```cpp
class MInspectorDrawer : public MObject {
    virtual SString getInspectorName() const = 0;
    virtual bool canDraw(MSpatialEntity* entity) = 0;     // first registered drawer that says yes wins
protected:
    virtual void onDrawInspector(MSpatialEntity* target) = 0;
    virtual void drawDefaultFields(MSpatialEntity*) {}    // only for the fallback drawer
};
```

- `MSpatialEntityInspectorDrawer` is the **fallback**. It draws Basic Properties (enabled, name), the composition box, Transform, Script + **Behaviour Tuning**, then every `DECLARE_FIELD` of type `float`, `int`, `bool`, `std::string`, `SVector2`, `SVector3`.
- Custom drawers exist for: audio source, camera, ambient/directional (incl. cascades)/point/spot lights, every collision body (shared `collision_body_inspectordrawer` for the common fields + physics layer combo), cubemap skybox, procedural sky, static mesh (mesh + material slots, shared `material_slots_drawer`), **skeletal mesh** (playback, animation sources, clip table, edit-mode preview, skeleton/bounds debug — [Animation](Animation#editor-support)), **bone socket / bone control** (bone picker), **sprite**, **post-process stack** (effect list with enable boxes, settings drawn generically from `SPostProcessEffectSettings` fields + `getFieldMeta`, Add Effect / Remove) and **particle emitter** (emitter, shape, renderer and module sections, Add Module — [Particles](Particles#inspector)).
- Reusable controls: `MAssetReferenceControl` (thumbnail + name + clear button, drag-drop target, filter callback), `MMaterialPropertyControl` (edits a material's properties), `MCurveGradientControls::curveField / gradientField` (one-line preview that opens a popup editor for `SCurve` / `SGradient`: drag, double-click to add, right-click to remove, presets).

### Field rows (`controls/inspector_field.h`)
Every property row shares one layout — label column (40% of the width, 90–220 px, cut with "…" and a hover tooltip) and a value column that starts at the same x everywhere:
```cpp
START_FIELD_DRAW("Mass (kg)", "Optional tooltip")
    float mass = body->mass.get();
    if (MInspectorField::DragFloat("##v", &mass)) body->mass.set(mass);
END_FIELD_DRAW()
```
The block is its own scope and pushes an ID from the label, so `"##v"` is reusable. `MInspectorField` also has left-aligned `DragFloat / DragInt / SliderFloat`, `headerRow`, a trailing cell for extra buttons, `ResetButton` / `RemoveButton` (icon buttons), and `statusIcon` / `statusText` (info / warning / error icons from `engine_assets/icons/lowres/`).

### Custom inspector drawers
```cpp
class MTurretInspectorDrawer : public MSpatialEntityInspectorDrawer {
public:
    SString getInspectorName() const override { return "Turret"; }
    bool canDraw(MSpatialEntity* e) override { return dynamic_cast<MTurret*>(e) != nullptr; }
protected:
    void onDrawInspector(MSpatialEntity* target) override {
        MSpatialEntityInspectorDrawer::onDrawInspector(target);   // name, transform, script
        auto* t = static_cast<MTurret*>(target);
        float r = t->range.get();
        if (ImGui::DragFloat("Range", &r)) t->range = r;
    }
};
// in the .cpp
static bool registered = []{ MInspectorDrawer::registerDrawer(mnew<MTurretInspectorDrawer>()); return true; }();
```
Inherit **publicly**: a private base silently breaks `registerDrawer` access (there's a note about this in the directional light drawer).

### Asset inspector
`MAssetInspector::draw(asset)` has sections for materials (shader picker, shading mode, **render mode, blend mode, write depth, double sided**, properties), textures (import settings + save), cubemaps (6 face pickers), audio clips (preload, play preview, async waveform), text, shaders, static meshes (**scale factor and pivot** import settings with a live size preview, Save & Reimport), and a generic fallback.

## Menu bar

Items are `MMenubarItem` subclasses registered with `MMenubarTreeNode::registerItem`. The path (`"File/Save Scene"`) builds the menu tree; priority orders items (`MENU_PRIORITY_BASE_FILE = -5000`, `_EDIT = -3000`, `_WINDOW = 3000`, `_HELP = 5000`). Optional `getShortcut()`, `drawPopup()` (called every frame — the place to draw dialogs) and `isChecked()` (shows a check mark).

| Menu | Items |
|---|---|
| File | New Scene (Ctrl+N), Open Scene (Ctrl+O), Save Scene (Ctrl+S), Save Scene As, **Publish Game…**, Exit Editor |
| Edit | Cut (Ctrl+X), Copy (Ctrl+C), Paste (Ctrl+V), Duplicate (Ctrl+D), Align object to view, Align view to selected, Reset camera |
| Add | Empty Spatial, Camera, 2D ▸ Sprite, 3D Object ▸ New Static Mesh / New Skeletal Mesh, Animation ▸ (Bone Socket, Bone Control), Meshes ▸ Primitives (cube, sphere, cylinder, plane, cone, capsule), Light ▸ (ambient, directional, point, spot), Audio ▸ (source, listener), Physics ▸ (box, sphere, capsule, cylinder, mesh, convex hull), Rendering ▸ Post Process Stack, Effects ▸ Particle Emitter, Sky ▸ Procedural Skybox |
| Assets | Create ▸ Rendering ▸ Material / Shader / Skybox |
| Window | One checkable entry per registered window (Asset Browser, Console, Hierarchy, Inspector, Scene, Debug ▸ Memory), sorted by menu path; Layouts ▸ Save Layout…, Load Layout…, Reset to Default |
| Help | Documentation |

The hierarchy's **+** button and right-click **Add ▸** render the same `Add` subtree. New "add entity" items are one line with `REGISTER_SPATIAL_ENTITY_CREATE_MENU(ClassName, "Add/…", priority, EntityType, "Name")` (`menu_additem_macros.h`).

### Shortcuts
`MShortcutListener` checks every registered item's `MShortcutBinding {key, ctrl, shift, alt}` once per frame, after the input subsystem has polled. Skipped while an ImGui text field is active or a publish is running.

## Play mode
`MEditorSimulationManagerSubsystem` ([Subsystems and Domains](Subsystems-and-Domains#engine-domains)):
- **Play:** save a snapshot of the scene to `.engine_data/temp/`, push a runtime domain, reload the snapshot, disable the editor camera.
- **Stop:** close the play scene, reload the snapshot, restore the original scene path, delete the snapshot, pop the domain.

Nothing changed during play is kept. Duplicating during play copies runtime state into the play scene only.

## Project management
`MEditorProjectManager` (`src/editor/project/`) — see [Settings and Project Files](Settings-and-Project-Files#project-folder-layout):
- `prepare()`: read `.mtproj`, create folders, sync engine scripting data into the project (`.engine_data/scripting`, except the per-project script index), write `.vscode/settings.json` once, seed `imgui.ini` once (**now unused** — the editor keeps layouts in `.layout` files).
- `applyToAssetManager()`: project + engine routed source, `__PROJECT_NAME__` token, project templates folder.
- `syncScriptIndex()`: rewrite `.engine_data/scripting/symbols/lua/script_index.lua` when scripts change (only if the text differs, so LuaLS doesn't re-index needlessly).

Double-clicking a script opens **VS Code** with the project as workspace (falls back to the OS handler). Other assets open with their own `openAsset()`, or the OS default.

## Other editor features
- **Themes** (`themes/`): `me::midnight` (default) and `me::dark`, chosen by `MEditorSettings::editorTheme`.
- **Profiler window** (`editorwindows/profiler/`, drawn by `profiling/MProfilerStatsDisplayer`): line graphs of the last 128 samples per profiling key.
- **Thumbnails, templates, hot reload**: [Asset System](Asset-System#editor-only-features).
- **Duplicate** (`MEntityDuplicator`): round-trips the subtree through scene XML, inserts after the original with a unique name.
- **Cut / Copy / Paste** (`MEntityClipboard`, `editor_utils/entity_clipboard.*`): built on the two halves of the duplicator. Copy puts the entity's scene XML on the **system clipboard** (so it pastes into another editor instance); paste builds entities from it (also in the hierarchy's right-click menu). Cut only deletes the source once a paste succeeds, and only if the clipboard still holds what was cut.
- **UI asset creators** (`editorassetmanager/ui_asset_creators.*`): Create → UI Widget (folder with `.muia`, `.rml`, `.rcss`, `WidgetBehaviour` script), Create → UI → Structure / Style Sheet. **UI asset inspectors** (`asset_inspector_ui.cpp`): widget parts and Save, structure's nested widgets and Convert paths to GUIDs, font family/weight/preview and import settings — [UI](UI#editor-support).
- **Debugging tools** — buffer views, Profiler and Memory windows, UI debugger: [Debugging Tools](Debugging-Tools).
- **Mesh entity swapper** (`editor_utils/mesh_entity_swapper.*`): after a model's `importAs` changes, offers to swap scene entities for the matching mesh entity type, keeping name, parent, transform, material slots, script and children.
- **Asset drop spawner**: static mesh → `MStaticMeshEntity`, skeletal mesh → `MSkeletalMeshEntity`, audio → `MAudioSource`, `.comp` → instance.
- **Publishing**: File → Publish Game… → [Player and Publishing](Player-and-Publishing#publishing-from-the-editor).
- **Editor render stage** `MGizmoStage` (order 8500): copies scene depth into the target and draws all gizmos and icons.

## Adding to the editor
| To add                     | Do                                                                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A window                   | Subclass `MImGuiSubWindow` (with `DEFINE_OBJECT_SUBCLASS`), implement `onGui`, add `EDITOR_REGISTER_SUBWINDOW("Title", "Window/…", Type)` to its `.cpp` |
| A menu item                | Subclass `MMenubarItem` with a self-registering `static bool registered`                                                                                |
| An "Add entity" item       | `REGISTER_SPATIAL_ENTITY_CREATE_MENU(...)` in `add_entity.h`                                                                                            |
| An inspector               | Subclass a drawer, register it (above)                                                                                                                  |
| An asset inspector section | Add a `draw<Type>Asset` to `MAssetInspector`                                                                                                            |
| A Create-menu template     | A file in `templates/` + an entry in `templates.xml`, or a generated template in `builtin_asset_templates.cpp`                                          |
| An editor render pass      | Subclass `MRenderStage`, `addStage<T>()` in `loadPrerequisites`                                                                                         |

## Strengths and weaknesses

**Strengths**
- Self-registering windows, menus, drawers and shortcuts — extending the editor rarely touches existing files.
- Closable windows with saved, switchable layouts.
- Everything works through the same engine (scene, assets, pipeline) the player uses — what you see is what ships.
- Play mode is safe: snapshot + separate script domain.
- Good everyday tooling: hot reload, thumbnails, templates, VS Code integration, publishing.

**Weaknesses**
- No undo/redo.
- Selection is a single global pointer; no multi-select.
- Picking uses entity pivots, not geometry or physics raycasts.
- No settings UI (engine settings, physics layers), no build/project settings window beyond Publish.
- Large source files (the asset window is ~1800 lines) mix UI and logic.
