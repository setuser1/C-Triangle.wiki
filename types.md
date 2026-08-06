# C Triangle Type System

<p align="center">
  <img src="../assets/logo.png" alt="C△ Logo" width="120"/>
</p>

> **Source of truth**: <https://hypotenuse.mintlify.app> supersedes this wiki. When this wiki conflicts with the Mintlify docs, the Mintlify docs win.

C Triangle supports all C11 primitive types plus several new first-class types designed for modern systems programming.

---

## Primitive Types (inherited from C11)

| Type | Size | Description |
|------|------|-------------|
| `int` | 4 bytes | Signed 32-bit integer |
| `unsigned int` | 4 bytes | Unsigned 32-bit integer |
| `short` | 2 bytes | Signed 16-bit integer |
| `long` | 8 bytes | Signed 64-bit integer |
| `char` | 1 byte | Single byte / ASCII character |
| `float` | 4 bytes | Single-precision float |
| `double` | 8 bytes | Double-precision float |
| `void` | — | No type |

---

## Pointers

C Triangle supports standard C-style pointers with the `*` syntax.

### Declaration

```c
int* ptr;           // Pointer to int
int** ptr2;         // Pointer to pointer
char* str;          // Pointer to char (string)
void* vptr;         // Generic pointer
```

### Address-of and Dereference

```c
int x = 42;
int* ptr = &x;      // Address-of operator &
int y = *ptr;       // Dereference operator *
```

---

## C Triangle New Types

### `string` — First-class string

```c
string greeting = "Hello, world!";
string name = "Hypotenuse";

// Concatenation
string full = greeting + " " + name;
```

`string` is implemented and supported throughout the compiler.

---

### `auto` — Dynamic / Inferred Type

```c
auto x = 42;          // inferred as int
auto s = "hello";     // inferred as string
auto f = 3.14;        // inferred as double
```

> `auto` is designed but not yet implemented. Type inference and multi-variable packing with `auto` are part of the language design but not yet wired up.

---

### `dynam` — Dynamic Array

```c
dynam int numbers = [1, 2, 3, 4, 5];
numbers.push(6);
numbers.remove(0);   // removes by index
int size = len(numbers);
```

`dynam` arrays grow and shrink at runtime. No fixed capacity.

---

### `tuple` — Heterogeneous List

```c
tuple t = [1, "hello", 3.14, 'x'];
auto first = t[0];    // 1
auto second = t[1];   // "hello"
t.push("added");      // pushed new data
int t_len = len(t);   // 4
```

> `tuple` is designed but not yet implemented.

---

## Struct Types

### Plain Struct (C11 baseline)

Standard C11 struct declarations with fields only work via the C11 baseline. Constructors, member functions, and `init`/`end` lifecycle hooks are not yet implemented.

```c
struct Point {
    int x;
    int y;
};

struct Point p;
p.x = 5;
p.y = 10;
```

### Plain Struct (Designed; not yet implemented)

The full C Triangle struct design includes constructors, member functions, and lifecycle hooks:

```c
struct Vec2(float x, float y) {
    init { int self.x = 0.0; int self.y = 0.0; }
    end { /* cleanup */ }

    float length() {
        return sqrt(x*x + y*y);
    }
}

Vec2 v = Vec2(3.0, 4.0);
printd("%f", v.length());   // 5.0
```

> Plain struct constructors, `init`/`end`, and member functions are not yet implemented.

### `typed` Struct — Native Type + Inheritance

`typed struct` becomes a native value type and supports single and multiple inheritance:

```c
typed struct Animal(string name) {
    init {string self.name = name;}
    string speak() { return "..."; }
    end { /* clean up */ }
}

typed struct Dog&Animal(string name) {
    init { /* init */ }
    string speak() { return "Woof!"; }
    end { /* clean up */ }
}

Dog d = Dog("Rex");
printd("%s", d.speak());   // Woof!
```

#### Multiple Inheritance

```c
typed struct PoliceDog&Dog&Animal(string name, int badge) {
    init { /* init */ }
    // Constructor order: Animal -> Dog -> PoliceDog
    // Conflict resolution: obj.Animal.speak(), obj.Dog.speak()
    end { /* clean up */ }
}
```

> `typed struct` is designed but not yet implemented. Only standard C11 struct declarations (fields only) work.

---

## Type Format Specifiers

| Specifier | Type |
|-----------|------|
| `%d` | `int` |
| `%ld` | `long` |
| `%lld` | `long long` |
| `%u` | `unsigned` |
| `%o` | `octal` |
| `%x` / `%X` | `hex` (lower/upper) |
| `%p` | `pointer` |
| `%f` | `float` / `double` |
| `%s` | `string` / `char*` |
| `%c` | `char` |
| `%k` | `auto` (dynamic type) |
