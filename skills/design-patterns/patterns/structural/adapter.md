# Adapter

**Category** structural · **Frequency** Common

## Intent
Wrap a class whose interface is wrong so it satisfies the interface a client already expects.

## Reach for this when
- A third-party or legacy class does what you need but exposes the wrong method names,
  argument shapes, or error style — and you cannot edit it
- Several vendors provide the same capability behind different APIs and you want one seam
- You are migrating between two libraries and want the call sites to stay unchanged
- A dependency's failure modes need normalising (its exceptions into yours) at one boundary

## Do NOT reach for this when
- You control both sides. Fix the interface instead of papering over it
- You are inventing a *new*, simpler interface rather than matching one a client already
  demands — that is a [Facade](facade.md)
- The interface is fine and you want to add behavior — that is a [Decorator](decorator.md)
- Both sides were designed together to vary independently — that is a [Bridge](bridge.md)
- The adapter would need real logic (retries, caching, state). It has stopped being an
  adapter; give that behavior its own name

## Cost
One class per adapted type, and a translation layer that must be kept correct as the
wrapped API changes. Adapters accumulate: a leaky one grows special cases until it holds
more logic than the thing it wraps. Impedance mismatches (a method the target interface
demands but the adaptee cannot provide) have no clean answer.

## Java (17+)
```java
interface Lion {                       // what the client expects
    void roar();
}

final class WildDog {                  // what you have, and cannot change
    void bark() { System.out.println("Woof"); }
}

record WildDogAdapter(WildDog dog) implements Lion {
    public void roar() { dog.bark(); }
}

new Hunter().hunt(new WildDogAdapter(new WildDog()));
```

**Classic form** — identical; `record` just removes the constructor and field boilerplate.
When the adapter is one method, a lambda often replaces the type entirely:
`Lion adapted = dog::bark;` — provided `Lion` is a functional interface.

## Python
```python
from typing import Protocol

class Lion(Protocol):                  # what the client expects
    def roar(self) -> None: ...

class WildDog:                         # what you have
    def bark(self) -> None:
        print("Woof")

class WildDogAdapter:
    def __init__(self, dog: WildDog) -> None:
        self._dog = dog

    def roar(self) -> None:
        self._dog.bark()
```

**Pythonic alternative** — duck typing removes the need for an adapter whenever the *names*
already line up: any object with a `roar()` method satisfies `Lion` with no declaration and
no wrapper. `Protocol` documents the expectation and gives the type checker something to
verify, without forcing inheritance.

When only the name differs, the adapter collapses to an assignment or a tiny function:

```python
hunter.hunt(SimpleNamespace(roar=dog.bark))       # bound method, renamed
```

Reach for the adapter class when the translation is real — reshaping arguments, converting
exceptions, adapting sync to async. Do not write one to rename a single method.

## Confusable with
[Bridge](bridge.md) · [Proxy](proxy.md) · [Decorator](decorator.md) · [Facade](facade.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Strategy](../behavioral/strategy.md) · [Abstract Factory](../creational/abstract-factory.md) · [Registry](../architectural/registry.md)

"Provider adapter" — several vendors adapted to one interface, selected at runtime — is
Adapter plus [Strategy](../behavioral/strategy.md), not a pattern of its own.

