
Back to [Home](Home) · Prev: [Debugging Tools](Debugging-Tools) · Next: [Tools](Tools)

Code: `src/player/`, `src/core/package/`, `src/editor/publishing/`, `src/editor/window/menubar/default/file/publish_game/`. User guide: [Publishing Guide](Guide-Publishing).

> **History**
>
> Publishing grew out of the standalone `asset_packer` experiment (a pak + path table). The format was redesigned inside the engine: one shared format header, GUID and path tables, build ids, embedded settings, core assets. See [Build-Pipeline](Player-and-Publishing) for the design notes.

## What a published game looks like

```
MyGame/                      (the output folder)
├── MyGame.exe               MeteorPlayer.exe, renamed after the game
├── glew32.dll, libassimp-6.dll, libstdc++-6.dll, …   the DLLs listed in MeteorPlayer.dlls
├── .manifest                game info, startup scene, project settings, core assets table,
│                            GUID → asset table, path → GUID table
├── 00.pak, 01.pak, …        asset bytes (meta + data per asset), core asset bytes —
│                            the planned project files + engine assets, not the whole project
└── PlayerSettings.xml       resolution, fps, fullscreen — the only player-editable file
```

## The package format

`src/core/package/package_format.h` is shared by the writer (editor) and the reader (player). All numbers little-endian; strings = u32 length + UTF-8 bytes.

### `.manifest`
```
Header   magic "MTMF" | formatVersion u32 | buildId str | pakCount u32 | assetCount u32
Sections (repeated):  tag u32 | size u32 | bytes
  INFO   name, id, version, publisher, engineVersion
  STRT   startup scene guid, path
  SETT   physics layers xml, engine settings xml        ← project settings, read-only
  CORE   count, then per core asset: name | pakId u32 | offset u64 | size u64
  ASST   count, then per asset (sorted by guid): guid | path | pakId u32 | offset u64 | metaSize u32 | dataSize u64
  PATH   count, then per asset (sorted by path): path | assetIndex u32 (row in ASST)
```
- Unknown section tags are **skipped**, so new sections can be added without breaking older players. Changing an existing section's layout needs a `FORMAT_VERSION` bump.
- Sorting by GUID and path makes output deterministic: the same input gives the same manifest.

### `NN.pak`
```
Header   magic "MTPK" | formatVersion u32 | buildId str | pakIndex u32
Entries  asset: [meta bytes][data bytes]; core asset: [data bytes]
```
Offsets in the manifest are absolute. A pak rolls over at the configured max size, except that an asset bigger than the limit gets a pak of its own.

### Build id
A fresh GUID per publish, written to the manifest and every pak. The player refuses to mount if any pak's magic, format version, build id or index disagrees. This catches mixing paks from different builds.

## Reading packages (player)

| Class | Role |
|---|---|
| `SPackagedAssetManifest` | Loads/validates the `.manifest`. `findByGuid`, `findByPath`, `findGuidByPath`, `forEachEntry`, `findCoreAsset`, `forEachCoreAsset`, `getGameInfo`, `getStartupScene`, `getSettings`. Also `serialise()` for the writer, so reading and writing sit side by side |
| `MPackagedAssetManager` | `loadManifest(dir)` + pak validation; `loadByGuid/loadByPath` → `shared_ptr<const SPackagedAssetData>` (blob + meta); `loadCoreAsset(name)`; `openStream(path)` (range stream straight from the pak); `unloadByGuids`. Nothing outside the player's asset manager talks to it directly |
| `MPackageAssetSource` | `IAssetSource` adapter: lets every importer, Assimp, miniaudio and scene loading read the package. Folders are derived from paths |

Thread safety: every read opens its own file handle. The loaded-asset cache holds `weak_ptr`s under a mutex, so two requests for a live asset share one copy, and memory is freed when the last user lets go.

## Lazy asset loading

`MPlayerAssetManager` (`src/player/assets/`):

- **Packaged:** `refresh()` only mounts. Nothing is imported until something asks:
  - `getAsset(path)` / `getAssetById(id)` / handle resolution miss → `loadOnDemand` / `loadOnDemandById` (hooks in `IAssetManagerSubsystem`)
  - looks the asset up in the manifest, imports it with the normal importer, then runs its `deferredAssetLoad` immediately. Dependencies (a material's shader, a cubemap's faces) load through their own lookups.
  - failures are remembered (logged once, not retried); names not in the package are reported once (`not in the package: …` vs `failed to import …`).
- **Development (no manifest):** behaves exactly like `MAssetManager` (registers everything).
- Either way, textures, meshes and animation clips are **lazy**: importing one only reads its meta; its data loads on first use and is evicted again when unused ([Asset System](Asset-System#two-step-loading)). The asset manager's `tick()` runs at the start of every player frame.
- `listAssetPaths()` lists the whole package, so `MAssetManager.getAssetPaths()` in Lua sees everything, loaded or not.

> **First-use hitches**
>
> An asset first touched during gameplay is imported and loaded on that frame. Opening a scene resolves its entities' asset references, which loads most of what the scene uses up front, but there is no explicit preload pass yet; the reference map (`collectUsesRecursive`) is the planned basis for one.

## Core assets

Engine files that are looked up by **name**, with no meta and no GUID, stored in the paks and listed in the manifest's `CORE` section:

| Prefix | Source folder | Read by |
|---|---|---|
| `shader_utils/` | `meteor_assets/shader_utils/*.glsl` | `MShaderCompiler::initialiseEngine` (GL named strings for `#include`) |
| `lua_modules/` | `.engine_data/scripting/modules/lua/*.lua` | `MLuaScriptContext::loadEngineModulesFromCoreAssets` (runs them, registers `package.preload`) |

Both systems only talk to the asset manager: `IAssetManagerSubsystem` has `providesCoreAssets()`, `listCoreAssets(prefix)` and `loadCoreAsset(name, out)`. The base implementation provides none, so the editor (and the player run from a project folder) read the engine folder. `MPlayerAssetManager` serves them from the package, which the player hands it straight after registering it, before the Lua contexts or the shader compiler exist. To add a new kind, add a prefix constant on `IAssetManagerSubsystem` and a row to `CORE_ASSET_SOURCES` in `game_publisher.cpp`.

## Player startup in detail

1. `loadManifest(engineRoot)`. A missing `.manifest` → development mode; a corrupt one → error log + development mode.
2. Engine settings start from defaults (never saved). Packaged: `loadPhysicsLayersFromXml` + `applyProjectSettingsFromXml` from `SETT`. Development: apply the project's `EditorSettings.xml`; physics layers from `PhysicsSettings.xml`.
3. `loadPlayerSettings(...)` — `PlayerSettings.xml` next to the exe (packaged) or in the project (dev); written with defaults if missing; resolution and fps applied.
4. Window: titled with the game name, fullscreen if requested, then `setRenderResolution(resX, resY)` ([Render resolution](#render-resolution)).
5. Subsystems, scene manager, `setPackage` + `refresh`, pipeline init.
6. Startup scene: by GUID first (survives moves), else path. Development uses the `.mtproj` startup scene.

## Render resolution

`MWindow::setRenderResolution` (`src/core/window/simple/windowing.*`)

The player always renders at `PlayerSettings.xml`'s `resX` × `resY`, whatever the window's size. The pipeline draws into an offscreen `sf::RenderTexture` of that size (the same path the editor's Scene view uses); each frame `MWindow::update` scales it into the window, aspect kept, centred, with black bars where the window's shape differs (smooth filtering). Resizing the window, or a fullscreen fallback to the desktop resolution, only changes that scaling — the pipeline is not resized.

Input is mapped back into render pixels so it lines up with the picture:

| What | Mapping |
|---|---|
| Gameplay mouse events (`SInput` position, buttons) | `MWindow::windowToRender(windowPos)` |
| RmlUi events | `MViewport::processWindowEvent(event, origin, scale)` with `getWindowToRenderMapping` |
| Locked cursor (mouse-look) | the OS cursor is warped to the window centre; the input subsystem gets that point in render pixels |

A position in the black bars maps outside `0…resX` / `0…resY`. Without `setRenderResolution` (the editor) a window renders at its own size and `getRenderBuffer()` is the window itself.

## Publishing from the editor

**File → Publish Game…** opens the **Publish window** (`MPublishWindow`, `src/editor/publishing/publish_window.*`; the menu item `MPublishGameMenubarItem` owns it and draws the progress popup). Two panes, like the settings windows:

| Page | Contents |
|---|---|
| **Basic** | Game name, version, build number, company, output folder (relative = inside the project; Browse… folder picker) |
| **Scenes** | Every scene with a **Pack** checkbox, how many assets it pulls in, and a **Startup** radio button. The startup scene is highlighted (`STARTUP`) and can't be unticked. Filter, Tick all / Untick all |
| **Assets** | `meteor_assets/` (always packed), every folder named `resources` in the project plus configured ones, each with a **Pack** checkbox and file count, **Add folder**; the always-included types and model companions, explained |
| **Packaging** | Max pak size (MB), save the open scene first, **Pack every project file** (ignore the selection — the old behaviour) |
| **Summary** | Problems found before building, then **Packed** (file + why) and **Left out** lists, with a filter |

The footer shows the status (ready, or how many problems to fix) with **Refresh** (rescan changed files for references, list files again, re-plan), **Save** (write the form to the `.mtproj`) and **Publish** (disabled while there are errors). Everything is saved to the `.mtproj`: `<publish>` (including `packEverything` and the ticked `<scenes>`), `startupScene` and `alwaysPackFolders` ([Settings and Project Files](Settings-and-Project-Files#the-project-file-mtproj)).

**Summary checks.** Errors block publishing: no game name, no output folder, no scenes, no startup scene. Warnings: references to assets that don't exist (with the files using them); unticked scenes that packed files refer to (usually a script loading the next level by path — tick them if the game needs them); an always-pack folder with no files; assets that scripts looked up by path this session that won't be in the build.

### What gets packed

`src/editor/publishing/publish_plan.*` — `MPublishPlanner::build`, computed on the main thread from the [reference map](Asset-System#reference-map-editor) and handed to the publisher as a list of paths.

| Why (Summary) | Rule |
|---|---|
| Scene | A ticked scene (the startup scene always) |
| Resources | Inside a ticked always-pack folder. Scripts can only reliably look up assets by path at runtime if they are here |
| Always (type) | Found by name rather than by reference: scripts (`import()`), fonts (registered by family), UI files (`.rml` / `.rcss` / `.muia`, linked by relative path), shaders |
| Referenced | Used, directly or not, by any of the above — `uses` followed breadth-first. **Except scenes:** an unticked scene is never packed or followed, even when a packed file names it |
| Model file | A file no importer takes (`.bin`, `.mtl`) next to a packed model |

Everything else in the project stays out. Engine assets are packed separately, all of `meteor_assets/` except what only the editor uses (`MPublishPlanner::shipsEngineFile`: `meteor_assets/fonts/` — the editor's UI fonts; game fonts are in `engine_assets/fonts/` — and `.zip` archives). Before planning, Publish saves the open scene (if ticked) and rescans its references immediately.

Because the map only sees references written in files, an asset reached only through a path **built at runtime** (`"assets/sfx/" .. name .. ".wav"`) is missed unless it is in an always-pack folder. A literal path in a script is fine: scripts are always packed and their references followed.
- **Output validation** (publisher): the output can't be the engine folder or contain it, can't be inside `meteor_assets/`, can't be the project folder or contain it, can't be inside an asset folder.
- **Blocking progress popup** (modal, like the script-compile overlay): current file, progress bar, Cancel. Then a result: asset and pak counts + **Open folder**, or the error, or "cancelled".
- **Editor locked while running** (`MGamePublisher::isPublishing()`): shortcuts, Play, hot reload / file watcher events (they queue and run afterwards), script index sync and script refresh are all paused.

### What `MGamePublisher` does (background thread)

```mermaid
flowchart TB
    subgraph main["Main thread"]
        A(["<b>Capture</b><br/>settings, project info,<br/>embedded + player settings XML"]):::app
    end

    subgraph worker["Publisher thread"]
        direction TB
        B["<b>Collect assets</b><br/>planned project paths + engine meteor_assets/<br/><i>minus shader_utils, editor fonts, archives</i>"]:::step
        C{{"<b>Read each .meta</b><br/>missing meta or id → create + write back<br/>duplicate GUID → fail"}}:::hot
        D["<b>Report orphaned .meta</b><br/>never packed, logged as warnings"]:::step
        E[("<b>Write paks</b><br/>into .publish_staging<br/>assets, then core assets")]:::data
        F[("<b>Write .manifest</b>")]:::data
        G["<b>Copy runtime</b><br/>player exe renamed, DLLs from MeteorPlayer.dlls,<br/>trimmed PlayerSettings.xml"]:::step
        H(["<b>Finalise</b><br/>remove old .manifest + *.pak,<br/>move staging into place"]):::sub
        B --> C --> D --> E --> F --> G --> H
    end

    A --> B

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style main fill:transparent,stroke:#4a90d9,stroke-dasharray:4 3
    style worker fill:transparent,stroke:#8c959f,stroke-dasharray:4 3
```

- Everything goes to a staging folder first. **Cancel or failure leaves the previous build untouched.**
- Logging from the job is queued and printed on the main thread by `tick()`.
- Why pack (nearly) all of `meteor_assets/`? The editor only *lists* `engine_assets/`, but engine shaders read their base source from `meteor_assets/shader_base/` by path.
- **Runtime DLLs:** the build writes the DLLs the player needs to `MeteorPlayer.dlls` next to it (`cmake/CopyRuntimeDlls.cmake` follows the executable's imports recursively, including the GCC runtime), and exactly those ship. A missing one fails the publish rather than the game on a player's machine.

## Strengths and weaknesses

**Strengths**
- One shared format definition: writer and reader can't drift.
- GUID + path tables, deterministic output, build-id mismatch protection, forward-compatible sections.
- Lazy loading and eviction: a game only loads what it uses, and lets go of what it stops using.
- Builds contain what the ticked scenes need, not the whole project; the Summary shows exactly what goes in and why before building.
- Fixed render resolution independent of the window.
- Read-only project settings; player-editable settings kept separate.
- Safe publishing: staging, cancel, editor lock, clear errors (duplicate GUIDs, missing player, missing DLLs).

**Weaknesses / not done yet**
- No compression, encryption or integrity hashes. Paks can be read or edited with a hex editor.
- No streaming or async loading; no preload pass (first-use hitches).
- The plan can't see references built at runtime; those assets need an always-pack folder.
- Folders from older builds in the output aren't removed.
- No command-line publishing (editor only), no per-platform builds.
