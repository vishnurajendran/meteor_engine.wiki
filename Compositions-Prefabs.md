
Back to [Home](Home) · Prev: [Scripting](Scripting) · Next: [Input](Input)

Code: `src/core/engine/composition/` — `MCompositionAsset`, `MCompositionUtility`

## What it is

A **composition** (`.comp`) is a saved entity subtree that can be placed in scenes many times: Meteor's prefab. The file is exactly what `serialiseEntity()` writes, wrapped in a root:

```xml
<composition formatVersion="1">
  <entity type="MStaticMeshEntity" name="House" enabled="true">
    …fields…
    <children> … </children>
  </entity>
</composition>
```

When written, nested composition links are stripped (a `.comp` never references another `.comp` — nested instances are flattened) and the root is moved to the origin.

## The model

- An **instance** is any entity whose `compAssetReference` field is set. It is the *instance root*, and its whole subtree comes from the asset.
- The `.comp` is the source of truth, except for the root's **name, enabled flag and transform**, which belong to the instance.
- There are **no per-property overrides**. Editing inside an instance marks it *Modified* until you **Save** (push to the asset) or **Reset** (pull from the asset).
- **Unlink** clears the reference; the entities stay as normal entities.

## Change tracking

Each instance root stores two hashes (FNV-1a 64 of the subtree with per-instance data removed):

| Hash | Meaning when it differs |
|---|---|
| `compSourceHash` — asset content hash it was built from | The asset changed → **Out of date** |
| `compStateHash` — its own hash right after build/save | It was edited in the scene → **Modified** |

States (`ECompositionInstanceState`): `NotLinked`, `MissingAsset`, `Synced`, `Modified`, `OutOfDate`.

- **Clean instances follow the asset automatically**: when the asset is saved or hot-reloaded (`refreshInstances`) and when a scene loads (`tryBuildFromAsset`, called by `MSpatialEntity::deserialiseEntity`).
- **Modified instances are never overwritten** — no lost work.

## API (`MCompositionUtility`)

| Call | Does |
|---|---|
| `writeNewAsset(entity, path)` | Save a subtree as a new `.comp` |
| `link(entity, asset)` / `unlink(root)` | Make / break an instance |
| `instantiate(asset)` | New instance at the scene root |
| `saveInstance(root)` | Write the instance to its asset, then rebuild every other clean instance |
| `resetInstance(root)` | Rebuild from the asset. Returns a **new** root entity (the old subtree is destroyed) |
| `getState(root)` | Serialises the subtree to compare hashes — O(subtree); fine for the selected entity, not per frame |
| `onInstanceReplaced` | Delegate (old root, new root) — the editor uses it to move the selection |

## In the editor
- **Create:** drag an entity from the hierarchy into a folder in the asset browser. A `.comp` named after the entity is written there, and the entity becomes its first instance.
- **Place:** drag a `.comp` from the asset browser into the scene view or hierarchy.
- **Manage:** the inspector shows the instance state (Synced / Modified / Out of date / Missing) with **Save**, **Reset** and **Unlink** buttons. Instance entities are tinted blue in the hierarchy.

## Strengths and weaknesses

**Strengths:** simple, predictable mental model; automatic propagation for clean instances; never destroys edits; reuses scene serialisation, so every entity type works.

**Weaknesses:** no per-property overrides (any tweak makes an instance "Modified"); nested prefabs are flattened, not linked; not available from scripts; `getState` is expensive for large subtrees.
