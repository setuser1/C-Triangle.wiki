# 👑 The Hypotenuse Compiler Wiki

This wiki mirrors the official **C△ (C Triangle)** language reference and the **Hypotenuse Compiler** documentation from `github/setuser1/The-Hypotenuse-Compiler`.

---

## 📌 What is C△?

C△ is a systems programming language that extends C11 with modern features while maintaining near-complete compatibility. It compiles C△ source to C and assembly, leveraging GCC and NASM to produce native Linux ELF x86_64 binaries.

Core principles:

- Explicit over implicit
- Simple over clever
- Extensible over fixed

---

## 🧩 Compiler Overview

The Hypotenuse Compiler (C△) pipeline includes:

- Lexer + parser
- Semantic analysis
- Compiler passes (AST transforms, type checking)
- C code backend and assembly emission
- Runtime support (memory model, stdlib)

For detailed compiler internals, see `docs/compiler.md` in the source repository.

---

## 📚 Docs included here

- `Home.md` (intro + links)
- `Structs.md` (struct type reference)
- `keywords.md` (keyword reference)
- `syntax.md` (syntax guide)
- `types.md` (type system)
- `memory.md` (memory model)
- `assembly.md` (inline asm guide)
- `stdlib.md` (standard library)
- `compiler.md` (compiler architecture + CLI)
- `errors.md` (error reference)

---

## 🚀 Getting Started

1. Write C△ code in `*.ctri` files.
2. Use `c△c` (Hypotenuse compiler) to build to C/assembly.
3. Link with GCC/NASM to produce binary.

---

## 🧭 Navigation

- [Structs](Structs.md)
- [Keywords](keywords.md)
- [Syntax](syntax.md)
- [Types](types.md)
- [Memory](memory.md)
- [Assembly](assembly.md)
- [Stdlib](stdlib.md)
- [Compiler](compiler.md)
- [Errors](errors.md)
