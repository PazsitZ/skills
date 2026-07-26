# Facade

**Category** structural · **Frequency** Common

## Intent
Put one simple interface in front of a complex subsystem.

## Reach for this when
- Callers must currently know a multi-step sequence across several classes, in the right order
- The same orchestration is repeated at many call sites — and drifts between them
- A subsystem's full API is far larger than what any one caller needs
- You want one seam between your code and a sprawling dependency, so a future replacement
  touches one file

## Do NOT reach for this when
- The subsystem is already simple. A facade over two method calls is a rename
- You must match an interface a client *already demands* — that is an [Adapter](adapter.md).
  Facade invents a new interface; Adapter conforms to an existing one
- The classes need to call *back* into the coordinator, or talk to each other through it —
  that is a [Mediator](../behavioral/mediator.md)
- Callers legitimately need the full API. A facade that must be bypassed half the time is
  worse than none: now there are two ways to do everything

## Cost
Risks becoming a god object as callers ask for "just one more" method. It adds a layer that
must be updated whenever the subsystem changes, and it can hide capability — a caller who
needs something the facade omits either bypasses it or forces it wider. Facades tend to
grow monotonically.

## Java (17+)
```java
final class ComputerFacade {
    private final Computer computer;

    ComputerFacade(Computer computer) { this.computer = computer; }

    void turnOn() {
        computer.getElectricShock();
        computer.makeSound();
        computer.showLoadingScreen();
        computer.bam();
    }

    void turnOff() {
        computer.closeEverything();
        computer.pullCurrent();
        computer.sooth();
    }
}

var computer = new ComputerFacade(new Computer());
computer.turnOn();
```

**Classic form** — unchanged; there is no modern collapse. The one modernisation worth
making is taking the subsystem as a constructor parameter rather than constructing it
inside, so the facade stays testable — see
[Dependency Injection](../architectural/dependency-injection.md). Facades are often
[Singletons](../creational/singleton.md) since one usually suffices, but prefer injecting
one instance over a global.

## Python
```python
# boot.py — the facade is the module
from . import power, display, audio

def turn_on() -> None:
    power.electric_shock()
    audio.make_sound()
    display.show_loading_screen()
    display.ready()

def turn_off() -> None:
    display.close_everything()
    power.pull_current()
    audio.sooth()
```
```python
from myapp.boot import turn_on
turn_on()
```

**Pythonic alternative** — a **module** is the natural facade. The public functions of a
module over the private machinery of a package is exactly this pattern, and it needs no
class. `__init__.py` re-exporting a small curated surface from a large package is the same
idea at package scale, and `__all__` documents which names are the facade.

Use a class instead when the facade must hold state or configuration (a client object with
a base URL and credentials), or when several independently-configured instances are needed.
A class with no state and one shared instance is a module with extra steps.

## Confusable with
[Adapter](adapter.md) · [Mediator](../behavioral/mediator.md) · [Abstract Factory](../creational/abstract-factory.md) · [Proxy](proxy.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Singleton](../creational/singleton.md) · [Abstract Factory](../creational/abstract-factory.md) · [Dependency Injection](../architectural/dependency-injection.md)

Abstract Factory is an alternative to Facade when the goal is specifically to hide
platform-specific classes.

