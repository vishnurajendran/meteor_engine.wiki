
Back to [Home](Home) · Prev: [Architecture Overview](Architecture-Overview) · Next: [Subsystems and Domains](Subsystems-and-Domains)

Everything in this note lives in `src/core/object/` and `src/core/utils/`. These are the building blocks every other module uses.

## Object model (MObject)

`src/core/object/object.h`

Almost every engine class derives from `MObject`:

```cpp
class MObject {
    DEFINE_OBJECT_CLASS(MObject)          // introduces virtual typeInfo()
public:
    SString getGUID() const;              // random GUID assigned in the constructor
    SString getName() const; void setName(const SString&);
    virtual SString toString() const;
    virtual bool equals(const MObject*) const;   // GUID compare
    void markDirty(); void clearDirty(); bool isDirty() const;   // editor "unsaved" flag
    static void operator delete(void* ptr);       // returns pool memory to its pool, else the heap
};
```

- The **GUID** here is a *runtime instance id*, generated fresh for every object. It is **not** the asset GUID from `.meta` files ([Asset System](Asset-System#guids-and-meta-files)).
- `markDirty()` drives the `*` "unsaved" indicators in the editor.
- **Create MObjects with `mnew<T>(args...)`** (`core/memory/mnew.h`), not `new`. They live in the memory subsystem's per-type pools; `delete` still works. See [Memory Management](Memory-Management).

### Type info (MTypeInfo)

`src/core/object/type_info.h`, `object_class_macros.h`

```cpp
struct MTypeInfo { const char* name; uint64_t hash; };   // hash = FNV-1a of the name, computed at compile time
```

Every class gets `static constexpr MTypeInfo staticTypeInfo()` and a virtual `typeInfo()` through a macro:

| Macro | Use on |
|---|---|
| `DEFINE_OBJECT_CLASS(Name)` | `MObject` only (introduces the virtual) — and, oddly, `MAsset` and `MEditorSettings` |
| `DEFINE_OBJECT_SUBCLASS(Name)` | Any other `MObject` subclass (non-entity) |
| `DEFINE_SPATIAL_CLASS(Name)` + `IMPLEMENT_SPATIAL_CLASS(Name)` | Concrete entities — also registers a factory ([Scene and Entities](Scene-and-Entities)) |
| `DEFINE_ABSTRACT_SPATIAL_CLASS(Name)` | Abstract entity bases (`MLightEntity`, `MCollisionBodyEntity`) |

Uses: comparing types is one integer compare; the name is used as the `type` attribute in scene files; `MEntityTypeRegistry` creates entities from it; editor windows use it as their ImGui ID and layout key ([Editor (Meteorite)](Editor-Meteorite#windows)).

Every class macro also includes `MNEW_FRIEND`, which lets `mnew<T>` reach private constructors.

> **Macros end in `private:`**
>
> Every class macro leaves the access level at `private:`. Put `public:` after it if needed. That's why most classes start with the macro and then `public:`.

### Lifetime (MObjectPtr and the GC)

`src/core/object/objectpointer.h`, `gc.h`

`MObjectPtr<T>` is an **intrusive-style ref-counted pointer** whose counts live in a global map in `MGarbageCollector`. When the count reaches zero, the object is deleted.

- It is used for: entities held by `MScene::allAliveEntities`, the application object in `main()`, the editor/player window.
- Most other objects (assets, subsystems, materials, shaders) are **raw pointers** with explicit ownership.
- Where the memory comes from is separate from who owns it: `mnew` decides the former ([Memory Management](Memory-Management)), `MObjectPtr`/`delete` the latter.

> **Mixed ownership**
>
> Do not wrap an object in `MObjectPtr` and also `delete` it yourself. The global ref map isn't thread-safe, and is not a real garbage collector — there is no cycle detection.

## Strings (SString)

`src/core/utils/sstring.h`

A wrapper around `std::string` used everywhere in the engine's API. **Use `SString` instead of `std::string` in engine code.** `std::string` only appears at the edge of third-party APIs (sol2, `std::filesystem`, pugixml, streams), converted straight away with `.str()` or `SString(...)`.

- Implicit from `const char*` / `std::string`; `.str()` and `.c_str()` to get back out. `STR(x)` is shorthand for `SString(x)`.
- **Formatting** with positional placeholders and specifiers:
  ```cpp
  SString::format("{0} took {1:f2} ms", name, ms);   // f2, x, X, e3, 04, +
  ```
- `SString(ptr, len)` builds from raw bytes (e.g. a file loaded into a `std::vector<uint8_t>`). Find functions return `SString::npos` when nothing matches.
- Helpers: `fromInt/fromFloat/...`, `tryParseInt/Float/Double`, `startsWith/endsWith`, `toLower`, `replace`, `find`, comparison operators (usable as `std::map` key), `std::hash<SString>`.
- `sstring_sol_traits.h` makes `SString` a plain Lua string in bindings.

## Events (TMulticastDelegate)

`src/core/utils/delegate.h` — **the** way to do events in Meteor.

```cpp
TMulticastDelegate<const SCollisionData&> onCollisionStart;         // owner declares
SCallbackDelegateHandle h = body->onCollisionStart.add([](auto& d){ ... });
h.invalidate();                                                      // unsubscribe
onCollisionStart.broadcast(data);                                    // owner fires
```

Guarantees: listeners run in subscription order; handles never dangle (weak reference to the delegate); listeners may add/remove listeners during a broadcast; add/remove/broadcast are thread-safe (listeners run on the broadcasting thread). Use `SScopedCallbackDelegateHandle` as a member to unsubscribe automatically on destruction.

Used for: `MLogger::onLog`, `MSceneManager::onSceneLoaded`, `MWindow::onResized`, `MEditorApplication::onSimulationStateChanged`, collision events, `MCompositionUtility::onInstanceReplaced`.

> **Delegates are for events only**
>
> Factories, predicates, visitors and draw callbacks stay `std::function`.

## Logging (MLogger)

`src/core/utils/logger.h`

```cpp
MLOG("message");  MWARN("message");  MERROR("message");  MVERBOSE("message");
```

The macros capture file/line/function. `MLogger` is a thin front: once the **logging subsystem** (`MLoggingSubsystem`, `src/core/engine/logging/`) is running it writes every message to the console (spdlog), to a per-run log file in `<project>/logs/` and to `MLogger::onLog()` subscribers (the editor console). Messages logged before the subsystem exists are kept and written to the top of the file; after it is gone they only reach the console ([Debugging Tools](Debugging-Tools#log-files)). Errors also capture a stack trace. **Subscribers are called on whichever thread logged and are not thread-safe** — don't log from worker threads ([Architecture Overview](Architecture-Overview#threading-model)).

## Paths

`src/core/utils/meteor_paths.h`

| Function | Root |
|---|---|
| `ENGINE_PATH("meteor_assets/x.png")` | Folder of the running executable |
| `PROJECT_PATH(".engine_data/settings")` | Project root (also the working directory) |
| `SMeteorPaths::isEngineProject()` | True when both are the same folder |
| `SMeteorPaths::projectFile()` | Absolute `.mtproj` path, or empty |

Asset paths are a different thing: forward-slash paths relative to the asset source root, like `assets/scenes/main.scml` or `meteor_assets/engine_assets/...` ([Asset System](Asset-System#concepts)).

## File helpers (FileIO)

`src/core/utils/fileio.h` — static helpers: `readFile`, `writeFile`, `hasFile`, `getFileExtension` (no dot), `getFileName`, `getParentDirectory`, `changeExtension`, `joinPath`, `normalizePath`, `copyFile`, `deleteFile`, `createDirectory`.

> **Prefer the asset source for assets**
>
> `FileIO` reads the disk directly. Anything a published game must read has to go through `MAssetSources::getActive()`, or it will not be found inside a package.

## Math

`src/core/utils/glmhelper.h` aliases glm: `SVector2/3/4`, `SMatrix2/3/4`, `SQuaternion`. Helpers convert between quaternions and Euler angles. Also:

- `AABB` (`aabb.h`) — min/max box, `inside`, `intersect`, `getCentre`
- `SFrustum` (`frustum.h`) — 6 planes from a view-projection matrix; conservative AABB test used for culling
- `SColor` (`color.h`) — RGBA floats
- `serialisation_utils.h` — `"(x,y,z)"` string ⇄ vector parsing (used by shader/material properties)
- `MColorSpace` (`graphics/core/color_space.h`) — exact sRGB ⇄ linear conversions ([Rendering](Rendering#colour-space))
- `MParallel::forEach` (`parallel_for.h`) — split a loop over a span across the job system ([Job System](Job-System))

## Curves and gradients

`src/core/utils/curve.h` — values that change over a normalised time `t` in 0..1 (e.g. a particle's age).

| Type | Key | `evaluate(t)` returns |
|---|---|---|
| `SCurve` | `SCurveKey { time, value }` | `float` |
| `SGradient` | `SGradientKey { time, color }` (`SVector4` RGBA, authored sRGB) | `SVector4` |

- Keys are kept **sorted by time** (`sortKeys()` after editing times; `addKey` inserts in place and returns the index; `removeKey(i)`).
- Between two keys the value is **linearly interpolated**: `a + (b − a) · (t − tₐ) / (t_b − tₐ)`. Before the first / after the last key the end value is held. No keys: curve → 0, gradient → white.
- Two keys at the same time make an instant jump (stable sort keeps their order).
- Factories: `SCurve::constant(v)`, `SCurve::linear(from, to)`, `SGradient::constant(c)`, `SGradient::linear(a, b)`. `SCurve::getValueRange(min, max)` frames graphs.
- Gradients interpolate in the authored (sRGB) space, matching the editor's preview bar.
- **Cost:** `evaluate` scans keys from the start, O(keys) — a few compares for typical 2–5 key curves. Bake into a lookup table if many keys × many evaluations ever shows up in profiling.

Both are `DECLARE_FIELD` types: `Field<SCurve>` / `Field<SGradient>` specialisations **in the same header** write

```xml
<sizeCurve><key t="0" v="1"/><key t="1" v="0"/></sizeCurve>
<colorGradient><key t="0" r="1" g="1" b="1" a="1"/>…</colorGradient>
```

The editor widgets are `MCurveGradientControls::curveField / gradientField` ([Editor (Meteorite)](Editor-Meteorite#inspector-drawers)).

## Serialisation (SerializedClassBase and fields)

From the author's own library [serialized_class](https://github.com/vishnurajendran/serialized_class) (fetched by CMake), extended by `field_engine_types.h` and `field_asset_ref_types.h`.

```cpp
class MCameraEntity : public MSpatialEntity {            // MSpatialEntity : SerializedClassBase
    DEFINE_SPATIAL_CLASS(MCameraEntity)
    DECLARE_FIELD(fov, float, 60.0f)                     // public Field<float> fov
    DECLARE_LIST_FIELD(tags, SString, {})                // public ListField<SString>
};
```

- `DECLARE_FIELD(name, type, default)` declares a **public** `Field<type>` that registers itself in the object's `fields` list, in declaration order.
- `serialiseToNode(node)` writes every field as a child element named after the field; `deserialiseFromNode(node)` reads them back (missing elements keep their defaults). Then `onSerialise` / `onDeserialise` hooks run for anything custom.
- `field.get()`, `field.set(v)` (fires an optional `setOnChangeCallback`), or `field = v` (does **not** fire the callback).
- Supported types: `int`, `float`, `double`, `bool`, `std::string`, enums (as int), plus engine types `SVector3`, `SQuaternion`, `SString`, `SCurve`, `SGradient`, and `TAssetRef<T>` (serialised as `"guid:<id>"` or a path).
- Any `SerializedClassBase` can be nested by hand: post-process effect settings and particle modules are serialised into child nodes of their entity (`serialiseToNode` / `deserialiseFromNode` in the entity's `onSerialise` / `onDeserialise`). Their `fields` vector points at their own members, so such objects must never be copied.

This one mechanism drives **scene files, settings files, material assets and the default inspector**. Add a `DECLARE_FIELD` and it is saved, loaded and editable for free.

## GUIDs

`SGuid::newGUID()` returns a random string id. Used for `MObject` instance ids, asset ids in `.meta` files, project ids and publish build ids.

## Strengths and weaknesses

**Strengths:** a tiny, consistent vocabulary; compile-time type hashes; one serialisation system for everything; thread-safe, dangle-free delegates.

**Weaknesses:** `MObject` adds a GUID string to *every* object (costly for many small objects). `MObjectPtr`'s global map is a hidden global and isn't thread-safe. `DECLARE_FIELD` makes members public, so encapsulation relies on discipline. `FileIO` exists alongside the asset source, which makes it easy to write code that breaks in packaged builds.
