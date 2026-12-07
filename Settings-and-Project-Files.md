
Back to [Home](Home) · Prev: [Input](Input) · Next: [Editor (Meteorite)](Editor-Meteorite)

Code: `src/core/engine/settings/`, `src/core/engine/engine_statics.h`, `src/core/project/`, `src/editor/settings/`, `src/editor/editorwindows/settings/` (settings windows)

## Settings classes

All are `SerializedClassBase` objects saved as `<root>` XML files ([Core Foundations](Core-Foundations#serialisation-serializedclassbase-and-fields)).

| Class | Fields | Edited by |
|---|---|---|
| `MEngineSettings` | `resX`, `resY`, `fps`, `shadowResolution` (unused — cascades are fixed at 2048, spot/point maps at 1024), `maxPhysicsTempAllocSize`, `physicsTickRate`, `maxPhysicsBodies`, `numPhysicsBodyMutexes`, `maxPhysicsBodyPairs`, `maxPhysicsContactConstraints`, `assetEvictionEnabled`, `assetEvictionInterval`, `assetEvictionIdleTime`, `assetMemoryBudgetMB` ([Asset System](Asset-System#reference-counting-and-eviction)), `uiScaleMode`, `uiReferenceWidth`, `uiReferenceHeight` ([UI](UI#scaling-and-reference-resolution)) | Project Settings → Engine / UI |
| `MEditorSettings : MEngineSettings` | + `editorTheme`, `lastOpenedScene`, `lastEdCameraPos`, `lastEdCameraRot` | Editor (automatic) |
| `MPhysicsSettings` | `gravity`, 32 `layerNames`, 32-row `collisionMatrix` ("1 0 1 …" strings) | Project Settings → Physics; layers are picked in the collision body inspector |
| `MPlayerSettings` | `resX` (1280), `resY` (720) — the game's render resolution ([Player and Publishing](Player-and-Publishing#render-resolution)) —, `fps` (60), `fullscreen` | Players |

Gravity used to be an engine setting; a `<gravity>` still in an older `EditorSettings.xml` is moved into `PhysicsSettings.xml` once (`MEngineStatics::migrateLegacyGravity`).

### Settings windows

The editor has two settings windows ([Editor](Editor-Meteorite#settings-windows)):

| Window | Pages |
|---|---|
| Edit → **Project Settings…** | Physics (gravity, layer names, collision grid — applied live), UI (scale mode, reference resolution — applied live), Engine (every other engine field; most need a restart), Product (`.mtproj` publish info) |
| File → **Editor Settings…** | General (theme colours → `<engine>/editor_settings/EditorThemeColors.xml`, next start), About |

Each page works on a copy: **Save** writes it, **Revert** discards it.

## Files and where they live

| File | Location | Loaded by |
|---|---|---|
| `EditorSettings.xml` | `<project>/.engine_data/settings/` | Editor: window size, fps, theme, last scene, editor camera, **and the project's render + physics settings** |
| `PhysicsSettings.xml` | `<project>/.engine_data/settings/` | Editor; dev player |
| `EditorThemeColors.xml` | `<engine>/editor_settings/` (editor-wide, not per project) | Editor |
| `PlayerSettings.xml` | Project root (dev player) or next to the game exe (published) | Player |
| `<Name>.mtproj` | Project root | Editor, dev player, publisher |

### Who decides what in a published game

| Setting | Source | Players can change it? |
|---|---|---|
| Render resolution, fps, fullscreen | `PlayerSettings.xml` | Yes |
| Physics tick rate, body limits, shadow resolution, asset eviction, UI scaling, other render settings | Project's `EditorSettings.xml`, **embedded in `.manifest`** at publish (editor-only fields stripped) | No |
| Gravity, physics layers + matrix | Project's `PhysicsSettings.xml`, **embedded in `.manifest`** | No |

The player applies the embedded engine settings with `MEngineStatics::applyProjectSettingsFromXml`, which takes everything except `resX/resY/fps`. Any setting added to `MEngineSettings` later is embedded and applied automatically.

## `MEngineStatics`

Global access to loaded settings:

```cpp
MEngineStatics::loadSettings<MEditorSettings>({ .engineSettingsPath = …, .physicsSettingsPath = … });  // empty = defaults, never saved
MEngineStatics::getEngineSettings();     // MEngineSettings* (cast to MEditorSettings in the editor)
MEngineStatics::getPhysicsSettings();    // MPhysicsSettings*
MEngineStatics::getPlayerSettings();     // MPlayerSettings* (player)
MEngineStatics::saveAll();               // writes every settings object that has a path
MEngineStatics::saveEngineSettings();  MEngineStatics::savePhysicsSettings();   // settings pages
// packaged builds:
MEngineStatics::loadPhysicsSettingsFromXml(xml);  MEngineStatics::applyProjectSettingsFromXml(xml);
MEngineStatics::loadPlayerSettings(path);       // writes defaults if missing; copies resX/resY/fps into the engine settings
// publishing:
MEngineStatics::physicsSettingsToXml();  MEngineStatics::engineSettingsToXml();
```

## The project file (.mtproj)

`SProjectDescriptor` (`src/core/project/`):

```xml
<project formatVersion="1" name="MyGame" id="{guid}" engineVersion="">
  <assetFolders>
    <folder path="assets/"/>
  </assetFolders>
  <alwaysPackFolders>
    <folder path="assets/resources/"/>
  </alwaysPackFolders>
  <startupScene path="assets/scenes/main.scml"/>
  <publish version="1.0.0" buildNumber="1" publisher="" outputDirectory="Builds" maxPakSizeMB="512"
           packEverything="false">
    <scenes>
      <scene path="assets/scenes/main.scml"/>
    </scenes>
  </publish>
</project>
```

- Only `name` is required; everything else has defaults.
- `assetFolders` are what the editor scans (enumerates) for assets.
- `alwaysPackFolders` are packed in full in every build, referenced or not — the place for assets scripts load by path at runtime. Default `assets/resources/`; an empty element means none. The editor warns when a script looks up an asset by path outside them ([Asset System](Asset-System#lookups)).
- `startupScene` is the first scene the editor opens when there is no last-opened scene, and what the player starts.
- `<publish>` remembers the Publish window's values: build info, `packEverything` (pack every project file, ignoring the selection) and the ticked `<scenes>`. Without `<scenes>` every scene counts as ticked ([Player and Publishing](Player-and-Publishing#what-gets-packed)).
- The editor's `MEditorProjectManager` owns the descriptor (`getDescriptor()`, `getMutableDescriptor()`, `saveDescriptor()`).

## Project folder layout

```
MyGame/
├── MyGame.mtproj
├── assets/                       scenes, materials, shaders, scripts, textures (+ .meta for each)
├── templates/                    optional project Create-menu templates (+ templates.xml)
├── .engine_data/
│   ├── settings/                 EditorSettings.xml, PhysicsSettings.xml
│   ├── scripting/                synced engine Lua data + generated script_index.lua (git-ignored)
│   ├── editor_layouts/           _session.layout (autosaved) + saved editor layouts
│   ├── references.map            asset reference map (derived, git-ignored)
│   ├── thumbnail_cache/          (git-ignored)
│   └── temp/                     play-mode scene snapshots (git-ignored)
├── logs/                         one log file per editor / player run
├── .vscode/settings.json         LuaLS setup, written once
├── imgui.ini                     legacy editor layout, still seeded but no longer read
└── Builds/                       default publish output
```

## Strengths and weaknesses

**Strengths:** everything is plain, diffable XML from one serialisation system; render and physics settings are protected in published builds; new settings fields propagate to builds automatically.

**Weaknesses:** the project's render settings share a file with editor-only state (`EditorSettings.xml`), which mixes "my editor" with "my game" in version control; most Engine page changes need a restart; `shadowResolution` exists but does nothing.
