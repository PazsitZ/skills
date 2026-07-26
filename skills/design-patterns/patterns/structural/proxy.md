# Proxy

**Category** structural · **Frequency** Common

## Intent
Stand in for another object behind the *same* interface, adding control over access to it.

## Reach for this when
- Access needs a gate: authentication, authorisation, rate limiting
- Construction is expensive and should be deferred until first real use (virtual proxy)
- Results should be cached transparently, so callers need no change
- The real object lives elsewhere — another process or host — and the call must be
  marshalled (remote proxy)
- You need to log, meter, or count calls without touching the real implementation

## Do NOT reach for this when
- The interface must change — that is an [Adapter](adapter.md)
- Callers assemble the wrapping deliberately and stack several — that is a
  [Decorator](decorator.md). A proxy is transparent and singular; a decorator is chosen and
  composable
- There is no real object behind it, only do-nothing behavior — that is a
  [Null Object](../behavioral/null-object.md)
- The concern is genuinely cross-cutting across many types. A proxy per class does not
  scale; use middleware, an interceptor, or a decorator applied at one boundary
- You are simplifying a *subsystem* rather than guarding one object — that is a
  [Facade](facade.md)

## Cost
Transparency is the whole point and also the hazard: an operation that looks local may be a
network call, a lock acquisition, or an auth check, and nothing at the call site says so.
Identity comparisons against the real object fail. Lazy proxies move failures from
construction time to first-use time, which is usually a worse place to discover them.

## Java (17+)
```java
interface Door {
    void open();
    void close();
}

record LabDoor() implements Door {
    public void open()  { System.out.println("Opening lab door"); }
    public void close() { System.out.println("Closing lab door"); }
}

final class SecuredDoor implements Door {          // same interface
    private final Door door;
    private final Supplier<Boolean> authorized;

    SecuredDoor(Door door, Supplier<Boolean> authorized) {
        this.door = door;
        this.authorized = authorized;
    }

    public void open() {
        if (!authorized.get()) throw new SecurityException("not permitted");
        door.open();                               // delegate once the check passes
    }

    public void close() { door.close(); }
}
```

**Classic form** — identical. Note the design constraint the pattern imposes: `open()` must
keep the interface's signature. The common mistake is adding a parameter
(`open(String password)`), which breaks substitutability — the proxy is then no longer a
`Door` to any existing caller. Push the credential into the proxy's construction, as above.

For cross-cutting cases, `java.lang.reflect.Proxy` generates one dynamically for any
interface, avoiding a hand-written class per type.

## Python
```python
class Door(Protocol):
    def open(self) -> None: ...
    def close(self) -> None: ...

class SecuredDoor:
    def __init__(self, door: Door, authorized: Callable[[], bool]) -> None:
        self._door = door
        self._authorized = authorized

    def open(self) -> None:
        if not self._authorized():
            raise PermissionError("not permitted")
        self._door.open()

    def close(self) -> None:
        self._door.close()
```

**Pythonic alternative** — for a narrow interface, write the forwarding explicitly as above.
For a wide one, `__getattr__` forwards everything you do not override:

```python
class LoggingProxy:
    def __init__(self, target: object) -> None:
        self._target = target

    def __getattr__(self, name: str):             # only called on attribute miss
        attr = getattr(self._target, name)
        if not callable(attr):
            return attr
        def wrapper(*args, **kwargs):
            log.info("calling %s", name)
            return attr(*args, **kwargs)
        return wrapper
```

This is powerful and correspondingly risky: it silently forwards typos, defeats type
checkers and autocomplete, and does not intercept dunder methods (`len()`, `[]`, `with`)
because those are looked up on the type, not the instance. Use it for logging and metering
proxies; use explicit forwarding for anything security-relevant.

Two lighter alternatives worth checking first: `functools.cached_property` covers lazy
initialisation of a single attribute, and `@property` covers guarding one field's access.

## Confusable with
[Decorator](decorator.md) · [Adapter](adapter.md) · [Facade](facade.md) · [Null Object](../behavioral/null-object.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Decorator](decorator.md) · [Cache-Aside](../architectural/cache-aside.md) · [Circuit Breaker](../architectural/circuit-breaker.md) · [Object Pool](../creational/object-pool.md)

