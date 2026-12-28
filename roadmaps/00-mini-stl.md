# Track STL — Mini-STL From Scratch (24 weeks + 12-week advanced extension)

> Directory: `libs/` · Back to [master roadmap](../ROADMAP.md)

This project is a guided journey through implementing core C++ standard-library ideas from scratch. The goal is not to replace the standard library, but to understand its data structures, ownership models, generic programming techniques, correctness guarantees, and performance tradeoffs by building small, focused versions.

Use each week's section as a checklist. For every component, also work through the reusable implementation checklist at the end of this guide.

**Levels:** Core (weeks 1–16) → Advanced (weeks 17–24) → Expert (weeks 25–36, advanced extension). Each week's **Stretch** items push a Core week toward Advanced; do them when the base checklist is green, not before.

**Prerequisites:** INF-1 and INF-2 (CMake presets, GoogleTest/Catch2, Google Benchmark, sanitizer presets).

## Target metrics

These apply to the finished library (week 24) and are re-checked in week 36.

| Area | Target |
|------|--------|
| Correctness | 100% of unit tests green under ASan + UBSan; TSan clean for week 23 and weeks 32–33 |
| Coverage | ≥ 90% line coverage, ≥ 80% branch coverage per container |
| Exception safety | Every member function documented as nothrow / strong / basic; verified by fault-injection tests (`ThrowOnCopy`, throwing allocator) |
| `vector::push_back` | Within ±10% of `std::vector` (libstdc++/MSVC STL) for trivially-copyable `T` |
| Hash map lookup | Successful lookup ≥ 1.5× faster than `std::unordered_map` at load factor 0.8 for `uint64_t` keys |
| `function` call | SBO path ≤ 1.2× the cost of a direct indirect call; zero heap allocations for callables ≤ buffer size |
| Arena allocator | ≥ 5× faster than `new`/`delete` for 10⁶ small allocations |
| Compile time | Full library + tests build in < 60 s on a clean Release build (ccache off) |
| Allocations | Allocation counter test proves the expected number of allocations for every growth/rehash scenario |

## Week 1 — Raw memory and object lifetime

**Detailed guide:** [Week 1 — Raw Memory & Object Lifetime](../guides/week-01-raw-memory-and-object-lifetime.md)

*Level: Core*

- [ ] Learn allocation vs. construction
- [ ] Practice placement construction
- [ ] Practice `std::construct_at` / `std::destroy_at`
- [ ] Build `Tracked`, `MoveOnly`, and `ThrowOnCopy` test types
- [ ] Understand the Rule of Five
- [ ] Test with sanitizers

**Stretch:** implicit-lifetime types and `std::start_lifetime_as` (C++23); `std::launder` and when it is actually required; a global allocation counter (`operator new` replacement) reused by every later week; `CountingAllocator<T>` that records bytes and calls.
**Read:** Stroustrup, *A Tour of C++* (resource management chapter); Meyers, *Effective Modern C++* (items 17, 21); cppreference "Object lifetime".

## Week 2 — `vector<T>`: storage

**Detailed guide:** [Week 2 — `vector<T>`: Storage](../guides/week-02-vector-storage.md)

*Level: Core*

- [ ] Implement raw storage management
- [ ] Implement size / capacity
- [ ] Implement constructors / destructor
- [ ] Implement copy constructor
- [ ] Implement move constructor
- [ ] Implement copy assignment
- [ ] Implement move assignment
- [ ] Implement `reserve`
- [ ] Implement `emplace_back`
- [ ] Understand vector growth strategy

**Stretch:** compare growth factors 1.5 vs 2 (memory reuse argument); `std::move_if_noexcept` during reallocation; `memcpy` fast path for trivially-copyable types guarded by `std::is_trivially_copyable_v`; `emplace_back` of an element that aliases the vector (`v.emplace_back(v[0])`).
**Read:** Sutter, *Exceptional C++* (exception-safe containers); Josuttis, *The C++ Standard Library* (vector chapter).

## Week 3 — `vector<T>`: complete version

**Detailed guide:** [Week 3 — `vector<T>`: Complete Version](../guides/week-03-vector-complete.md)

*Level: Core*

- [ ] Implement `begin` / `end`
- [ ] Implement `const_iterator`
- [ ] Implement `operator[]`
- [ ] Implement `front` / `back`
- [ ] Implement `push_back`
- [ ] Implement `pop_back`
- [ ] Implement `insert`
- [ ] Implement `erase`
- [ ] Implement `clear`
- [ ] Implement `swap`
- [ ] Study iterator invalidation
- [ ] Study exception safety during reallocation
- [ ] Benchmark against `std::vector`

**Stretch:** debug-mode checked iterators (generation counter detects use-after-invalidation); range `insert(pos, first, last)` with forward vs input iterator dispatch; `shrink_to_fit`; `assign`; comparison operators via `<=>`.
**Read:** Chandler Carruth, "Efficiency with Algorithms, Performance with Data Structures" (CppCon 2014).

## Week 4 — `unique_ptr<T>` and RAII

**Detailed guide:** [Week 4 — `unique_ptr<T>` and RAII](../guides/week-04-unique-ptr-raii.md)

*Level: Core*

- [ ] Implement `unique_ptr<T>`
- [ ] Make it move-only
- [ ] Implement `operator*`
- [ ] Implement `operator->`
- [ ] Implement `get`
- [ ] Implement `release`
- [ ] Implement `reset`
- [ ] Implement `swap`
- [ ] Support custom deleters
- [ ] Learn EBO / `[[no_unique_address]]`
- [ ] Implement a small scope guard

**Stretch:** `unique_ptr<T[]>` specialization; converting move from `unique_ptr<Derived>`; `static_assert(sizeof(unique_ptr<T>) == sizeof(T*))` for stateless deleters; `scope_exit` / `scope_fail` / `scope_success` using `std::uncaught_exceptions()`.
**Read:** Andrei Alexandrescu, "Declarative Control Flow" (CppCon 2015); Meyers, *Effective Modern C++* (items 18–22).

## Week 5 — `list<T>`

**Detailed guide:** [Week 5 — `list<T>`](../guides/week-05-list.md)

*Level: Core*

- [ ] Design sentinel-node representation
- [ ] Implement node allocation
- [ ] Implement bidirectional iterator
- [ ] Implement `const_iterator`
- [ ] Implement `begin` / `end`
- [ ] Implement `push_front` / `push_back`
- [ ] Implement `emplace`
- [ ] Implement `insert`
- [ ] Implement `erase`
- [ ] Implement `clear`
- [ ] Implement `splice`
- [ ] Study iterator stability

**Stretch:** `sort` (merge sort on nodes, stable, no allocation); `merge`, `unique`, `remove_if`; O(1) `size` vs O(1) range `splice` tradeoff; benchmark traversal vs `vector` to see the cache-miss cost. This list is reused by the order book (OB-3).

## Week 6 — `deque<T>`: segmented storage

*Level: Core*

- [ ] Understand `std::deque`-style segmented memory
- [ ] Design block layout
- [ ] Design block-pointer map
- [ ] Implement allocation of blocks
- [ ] Implement `push_back`
- [ ] Implement `push_front`
- [ ] Implement `pop_back`
- [ ] Implement `pop_front`
- [ ] Implement `operator[]`

**Stretch:** compare block sizes across libstdc++ (512 bytes), libc++ (4096 bytes) and MSVC (16 bytes) and measure the effect; recycle freed blocks.

## Week 7 — `deque<T>`: iterators and API

*Level: Core*

- [ ] Implement random-access iterator
- [ ] Implement iterator arithmetic across blocks
- [ ] Implement `begin` / `end`
- [ ] Implement `const_iterator`
- [ ] Implement `insert`
- [ ] Implement `erase`
- [ ] Implement `resize`
- [ ] Study deque iterator invalidation
- [ ] Benchmark against `std::deque`

**Stretch:** build a fixed-capacity ring buffer (`circular_buffer<T, N>`) as a contrast — it becomes the seed of LL-4's SPSC queue.

## Week 8 — `string` and `string_view`

*Level: Core*

- [ ] Implement owning string storage
- [ ] Maintain null terminator correctly
- [ ] Implement size / capacity
- [ ] Implement `append`
- [ ] Implement `insert`
- [ ] Implement `erase`
- [ ] Implement `find`
- [ ] Implement comparisons
- [ ] Implement `string_view`
- [ ] Understand owning vs. non-owning types
- [ ] Implement Small String Optimization as a stretch goal

**Stretch:** compare the three SSO layouts (libstdc++ 15 chars, libc++ 22 chars, MSVC 15 chars) with `sizeof`; `find` using two-way or Boyer–Moore–Horspool; `string_view` dangling-lifetime traps; `resize_and_overwrite` (C++23).
**Read:** Nicolai Josuttis, "The Nightmare of Move Semantics for Trivial Classes" / string_view talks; Raymond Chen's notes on SSO layouts.

## Week 9 — Heap and container adaptors

*Level: Core*

- [ ] Implement `make_heap`
- [ ] Implement `push_heap`
- [ ] Implement `pop_heap`
- [ ] Implement heap-based `priority_queue`
- [ ] Support custom comparator
- [ ] Implement `stack` adaptor
- [ ] Implement `queue` adaptor
- [ ] Understand container adaptor design

**Stretch:** d-ary heap (d = 4) and its cache benefit; indexed/addressable heap with `decrease_key` (useful for timer wheels and event schedulers in BT-2); Floyd's O(n) `make_heap` proof.

## Week 10 — Red-Black Tree engine

*Level: Core*

- [ ] Design reusable tree node
- [ ] Implement BST search
- [ ] Implement successor / predecessor
- [ ] Implement tree iterator
- [ ] Implement rotations
- [ ] Implement insertion balancing
- [ ] Implement deletion
- [ ] Implement deletion balancing
- [ ] Verify Red-Black Tree invariants

**Stretch:** header-node trick (libstdc++ `_Rb_tree_header`) for O(1) `begin`; left-leaning RB tree as a comparison; property test: random insert/erase sequences checked against `std::set` with invariant check after every op.
**Read:** Cormen, Leiserson, Rivest, Stein, *Introduction to Algorithms* (ch. 13); Sedgewick, "Left-leaning Red-Black Trees".

## Week 11 — `set` / `map`

*Level: Core*

- [ ] Build `set` on top of tree engine
- [ ] Build `map` on top of tree engine
- [ ] Implement `lower_bound`
- [ ] Implement `upper_bound`
- [ ] Implement `find`
- [ ] Implement `insert`
- [ ] Implement `erase`
- [ ] Support custom comparator
- [ ] Understand comparator equivalence
- [ ] Study iterator guarantees

**Stretch:** heterogeneous lookup (`is_transparent`); `try_emplace` / `insert_or_assign`; node handles (`extract` / `insert(node_type&&)`); `insert` with hint.

## Week 12 — Robin Hood hash table

*Level: Core*

- [ ] Design flat bucket representation
- [ ] Choose metadata representation
- [ ] Implement hashing
- [ ] Implement probing
- [ ] Track probe distance
- [ ] Implement Robin Hood insertion
- [ ] Implement lookup
- [ ] Implement rehashing
- [ ] Understand load factor

**Stretch:** power-of-two vs prime vs Fibonacci hashing (multiply-shift); early-exit lookup using probe distance; separate metadata array vs inline metadata.
**Read:** Pedro Celis, *Robin Hood Hashing* (PhD thesis, 1986); Malte Skarupke, "I Wrote The Fastest Hashtable" (blog).

## Week 13 — Production-ish hash map

*Level: Core*

- [ ] Implement deletion
- [ ] Compare tombstones vs. backward-shift deletion
- [ ] Implement iterators
- [ ] Implement `reserve` / `rehash`
- [ ] Test bad hash functions
- [ ] Test high load factors
- [ ] Benchmark successful lookup
- [ ] Benchmark failed lookup
- [ ] Benchmark insertion
- [ ] Compare against `std::unordered_map`
- [ ] Analyze cache locality

**Stretch:** hash-flooding defence (seeded hash, max probe length → rehash); benchmark against `absl::flat_hash_map` and `boost::unordered_flat_map`; measure L1/LLC misses with `perf stat`. This map is reused by the order book's order-id index (OB-3).
**Read:** Matt Kulukundis, "Designing a Fast, Efficient, Cache-friendly Hash Table, Step by Step" (CppCon 2017).

## Week 14 — `optional<T>` and `expected<T, E>`

*Level: Core*

- [ ] Implement manual storage for `optional`
- [ ] Track engaged / disengaged state
- [ ] Implement construction / destruction
- [ ] Implement copy / move semantics
- [ ] Implement value access
- [ ] Implement `emplace`
- [ ] Implement `reset`
- [ ] Implement simplified `expected<T, E>`
- [ ] Understand discriminated storage

**Stretch:** conditionally trivial special members (C++20 `requires` on destructor/copy) so `optional<int>` is trivially copyable; monadic ops `and_then` / `transform` / `or_else`; `optional<T&>`. `expected` is reused for error handling in GW and GPU-4.

## Week 15 — `variant<Ts...>`

*Level: Core*

- [ ] Compute maximum storage size
- [ ] Compute maximum alignment
- [ ] Store active type index
- [ ] Implement construction
- [ ] Implement destruction
- [ ] Implement copy
- [ ] Implement move
- [ ] Implement `get<I>`
- [ ] Implement `get<T>`
- [ ] Implement `visit`
- [ ] Practice variadic templates

**Stretch:** `valueless_by_exception` and why it exists; `visit` via jump table vs recursive switch — inspect the generated assembly on Compiler Explorer; smallest index type (`uint8_t` for ≤ 255 alternatives).

## Week 16 — `pair`, `tuple`, and type traits

*Level: Core*

- [ ] Implement `pair`
- [ ] Implement small `tuple`
- [ ] Implement `get<I>`
- [ ] Implement `get<T>`
- [ ] Learn `index_sequence`
- [ ] Practice parameter packs
- [ ] Implement several simple type traits
- [ ] Practice SFINAE / `requires`
- [ ] Review perfect forwarding

**Stretch:** `tuple` with EBO for empty members; `apply` and `make_from_tuple`; structured-binding support (`tuple_size`, `tuple_element`); implement `is_constructible`-style traits and see which ones need compiler intrinsics.
**Read:** Vandevoorde, Josuttis, Gregor, *C++ Templates: The Complete Guide* (2nd ed.).

## Week 17 — `function<R(Args...)>`

**Detailed guide:** [Week 17 — `function<R(Args...)>`](../guides/week-17-function.md)

*Level: Advanced*

- [ ] Understand type erasure
- [ ] Store arbitrary callable objects
- [ ] Implement callable dispatch
- [ ] Implement destruction dispatch
- [ ] Implement copy dispatch
- [ ] Implement move dispatch
- [ ] Implement `operator()`
- [ ] Support function pointers
- [ ] Support lambdas
- [ ] Add Small Buffer Optimization
- [ ] Benchmark heap vs. SBO cases

**Stretch:** `move_only_function` (C++23) and `function_ref` (non-owning, two-pointer); vtable-struct vs manager-function dispatch; `noexcept` move requirement for SBO eligibility.
**Read:** Klaus Iglberger, *C++ Software Design* (type erasure chapters); Sean Parent, "Inheritance Is The Base Class of Evil" (GoingNative 2013).

## Week 18 — `shared_ptr<T>`

*Level: Advanced*

- [ ] Design control block
- [ ] Implement strong reference count
- [ ] Implement shared ownership
- [ ] Implement copy
- [ ] Implement move
- [ ] Implement `reset`
- [ ] Implement custom deleter
- [ ] Understand aliasing concerns
- [ ] Test complex ownership graphs

**Stretch:** aliasing constructor; `enable_shared_from_this`; correct memory orders for increment (relaxed) and decrement (acq_rel) and why; non-atomic single-threaded variant and its speedup.

## Week 19 — `weak_ptr<T>` and `make_shared`

*Level: Advanced*

- [ ] Add weak reference count
- [ ] Implement `weak_ptr`
- [ ] Implement `lock()`
- [ ] Handle object destruction separately from control-block destruction
- [ ] Implement `make_shared`
- [ ] Understand single-allocation optimization
- [ ] Study reference-counting costs

**Stretch:** `lock()` via CAS loop; `allocate_shared`; intrusive reference counting (`intrusive_ptr`) and its cost vs `shared_ptr`; `atomic<shared_ptr<T>>` design discussion.

## Week 20 — Allocators and memory pools

*Level: Advanced*

- [ ] Implement bump / arena allocator
- [ ] Implement monotonic allocator
- [ ] Implement fixed-size pool allocator
- [ ] Understand allocate vs. construct
- [ ] Understand `allocator_traits`
- [ ] Add allocator support to vector
- [ ] Benchmark standard allocation vs. arena
- [ ] Study fragmentation
- [ ] Study alignment

**Stretch:** propagation traits (`propagate_on_container_move_assignment` etc.) and what breaks when allocators compare unequal; size-class slab allocator; thread-local caches. Feeds LL-3 and GPU-4.
**Read:** Pablo Halpern, "Allocators: The Good Parts" (CppCon 2017); John Lakos, "Local ('Arena') Memory Allocators" (CppCon 2017).

## Week 21 — Generic algorithms

*Level: Advanced*

- [ ] Implement `copy`
- [ ] Implement `move`
- [ ] Implement `fill`
- [ ] Implement `find`
- [ ] Implement `lower_bound`
- [ ] Implement `reverse`
- [ ] Implement `rotate`
- [ ] Implement `partition`
- [ ] Implement heap algorithms generically
- [ ] Implement `sort`
- [ ] Implement `nth_element`
- [ ] Make algorithms work on iterators
- [ ] Study iterator-category-based optimization

**Stretch:** introsort (quicksort + heapsort fallback + insertion sort cutoff); pattern-defeating quicksort ideas; branchless `lower_bound`; `stable_sort` with buffer fallback; `rotate` three ways (forward/bidirectional/random-access GCD cycles).
**Read:** Stepanov & McJones, *Elements of Programming*; Stepanov & Rose, *From Mathematics to Generic Programming*; Sean Parent, "C++ Seasoning" (GoingNative 2013).

## Week 22 — Concepts, ranges, and views

*Level: Advanced*

- [ ] Learn C++ concepts
- [ ] Constrain generic algorithms
- [ ] Understand iterator concepts
- [ ] Understand sentinels
- [ ] Implement `iota` view
- [ ] Implement `transform` view
- [ ] Implement `filter` view
- [ ] Implement `take` view
- [ ] Make views lazy
- [ ] Compose multiple views together

**Stretch:** range adaptor closure objects so `v | my::filter(p) | my::transform(f)` works; `borrowed_range` and dangling protection; why `filter_view::begin` caches; `zip` / `chunk` view.
**Read:** Eric Niebler, range-v3 documentation and "Ranges for the Standard Library" (P0896); Tristan Brindle, "C++20 Ranges in Practice" (CppCon 2020).

## Week 23 — Concurrency

*Level: Advanced*

- [ ] Review `mutex`
- [ ] Review `condition_variable`
- [ ] Review atomics
- [ ] Build `BlockingQueue<T>`
- [ ] Handle spurious wakeups correctly
- [ ] Build thread pool
- [ ] Implement `submit`
- [ ] Implement worker shutdown
- [ ] Avoid deadlocks
- [ ] Study basic memory ordering
- [ ] Study false sharing
- [ ] Run ThreadSanitizer

**Stretch:** work-stealing deques per worker; `std::jthread` + `stop_token` shutdown; latch/barrier; measure false sharing with and without `alignas(std::hardware_destructive_interference_size)`.
**Read:** Anthony Williams, *C++ Concurrency in Action* (2nd ed.); Herb Sutter, "atomic<> Weapons" (C++ and Beyond 2012).

## Week 24 — Mini-STL capstone

*Level: Advanced*

- [ ] Organize everything into one library
- [ ] Clean public APIs
- [ ] Add unit tests
- [ ] Add randomized tests
- [ ] Add fuzz tests where useful
- [ ] Run AddressSanitizer
- [ ] Run UndefinedBehaviorSanitizer
- [ ] Run ThreadSanitizer
- [ ] Build benchmark suite
- [ ] Compare major components against `std`
- [ ] Profile CPU usage
- [ ] Profile allocations
- [ ] Document container invariants
- [ ] Document iterator invalidation rules
- [ ] Document exception guarantees
- [ ] Write a README explaining major design decisions
- [ ] Prepare 5–10 interview stories from the project

**Stretch:** run the libc++ or MSVC STL container test ideas against your types; publish benchmark tables in `benchmarks/README.md` with hardware, compiler and flags.

---

# Advanced extension (weeks 25–36) — Expert

The extension focuses on the containers and techniques production low-latency C++ codebases actually use instead of the textbook `std` set. Every week reuses the milestone template: **Concepts**, **Build**, **Verify**, **Stretch**, **Read**, **Exit criteria**.

## Week 25 — `small_vector<T, N>` and `inplace_vector<T, N>` [Expert] (~1 week)

**Concepts**
- Inline buffer + heap spill; why `small_vector` iterators are invalidated by move (unlike `vector`)
- Fixed-capacity `inplace_vector` (P0843, C++26): no allocation, throwing vs. `try_push_back`
- Trivially relocatable types (P1144 / P2786) and relocation via `memcpy`

**Build**
- [ ] `small_vector<T, N>` sharing growth logic with your `vector` via a common base that takes a buffer pointer
- [ ] `inplace_vector<T, N>` with `try_emplace_back` / `unchecked_push_back`
- [ ] `is_trivially_relocatable<T>` trait (opt-in) and a relocation fast path used by `vector`, `small_vector`, `deque`
- [ ] `constexpr`-friendly `inplace_vector` for trivial `T`

**Verify**
- [ ] Allocation counter: zero allocations while `size() <= N`
- [ ] Benchmark: `small_vector<int, 8>` vs `vector<int>` for 10⁶ short-lived vectors of size 1–8
- [ ] Move/copy across inline ↔ heap boundary with `Tracked` / `ThrowOnCopy`

**Stretch:** `sizeof` minimisation (store capacity only when heap-allocated); `small_vector` with an `N` that depends on `sizeof(T)` to fill one cache line.
**Read:** LLVM `SmallVector` source and programmer's manual; Boost.Container `small_vector` / `static_vector` docs; Arthur O'Dwyer, "Trivially Relocatable" (C++Now 2019).
**Exit criteria:** order book and gateway code can swap `vector` for `small_vector` with no API change and fewer allocations.

## Week 26 — `flat_map` / `flat_set` [Expert] (~1 week)

**Concepts**
- Sorted-vector associative containers (P0429, C++23): separate key and value containers
- Lookup cache behaviour vs node-based trees; O(n) insert cost
- Sorted-unique construction tag for bulk build

**Build**
- [ ] `flat_set<K, Compare, KeyContainer>`
- [ ] `flat_map<K, V, Compare, KeyContainer, MappedContainer>` with proxy reference iterators
- [ ] Bulk `insert(first, last)`: append + sort + `inplace_merge` + dedupe
- [ ] Heterogeneous lookup

**Verify**
- [ ] Differential test vs your `map` (week 11)
- [ ] Benchmark crossover point: lookups vs inserts at which `flat_map` beats `map` for 10², 10⁴, 10⁶ elements

**Stretch:** Eytzinger (BFS) layout for branch-free, prefetch-friendly binary search; compare against sorted layout.
**Read:** Paul-Virak Khuong & Pat Morin, "Array Layouts for Comparison-Based Searching"; Boost.Container `flat_map` docs.
**Exit criteria:** a written rule of thumb with numbers for when to choose `flat_map`, `map`, or the hash map.

## Week 27 — `span` and `mdspan` [Expert] (~1 week)

**Concepts**
- Static vs dynamic extent; `span` as a two-word non-owning view
- `mdspan` layouts (`layout_right`, `layout_left`, `layout_stride`) and accessors
- Why `mdspan` matters for order-book tensors (levels × side × time) and GPU buffers

**Build**
- [ ] `span<T, Extent>` with `first`, `last`, `subspan`, `as_bytes`
- [ ] `extents<IndexType, Extents...>` mixing static and dynamic extents
- [ ] `mdspan` with `layout_right` / `layout_left` / `layout_stride`
- [ ] `submdspan`-style slicing for one dimension

**Verify**
- [ ] `sizeof(span<int, 4>) == sizeof(int*)`
- [ ] Generated code for 2D index on `mdspan` matches a hand-written `i * cols + j` loop (Compiler Explorer)

**Stretch:** custom accessor for atomic or strided GPU memory; used later by ML-2 and GPU-4.
**Read:** P0009 (mdspan proposal); Kokkos `mdspan` reference implementation docs.
**Exit criteria:** ML and GPU code take `mdspan` views instead of raw pointer + size tuples.

## Week 28 — Intrusive containers [Expert] (~1 week)

**Concepts**
- Hooks embedded in the object; no allocation per insert; object may live in several containers
- Safe-mode / auto-unlink hooks; lifetime responsibility moves to the user
- Why order books and timers use intrusive lists

**Build**
- [ ] `intrusive_list<T, &T::hook>` with O(1) `erase(T&)` from the object itself
- [ ] `intrusive_rbtree` reusing the week 10 engine through node hooks
- [ ] Safe-mode hook that asserts on destroy-while-linked
- [ ] Generalise LL-3's minimal intrusive list/hash nodes into these hook-based containers and migrate OB-3 to them

**Verify**
- [ ] Zero allocations on insert/erase
- [ ] Benchmark vs `list<T>` and `list<T*>`; ASan run for destroy-while-linked bugs

**Stretch:** intrusive hash set with chained buckets; hierarchical timing wheel built on intrusive lists.
**Read:** Boost.Intrusive documentation; Varghese & Lauck, "Hashed and Hierarchical Timing Wheels" (1987).
**Exit criteria:** OB-3 order book uses these intrusive containers directly.

## Week 29 — B-tree map [Expert] (~1 week)

**Concepts**
- B-tree vs red-black tree: fanout, cache lines per lookup, iterator invalidation differences
- Node sizing to fit 256–512 bytes; linear vs binary search inside a node

**Build**
- [ ] `btree_map<K, V>` with configurable node size
- [ ] Insert with node split, erase with merge/rebalance
- [ ] Bidirectional iterators across leaves
- [ ] `lower_bound` / `upper_bound`

**Verify**
- [ ] Invariant checker (key ordering, node occupancy, equal leaf depth)
- [ ] Differential random tests vs `map`
- [ ] Benchmark lookup/insert vs week 11 `map` and `flat_map` at 10⁴–10⁷ elements; report LLC misses

**Stretch:** SIMD in-node search (week 31); B+-tree variant with linked leaves for fast range scans.
**Read:** Bayer & McCreight, "Organization and Maintenance of Large Ordered Indexes" (1972); Abseil `btree_map` design notes.
**Exit criteria:** B-tree beats your RB tree on lookups for ≥ 10⁵ elements, with measured explanation.

## Week 30 — Polymorphic memory resources (`pmr`) [Expert] (~1 week)

**Concepts**
- `memory_resource` virtual interface vs allocator template parameter
- `monotonic_buffer_resource`, `unsynchronized_pool_resource`, `synchronized_pool_resource`
- Allocator propagation with `polymorphic_allocator` and scoped allocators (`uses_allocator` construction)

**Build**
- [ ] `memory_resource` base + `new_delete_resource`, `null_memory_resource`
- [ ] `monotonic_buffer_resource` on a stack buffer with upstream fallback
- [ ] `pool_resource` with size classes
- [ ] `polymorphic_allocator<T>` and `uses_allocator` construction so `pmr::vector<pmr::string>` propagates the resource
- [ ] Make `vector`, `string`, `map`, hash map allocator-aware end to end

**Verify**
- [ ] Re-express LL-3's per-event arena as a `monotonic_buffer_resource` and compare against the LL-3 benchmark numbers
- [ ] `null_memory_resource` test proves a code path performs zero allocations

**Stretch:** statistics resource wrapper (bytes, peak, histogram); debug resource that poisons freed memory.
**Read:** Pablo Halpern & Alisdair Meredith, N3916 / P0339 allocator papers; Arthur O'Dwyer, *Mastering the C++17 STL* (allocators chapters).
**Exit criteria:** LL-3 per-message arena is a `memory_resource`, and tests can prove "no heap after warm-up".

## Week 31 — SIMD-accelerated algorithms [Expert] (~1 week)

**Concepts**
- SSE2/AVX2/AVX-512 and NEON basics; intrinsics vs auto-vectorisation vs `std::experimental::simd`
- Alignment, masking tails, `movemask` tricks, runtime dispatch by CPU feature

**Build**
- [ ] Vectorised `find`, `count`, `memchr`-style byte search
- [ ] Vectorised `min_element` / `max_element`
- [ ] SIMD group-probing hash map (Swiss-table style 16-slot control bytes) as a variant of week 12–13
- [ ] Reuse LL-11's runtime CPU dispatch (`__builtin_cpu_supports` / `cpuid`) rather than writing a second one

**Verify**
- [ ] Correctness tests on all tail lengths 0–64 and unaligned inputs
- [ ] Throughput in GB/s vs scalar and vs `std::` versions; Swiss-table lookup vs Robin Hood at load factors 0.5 / 0.875

**Stretch:** SIMD decimal parsing (prices from text feeds); vectorised in-node search for the B-tree.
**Read:** Agner Fog, *Optimizing software in C++*; Langdale & Lemire, "Parsing Gigabytes of JSON per Second"; Intel Intrinsics Guide.
**Exit criteria:** at least two algorithms with ≥ 4× speedup over scalar, documented with assembly snippets.

## Week 32 — Lock-free & concurrent containers [Expert] (~1 week)

**Concepts**
- Linearizability, progress guarantees (wait-free / lock-free / obstruction-free)
- ABA problem; safe memory reclamation: hazard pointers, epoch-based reclamation, RCU
- Memory ordering proofs on paper before code

**Build**
- [ ] Treiber stack with tagged pointers
- [ ] Michael–Scott MPMC queue
- [ ] Bounded MPMC queue (Vyukov-style sequence numbers)
- [ ] Epoch-based reclamation or hazard pointers for the unbounded structures
- [ ] Concurrent hash map with striped locks as a baseline

**Verify**
- [ ] TSan clean; stress tests with 1–64 threads; linearizability check on recorded histories for small runs
- [ ] Throughput/latency vs `BlockingQueue` (week 23) and LL-4's SPSC queue

**Stretch:** model-check one structure with Relacy or CDSChecker; `std::atomic::wait/notify` for a hybrid queue.
**Read:** Herlihy & Shavit, *The Art of Multiprocessor Programming*; Michael & Scott, "Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms" (1996); Maged Michael, "Hazard Pointers" (2004).
**Exit criteria:** a written comparison of four queues (mutex, SPSC, Vyukov MPMC, Michael–Scott) with p50/p99 latency under contention.

## Week 33 — Coroutines: `generator<T>` and `task<T>` [Expert] (~1 week)

**Concepts**
- Promise type, awaiters, `coroutine_handle`, symmetric transfer
- Coroutine frame allocation and HALO elision; custom allocators for frames
- Cancellation and exception propagation

**Build**
- [ ] `generator<T>` usable with range-for and your week 22 views
- [ ] Lazy `task<T>` with symmetric transfer and `sync_wait`
- [ ] Thread-pool scheduler awaitable (`co_await pool.schedule()`) using week 23 pool
- [ ] Frame allocation through a `memory_resource` (week 30)

**Verify**
- [ ] No stack overflow on 10⁶ synchronously completing awaits (symmetric transfer)
- [ ] ASan clean on cancellation and exception paths; benchmark frame allocation with/without custom allocator

**Stretch:** `when_all`; an `io_uring` awaitable (Linux) used by LL-7.
**Read:** Lewis Baker, "Asymmetric Transfer" blog series; cppcoro library design; P2300 (`std::execution`) overview.
**Exit criteria:** a coroutine-based market-data replay generator usable by the backtester prototype.

## Week 34 — `constexpr` containers & compile-time programming [Expert] (~1 week)

**Concepts**
- `constexpr` dynamic allocation (C++20) and transient allocation rules
- `consteval`, `if consteval`, compile-time validation of configs/formats
- Constexpr-friendly code as a UB detector (UB is a compile error in constant evaluation)

**Build**
- [ ] Make `vector`, `string`, `optional`, `variant`, `inplace_vector` usable in `constexpr`
- [ ] Compile-time perfect-hash map for a fixed set of keys (e.g. message type → handler)
- [ ] `static_assert`-based test suite that runs core container tests at compile time

**Verify**
- [ ] Compile-time tests pass on GCC, Clang and MSVC
- [ ] Measure compile-time cost (`-ftime-trace`)

**Stretch:** compile-time FIX/ITCH message-layout tables generated from a `constexpr` schema.
**Read:** Jason Turner & Ben Deane, "constexpr ALL the Things!" (CppCon 2017); P0784 (constexpr new).
**Exit criteria:** every container passes a subset of its tests inside `static_assert`.

## Week 35 — `format`-style formatting [Expert] (~1 week)

**Concepts**
- Format-string parsing, compile-time checked format strings (`basic_format_string`)
- Type-erased argument store; `formatter<T>` specialisations
- Fast integer and floating-point to text (Ryu / Dragonbox ideas)

**Build**
- [ ] `format_to(out, "{} {:>8.2f}", ...)` for integers, strings, fixed-point prices (LL-2)
- [ ] Compile-time format-string validation
- [ ] `formatter` specialisation for your containers and domain types
- [ ] No-allocation `format_to_n` into a stack buffer

**Verify**
- [ ] Differential test vs `std::format` / {fmt} on randomised inputs
- [ ] Throughput vs `snprintf` and `std::format`

**Stretch:** deferred formatting — store arguments in binary and format on a background thread (this is exactly LL-5's async logger).
**Read:** Victor Zverovich, {fmt} documentation and P0645 (Text Formatting); Ulf Adams, "Ryū: Fast Float-to-String Conversion" (PLDI 2018).
**Exit criteria:** LL-5 logger uses this formatter with compile-time-checked format strings.

## Week 36 — Allocator-awareness & exception-guarantee audit; Mini-STL v2 [Expert] (~1 week)

**Concepts**
- Allocator-aware container requirements; stateful allocators and propagation
- Systematic exception-safety testing: inject a throw at the n-th allocation/copy for every n

**Build**
- [ ] Throwing allocator + `ThrowOnCopy` fault injector that throws at operation k for k = 1..N
- [ ] Run every mutating member function of every container through the injector
- [ ] Stateful, unequal allocators test matrix for copy/move/swap of every container
- [ ] Update the guarantees table in the README
- [ ] Library v2 release: versioned headers, CMake package config (`find_package(qfstl)`), docs

**Verify**
- [ ] Strong-guarantee functions leave container unchanged on throw (compare to snapshot)
- [ ] All target metrics in the table at the top re-measured and published

**Stretch:** libFuzzer harness driving random operation sequences against `std` equivalents for every container.
**Read:** David Abrahams, "Exception-Safety in Generic Components" (1998); Herb Sutter, *Exceptional C++*.
**Exit criteria:** a published table — container × operation × guarantee — backed by automated fault-injection tests.

## Reusable checklist for every implementation

This is the most important checklist in the roadmap. Reuse it every week.

- [ ] Define invariants before coding
- [ ] Define ownership model
- [ ] Define memory layout
- [ ] Define complexity guarantees
- [ ] Define iterator/reference invalidation
- [ ] Implement copy semantics
- [ ] Implement move semantics
- [ ] Test empty state
- [ ] Test one-element state
- [ ] Test large state
- [ ] Test move-only types
- [ ] Test non-default-constructible types
- [ ] Test throwing constructors where relevant
- [ ] Run sanitizers
- [ ] Benchmark against `std`
- [ ] Explain why my implementation is faster/slower
- [ ] Write down what I learned

Advanced additions (weeks 17+):

- [ ] Invariant checker function callable in debug builds after every mutation
- [ ] Differential/property tests against the `std` equivalent with random operation sequences
- [ ] Fault-injection tests (throwing allocator, `ThrowOnCopy`) for every mutating operation
- [ ] Allocation-count assertions for growth and steady state
- [ ] Stateful / unequal allocator tests where the container is allocator-aware
- [ ] `noexcept` specifications audited (especially move constructor and `swap`)
- [ ] `constexpr` usability checked where the standard allows it
- [ ] Inspect generated assembly for the hot operation on Compiler Explorer
- [ ] Hardware counters (`perf stat`: cycles, instructions, L1/LLC misses, branch misses) in the benchmark report
- [ ] Benchmarks on ≥ 2 compilers / standard libraries, with flags and hardware recorded

## Common pitfalls

- Destroying elements before constructing the new buffer during reallocation — breaks the strong guarantee.
- Forgetting `noexcept` on move constructors, so `vector` silently copies on growth.
- Self-insertion aliasing (`v.push_back(v[0])` during reallocation).
- Iterator/reference invalidation rules copied from `std` without matching your actual layout (e.g. `small_vector` move).
- Measuring Debug builds, or benchmarks optimised away (missing `benchmark::DoNotOptimize`).
- Treating `memcpy` as valid for non-trivially-copyable types.
- Hash maps tested only with good hashes; real keys (sequential order ids) expose clustering.
- Relaxed atomics "because it passed TSan" — TSan cannot prove ordering correctness on weakly-ordered hardware.
- Templates that compile only for `int` because tests never used move-only or non-default-constructible types.

## Deliverables & portfolio artifacts

- `libs/qfstl/` header library with CMake package config and versioned releases (v1 at week 24, v2 at week 36)
- Test suite: unit, property/differential, fault-injection, fuzz harnesses
- `benchmarks/README.md`: tables vs `std`, Abseil/Boost where relevant, with `perf` counters
- Design docs per container: invariants, layout diagram, complexity, invalidation and exception-guarantee tables
- Blog-style write-ups: "Robin Hood vs Swiss table on real order ids", "When flat_map wins", "Four queues under contention"

## Interview talking points

- How `vector` reallocation achieves the strong exception guarantee, and the role of `move_if_noexcept`.
- Why `unique_ptr` with a stateless deleter is pointer-sized (EBO / `[[no_unique_address]]`).
- Robin Hood vs Swiss-table probing, tombstones vs backward-shift deletion, and measured cache behaviour.
- Type erasure in `function`: SBO thresholds, `noexcept` move requirement, cost per call.
- `shared_ptr` control-block layout, `make_shared` single allocation, and the memory orders for refcounts.
- B-tree vs red-black tree vs `flat_map` — when each wins, with your own numbers.
- ABA and safe memory reclamation in lock-free queues.
- How intrusive containers and `pmr` arenas let the order book run with zero steady-state allocations.
