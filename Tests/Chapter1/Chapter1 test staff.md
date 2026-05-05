# Chapter 1 — STAFF LEVEL Exam Paper

> **Duration:** 3 hours
> **Total marks:** 100
> **Coverage:** Chapter 1 (Foundations & Idiomatic Go) — internals, tradeoffs, system-level reasoning
> **Difficulty:** Staff/Principal interview rigor. Assumes Senior fluency; tests *why* and  *system implications* .
> **Pass mark:** 70/100

> **Note:** Many questions have no "single right answer." You're graded on  *reasoning quality* , not just conclusions. Show your thinking.

## Section breakdown

| Section         | Type                                             | Questions    | Marks         | Suggested time    |
| --------------- | ------------------------------------------------ | ------------ | ------------- | ----------------- |
| A               | MCQ (internals + tradeoffs)                      | 12           | 12            | 20 min            |
| B               | Predict the output (deep traps)                  | 6            | 18            | 30 min            |
| C               | Architectural / design descriptive               | 5            | 25            | 50 min            |
| D               | Code review at scale (find bugs + design issues) | 4            | 20            | 35 min            |
| E               | Programming + benchmarking                       | 2            | 25            | 45 min            |
| **Total** | —                                               | **29** | **100** | **180 min** |

---

## Section A — MCQ (12 × 1 = 12 marks)

**A1.** Which best describes Go's escape analysis?

* (a) Runtime decision based on memory pressure
* (b) Compile-time analysis that decides if a value can stay on the stack
* (c) Garbage-collection phase that moves objects
* (d) Linker pass that inlines small allocations

**A2.** When does converting a concrete value to an interface NOT allocate on the heap?

* (a) Always allocates
* (b) Never allocates (interfaces are stack values)
* (c) When the concrete value is pointer-sized and pointer-shaped, and the compiler can prove no escape (with caveats per version)
* (d) Only for empty interfaces

**A3.** What does Go's "GC-shape stenciling" for generics mean?

* (a) Full monomorphization like C++ templates
* (b) Full dictionary passing like Java erasure
* (c) Partial monomorphization: types with the same GC shape (size, pointer layout) share generated code; others get distinct copies
* (d) JIT-style specialization at runtime

**A4.** Which is true about `sync.Map`'s internal design?

* (a) A single map protected by a mutex
* (b) Two maps: a lock-free `read` and a mutex-guarded `dirty`, with a misses counter that promotes dirty→read
* (c) A skiplist
* (d) A B-tree

**A5.** Which `GODEBUG` setting helps diagnose slow startup?

* (a) `gctrace=1`
* (b) `inittrace=1`
* (c) `schedtrace=1000`
* (d) `madvdontneed=1`

**A6.** When does Go's compiler avoid emitting a `deferproc` call (using "open-coded defers" instead)?

* (a) Never — all defers go through `deferproc`
* (b) When the function has at most a small number of defers (≤8 historically) and no defer in a loop, allowing the compiler to inline the defer logic
* (c) Only for `defer recover()`
* (d) When `-gcflags="-N -l"` is set

**A7.** What is the size of an empty struct `struct{}` in Go?

* (a) 1 byte
* (b) 0 bytes
* (c) 8 bytes (one word)
* (d) Implementation-defined

**A8.** Which is true about `string` and `[]byte` interconversion?

* (a) Free — they share memory
* (b) Both `string(b)` and `[]byte(s)` always copy, except for some compiler-optimized cases (e.g., `for i, c := range []byte(s)` and certain `m[string(b)]` patterns)
* (c) Only `string(b)` copies; `[]byte(s)` is free
* (d) Both are zero-copy in modern Go

**A9.** A struct with fields `bool, int64, bool` on amd64 has what size due to alignment?

* (a) 10 bytes (1+8+1)
* (b) 16 bytes (1 byte + 7 padding + 8 + 1 byte... wait)
* (c) 24 bytes (8-byte alignment for int64 forces padding)
* (d) Depends on the compiler

**A10.** Which is true about `interface{}` (eface) vs non-empty interface (iface)?

* (a) Both have the same 2-word layout: `(type, data)` — eface has a `*_type`, iface has an `*itab`
* (b) eface has 1 word, iface has 2
* (c) eface has 3 words to track methods
* (d) They are unrelated structures

**A11.** Why does Go's slice growth factor change at ~256 capacity?

* (a) It doesn't — always 2×
* (b) Heuristic to balance memory waste vs realloc frequency: 2× for small slices is fine, but >2× of a 1MB slice wastes memory; ~1.25× scaling above the threshold is more conservative
* (c) Cache line alignment
* (d) GC sweep batch size

**A12.** Which is the best way to ensure two pointers in different goroutines see the same updated value of an integer counter?

* (a) `volatile int` (no such keyword in Go)
* (b) Plain reads and writes — Go's memory model guarantees it
* (c) `sync/atomic` operations OR a `sync.Mutex` — and the Go memory model requires a synchronization point
* (d) Mark the variable `unsafe`

---

## Section B — Predict the output / deep traps (6 × 3 = 18 marks)

*Assume Go 1.22+ unless stated. Show reasoning if behavior is subtle.*

**B1. (3 marks)** Will this leak memory? Explain.

```go
func keepOnly5(big []byte) []byte {
    return big[:5]
}
// caller does: small := keepOnly5(make([]byte, 1<<30)) // 1 GiB
// then keeps `small` alive forever.
```

**B2. (3 marks)** Predict the output and explain the escape behavior.

```go
//go:noinline
func makeUser() *User { return &User{Name: "x"} }

type User struct{ Name string }

func main() {
    u := makeUser()
    fmt.Println(u.Name)
}
// Compile with: go build -gcflags="-m" 2>&1 | grep -i "user"
// What does escape analysis report for the &User{} literal? Why?
```

**B3. (3 marks)** What happens — and why is it a classic trap?

```go
type Animal interface{ Speak() string }
type Dog struct{ Name string }
func (d *Dog) Speak() string { return d.Name + " barks" }

func main() {
    var animals []Animal
    dogs := []Dog{{"Rex"}, {"Max"}}
    for _, d := range dogs {
        animals = append(animals, &d)   // <-- the trap
    }
    for _, a := range animals {
        fmt.Println(a.Speak())
    }
}
```

*(Hint: think about Go 1.22 semantics vs older.)*

**B4. (3 marks)** Predict and explain.

```go
type T struct { a bool; b int64; c bool }
type U struct { b int64; a bool; c bool }
func main() {
    fmt.Println(unsafe.Sizeof(T{}))
    fmt.Println(unsafe.Sizeof(U{}))
}
```

**B5. (3 marks)** What does this print and what's the design lesson?

```go
type Counter struct { n int }
func (c Counter) Inc() Counter { c.n++; return c }
func main() {
    c := Counter{}
    c.Inc().Inc().Inc()
    fmt.Println(c.n)
    c2 := c.Inc().Inc().Inc()
    fmt.Println(c2.n)
}
```

**B6. (3 marks)** Predict and explain the difference.

```go
func main() {
    a := func() (x int) { defer func() { x++ }(); return 1 }()
    b := func() int      { defer func() {}();      return 1 }()
    fmt.Println(a, b)
}
```

---

## Section C — Architectural & design descriptive (5 × 5 = 25 marks)

*Answer in 8-12 lines each. Show tradeoffs.*

**C1. (5 marks) Module versioning strategy**
You maintain `github.com/acme/sdk` v1, used by 200+ internal services. You need to make a breaking API change. Walk through your full strategy: how do you ship the change, allow services to migrate, avoid `go.mod` chaos, and what does your timeline look like? Cover: SIV (`/v2`), `Deprecated:` markers, parallel-install considerations, type aliases as bridge, and rollback plan.

**C2. (5 marks) Designing an error type hierarchy**
You're designing a Go SDK for a payment API. Errors must be:

* Inspectable for retry decisions (transient vs permanent)
* Translatable to HTTP status codes
* Useful in structured logs (no PII)
* Not leaking internal stack traces to users

Design your error types. Discuss: sentinel vs typed; `errors.Is`/`As` design; wrapping policy across layers (DB → service → HTTP handler); how you handle error budgets in distributed systems (callers tracking error categories).

**C3. (5 marks) Choosing the right concurrent map for a 1M-key cache**
You're building a high-throughput cache (1M keys, 50% reads, 50% writes, 32 cores). Compare four options with reasoning:

1. `map[K]V` + `sync.RWMutex`
2. `sync.Map`
3. Sharded map (256 shards, mutex per shard)
4. A specialized LRU library (`hashicorp/golang-lru` or `dgraph-io/ristretto`)

Discuss: read latency, write latency, memory overhead, GC pressure, when each wins, and what you'd benchmark first.

**C4. (5 marks) Interface design for testability**
You have a service `OrderProcessor` that talks to a payment gateway, a database, an email service, and a metrics emitter. How would you design the interfaces to make `OrderProcessor` unit-testable? Cover:

* Interface granularity (one big "Dependencies" interface vs many small ones)
* "Accept interfaces, return structs" applied here
* Where the interfaces are *defined* (consumer-side vs producer-side, and why this matters in Go)
* Mock generation strategy (`gomock`, `mockery`, hand-rolled)

**C5. (5 marks) When to NOT use generics**
Go added generics in 1.18. You're reviewing a senior dev's PR that genericizes a previously-concrete `OrderRepo` so it works with `Order`, `Refund`, and any future entity types. Walk through how you'd push back constructively. Cover: when generics actually help vs hurt, performance implications (GC-shape stenciling), readability cost, the "premature abstraction" trap, and what alternative patterns (e.g., interfaces, code generation) you'd suggest.

---

## Section D — Code review at scale (4 × 5 = 20 marks)

*For each, identify ALL issues (correctness + design + performance + style). Bug priority: 🔴 critical / 🟡 design / 🟢 style.*

**D1. (5 marks)**

```go
package userservice

import (
    "database/sql"
    "fmt"
)

type User struct {
    ID, Name, Email string
}

var db *sql.DB

func init() {
    var err error
    db, err = sql.Open("postgres", "postgres://localhost/prod")
    if err != nil { panic(err) }
}

func GetUser(id string) (User, error) {
    row := db.QueryRow("SELECT id, name, email FROM users WHERE id = " + id)
    u := User{}
    if err := row.Scan(&u.ID, &u.Name, &u.Email); err != nil {
        return u, err
    }
    return u, nil
}
```

**D2. (5 marks)**

```go
type Cache struct {
    m  map[string]interface{}
    mu sync.Mutex
}

func New() Cache { return Cache{m: map[string]interface{}{}} }

func (c Cache) Get(k string) interface{} {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.m[k]
}

func (c Cache) Set(k string, v interface{}) {
    c.mu.Lock()
    c.m[k] = v
    c.mu.Unlock()
}

func (c Cache) Keys() []string {
    keys := []string{}
    for k := range c.m {
        keys = append(keys, k)
    }
    return keys
}
```

**D3. (5 marks)**

```go
type EventBus struct {
    subscribers map[string][]chan Event
}

func (b *EventBus) Subscribe(topic string) chan Event {
    ch := make(chan Event, 100)
    b.subscribers[topic] = append(b.subscribers[topic], ch)
    return ch
}

func (b *EventBus) Publish(topic string, e Event) {
    for _, ch := range b.subscribers[topic] {
        ch <- e
    }
}
```

**D4. (5 marks)**

```go
// pkg/idgen/idgen.go
package idgen

import "math/rand"

var seeded bool

func init() {
    rand.Seed(time.Now().UnixNano())
    seeded = true
}

type ID string

func New() ID {
    return ID(fmt.Sprintf("id-%d-%d", time.Now().UnixNano(), rand.Int()))
}

// pkg/ordersvc/svc.go (different package)
type Order struct {
    ID       idgen.ID
    Amount   float64
    Customer string
}

func NewOrder(amt float64, customer string) *Order {
    return &Order{ID: idgen.New(), Amount: amt, Customer: customer}
}
```

---

## Section E — Programming + benchmarking (2 × 12.5 = 25 marks)

**E1. (12 marks) High-performance sharded concurrent map**

Implement `ShardedMap[K comparable, V any]`:

* Constructor `NewShardedMap[K comparable, V any](shards int) *ShardedMap[K,V]`
  * Default `shards = 32` if `<= 0`
* Method `Get(k K) (V, bool)`
* Method `Set(k K, v V)`
* Method `Delete(k K)`
* Method `Len() int` (returns approximate count — explain choice)
* Internal: array of N shards, each with its own `sync.RWMutex` and `map[K]V`
* Key → shard index via FNV-1a hash (write your own simple hash, or use `hash/maphash`)

Then write a benchmark `BenchmarkShardedMap_Set` and `BenchmarkShardedMap_Get` with `b.RunParallel`. Compare in a comment block to a naive `sync.RWMutex+map` and discuss what you'd measure.

**E2. (13 marks) Custom error system + linter consideration**

Build `errs` package (stub it in `main` if you can't make subdirs):

1. A type `Code` (string-typed): values `CodeNotFound`, `CodeInvalid`, `CodeInternal`, `CodeUnauthenticated`, `CodePermissionDenied`
2. A struct `Error` with fields `Code Code`, `Message string`, `Cause error`, `Fields map[string]any`
3. `Error` implements `error` and `Unwrap`
4. Helper constructors: `NotFound(msg string, opts ...Option) *Error`, similarly for each `Code`
5. An `Option` type for setting `Cause`, adding `Fields`
6. A function `HTTPStatus(err error) int` that walks the chain with `errors.As` and returns 404 / 400 / 500 / 401 / 403, defaulting to 500
7. A function `LogFields(err error) map[string]any` that flattens the `Fields` of all `*Error` in the chain into one map (later layers override earlier)

Write a `main` that demonstrates:

* Constructing a chain: DB layer → repo layer (wraps) → service layer (wraps with extra fields)
* Calling `HTTPStatus(err)` and getting the right code
* Calling `LogFields(err)` and printing the flattened context
* Identifying a nil-interface trap risk in your design and how you guard against it (a comment block is fine)

---

## ⏰ End of paper

---

# ✅ ANSWER KEY

<details>
<summary>Click only after writing all answers</summary>
### Section A

A1: **b** | A2: **c** | A3: **c** | A4: **b** | A5: **b** | A6: **b** | A7: **b** | A8: **b** | A9: **c** (1+7 padding+8+1+7 padding = 24) | A10: **a** | A11: **b** | A12: **c**

### Section B

**B1.** Yes, leaks effectively. `small` is a slice header pointing into the 1 GiB backing array. The big array can't be GC'd while any slice references it. Fix: `small := append([]byte(nil), big[:5]...)` or `slices.Clone(big[:5])` to copy into a small new backing array.

**B2.** `makeUser` returns `*User` — the literal `&User{}` escapes to heap because the pointer outlives the function frame. Compiler reports something like `./main.go:N:M: &User{...} escapes to heap`. Without `//go:noinline` (and inlining enabled), the compiler might inline `makeUser` into `main` and prove the pointer doesn't escape (no `fmt.Println` reflection chain captures it long-term — though `fmt.Println` *does* take `interface{}`, which itself escapes the value). Net: with `Println`, escapes. The point: `*T` returns are common, and escape analysis interacts with inlining and interface boxing.

**B3.** **Pre-Go-1.22:** prints `Max barks` twice — `&d` captures the loop variable's address, which is reused; all goroutines (or appended pointers) see the final value. **Go-1.22+:** prints `Rex barks`, `Max barks` — per-iteration loop variables fix this. Production lesson: code targeting older toolchains hits this; `// Code targeting Go ≥ 1.22` matters in module `go` directives.

**B4.** `T{}` = `bool(1) + 7 padding + int64(8) + bool(1) + 7 padding (struct alignment)` =  **24 bytes** . `U{}` = `int64(8) + bool(1) + bool(1) + 6 padding` =  **16 bytes** . Lesson: field ordering matters; biggest-to-smallest minimizes padding. Useful for high-cardinality structs (1M instances → 8MB savings).

**B5.** `0` then `3`. `Inc()` is a value-receiver method that returns a new `Counter`. Chaining works *only* on the returned value. The first chain on `c` discards intermediate results — `c` itself doesn't change. Design lesson: value-receiver builders create fluent APIs; pointer-receiver mutators don't return self. Pick one consistently per type.

**B6.** Output: `2 1`. The first function has a *named return* `x`; the deferred `x++` modifies the named return after `return 1` sets `x=1`, so caller sees `2`. The second has unnamed return; the deferred function can't access the return value (only sees its own scope), so `b=1`. Lesson: named returns + defer is a powerful mutation point — and a readability trap.

### Section C — Reference outlines

**C1.** Strategy: (1) Cut a `v2/` subdirectory with new module path `github.com/acme/sdk/v2`; (2) keep v1 receiving security patches only; (3) add `Deprecated:` doc comments + `staticcheck` SA1019 in v1; (4) for type-only changes, expose type aliases in v1 pointing into v2 to ease cross-version coexistence (consumers can import both for migration); (5) communication plan: announce in changelog/Slack, give services a 2-quarter migration window, monitor `pkg.go.dev` import counts; (6) rollback: keep v1 unchanged so any service can revert by changing import path back; (7) avoid breaking `replace` directives — test that v1+v2 can coexist in one binary; (8) eventually `retract` v1 minor versions if needed.

**C2.** Design: define a base `*Error` struct with `Code Code` (typed enum: `CodeTransient`, `CodePermanent`, `CodeUnauthorized`, `CodeNotFound`, `CodeInternal`, etc.), `Message string` (user-safe), `Fields map[string]any` (structured log context), `Cause error` (wrap chain). Implement `Unwrap()`. Sentinel errors at boundaries (`ErrUserNotFound`); typed errors with rich context for inspection. Wrapping: each layer wraps with context but doesn't *transform* the code; HTTP handler at the top maps `Code → status`. Don't include user PII in `Message`; route via `Fields` with a privacy filter before logging. For error budgets: callers categorize `Code` into transient/permanent and increment SLO counters accordingly (`code=transient` may retry; `code=permanent` shortcuts).

**C3.** Walkthrough:

* **`map+RWMutex`** : simplest; reads contend with writes via writer lock; at 32 cores 50/50, the writer lock becomes a bottleneck. Latency p99 spikes under write storms.
* **`sync.Map`** : read-optimized; if writes update the same key repeatedly (cache pattern), promotion of dirty→read happens often, eroding the benefit. Hot key set + frequent write = it's slower than RWMutex map.
* **Sharded map (256 shards)** : writes to different keys go to different shards, so contention drops by ~256×. Memory: 256 maps with overhead, but linear in N. Best for high-write-key-cardinality. Memory overhead per shard is fixed.
* **LRU library (ristretto)** : adds eviction, sampled admission, atomic counters; battle-tested for cache use cases. Use if you also need bounded memory + eviction.

What to benchmark first: latency distribution at target QPS with realistic key distribution (Zipfian for caches). Don't trust microbenchmarks — they hide cache-line contention.

**C4.** Design:

* Many small interfaces, NOT one mega-`Dependencies`. Each consumer (e.g., `OrderProcessor`) defines the interfaces *it needs* in its own package — this is "consumer-side interface definition," idiomatic Go, and minimizes coupling.
* E.g., `OrderProcessor` defines `type Payments interface { Charge(ctx, amount) error }` in its package, even though the concrete `PaymentsClient` lives in a `payments` package. The concrete type satisfies the interface implicitly.
* "Accept interfaces, return structs" applied: `NewOrderProcessor(p Payments, db Repo, ...)` accepts interfaces; `*PaymentsClient` returned from `payments.New(...)` is concrete.
* Mock generation: prefer `mockery` for hand-readable mocks; `gomock` if your team likes its expectation DSL. Hand-rolled is fine for 1-2 method interfaces. Avoid generating mocks against external interfaces directly; generate against *your* consumer-side interfaces.

**C5.** Push back constructively:

* "What problem are we solving today?" — premature abstraction increases cognitive load. Three concrete repos in three files are easier to grep, read, and modify than one generic with type parameters.
* Performance: GC-shape stenciling means types with different shapes get distinct generated code → larger binary; types with the same shape share code, but interface call dispatch may still happen for methods called *on* the type parameter through a constraint (depending on call site).
* Readability: `Repo[T any].Get(id string) (T, error)` reads worse than `OrderRepo.Get(id string) (*Order, error)` for newcomers.
* Alternative: if shared logic exists, extract into helpers (e.g., `runQuery[T any](db, sql, args, scan)`) keeping repos concrete. Or use code generation (`go generate`) for boilerplate without runtime cost.
* When generics ARE worth it: container types, algorithms (`slices.Sort`), parsers/codecs over multiple types — places where the abstraction is the  *purpose* , not an afterthought.

### Section D

**D1.**
🔴 SQL injection via string concatenation (`"WHERE id = " + id`). Use parameterized query: `db.QueryRow("... WHERE id = $1", id)`.
🔴 `init()` panics on DB error — package can't be imported in tests without DB. Move to explicit `New(connStr) (*Service, error)`.
🔴 Hardcoded production URL in source.
🟡 No `context.Context` parameter — can't cancel or timeout.
🟡 Returns `User` by value; with growing struct, prefer `*User`.
🟡 Package name + type stutters (`userservice.User`).
🟢 Multiple fields on one struct line is fine but harder to grep.

**D2.**
🔴 Methods use value receiver `c Cache`, copying the struct including the mutex. Locking the copy doesn't synchronize anything. `go vet` flags this. Fix: pointer receiver everywhere.
🔴 `New()` returns `Cache` by value; combined with the above, copies break locking. Fix: return `*Cache`.
🔴 `Keys()` reads the map without locking → race. Take read lock (or upgrade to RWMutex).
🟡 Use `sync.RWMutex` so reads scale.
🟡 `interface{}` value type loses type safety — generics now make this avoidable: `Cache[V any]`.
🟡 No size cap, no eviction.

**D3.**
🔴 `subscribers` map not initialized in any constructor → nil map write panics on first `Subscribe`.
🔴 `Subscribe`/`Publish` race on the map without a mutex.
🔴 `Publish` synchronously sends on each `ch <- e`; if any subscriber is slow or full, all publishers block. Should use non-blocking send with `select default:` (drop or log) or per-subscriber goroutine.
🔴 No way to unsubscribe — leaks channels and goroutines forever.
🟡 No `context.Context` to bound publish.
🟡 No backpressure strategy documented.

**D4.**
🔴 `rand.Seed` is **deprecated since Go 1.20** — global rand is now auto-seeded. Don't call `Seed` (and don't rely on global rand for IDs anyway — predictable).
🔴 ID generation collisions possible: `time.UnixNano()` resolution is per-nanosecond, but two goroutines hitting in the same ns + same `rand.Int()` value (PRNG, not crypto) could collide. Use `crypto/rand` or `google/uuid`.
🔴 `time` import missing in shown code.
🟡 `seeded` flag is dead — never read.
🟡 `id-%d-%d` format is hard to parse and not URL-safe consistently.
🟡 Package boundary: `idgen.ID` exposed as a `string` typed alias is fine, but no validation function (`Parse(s string) (ID, error)`).

### Section E — reference solutions outlined

**E1. ShardedMap (skeleton):**

```go
package main

import (
    "fmt"
    "hash/fnv"
    "sync"
)

type shard[K comparable, V any] struct {
    mu sync.RWMutex
    m  map[K]V
}

type ShardedMap[K comparable, V any] struct {
    shards []shard[K, V]
    n      uint32
}

func NewShardedMap[K comparable, V any](shards int) *ShardedMap[K, V] {
    if shards <= 0 { shards = 32 }
    sm := &ShardedMap[K, V]{shards: make([]shard[K, V], shards), n: uint32(shards)}
    for i := range sm.shards {
        sm.shards[i].m = make(map[K]V)
    }
    return sm
}

func (s *ShardedMap[K, V]) idx(k K) uint32 {
    h := fnv.New32a()
    fmt.Fprint(h, k)        // simple; for hot paths use a typed hash
    return h.Sum32() % s.n
}

func (s *ShardedMap[K, V]) Get(k K) (V, bool) {
    sh := &s.shards[s.idx(k)]
    sh.mu.RLock(); defer sh.mu.RUnlock()
    v, ok := sh.m[k]
    return v, ok
}
func (s *ShardedMap[K, V]) Set(k K, v V) {
    sh := &s.shards[s.idx(k)]
    sh.mu.Lock(); defer sh.mu.Unlock()
    sh.m[k] = v
}
func (s *ShardedMap[K, V]) Delete(k K) {
    sh := &s.shards[s.idx(k)]
    sh.mu.Lock(); defer sh.mu.Unlock()
    delete(sh.m, k)
}
// Approximate — racy by design, faster than locking all shards.
func (s *ShardedMap[K, V]) Len() int {
    n := 0
    for i := range s.shards {
        sh := &s.shards[i]
        sh.mu.RLock()
        n += len(sh.m)
        sh.mu.RUnlock()
    }
    return n
}
```

Benchmarks: use `b.RunParallel(func(pb *testing.PB){ for pb.Next() { ... } })`. Measure: ns/op, allocs/op. Compare to plain `sync.RWMutex+map` at varying core counts and write ratios. Discussion points: `fnv` via `Fprint` is slow because of fmt; in real impl, type-specialize hash (e.g., `hash/maphash` for strings).

**E2. errs package (skeleton):**

```go
package main

import (
    "errors"
    "fmt"
    "net/http"
)

type Code string

const (
    CodeNotFound          Code = "not_found"
    CodeInvalid           Code = "invalid"
    CodeInternal          Code = "internal"
    CodeUnauthenticated   Code = "unauthenticated"
    CodePermissionDenied  Code = "permission_denied"
)

type Error struct {
    Code    Code
    Message string
    Cause   error
    Fields  map[string]any
}

func (e *Error) Error() string {
    if e.Cause != nil {
        return fmt.Sprintf("[%s] %s: %v", e.Code, e.Message, e.Cause)
    }
    return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}
func (e *Error) Unwrap() error { return e.Cause }

type Option func(*Error)
func WithCause(err error) Option       { return func(e *Error) { e.Cause = err } }
func WithField(k string, v any) Option { return func(e *Error) {
    if e.Fields == nil { e.Fields = map[string]any{} }
    e.Fields[k] = v
} }

func newErr(code Code, msg string, opts ...Option) *Error {
    e := &Error{Code: code, Message: msg}
    for _, o := range opts { o(e) }
    return e
}

func NotFound(msg string, opts ...Option) *Error          { return newErr(CodeNotFound, msg, opts...) }
func Invalid(msg string, opts ...Option) *Error           { return newErr(CodeInvalid, msg, opts...) }
func Internal(msg string, opts ...Option) *Error          { return newErr(CodeInternal, msg, opts...) }
func Unauthenticated(msg string, opts ...Option) *Error   { return newErr(CodeUnauthenticated, msg, opts...) }
func PermissionDenied(msg string, opts ...Option) *Error  { return newErr(CodePermissionDenied, msg, opts...) }

func HTTPStatus(err error) int {
    var e *Error
    for errors.As(err, &e) {
        switch e.Code {
        case CodeNotFound:         return http.StatusNotFound
        case CodeInvalid:          return http.StatusBadRequest
        case CodeUnauthenticated:  return http.StatusUnauthorized
        case CodePermissionDenied: return http.StatusForbidden
        case CodeInternal:         return http.StatusInternalServerError
        }
        if e.Cause == nil { break }
        err = e.Cause
    }
    return http.StatusInternalServerError
}

func LogFields(err error) map[string]any {
    out := map[string]any{}
    var stack []*Error
    for err != nil {
        var e *Error
        if !errors.As(err, &e) { break }
        stack = append(stack, e)
        err = e.Cause
    }
    // bottom-up so later (outer) layers override
    for i := len(stack) - 1; i >= 0; i-- {
        for k, v := range stack[i].Fields { out[k] = v }
    }
    return out
}

// nil-interface trap mitigation: never `return e *Error` from a function whose
// signature returns `error` — always `return nil` literal or convert before returning.
// Use a linter (nilness) in CI.

func main() {
    dbErr := errors.New("connection refused")
    repoErr := Internal("user repo failed", WithCause(dbErr), WithField("user_id", 42))
    svcErr := NotFound("no such user", WithCause(repoErr), WithField("trace_id", "abc-123"))

    fmt.Println("err:", svcErr)
    fmt.Println("http:", HTTPStatus(svcErr))         // 404
    fmt.Println("fields:", LogFields(svcErr))         // {user_id:42 trace_id:abc-123}
}
```

</details>
---

## 📊 Self-grading rubric

* **90-100:** Staff-level mastery of Chapter 1. Move to Chapter 2 with confidence.
* **75-89:** Strong staff. Review the 1-2 areas you missed (likely either escape analysis details or sharded map / errors design).
* **60-74:** Senior+ but not yet staff. Focus on internals and architectural reasoning.
* **<60:** Re-do Senior paper, then return to this in a week.

---

## Where to go after this

Topics to prepare for the next exam (Chapter 2 — Concurrency Internals):

* GMP scheduler internals
* Channels (buffered/unbuffered, select, close semantics)
* `sync` primitives + Go memory model
* `context.Context`
* Race detector + atomic
* Concurrency patterns (worker pool, fan-in/fan-out, pipeline, errgroup)
