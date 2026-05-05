# Chapter 1 — JUNIOR LEVEL Exam Paper

> **Duration:** 3 hours
> **Total marks:** 100
> **Coverage:** Chapter 1 only (Foundations & Idiomatic Go)
> **Calculator/IDE:** Pen-and-paper preferred. For programming questions, write code by hand or in a plain editor without auto-complete.
> **Pass mark:** 70/100

## Section breakdown

| Section         | Type                               | Questions    | Marks         | Suggested time    |
| --------------- | ---------------------------------- | ------------ | ------------- | ----------------- |
| A               | MCQ                                | 20           | 20            | 25 min            |
| B               | Fill-in-the-blank / One-liner      | 10           | 10            | 15 min            |
| C               | Short descriptive (2-4 lines each) | 8            | 24            | 40 min            |
| D               | Predict-the-output                 | 6            | 18            | 30 min            |
| E               | Programming (write code)           | 4            | 28            | 60 min            |
| **Total** | —                                 | **48** | **100** | **170 min** |

> 10 minutes buffer for review.

---

## Section A — Multiple Choice (20 × 1 = 20 marks)

*Choose the single best answer.*

**A1.** What does `go run main.go` do?

* (a) Compiles and runs, leaving a binary in the current directory
* (b) Compiles to a temporary location, runs, then deletes the binary
* (c) Interprets the file line by line
* (d) Sends the file to a Go server for remote execution

**A2.** Which of the following is the zero value of a `string` in Go?

* (a) `nil`
* (b) `"null"`
* (c) `""`
* (d) `" "`

**A3.** Which declaration is invalid at the package level (outside any function)?

* (a) `var x int = 5`
* (b) `var x = 5`
* (c) `x := 5`
* (d) `const x = 5`

**A4.** What is the result of `len("héllo")`?

* (a) 5
* (b) 6
* (c) 7
* (d) 4

**A5.** Which keyword is used to release resources at the end of a function?

* (a) `finally`
* (b) `cleanup`
* (c) `defer`
* (d) `release`

**A6.** Which of these is NOT a valid Go basic type?

* (a) `int8`
* (b) `float32`
* (c) `char`
* (d) `bool`

**A7.** What does `:=` do in Go?

* (a) Comparison
* (b) Short variable declaration with type inference
* (c) Assignment to an existing variable only
* (d) Pointer dereference

**A8.** A struct field starting with a lowercase letter is:

* (a) A compilation error
* (b) Exported (public)
* (c) Unexported (package-private)
* (d) Constant

**A9.** Which is the correct way to check if a key exists in a map `m`?

* (a) `if m[key] != nil { ... }`
* (b) `if v, ok := m[key]; ok { ... }`
* (c) `if m.has(key) { ... }`
* (d) `if exists(m, key) { ... }`

**A10.** Which of these correctly defines an interface?

* (a) `interface Foo { Bar() }`
* (b) `type Foo interface { Bar() }`
* (c) `class Foo implements Bar`
* (d) `type Foo = interface Bar()`

**A11.** Which command formats Go code?

* (a) `go format`
* (b) `go fmt`
* (c) `go pretty`
* (d) `go indent`

**A12.** What is `nil` for the type `[]int`?

* (a) An empty slice with len=0 and cap=0
* (b) Same as `[]int{}`
* (c) A slice with no underlying array; `len` and `cap` are 0
* (d) A panic if accessed

**A13.** Which of these is the idiomatic way to handle errors?

* (a) `try { ... } catch { ... }`
* (b) `if err != nil { return err }`
* (c) `throw err`
* (d) `panic(err)` and recover at top

**A14.** What does `defer` do?

* (a) Runs the function immediately, then returns
* (b) Schedules a function to run when the surrounding function returns
* (c) Skips the function call
* (d) Calls the function in a new goroutine

**A15.** What is `iota` used for?

* (a) Iterating over a slice
* (b) Generating successive integer constants in a `const` block
* (c) Importing packages
* (d) Type assertion

**A16.** Which package contains `Println`?

* (a) `os`
* (b) `io`
* (c) `fmt`
* (d) `print`

**A17.** What does `s := []int{1,2,3}; s = append(s, 4)` do?

* (a) Modifies `s` in place; no reassignment needed
* (b) Returns a new slice that may or may not share backing with the original; reassignment is required
* (c) Always allocates a new backing array
* (d) Compile error

**A18.** Which is true about Go interfaces?

* (a) A type must explicitly declare `implements` to satisfy an interface
* (b) Interfaces are satisfied implicitly by having the right methods
* (c) Interfaces require inheritance
* (d) Only structs can satisfy interfaces

**A19.** What does the `_` (underscore) identifier mean?

* (a) Private variable
* (b) Constant
* (c) Blank identifier — discards a value
* (d) Pointer to nothing

**A20.** Which is the entry point of a Go executable?

* (a) `func init()` in `package main`
* (b) `func start()` in any package
* (c) `func main()` in `package main`
* (d) `func Main()` in `package Main`

---

## Section B — Fill in the blank / one-liner (10 × 1 = 10 marks)

**B1.** The keyword to declare a constant is __________.

**B2.** To convert an `int` to a `float64`, you write __________.

**B3.** The zero value of a pointer is __________.

**B4.** A `byte` is an alias for the type __________.

**B5.** A `rune` is an alias for the type __________.

**B6.** To delete a key from a map `m`, call __________.

**B7.** To declare a function that returns two values (an `int` and an `error`), the signature looks like `func foo() __________`.

**B8.** The command to initialize a new module called `myapp` is __________.

**B9.** To wrap an error with context, use the format verb __________.

**B10.** The shortest way to allocate a slice of 5 ints, all initialized to zero, is `s := __________`.

---

## Section C — Short descriptive (8 × 3 = 24 marks)

*Answer in 2-4 lines each.*

**C1. (3 marks)** What is the difference between a *package* and a *module* in Go?

**C2. (3 marks)** Why does Go require explicit type conversion between numeric types? Give one example of a situation it prevents.

**C3. (3 marks)** Explain what the following code prints and why:

```go
for i := 0; i < 3; i++ {
    defer fmt.Println(i)
}
```

**C4. (3 marks)** What is the difference between `errors.New("not found")` and `fmt.Errorf("user %d not found", id)`?

**C5. (3 marks)** Explain what a "method receiver" is in Go and give an example with both a value receiver and a pointer receiver.

**C6. (3 marks)** What does it mean that "a Go interface is satisfied implicitly"? Compare briefly to Java.

**C7. (3 marks)** What is the difference between `s[i]` (where `s` is a string) and the `r` in `for _, r := range s`?

**C8. (3 marks)** Why is reading from a `nil` map allowed but writing to it causes a panic?

---

## Section D — Predict the output (6 × 3 = 18 marks)

*Write the exact output. If the code doesn't compile, write "compile error" and explain in one line.*

**D1. (3 marks)**

```go
func main() {
    var s string
    var i int
    var f float64
    fmt.Printf("[%s] [%d] [%f]\n", s, i, f)
}
```

**D2. (3 marks)**

```go
func main() {
    s := []int{1, 2, 3}
    s = append(s, 4, 5)
    fmt.Println(len(s), cap(s) >= 5)
}
```

**D3. (3 marks)**

```go
func main() {
    a := 10
    b := &a
    *b = 20
    fmt.Println(a)
}
```

**D4. (3 marks)**

```go
func main() {
    m := map[string]int{}
    v := m["missing"]
    fmt.Println(v)
}
```

**D5. (3 marks)**

```go
func main() {
    defer fmt.Println("A")
    defer fmt.Println("B")
    fmt.Println("C")
}
```

**D6. (3 marks)**

```go
func main() {
    x := 5
    var y int = x
    fmt.Println(y)
    var z float64 = x  // <-- look at this line
    fmt.Println(z)
}
```

---

## Section E — Programming (4 questions, 28 marks)

*Write working Go code. State assumptions if any.*

**E1. (5 marks) FizzBuzz**
Write a program that prints numbers from 1 to 30, but:

* For multiples of 3, print "Fizz" instead
* For multiples of 5, print "Buzz" instead
* For multiples of both, print "FizzBuzz"

**E2. (7 marks) Word Counter**
Write a function `wordCount(s string) map[string]int` that takes a sentence and returns a map of each word to the number of times it appears. Words are separated by spaces. Demonstrate it in `main` with the sentence `"the quick brown fox jumps over the lazy dog the fox"`.

**E3. (8 marks) Simple Calculator with errors**
Write a function `divide(a, b float64) (float64, error)` that:

* Returns the result of `a / b`
* Returns an error if `b == 0`
* The error message should be `"divide by zero"`

In `main`, call it twice — once with valid inputs, once with `b=0` — and print the result or the error.

**E4. (8 marks) Stack with struct + methods**
Define a struct `Stack` that holds a slice of `int`. Add three methods:

* `Push(v int)` — adds to the top
* `Pop() (int, bool)` — removes and returns the top; returns `(0, false)` if empty
* `Len() int` — returns the number of elements

Demonstrate it in `main`: push 1, 2, 3, then pop everything, printing each popped value.

---

## ⏰ End of paper. Time check before submission:

* Did you label every answer with its question number?
* Section A: 20 answers?
* Section E code: does it compile in your head?

---

# ✅ ANSWER KEY (do not peek before attempting)

<details>
<summary>Click only after writing all answers</summary>
### Section A

A1: **b** | A2: **c** | A3: **c** (`:=` only inside functions) | A4: **b** (`é` is 2 bytes UTF-8) | A5: **c** | A6: **c** (no `char`; use `byte` or `rune`) | A7: **b** | A8: **c** | A9: **b** | A10: **b** | A11: **b** | A12: **c** | A13: **b** | A14: **b** | A15: **b** | A16: **c** | A17: **b** | A18: **b** | A19: **c** | A20: **c**

### Section B

B1: `const`
B2: `float64(x)`
B3: `nil`
B4: `uint8`
B5: `int32`
B6: `delete(m, key)`
B7: `(int, error)`
B8: `go mod init myapp`
B9: `%w`
B10: `make([]int, 5)`

### Section C

C1: A *package* is a folder of `.go` files sharing a namespace. A *module* is a versioned collection of packages defined by a `go.mod` file. A module can contain many packages.
C2: Prevents silent precision loss / unintended conversions. E.g., `i := 5; f := i + 1.0` would compile in some languages but fails in Go — forces the dev to think about the conversion.
C3: Prints `2`, `1`, `0` (each on its own line). Defers run in LIFO order; arguments are evaluated at defer time, so each captures the current `i`.
C4: `errors.New` makes a static error with a fixed message. `fmt.Errorf` formats a message dynamically (and supports `%w` for wrapping another error).
C5: A method receiver is the variable bound to the type the method belongs to.

```go
func (c Counter) Get() int { return c.n }       // value receiver
func (c *Counter) Inc()    { c.n++ }              // pointer receiver
```

C6: A type satisfies a Go interface just by having methods with the right signatures — no `implements` keyword. In Java you must explicitly declare `class X implements Y`.
C7: `s[i]` returns a single `byte` (`uint8`). `r` from `range` is a `rune` (`int32`) — a full Unicode code point. They differ for non-ASCII strings.
C8: Reading a nil map returns the zero value (the lookup machinery handles nil safely). Writing requires bucket allocation; a nil map has no buckets, so the runtime panics rather than silently silently dropping the write.

### Section D

D1: `[] [0] [0.000000]`
D2: `5 true`
D3: `20`
D4: `0`
D5: `C\nB\nA` (C first, then deferred B and A in LIFO)
D6: Compile error on line `var z float64 = x` — no implicit conversion from `int` to `float64`.

### Section E

**E1.**

```go
package main
import "fmt"
func main() {
    for i := 1; i <= 30; i++ {
        switch {
        case i%15 == 0: fmt.Println("FizzBuzz")
        case i%3 == 0:  fmt.Println("Fizz")
        case i%5 == 0:  fmt.Println("Buzz")
        default:        fmt.Println(i)
        }
    }
}
```

**E2.**

```go
package main
import (
    "fmt"
    "strings"
)
func wordCount(s string) map[string]int {
    counts := map[string]int{}
    for _, w := range strings.Fields(s) {
        counts[w]++
    }
    return counts
}
func main() {
    fmt.Println(wordCount("the quick brown fox jumps over the lazy dog the fox"))
}
```

**E3.**

```go
package main
import (
    "errors"
    "fmt"
)
func divide(a, b float64) (float64, error) {
    if b == 0 { return 0, errors.New("divide by zero") }
    return a / b, nil
}
func main() {
    if r, err := divide(10, 2); err != nil { fmt.Println(err) } else { fmt.Println(r) }
    if r, err := divide(10, 0); err != nil { fmt.Println(err) } else { fmt.Println(r) }
}
```

**E4.**

```go
package main
import "fmt"

type Stack struct{ items []int }
func (s *Stack) Push(v int) { s.items = append(s.items, v) }
func (s *Stack) Pop() (int, bool) {
    if len(s.items) == 0 { return 0, false }
    n := len(s.items) - 1
    v := s.items[n]
    s.items = s.items[:n]
    return v, true
}
func (s *Stack) Len() int { return len(s.items) }

func main() {
    s := &Stack{}
    s.Push(1); s.Push(2); s.Push(3)
    for s.Len() > 0 {
        v, _ := s.Pop()
        fmt.Println(v)
    }
}
```

</details>
---

## 📊 Self-grading rubric

* **90-100:** Junior mastered. Move to senior-level prep.
* **75-89:** Junior solid. Review weak section, then move on.
* **60-74:** Borderline. Re-do failed sections, study the topic, retry in 3 days.
* **<60:** Need to revisit Chapter 1 from the start.
