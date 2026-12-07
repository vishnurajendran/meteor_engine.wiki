
Back to [Home](Home) · Prev: [Settings and Project Files](Settings-and-Project-Files) · Next: [Debugging Tools](Debugging-Tools)

Code: `src/editor/`. User-facing guide: [Editor Guide](Guide-Editor).

Dear ImGui 1.91.9 (docking) on SFML 3 through ImGui-SFML, with ImGuizmo for transform handles and ImGuiFileDialog for file pickers.

## Application

`MEditorApplication` ([Architecture Overview](Architecture-Overview#editor-startup)):
- **Simulation state:** `Stopped`, `Simulating`, `SimulationPaused`. `startSimulation()` (refused while scripts compile, have errors, or a publish runs), `stopSimulation()`, `pauseSimulation()`. `onSimulationStateChanged` delegate.
- **Selection:** the static `MEditorApplication::SelectedObject` (an `MObject*` — an entity or an asset). Cleared on scene load; moved when a composition instance is reset.
- **Project:** `getProjectManager()` → `MEditorProjectManager`.
- **Splash screen:** a 960×540 window drawn on its own thread while the editor loads (`showSplashScreen`): artwork, the latest log line, project name and engine version (`ENGINE_VERSION` from `core/engine_version.h`, set by `project(... VERSION ...)` in CMake), a progress bar driven by `splashProgress`, and a close button that quits. It fades out when loading finishes.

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
| References | `MEditorReferenceWindow` | Node graph of what an asset uses and what uses it ([below](#references-window)). Window → References |
| Table Editor | `MTableEditorWindow` | Spreadsheet editor for `.csv` data tables ([Data Tables](Data-Tables#the-table-editor)). Window → Table Editor, or double-click a `.csv` |
| Editor Settings | `MEditorSettingsWindow` | File → Editor Settings… ([Settings windows](#settings-windows)) |
| Project Settings | `MProjectSettingsWindow` | Edit → Project Settings… ([Settings windows](#settings-windows)) |

The **Publish Game** window (`MPublishWindow`, `editor/publishing/`) is not registered: the File → Publish Game… menu item owns it and opens it ([Player and Publishing](Player-and-Publishing#publishing-from-the-editor)).

The asset browser adds **Show References** to a file's right-click menu, and its delete dialog lists the assets that still use the file (from the reference map). Texture thumbnails are real thumbnails now, made without loading the texture ([Asset System](Asset-System#editor-only-features)).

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
| `Q` / `W` / `E` | Translate / rotate / scale tool (not while flying, mid-drag, typing, or with Ctrl/Alt) |
| Toolbar | Translate / rotate / scale, local / world |

Camera input is ignored while simulating. Gizmos switch off when play mode starts and come back as they were when it stops (the eye button still works during play).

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
| File | New Scene (Ctrl+N), Open Scene (Ctrl+O), Save Scene (Ctrl+S), Save Scene As, **Publish Game…**, Editor Settings…, Exit Editor |
| Edit | **Undo (Ctrl+Z)**, **Redo (Ctrl+Y)**, Cut (Ctrl+X), Copy (Ctrl+C), Paste (Ctrl+V), Duplicate (Ctrl+D), **Delete (Del)**, Align object to view, Align view to selected, Reset camera, Project Settings… |
| Add | Empty Spatial, Camera, 2D ▸ Sprite, 3D Object ▸ New Static Mesh / New Skeletal Mesh, Animation ▸ (Bone Socket, Bone Control), Meshes ▸ Primitives (cube, sphere, cylinder, plane, cone, capsule), Light ▸ (ambient, directional, point, spot), Audio ▸ (source, listener), Physics ▸ (box, sphere, capsule, cylinder, mesh, convex hull), Rendering ▸ Post Process Stack, Effects ▸ Particle Emitter, Sky ▸ Procedural Skybox |
| Assets | Create ▸ Rendering ▸ Material / Shader / Skybox |
| Window | One checkable entry per registered window (Asset Browser, Console, Hierarchy, Inspector, References, Scene, Table Editor, Debug ▸ Memory / Profiler), sorted by menu path; Layouts ▸ Save Layout…, Load Layout…, Reset to Default |
| Help | Documentation |

The hierarchy's **+** button and right-click **Add ▸** render the same `Add` subtree. New "add entity" items are one line with `REGISTER_SPATIAL_ENTITY_CREATE_MENU(ClassName, "Add/…", priority, EntityType, "Name")` (`menu_additem_macros.h`).

### Shortcuts
`MShortcutListener` checks every registered item's `MShortcutBinding {key, ctrl, shift, alt}` once per frame, after the input subsystem has polled. Skipped while an ImGui text field is active or a publish is running. Menu items and shortcuts run inside an undo scope, so entities they create are recorded for undo automatically.

## Undo and redo

`editor/editor_utils/editor_utility_subsystem.*` (`MEditorUtilitySubsystem`), `editor_undo_commands.*`, `entity_snapshot.*`, `diff_patch.*`

The history is a list of commands — **Edit**, **Add**, **Remove**, **Group** — of up to 256 steps. **Edit → Undo / Redo** (Ctrl+Z / Ctrl+Y) step through it; the menu shows the top step's description. Most editing is recorded without the code doing it knowing:

- **Inspector:** any edit to the selected entity.
- **Transform gizmo:** one step per drag.
- **Menu items and shortcuts:** run in an undo scope, so entities they create are recorded.
- **Delete, paste, cut, duplicate, hierarchy drag and drop, rename, enable/disable.**

**How an edit is stored.** `SEntitySnapshot::capture` serialises an entity's own state (fields, name, enabled, transform, script tuning — not its children) to XML text. An Edit compares the snapshot before and after and keeps only the difference, as two text patches (`SDiffPatch`, a wrapper over Google's diff-match-patch — the `diff_match_patch` dependency). Undo applies the reverse patch and loads the result back into the **same** entity, so pointers and GUIDs survive; afterwards every field whose value changed gets `FieldBase::notifyChanged()`, so physics bodies rebuild, audio sources reload and so on. Add/Remove store the entity's subtree XML and its placement (parent GUID + sibling index).

**Recording from code**

```cpp
{ UNDO_EDIT(entity, "Rename Cube");  entity->setName(name); }   // recorded at end of scope, only if it changed
UNDO_BEGIN(this, entity, "Move Cube");  /* ...frames... */  UNDO_END(this);   // an edit spanning frames
UNDO_RECORD_ADDED(entity, "Create X");      // after creating it
UNDO_RECORD_REMOVED(entity, "Delete X");    // before other code destroys it
DELETE_OBJECT(entity);                      // a delete that records itself
UNDO_SCOPE("Paste");                        // one step until the end of the C++ scope
```

Nothing is recorded during play mode, and the history is cleared whenever the scene is closed (load, new scene, entering or leaving play mode), because entities and their GUIDs are rebuilt then. Only scene edits are undoable: asset edits (materials, import settings) are not, and the Table Editor has its own undo buttons.

### Clipboard and delete

The same subsystem owns the clipboard and delete (`COPY`, `CUT`, `PASTE`, `DELETE_OBJECT`):

- **Copy / cut / paste** work on entities, through an **internal clipboard** holding the entity's scene XML (the system clipboard is not touched). Paste builds new entities next to the target, as its last child (`PASTE(target, true)`, the hierarchy's *Paste As Child*), or at the end of the scene root. **Cut** remembers the source, dims it in the hierarchy (`isPendingCut`) and deletes it only when a paste succeeds, if the source is still in the scene; later pastes are plain copies.
- **Delete** (Del, Edit → Delete, hierarchy menu) deletes the entity and its children as one undoable step and clears the selection if it was among them.

## Settings windows

`editorwindows/settings/`

Two two-pane windows share `MSettingsWindow`: a searchable page list on the left, the page on the right, **Save** / **Revert** at the bottom. `*` marks pages with unsaved edits; pages whose changes need a restart say so, and keep a note after saving until the editor restarts.

| Window | Page | Edits | Stored in |
|---|---|---|---|
| **Project Settings** (Edit menu) | Physics | Gravity, physics layer names, the collision grid (each pair once; unnamed layers hidden). Applies to the running physics immediately | `PhysicsSettings.xml` |
| | UI | Scale mode and reference resolution for game UI, with a preview of `1dp` at common screen sizes ([UI](UI#scaling-and-reference-resolution)) | engine settings |
| | Engine | Every other engine settings field (window, shadows, physics limits, **asset eviction**). Restart required for most | engine settings |
| | Product | Game name, version, build number, company, output folder — the same values as the Publish window | `.mtproj` |
| **Editor Settings** (File menu) | General | The ImGui theme colours, applied on the next start | `<engine>/editor_settings/EditorThemeColors.xml` |
| | About | Engine version and the libraries it is built on | — |

**Adding a page:** implement `ISettingsPage` (`getTitle`, `onDraw`, optional `isDirty/save/revert/requiresRestart/getPriority`), or derive `TSerializedSettingsPage<T>` to edit a `SerializedClassBase` settings object — it draws the object's fields through the generic field drawer (`SFieldDrawer`), works on a copy, and saves through the object's save function; override `showField()` to hide fields and `drawExtra()` for custom UI. Register it in its `.cpp`:

```cpp
EDITOR_REGISTER_SETTINGS_PAGE(SETTINGS_GROUP_PROJECT, MPhysicsSettingsPage)   // or SETTINGS_GROUP_EDITOR
```

## References window

`editorwindows/references/editor_reference_window.*` — Window → References, or **Show References** on a file in the asset browser.

An [imnodes](https://github.com/Nelarius/imnodes) graph of the [reference map](Asset-System#reference-map-editor): what uses the focused asset on the left, the asset in the middle, what it uses on the right, up to five levels each way (**Uses depth**, **Used-by depth**). With **Follow selection** on, the graph follows the editor selection: an asset shows both directions; an entity (or any `MObject`) shows the assets it refers to through `MObject::getReferences()`.

- Nodes show the asset's type, its cached thumbnail, whether it is loaded and how many holders it has ("loaded, 2 holders" — why it isn't evicted), and use / used-by counts. Missing assets (a GUID nothing is registered under) are red; the focus is the theme's accent colour. Colours, rounding and borders are read from the live ImGui style every frame, so the graph follows the editor theme.
- **Double-click** a node to focus it. **Right-click:** Focus, Show in Asset Browser, Select, Copy Path, Copy Reference.
- Nodes keep their position while the focus stays the same (stable ids), so moved nodes stay put across rebuilds; **Re-center** lays them out again. **Rebuild map** rescans every asset file.
- Drawing never loads an asset (`peekAssetById`).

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
- **Themes** (`themes/`): `me::midnight` (default) and `me::dark`, chosen by `MEditorSettings::editorTheme`; colour edits from Editor Settings → General are applied on top at startup (`SEditorThemeColors`).
- **Profiler window** (`editorwindows/profiler/`, drawn by `profiling/MProfilerStatsDisplayer`): line graphs of the last 128 samples per profiling key.
- **Thumbnails, templates, hot reload**: [Asset System](Asset-System#editor-only-features).
- **Duplicate** (`MEntityDuplicator`): round-trips the subtree through scene XML, inserts after the original with a unique name.
- **Cut / Copy / Paste / Delete**: see [Clipboard and delete](#clipboard-and-delete). `MEntityClipboard` (`editor_utils/entity_clipboard.*`) serialises and rebuilds the entities, built on the two halves of the duplicator.
- **UI asset creators** (`editorassetmanager/ui_asset_creators.*`): Create → UI Widget (folder with `.muia`, `.rml`, `.rcss`, `WidgetBehaviour` script), Create → UI → Structure / Style Sheet. **UI asset inspectors** (`asset_inspector_ui.cpp`): widget parts and Save, structure's nested widgets and Convert paths to GUIDs, font family/weight/preview and import settings — [UI](UI#editor-support).
- **Debugging tools** — buffer views, Profiler and Memory windows, UI debugger: [Debugging Tools](Debugging-Tools).
- **Mesh entity swapper** (`editor_utils/mesh_entity_swapper.*`): after a model's `importAs` changes, offers to swap scene entities for the matching mesh entity type, keeping name, parent, transform, material slots, script and children.
- **Asset drop spawner**: static mesh → `MStaticMeshEntity`, skeletal mesh → `MSkeletalMeshEntity`, audio → `MAudioSource`, `.comp` → instance.
- **Publishing**: File → Publish Game… opens the two-pane Publish window → [Player and Publishing](Player-and-Publishing#publishing-from-the-editor).
- **Editor render stage** `MGizmoStage` (order 8500): copies scene depth into the target and draws all gizmos and icons.

## Adding to the editor
| To add                     | Do                                                                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A window                   | Subclass `MImGuiSubWindow` (with `DEFINE_OBJECT_SUBCLASS`), implement `onGui`, add `EDITOR_REGISTER_SUBWINDOW("Title", "Window/…", Type)` to its `.cpp` |
| A settings page            | `ISettingsPage` or `TSerializedSettingsPage<T>` + `EDITOR_REGISTER_SETTINGS_PAGE(group, Type)` |
| An undoable edit           | `UNDO_EDIT` / `UNDO_BEGIN`…`UNDO_END` around it; `UNDO_RECORD_ADDED/REMOVED` for structure |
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
- Good everyday tooling: hot reload, thumbnails, templates, VS Code integration, publishing, undo/redo, settings windows, a reference graph.

**Weaknesses**
- Undo covers scene edits only; asset edits (materials, import settings) aren't undoable.
- Selection is a single global pointer; no multi-select.
- Picking uses entity pivots, not geometry or physics raycasts.
- Large source files (the asset window is ~1800 lines) mix UI and logic.
