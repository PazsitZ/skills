# Private Class Data

**Category** structural · **Frequency** Rarely justified

## Intent
Move attributes into a separate data object so they cannot be written after construction —
a "final after constructor" mechanism for languages that lack one.

> This pattern exists to work around a missing language feature. **Modern Java and Python
> both have that feature**, so the pattern is essentially obsolete in both. It is catalogued
> here so you can recognise it in older code and know what to replace it with, not so you
> can apply it.

## Reach for this when
- You are reading a legacy codebase and need to recognise the shape
- The language genuinely offers no immutability primitive, and attributes are being mutated
  after construction in ways that cause bugs
- A class has grown a large attribute surface that is written from several places, and you
  want one construction-time gate

## Do NOT reach for this when
- You are writing new Java. Use a `record`, or `final` fields
- You are writing new Python. Use `@dataclass(frozen=True)`
- You want to hide *implementation* rather than freeze *state* — that is a
  [Facade](facade.md) or plain encapsulation
- The class simply has too many attributes. The fix is to split the class, not to relocate
  its fields into a satellite object

## Cost
An extra indirection and an extra type for every protected class, with no behavior of its
own. Every read goes through a getter on a wrapper. In a language with real immutability
this is pure overhead, and it obscures the far simpler intent ("these fields do not change").

## Java (17+)
```java
record Circle(Color color, double radius) {      // done — fields are final, no setters
    double area() { return Math.PI * radius * radius; }
}
```

**Classic form** — the pattern proper: a `CircleData` class holding the attributes, and
`Circle` holding a `CircleData` reference, exposing getters and only the setters it wants.

```java
final class Circle {
    private final CircleData data;               // the "private class data"
    Circle(Color color, double radius) { this.data = new CircleData(color, radius); }
    Color color() { return data.getColor(); }
}
```

Encountering this in existing Java code, the refactor is to collapse it into a `record` (if
fully immutable) or a class with `final` fields. There is no case for writing it fresh.

## Python
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Circle:
    color: str
    radius: float

    @property
    def area(self) -> float:
        return math.pi * self.radius ** 2

circle = Circle("red", 2.0)
circle.radius = 3.0        # raises FrozenInstanceError
```

**Pythonic alternative** — `frozen=True` is the entire pattern, in one keyword. Add
`slots=True` to also block attribute creation that was never declared.

Python has no true privacy, so the deeper premise of the pattern does not hold anyway: a
leading underscore is a convention, and `object.__setattr__` bypasses `frozen`. The
realistic Python goals are (a) preventing *accidental* mutation, which `frozen=True` does,
and (b) making the intent legible, which it also does. For validated construction, add
`__post_init__`; for computed reads, use `@property`. Neither needs a satellite data class.

If a class genuinely has too many attributes, the answer is to split it along a
responsibility boundary — a `Circle` with `style` and `geometry` sub-objects that each mean
something — not to relocate all fields into an anonymous data holder.

## Confusable with
[Facade](facade.md) · [Proxy](proxy.md) · [Memento](../behavioral/memento.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Builder](../creational/builder.md) · [Prototype](../creational/prototype.md)

A Builder is the usual way to assemble an object that becomes immutable at `build()`, which
is the goal this pattern was reaching for.

