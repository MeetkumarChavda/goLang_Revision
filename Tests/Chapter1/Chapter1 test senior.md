# Chapter 1 — SENIOR LEVEL Exam Paper

> **Duration:** 3 hours
> **Total marks:** 100
> **Coverage:** Chapter 1 (Foundations & Idiomatic Go)
> **Difficulty:** Production code review level. Assumes Junior-level fluency.
> **Pass mark:** 70/100

## Section breakdown

| Section         | Type                                         | Questions    | Marks         | Suggested time    |
| --------------- | -------------------------------------------- | ------------ | ------------- | ----------------- |
| A               | MCQ (multi-correct possible, marked clearly) | 15           | 15            | 25 min            |
| B               | Predict the output (tricky / trap-heavy)     | 8            | 24            | 40 min            |
| C               | Code review (find the bug)                   | 5            | 20            | 30 min            |
| D               | Descriptive (mechanism / "why")              | 6            | 18            | 30 min            |
| E               | Programming (idiomatic + edge cases)         | 3            | 23            | 50 min            |
| **Total** | —                                           | **37** | **100** | **175 min** |

> 5 minutes buffer.

---

## Section A — MCQ (15 × 1 = 15 marks)

*Single correct unless marked [MULTI].*

**A1.** Which is true about a `nil` interface value?

* (a) An interface holding a typed nil pointer is itself nil
* (b) An interface holding a typed nil pointer compares not-equal to `nil`
* (c) An interface declared with `var e error` and never assigned is non-nil
* (d) `e == nil` always returns true if no concrete data is set

**A2.** What does the `%w` verb in `fmt.Errorf` do?

* (a) Prints the error in wide format
* (b) Wraps the error so `errors.Is`/`errors.As` can walk the chain
* (c) Prints the error with stack trace
* (d) Forces the error to be a sentinel

**A3.** [MULTI] Which is/are addressable in Go?

* (a) A local variable
* (b) A struct field accessed through a pointer
* (c) A map value accessed via `m["k"]`
* (d) An element of an array stored in a local variable

**A4.** Which is true about Go's slice header?

* (a) It contains a pointer, a length, and a hash
* (b) It contains a pointer, a length, and a capacity (3 words)
* (c) Slices are passed by reference, so changes always propagate
* (d) `cap(s)` is always equal to `len(s)`

**A5.** Map iteration order in Go is:

* (a) Insertion order
* (b) Sorted by key
* (c) Randomized intentionally per iteration
* (d) Stable within a single program run but differs across runs

**A6.** Which method receiver type is required if the method must mutate the struct's fields?

* (a) Value receiver
* (b) Pointer receiver
* (c) Either, both work for mutation
* (d) Neither — Go disallows mutation in methods

**A7.** What's the difference between `var s []int` and `s := []int{}`?

* (a) The first is a compile error
* (b) The first is `nil`; the second is non-nil empty; both have `len == 0`
* (c) They are completely identical in all observable ways
* (d) The second is a pointer; the first is a value

**A8.** [MULTI] Which can be a valid map key type?

* (a) `int`
* (b) `string`
* (c) `[]int`
* (d) `struct{ A int; B string }`

**A9.** Which is the difference between `errors.Is` and `errors.As`?

* (a) `Is` checks identity, `As` checks deep equality
* (b) `Is` walks the chain comparing by value (sentinel); `As` walks the chain comparing by type and assigns to a target
* (c) `As` is deprecated since Go 1.20
* (d) They are aliases for the same function

**A10.** When calling `c.Increment()` where `Increment` has a pointer receiver and `c` is a value:

* (a) Always compile error
* (b) Works if `c` is addressable; the compiler rewrites to `(&c).Increment()`
* (c) Always works regardless
* (d) Works only with `unsafe.Pointer`

**A11.** Which is the result of `len([]rune("héllo"))`?

* (a) 4
* (b) 5
* (c) 6
* (d) 7

**A12.** [MULTI] Which can NOT be compared with `==`?

* (a) Two slices
* (b) Two maps
* (c) Two structs containing only `int` fields
* (d) Two structs containing a `[]int` field

**A13.** What is `~int` in a generic constraint?

* (a) Bitwise NOT of int
* (b) Any type whose underlying type is `int`, including defined types like `type Celsius int`
* (c) Pointer to int
* (d) Negative int

**A14.** Which is true about `defer` argument evaluation?

* (a) Arguments are evaluated when the deferred call runs
* (b) Arguments are evaluated when the `defer` statement executes; the body runs at function exit
* (c) Both args and body run at function exit
* (d) Only closures defer correctly

**A15.** When does `append` return a slice that shares the same backing array as the input?

* (a) Always
* (b) Never
* (c) When the input slice has spare capacity (`cap > len`)
* (d) Only on slices made with `make` and not literals

---

## Section B — Predict the output (8 × 3 = 24 marks)

*Write the exact output. If it doesn't compile or panics, say so and why.*
*Assume Go 1.22+ for loop-variable semantics.*

**B1. (3 marks)**

```go
type MyErr struct{ msg string }
func (e *MyErr) Error() string { return e.msg }

func work() error {
    var e *MyErr
    return e
}

func main() {
    err := work()
    if err != nil {
        fmt.Println("got error:", err)
    } else {
        fmt.Println("no error")
    }
}
```

**B2. (3 marks)**

```go
func main() {
    a := []int{1, 2, 3, 4, 5}
    b := a[1:3]
    b = append(b, 99)
    fmt.Println(a)
    fmt.Println(b)
}
```

**B3. (3 marks)**

```go
func main() {
    s := []int{1, 2, 3, 4, 5}
    s2 := s[:3:3]      // three-index slicing
    s2 = append(s2, 99)
    fmt.Println(s)
    fmt.Println(s2)
}
```

**B4. (3 marks)**

```go
func main() {
    type S struct{ N int }
    m := map[string]S{"a": {N: 1}}
    m["a"].N = 2
    fmt.Println(m["a"].N)
}
```

**B5. (3 marks)**

```go
func main() {
    x := 10
    defer fmt.Println("x at defer time:", x)
    defer func() { fmt.Println("x at exit:", x) }()
    x = 20
}
```

**B6. (3 marks)**

```go
const (
    A = iota
    B
    _
    D
    E = iota * 10
    F
)
func main() {
    fmt.Println(A, B, D, E, F)
}
```

**B7. (3 marks)**

```go
func main() {
    s := "Go💻"
    fmt.Println(len(s))
    fmt.Println(len([]rune(s)))
    for i, r := range s {
        fmt.Printf("%d:%U ", i, r)
    }
    fmt.Println()
}
```

**B8. (3 marks)**

```go
func main() {
    var m map[string]int
    fmt.Println(m == nil)
    fmt.Println(len(m))
    v, ok := m["key"]
    fmt.Println(v, ok)
    m["key"] = 1   // <-- this line
}
```

---

## Section C — Code review (5 × 4 = 20 marks)

*Identify the bug(s) and write the fix in 1-2 lines.*

**C1. (4 marks)**

```go
type Cache struct{ items map[string]string }
func NewCache() Cache { return Cache{} }
func (c Cache) Set(k, v string) { c.items[k] = v }
```

**C2. (4 marks)**

```go
func loadConfig(path string) (Config, error) {
    f, err := os.Open(path)
    if err != nil {
        return Config{}, err
    }
    defer f.Close()

    cfg, err := parse(f)
    if err != nil {
        return Config{}, fmt.Errorf("parse failed: %v", err)
    }
    return cfg, nil
}
```

*(Hint: the bug is subtle — think about how the caller would handle errors.)*

**C3. (4 marks)**

```go
func processFiles(paths []string) error {
    for _, p := range paths {
        f, err := os.Open(p)
        if err != nil {
            return err
        }
        defer f.Close()
        // ... process f ...
    }
    return nil
}
```

**C4. (4 marks)**

```go
type Server struct {
    name string
    mu   sync.Mutex
}
func (s Server) Name() string {
    s.mu.Lock()
    defer s.mu.Unlock()
    return s.name
}
```

**C5. (4 marks)**

```go
func appendOne(s []int, v int) {
    s = append(s, v)
}
func main() {
    s := []int{1, 2, 3}
    appendOne(s, 4)
    fmt.Println(s)
}
```

---

## Section D — Descriptive (6 × 3 = 18 marks)

*Answer in 4-6 lines each. State your reasoning, not just the conclusion.*

**D1. (3 marks)** Explain the nil-interface trap. Give a concrete example, the cause, and the fix you'd apply in production code.

**D2. (3 marks)** When should you use a pointer receiver vs a value receiver? Give a checklist of at least 4 considerations.

**D3. (3 marks)** Explain what "accept interfaces, return structs" means and why Go programmers follow it. When would you violate it?

**D4. (3 marks)** Describe the slice header. Then explain why `func append([]T, T) []T` returns a new slice instead of mutating in place.

**D5. (3 marks)** What does `internal/` do that lowercasing names alone doesn't? Give a use case for each.

**D6. (3 marks)** Why is `sync.Map` NOT the default for concurrent maps? Describe the workload patterns it's optimized for and what alternative you'd reach for in a write-heavy scenario.

---

## Section E — Programming (3 questions, 23 marks)

*Idiomatic Go expected. Edge cases matter.*

**E1. (7 marks) Functional options pattern**
Design a `Server` struct with the following config:

* `host string` (default `"localhost"`)
* `port int` (default `8080`)
* `tls bool` (default `false`)
* `timeout time.Duration` (default `30 * time.Second`)

Use the **functional options pattern** so callers can write:

```go
s := NewServer(WithHost("api.example.com"), WithPort(443), WithTLS())
```

Provide:

* The `Server` struct
* The `Option` type
* `NewServer(opts ...Option) *Server`
* 4 option constructors
* A `String()` method on `*Server` printing all fields

**E2. (8 marks) Generic Set with comprehensive ops**
Implement `Set[T comparable]` with these operations:

* `NewSet[T comparable](items ...T) *Set[T]`
* `Add(v T)`, `Remove(v T)`, `Has(v T) bool`, `Len() int`
* `Union(other *Set[T]) *Set[T]` — returns a new set
* `Intersection(other *Set[T]) *Set[T]` — returns a new set
* `Slice() []T` — returns elements (any order)

Demonstrate in `main` with `Set[int]` and `Set[string]`.

**E3. (8 marks) Errors with rich context + sentinel + custom type**
Build a small package `repo` (in `main`, simulate via separate functions) that:

1. Defines a sentinel error `ErrUserNotFound`
2. Defines a custom error type `ValidationError` with `Field string` and `Message string`, implementing `error`
3. Has a function `GetUser(id int) (*User, error)`:
   * Returns `ErrUserNotFound` if `id == 999`
   * Returns a wrapped `ValidationError{Field: "id"}` if `id < 0`, wrapped with `fmt.Errorf("repo.GetUser: %w", ...)`
   * Otherwise returns `&User{ID: id, Name: "user-..."}`, no error

In `main`, call it 3 times (one of each path) and demonstrate:

* `errors.Is(err, ErrUserNotFound)` working
* `errors.As(err, &valErr)` extracting the `ValidationError` and reading its `Field`
* A normal happy path

---

## ⏰ End of paper

---

# ✅ ANSWER KEY

<details>
<summary>Click only after writing all answers</summary>
### Section A

A1: **b** — interface stores `(type, value)`; type slot is filled, so the interface != nil
A2: **b**
A3: **a, b, d** — map values are NOT addressable
A4: **b**
A5: **c** — randomized intentionally
A6: **b**
A7: **b**
A8: **a, b, d** — slices not allowed; struct OK only if all fields comparable
A9: **b**
A10: **b** — auto address-taking only on addressable values
A11: **b** — `héllo` is 5 runes
A12: **a, b, d** — slices/maps not comparable; struct with slice field inherits non-comparability
A13: **b**
A14: **b**
A15: **c**

### Section B

B1: `got error: <nil>` — typed nil pointer in interface; interface is non-nil because type slot is set; `Error()` is called on `*MyErr` and returns "" or panics depending on impl. With this code: `e.msg` panics (nil pointer dereference inside Error()) — actually let me recheck. `fmt.Println(err)` calls `err.Error()` which dereferences `e.msg` — panics. **Better answer:** `got error:` then panic on nil pointer dereference. (Accept either: explanation of the trap is the key point.)
B2: `[1 2 3 99 5]` then `[2 3 99]` — `b` shares backing array with `a`; cap of `b` is 4 (5-1), so append fits without realloc and overwrites `a[3]`.
B3: `[1 2 3 4 5]` then `[1 2 3 99]` — three-index slicing caps `s2` at 3, so append must realloc; `s` is unmodified.
B4: **Compile error.** `m["a"].N = 2` — map values aren't addressable; can't assign to a field of a non-addressable value.
B5: `x at exit: 20` then `x at defer time: 10` — first defer captures arg by value (10) but runs second; second defer's closure captures `x` by reference (20) and runs first.
B6: `0 1 3 4 5` — iota counts lines from 0 (A=0, B=1, blank=2, D=3, E=4, F=5).
B7: `7` then `3` then `0:U+0047 1:U+006F 2:U+1F4BB ` — `Go` is 2 bytes, 💻 (U+1F4BB) is 4 bytes UTF-8 = 6, plus... wait: `Go💻` is G(1) + o(1) + 💻(4) = 6 bytes. Let me recheck: 💻 = U+1F4BB encoded as 4 bytes (F0 9F 92 BB). So `len(s) = 6`. (If your source file uses a slightly different glyph, len may differ.) `len([]rune(s)) = 3`. Loop: `0:U+0047 1:U+006F 2:U+1F4BB`.
B8: `true` then `0` then `0 false` then  **runtime panic** : "assignment to entry in nil map".

### Section C

C1: Two bugs — (1) `NewCache` doesn't initialize `items`; (2) `Set` uses value receiver, but it also writes to a nil map → panic. Fix: `func NewCache() *Cache { return &Cache{items: map[string]string{}} }` and `func (c *Cache) Set(...)`.
C2: Bug: `fmt.Errorf("parse failed: %v", err)` uses `%v` not `%w`, so the error chain is broken — caller can't `errors.Is`/`As` to extract the underlying parse error. Fix: `%w`.
C3: Defer in a loop — `f.Close()` calls accumulate; if there are 1M files, 1M deferred closes pile up until function exit. Fix: refactor body into a helper `processFile(p string) error` so each iteration's defer runs at helper exit.
C4: `Name()` uses a value receiver, which copies the struct — including the `sync.Mutex`. Locking the copy doesn't protect the original. Compounds: `go vet` will warn. Fix: pointer receiver `(s *Server)`.
C5: `s` parameter is a copy of the slice header; appending may or may not modify the backing array depending on capacity, but the *length change* never propagates to the caller. Output: `[1 2 3]`. Fix: return the new slice — `func appendOne(s []int, v int) []int { return append(s, v) }`.

### Section D

D1: Trap: assigning a typed nil pointer to an interface yields a non-nil interface (interface holds `(type=*MyErr, value=nil)`). Example: `func f() error { var p *MyErr; return p }` — caller's `if err != nil` is true. Fix: return `nil` literal explicitly, OR use a named return + assign `nil`. Linters like `nilness` catch many cases. Best long-term: API returns `error` and uses sentinels/`fmt.Errorf` rather than concrete pointer types.
D2: (1) Need to mutate fields → pointer; (2) Struct holds a `sync.Mutex` or other no-copy type → pointer; (3) Struct is large (>~64 bytes) → pointer to avoid copy cost; (4) Consistency: all methods on a type should use the same kind; (5) Method-set rule: pointer methods aren't in `T`'s method set, only `*T`'s — affects interface satisfaction. Default to pointer when in doubt.
D3: "Accept interfaces, return structs": consumers should depend on minimal abstractions (interfaces) so they're flexible; producers should return concrete types so callers see all fields/methods and aren't forced into a narrow contract. Why: maximizes flexibility for callers without locking the API into hiding fields. Violate when: returning behind an interface intentionally for plugin/extensibility (e.g., `database/sql.DB.Driver()` returns `driver.Driver`).
D4: Slice header = `(ptr, len, cap)` — 3 words / 24 bytes on 64-bit. `append` returns a new slice because the slice header itself is a value: even when the backing array is reused, the *len* may change, and a new header is needed. When the cap is exceeded, a new backing array is allocated, and the original header would still point to the old array.
D5: `internal/<pkg>` is enforced at compile time — no module *outside* the parent of `internal/` can import it. Lowercase names are package-private (only the same package can use them). Use case for `internal/`: cross-package code reuse within your module without exposing it publicly. Use case for lowercase: hide implementation details within a single package.
D6: `sync.Map` is optimized for two specific patterns — (a) entries written once and read many times (caches), (b) goroutines accessing disjoint key sets. For general write-heavy workloads, the internal "read map + dirty map" duplication and atomic ops cost more than a plain `sync.RWMutex+map`. Alternative for high-write concurrency: sharded map (N shards = `runtime.NumCPU()` or 256, hash key to shard, lock just that shard). Libraries: `concurrent-map`, or hand-rolled.

### Section E

**E1. Functional options.**

```go
package main
import (
    "fmt"
    "time"
)

type Server struct {
    host    string
    port    int
    tls     bool
    timeout time.Duration
}

type Option func(*Server)

func WithHost(h string) Option         { return func(s *Server) { s.host = h } }
func WithPort(p int) Option            { return func(s *Server) { s.port = p } }
func WithTLS() Option                  { return func(s *Server) { s.tls = true } }
func WithTimeout(d time.Duration) Option { return func(s *Server) { s.timeout = d } }

func NewServer(opts ...Option) *Server {
    s := &Server{host: "localhost", port: 8080, tls: false, timeout: 30 * time.Second}
    for _, opt := range opts { opt(s) }
    return s
}

func (s *Server) String() string {
    return fmt.Sprintf("Server{host=%s port=%d tls=%v timeout=%s}", s.host, s.port, s.tls, s.timeout)
}

func main() {
    s := NewServer(WithHost("api.example.com"), WithPort(443), WithTLS())
    fmt.Println(s)
}
```

**E2. Generic Set.**

```go
package main
import "fmt"

type Set[T comparable] struct{ m map[T]struct{} }

func NewSet[T comparable](items ...T) *Set[T] {
    s := &Set[T]{m: make(map[T]struct{}, len(items))}
    for _, v := range items { s.Add(v) }
    return s
}
func (s *Set[T]) Add(v T)         { s.m[v] = struct{}{} }
func (s *Set[T]) Remove(v T)      { delete(s.m, v) }
func (s *Set[T]) Has(v T) bool    { _, ok := s.m[v]; return ok }
func (s *Set[T]) Len() int        { return len(s.m) }
func (s *Set[T]) Slice() []T {
    out := make([]T, 0, len(s.m))
    for k := range s.m { out = append(out, k) }
    return out
}
func (s *Set[T]) Union(o *Set[T]) *Set[T] {
    r := NewSet[T]()
    for k := range s.m { r.Add(k) }
    for k := range o.m { r.Add(k) }
    return r
}
func (s *Set[T]) Intersection(o *Set[T]) *Set[T] {
    r := NewSet[T]()
    for k := range s.m {
        if o.Has(k) { r.Add(k) }
    }
    return r
}
func main() {
    a := NewSet(1, 2, 3); b := NewSet(2, 3, 4)
    fmt.Println("union:", a.Union(b).Slice())
    fmt.Println("intersect:", a.Intersection(b).Slice())

    s1 := NewSet("go", "rust"); s2 := NewSet("go", "python")
    fmt.Println("intersect strings:", s1.Intersection(s2).Slice())
}
```

**E3. Errors.**

```go
package main
import (
    "errors"
    "fmt"
)

var ErrUserNotFound = errors.New("user not found")

type ValidationError struct{ Field, Message string }
func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation: field=%s msg=%s", e.Field, e.Message)
}

type User struct { ID int; Name string }

func GetUser(id int) (*User, error) {
    if id == 999 {
        return nil, ErrUserNotFound
    }
    if id < 0 {
        return nil, fmt.Errorf("repo.GetUser: %w",
            &ValidationError{Field: "id", Message: "must be non-negative"})
    }
    return &User{ID: id, Name: fmt.Sprintf("user-%d", id)}, nil
}

func main() {
    // Happy path
    u, err := GetUser(42)
    fmt.Println(u, err)

    // Sentinel
    _, err = GetUser(999)
    fmt.Println("is ErrUserNotFound:", errors.Is(err, ErrUserNotFound))

    // Typed
    _, err = GetUser(-1)
    var ve *ValidationError
    if errors.As(err, &ve) {
        fmt.Println("validation field:", ve.Field, "| full err:", err)
    }
}
```

</details>
---

## 📊 Self-grading rubric

* **90-100:** Senior mastered. You can review production Go.
* **75-89:** Senior solid. Re-do trap questions you missed.
* **60-74:** Borderline senior. Study weak areas; you're missing depth on internals.
* **<60:** Re-attempt the Junior paper first; you have gaps in fundamentals before tackling internals.
