# Null Object

**Category** behavioral · **Frequency** Common

## Intent
Supply an object that implements the expected interface and does nothing, instead of
returning null and making every caller check.

## Reach for this when
- The same `if x is None:` guard is repeated at many call sites, and the "absent" branch
  always does nothing or uses a default
- An optional collaborator has a sensible do-nothing behavior: a no-op logger, a null metrics
  sink, a null cache that never hits
- Tests and default configurations want a stand-in that satisfies the interface without side
  effects
- A missing value should degrade quietly rather than blow up — a guest user with no permissions

## Do NOT reach for this when
- **Absence is an error.** Silently doing nothing turns a bug into a mystery — a null
  repository that "saves" without saving is far worse than a crash
- The object must later become a real one. A null object never transitions; that is
  [State](state.md) or a [Proxy](../structural/proxy.md)
- Callers legitimately need to distinguish "absent" from "present but empty". The pattern
  erases exactly that distinction
- The do-nothing behavior is complex or configurable. Then it is a real implementation and
  deserves an honest name
- There is one call site. `if x is None` is fine

## Cost
Failures become silent, which is the whole trade — you exchange visible null errors for
invisible no-ops. Debugging "why did nothing happen?" is harder than reading a stack trace.
Every interface method needs a sensible do-nothing answer, and for methods returning values
that means choosing a default that may not be right (`0`? `[]`? another null object?).

## Java (17+)
```java
interface Logger {
    void log(String message);
}

enum NullLogger implements Logger {                 // enum: one shared, stateless instance
    INSTANCE;
    public void log(String message) { }             // deliberately does nothing
}

final class OrderService {
    private final Logger logger;

    OrderService(Logger logger) {
        this.logger = logger == null ? NullLogger.INSTANCE : logger;   // normalise once
    }

    void place(Order order) {
        logger.log("placing " + order.id());        // no null check, ever
    }
}
```

**Why `enum`** — null objects hold no state, so exactly one instance suffices; `enum` gives
that guarantee for free. Normalise at the boundary (constructor or factory) so the null check
happens once rather than at every use.

For values rather than collaborators, `Optional<T>` is the idiomatic Java answer — use
Null Object for *behavior*, `Optional` for *data*.

## Python
```python
class Logger(Protocol):
    def log(self, message: str) -> None: ...

class NullLogger:
    def log(self, message: str) -> None:
        """Deliberately does nothing."""

class OrderService:
    def __init__(self, logger: Logger | None = None) -> None:
        self._logger = logger or NullLogger()       # normalise once, at the boundary

    def place(self, order: Order) -> None:
        self._logger.log(f"placing {order.id}")     # no None check
```

**Pythonic alternative** — often the standard library already provides one. Use
`logging.NullHandler()` rather than writing a null logger; `contextlib.nullcontext()` rather
than a null context manager; `collections.defaultdict` rather than checking for missing keys.
Check for an existing null implementation before writing your own.

Do not implement this with `__getattr__` returning a do-nothing callable for every attribute.
That "null object that absorbs everything" swallows typos and genuine errors alike and is
nearly impossible to debug.

> ⚠ **Contested** — many Python developers prefer explicit `if logger is not None` on the
> grounds that "explicit is better than implicit" and that silent no-ops hide bugs. The
> counter-argument is that a repeated guard at twenty call sites is its own defect. Both
> positions are reasonable; the deciding factor is whether absence is *expected* (null object)
> or *exceptional* (check, or raise).

## Confusable with
[Proxy](../structural/proxy.md) · [State](state.md) · [Strategy](strategy.md) — see [disambiguation](../../references/disambiguation.md)

A Proxy controls access to a real object that exists; a Null Object replaces it entirely.
A Null Object can be seen as a special case of Strategy where the chosen strategy does nothing.

## Composes with
[Singleton](../creational/singleton.md) · [Strategy](strategy.md) · [Factory Method](../creational/factory-method.md) · [Flyweight](../structural/flyweight.md)

Being stateless, null objects are almost always shared rather than allocated per use.

