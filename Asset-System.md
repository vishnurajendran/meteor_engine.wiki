
Back to [Home](Home) · Prev: [Scene and Entities](Scene-and-Entities) · Next: [Rendering](Rendering)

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

## `MAsset`

```cpp
class MAsset : public MObject {
    SString path, assetId; bool valid;
public:
    SString getPath() const; SString getFullPath() const;   // full = disk path, editor only
    bool isValid() const; SString getAssetId() const;
    virtual bool requestReload() = 0;          // re-read from the source (hot reload)
    virtual bool save() { return false; }      // write back through the writable source
    virtual bool openAsset() { return false; } // editor "open" action
    // dependency support:
    virtual bool hasDeferredLoad() const { return false; }
    virtual void deferredAssetLoad(bool forced) {}
    virtual bool dependsOn(const SString& assetPath) const { return false; }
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

> **Mesh formats**
>
> Assimp is built with only the glTF, OBJ (reads its `.mtl`) and FBX importers. To add a format, enable its `ASSIMP_BUILD_<FMT>_IMPORTER` in `CMakeLists.txt` **and** add the extension to `MModelAssetImporter::canImport`.

**Mesh import settings** (`.meta` → `<meshImport>`): `importAs` (`Auto` / `StaticMesh` / `SkeletalMesh` / `AnimationOnly` — picks the asset class; `Auto` is detected on first import and written back), `maxBoneInfluences` and `sampleRate` for rigged/animated files (see [Animation](Animation#importing-models)), `scaleFactor` (uniform scale baked into the vertices, for assets authored in other units) and `pivot` (`EMeshPivot`: `0` file origin, `1` bounds centre, `2` bottom centre — good for props that sit on the ground). The pivot is computed from the whole model's bounds. They apply on the next reload (**Save & Reimport** in the asset inspector, which previews the resulting size live). Changing `importAs` changes the asset's C++ class, so it goes through `MAssetManager::reimportAsset` (destroy + recreate) rather than `requestReload`.

Files the asset system skips: `*.meta` sidecars and any file whose name starts with `~` (`MAssetPath::isIgnored`).

## The asset manager

`MAssetManager` (implements `IAssetManagerSubsystem`).

### Loading everything — `refresh()`

1. `cleanup()` — delete every asset.
2. `source().enumerate(...)` — for each file: `loadAsset(path)`.
3. Run `deferredAssetLoad(false)` on every asset with `hasDeferredLoad()`. Materials resolve their shader here; cubemaps build from their face textures.

### Loading one — `loadAsset(path)`

1. Normalise the path, get the extension.
2. No `.meta`? Create one with a new GUID (only if the source is writable — packages carry meta in their table).
3. Read the meta XML.
4. Ask each importer `canImport(ext)`. The first that returns a valid asset wins.
5. Store it under `assetMap[path]` and, if the meta has an id, `assetMapByAssetId[id]`.

The **editor** imports everything up front. The **player** imports lazily from a package ([Player and Publishing](Player-and-Publishing#lazy-asset-loading)): lookups that miss call the `loadOnDemand(path)` / `loadOnDemandById(id)` hooks, which the player's manager overrides.

### Lookups

```cpp
auto* am = MEngineSubsystemRegistry::getSubsystem<IAssetManagerSubsystem>();
TAssetHandle<MTextureAsset> t1 = am->getAsset<MTextureAsset>("assets/textures/brick.png");
TAssetHandle<MTextureAsset> t2 = am->getAssetById<MTextureAsset>("5f2c…");
TAssetHandle<MTextureAsset> t3 = am->getAssetFromReference<MTextureAsset>("guid:5f2c…"); // or a bare path
```

From Lua: `MAssetManager.find(path)`, `.findById(id)`, `.findByReference(ref)`, `.getAssetPaths()`.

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
| `TAssetRef<T>` | GUID **and** path | Serialised fields (`DECLARE_FIELD(mesh, TAssetRef<MStaticMeshAsset>, {})`). Resolves by GUID, falls back to path and backfills the GUID. Written to XML as `guid:<id>` |
| `TAssetHandle<T>` | GUID + a resolver function | Runtime references. `get()` resolves through the manager every call, so it never dangles across reloads. `operator bool`, `->`, implicit up/down casts between asset types |
| Raw `T*` | a pointer | Hot paths only (`internal_unsafe_getAsset`). **Dangles after `refresh()`** — never store across frames |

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

- **Modified** → `reloadAsset(asset)` (plus dependents), thumbnail evicted
- **NewFile** → `onFileAdded` imports it and adds it to the tree
- **Deleted** → unregister + delete the asset

## Editor-only features

`MEditorAssetManager` adds:
- **Asset tree** (`SAssetDirectoryNode`) for the asset browser
- **Create menu templates** (`MAssetTemplateRegistry`): file templates with tokens (`__ASSET_NAME__`, `__CLASS_NAME__`, `__PROJECT_NAME__`, `__DATE__`, `__<PARAM>__`) and generated templates (materials are generated from the chosen shader's properties). Built-ins: lit / unlit / unlit-colour / toon shaders, skybox, Lua script, material. Engine `templates/templates.xml` and an optional project `templates/templates.xml` can add or override templates.
- **Thumbnails**: `MThumbnailRenderer` renders meshes (direct Lambert shader) and materials (a private `MRenderPipeline` with opaque + lighting stages) at 128×128, one per frame. `MThumbnailCache` keeps them in memory and in `.engine_data/thumbnail_cache/<guid>.png`.
- Create/rename/delete files and folders, `saveDirtyAssets()`.

## Adding a new asset type

```cpp
// my_asset.h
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

Optional: `hasDeferredLoad/deferredAssetLoad/dependsOn` for dependencies, `save()` for editing, an asset inspector section in `MAssetInspector`, a Create-menu template.

## Strengths and weaknesses

**Strengths**
- GUID references make renames and moves safe.
- One source abstraction lets the same importers run from folders or packages, including Assimp and miniaudio.
- Deferred loads and dependency rebuilds make hot reload of shaders and textures work properly.
- Importers self-register; adding a type touches no central list.

**Weaknesses**
- The editor imports every asset at startup. Large projects load slowly and keep everything resident.
- No unloading or reference counting: assets live until `refresh()` / `cleanup()`.
- Raw `MAsset*` pointers are still handed out and dangle after a refresh.
- Importer order decides conflicts (first match wins). Two importers claiming one extension isn't detected.
- Meta files can drift (orphans, duplicates). Only the publisher detects these today.
