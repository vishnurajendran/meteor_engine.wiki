
Back to [Home](Home) · Prev: [Scene and Entities](Scene-and-Entities) · Next: [Data Tables](Data-Tables)

Code: `src/core/engine/assetmanagement/` (core), `src/editor/editorassetmanager/` (editor), `src/player/assets/` (player), `src/core/package/` (packages)

## Concepts

```mermaid
flowchart LR
    subgraph inputs["Where assets come from"]
        direction TB
        SRC[("<b>IAssetSource</b><br/>folder, routed folders,<br/>package")]:::data
        IMP{{"<b>Importers</b><br/>chosen by extension"}}:::core
    end
    MGR["<b>Asset manager</b><br/>path → MAsset*<br/>GUID → MAsset*"]:::app
    H["<b>TAssetHandle / TAssetRef</b><br/>resolve by GUID,<br/>fall back to path"]:::core
    USE(["Entities, materials,<br/>scripts"]):::sub

    SRC -->|bytes| MGR
    IMP -->|create MAsset| MGR
    MGR --> H --> USE

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef editor fill:#fdecec,stroke:#d4544f,stroke-width:1.5px,color:#4a1414
    classDef step fill:#f6f8fa,stroke:#8c959f,stroke-width:1.5px,color:#24292f
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style inputs fill:transparent,stroke:#e0952a,stroke-dasharray:4 3
```

| Term | Meaning |
|---|---|
| **Asset** | An `MAsset` subclass instance, created from one file by an importer |
| **Asset path** | Forward-slash path relative to the source root: `assets/scenes/main.scml`, `meteor_assets/engine_assets/shaders/default/lit.mesl` |
| **Asset GUID / asset id** | Stable id from the asset's `.meta` file. Survives renames and moves. |
| **Importer** | `MAssetImporter` subclass that turns a file of a given extension into an `MAsset` |
| **Source** | `IAssetSource`: loose folder, routed folders, or a published package |
| **Lazy asset** | An asset registered from its `.meta` alone; its file is read on first use ([Two-step loading](#two-step-loading)) |
| **Holder** | A live `TAssetHandle` or `TAssetRef` pointing at an asset. Assets with holders are never evicted ([Eviction](#reference-counting-and-eviction)) |
| **Reference map** | The editor's record of which asset uses which, built by scanning files ([Reference map](#reference-map-editor)) |

## `MAsset`

```cpp
class MAsset : public MObject {
    SString path, assetId; bool valid;
public:
    SString getPath() const; SString getFullPath() const;   // full = disk path, editor only
    bool isValid() const;                      // loads a lazy asset first
    SString getAssetId() const;
    virtual bool requestReload() = 0;          // re-read from the source (hot reload)
    virtual bool save() { return false; }      // write back through the writable source
    virtual bool openAsset() { return false; } // editor "open" action
    // dependency support:
    virtual bool hasDeferredLoad() const { return false; }
    virtual void deferredAssetLoad(bool forced) {}
    virtual bool dependsOn(const SString& assetPath) const { return false; }

    // two-step (lazy) loading - see below
    bool ensureLoaded() const;                 // load now if Unloaded; true if Ready
    EAssetLoadState getLoadState() const;      // Unloaded / Loading / Ready / Failed
    bool isLoaded() const; bool isLazy() const;
    void unload();                             // lazy assets: drop the data, keep the object
    virtual size_t getMemoryFootprint() const; // rough bytes, for the eviction budget
protected:
    void markLazy();                           // call in the constructor of a lazy asset
    virtual bool onLoad();                     // read the file, build the data
    virtual void onUnload();                   // free it
    void setLoadResult(bool ok);               // after a reload in requestReload()
};
```

## Built-in asset types

| Extension(s) | Asset class | Importer | Module |
|---|---|---|---|
| `.scml` | `MSceneAsset` | `MSceneAssetImporter` | scene |
| `.mesl` | `MShaderAsset` | `MShaderAssetImporter` | graphics/shader |
| `.material` | `MMaterialAsset` (deferred) | `MMaterialAsserImporter` | graphics/material |
| `.png .jpg .jpeg` | `MTextureAsset` (type `default` or `ui`) | `MTextureAssetImporter` | texture |
| `.skybox` | `MCubemapAsset` (deferred) | `MCubemapAssetImporter` | skybox |
| `.gltf .glb .obj .fbx` | `MStaticMeshAsset`, `MSkeletalMeshAsset` or `MAnimClipAsset` (by `importAs`) | `MModelAssetImporter` | 3d/model |
| `.wav .mp3 .flac` | `MAudioClipAsset` | `MAudioAssetImporter` | audio |
| `.lua` | `MLuaScriptAsset` | `MLuaScriptAssetImporter` | scripting |
| `.comp` | `MCompositionAsset` | `MCompositionAssetImporter` | composition |
| `.txt` | `MTextAsset` | `MTextAssetImporter` | assetmanagement |
| `.rml` | `MUIStructureAsset` | `MUIStructureAssetImporter` | ui/assets |
| `.rcss` | `MUIStyleAsset` | `MUIStyleAssetImporter` | ui/assets |
| `.muia` | `MUIWidgetAsset` (deferred) | `MUIWidgetAssetImporter` | ui/assets |
| `.ttf .otf` | `MFontAsset` | `MFontAssetImporter` | font |
| `.csv` | `MTableDataAsset` | `MTableDataAssetImporter` | data/data_assets ([Data Tables](Data-Tables)) |

**Lazy types:** textures, static meshes, skeletal meshes and animation clips are registered from their `.meta` and load on first use. Audio clips were already lazy (the clip is created on first `getAudioClip()`). Everything else still loads when it is imported.

> **Mesh formats**
>
> Assimp is built with only the glTF, OBJ (reads its `.mtl`) and FBX importers. To add a format, enable its `ASSIMP_BUILD_<FMT>_IMPORTER` in `CMakeLists.txt` **and** add the extension to `MModelAssetImporter::canImport`.

**Mesh import settings** (`.meta` → `<meshImport>`): `importAs` (`Auto` / `StaticMesh` / `SkeletalMesh` / `AnimationOnly` — picks the asset class; `Auto` is detected on first import and written back), `maxBoneInfluences` and `sampleRate` for rigged/animated files (see [Animation](Animation#importing-models)), `scaleFactor` (uniform scale baked into the vertices, for assets authored in other units) and `pivot` (`EMeshPivot`: `0` file origin, `1` bounds centre, `2` bottom centre — good for props that sit on the ground). The pivot is computed from the whole model's bounds. They apply on the next reload (**Save & Reimport** in the asset inspector, which previews the resulting size live). Changing `importAs` changes the asset's C++ class, so it goes through `MAssetManager::reimportAsset` (destroy + recreate) rather than `requestReload`.

Files the asset system skips: `*.meta` sidecars and any file whose name starts with `~` (`MAssetPath::isIgnored`).

## The asset manager

`MAssetManager` (implements `IAssetManagerSubsystem`).

### Registering everything — `refresh()`

1. `cleanup()` — delete every asset.
2. `source().enumerate(...)` — for each file: `loadAsset(path)`. Lazy importers only read the `.meta`, so this is cheap even for a big project.
3. Run `deferredAssetLoad(false)` on every asset with `hasDeferredLoad()`. Materials resolve their shader here; cubemaps build from their face textures (which loads those textures).

### Loading one — `loadAsset(path)`

1. Normalise the path, get the extension.
2. No `.meta`? Create one with a new GUID (only if the source is writable — packages carry meta in their table).
3. Read the meta XML.
4. Ask each importer `canImport(ext)`. The first that returns a valid asset wins.
5. Store it under `assetMap[path]` and, if the meta has an id, `assetMapByAssetId[id]`.

The **editor** registers every asset up front (lazy types without reading their files). The **published player** doesn't even register an asset until it is first looked up ([Player and Publishing](Player-and-Publishing#lazy-asset-loading)): lookups that miss call the `loadOnDemand(path)` / `loadOnDemandById(id)` hooks, which the player's manager overrides. Either way, a lazy asset then reads its file on first use.

### Lookups

```cpp
auto* am = MEngineSubsystemRegistry::getSubsystem<IAssetManagerSubsystem>();
TAssetHandle<MTextureAsset> t1 = am->getAsset<MTextureAsset>("assets/textures/brick.png");
TAssetHandle<MTextureAsset> t2 = am->getAssetById<MTextureAsset>("5f2c…");
TAssetHandle<MTextureAsset> t3 = am->getAssetFromReference<MTextureAsset>("guid:5f2c…"); // or a bare path
```

From Lua: `MAssetManager.find(path)`, `.findById(id)`, `.findByReference(ref)`, `.exists(path)`, `.getAssetPaths()`.

**Looking up does not load.** `getAsset` / `getAssetById` / `getAssetFromReference` only hand out a handle; the asset loads when the handle is first dereferenced (`get()`, `->`, `isValid()`). `exists()` and `toCanonicalReference()` never load. To inspect an asset without loading it at all — path, GUID, type, import settings — use:

```cpp
MAsset* a = am->peekAsset("assets/tex/brick.png");   // registered object, loaded or not; nullptr if unknown
MAsset* b = am->peekAssetById(guid);                  // never imports on demand either
```

The asset browser, drag-and-drop type checks, the References window and thumbnail requests all use `peek`, so browsing never pulls assets into memory.

**Script lookups outside the always-pack folders.** In the editor, `MAssetManager.find` / `findById` / `findByReference` / `exists` from Lua warn once per path when the asset is outside the project's always-pack folders (`<alwaysPackFolders>` in the `.mtproj`, default `assets/resources/`, engine `meteor_assets/` exempt). A published game only contains such an asset if a packed file names it in full; a path built at runtime returns null in the build. See [Player and Publishing](Player-and-Publishing#what-gets-packed).

## Two-step loading

`src/core/engine/assetmanagement/asset/asset.h`

A lazy asset is created in two steps:

1. **Lightweight load** — the importer builds the `MAsset` from its path and `.meta` (GUID, import settings). Nothing else is read. The asset is `Unloaded`.
2. **Full load** — the first time anything needs its data, `ensureLoaded()` runs `onLoad()`: read the file, decode, upload to the GPU. `Ready` on success, `Failed` otherwise.

```mermaid
stateDiagram-v2
    [*] --> Unloaded: importer (meta only)
    Unloaded --> Loading: ensureLoaded()
    Loading --> Ready: onLoad() ok
    Loading --> Failed: onLoad() failed
    Ready --> Unloaded: unload() (eviction, transient scope)
    Failed --> Unloaded: requestReload()
```

`ensureLoaded()` is called from every path that hands out usable data, so callers never see a half-loaded asset:

- the handle resolver (`TAssetHandle::get()`, `->`, `isValid()`) and `TAssetRef::resolve()`
- `internal_unsafe_getAsset` / `internal_unsafe_getAssetById`
- every data accessor of a lazy asset: `MTextureAsset::getTexture()`, `MStaticMeshAsset::getMeshes()`, `MSkeletalMeshAsset::getSkeleton()` / `getMeshes()` / `getGeneration()`, `MAnimClipAsset::getClips()`, …
- `MAsset::isValid()`

A loaded asset costs one compare per call. `ensureLoaded()` is logically `const` (loading doesn't change what the asset is), so const accessors can call it.

**Rules and consequences**

- Loading happens on the calling thread and may touch GL: use lazy assets from the main thread.
- A broken file is no longer rejected at import. It shows in the asset browser and logs its error on first use (`MAsset:: failed to load …`); its handles then resolve to `nullptr`, like a missing asset.
- `requestReload()` on an `Unloaded` asset does nothing (the next use reads the new file). On a `Failed` one it tries a fresh load. On a `Ready` one it reloads in place and keeps the old data if the new file fails.
- Assets that don't call `markLazy()` are `Ready` from construction and behave exactly as before. Cubemaps derive from `MTextureAsset` but use its eager constructor.

**Making an asset lazy** — the constructor only reads import settings, the data access calls `ensureLoaded()`:

```cpp
MMyAsset::MMyAsset(const SString& path, const pugi::xml_node& settings) : MAsset(path) {
    loadSettings(settings);
    markLazy();                                  // Unloaded until first use
}
bool MMyAsset::onLoad()   { return loadFromSource(); }
void MMyAsset::onUnload() { data.clear(); }      // keep path, GUID, settings
const Data& MMyAsset::getData() const { ensureLoaded(); return data; }
bool MMyAsset::requestReload() {
    if (getLoadState() == EAssetLoadState::Unloaded) return true;
    if (getLoadState() == EAssetLoadState::Failed)   { markLazy(); return ensureLoaded(); }
    setLoadResult(loadFromSource()); return valid;
}
```

**Transient loads** — `MAssetTransientLoadScope` records every lazy asset that finishes loading while it is alive and unloads them when it ends; assets that were already loaded are left alone. The thumbnail renderer wraps each render in one, so generating a mesh or material preview doesn't leave the mesh or its textures resident.

## Reference counting and eviction

`src/core/engine/assetmanagement/asset/asset_ref_count.h`, `MAssetManager::evictUnusedAssets`

Lazy assets that nothing uses are unloaded again, so memory follows what the game actually uses rather than everything it ever touched.

**Holders.** One `SAssetRefRecord` per GUID counts the live `TAssetHandle` and `TAssetRef` objects pointing at it — every copy counts, moves transfer, a moved-from handle is null. A `TAssetRef` field on an entity therefore keeps its mesh, material or clip sources loaded for as long as the entity exists. Records are keyed by GUID (not by `MAsset*`), so counts survive a reimport or refresh, and they are never freed (a handle may be destroyed during static shutdown). Counting is atomic; handles may be copied on any thread.

**Last use.** Each record also stores when the asset was last used: every `ensureLoaded()` call (every data access) and every time the last holder lets go stamp it. Code that looks an asset up every frame through a temporary handle — a material sampling its textures — keeps it current without holding it.

**The pass.** `MAssetManager::tick()` runs at the start of every frame in both the editor and the player. It advances the holders' clock and, every `assetEvictionInterval` seconds, calls `evictUnusedAssets(idleTime, budget)`:

1. Collect loaded lazy assets with **no holders** that haven't been used for `assetEvictionIdleTime` seconds.
2. If a memory budget is set and loaded lazy assets fit in it, stop.
3. Unload the coldest first (`MAsset::unload()`), until under budget (or all of them with budget 0).

The `MAsset` object stays; the next use loads the data again.

| Engine setting (Project Settings → Engine) | Default | Meaning |
|---|---|---|
| `assetEvictionEnabled` | `true` | Run the pass at all |
| `assetEvictionInterval` | `30` | Seconds between passes |
| `assetEvictionIdleTime` | `60` | Seconds unused before an asset may go |
| `assetMemoryBudgetMB` | `4096` | Evict only while loaded lazy assets exceed this; `0` = evict every idle asset |

The settings are read on every pass, so edits apply without a restart. Sizes come from `MAsset::getMemoryFootprint()`: textures from size, compression and mipmaps; meshes from vertex and index data (counted twice, CPU copy + GPU). Animation clips report 0.

> **Keep a handle while you use data from an asset**
>
> Eviction only sees holders and recent use. Code that keeps data taken out of an asset — a GL texture id, an `MStaticMesh*` — without a handle and without touching the asset every frame can have it unloaded under it. Keep a `TAssetHandle` for as long as you use the data. RmlUi's render interface does this for every asset texture the UI draws with.

Why the default budget isn't 0: materials always stay loaded, so they can't hold their textures (that would pin every texture forever). Textures used by materials stay alive by being drawn. With no budget, a texture off-screen for a minute would unload and hitch when it comes back; the budget keeps that from happening while memory is plentiful.

The References window shows each loaded asset's holder count ("loaded, 2 holders"), which tells you why something isn't being evicted.

## Reference map (editor)

`src/editor/editorassetmanager/references/asset_reference_map.*` — `MEditorAssetManager::getReferenceMap()`

Which asset uses which, for the whole project, without loading anything:

| Direction | Meaning | Stored |
|---|---|---|
| `uses` | GUID → GUIDs it references | yes, in `<project>/.engine_data/references.map` |
| `usedBy` | GUID → GUIDs that reference it | no, rebuilt in memory from `uses` |

Only one direction is stored, so the file can never disagree with itself. `setUses()` keeps `usedBy` in step incrementally.

**How references are found.** Each asset's file and its `.meta` are scanned as text and split into tokens on whitespace and the punctuation around references in XML, Lua and the engine's formats. A token is a reference if it is:

- `guid:<id>` — the form scenes, materials, cubemaps … save (kept even if no asset has that GUID, so broken references show up as missing assets);
- a **bare GUID** (`8-4-4-4-N` hex, N ≥ 12) that a registered asset has — e.g. `MAssetManager.findById("…")` in a script. Unregistered ones are ignored: scenes are full of entity GUIDs in the same format;
- an **asset path** (has a `/` or `\` and a `.`) that matches a registered asset — hand-written files, older files, `MAssetManager.find("assets/sfx/boom.wav")` in a script.

Binary formats (images, audio, models, fonts) are skipped; their `.meta` is still scanned. An asset never uses itself.

**Staying current.** `sync()` runs on every `refresh()`: it loads the saved map, drops GUIDs that are gone, and rescans only assets whose **stamp** (a hash of the file's and its meta's modification time and size) changed. After the first full scan a refresh costs one `stat` per asset. Single assets are rescanned on file change (watcher), add/import/reimport, editor save and delete. The file is written at most every 2 s from `tickHotReload()`, and on cleanup — always to the project it was loaded from, so switching projects never mixes maps. Format: [File Format Reference](File-Format-Reference#reference-map-referencesmap).

**Uses**
- **Hot reload:** `reloadAsset()` asks `getUsedBy(asset)` for candidates and confirms each with `dependsOn()`, instead of checking every deferred asset (`MAssetManager::collectReloadDependents`, overridden by the editor).
- **Delete:** the asset browser's delete dialog lists the assets that still use the file.
- **Publishing:** the publish plan follows `uses` from the ticked scenes ([Player and Publishing](Player-and-Publishing#what-gets-packed)).
- **The References window** draws it ([Editor](Editor-Meteorite#references-window)).
- `collectUsesRecursive(roots)` — everything reachable from a set of GUIDs.

**Limits.** References built at runtime (a script concatenating a path) are invisible. A file that names an asset by path *before* that asset existed isn't picked up until the file changes; **Rebuild map** in the References window rescans everything. The map is derived data: deleting the file just costs one full rescan.

**Object references.** For non-asset objects, `MObject::getReferences()` returns the assets an object refers to as `guid:<id>` (or a bare path), without loading anything. The default walks every `TAssetRef` field of a `SerializedClassBase` (each `Field<TAssetRef<T>>` implements `IAssetReferenceField`); classes override it to add references kept elsewhere — `MSkeletalMeshEntity` adds its animation sources. The References window uses it for entities.

## GUIDs and meta files

Every asset file has a sidecar `<file>.meta`:

```xml
<?xml version="1.0"?>
<asset_id id="e255740e-247b-4c46-bf7a-000018197c9ebf6697cf">
  <!-- optional per-type import settings -->
  <textureImport>
    <filterMin>Linear</filterMin><filterMag>Linear</filterMag>
    <wrapS>Repeat</wrapS><wrapT>Repeat</wrapT>
    <maxSize>0</maxSize><compression>None</compression>
  </textureImport>
</asset_id>
```

Audio clips store `<audioclip><preload>…</preload></audioclip>`; meshes `<meshImport><scaleFactor>…</scaleFactor><pivot>…</pivot></meshImport>`. Folders get `.meta` files too.

> **Commit `.meta` files**
>
> The GUID lives only in the `.meta`. Deleting one gives the asset a new GUID on the next load and breaks every `guid:` reference to it. Copying a file *with* its `.meta` creates two assets with the same GUID — the publisher refuses to build until one is removed.

## Handles and references

Three ways to hold an asset, from safest to rawest:

| Type | Stores | Use when |
|---|---|---|
| `TAssetRef<T>` | GUID **and** path | Serialised fields (`DECLARE_FIELD(mesh, TAssetRef<MStaticMeshAsset>, {})`). Resolves by GUID, falls back to path and backfills the GUID. Written to XML as `guid:<id>`. Counts as a holder once it knows the GUID |
| `TAssetHandle<T>` | GUID + a resolver function + a holder record | Runtime references. `get()` resolves through the manager every call (loading a lazy asset the first time), so it never dangles across reloads. `operator bool`, `->`, implicit up/down casts between asset types. Every copy is a holder |
| Raw `T*` | a pointer | Hot paths only (`internal_unsafe_getAsset`). **Dangles after `refresh()`**, and data taken from it can be evicted — never store across frames |

Serialised reference format: `guid:<asset-id>`, or a bare asset path in hand-written or older files. Paths are upgraded to `guid:` on the next save.

## Asset sources

`src/core/engine/assetmanagement/source/`

```cpp
class IAssetSource {                       // read-only; what runtime code depends on
    bool exists(path); void enumerate(fn);
    bool readBytes(path, out); bool readText(path, out);
    std::unique_ptr<IAssetStream> openStream(path);   // seekable, one cursor per stream
    bool hasMeta(path); bool readMeta(path, xmlDoc);
    SString getDiskPath(path);             // empty for packages
    IWritableAssetSource* asWritable();    // nullptr when read-only
};
class IWritableAssetSource : public IAssetSource {   // editor only
    writeBytes/writeText/writeMeta/remove/createDirectory/removeDirectory
};
```

| Source | Used by | Notes |
|---|---|---|
| `MDirectoryAssetSource(root, searchPaths)` | Editor, dev player | Loose files. `enumerate` walks only `searchPaths`, but any path under `root` can be read |
| `MRoutedAssetSource(fallback)` + `addRoute(prefix, source)` | Editor, dev player | Longest prefix wins. Projects route `meteor_assets/` → engine install, everything else → project folder |
| `MPackageAssetSource(package)` | Published player | Read-only view of a `.manifest` + paks ([Player and Publishing](Player-and-Publishing)) |

The asset manager owns the active source (`IAssetManagerSubsystem::getActiveAssetSource()`, guarded by a mutex). `MAssetSources::getActive()` is a shortcut to it that headers like `asset.h` can use without including the manager (which would be an include cycle); with no asset manager registered it falls back to a directory source at the working directory. Both return a `shared_ptr`, so other threads keep the source alive. Third-party libraries are bridged onto it, so they also read from packages:
- **Assimp**: `MAssimpAssetIOSystem` (also covers companion files like `.bin`, `.mtl`)
- **miniaudio**: `SMiniAudioAssetVFS` installed on the resource manager (streaming reads on job threads)

> **Always read through the source**
>
> Anything a published game reads must go through `MAssetSources::getActive()` (or the asset manager). `FileIO`, `std::ifstream` or `ENGINE_PATH` reads only work from loose files. Shader include files and Lua engine modules are the two engine exceptions, handled as **core assets** in packages.

## Dependencies, deferred loading and reload

Some assets need other assets: a material needs its shader, a cubemap needs six textures.

- `hasDeferredLoad() == true` → `deferredAssetLoad(false)` runs after all independent assets are imported (editor) or right after the asset's own import (player, where dependencies load on demand).
- `dependsOn(path)` → when `path` is reloaded, `MAssetManager::reloadAsset` calls `deferredAssetLoad(true)` on every dependent. Editing a shader rebuilds its materials; editing a face texture rebuilds its cubemap.

## Hot reload (editor)

`MAssetWatcherThread` polls the file system on its own thread (every 1 s, with a 0.5 s debounce) and reports `Modified`, `NewFile`, `Deleted`, `NewDirectory`, `DeletedDirectory`. Every frame, `MEditorAssetManager::tickHotReload()` drains the events on the main thread:

- **Modified** → reference map rescans it, `reloadAsset(asset)` (plus dependents), thumbnail invalidated
- **NewFile** → `onFileAdded` imports it and adds it to the tree
- **Deleted** → unregister + delete the asset

## Editor-only features

`MEditorAssetManager` adds:
- **Asset tree** (`SAssetDirectoryNode`) for the asset browser
- **Create menu templates** (`MAssetTemplateRegistry`): file templates with tokens (`__ASSET_NAME__`, `__CLASS_NAME__`, `__PROJECT_NAME__`, `__DATE__`, `__<PARAM>__`) and generated templates (materials are generated from the chosen shader's properties). Built-ins: lit / unlit / unlit-colour / toon shaders, skybox, Lua script, material. Engine `templates/templates.xml` and an optional project `templates/templates.xml` can add or override templates.
- **Thumbnails**: `MThumbnailRenderer` renders meshes (direct Lambert shader) and materials (a private `MRenderPipeline` with opaque + lighting stages) at 128×128, one per frame, inside an `MAssetTransientLoadScope` so anything loaded only for the preview is unloaded again. Textures get a box-filtered 128 px thumbnail decoded straight from the image file — the texture asset itself is never loaded, so browsing a folder doesn't upload full-size textures. Assets that produce no thumbnail are remembered and not retried until they change. `MThumbnailCache` keeps them in memory and in `.engine_data/thumbnail_cache/<guid>.png`.
- **Reference map** ([above](#reference-map-editor)) and the warning for script lookups outside always-pack folders.
- Create/rename/delete files and folders, `saveDirtyAssets()`.

## Adding a new asset type

```cpp
// my_asset.h - an eager asset (loads in the constructor). For a lazy one see
// "Making an asset lazy" above.
SCRIPT_BIND_CLASS()
class MMyAsset : public MAsset {
    DEFINE_OBJECT_SUBCLASS(MMyAsset)
public:
    explicit MMyAsset(const SString& path) : MAsset(path) { valid = load(); }
    bool requestReload() override { valid = load(); return valid; }
private:
    bool load() {
        SString text;
        if (!MAssetSources::getActive()->readText(path, text)) return false;   // through the source!
        /* parse */ return true;
    }
};

// my_asset_importer.h / .cpp
class MMyAssetImporter : public MAssetImporter {
    DEFINE_OBJECT_SUBCLASS(MMyAssetImporter)
    static bool registered;
public:
    bool canImport(SString ext) override { return ext == "myext"; }
    MAsset* importAsset(SString path, const pugi::xml_document& meta) override {
        auto* a = mnew<MMyAsset>(path);
        if (!a->isValid()) { delete a; return nullptr; }
        return a;
    }
    SString getIconPath() const override { return SEngineAssetIconPaths::HIGHRES_TEX_ASSET_DEFAULT; }
};
bool MMyAssetImporter::registered = []{ addImporter(mnew<MMyAssetImporter>()); return true; }();
```

Optional: `hasDeferredLoad/deferredAssetLoad/dependsOn` for dependencies, `save()` for editing, `getMemoryFootprint()` for the eviction budget, an asset inspector section in `MAssetInspector`, a Create-menu template. A lazy importer returns the asset without checking `isValid()` (that would load it).

## Strengths and weaknesses

**Strengths**
- GUID references make renames and moves safe.
- One source abstraction lets the same importers run from folders or packages, including Assimp and miniaudio.
- Deferred loads and dependency rebuilds make hot reload of shaders and textures work properly.
- Importers self-register; adding a type touches no central list.
- Lazy loading: the editor starts by reading `.meta` files only; textures and meshes load when first used.
- Holder counts plus an idle timer and a memory budget unload what nothing uses.
- The reference map knows the whole project's dependencies without loading anything — used for reloads, deletes, publishing and the References window.

**Weaknesses**
- Only textures, meshes and animation clips are lazy; materials, shaders, fonts, cubemaps and scenes still load at import. Opening a scene resolves every `TAssetRef` field, which loads what the scene uses at that point.
- Lazy loads are synchronous on the main thread: first use of a big asset hitches. No async or CPU/GPU-split loading yet.
- Eviction trusts holders and recent use; code caching data from an asset without a handle can break.
- Raw `MAsset*` pointers are still handed out and dangle after a refresh.
- Importer order decides conflicts (first match wins). Two importers claiming one extension isn't detected.
- Meta files can drift (orphans, duplicates). Only the publisher detects these today.
- The reference map can't see references built at runtime.
