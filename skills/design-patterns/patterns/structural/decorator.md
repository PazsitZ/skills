# Decorator

**Category** structural · **Frequency** Common

## Intent
Add responsibilities to an individual object at runtime by wrapping it in something that
shares its interface.

> **Naming trap** — the GoF Decorator is **not** Python's `@decorator` syntax and **not**
> Java's `@Annotation`. Python's `@` applies a function to a function at definition time;
> GoF Decorator wraps an *object instance* at runtime, and stacks. They occasionally
> coincide (a `@retry` decorator is arguably both) but they are different mechanisms.
> See the Python section.

## Reach for this when
- Responsibilities must be added to *some* instances, not to the whole class
- The additions must **stack** in caller-chosen combinations — logging + retry + caching,
  and any subset of them
- Subclassing would explode combinatorially: `LoggedCachedRetryingClient` is the smell
- The wrapping decision is made at runtime, from config or per request

## Do NOT reach for this when
- The behavior belongs to *every* instance. Put it in the class
- There is exactly one wrapper and callers never assemble it — that is a [Proxy](proxy.md)
- The interface must change — that is an [Adapter](adapter.md)
- You are replacing behavior rather than adding to it — that is
  [Strategy](../behavioral/strategy.md). Decorator changes the skin, Strategy changes the guts
- The stack is fixed and never varies. A single wrapper class or a plain function is clearer

## Cost
Deep wrap stacks make debugging genuinely unpleasant: stack traces gain a frame per layer,
and identity checks (`is`, `==`, `instanceof`) fail against the inner object. Order matters
and is invisible at the call site — retry-outside-cache behaves differently from
cache-outside-retry, with nothing in the type system to warn you.

## Java (17+)
```java
interface Coffee {
    int cost();
    String description();
}

record SimpleCoffee() implements Coffee {
    public int cost() { return 10; }
    public String description() { return "Simple coffee"; }
}

record WithMilk(Coffee inner) implements Coffee {
    public int cost() { return inner.cost() + 2; }
    public String description() { return inner.description() + ", milk"; }
}

record WithWhip(Coffee inner) implements Coffee {
    public int cost() { return inner.cost() + 5; }
    public String description() { return inner.description() + ", whip"; }
}

Coffee order = new WithWhip(new WithMilk(new SimpleCoffee()));
order.cost();          // 17
order.description();   // "Simple coffee, milk, whip"
```

**Classic form** — an abstract `CoffeeDecorator` base holding the wrapped reference, so
concrete decorators inherit the forwarding. Useful when the interface is wide and most
decorators pass most methods straight through; `record` is better when the interface is
narrow, since it removes the constructor and field boilerplate entirely.

## Python
```python
class Coffee(Protocol):
    def cost(self) -> int: ...
    def description(self) -> str: ...

@dataclass(frozen=True)
class SimpleCoffee:
    def cost(self) -> int: return 10
    def description(self) -> str: return "Simple coffee"

@dataclass(frozen=True)
class WithMilk:
    inner: Coffee
    def cost(self) -> int: return self.inner.cost() + 2
    def description(self) -> str: return f"{self.inner.description()}, milk"

order = WithWhip(WithMilk(SimpleCoffee()))
```

**Pythonic alternative** — when the wrapped thing is a *function* rather than an object with
several methods, use the `@` syntax and `functools.wraps`; the stacking semantics are the
same and the syntax is native:

```python
@retry(attempts=3)
@cached(ttl=60)
def fetch(url: str) -> Response: ...
```

Note the ordering rule: decorators apply bottom-up, so `fetch` is wrapped by `cached` first,
then by `retry` — meaning retries happen *outside* the cache. Reading the stack top-down
gives you the call order, which is the opposite of the application order and a routine
source of confusion.

Keep the object form when the thing has multiple methods, holds state, or must be assembled
from configuration at runtime. For wide interfaces where a decorator overrides one method,
`__getattr__` can forward the rest — but it defeats type checkers and hides typos, so prefer
explicit forwarding unless the interface is genuinely large.

## Confusable with
[Proxy](proxy.md) · [Composite](composite.md) · [Adapter](adapter.md) · [Strategy](../behavioral/strategy.md) · [Chain of Responsibility](../behavioral/chain-of-responsibility.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Composite](composite.md) · [Prototype](../creational/prototype.md) · [Strategy](../behavioral/strategy.md) · [Proxy](proxy.md)

Composite and Decorator share a recursive structure and are routinely used together — the
decorator can override properties on part of a composition.

