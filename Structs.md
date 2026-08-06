# C Triangle Structs

<p align="center">
  <img src="../assets/logo.png" alt="C△ Logo" width="120"/>
</p>

> **Source of truth**: <https://hypotenuse.mintlify.app> supersedes this wiki. When this wiki conflicts with the Mintlify docs, the Mintlify docs win.

---

## Compiler Status

Only standard C11 struct declarations (fields only) work via the C11 baseline. The following C Triangle struct extensions are **designed but not yet implemented**:

- Plain struct constructors, `init`/`end` lifecycle hooks, and member functions
- `typed struct` inheritance (single and multiple)
- `self` keyword in struct methods

See <https://hypotenuse.mintlify.app/reference/compiler-status> for the full status.

---

## C11 Baseline Struct (Implemented)

Plain C11 structs with fields only work via the C11 baseline:

```c
struct Point {
    int x;
    int y;
};

struct Point p;
p.x = 5;
p.y = 10;
```

---

## Plain Struct (Designed; not yet implemented)

The full C Triangle plain struct design includes constructors, member functions, and lifecycle hooks:

```c
struct Vec2(float x, float y) {
    init() { self.x = 0.0; self.y = 0.0; }
    end()  { /* cleanup */ }

    float length() {
        return sqrt(x*x + y*y);
    }
}

Vec2 v = Vec2(3.0, 4.0);
printd(v.length());   // 5.0
```

- No inheritance
- Can contain methods and init/end blocks

> Not yet implemented. Constructors, member functions, and `init`/`end` are part of the language design but not yet wired up.

---

## Typed Struct (Designed; not yet implemented)

`typed struct` becomes a native value type and supports single and multiple inheritance:

```c
typed struct Animal(string name) {
    init {...}
    string speak() { return "..."; }
    end {...}
}

typed struct Dog&Animal(string name) {
    init {...}
    // cannot declare its own speak if it's inherited
    end {...}
}

Dog d = Dog("Rex");
printfs(d.speak());
```

### Multiple Inheritance

```c
typed struct PoliceDog&Dog&Animal(string name, int badge) {
    init {...}
    // Constructor order: Animal -> Dog -> PoliceDog
    // conflicts may happen and a namespace would need to be used
    end {...}
}
```

> Not yet implemented. `typed struct` inheritance is part of the language design but not yet wired up.

---

## Struct Usage Notes (Designed)

These rules describe the designed behavior:

- Struct fields are accessed with `obj.field`.
- `self` can be used in method bodies.
- `init()` is run at construction; `end()` is run at destruction.
- `%k` format specifier exists for `auto` type (not struct-specific but related to C Triangle type inference).
