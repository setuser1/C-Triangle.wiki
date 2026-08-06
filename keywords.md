# C Triangle Keyword Reference

<p align="center">
  <img src="../assets/logo.png" alt="C△ Logo" width="120"/>
</p>

> **Source of truth**: <https://hypotenuse.mintlify.app> supersedes this wiki. When this wiki conflicts with the Mintlify docs, the Mintlify docs win.
>
> Some keywords listed below are designed but not yet implemented. See [Compiler Status](https://hypotenuse.mintlify.app/reference/compiler-status).

---

## Type Keywords

| Keyword | Description | Status |
|---------|-------------|--------|
| `int` | Signed integer | Implemented |
| `char` | Single character / byte | Implemented |
| `float` | Single-precision float | Implemented |
| `double` | Double-precision float | Implemented |
| `void` | No type / no return | Implemented |
| `short` | Short integer | Implemented |
| `long` | Long integer | Implemented |
| `signed` | Explicitly signed integer | Implemented |
| `unsigned` | Unsigned integer | Implemented |
| `string` | First-class string type | Implemented |
| `auto` | Dynamic / inferred type | Not implemented |
| `dynam` | Dynamic array | Implemented |
| `tuple` | Dynamic heterogeneous list | Not implemented |

---

## Structure Keywords

| Keyword | Description | Status |
|---------|-------------|--------|
| `struct` | Plain struct (no inheritance) | C11 baseline only; constructors, member functions, and `init`/`end` are not implemented |
| `typed` | Typed struct (with inheritance) | Not implemented |
| `space` | Library namespace declaration | Implemented |
| `typedef` | C11 type alias | Implemented |
| `union` | C11 union | Implemented |
| `enum` | C11 enumeration | Implemented |

---

## Control Flow

| Keyword | Description |
|---------|-------------|
| `if` / `else` | Conditional branching |
| `while` | While loop |
| `for` | For loop |
| `do` | Do-while loop |
| `switch` / `case` / `default` | Switch statement |
| `break` | Break out of loop/switch |
| `continue` | Skip to next iteration |
| `return` | Return from function |
| `goto` | C11 goto |

---

## Memory Keywords

| Keyword | Description | Status |
|---------|-------------|--------|
| `allocate` | Heap allocation (`allocate type name [size]`) | Implemented |
| `free` | Manual heap deallocation | Implemented |
| `autoremove` | Heap alloc freed at last use (simulation pass) | Not implemented |

---

## Module / Import Keywords

| Keyword | Description | Status |
|---------|-------------|--------|
| `using` | Import symbols or entire libraries | Implemented |
| `expose` | Globalize a library or namespace | Implemented |
| `space` | Declare a named namespace | Implemented |

Explicit namespace access uses the `@` operator (e.g. `function@namespace(...)`).

---

## Other Keywords

| Keyword | Description | Status |
|---------|-------------|--------|
| `asm` | Inline assembly block | Implemented |
| `lamb` | Named lambda | Not implemented |
| `self` | Optional struct self-reference | Not implemented |
| `init` | Struct constructor lifecycle function | Not implemented |
| `end` | Struct destructor lifecycle function | Not implemented |
| `sizeof` | C11 size operator | Implemented |
| `const` | Constant qualifier | Implemented |
| `volatile` | Volatile qualifier | Implemented |
| `static` | Static storage | Implemented |
| `extern` | External linkage | Implemented |
| `inline` | Inline hint | Implemented |
| `register` | Register hint | Implemented |

---

## Deprecated Keywords

These C11 keywords raise a `SyntaxError` if used:

| Keyword | Reason |
|---------|--------|
| `auto` (C11 meaning) | Repurposed as dynamic type |
| `restrict` | Removed |
| `_Bool` | Removed |
| `_Complex` | Removed |
| `_Imaginary` | Removed |
| `_Alignof` | Removed |
| `_Alignas` | Removed |
