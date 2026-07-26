# Simple Factory

**Category** creational · **Frequency** Common

## Intent
Hand the caller a finished instance without exposing how it was built.

## Reach for this when
- Construction is more than a few assignments — defaults to resolve, validation, lookups
- The same construction code is copy-pasted across many call sites
- Callers should depend on an interface, not on a concrete class name
- Which concrete class to build follows from a plain input value (a name, a MIME type, a config key)

## Do NOT reach for this when
- Construction is a single constructor call with no logic. A factory that only forwards
  to `new` is noise
- The choice of class must be made by a *subclass* rather than by an argument — that is
  [Factory Method](factory-method.md)
- Several related objects must be produced as a matched set — that is
  [Abstract Factory](abstract-factory.md)
- Assembly happens in stages with optional parts — that is [Builder](builder.md)

## Cost
One extra indirection between caller and class. If the factory grows a long `if/elif` over
type names, that branching has to live somewhere — but it is now in one place instead of
scattered, which is the whole point.

## Java (17+)
```java
sealed interface Door permits WoodenDoor, IronDoor {
    double width();
    double height();
}

record WoodenDoor(double width, double height) implements Door {}
record IronDoor(double width, double height)   implements Door {}

final class DoorFactory {
    private DoorFactory() {}

    static Door make(String material, double width, double height) {
        if (width <= 0 || height <= 0)
            throw new IllegalArgumentException("dimensions must be positive");

        return switch (material) {
            case "wood" -> new WoodenDoor(width, height);
            case "iron" -> new IronDoor(width, height);
            default -> throw new IllegalArgumentException("unknown material: " + material);
        };
    }
}

Door door = DoorFactory.make("wood", 100, 200);
```

**Classic form** — the same thing; Simple Factory has always been a static method. The only
modernisation is `switch` over a `sealed` hierarchy, which makes the compiler check that
every permitted type is handled.

## Python
```python
from typing import Callable

class Door(Protocol):
    width: float
    height: float

@dataclass(frozen=True)
class WoodenDoor:
    width: float
    height: float

@dataclass(frozen=True)
class IronDoor:
    width: float
    height: float

_DOORS: dict[str, Callable[[float, float], Door]] = {
    "wood": WoodenDoor,
    "iron": IronDoor,
}

def make_door(material: str, width: float, height: float) -> Door:
    if width <= 0 or height <= 0:
        raise ValueError("dimensions must be positive")
    try:
        return _DOORS[material](width, height)
    except KeyError:
        raise ValueError(f"unknown material: {material}") from None
```

**Pythonic alternative** — a module-level function, not a class with a `@staticmethod`.
A class that holds one static method and is never instantiated is a namespace pretending to
be an object; the module already *is* that namespace.

Note that classes are callables in Python, so the dispatch dict maps directly to the
constructors — no `lambda w, h: WoodenDoor(w, h)` wrapper needed. When the registry should
be open to extension, this dict becomes a [Registry](../architectural/registry.md) with a
`@register("wood")` decorator.

## Confusable with
[Factory Method](factory-method.md) · [Abstract Factory](abstract-factory.md) · [Builder](builder.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Registry](../architectural/registry.md) · [Strategy](../behavioral/strategy.md) · [Object Pool](object-pool.md)

