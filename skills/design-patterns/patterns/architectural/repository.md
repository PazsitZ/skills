# Repository

**Category** architectural · **Frequency** Common

## Intent
Hide persistence behind a collection-like interface, so callers ask for domain objects
instead of writing queries.

## Reach for this when
- SQL strings, HTTP calls, or file paths are interleaved with business logic
- The same query is written slightly differently in several places, and they have drifted
- Tests need an in-memory substitute, and currently require a live database
- The storage backend may change, or the same domain must read from more than one
- Domain code is importing driver types (cursors, result rows, ORM sessions) and passing
  them around

## Do NOT reach for this when
- The application *is* the data layer — a thin CRUD service gains nothing from a second
  abstraction over the ORM
- Your ORM already provides this. A repository that wraps `Session.query()` one-for-one is a
  rename, not a boundary
- Queries need database-specific capability — window functions, full-text search, geospatial
  indexes. A backend-neutral interface that leaks those is a fiction
- There is one caller and one query. A module-level function is a repository already
- You need a *service* lookup rather than *data* access — that is a [Registry](registry.md)

## Cost
An interface plus an implementation per backend, and a mapping layer between rows and domain
objects. Leaky abstraction is the standard failure: pagination, transactions, eager loading
and locking all want to cross the boundary, and each concession erodes the point of it. A
naive interface invites N+1 queries because callers cannot see what each call costs.

## Java (17+)
```java
interface OrderRepository {
    Optional<Order> findById(OrderId id);
    List<Order> findPendingFor(CustomerId customer);
    void save(Order order);
}

final class SqlOrderRepository implements OrderRepository {
    private final DataSource dataSource;

    SqlOrderRepository(DataSource dataSource) { this.dataSource = dataSource; }

    public Optional<Order> findById(OrderId id) {
        // SQL lives here and nowhere else
    }
}

final class InMemoryOrderRepository implements OrderRepository {
    private final Map<OrderId, Order> store = new ConcurrentHashMap<>();
    public Optional<Order> findById(OrderId id) { return Optional.ofNullable(store.get(id)); }
    public void save(Order order) { store.put(order.id(), order); }
}
```

**Note the method names** — `findPendingFor(customer)` expresses a *domain* question. A
repository exposing `find(String whereClause)` has published SQL through a Java signature and
provides no isolation at all. Name methods after the question, not the query.

## Python
```python
from typing import Protocol

class OrderRepository(Protocol):
    async def get(self, order_id: OrderId) -> Order | None: ...
    async def pending_for(self, customer: CustomerId) -> list[Order]: ...
    async def save(self, order: Order) -> None: ...

class SqlOrderRepository:
    def __init__(self, pool: Pool) -> None:
        self._pool = pool

    async def get(self, order_id: OrderId) -> Order | None:
        row = await self._pool.fetchrow("SELECT ... WHERE id = $1", order_id)
        return Order.from_row(row) if row else None

class InMemoryOrderRepository:                    # the test double, no mocking needed
    def __init__(self) -> None:
        self._store: dict[OrderId, Order] = {}

    async def get(self, order_id: OrderId) -> Order | None:
        return self._store.get(order_id)
```

**Pythonic alternative** — a `Protocol` and two plain classes; no ABC inheritance, so the
in-memory version does not import the SQL one. That in-memory implementation is the main
payoff: tests get a real object with real behavior instead of a mock with stubbed return
values, and they catch bugs mocks cannot.

For smaller applications the repository is a **module** of functions —
`orders.get(id)`, `orders.save(order)` — with the `Protocol` introduced only when a second
implementation actually appears. Do not build the interface before the second implementation
exists; see the STOP gate in the catalog.

> ⚠ **Contested** — whether to layer a repository over an ORM at all is a long-running
> argument. One camp holds that an ORM's data-mapper *is* the repository and wrapping it is
> pure ceremony; the other holds that domain code should never import ORM types. Both ship
> working systems. Follow the surrounding codebase rather than converting it.

## Confusable with
[Registry](registry.md) · [Facade](../structural/facade.md) · [Proxy](../structural/proxy.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Dependency Injection](dependency-injection.md) · [Cache-Aside](cache-aside.md) · [Simple Factory](../creational/simple-factory.md) · [Null Object](../behavioral/null-object.md)

Repositories are the canonical thing to inject: construct one at the composition root and
pass it in, so tests can substitute the in-memory version.

