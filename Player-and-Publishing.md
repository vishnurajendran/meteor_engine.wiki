
Back to [Home](Home) · Prev: [Debugging Tools](Debugging-Tools) · Next: [Tools](Tools)

Code: `src/player/`, `src/core/package/`, `src/editor/publishing/`, `src/editor/window/menubar/default/file/publish_game/`. User guide: [Publishing Guide](Guide-Publishing).

> **History**
>
> Publishing grew out of the standalone `asset_packer` experiment (a pak + path table). The format was redesigned inside the engine: one shared format header, GUID and path tables, build ids, embedded settings, core assets. See [Build-Pipeline](Player-and-Publishing) for the design notes.

## What a published game looks like

```
MyGame/                      (the output folder)
├── MyGame.exe               MeteorPlayer.exe, renamed after the game
├── glew32.dll, libassimp-6.dll, …   every DLL next to the editor
├── .manifest                game info, startup scene, project settings, core assets table,
│                            GUID → asset table, path → GUID table
├── 00.pak, 01.pak, …        asset bytes (meta + data per asset), core asset bytes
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
- **Development (no manifest):** behaves exactly like `MAssetManager` (imports everything).
- `listAssetPaths()` lists the whole package, so `MAssetManager.getAssetPaths()` in Lua sees everything, loaded or not.

> **First-use hitches**
>
> An asset first touched during gameplay is imported on that frame. Most assets load during scene load, but a scene-level preload pass is not implemented yet.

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
4. Window: titled with the game name, fullscreen if requested.
5. Subsystems, scene manager, `setPackage` + `refresh`, pipeline init.
6. Startup scene: by GUID first (survives moves), else path. Development uses the `.mtproj` startup scene.

## Publishing from the editor

**File → Publish Game…** (`MPublishGameMenubarItem`):

- **Dialog:** output folder (relative = inside the project; Browse… folder picker), game name, version, publisher, startup scene (combo of the project's scenes), max pak size (MB), "save the open scene first". Values are saved back to the `.mtproj` (`<publish>` and `startupScene`).
- **Validation:** the output can't be the engine folder or contain it, can't be inside `meteor_assets/`, can't be the project folder or contain it, can't be inside an asset folder.
- **Blocking progress popup** (modal, like the script-compile overlay): current file, progress bar, Cancel. Then a result: summary + **Open folder**, or the error, or "cancelled".
- **Editor locked while running** (`MGamePublisher::isPublishing()`): shortcuts, Play, hot reload / file watcher events (they queue and run afterwards), script index sync and script refresh are all paused.

### What `MGamePublisher` does (background thread)

```mermaid
flowchart TB
    subgraph main["Main thread"]
        A(["<b>Capture</b><br/>settings, project info,<br/>embedded + player settings XML"]):::app
    end

    subgraph worker["Publisher thread"]
        direction TB
        B["<b>Collect assets</b><br/>editor source listing + engine meteor_assets/<br/><i>minus shader_utils</i>"]:::step
        C{{"<b>Read each .meta</b><br/>missing meta or id → create + write back<br/>duplicate GUID → fail"}}:::hot
        D["<b>Report orphaned .meta</b><br/>never packed, logged as warnings"]:::step
        E[("<b>Write paks</b><br/>into .publish_staging<br/>assets, then core assets")]:::data
        F[("<b>Write .manifest</b>")]:::data
        G["<b>Copy runtime</b><br/>player exe renamed, DLLs,<br/>trimmed PlayerSettings.xml"]:::step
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
- Why pack all of `meteor_assets/`? The editor only *lists* `engine_assets/`, but engine shaders read their base source from `meteor_assets/shader_base/` by path.

## Strengths and weaknesses

**Strengths**
- One shared format definition: writer and reader can't drift.
- GUID + path tables, deterministic output, build-id mismatch protection, forward-compatible sections.
- Lazy loading: a game only loads what it uses.
- Read-only project settings; player-editable settings kept separate.
- Safe publishing: staging, cancel, editor lock, clear errors (duplicate GUIDs, missing player).

**Weaknesses / not done yet**
- No compression, encryption or integrity hashes. Paks can be read or edited with a hex editor.
- No streaming or unloading; no preload pass (first-use hitches).
- The GCC runtime DLLs (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll`) are **not** copied. A game only runs where MSYS2 UCRT64 is on `PATH`, unless you copy them by hand or link the runtime statically.
- Folders from older builds in the output aren't removed.
- No command-line publishing (editor only), no per-platform builds.
