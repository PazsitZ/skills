# Dependency Inversion Principle

**Letter** D · **Coined** Robert C. Martin, 1996 · **Violation frequency** Very common

## Intent
High-level policy must not depend on low-level detail. Both depend on an abstraction.

## What it actually says
Two clauses, and the second is the one people drop:

1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. **Abstractions should not depend on details. Details should depend on abstractions.**

What gets *inverted* is the direction of the source dependency. Without DIP, `OrderService` (policy)
imports `PostgresOrderStore` (detail), so the arrow runs from important code to replaceable code.
With DIP, both point at `OrderStore`, and the arrow from the detail now runs *upward* — against the
direction of control flow. That inversion is the entire principle.

Clause 2 is what determines whether you actually did it. **The abstraction belongs to the consumer.**
If `OrderStore` lives in the persistence package, is named `IOrderRepository`, and exposes
`executeQuery(String sql)`, you have not inverted anything — you have added an interface that leaks
Postgres upward. Put the abstraction in the module that *needs* it, express it in that module's
vocabulary, and let the implementation reach up to satisfy it.

**DIP ≠ DI ≠ IoC.** These are three different things and conflating them is the most common
confusion in SOLID:

| Term | What it is | Example |
|---|---|---|
| **Dependency Inversion Principle** | A *design principle* about which way source dependencies point | `OrderService` depends on an `OrderStore` abstraction it owns |
| **Dependency Injection** | A *technique* for supplying collaborators from outside | `OrderService(store)` — passed to the constructor |
| **Inversion of Control** | A *control-flow* property: the framework calls you | A web framework invoking your handler; "don't call us, we'll call you" |

You can inject a concrete class and satisfy DI while violating DIP. You can satisfy DIP with no
container anywhere. A DI container is an implementation convenience, not the principle.

## Symptoms of violation
- Business logic constructs its own collaborators: `new PostgresClient()`, `requests.get(...)`,
  `open(path)`, `datetime.now()` inline in a domain method
- Tests need `monkeypatch`, `unittest.mock.patch`, or a static mocking framework to isolate
  anything — patching is the tax you pay for a dependency you cannot pass in
- Unit tests require a live database, a network, or a clock to pass
- A domain module's import list contains `psycopg`, `boto3`, `redis`, `smtplib`
- The interface exists but lives in the low-level package and is named after the implementation
  (`IPostgresRepository`), or its methods expose implementation vocabulary (`executeSql`, `getRow`)
- Swapping a vendor means editing files all through the application, not just the adapter

## Do NOT over-apply when
- **There is one implementation and there will only ever be one.** An interface with a single
  implementor is a jump the reader must make for nothing. "We might swap it later" is not a second
  implementation. Note the exception: *testability is a legitimate second implementation* — if the
  real collaborator is a network, a clock, or a payment gateway, the fake counts and the seam is
  justified on day one
- The dependency is a stable, ubiquitous part of the platform. Nobody should abstract `List`,
  `json`, or `math`. Abstract what is *volatile*: I/O, third-party services, time, randomness, the
  filesystem
- Inverting would require an interface per data class. DIP is about depending on volatile *behavior*,
  not about wrapping every type
- The module is a leaf script with no policy in it. A 40-line CLI that talks to one API does not
  need a port and an adapter
- You are adding a DI container to a codebase with twelve classes. Constructor arguments and one
  composition function in `main` are enough for a very long time

## Cost
Indirection at every call site: reading a flow now means finding what was injected. Construction
moves outward and concentrates somewhere — a composition root, a factory, or a container — and that
place becomes its own thing to understand. Stack traces get longer. Taken too far you get *interface
sprawl*: a parallel hierarchy of one-implementor abstractions that must be kept in sync with the
implementations they wrap, doubling the edit cost of every change.

## Java (17+)
```java
// ✗ violates — policy constructs and imports detail
final class OrderService {
    private final PostgresOrderStore store = new PostgresOrderStore();   // hard-wired
    private final SendGridMailer mailer  = new SendGridMailer();

    void place(Order order) {
        store.insert(order);
        mailer.send(order.customerEmail(), "Order confirmed");
    }
}
```

```java
// ✓ complies — abstractions owned by the policy module, in its own vocabulary
package com.example.orders;                       // <- both interfaces live HERE

public interface OrderStore  { void save(Order order); }
public interface Notifier    { void orderConfirmed(Order order); }

public final class OrderService {
    private final OrderStore store;
    private final Notifier notifier;

    public OrderService(OrderStore store, Notifier notifier) {   // injected
        this.store = store;
        this.notifier = notifier;
    }

    public void place(Order order) {
        store.save(order);
        notifier.orderConfirmed(order);
    }
}
```

```java
// the detail depends upward on the abstraction — this is the inversion
package com.example.infrastructure;

final class PostgresOrderStore implements com.example.orders.OrderStore { /* ... */ }
```

**Modern Java note** — the package placement is the load-bearing part, not the `interface` keyword.
`OrderStore` in `com.example.orders` with `PostgresOrderStore` in `com.example.infrastructure` means
the compile-time arrow runs infrastructure → orders, and `orders` can be compiled and tested with no
database on the classpath. The same interface moved into the infrastructure package satisfies DI and
violates DIP. With JPMS, `module-info.java` can make that arrow structural rather than a convention.

Constructor injection over field injection, always: it makes the dependency list visible, permits
`final`, and needs no container to instantiate in a test.

## Python
```python
# ✗ violates — the only way to test this is to patch the module
import psycopg
from datetime import datetime

class ReportService:
    def run(self, account_id: str) -> Report:
        conn = psycopg.connect(os.environ["DSN"])         # constructs its own detail
        rows = conn.execute("SELECT * FROM tx WHERE ...").fetchall()
        return Report(rows=rows, generated_at=datetime.now())   # and its own clock
```

```python
# ✓ complies — the consumer declares what it needs, and receives it
from typing import Protocol
from collections.abc import Callable
from datetime import datetime

class TransactionSource(Protocol):                # defined in THIS module, not in the DB module
    def for_account(self, account_id: str) -> list[Transaction]: ...

class ReportService:
    def __init__(
        self,
        transactions: TransactionSource,
        now: Callable[[], datetime] = datetime.now,   # the clock is a dependency too
    ) -> None:
        self._transactions = transactions
        self._now = now

    def run(self, account_id: str) -> Report:
        return Report(rows=self._transactions.for_account(account_id), generated_at=self._now())
```

**Pythonic note** — `typing.Protocol` is the sharpest tool in the language for DIP, because
structural typing lets the abstraction live **in the consumer's module while the implementation never
imports it**. `PostgresTransactionSource` satisfies `TransactionSource` without an import, a base
class, or a registration. There is no import arrow at all, which is a stronger inversion than Java's
compile-time one.

Two habits do most of the work. **Inject the clock and the randomness** — `now: Callable[[],
datetime] = datetime.now` costs one parameter, defaults to the real thing in production, and removes
an entire category of flaky test. And **prefer a default argument to a container**: Python's default
parameter values give you the composition root for free in small services; reach for a real DI
framework only when wiring genuinely hurts.

If you find yourself writing `@patch("mymodule.psycopg.connect")`, that is not a testing technique,
it is a DIP violation with a workaround attached.

## Confusable with
[Open/Closed](open-closed.md) · [Interface Segregation](interface-segregation.md) — see
[misreadings](../references/misreadings.md)

## Enforced by
Dependency Injection · Repository · Adapter · Registry · Strategy · Ports and Adapters (hexagonal
architecture), which is DIP applied at the scale of a whole service. In direct tension with
Singleton and with module-level global clients, both of which reintroduce the hard-wired dependency
DIP removes. See [patterns-map](../references/patterns-map.md).
