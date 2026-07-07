# Spinoza Language Reference

Spinoza is DjeLab's math computation language, named after the philosopher — his *Ethics* derived everything as strict logical consequence from a small set of definitions, which is the same spirit as a language with no mutable state and exactly one way to repeat computation (recursion).

This page is written to teach Spinoza to an AI model (a user's own BYOK model, generating code for the DjeLab math tool) as well as to human contributors. It is also ingested into the semantic search index (source type `djelab-dsl-reference`) so a BYOK AI's `search_math_references` tool call can retrieve it directly.

See [[DjeLab Architecture and Specification|DjeLab-Architecture-and-Specification-V2]] (in the research folder, not yet a wiki page) for how this language fits into the overall system: a user's own AI generates Spinoza source text, which is reviewed and executed in a sandbox, with results graphed.

## Why Spinoza instead of arbitrary F#

Spinoza programs are **not** arbitrary F#. The language is a small, purpose-built grammar whose only vocabulary is pure mathematical computation. There is no expression form for file I/O, network access, reflection, or mutable state — these aren't blocked by a guardrail pass over generated code, they simply have no representation in the grammar, so the parser cannot produce them in the first place. The only way to repeat computation is recursion (`let rec`); there is no loop construct.

Because the language is *interpreted* rather than compiled, a Spinoza program can run directly inside the Blazor WebAssembly client with no dynamic compilation step — the interpreter itself is ordinary, statically-compiled F# code.

## Program structure

A Spinoza program is a single expression. Idiomatic programs are a chain of `let`/`let rec` bindings ending in a final expression to evaluate:

```
let a = 1 in
let b = 2 in
a + b
```

There is no statement/expression distinction and no semicolons — everything is an expression, and `let ... in ...` is how you sequence computation.

## Values

| Value | Example | Notes |
|---|---|---|
| Number | `3`, `3.14`, `-2.5` | All numbers are 64-bit floats. No separate int type. |
| Bool | `true`, `false` | |
| Vector | `[1, 2, 3]` | A 1-dimensional array. Elements can be any expression, including nested vectors, but there is no matrix/tensor type yet and no matrix-specific operators (no distinct matrix-multiply vs. element-wise syntax) — that is a planned extension, not yet built. Don't rely on `[[1,2],[3,4]]` behaving like a 2x2 matrix; today it is just a vector of vectors. |
| Function | `fun x -> x * x` | Functions are values — they can be passed as arguments, returned, and bound with `let`. |

There is no complex number type yet (also a planned extension).

There is no unit/void/nothing value. Every branch of an `if` — including a branch that just means "stop" or "done, nothing more to do" — must evaluate to a real Number, Bool, Vector, or Function. `if x > limit then () else ...` does not parse: `()` is not a value here. When a recursive loop needs to terminate, the terminal branch should return whatever the loop already returns on every other branch (e.g. the final `x`, or an accumulated Vector), not an empty placeholder.

## Grammar and operator precedence

From lowest to highest precedence:

1. `let` / `let rec` / `if` / `fun` (these wrap the rest of the expression to their right)
2. `||` (logical or, short-circuit, left-associative)
3. `&&` (logical and, short-circuit, left-associative)
4. `==` `!=` `<` `<=` `>` `>=` (comparison, non-associative — only one per expression at this level)
5. `+` `-` (left-associative)
6. `*` `/` `%` (left-associative)
7. `^` (power, **right**-associative: `2 ^ 3 ^ 0` means `2 ^ (3 ^ 0)`, which is `2`)
8. unary `-` and `not` (prefix)
9. function call `f(a, b)` and indexing `v[i]` (postfix, chainable: `matrix[i][j]`, `curry(x)(y)`)
10. parentheses `(...)`, vector literals `[a, b, c]`, numbers, booleans, identifiers

### `let` (non-recursive binding)

```
let name = valueExpr in bodyExpr
```

`valueExpr` cannot refer to `name` (use `let rec` if it needs to).

### `let rec` (recursive function binding)

```
let rec name param1 param2 ... = functionBodyExpr in bodyExpr
```

This is the **only** repetition mechanism in the language — there is no `while` or `for`. `functionBodyExpr` may call `name` (and must eventually stop calling it, or evaluation will hit the interpreter's step budget and fail with an error rather than hanging).

### `if` / `then` / `else`

```
if conditionExpr then thenExpr else elseExpr
```

Both branches are required. `conditionExpr` must evaluate to a bool.

### `fun` (lambda)

```
fun param1 param2 ... -> bodyExpr
```

Produces a function value. Combine with `let` to name it: `let square = fun x -> x * x in ...`.

### Function calls

```
f(arg1, arg2, ...)
```

Works uniformly for user-defined functions, `let rec` functions, and built-ins. Always use parentheses, even for a single argument: `sqrt(2)`, not `sqrt 2`.

### Vectors and indexing

```
[1, 2, 3]        -- a 3-element vector
v[0]             -- first element (0-indexed)
len(v)           -- element count
```

## Built-in functions

| Name | Arity | Description |
|---|---|---|
| `sin`, `cos`, `tan` | 1 | Trigonometric functions (radians) |
| `sqrt` | 1 | Square root |
| `abs` | 1 | Absolute value |
| `exp` | 1 | e^x |
| `ln` | 1 | Natural log |
| `floor`, `ceil` | 1 | Rounding |
| `min`, `max` | 2 | Minimum/maximum of two numbers |
| `atan2` | 2 | Two-argument arctangent |
| `len` | 1 | Vector element count |
| `emit` | 1 | Streams a point to a live chart; see below |
| `pi` | (constant, not a call) | 3.14159... |
| `e` | (constant, not a call) | 2.71828... |

There is no built-in `reduce`/`map`/`fold` over vectors yet — write a `let rec` helper (see the dot-product example below).

## Live plotting with `emit`

`emit(point)` is the one deliberate exception to "Spinoza has no side effects": when a program runs via the AI's run_simulation tool call, every `emit` call streams `point` out to the graph pane's live chart the instant it happens, while the rest of the program keeps running — a simulation traces out point by point instead of only showing a final answer. Programs run in a dedicated Web Worker (a second, independent .NET WASM runtime instance), so a long or non-terminating simulation blocks only its own worker, never the page. Repeated runs reuse the same graph pane rather than opening a new one each time.

`emit` returns its argument unchanged, so it composes inline without needing a sequencing construct; the common idiom is `let dummy = emit(...) in ...` to call it purely for the side effect.

`point` shapes, for line/scatter/bar/histogram chart types:
- A bare number — the pane auto-assigns an increasing x, this becomes y.
- A 2-vector `[x, y]` — one series, plotted directly.
- A vector with **more than 2 elements**, `[x, y1, y2, ..., yN]` — N separate series sharing one x-axis, each drawn as its own colored line/points with its own legend entry (`y1`, `y2`, ...). Use this whenever a step's result is naturally a vector of several related values (e.g. multiple coupled oscillators, several particles' positions). Keep the vector length consistent across every `emit` call in one program.

For the 3D chart types (`scatter3d`, `surface`), `point` is a 3-vector `[x, y, z]` (or, for `surface`, one full row of z values) — there is no multi-series form for 3D yet.

**Live sine wave** (2D line chart, one series):
```
let rec loop i =
    if i == 60 then i
    else (let dummy = emit([i, sin(i / 5)]) in loop(i + 1))
in loop(0)
```

**Two coupled oscillators, one chart, two colored lines** (2D line chart, multi-series):
```
let rec loop i =
    if i == 60 then i
    else (let dummy = emit([i, sin(i / 5), cos(i / 3)]) in loop(i + 1))
in loop(0)
```

**Live 3D helix** (scatter3d chart):
```
let rec loop i =
    if i == 60 then i
    else (let dummy = emit([cos(i / 4), sin(i / 4), i / 10]) in loop(i + 1))
in loop(0)
```

## Semantics notes

- `&&` and `||` short-circuit: the right-hand side is not evaluated if the left side already determines the result. This matters because the unevaluated side may reference something that would otherwise error.
- `==`/`!=` work structurally on numbers, bools, and vectors (recursively). Comparing two functions for equality is a runtime error, not `false` — functions are not comparable.
- Every evaluation has a bounded step budget (the reference implementation defaults to 1,000,000 reduction steps). A program that recurses without terminating fails with a clear "step budget exceeded" error rather than hanging the process. Write recursive functions with a base case that is actually reachable.
- Vector indexing out of range is a runtime error, not undefined behavior.
- Unbound variables are a runtime error at the point of use (`Unbound variable 'x'`), not a silent `null`/`undefined`.

## Worked examples

All of these have been executed against the reference implementation and produce the value shown.

**Quadratic formula:**
```
let a = 1 in let b = -3 in let c = 2 in
(-b + sqrt(b^2 - 4*a*c)) / (2*a)
```
`=> 2`

**Newton's method for √x** (recursion standing in for iteration):
```
let rec newton guess x n =
    if n == 0 then guess
    else newton((guess + x / guess) / 2, x, n - 1)
in newton(1, 2, 10)
```
`=> 1.414213562...`  (√2)

**Fibonacci:**
```
let rec fib n = if n < 2 then n else fib(n - 1) + fib(n - 2) in fib(15)
```
`=> 610`

**Vector dot product** (no built-in reduce, so written by hand):
```
let rec dot v w i acc =
    if i == len(v) then acc
    else dot(v, w, i + 1, acc + v[i] * w[i])
in dot([1, 2, 3], [4, 5, 6], 0, 0)
```
`=> 32`

**Higher-order functions:**
```
let twice = fun f x -> f(f(x)) in
let square = fun x -> x * x in
twice(square, 3)
```
`=> 81`

**Booleans with short-circuit:**
```
let isEven = fun n -> n % 2 == 0 in
isEven(4) && isEven(10)
```
`=> true`

## Common mistakes to avoid when generating Spinoza code

- Every `let`/`let rec` needs a matching `in` — there is no implicit statement termination.
- Function calls always need parentheses: `sin(x)`, not `sin x`.
- There is no `while`/`for` — express iteration as `let rec` with a base case.
- There is no matrix type or matrix-multiply operator yet — vectors are 1-D only.
- There is no complex number type yet.
- `^` is right-associative, unlike `+`/`-`/`*`/`/`.
- A program is one expression, not a sequence of top-level statements — everything nests inside the final `let ... in`.
- `emit` returns whatever you passed it, not a loop counter — `loop(emit([i, y]) + 1)` tries to add 1 to a vector and errors. Sequence it instead: `let dummy = emit([i, y]) in loop(i + 1)`.
- There is no `()`/unit value — a terminal `if` branch that means "stop" must still return a real value of the same kind every other branch returns, e.g. `if i == 60 then i else ...`, not `if i == 60 then () else ...`.

## Status

This reflects Spinoza as of its first implementation (arithmetic, booleans, vectors, `let`/`let rec`, lambdas, `if`, a small math built-in library). Planned next: native matrices/tensors, complex numbers, explicit dimensional operators (element-wise vs. matrix operations), and slicing. This page should be updated alongside those changes so it stays accurate for both human readers and AI retrieval.
