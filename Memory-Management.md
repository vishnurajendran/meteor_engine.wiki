
Back to [Home](Home) · Related: [Core Foundations](Core-Foundations), [Subsystems and Domains](Subsystems-and-Domains) · Next: [Particles](Particles)

Code: `src/core/memory/`. Every `MObject` created with `mnew<T>()` lives in a pooled allocator owned by the memory subsystem, so the engine can see where its objects are and how much each type uses.

## Using it

```cpp
#include "core/memory/mnew.h"

auto* light = mnew<MSpotLight>();               // instead of new MSpotLight()
auto* asset = mnew<MTextureAsset>(path);        // constructor arguments are forwarded
delete light;                                   // still correct (MObject::operator delete)
mdelete(asset);                                 // same thing; reads as the pair of mnew
```

- **MObjects only.** `mnew<T>` has a `static_assert` that `T` derives from `MObject`. Everything else (plain structs like `SLightBVHNode`, `SAssetDirectoryNode`, render buffers, third-party objects) still uses `new`/`delete`.
- **`delete` keeps working.** `MObject::operator delete` asks the allocator whether it owns the pointer; pool memory goes back to its pool, anything else goes to the global heap. Mixing `mnew` objects and `new` objects in the same code is safe.
- **Private constructors.** Every `DEFINE_*_CLASS` macro includes `MNEW_FRIEND` (`mnew_friend.h`), so `mnew<T>` can call a private/protected constructor the same way the class's own factory could. Side effect: any code can `mnew` such a class.
- **Before and after the subsystem.** Objects created before the memory subsystem starts (static initialisers, the application object) or after it shuts down come from the global heap. `MMemory::getHeapFallbackCount()` counts the former.

> **Don't free pool memory any other way**
>
> No `free()`, no `::operator delete(ptr)` on an `mnew` object. Use `delete`/`mdelete` (or an `MObjectPtr`, which calls `delete`).

## The layers

```
mnew<T>(args)                         delete obj
   │                                     │  virtual destructor, then MObject::operator delete
   ▼                                     ▼
MMemory hooks (mnew.cpp) ──────────▶ MMemory::releaseObject
   │ active subsystem?                   │ routing allocator owns ptr?  else ::operator delete
   ▼                                     ▼
IMemoryManagementSubsystem ──▶ IAllocator (MPoolAllocator, one mutex)
                                   │ typeid(T) → MTypePool        too big for a page → heap, still counted
                                   ▼
                               MTypePool (one per class): 8 KB pages cut into sizeof(T) slots
                                   ▼
                               MPageAllocator: 16 MB regions → 8 KB pages, never moved
```

| Layer | File | Job |
|---|---|---|
| `mnew<T>` / `mdelete` | `mnew.h` | Allocate + construct; MObject-only check; releases memory if the constructor throws |
| `MMemory` hooks | `mnew.cpp` | Two global pointers set by the subsystem: the **active subsystem** (where `mnew` allocates) and the **routing allocator** (where deletes go; can outlive the subsystem) |
| `IMemoryManagementSubsystem` | `memory_subsystem_interface.h` | Engine-facing API: `allocate`, `deallocate` (`delete` is a keyword), `getStats`, external reporters |
| `MMemoryManagementSubsystem` | `memory_management_subsystem.*` | Owns the allocator, publishes it to the hooks, registers the C++ heap reporter, logs usage at shutdown |
| `IAllocator` | `allocator_interface.h` | Swappable allocator interface (`allocate`, `deallocate`, `owns`, `getStats`) |
| `MPoolAllocator` | `pool_allocator.*` | One pool per C++ type (keyed by `std::type_index`); oversize types on the heap but tracked; one mutex |
| `MTypePool` | `type_pool.*` | Fixed-size slots in pages, free list, partial-page list, per-type counters |
| `MPageAllocator` | `page_allocator.*` | Requests 16 MB regions, hands out 8 KB pages, grows by adding regions |

Swapping the allocator means writing another `IAllocator` and changing one line in `MMemoryManagementSubsystem::init()`. Nothing else depends on the concrete type.

### Pages and slots

```
page (8 KB, 8 KB-aligned)
[SPageHeader][slot][slot][slot]...[slot][unused tail]
  pool*, liveCount, bumpIndex, capacity, freeList, partial-list links
```

- **Allocate:** pop the page's free list (slots freed earlier), else take slot `bumpIndex++`. O(1).
- **Free:** write the old free-list head into the slot's first bytes, make the slot the head. O(1), no extra memory.
- **Finding the pool on delete:** pages are aligned to their size, so `ptr & ~(PAGE_SIZE - 1)` is the page header, which names the owning pool. Deleting through a base pointer works with no lookup table.
- **Alignment:** slot size is `sizeof(T)` rounded up to `alignof(T)`, and the first slot is aligned, so every slot is aligned.
- **Empty pages** go back to the page allocator (any type can reuse them), except a pool's last page with room, which it keeps so alternating new/delete doesn't swap pages.
- **Oversize types** (one object doesn't fit in a page, about 8 KB) are allocated with aligned `::operator new` and tracked per type; they show as "(heap)".
- **Debug builds** fill freed slots with `0xDD`, so use-after-free reads obvious garbage.

`PAGE_SIZE` (8 KB) and `REGION_SIZE` (16 MB) are constants in `page_allocator.h`. `PAGE_SIZE` must stay a power of two (the mask trick). Every type with a live object holds at least one page, so a small page keeps rarely used types cheap.

### Addresses never move

Regions are never reallocated; the pool grows by adding regions. Raw `T*` pointers to pooled objects (scene trees, Jolt user data, Lua, `this` in member functions) stay valid for the object's whole life. The flip side: memory is never compacted, and regions are only released at shutdown.

## Startup and shutdown

- `MEngineSubsystemRegistry::init()` registers `IMemoryManagementSubsystem` **first**, so it is cleaned up **last** (cleanup runs newest-first).
- On cleanup, if objects are still alive (owned by statics or by the application object, which `main()` destroys after the registry), the subsystem logs each type as a warning and **keeps the pool installed** so their later deletes still land in it. The process exit reclaims the memory. With nothing alive, the pool is freed.

## What is tracked

| Row (editor Memory window) | Source | Counts |
|---|---|---|
| Object pool | `MPoolAllocator` | Live MObjects created with `mnew`; bytes = pages in use × page size |
| C++ heap (operator new) | `heap_tracker.cpp` | Everything through the global `operator new`: containers, strings, `std::function`, plain `new`, statically linked libraries |
| Jolt Physics | `MJoltMemoryTracker` | Every Jolt allocation (live, peak, blocks), including its temp allocator |
| *Per type* | type pools | Live count and live bytes for each MObject class with live objects |

### The C++ heap tracker
`src/core/memory/heap_tracker.cpp` **replaces the global `operator new`/`delete`** (every form: array, nothrow, sized, aligned) for the whole executable. It still calls `malloc`/`free` (or `_aligned_malloc`/`_aligned_free`) and reads block sizes from the C runtime (`_msize`, `malloc_usable_size`) instead of adding a header, so a block allocated in one module and freed in another (assimp's DLL deleting an engine object) is still freed correctly; the count just drifts slightly low.

> **One definition only**
>
> No other translation unit may define a global `operator new`/`delete`.

Not counted anywhere: GPU driver memory (textures, buffers, shaders), code that calls `malloc` directly (Lua, stb_image, miniaudio, assimp's DLL), thread stacks and heap overhead. That's why the Memory window doesn't add up to Task Manager. Asset data is the biggest share of what isn't counted: textures and meshes now load on first use and are unloaded again when nothing has used them for a while — that is the asset system's job, not the allocator's ([Asset System: reference counting and eviction](Asset-System#reference-counting-and-eviction)).

### Jolt
`MJoltPhysicsEngine::init()` calls `MJoltMemoryTracker::install()` instead of `JPH::RegisterDefaultAllocator()`. The hooks forward to the platform heap with a small size header and count bytes atomically. They are installed once per process and never removed, so every Jolt block is freed by the code that allocated it. The engine registers `"Jolt Physics"` as an external reporter and unregisters it in `cleanup()`.

### Adding a reporter for another library
```cpp
memory->registerExternalReporter("Lua", [] {
    SExternalMemoryUsage u; u.liveBytes = ...; u.liveAllocations = ...; return u;
});
```
The callback runs on whichever thread asks for stats, so it must be thread safe. Lua (`lua_newstate` allocator) and miniaudio (allocation callbacks) are the obvious next candidates.

### Process total (not shown)
`process_memory.h/.cpp` (`MProcessMemory::query()`) reads the OS figure (Windows private working set = Task Manager's Memory column). It is currently unused: the Memory window was trimmed to engine-tracked rows only.

## Stats API

`getStats()` returns an `SMemoryStats` snapshot copied under the lock: page size, regions, reserved bytes, pages in use / free, live objects and bytes, and one `SMemoryPoolStats` per type (name, slot size, slots per page, live, peak, total allocations, pages, oversize flag). `getExternalUsage()` returns one `SExternalMemoryUsage` per reporter.

## Strengths and weaknesses

**Strengths**
- One place to see every engine object by type, plus the heap and Jolt.
- O(1) allocate/free with no fragmentation inside a type; stable addresses, so no code had to change how it holds pointers.
- `delete` keeps working, and objects from before/after the subsystem are handled transparently.
- The allocator is behind an interface and can be replaced in one line.

**Weaknesses**
- One mutex for every allocation and free.
- Regions only grow; memory is not returned to the OS until shutdown.
- No handles: a raw pointer can't tell you its object was deleted. Generational handles (pointer + slot generation) were designed but not built.
- Lifetimes are still the old mix of `delete` and `MObjectPtr`/`MGarbageCollector`.
- Each type with a live object holds at least one 8 KB page.
- The heap count drifts when blocks cross module boundaries; GPU, Lua and miniaudio memory are invisible.
