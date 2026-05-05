# Go Mastery in 30 Days — Topic Tree Roadmap

> **For:** Java/C# + Python/JS dev, complete Go beginner, 3-4 hrs/day
> **Outcome:** Crack Go interviews → ship production Go → portfolio
> **Mastery priority:** Concurrency internals → Performance → Observability → Microservices → gRPC → Network monitoring
> **Format:** Each topic has 3-4 levels of drill-down (concept → mechanism → edge cases → interview traps)

---

## Chapter Map

| # | Chapter                                 | Days  | Focus                                                            |
| - | --------------------------------------- | ----- | ---------------------------------------------------------------- |
| 1 | Foundations & Idiomatic Go              | 1-5   | Syntax, types, structs, interfaces, slices/maps internals        |
| 2 | Concurrency Internals                   | 6-11  | Goroutines, GMP, channels, sync, context, memory model, patterns |
| 3 | Performance & Low-Level                 | 12-15 | Escape analysis, GC, pprof, benchmarking, unsafe                 |
| 4 | Observability & Production              | 16-18 | slog, Prometheus, OpenTelemetry, pprof endpoints                 |
| 5 | Microservices & APIs                    | 19-20 | net/http, middleware, auth, graceful shutdown                    |
| 6 | gRPC + Protobuf + Network               | 21    | Protobuf, gRPC streaming, TCP/UDP, ICMP, SNMP                    |
| 7 | Capstone: Distributed Monitoring System | 22-30 | End-to-end mission-critical app                                  |

---

# Chapter 1 — Foundations & Idiomatic Go

**Days:** 1–5
**Goal:** Read/write idiomatic Go fluently. Internalize the type system, error model, and how slices/maps/interfaces actually work under the hood.

---

## 1.1 Toolchain & Module System

* **1.1.1** `go` command surface
  * `run`, `build`, `install`, `test`, `vet`, `fmt`, `mod`, `work`, `tool`
  * What each does internally (compile → link → execute path)
  * `go env` — `GOPATH`, `GOROOT`, `GOMODCACHE`, `GOOS`, `GOARCH`
  * **Drill:** What's the difference between `go run`, `go build`, `go install`?
  * **Drill:** Where does `go install` put the binary? How is that different from `go build`?
  * **Drill (trap):** Service takes 4s to start in prod, 200ms locally. Where do you look? *(answer: `init()` functions; `GODEBUG=inittrace=1`)*
* **1.1.2** Modules vs GOPATH (legacy)
  * `go.mod` structure: `module`, `go`, `require`, `replace`, `exclude`, `retract`
  * `go.sum` — what it stores, why it exists, when it's regenerated
  * Semantic import versioning (`/v2`, `/v3` path suffix rule)
  * `replace` directive use cases (local dev, fork, security patch)
  * **Drill:** Why does `go.mod` need a `go` directive line? *(language version, toolchain selection, lazy module loading boundary)*
  * **Drill:** What happens if `go.sum` is missing in CI? *(`-mod=mod` auto-regen vs `-mod=readonly` failure)*
  * **Drill (trap):** You forked a library and need a one-line patch. How do you ship without publishing your fork? *(`replace` to local path or your fork)*
* **1.1.3** Packages
  * One folder = one package, file-level `package <name>` declaration
  * `main` package vs library package
  * Visibility rule: `Capitalized` = exported, `lowercase` = package-private
  * `internal/` directory — enforced compile-time access boundary
  * `init()` functions — order, multiple per file, hidden side effects
  * **Drill:** What's the order of `init()` execution across packages? *(deps first, depth-first, then by file alphabetical, then `main`)*
  * **Drill:** Why is putting code in `internal/` different from just lowercasing names?
  * **Drill (trap):** Your package has `init()` registering a database driver. Test imports the package twice via different paths. Bug?
* **1.1.4** Build & toolchain features
  * Build tags / build constraints (`//go:build`)
  * Cross-compilation: `GOOS=linux GOARCH=arm64 go build`
  * Static vs dynamic linking; `CGO_ENABLED=0` implications
  * Embed directive: `//go:embed`
  * **Drill:** Why do most production Go binaries set `CGO_ENABLED=0`? *(static binary, scratch container, no glibc dep)*
  * **Drill (principal):** What's the cost of `CGO_ENABLED=1`? *(slower builds, libc dependency, goroutine-blocking syscalls because cgo calls don't park goroutines)*

---

## 1.2 Variables, Types, Zero Values

* **1.2.1** Declaration forms
  * `var x int`, `var x = 5`, `x := 5`, `const x = 5`
  * When `:=` is allowed (function scope only) vs `var` (anywhere)
  * Multiple assignment, blank identifier `_`
  * **Drill:** When does `x, err := foo()` work even though `err` is already declared? *(at least one new variable on LHS rule)*
  * **Drill (trap):** `x := 5` then `x := 6` in same scope — error or works?
* **1.2.2** The zero value philosophy
  * Every type has a zero value — no "undefined"
  * Zero values per type (memorize the table)
  * "Useful zero value" design pattern (e.g., `bytes.Buffer`, `sync.Mutex`)
  * **Drill:** Zero value of `int`, `string`, `[]int`, `map[string]int`, `chan int`, `*Foo`, `interface{}`, `struct{A int; B string}`?
  * **Drill (trap):** Is a `nil` slice the same as an empty slice? *(behaviorally yes for len/range/append, no for JSON marshaling and `== nil`)*
* **1.2.3** Numeric types
  * Sized: `int8/16/32/64`, `uint8/16/32/64`, `float32/64`
  * Unsized: `int`, `uint`, `uintptr` — platform-dependent width
  * `byte` = `uint8`, `rune` = `int32` (aliases)
  * No implicit conversion — always explicit cast
  * **Drill:** When use `int` vs `int64`? *(int = indices/counts; int64 = serialization, on-wire formats)*
  * **Drill:** What happens on integer overflow? *(silent wrap, no panic; use `math/bits` or check)*
  * **Drill (trap):** You return user IDs as `int64` to a JS frontend. What goes wrong? *(JS `Number.MAX_SAFE_INTEGER` = 2^53; serialize as string)*
* **1.2.4** Strings, bytes, runes
  * String = immutable byte sequence, UTF-8 by convention (NOT enforced)
  * `len(s)` = byte count, NOT character count
  * `s[i]` returns `byte`, NOT character
  * `for i, r := range s` — `i` is byte index, `r` is rune
  * `[]byte(s)` and `[]rune(s)` conversions — both copy
  * **Drill:** `len("héllo")` returns? *(6 — `é` is 2 bytes in UTF-8)*
  * **Drill:** How do you correctly count user-visible characters (graphemes)? *(`golang.org/x/text` or `rivo/uniseg`; `[]rune` not enough for emoji + combining marks)*
  * **Drill (principal):** Why are strings immutable? *(safe concurrent read, no copy needed for slicing, interning opportunities)*
* **1.2.5** Constants & `iota`
  * Typed vs untyped constants
  * Untyped constant flexibility (default type chosen at use)
  * `iota` mechanics: per-`const` block, increments per line, expressions allowed
  * Common patterns: bit flags (`1 << iota`), skip values with `_`
  * **Drill:** Difference between `const x = 5` and `const x int = 5`?
  * **Drill (trap):** `const ( a = iota; b; c = "hi"; d; e = iota )` — value of `e`? *(4 — iota counts lines regardless of skipped expressions)*
* **1.2.6** Type conversion vs type assertion
  * Conversion: `T(x)` — between compatible types, compile-checked
  * Assertion: `x.(T)` — only on interface values, runtime-checked
  * **Drill:** Why is `int(myString)` an error but `string(65)` works? *(string conversion from int returns the rune as UTF-8 — surprise!)*

---

## 1.3 Functions, Errors, Defer

* **1.3.1** Function fundamentals
  * First-class values, can be passed/returned/stored
  * Multiple return values
  * Named return values + naked `return`
  * Variadic params (`...int`) and spreading (`nums...`)
  * **Drill:** When are named returns useful? *(documenting, deferred mutation of return value, complex control flow)*
  * **Drill (trap):** Naked return in a 50-line function — readability cost?
* **1.3.2** Closures
  * Functions capturing variables from enclosing scope
  * Capture by reference, not value
  * Common bug: loop variable capture (pre-Go-1.22)
  * **Drill:** Pre-1.22, why do all goroutines in `for _, v := range s { go func(){use(v)}() }` see the same `v`? *(loop var was reused; fix: pass as arg or shadow)*
  * **Drill:** What changed in Go 1.22 for loop variables? *(per-iteration scope; old code may behave differently)*
* **1.3.3** Errors as values
  * `error` is just an interface: `type error interface { Error() string }`
  * Idiom: return `(value, error)`; check `if err != nil`
  * Sentinel errors: `var ErrNotFound = errors.New("...")`
  * Custom error types implementing `Error() string`
  * Wrapping with `fmt.Errorf("...: %w", err)`
  * Inspecting: `errors.Is` (sentinel), `errors.As` (typed), `errors.Unwrap`
  * **Drill:** Difference between `%w`, `%v`, `%s` for errors?
  * **Drill:** When use `errors.Is` vs `errors.As`? *(`Is` for sentinel comparison, `As` for typed extraction)*
  * **Drill (staff):** Should errors travel up wrapped or transformed? *(wrap at boundaries you don't own; transform when you cross trust boundaries — don't leak DB errors to API clients)*
  * **Drill (principal trap):** You have 5 layers each wrapping the error. The bottom one is `sql.ErrNoRows`. Caller does `errors.Is(err, sql.ErrNoRows)` — works? *(yes, `Is` walks the chain)*
* **1.3.4** Panic & recover
  * When the runtime panics: nil deref, index OOB, divide by zero, send on closed channel, type assertion failure (single-value form)
  * `panic(v)` — manual; `recover()` only inside `defer`
  * Panics cross goroutine boundaries — a panic in any goroutine kills the process
  * When to use panic in code: programmer error, package init invariants
  * **Drill:** Can you recover from a panic in a different goroutine? *(no — recover only catches panics in same goroutine)*
  * **Drill (trap):** HTTP handler panics — does the server crash? *(yes, unless `net/http` recovers — it does, but only for the request goroutine; still a problem if the panic was in a child goroutine spawned from the handler)*
  * **Drill (principal):** Difference between `panic` in Go and `throw` in Java? *(no checked exceptions; panic is for unrecoverable; recover is intentionally awkward to discourage use)*
* **1.3.5** Defer
  * LIFO ordering
  * Argument evaluation timing (at defer-statement, not at execution)
  * Deferred function can read/modify *named* return values
  * Cost: small but non-zero (open-coded defer optimization in Go 1.14+)
  * **Drill:** `for i := 0; i < 3; i++ { defer fmt.Println(i) }` prints? *(2 1 0)*
  * **Drill:** Same with `defer func(){ fmt.Println(i) }()`? *(pre-1.22: 3 3 3; post-1.22: 2 1 0)*
  * **Drill (staff):** When is defer NOT cheap? *(in a hot loop with millions of iterations; refactor into helper function)*
  * **Drill (trap):** `defer file.Close()` ignoring the close error — what bugs does this hide? *(silent data loss on flush failure; either log or use named return + defer assigning to it)*

---

## 1.4 Pointers, Structs, Methods

* **1.4.1** Pointers
  * `&x` (address-of), `*p` (dereference), `nil` zero value
  * No pointer arithmetic
  * Garbage-collected — escape analysis decides stack vs heap
  * When to use: avoid copying large structs, share mutable state, optional values
  * **Drill:** Why is `return &localVar` safe in Go but UB in C? *(escape analysis moves to heap)*
  * **Drill (staff):** Does taking an address always escape to heap? *(no — escape analysis can keep it on stack if pointer doesn't outlive the frame)*
* **1.4.2** Structs
  * Field declaration, named vs positional construction
  * Anonymous structs (one-off types)
  * Struct tags (string metadata, used by `encoding/json`, `database/sql`, etc.)
  * Comparable structs (all fields comparable → struct is comparable)
  * Empty struct `struct{}` — zero memory, used as set value or signal channel
  * Padding & alignment (covered deep in Chapter 3)
  * **Drill:** When are two structs equal with `==`? *(same type, all fields equal — IF all fields are comparable types)*
  * **Drill (trap):** `type S struct{ M map[string]int }` — can you compare two `S` with `==`? *(no — maps aren't comparable, makes the whole struct non-comparable)*
* **1.4.3** Methods
  * Defined outside struct: `func (r Receiver) Name() {...}`
  * Value receiver vs pointer receiver semantics
  * Auto address-taking when calling pointer method on addressable value
  * Method sets: `T` has methods with receiver `T`; `*T` has both
  * Methods on non-struct types (defined types like `type Celsius float64`)
  * **Drill:** When MUST you use pointer receiver? *(modify state, hold sync.Mutex, large struct — and consistency)*
  * **Drill (trap):** `m["k"].Increment()` where `Increment` has pointer receiver — error?  *(yes — map values aren't addressable)*
  * **Drill (staff):** Method set rule for interface satisfaction: does `T` satisfy an interface requiring `*T`-receiver methods? *(no — only `*T` does)*
  * **Drill (principal):** What happens internally on `c.Increment()` where `c` is a value and method has pointer receiver? *(compiler rewrites to `(&c).Increment()` — only if c is addressable)*
* **1.4.4** Composition via embedding
  * Embedded type — field declared with no name
  * Method & field promotion
  * Shadowing: outer type's method/field hides inner
  * Multiple embeddings — ambiguity errors at call site
  * Embedding pointer vs value
  * **Drill:** Is embedding inheritance? *(no — no virtual dispatch through embedded type; it's syntactic sugar for forwarding)*
  * **Drill (trap):** Two embedded types both have method `Foo()` — what happens? *(no error at type definition; error at call site if you call `outer.Foo()`)*
* **1.4.5** Constructors (or lack thereof)
  * No `new MyStruct()` — convention: `NewFoo(...) *Foo` or `NewFoo(...) (Foo, error)`
  * When to return value vs pointer
  * `new(T)` vs `&T{}` — both return `*T`, but `&T{}` allows field init
  * Functional options pattern (`option func(*T)`)
  * Builder pattern (less common in Go)
  * **Drill:** Why does Go avoid constructors? *(zero value should be usable when possible; explicit > implicit)*
  * **Drill (staff):** When is the functional options pattern preferred over a config struct? *(many optional knobs, backward compat without breaking API, fluent feel)*

---

## 1.5 Interfaces

* **1.5.1** Interface basics
  * Set of method signatures, no fields
  * Implicit satisfaction — no `implements` keyword (structural typing)
  * Tiny interface principle — `io.Reader`, `io.Writer` have one method each
  * Interface composition (`io.ReadWriter = Reader + Writer`)
  * **Drill:** Why does Go's stdlib have so many one-method interfaces? *(maximizes interop without coordination — any type satisfies just by having the method)*
* **1.5.2** Interface internals
  * Two-word value: `(itab, data)` for non-empty; `(*type, data)` for empty interface
  * `itab` = interface table; cached method dispatch info
  * Allocation: storing a value in an interface usually heap-allocates (unless value fits in pointer-size and is pointer-shaped)
  * Type assertion cost (hash table lookup on `itab`)
  * **Drill:** What does an interface value contain? *(type pointer + data pointer)*
  * **Drill (staff):** Cost of calling a method through an interface vs direct call? *(extra indirection, no inlining, can be 2-3x slower in tight loops)*
  * **Drill (principal):** When does converting a value to an interface NOT allocate? *(small types like single int CAN be optimized in some compiler versions, but generally assume allocation)*
* **1.5.3** The nil-interface trap (CRITICAL — most asked)
  * `var p *MyError = nil; var e error = p` → `e != nil` is TRUE
  * Why: interface stores `(type=*MyError, value=nil)` — non-nil type slot
  * Fix: return concrete `nil` literal, not a typed nil pointer
  * **Drill:** Walk through this code and explain output:
    ```go
    func f() error { var p *MyErr; return p }err := f(); fmt.Println(err == nil) // false
    ```
  * **Drill (trap):** How would you defend an API against this in production? *(linters: `nilerr`, `nilness`; or always return `error` literal nil; or named return)*
* **1.5.4** Empty interface & `any`
  * `interface{}` = `any` (alias since 1.18)
  * When acceptable: heterogeneous containers, reflection, generic-ish APIs (pre-generics)
  * When to avoid: anywhere a typed alternative works
  * **Drill:** Why prefer `any` over `interface{}` in new code? *(readability, signals intent, same type)*
* **1.5.5** Type assertions & type switches
  * `v, ok := x.(T)` — comma-ok safe form
  * `v := x.(T)` — single-value, panics on failure
  * `switch v := x.(type) { case T1: ...; case T2: ...; default: ... }`
  * Asserting on interface types (not just concrete)
  * **Drill:** Difference between assertion to concrete type vs assertion to interface type?
  * **Drill (trap):** `switch v := x.(type)` — inside `case nil`, what is the underlying type?
* **1.5.6** Generics (Go 1.18+)
  * Type parameters: `func Map[T, U any](s []T, f func(T) U) []U`
  * Constraints: `comparable`, `any`, custom interface with type sets
  * Type sets with `~` (underlying type): `~int | ~int64`
  * When to use: container types, algorithms over multiple types
  * When NOT to use: speculative future-proofing
  * Performance: monomorphization vs dictionary passing (Go uses GC-shape stenciling — partial monomorphization)
  * **Drill:** What does `~int` mean in a constraint? *(any type whose underlying type is `int`, including defined types)*
  * **Drill (staff):** Performance of generic code vs interface-based code? *(generics avoid the interface-call overhead in many cases; not always faster — depends on GC shape)*
  * **Drill (principal):** Why does Go use GC-shape stenciling instead of full monomorphization (like C++ templates) or full dictionary passing (like Java)? *(binary size vs perf tradeoff; details: types with same GC shape share generated code)*

---

## 1.6 Slices Deep Dive

* **1.6.1** Slice header structure
  * Three words: `(ptr, len, cap)`
  * `make([]T, len, cap)`, `[]T{...}`, `s[a:b:c]` (full-slice expression)
  * `len(s)` vs `cap(s)`
  * **Drill:** What's in a slice header? Sizes? *(24 bytes on 64-bit: ptr 8 + len 8 + cap 8)*
* **1.6.2** Append mechanics
  * When `append` reuses backing array (cap room available)
  * When it reallocates (cap exhausted)
  * Growth strategy: roughly 2× under 256 cap, ~1.25× above (varies by version, Go 1.18+ tweaks)
  * Returns new slice header — must reassign: `s = append(s, x)`
  * **Drill:** Why must you reassign `append`'s return value?
  * **Drill (trap):** `append` to slice passed as parameter — does caller's slice change? *(only if cap had room; otherwise caller still sees old length — classic bug)*
  * **Drill (staff):** Pre-size your slice with `make([]T, 0, expectedCap)` — why does it matter? *(avoids realloc + copy; reduces GC pressure)*
* **1.6.3** Slicing and aliasing
  * `b := a[i:j]` — shares backing array with `a`
  * Modifying `b` may modify `a` (and vice versa)
  * Three-index slicing `a[i:j:k]` to limit cap and prevent stomping
  * **Drill:** `a := []int{1,2,3,4,5}; b := a[1:3]; b = append(b, 99)` — what's `a`? *(`[1 2 3 99 5]`)*
  * **Drill (staff):** Memory leak from sub-slicing — what's the scenario? *(big slice, sub-slice 10 bytes, big slice would-be GC'd but sub-slice keeps backing alive — fix: `copy` to new slice)*
* **1.6.4** Copying & deep ops
  * `copy(dst, src)` — element copy, returns count
  * `slices.Clone` (Go 1.21+) — independent copy
  * **Drill:** `copy(dst, src)` when `dst` is shorter — what happens? *(copies `min(len(dst), len(src))`)*
* **1.6.5** nil slice vs empty slice
  * `var s []int` (nil) vs `s := []int{}` (empty)
  * `len`, `cap`, `range`, `append` all behave the same
  * JSON marshaling: nil → `null`, empty → `[]`
  * **Drill:** When does the distinction matter? *(JSON; `== nil` checks; reflect)*

---

## 1.7 Maps Deep Dive

* **1.7.1** Map fundamentals
  * Hash table, randomized iteration order (intentional)
  * `make(map[K]V)`, `map[K]V{...}` literal
  * `m[k] = v`, `delete(m, k)`, `v, ok := m[k]`
  * Key constraint: must be `comparable` (no slices, maps, funcs as keys)
  * **Drill:** Why is iteration order randomized? *(prevent users from depending on order — Go is opinionated; also some collision-resistance)*
* **1.7.2** Map internals
  * Buckets, top-hash bytes, overflow buckets
  * Incremental growth (resize spread across operations)
  * Memory: ~50 bytes per entry overhead (rough)
  * **Drill:** What happens on map growth? *(allocate 2× buckets, gradually rehash on subsequent ops; "rehash all at once" would cause latency spikes)*
* **1.7.3** nil map behavior
  * Read from nil map: zero value, no panic
  * Write to nil map: panic
  * `len(nil_map)` = 0
  * **Drill:** `var m map[string]int; m["k"] = 1` — what happens? *(panic — nil map can't be written)*
* **1.7.4** Concurrency
  * Maps are NOT safe for concurrent read+write
  * Detection: runtime detects concurrent access (often) and crashes with "concurrent map read and map write"
  * Solutions: `sync.RWMutex` + map, `sync.Map`, sharded maps
  * `sync.Map` use case: write-once-read-many (caches); bad for write-heavy
  * **Drill:** Why isn't `sync.Map` the default? *(slower for general workloads; specialized for two patterns: append-only growing, hot-key disjoint sets)*
  * **Drill (staff):** Sharded map design for high-concurrency writes? *(N mutexes, hash key to shard index, lock just that shard)*
* **1.7.5** Map key edge cases
  * `NaN` keys: `m[math.NaN()] = 1; m[math.NaN()]` returns zero value (NaN ≠ NaN)
  * Struct keys: must have all comparable fields
  * **Drill (trap):** Using `math.NaN()` as a map key — what's the bug? *(can insert but never retrieve; use only for "leaks")*

---

## 1.8 Idiomatic Go Conventions

* **1.8.1** Naming
  * Short names for short scopes (`i`, `r`, `b`)
  * `MixedCaps`, not `mixed_caps`
  * Package names: short, lowercase, no underscores, no `util`/`common`
  * Acronyms: `URL`, `ID`, `HTTP` — keep all-caps when exported (`UserID`, not `UserId`)
  * Receiver names: 1-2 letters, consistent across all methods of a type
  * **Drill:** Why is `util` a bad package name?
* **1.8.2** Error handling style
  * One `if err != nil` per call — don't pyramid
  * Wrap with context at boundaries: `fmt.Errorf("loading config: %w", err)`
  * Don't log AND return — caller decides
  * Sentinel errors at package level: `var ErrFoo = errors.New("...")`
* **1.8.3** Comments & docs
  * Doc comment starts with the identifier name
  * `// Package foo does X.` on package-level
  * `go doc` reads these — your IDE does too
* **1.8.4** Project layout
  * `cmd/<binary>/main.go` for executables
  * `internal/` for code only this module uses
  * `pkg/` (debated — many avoid it)
  * Flat for small projects; structured for large
* **1.8.5** Anti-patterns to recognize early
  * Stuttering: `package user; type User struct{...}` → `user.User` (consider `user.Account` or just `User` if module only has one)
  * Empty interfaces in APIs (loses type safety)
  * Returning concrete types where interface would do (only at consumption boundary; at production boundary return concrete — "accept interfaces, return structs")
  * Channels as parameters when callbacks suffice
  * **Drill (staff):** What's "accept interfaces, return concrete types" and why? *(consumer flexibility + API clarity; lets callers swap implementations but doesn't lock you into hiding fields)*

---

## Chapter 1 Hands-on (spread across 5 days)

* **Day 1:** Toolchain — install, `go mod init`, `hello world`, explore `go doc`, break unused-import rule
* **Day 2:** Type playground — every numeric type, string ↔ rune ↔ byte, `iota` enum
* **Day 3:** Calculator with custom errors, `errors.Is`/`As`, defer ordering experiments, retry helper
* **Day 4:** Stack with methods, value vs pointer receiver demo, embedding-based logger
* **Day 5:** `Notifier` interface with multiple impls, custom `io.Reader`, slice-aliasing demos, generic `Set[T]`

## Chapter 1 Capstone Mini-project

**`cli-tasks`** — CLI todo manager

* Commands: `add`, `list`, `done`, `delete`
* JSON file persistence at `~/.tasks.json`
* Storage interface (file impl + in-memory impl) — proves interface understanding
* Custom error types with wrapping
* ~200 LOC, ~3 hrs
* **Pass criteria:** Build it without consulting examples → ready for Chapter 2

---

## Chapter 1 — Mastery Levels (Junior → Senior → Staff)

> Use this as a self-tracking checklist. At each level, you should be able to answer, code, and explain everything below  **without notes** .
> A topic is "mastered at level X" only when you can both **explain it to someone else** AND  **debug a related production issue** .

### 🟢 Junior Level — "I can write working Go code"

**Depth target:** Surface mechanics. Knows *what* and  *how* , not  *why* .

| Topic          | What to track                                                                                 |
| -------------- | --------------------------------------------------------------------------------------------- |
| 1.1 Toolchain  | Run/build/install a module; create a `go.mod`; understand package vs module                 |
| 1.2 Types      | Declare variables 4 ways; recall zero values for basic types; explicit type conversion        |
| 1.2 Strings    | Know `len(s)`is bytes; difference between `byte`and `rune`(definition only)             |
| 1.3 Functions  | Multiple returns; basic `if err != nil`pattern; variadic params                             |
| 1.3 Errors     | Use `errors.New`,`fmt.Errorf`; check errors with `if err != nil`; basic sentinel errors |
| 1.3 Defer      | LIFO ordering; use for `Close()`cleanup                                                     |
| 1.4 Pointers   | `&x`,`*p`, when to take address                                                           |
| 1.4 Structs    | Define struct, access fields, named-field construction                                        |
| 1.4 Methods    | Define method, call method, basic value vs pointer receiver                                   |
| 1.5 Interfaces | Define interface, satisfy implicitly, call interface methods                                  |
| 1.5 `any`    | Use `any`for heterogeneous params, basic type assertion `v.(T)`                           |
| 1.6 Slices     | `make`,`append`,`len/cap`, basic slicing `s[a:b]`                                     |
| 1.7 Maps       | `make`, set/get/delete, comma-ok idiom                                                      |
| 1.8 Idioms     | Capitalization = visibility; basic naming (camelCase vs MixedCaps)                            |

**Junior is "done" when:** You can build the `cli-tasks` mini-project end-to-end without copying examples.

---

### 🟡 Senior Level — "I can ship production Go and review others' code"

**Depth target:** Mechanism + idioms + common pitfalls. Knows  *why* , can spot bad code in PRs.

| Topic                  | What to track (in addition to Junior)                                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.1 Toolchain          | `go.mod`directives (`replace`,`exclude`,`retract`);`go.sum`purpose; semantic import versioning;`internal/`boundary;`init()`ordering    |
| 1.1 Build              | Build tags; cross-compile (`GOOS`/`GOARCH`);`CGO_ENABLED=0`and why;`go:embed`                                                                |
| 1.2 Types              | Untyped vs typed constants;`iota`patterns (bit flags, skip with `_`); when to choose `int`vs sized variants; integer overflow is silent        |
| 1.2 Strings            | Indexing returns bytes;`for range`returns runes with byte index;`[]byte`vs `[]rune`cost (both copy); UTF-8 vs grapheme distinction             |
| 1.3 Errors             | `%w`wrapping;`errors.Is`vs `errors.As`; custom error types; sentinel design;**don't log + return**                                       |
| 1.3 Defer              | Argument evaluation timing; modify named returns from defer; defer in loop = leak risk                                                               |
| 1.3 Panic              | When to panic (programmer error, init invariants);`recover`only in `defer`; panics cross goroutine = process death                               |
| 1.4 Pointers           | Escape analysis basics (return-of-local-pointer is safe); when pointer receiver is*required*(mutex-bearing structs, large structs)                 |
| 1.4 Structs            | Comparable rules (all fields comparable → struct comparable); struct tags for JSON/DB;`struct{}`for sets and signal channels                      |
| 1.4 Methods            | Method sets:`T`vs `*T`; auto-addressing rules; map values not addressable trap; consistency rule (all methods same receiver kind)                |
| 1.4 Composition        | Embedding ≠ inheritance; method/field promotion; shadowing; ambiguity errors                                                                        |
| 1.4 Constructors       | `NewFoo`convention; functional options pattern; "accept interfaces, return structs"                                                                |
| 1.5 Interfaces         | Tiny-interface principle; interface composition;`accept interfaces, return structs`rationale                                                       |
| 1.5 Nil-interface trap | Recognize the pattern; know the fix; can explain to a junior                                                                                         |
| 1.5 Type assertions    | Comma-ok form; type switches; assertion to interface types                                                                                           |
| 1.5 Generics           | Basic type parameters;`comparable`constraint;`~T`underlying-type constraint; when NOT to use generics                                            |
| 1.6 Slices             | Header structure (ptr/len/cap);`append`reuse vs realloc; aliasing through sub-slicing; three-index slicing `[i:j:k]`; pre-sizing for performance |
| 1.6 Slices             | Memory leak from sub-slicing big slice;`slices.Clone`for independence                                                                              |
| 1.7 Maps               | Iteration randomization rationale;`nil`map read vs write behavior; concurrent access detection panic;`sync.RWMutex+map`vs `sync.Map`choice     |
| 1.7 Maps               | Comparable key requirement; struct keys                                                                                                              |
| 1.8 Idioms             | Stuttering avoidance; package naming (no `util`); doc comment conventions; project layout (`cmd/`,`internal/`); receiver naming consistency    |

**Senior is "done" when:** You can review a Go PR and identify: a slice aliasing bug, a nil-interface return, a missing `%w`, a defer in a loop, a non-addressable map-value method call.

---

### 🔴 Staff Level — "I own systems, set standards, debug production"

**Depth target:** Internals + tradeoffs + cross-system implications. Knows *why* the design exists, can defend or override defaults with data.

| Topic             | What to track (in addition to Senior)                                                                                                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.1 Toolchain     | Lazy module loading; minimum version selection (MVS); module graph pruning;`vendor/`tradeoffs; reproducible builds (`-trimpath`,`-buildvcs`);`GODEBUG`flags (`inittrace`,`gctrace`)                                       |
| 1.1 Build         | Linker flags (`-ldflags "-s -w"`); position-independent executables (PIE);`buildmode=plugin`and why it's avoided; cgo cost (goroutine parking, build complexity, startup overhead)                                                |
| 1.2 Types         | Underlying-type rules and named types; defined types vs type aliases (`type X = Y`vs `type X Y`); compiler-generated vs runtime-resolved type info                                                                                |
| 1.2 Strings       | String header layout (ptr + len, no cap); string interning impossibility in Go; copy-on-conversion cost in hot paths;`unsafe.String`/`unsafe.StringData`(1.20+) for zero-copy                                                     |
| 1.3 Errors        | Error design across service boundaries (don't leak DB errors to clients); structured errors with stack traces (`pkg/errors`,`cockroachdb/errors`); error budgeting in distributed systems                                         |
| 1.3 Defer         | Open-coded defer optimization (1.14+); when defer is inlined vs deferproc; cost comparison in tight loops; defer + named returns in API design                                                                                        |
| 1.3 Panic         | Panic propagation across goroutines (it doesn't — and that's why each goroutine needs its own recover);`runtime.Goexit`vs panic; when*libraries*should never panic                                                               |
| 1.4 Pointers      | Escape analysis decision tree (`-gcflags="-m -m"`); stack growth (segmented → contiguous, 1.3+); pointer write barriers and how they interact with GC; pointer vs value tradeoff at scale                                          |
| 1.4 Structs       | Field ordering for padding minimization (Chapter 3 preview); struct-of-arrays vs array-of-structs (cache locality); zero-size types optimization                                                                                      |
| 1.4 Methods       | Method values vs method expressions; bound method allocation; interface method call cost vs direct call (cost in benchmarks: ~2-3ns extra)                                                                                            |
| 1.4 Composition   | Diamond-like ambiguity resolution; embedded interface satisfaction; design tradeoff: embedding vs explicit forwarding                                                                                                                 |
| 1.5 Interfaces    | `itab`caching; interface conversion allocation rules (when does boxing allocate?); empty interface (`eface`) vs non-empty (`iface`) layout; cost of `interface{}`in hot paths                                                 |
| 1.5 Nil-interface | Linter design (`nilness`,`nilerr`); API design that makes the trap impossible (return `error`, not `*MyError`); when codebase-wide tools fail                                                                                 |
| 1.5 Generics      | GC-shape stenciling internals; when generics are slower than interfaces (and vice versa); binary size impact; constraint design for libraries                                                                                         |
| 1.6 Slices        | Growth-factor changes across Go versions (pre-1.18: 2×, post-1.18: variable); when realloc dominates; arena-style allocation patterns; slice-as-stack pattern                                                                        |
| 1.6 Slices        | Memory leak diagnosis with pprof heap profile;`runtime.KeepAlive`use cases; unsafe slice header manipulation                                                                                                                        |
| 1.7 Maps          | Bucket-overflow chain pathology; map churn and GC pressure; sharded map design (N=runtime.NumCPU(), key-hashed); when to abandon maps for sorted slice (small N, cache locality wins)                                                 |
| 1.7 Maps          | `sync.Map`internals (read map + dirty map + misses counter); when sharded mutex map outperforms `sync.Map`; LRU/LFU cache library choices (`hashicorp/golang-lru`,`dgraph-io/ristretto`)                                      |
| 1.8 Idioms        | API design philosophy (Hyrum's Law, backward compat); deprecation patterns (`Deprecated:`doc comment); module versioning strategy for breaking changes; setting team standards (gofmt, golangci-lint config, code-review checklist) |

**Staff is "done" when:** You can:

* Walk through what the Go compiler does to a 10-line program (parse → typecheck → SSA → escape analysis → codegen → link)
* Diagnose a memory leak in a production service from a pprof heap profile
* Defend or override every default in `go.mod`, `golangci-lint.yaml`, and a build pipeline with concrete reasoning
* Mentor a senior through the nil-interface trap, slice aliasing bug, and method-set rules in 5 minutes each

---

*End of Chapter 1. Reply "go" to deep-fill Chapter 2 (Concurrency Internals — your top priority).*
