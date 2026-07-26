# Flyweight

**Category** structural · **Frequency** Situational

## Intent
Share one instance across many uses by moving everything that varies out of the object.

## Reach for this when
- You have measured a memory or allocation problem caused by very many similar objects
- The objects split cleanly into **intrinsic** state (shared, immutable, few distinct values)
  and **extrinsic** state (per-use, passed in as arguments)
- The distinct-value count is small relative to the instance count: 40 glyph shapes across
  a million characters, 8 tile types across a large map
- The shared part is genuinely immutable

## Do NOT reach for this when
- **You have not measured.** This is an optimisation. Applied speculatively it buys nothing
  and costs clarity
- The objects hold per-instance mutable state. Sharing them then creates cross-talk bugs
- The intrinsic/extrinsic split would be artificial. If almost everything varies, there is
  nothing to share
- The objects are lent out exclusively and returned rather than used concurrently — that is
  an [Object Pool](../creational/object-pool.md)
- The language already interns the values. Small integers, short strings and enum constants
  are shared for you

## Cost
Splits a coherent object into a shared half and a pile of arguments threaded through every
call — the API gets worse and reading the code gets harder. The shared instances must be
immutable, and enforcing that is on you. The factory holding them lives as long as the
program, so it is a leak if entries are never evicted.

## Java (17+)
```java
record TeaType(String blend) {}                 // intrinsic: shared, immutable

final class TeaMaker {
    private final Map<String, TeaType> cache = new ConcurrentHashMap<>();

    TeaType make(String blend) {
        return cache.computeIfAbsent(blend, TeaType::new);   // one instance per blend
    }
}

final class TeaShop {
    private final Map<Integer, TeaType> orders = new HashMap<>();   // table → shared tea

    void takeOrder(String blend, int table) {   // table is the extrinsic state
        orders.put(table, teaMaker.make(blend));
    }
}
```

**Classic form** — unchanged. Note that Java already does this for you in several places:
`Integer.valueOf` caches −128…127, string literals are interned, and enum constants are
singletons. Check whether the JDK already shares your values before building a cache.

## Python
```python
from functools import lru_cache

@dataclass(frozen=True)
class TeaType:                                   # intrinsic: shared, immutable
    blend: str

@lru_cache(maxsize=None)
def tea_type(blend: str) -> TeaType:
    return TeaType(blend)                        # one instance per blend

assert tea_type("karak") is tea_type("karak")    # same object
```

**Pythonic alternative** — `@functools.lru_cache` (or `@cache`) on a factory function *is*
the flyweight factory, in one line and thread-safe. `maxsize=None` keeps every distinct
value forever, which is what you want for a bounded key space and a leak for an unbounded one.

Python interns small integers and many strings already, so measure before building anything.
When the real problem is per-instance `__dict__` overhead across millions of objects, the
higher-leverage fix is usually `__slots__` — it cuts memory per instance without splitting
the object's state apart:

```python
@dataclass(frozen=True, slots=True)
class Point:
    x: float
    y: float
```

## Confusable with
[Object Pool](../creational/object-pool.md) · [Singleton](../creational/singleton.md) · [Cache-Aside](../architectural/cache-aside.md) · [Facade](facade.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Composite](composite.md) · [State](../behavioral/state.md) · [Strategy](../behavioral/strategy.md) · [Interpreter](../behavioral/interpreter.md) · [Simple Factory](../creational/simple-factory.md)

Stateless State and Strategy objects are ideal flyweights — having no per-caller state, one
shared instance serves everyone. Flyweight is also how Composite shares identical leaf nodes.

