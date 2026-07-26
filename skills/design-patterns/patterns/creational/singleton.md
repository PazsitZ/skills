# Singleton

**Category** creational · **Frequency** Situational ⚠

## Intent
Guarantee a class has exactly one instance, and give the program one way to reach it.

> ⚠ Widely regarded as an anti-pattern. It introduces global mutable state, couples every
> user to a concrete class, and is awkward to replace in tests. It has legitimate uses —
> read *Do NOT reach for this when* before using it.

## Reach for this when
- The thing genuinely cannot be duplicated: a hardware device handle, a process-wide lock,
  a single OS resource
- Duplicate instances would be *incorrect*, not merely wasteful
- The instance is immutable after construction, so shared access carries no risk
- A registry or cache must be shared process-wide *and* you have no injection seam

## Do NOT reach for this when
- You just want convenient access. That is a global variable wearing a costume — pass the
  object in instead. See [Dependency Injection](../architectural/dependency-injection.md)
- The instance holds mutable state that tests will need to reset. Cross-test pollution
  from a leaked singleton is a classic afternoon lost
- You have several processes or workers. "One instance" then means one *per process*,
  which is usually not the invariant you wanted
- You need one shared *lookup* rather than one *instance* — that is a
  [Registry](../architectural/registry.md)
- The instance needs configuration. A singleton that must be initialised before first use
  has an ordering hazard baked into it

## Cost
Global state: a change in one place can surface anywhere, and the coupling is invisible at
call sites. Users depend on a concrete class rather than an interface, so substituting a
fake in tests requires patching. Lazy initialisation needs thread-safety care. Teardown
order at process exit becomes your problem.

## Java (17+)
```java
enum Configuration {
    INSTANCE;

    private final Map<String, String> values = loadOnce();

    String get(String key) { return values.get(key); }
}

String dsn = Configuration.INSTANCE.get("database.url");
```

**Why `enum`** — the JVM guarantees a single instance, and it is serialization-safe and
reflection-safe for free. The classic `private static instance` + `getInstance()` + private
constructor + double-checked locking is all machinery to reproduce what `enum` gives you in
one keyword. Use the classic form only when the singleton must extend a class (enums cannot)
or must be lazily built from runtime configuration.

## Python
```python
# config.py
from dataclasses import dataclass

@dataclass(frozen=True)
class Configuration:
    database_url: str
    timeout_s: float

config = Configuration(                       # module-level: created once, on first import
    database_url=os.environ["DATABASE_URL"],
    timeout_s=float(os.environ.get("TIMEOUT_S", 30)),
)
```
```python
from config import config                      # every importer sees the same object
```

**Pythonic alternative** — a module-level object. Python modules are singletons already:
the import system caches them in `sys.modules`, so a module-level instance is created once
and shared, with no `__new__` override, no metaclass, and no lock. Writing a `Singleton`
metaclass in Python is reimplementing the import system.

If it must be lazy, use `@functools.cache` on a factory function — you get one instance,
built on first call, thread-safe, and `.cache_clear()` gives tests a reset hook that a
metaclass singleton does not:

```python
@functools.cache
def get_config() -> Configuration: ...
```

> ⚠ **Contested** — whether module-level state counts as "acceptable" or is the same
> anti-pattern in cheaper clothes is a genuine disagreement. It shares the testability
> problem; it avoids the ceremony. Teams that inject everything will reject both. Follow
> the surrounding codebase.

## Confusable with
[Registry](../architectural/registry.md) · [Object Pool](object-pool.md) · [Facade](../structural/facade.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Abstract Factory](abstract-factory.md) · [Facade](../structural/facade.md) · [Object Pool](object-pool.md) · [Null Object](../behavioral/null-object.md) · [State](../behavioral/state.md)

Facades, stateless State objects and Null Objects are commonly singletons — they hold no
per-caller state, so one shared instance is safe.

