
Back to [Home](Home) · Prev: [Input](Input) · Next: [Editor (Meteorite)](Editor-Meteorite)

Code: `src/core/engine/settings/`, `src/core/engine/engine_statics.h`, `src/core/project/`, `src/editor/settings/`

## Settings classes

All are `SerializedClassBase` objects saved as `<root>` XML files ([Core Foundations](Core-Foundations#serialisation-serializedclassbase-and-fields)).

| Class | Fields | Edited by |
|---|---|---|
| `MEngineSettings` | `resX`, `resY`, `fps`, `shadowResolution` (unused — cascades are fixed at 2048, spot/point maps at 1024), `maxPhysicsTempAllocSize`, `physicsTickRate`, `maxPhysicsBodies`, `numPhysicsBodyMutexes`, `maxPhysicsBodyPairs`, `maxPhysicsContactConstraints`, `gravity` | Developer (XML) |
| `MEditorSettings : MEngineSettings` | + `editorTheme`, `lastOpenedScene`, `lastEdCameraPos`, `lastEdCameraRot` | Editor (automatic) + developer |
| `MPhysicsLayersSettings` | 32 `layerNames`, 32-row `collisionMatrix` ("1 0 1 …" strings) | Developer (XML); layers are picked in the collision body inspector |
| `MPlayerSettings` | `resX` (1280), `resY` (720), `fps` (60), `fullscreen` | Players |

> **⚠️ No settings UI**
>
> There is no editor window for engine settings, physics layer names or the collision matrix. Edit the XML files directly while the editor is closed (the editor rewrites `EditorSettings.xml` on resize and exit).

## Files and where they live

| File | Location | Loaded by |
|---|---|---|
| `EditorSettings.xml` | `<project>/.engine_data/settings/` | Editor: window size, fps, theme, last scene, editor camera, **and the project's render + physics settings** |
| `PhysicsSettings.xml` | `<project>/.engine_data/settings/` | Editor; dev player |
| `PlayerSettings.xml` | Project root (dev player) or next to the game exe (published) | Player |
| `<Name>.mtproj` | Project root | Editor, dev player, publisher |

### Who decides what in a published game

| Setting | Source | Players can change it? |
|---|---|---|
| Resolution, fps, fullscreen | `PlayerSettings.xml` | Yes |
| Physics tick rate, gravity, body limits, shadow resolution, other render settings | Project's `EditorSettings.xml`, **embedded in `.manifest`** at publish (editor-only fields stripped) | No |
| Physics layers + matrix | Project's `PhysicsSettings.xml`, **embedded in `.manifest`** | No |

The player applies the embedded engine settings with `MEngineStatics::applyProjectSettingsFromXml`, which takes everything except `resX/resY/fps`. Any setting added to `MEngineSettings` later is embedded and applied automatically.

## `MEngineStatics`

Global access to loaded settings:

```cpp
MEngineStatics::loadSettings<MEditorSettings>({ enginePath, physicsLayersPath });  // empty path = defaults, never saved
MEngineStatics::getEngineSettings();     // MEngineSettings* (cast to MEditorSettings in the editor)
MEngineStatics::getPhysicsLayers();      // MPhysicsLayersSettings*
MEngineStatics::getPlayerSettings();     // MPlayerSettings* (player)
MEngineStatics::saveAll();               // writes every settings object that has a path
// packaged builds:
MEngineStatics::loadPhysicsLayersFromXml(xml);  MEngineStatics::applyProjectSettingsFromXml(xml);
MEngineStatics::loadPlayerSettings(path);       // writes defaults if missing, applies window fields
// publishing:
MEngineStatics::physicsLayersToXml();  MEngineStatics::engineSettingsToXml();
```

## The project file (.mtproj)

`SProjectDescriptor` (`src/core/project/`):

```xml
<project formatVersion="1" name="MyGame" id="{guid}" engineVersion="">
  <assetFolders>
    <folder path="assets/"/>
  </assetFolders>
  <startupScene path="assets/scenes/main.scml"/>
  <publish version="1.0.0" publisher="" outputDirectory="Builds" maxPakSizeMB="512"/>
</project>
```

- Only `name` is required; everything else has defaults.
- `assetFolders` are what the editor scans (enumerates) for assets.
- `startupScene` is the first scene the editor opens when there is no last-opened scene, and what the player starts.
- `<publish>` remembers the Publish Game dialog's values.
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
│   ├── thumbnail_cache/          (git-ignored)
│   └── temp/                     play-mode scene snapshots (git-ignored)
├── .vscode/settings.json         LuaLS setup, written once
├── imgui.ini                     legacy editor layout, still seeded but no longer read
└── Builds/                       default publish output
```

## Strengths and weaknesses

**Strengths:** everything is plain, diffable XML from one serialisation system; render and physics settings are protected in published builds; new settings fields propagate to builds automatically.

**Weaknesses:** no settings UI; the project's render/physics settings share a file with editor-only state (`EditorSettings.xml`), which mixes "my editor" with "my game" in version control; `shadowResolution` exists but does nothing.
