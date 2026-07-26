# Builder

**Category** creational · **Frequency** Common

## Intent
Assemble an object across several steps so construction is not one enormous constructor call.

## Reach for this when
- The constructor has grown to 5+ parameters, several optional or boolean
  (the *telescoping constructor* smell: `new Pizza(12, true, true, false, true)`)
- Construction is genuinely multi-step, with validation that can only run once all parts are set
- The same construction sequence should produce different representations
- Callers need to build the object incrementally, across branches, before it is complete

## Do NOT reach for this when
- The language has keyword arguments and defaults. In Python this pattern is usually
  already solved by the language — see below
- Construction is a single step with no optional parts — that is a [Simple Factory](simple-factory.md) at most
- The object is a small immutable value bag — use a `record` / `dataclass` directly
- You only want to hide *which class* is built, not to assemble it in stages — that is
  [Factory Method](factory-method.md)

## Cost
A parallel builder type that must be kept in sync with every field of the product.
Adding a field means editing two places. Half-built builders can escape and be passed
around, so the product's invariants only hold after `build()`.

## Java (17+)
Java has no keyword arguments, so Builder remains genuinely useful here.

```java
record Burger(int size, boolean cheese, boolean pepperoni, boolean lettuce) {

    static Builder of(int size) { return new Builder(size); }

    static final class Builder {
        private final int size;
        private boolean cheese, pepperoni, lettuce;

        private Builder(int size) { this.size = size; }

        Builder cheese()    { this.cheese = true;    return this; }
        Builder pepperoni() { this.pepperoni = true; return this; }
        Builder lettuce()   { this.lettuce = true;   return this; }

        Burger build() {
            if (size <= 0) throw new IllegalArgumentException("size must be positive");
            return new Burger(size, cheese, pepperoni, lettuce);
        }
    }
}

var burger = Burger.of(14).pepperoni().lettuce().build();
```

**Record collapse** — when every field is required and there is no cross-field validation,
drop the builder and use the `record` alone: `new Burger(14, false, true, true)`. The
builder earns its place once optional fields outnumber required ones, or once `build()`
has real validation to run.

## Python
```python
from dataclasses import dataclass

@dataclass(frozen=True, kw_only=True)
class Burger:
    size: int
    cheese: bool = False
    pepperoni: bool = False
    lettuce: bool = False

    def __post_init__(self) -> None:
        if self.size <= 0:
            raise ValueError("size must be positive")

burger = Burger(size=14, pepperoni=True, lettuce=True)
```

**Pythonic alternative** — `kw_only=True` dataclasses *are* the Builder pattern in Python.
Keyword arguments with defaults solve telescoping constructors outright, and `__post_init__`
gives you the validation hook that `build()` provides in Java. Writing a `BurgerBuilder`
class with `.add_cheese()` methods in Python is porting Java syntax, not applying a pattern.

The classic builder is still right in Python when construction is *genuinely staged* —
parts arrive from different places over time and the object cannot be validated until the
last one lands (e.g. assembling a query from successive filter calls, or a document from a
streaming parser). There, expose an explicit mutable builder and a `build()` that returns
the frozen product.

> ⚠ **Contested** — codebases with a lot of staged construction reasonably keep explicit
> builders everywhere for consistency, even where a dataclass would do. Follow the
> surrounding code over this doc.

## Confusable with
[Abstract Factory](abstract-factory.md) · [Factory Method](factory-method.md) · [Prototype](prototype.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Composite](../structural/composite.md) · [Prototype](prototype.md) · [Singleton](singleton.md)

