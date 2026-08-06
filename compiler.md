# The Hypotenuse Compiler

<p align="center">
  <img src="../assets/logo.png" alt="C△ Logo" width="120"/>
</p>

> **Source of truth**: <https://hypotenuse.mintlify.app> supersedes this wiki. When this wiki conflicts with the Mintlify docs, the Mintlify docs win.
>
> **Status**: macOS ARM64 is supported via containerization (Apple's Containers software) producing ELF64 output, not native Mach-O. The native Mach-O backend is being dropped. All future direct compilation targets **Linux x86_64** only.

The Hypotenuse Compiler transforms C Triangle source files into native Linux ELF x86_64 binaries through a multi-stage pipeline.

---

## Compiler Pipeline

```
.ctri source
     |
  1. Lexer          -->  token stream
  2. Parser         -->  AST (expressions only)
  3. Structurer     -->  Callee/Caller/Scope graph
  4. Simulation Pass -->  constant folding, last-use analysis,
                          robbery validation
  5. Code Generation -->  .c file + .asm files
  6. GCC + NASM     -->  object files
  7. Linker         -->  native ELF binary
```

---

## Stage Details

### 1. Lexer (`lexer.py`)

Tokenizes the source file into a flat `(type, value)` token stream. Handles comments, preprocessor directives, all C Triangle keywords, operators, and literals.

### 2. Parser (`parser.py`)

Builds an **AST** from the token stream using a recursive-descent parser with full operator precedence. Covers expressions, statements, declarations, functions, structs, for/while/if, and more.

### 3. Structurer (`structure.py`)

Walks the AST and builds a **Callee/Caller/Scope graph** — the internal representation of all variables, functions, and their relationships. Scope rules:

- `program` — root scope
- `Function` — named child scope
- `For` — anonymous `for_N` child scope (init declaration scoped to loop)
- `If` / `While` / `Compound` — share enclosing scope

### 4. Simulation Pass

A static analysis pass that performs:

- Constant folding
- Last-use analysis (for `autoremove`)
- Robbery validation

### 5. Code Generation

Emits `.c` files from the AST and `.asm` files from `asm` blocks.

### 6. GCC + NASM

- GCC compiles the `.c` output
- NASM assembles each `.asm` block into an object file

### 7. Linker

GCC links all objects into the final native ELF binary.

---

## CLI Reference

```bash
hypotenuse [options] <file>
```

| Flag | Description |
|------|-------------|
| `-c` / `--compile` | Compile with GCC to produce an executable. Without this flag, the compiler prints the generated C code to stdout instead of writing an output file. |
| `-o PATH` / `--output PATH` | Write compiled output to PATH. When used with `-c`, this sets the name of the output executable. |
| `-C` / `--cflags` | Pass extra flags directly to GCC. Use this to link external libraries or set compiler options. |
| `-t` / `--tokens` | Print the lexed token stream, then exit without compiling. |
| `-p` / `--print` | Print the structure/scope graph instead of compiling. Shows all Callee, Caller, and scope nodes. |
| `-a` / `--asm` | Show the generated assembly output for `asm` blocks. |
| `-T` / `--target` | Target architecture for `asm` blocks. Accepted values: `x86_64` or `arm64`. |
| `-F` / `--format` | Object file format for assembled output. Accepted values: `macho` (ARM64 macOS) or `elf` (Linux). |
| `-i` / `--install` | Install a `.plib` file to the PLIBS folder. |
| `-r` / `--remove` | Remove a `.plib` file from PLIBS by name. |

---

## Examples

```bash
# Compile a file and produce a native executable
hypotenuse -c hello.ctri

# Compile with a custom output path
hypotenuse -c -o build/hello hello.ctri

# Debug: print lexical tokens and exit
hypotenuse -t hello.ctri

# Debug: print the structure/scope graph
hypotenuse -p hello.ctri

# Compile with extra gcc flags (e.g., SDL2)
hypotenuse -c -C "$(sdl2-config --cflags --libs)" graphics.ctri

# Show generated assembly
hypotenuse -a hello.ctri

# Install a library to PLIBS
hypotenuse -i mylib.plib

# Remove a library from PLIBS
hypotenuse -r mylib
```

---

## Target Platforms

| Platform | Architecture | Output Format | Backend | Notes |
|----------|-------------|---------------|---------|-------|
| Linux | x86_64 | ELF64 | GCC + NASM | Fully automatic |
| macOS | ARM64 | ELF64 | Containers | Uses Apple's Containers software to virtualize Linux output |

The macOS build does not produce native Mach-O binaries. Instead it uses Apple's Containers software to run the compiler inside a Linux container, producing ELF64 output. The native Mach-O backend is being dropped and all future direct compilation targets Linux x86_64.

---

## Installation

### Linux

Clone the repository and run the installer:

```bash
git clone https://github.com/setuser1/The-Hypotenuse-Compiler
cd The-Hypotenuse-Compiler
make full-install
```

This builds a self-contained binary with PyInstaller, copies it to `/usr/local/bin/hypotenuse` (or `~/.local/bin/hypotenuse`), and installs the standard library to `PLIBS/`.

Verify:

```bash
hypotenuse --help
```

### macOS via Containerization

If you are on an ARM64 Mac and need to produce a Linux x86_64 ELF binary, use Apple's Containers software (or any compatible container tool) to build inside a Linux environment.

Use this `Containerfile`:

```dockerfile
FROM --platform=linux/amd64 alpine:latest

# Install build dependencies
RUN apk add --no-cache gcc g++ make binutils nasm python3 py3-pip

# Install Python dependencies for the compiler
RUN python3 -m pip install --break-system-packages pyinstaller

# Copy the C Triangle source code and support files into the image
COPY src/ /src/
COPY makefile /workspace/Makefile
COPY plstd/ /workspace/plstd/
COPY test/ /workspace/test/
WORKDIR /workspace

# Build the compiler executable
RUN pyinstaller --onefile --name hypotenuse /src/main.py

# Create a minimal PLIBS directory for stdlib
RUN mkdir -p /usr/local/lib/PLIBS && cp -r /workspace/plstd/* /usr/local/lib/PLIBS/

# Clean up to reduce image size
RUN apk del --no-cache py3-pip
RUN rm -rf /root/.cache/pip

WORKDIR /

# Create a script to run the compiler
RUN printf '%s\n' '#!/bin/sh' 'echo "Running C Triangle compiler..."' 'python3 /src/main.py "$@"' > /usr/local/bin/hypotenuse && chmod +x /usr/local/bin/hypotenuse

ENTRYPOINT ["hypotenuse"]
```

#### Build the container

```bash
container build -t hypotenuse .
```

#### Run the compiler inside the container

```bash
container run --rm hypotenuse -c hello.ctri
```

#### Compile a file with extra flags

```bash
container run --rm -v "$(pwd)":/workspace hypotenuse -c -C "-Wall" graphics.ctri
```

#### Show generated assembly

```bash
container run --rm -v "$(pwd)":/workspace hypotenuse -a hello.ctri
```

#### Debug tokens and scope graph

```bash
container run --rm -v "$(pwd)":/workspace hypotenuse -t hello.ctri
container run --rm -v "$(pwd)":/workspace hypotenuse -p hello.ctri
```

> PLIBS are installed directly into the container at `/usr/local/lib/PLIBS/` during the image build. A standard local `plstd/` installation does not work for containers.
