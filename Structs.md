# 🧱 C△ Structs in Hypotenuse Compiler

This page summarizes struct support in C△ using the official upstream docs from `github/setuser1/The-Hypotenuse-Compiler`.

---

## Plain Struct

C△ supports `struct` types with constructors, methods, and deterministic lifecycle hooks.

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

---

## Typed Struct (native + inheritance)

`typed struct` is a native value type and supports single/multiple inheritance.

```c
typed struct Animal(string name) {
    init {...}
    string speak() { return "..."; }
    end {...}
}

typed struct Dog&Animal(string name) {
    init {...}
    // cannot declare it's own speak if its inherited
    end {...}
}

Dog d = Dog("Rex");
printf(d.speak());
```

### Multiple inheritance

```c
typed struct PoliceDog&Dog&Animal(string name, int badge) {
    init {...}
    // Constructor order: Animal -> Dog -> PoliceDog
    // conflicts may happen and a namespace would need to be used.
    end {...}
}
```

---

## Struct usage notes

- `struct` fields accessed with `obj.field`.
- `self` can be used in method bodies.
- `init()` is run at construction; `end()` is run at destruction.
- `%k` format specifier exists for `auto` type not struct-specific but related to C△ type inference.
