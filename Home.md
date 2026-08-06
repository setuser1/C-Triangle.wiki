# C Triangle (C△) Wiki

<p align="center">
  <img src="../assets/logo.png" alt="C△ Logo" width="120"/>
</p>

> **Source of truth**: <https://hypotenuse.mintlify.app> supersedes this wiki for language features, CLI flags, and stdlib reference. When this wiki conflicts with the Mintlify docs, the Mintlify docs win.
>
> **Status**: macOS ARM64 (Mach-O) support is being dropped. All future development targets **Linux x86_64** only.

---

## What is C Triangle?

C Triangle (C△) is a systems programming language that extends C11 with modern features — first-class strings, dynamic arrays, memory ownership, inline assembly, and a growing standard library — while maintaining C11 compatibility. It compiles `.ctri` source to C and assembly, using GCC and NASM to produce native Linux ELF x86_64 binaries.

**Design principles:**

- **Explicit over implicit** — nothing happens without you knowing about it
- **Simple over clever** — clean syntax that stays close to C's spirit
- **Extensible over fixed** — the language grows through `.plib` libraries

The compiler is called **The Hypotenuse Compiler**.

- Documentation: <https://hypotenuse.mintlify.app>
- Source: <https://github.com/setuser1/The-Hypotenuse-Compiler>

---

## Compiler Pipeline

```
.ctri source
     |
  1. Lexer          -->  token stream
  2. Parser         -->  AST (expressions only)
  3. Structurer     -->  Callee/Caller/Scope graph
  4. Simulation Pass -->  constant folding, last-use analysis, robbery validation
  5. Code Generation -->  .c file + .asm files
  6. GCC + NASM     -->  object files
  7. Linker         -->  native ELF binary
```

---

## Compiler Status

Not all designed features are implemented yet. See <https://hypotenuse.mintlify.app/reference/compiler-status> for the authoritative list.

**Implemented:** `string`, `dynam`, `allocate`/`free`, inline assembly, module system (`using`/`expose`/`space`), `printd`, C11 baseline.

**Designed only (not yet wired up):** `auto` (inferred type), `tuple`, `struct` extensions (constructors, `init`/`end`, member functions, `typed struct` inheritance), `lamb`, `autoremove`, Robbery, `printfs`.

---

## Docs

| File | Description |
|------|-------------|
| [keywords.md](keywords.md) | Keyword reference |
| [syntax.md](syntax.md) | Syntax guide |
| [types.md](types.md) | Type system |
| [memory.md](memory.md) | Memory model |
| [assembly.md](assembly.md) | Inline assembly |
| [stdlib.md](stdlib.md) | Standard library |
| [compiler.md](compiler.md) | Compiler architecture and CLI |
| [errors.md](errors.md) | Error reference |
| [Structs.md](Structs.md) | Struct types |

---

## Getting Started

1. Write C△ code in `.ctri` files.
2. Compile with `hypotenuse -c file.ctri` to produce a native binary.
3. Run the output executable directly.

```bash
python3 src/main.py -c hello.ctri    # compile to native binary
./hello                              # run it
```
