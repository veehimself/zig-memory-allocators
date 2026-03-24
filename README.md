# Zig Memory Allocators — 20-Hour Mastery Plan

A focused, Pareto-optimised study plan for learning Zig's memory allocator model. Built as a single-file interactive HTML page, deployable via GitHub Pages.

🔗 **[View the plan →](https://veehimself.github.io/zig-memory-allocators/)**

---

## What's inside

10 sessions × 2 hours each, structured into 4 phases:

| Phase             | Sessions | Focus                                              |
| ----------------- | -------- | -------------------------------------------------- |
| Foundation        | S1 – S2  | Allocator interface, ownership, `defer`/`errdefer` |
| Core Allocators   | S3 – S5  | GPA, Arena, FixedBuffer, StackFallback             |
| Advanced Patterns | S6 – S8  | Passing allocators, custom allocators, MemoryPool  |
| Mastery           | S9 – S10 | Testing, OOM injection, production patterns        |

Each session includes:

- Learning objectives
- Annotated code example
- 4 practice tasks
- 15-minute active recall review

---

## The 20% that drives 80% of results

- `std.mem.Allocator` — the vtable interface everything plugs into
- `GeneralPurposeAllocator` — your default debug allocator
- `ArenaAllocator` — scoped bulk-free for requests / frames
- `FixedBufferAllocator` — zero-heap, stack-based allocation
- `MemoryPool(T)` — typed free-list for same-typed objects
- Propagating allocators through structs and function boundaries
- `std.testing.allocator` + OOM injection for correctness testing

---

## Deploy to GitHub Pages

1. Clone or fork this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Save — your plan will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

> Make sure `index.html` is the filename (rename from `zig-allocators-plan.html` if needed).

---

## Zig version

Written for **Zig 0.14.0**. All doc links point to the 0.14.0 standard library reference.

---

## References

- [Zig Language Reference](https://ziglang.org/documentation/0.14.0/)
- [std.mem.Allocator](https://ziglang.org/documentation/0.14.0/std/#std.mem.Allocator)
- [std.heap — all allocators](https://ziglang.org/documentation/0.14.0/std/#std.heap)
- [zig.guide — Allocators](https://zig.guide/standard-library/allocators)
- [lib/std/heap.zig source](https://github.com/ziglang/zig/blob/0.14.0/lib/std/heap.zig)
