# Object Pool

**Category** creational · **Frequency** Situational

## Intent
Keep a set of expensive-to-acquire objects alive and hand them out on loan instead of
creating a new one per use.

## Reach for this when
- Acquisition is genuinely expensive: TCP handshakes, TLS negotiation, thread creation,
  loading a model into memory, large buffer allocation
- The acquisition rate is high — the cost is paid over and over
- Objects are reusable after a cheap reset, and only a bounded number are in use at once
- The upstream resource imposes a limit you must respect (max database connections)

## Do NOT reach for this when
- **A pool already exists.** Database drivers, HTTP clients and thread executors all ship
  with one. Hand-rolling a second pool on top is a common and costly mistake
- Construction is cheap. Pooling ordinary objects to "reduce GC pressure" is a
  micro-optimisation that usually loses, and it defeats generational collectors
- Most instances stay checked out simultaneously — then the pool is just a slower allocator
- Objects carry per-user state that must not leak between borrowers, and you cannot
  reliably reset it. A leaked session between two users is a security incident
- You want to *share* instances concurrently rather than lend them exclusively — that is
  [Flyweight](../structural/flyweight.md)

## Cost
The pool becomes a new failure surface: leaked objects never returned, exhaustion under
load, stale entries whose remote peer died, and reset bugs that leak state between
borrowers. It needs sizing, health checks and eviction — all tuning work. Pool exhaustion
turns into a deadlock the moment a borrower waits on something that itself needs the pool.

## Java (17+)
```java
final class ConnectionPool implements AutoCloseable {
    private final ArrayBlockingQueue<Connection> idle;
    private final Supplier<Connection> factory;

    ConnectionPool(int size, Supplier<Connection> factory) {
        this.idle = new ArrayBlockingQueue<>(size);
        this.factory = factory;
        for (int i = 0; i < size; i++) idle.add(factory.get());
    }

    Connection acquire(Duration timeout) throws InterruptedException {
        var conn = idle.poll(timeout.toMillis(), MILLISECONDS);
        if (conn == null) throw new PoolExhaustedException();
        return conn.isValid() ? conn : factory.get();      // replace dead entries
    }

    void release(Connection conn) {
        conn.reset();
        if (!idle.offer(conn)) conn.close();               // pool full: discard
    }

    public void close() { idle.forEach(Connection::close); }
}
```

**Try-with-resources** — expose a lease that returns the object automatically, so a thrown
exception cannot leak it: wrap the borrowed object in an `AutoCloseable` whose `close()`
calls `release()`. Callers then write `try (var lease = pool.acquire()) { … }` and cannot
forget.

## Python
```python
import asyncio
from contextlib import asynccontextmanager

class ConnectionPool:
    def __init__(self, size: int, factory: Callable[[], Awaitable[Connection]]) -> None:
        self._idle: asyncio.Queue[Connection] = asyncio.Queue(maxsize=size)
        self._factory = factory

    @asynccontextmanager
    async def acquire(self, timeout: float = 5.0):
        conn = await asyncio.wait_for(self._idle.get(), timeout)
        try:
            yield conn
        finally:
            await conn.reset()                   # runs even if the body raised
            self._idle.put_nowait(conn)

async with pool.acquire() as conn:
    await conn.execute(...)
```

**Pythonic alternative** — none that removes the pattern, but the packaging matters: expose
it as an `async with` context manager, never as bare `acquire()` / `release()`. The `finally`
block is what guarantees return on the exception path, and a caller cannot forget to write
it. `asyncio.Queue` with a `maxsize` gives you the bound and the waiting for free.

Before writing any of this, check whether the library already pools: `asyncpg.create_pool`,
`httpx.AsyncClient` (connection reuse is built in), `concurrent.futures.ThreadPoolExecutor`.
Reusing one long-lived `AsyncClient` instead of constructing one per request is the pooling
fix in the overwhelming majority of real cases.

## Confusable with
[Flyweight](../structural/flyweight.md) · [Factory Method](factory-method.md) · [Singleton](singleton.md) · [Cache-Aside](../architectural/cache-aside.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Singleton](singleton.md) · [Simple Factory](simple-factory.md) · [Proxy](../structural/proxy.md) · [Circuit Breaker](../architectural/circuit-breaker.md)

