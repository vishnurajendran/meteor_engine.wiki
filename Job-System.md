
Back to [Home](Home) · Prev: [Particles](Particles) · Next: [Animation](Animation)

Code: `src/core/engine/jobs/job_system.*`, `src/core/utils/parallel_for.h`

A small **fork-join thread pool** for splitting one big loop across CPU cores. Users: particle modules ([Particles](Particles)), animation pose evaluation and the CPU skinning backend ([Animation](Animation#the-animation-frame)).

## Why

The frame runs on one thread ([Architecture Overview](Architecture-Overview#threading-model)). A loop over 10,000 independent items (particles) uses one core while the rest idle. Creating threads per frame costs more than it saves, so the pool creates its workers **once** and keeps them asleep until there is work.

## `MJobSystem`

A subsystem (`MObject` + `IEngineSubSystem`), registered by both applications right after input, so it is cleaned up — threads joined — after everything that might use it:

```cpp
MEngineSubsystemRegistry::registerSubsystem<MJobSystem>();
```

- `init()` starts `hardware_concurrency() − 1` workers; the thread that calls `parallelFor` is the last "worker". Workers sleep on a condition variable when idle (no CPU use).
- `cleanup()` stops and joins them; safe to call twice.

### `parallelFor(count, fn)`

Runs `fn(0) … fn(count − 1)` on the workers **and the calling thread**, and returns when all are done.

```cpp
auto* jobs = MEngineSubsystemRegistry::getSubsystem<MJobSystem>();
jobs->parallelFor(chunkCount, [&](uint32_t chunk) { /* process one chunk */ });
```

1. An `SBatch` is created **on the caller's stack**: function, count, `next` (next unclaimed index), `remaining` (unfinished).
2. It goes on the queue; the workers are woken.
3. Every thread loops: lock → `index = next++` → unlock → `fn(index)` → lock → `remaining--`.
4. The caller waits until `remaining == 0`. It must: the batch lives on its stack and workers touch it when they finish.

Details:
- `fn` is called through a function pointer + `void*` (type-erased template), not `std::function` — no heap allocation per call.
- `count == 1` or no workers → a plain loop, no queue.
- All batch state is guarded by **one mutex**, held only for the counter updates, never while `fn` runs. Claiming an index costs a lock, so tasks should be **chunks** (hundreds of items), never single items.

### Nested calls can't deadlock

A task may call `parallelFor` itself (e.g. parallel modules inside parallel emitters). The thread that starts a batch keeps claiming **its own batch's** indices until none are left, so an inner batch always finishes even if every worker is busy — it only ever waits for tasks other threads have already started, and those run to completion. (It never helps with *other* batches, so it can't get stuck in someone else's long task.)

## `MParallel::forEach`

The wrapper most code should use (`core/utils/parallel_for.h`):

```cpp
MParallel::forEach(particles, [dt](SParticleData& p) {
    p.position += p.velocity * dt;          // only touch YOUR item
}, /*chunkSize*/ 512, /*threshold*/ 2048);  // defaults
```

- Splits a `std::span` into chunks of `chunkSize` and runs one task per chunk.
- **Serial** (plain loop on this thread) when the span is smaller than `threshold`, when the job system isn't registered (tools, tests) or when there are no workers — waking threads and waiting costs a few microseconds, more than small loops take.
- `fn` is a template parameter, so it is inlined into the chunk loop: no per-item virtual call.
- Defaults: `DEFAULT_CHUNK_SIZE = 512`, `DEFAULT_THRESHOLD = 2048`. Compute-heavy work should lower both (noise uses 256 / 512).

## Rules for tasks

Code inside a task runs **on several threads at once**:
- Write only the item you were given; read only data nobody is changing (fields, `dt`, contexts).
- No Lua, scene, entities, asset manager, OpenGL, logging (`MLogger` subscribers aren't thread-safe), `mnew`/`MObjectPtr` (the GC ref map isn't thread-safe).
- Don't throw: an exception escaping a task on a worker ends the program.

## Costs and limits

- One `parallelFor` = one wake-up + one wait. A loop of five modules is five of them per emitter per frame.
- One mutex for claiming and completing — fine for tens of chunks, a bottleneck for thousands of tiny tasks. The textbook next step is lock-free per-thread queues with work stealing.
- Workers aren't coordinated with Jolt's own job threads; they could compete for cores if physics ever overlapped the scene update.
- Only data-parallel loops for now: no task graph, dependencies, priorities or async "fire and forget" jobs.
