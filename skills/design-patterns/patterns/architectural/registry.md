# Registry

**Category** architectural · **Frequency** Situational

## Intent
Give named things one well-known place to be registered and looked up.

## Reach for this when
- Implementations must be discoverable by name from configuration: a handler per message
  type, a parser per file extension, a backend per config string
- Plugins register themselves and the core must not import them — the dependency has to point
  inward only
- The set of implementations should be extensible without editing a central `if/elif`
- Several modules need the same shared configuration and each currently reads it its own way

## Do NOT reach for this when
- The set is small and fixed. A module-level dict literal is a registry; you do not need a
  class with `register()` and `resolve()` around it
- You are looking up *domain data* rather than services — that is a
  [Repository](repository.md)
- Dependencies can simply be passed in. A registry pulled from anywhere is a service locator,
  and it hides dependencies that
  [Dependency Injection](dependency-injection.md) would make visible in the signature
- One instance of one type is the actual requirement — that is a
  [Singleton](../creational/singleton.md)

## Cost
Global mutable state with all that implies: registration order matters, tests pollute each
other unless they reset it, and a name collision silently overwrites. Lookups fail at runtime
rather than compile time, so a typo in a config string becomes a production error. Worst,
dependencies stop being visible — a class that pulls from a registry has requirements its
constructor does not declare.

## Java (17+)
```java
final class HandlerRegistry {
    private final Map<String, Handler> handlers = new ConcurrentHashMap<>();

    void register(String name, Handler handler) {
        var existing = handlers.putIfAbsent(name, handler);
        if (existing != null)                       // fail loudly on collision
            throw new IllegalStateException("duplicate handler: " + name);
    }

    Handler resolve(String name) {
        var handler = handlers.get(name);
        if (handler == null)
            throw new NoSuchElementException(
                "unknown handler '%s'; known: %s".formatted(name, handlers.keySet()));
        return handler;
    }
}
```

**ServiceLoader** — for genuine plugin discovery across jars, Java's built-in
`ServiceLoader.load(Handler.class)` reads `META-INF/services` and needs no registry of your
own. Prefer it when implementations ship separately.

Note the two error paths: collisions throw rather than overwrite, and unknown names list what
*is* known. Both are what makes a registry debuggable.

## Python
```python
from typing import Callable, TypeVar

Handler = Callable[[Message], None]
_HANDLERS: dict[str, Handler] = {}

def register(name: str) -> Callable[[Handler], Handler]:
    def decorator(handler: Handler) -> Handler:
        if name in _HANDLERS:
            raise ValueError(f"duplicate handler: {name}")
        _HANDLERS[name] = handler
        return handler                              # return unchanged: still callable directly
    return decorator

def resolve(name: str) -> Handler:
    try:
        return _HANDLERS[name]
    except KeyError:
        raise LookupError(f"unknown handler {name!r}; known: {sorted(_HANDLERS)}") from None

@register("email")
def handle_email(message: Message) -> None: ...
```

**Pythonic alternative** — a module-level dict plus a decorator. The decorator returns the
function unchanged, so it stays directly callable and unit-testable without going through the
registry at all.

The one real gotcha: **registration happens at import time**, so a handler in a module nobody
imports is silently absent. Either import the plugin package explicitly in `__init__.py`, or
discover with `pkgutil.iter_modules`, or use entry points (`importlib.metadata.entry_points`)
for genuinely external plugins. "It works locally but not in the container" is almost always
this.

For tests, expose a way to snapshot and restore the dict — a fixture that saves
`_HANDLERS.copy()` and restores it afterwards prevents one test's registration leaking into
the next.

## Confusable with
[Singleton](../creational/singleton.md) · [Repository](repository.md) · [Dependency Injection](dependency-injection.md) · [Simple Factory](../creational/simple-factory.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Simple Factory](../creational/simple-factory.md) · [Strategy](../behavioral/strategy.md) · [Abstract Factory](../creational/abstract-factory.md) · [Dependency Injection](dependency-injection.md)

"Plugin registry" — named implementations registered at import and constructed on demand — is
Registry plus [Factory Method](../creational/factory-method.md). Resolve at the composition
root and inject the result, rather than letting classes pull from the registry themselves.

