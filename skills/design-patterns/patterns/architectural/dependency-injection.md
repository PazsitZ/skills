# Dependency Injection

**Category** architectural · **Frequency** Common

## Intent
Give an object its collaborators from outside instead of letting it construct or look them up.

## Reach for this when
- A class constructs its own dependencies, so tests must patch imports or monkeypatch modules
  to isolate anything
- The same collaborator must differ by environment: real client in production, fake in tests,
  stub in local development
- Wiring is scattered — several places each build their own copy of something that should be
  shared
- You want the dependency graph visible in one place rather than implied by import statements

## Do NOT reach for this when
- The dependency is a pure function or a value with no I/O and no state. Injecting `math.sqrt`
  is ceremony
- The collaborator will never vary and never needs faking — a plain data structure, a stdlib
  container
- You would be reaching for a **container framework** for a small application. Manual wiring
  at one composition root is simpler, traceable, and fails at startup rather than at runtime
- The class has accumulated eight constructor parameters. That is a signal the class does too
  much; injecting them all does not fix it

## Cost
Object graphs must be assembled somewhere, and that composition root grows. Reading the code
no longer tells you what implementation runs — you must find the wiring. Container frameworks
add reflection, startup cost, and error messages that surface far from the mistake. Taken too
far, every class takes an interface nobody has a second implementation of.

## Java (17+)
```java
final class OrderService {
    private final OrderRepository repository;      // injected
    private final PaymentGateway payments;         // injected
    private final Clock clock;                     // injected — makes time testable

    OrderService(OrderRepository repository, PaymentGateway payments, Clock clock) {
        this.repository = repository;
        this.payments = payments;
        this.clock = clock;
    }
}

// composition root — the one place that knows concrete types
var service = new OrderService(
    new SqlOrderRepository(dataSource),
    new StripeGateway(apiKey),
    Clock.systemUTC());
```

**Constructor injection, not field injection** — a constructor makes dependencies mandatory
and the object valid the moment it exists. Framework-annotated field injection (`@Inject` on
a private field) allows half-constructed objects and hides the dependency list from anyone
reading the constructor.

Injecting `Clock` is the highest-value example in this doc: it turns "this test fails at
midnight" into a deterministic test.

## Python
```python
class OrderService:
    def __init__(
        self,
        repository: OrderRepository,
        payments: PaymentGateway,
        now: Callable[[], datetime] = lambda: datetime.now(UTC),
    ) -> None:
        self._repository = repository
        self._payments = payments
        self._now = now

# composition root
service = OrderService(
    repository=SqlOrderRepository(pool),
    payments=StripeGateway(api_key),
)
```

**Pythonic alternative** — pass the dependency as a constructor or function argument, with a
default for the production case. Python needs no container: functions and classes are
first-class values, so `now=lambda: fixed_time` in a test is the whole mechanism.

Two notes. **Default arguments give you the best of both** — callers get the real thing for
free, tests override one parameter, and nothing needs configuring. But never use a *mutable*
or *constructed* default (`repository: Repo = SqlRepo()`), because it is evaluated once at
import time; use `None` and construct inside, or pass a factory.

For the common web-framework case, the framework's own mechanism is the right one — FastAPI's
`Depends`, for instance — rather than a separate DI library.

If you find yourself writing `@patch("module.OrderService._repository")` in tests, that is the
signal this pattern is missing. Patching is what you do when you cannot inject.

> ⚠ **Contested** — whether Python projects should adopt a DI *container* (`dependency-injector`,
> `injector`) or stick to manual wiring is genuinely disputed. Containers pay off in large
> applications with deep graphs and many environments; below that they add indirection for
> little gain. Manual wiring is the safer default. Follow the surrounding codebase.

## Confusable with
[Registry](registry.md) · [Factory Method](../creational/factory-method.md) · [Strategy](../behavioral/strategy.md) — see [disambiguation](../../references/disambiguation.md)

DI *pushes* dependencies in; a Registry is *pulled* from. Pull-based lookup (service locator)
hides dependencies from the constructor signature and is generally the weaker of the two.

## Composes with
[Repository](repository.md) · [Strategy](../behavioral/strategy.md) · [Null Object](../behavioral/null-object.md) · [Abstract Factory](../creational/abstract-factory.md) · [Registry](registry.md)

Strategy and DI are the same mechanism viewed from different ends: the strategy is what gets
injected.

