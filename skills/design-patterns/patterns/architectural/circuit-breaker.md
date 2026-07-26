# Circuit Breaker

**Category** architectural · **Frequency** Common

## Intent
Stop calling a dependency that is failing, fail fast instead, and periodically probe for recovery.

## Reach for this when
- A remote dependency (API, database, model server) can be down for seconds to minutes
- Requests to the failing dependency block on timeouts, exhausting threads, connections, or event-loop slots
- A usable fallback exists — a cache, a cheaper provider, a degraded response
- Retrying is making things worse: the dependency is overloaded and every retry adds load

## Do NOT reach for this when
- Failures are transient and isolated (one dropped packet, one 429). Plain
  [Retry with Backoff](retry-backoff.md) is enough and simpler
- The dependency is local and in-process — a breaker adds state and buys nothing
- There is no fallback and no degraded mode. Failing fast with no alternative just moves
  the error earlier; it does not help the caller
- You have exactly one caller and one dependency at low volume — the accounting costs more
  than the outage

## Cost
Shared mutable state (failure counts, last-failure time, current mode) that must be correct
under concurrency, and per-dependency at that. Introduces a failure mode of its own: a
mistuned threshold trips the breaker on healthy traffic and manufactures the outage it was
meant to contain. Needs metrics to tune, and the state is per-process unless externalized.

## The three modes

| Mode | Behavior | Leaves when |
|---|---|---|
| `CLOSED` | Calls pass through; consecutive failures counted | Failures reach threshold → `OPEN` |
| `OPEN` | Calls rejected immediately, dependency never touched | Cooldown elapses → `HALF_OPEN` |
| `HALF_OPEN` | One trial call allowed through | Trial succeeds → `CLOSED`; trial fails → `OPEN` |

## Java (17+)
```java
final class CircuitBreaker {
    private enum Mode { CLOSED, OPEN, HALF_OPEN }

    private final int threshold;
    private final Duration cooldown;
    private Mode mode = Mode.CLOSED;
    private int consecutiveFailures = 0;
    private Instant openedAt = Instant.EPOCH;

    CircuitBreaker(int threshold, Duration cooldown) {
        this.threshold = threshold;
        this.cooldown = cooldown;
    }

    synchronized <T> T call(Supplier<T> action) {
        if (mode == Mode.OPEN) {
            if (Instant.now().isBefore(openedAt.plus(cooldown))) {
                throw new CircuitOpenException("dependency is down");
            }
            mode = Mode.HALF_OPEN;               // let exactly one trial through
        }
        try {
            T result = action.get();
            mode = Mode.CLOSED;                  // success closes it, from any mode
            consecutiveFailures = 0;
            return result;
        } catch (RuntimeException e) {
            if (mode == Mode.HALF_OPEN || ++consecutiveFailures >= threshold) {
                mode = Mode.OPEN;
                openedAt = Instant.now();
            }
            throw e;
        }
    }
}
```

**Note** — `synchronized` on the whole call serializes every request through the breaker.
Production implementations guard only the state transitions (atomics or a striped lock) and
let the wrapped call run outside the critical section. Prefer a maintained library over
hand-rolling this; the pattern is worth understanding, the concurrency is not worth rewriting.

## Python
```python
import time
from typing import Awaitable, Callable, TypeVar

T = TypeVar("T")

class CircuitOpen(Exception): ...

class CircuitBreaker:
    def __init__(self, threshold: int = 5, cooldown: float = 30.0) -> None:
        self._threshold = threshold
        self._cooldown = cooldown
        self._failures = 0
        self._opened_at = 0.0
        self._mode = "closed"

    async def call(self, action: Callable[[], Awaitable[T]]) -> T:
        if self._mode == "open":
            if time.monotonic() - self._opened_at < self._cooldown:
                raise CircuitOpen("dependency is down")
            self._mode = "half_open"           # let exactly one trial through

        try:
            result = await action()
        except Exception:
            if self._mode == "half_open" or self._failures + 1 >= self._threshold:
                self._mode = "open"
                self._opened_at = time.monotonic()
            self._failures += 1
            raise

        self._mode = "closed"                  # success closes it, from any mode
        self._failures = 0
        return result
```

**Pythonic alternative** — none that removes the pattern; the state machine is the point.
What Python does change is packaging: expose it as a decorator or an `async with` context
manager rather than an explicit `.call()`, so call sites read normally. Keep one breaker
instance *per dependency*, not per call site — a breaker shared across unrelated
dependencies trips on the wrong signal. Under multiple workers the state is per-process,
so either accept per-worker independence or move the counters to shared storage.

Do not catch bare `Exception` in real use: count only the failures that indicate the
dependency is unhealthy (timeouts, connection errors, 5xx). A `ValueError` from bad input
is your bug, and tripping the breaker on it hides it.

## Confusable with
[Retry with Backoff](retry-backoff.md) · [Proxy](../structural/proxy.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Retry with Backoff](retry-backoff.md) · [Chain of Responsibility](../behavioral/chain-of-responsibility.md) · [Cache-Aside](cache-aside.md) · [Proxy](../structural/proxy.md)

Retry sits *inside* the breaker: retry the transient blips, and let the breaker count only
the calls that exhausted their retries. Inverting that nesting means each breaker-permitted
call fans out into a retry storm against a dependency you already know is struggling.

