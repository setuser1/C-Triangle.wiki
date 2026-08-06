# C Triangle Syntax Guide

<p align="center">
  <img src="../assets/logo.png" alt="C△ Logo" width="120"/>
</p>

> **Source of truth**: <https://hypotenuse.mintlify.app> supersedes this wiki. When this wiki conflicts with the Mintlify docs, the Mintlify docs win.

A complete reference for C Triangle syntax. C Triangle inherits C11 syntax and extends it with new constructs.

---

## File Extensions

| Extension | Purpose |
|-----------|---------|
| `.ctri` | C Triangle source file |
| `.plib` | C Triangle library file |

The compiler detects whether a file is an **executable** (has a `main` function) or a **library** (`.plib` extension). Library files are written in C Triangle using the same features as regular code — there is no separate header syntax, preprocessor, or implementation file. A `.plib` is complete and self-contained.

---

## Base Functions

These functions are built into the language itself, not part of plstd.

### `len(collection)` — Length

Returns the length of strings, `dynam` arrays, and `tuple` collections.

```c
string s = "hello";
int l = len(s);        // l = 5

dynam int arr = [1, 2, 3];
int n = len(arr);      // n = 3

tuple t = [1, "hi", 3.14];
int t_len = len(t);    // t_len = 3
```

> `tuple` and `len()` on tuples are not yet implemented.

---

## Imports

```c
// Import all from a system library (PLIBS/)
using <plstd>;

// Import specific function from a system library
using printd from <plstd>;

// Import from a local library
using helper from "utils";

// Globalize an entire library (all symbols in scope)
expose plstd;

// Globalize a specific namespace from a library
expose io@plstd;

// Explicit access - function@namespace syntax
printd@lib("value: %d\n", 42);

// Intra-file variable import
using functionName&myVar;
```

> The compiler auto-imports what is used. Manual imports are optional style.

---

## Variables

```c
// Standard C types
int x = 5;
float pi = 3.14;
char c = 'A';

// C Triangle string type
string name = "Hypotenuse";

// Dynamic / inferred type
auto value = 42;
auto label = "hello";

// Multiple variable packing
auto x, z, w = 10;   // all three initialized to 10
```

> `auto` is not yet implemented.

---

## Control Flow

```c
// Standard if/else
if (x > 0) {
    printd(x);
} else {
    printd(0);
}

// For loop
for (int i = 0; i < 10; i++) {
    printd(i);
}

// While loop
while (x > 0) {
    x--;
}
```

---

## Functions

```c
// Standard function
int add(int a, int b) {
    return a + b;
}

// Variadic argument stream
int sum(tuple args*) {
    // args is a pointer to the argument stream
}
```

> `tuple` is not yet implemented.

---

## Lambdas (`lamb`)

Named lambdas — return type is optional.

```c
lamb double(int num) = num*2;
lamb add(int a, int b) = a + b;

auto result = double(5);  // result = 10
```

> `lamb` is not yet implemented.

---

## Structs

### Plain Struct

```c
struct Point(int x, int y) {
    init {
        self.x = x;
        self.y = y;
    }

    int distanceTo(Point other) {
        // ...
    }
    end {...}
}
```

> Plain C11 structs (fields only) work. Constructors, `init`/`end`, and member functions are not yet implemented.

### Typed Struct (Native Type + Inheritance)

```c
typed struct Animal(string name) {
    init {...}
    string speak() {
        return "...";
    }
    end {...}
}

// Single inheritance
typed struct Dog&Animal(string name) {
    init {...}
    string speak() {
        return "Woof!";
    }
    end {...}
}

// Multiple inheritance
typed struct PoliceDog&Dog&Animal(string name, int badge) {
    init {...}
    // conflicts resolved via parent namespace: obj.Dog.speak()
    end {...}
}
```

> `typed struct` is not yet implemented.

---

## Memory

```c
// Heap allocation
allocate int arr[100];
free(arr);

// Auto-freed at last use
autoremove allocate int buf[512];

// Custom size types
allocate int x(200) = 100000000000;

// Robbery: another pointer takes ownership
autoremove allocate int p[10];
int* q = &p;   // q becomes a plain variable, p drops
```

> `autoremove` and Robbery are not yet implemented.

---

## Dynamic Arrays (`dynam`)

```c
dynam int numbers = [1, 2, 3, 4, 5];
numbers.push(6);
numbers.remove(0);
int count = len(numbers);
```

---

## Tuples

```c
tuple t = [1, "hello", 3.14];
int count = len(t);   // count = 3
```

> `tuple` is not yet implemented.

---

## Inline Assembly (`asm`)

```c
asm int addInts(int a, int b) {
    syntax x86_64_linux
    section .text
    int scratch = 0
    return a + b
}
```

See [assembly.md](assembly.md) for full details.

---

## Namespace Access

```c
// Access a namespace member with '@' (function@namespace)
random@mySpace()

// Expose plstd library (all symbols global)
expose plstd;

// Expose a specific namespace
expose mySpace;
random()   // now accessible directly

// Declare a space
space mySpace {
    int myspacevar = 0;
}
```
