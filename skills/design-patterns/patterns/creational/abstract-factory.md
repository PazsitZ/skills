# Abstract Factory

**Category** creational · **Frequency** Situational

## Intent
Create families of related objects together, so that incompatible members can never be
combined by accident.

## Reach for this when
- Several products must **match each other** — a wooden door needs a carpenter, an iron
  door needs a welder, and crossing them is a bug
- The whole family switches together on one decision: platform, vendor, environment, theme
- You want the type system to make mismatched combinations unrepresentable
- Adding a new *family* should be one new class, not edits scattered across the codebase

## Do NOT reach for this when
- There is only one product type. That is [Simple Factory](simple-factory.md) or
  [Factory Method](factory-method.md); a "family" of one is not a family
- The products do not actually constrain each other — if any A works with any B, you have
  two independent factories, not one abstract factory
- New *product types* get added often. Every new product type forces a new method on the
  interface and on every implementation — this pattern is rigid in exactly that direction
- The family varies along two axes independently — that is [Bridge](../structural/bridge.md)

## Cost
The most rigid of the creational patterns. The product-type set is fixed by the interface:
adding one means editing the interface plus every concrete factory. You get compile-time
family consistency and pay for it with resistance to new product types.

## Java (17+)
```java
interface Door           { String describe(); }
interface FittingExpert  { String describe(); }

interface DoorFactory {
    Door makeDoor();
    FittingExpert makeFittingExpert();
}

final class WoodenDoorFactory implements DoorFactory {
    public Door makeDoor()                   { return () -> "I am a wooden door"; }
    public FittingExpert makeFittingExpert() { return () -> "I can only fit wooden doors"; }
}

final class IronDoorFactory implements DoorFactory {
    public Door makeDoor()                   { return () -> "I am an iron door"; }
    public FittingExpert makeFittingExpert() { return () -> "I can only fit iron doors"; }
}

DoorFactory factory = new WoodenDoorFactory();   // one decision…
var door   = factory.makeDoor();                 // …and everything downstream matches
var expert = factory.makeFittingExpert();
```

**Classic form** — this *is* the classic form; there is no modern collapse in Java, because
the guarantee comes from the interface itself. The individual `makeX()` methods are usually
[Factory Methods](factory-method.md), and may return cloned
[Prototypes](prototype.md) instead of fresh constructions.

## Python
```python
from dataclasses import dataclass
from typing import Callable

@dataclass(frozen=True)
class DoorFactory:
    make_door: Callable[[], Door]
    make_fitting_expert: Callable[[], FittingExpert]

WOODEN = DoorFactory(make_door=WoodenDoor, make_fitting_expert=Carpenter)
IRON   = DoorFactory(make_door=IronDoor,   make_fitting_expert=Welder)

factory = WOODEN
door, expert = factory.make_door(), factory.make_fitting_expert()
```

**Pythonic alternative** — a frozen dataclass of callables. The family is still one object
chosen once, and mismatches are still impossible, but each family costs one line instead of
one class. Use an `ABC` with abstract `make_*` methods only when a factory needs real logic
per product (reading config, caching, validating), not just naming a constructor.

For the very common "pick a family from a config string" case, put the families in a dict
and you have a [Registry](../architectural/registry.md) of factories:
`FACTORIES = {"wood": WOODEN, "iron": IRON}`.

## Confusable with
[Factory Method](factory-method.md) · [Builder](builder.md) · [Prototype](prototype.md) · [Facade](../structural/facade.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Factory Method](factory-method.md) · [Prototype](prototype.md) · [Singleton](singleton.md) · [Registry](../architectural/registry.md)

