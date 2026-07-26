# Retry with Backoff

**Category** architectural · **Frequency** Common

## Intent
Re-attempt a failed operation with growing, randomised delays instead of failing immediately
or hammering.

## Reach for this when
- Failures are **transient**: network blips, timeouts, 429 rate limits, 503s, deadlock
  victims, leader elections
- The operation is **idempotent**, or can be made so with an idempotency key
- A short delay genuinely improves the odds — the dependency is recovering, not broken
- The caller can afford the added latency

## Do NOT reach for this when
- **The operation is not idempotent.** Retrying a payment, an email, or a non-idempotent POST
  can double it. Fix idempotency first, or do not retry
- The error is permanent: 400, 401, 403, 404, validation failures. Retrying a bad request just
  makes the same bad request more times
- The dependency is *down* rather than flaky. Retrying then adds load to something already
  failing — use a [Circuit Breaker](circuit-breaker.md)
- Retries are already happening at another layer. Stacked retries multiply: 3 retries at three
  layers is 27 requests from one call
- There is **no jitter**. Synchronised retries from many clients produce a thundering herd that
  re-breaks the dependency at each interval

## Cost
Latency for the caller is now the sum of all attempts plus all delays — set a *total* budget,
not just an attempt count. Amplifies load exactly when a dependency is least able to take it.
Duplicate side effects if idempotency was assumed rather than verified. Makes systems harder
to reason about: a request that "succeeded" may have taken 30 seconds and three attempts.

## Java (17+)
```java
static <T> T withRetry(Supplier<T> action, int maxAttempts, Duration base)
        throws InterruptedException {

    for (int attempt = 1; ; attempt++) {
        try {
            return action.get();
        } catch (TransientException e) {           // only retryable failures
            if (attempt >= maxAttempts) throw e;

            long exponential = base.toMillis() * (1L << (attempt - 1));
            long capped      = Math.min(exponential, Duration.ofSeconds(20).toMillis());
            long jittered    = ThreadLocalRandom.current().nextLong(capped + 1);

            Thread.sleep(jittered);                // full jitter: uniform in [0, capped]
        }
    }
}
```

**Catch the right exception** — `TransientException`, never `Exception`. Retrying on a
`NullPointerException` retries your own bug three times and hides it. Classify errors
explicitly: timeouts and 5xx retryable, 4xx not.

**Full jitter** — sleeping a uniform random value in `[0, capped]` rather than the exponential
value itself. Plain exponential backoff keeps clients synchronised; full jitter spreads them
out and is what AWS's guidance recommends. Always cap the delay.

## Python
```python
import asyncio, random

async def with_retry(
    action: Callable[[], Awaitable[T]],
    *,
    max_attempts: int = 4,
    base: float = 0.2,
    cap: float = 20.0,
    deadline: float = 30.0,
) -> T:
    started = time.monotonic()
    for attempt in range(1, max_attempts + 1):
        try:
            return await action()
        except TransientError:
            elapsed = time.monotonic() - started
            if attempt >= max_attempts or elapsed >= deadline:
                raise
            delay = random.uniform(0, min(cap, base * 2 ** (attempt - 1)))  # full jitter
            await asyncio.sleep(min(delay, deadline - elapsed))
    raise AssertionError("unreachable")
```

**Pythonic alternative** — use `tenacity`. It covers attempt limits, wait strategies, jitter,
retry predicates and total timeouts, and it is far better tested than a hand-rolled loop:

```python
@retry(retry=retry_if_exception_type(TransientError),
       wait=wait_random_exponential(multiplier=0.2, max=20),
       stop=stop_after_delay(30))
async def fetch(url: str) -> Response: ...
```

Note the two independent limits above: **attempts** and a **total deadline**. Attempts alone
is not enough — four attempts against a 10-second timeout is 40 seconds of latency the caller
never agreed to. `stop_after_delay` is usually the more important of the two.

In async code, `asyncio.sleep` yields the loop, so retries do not block other work — but they
do hold whatever resources the coroutine already acquired, such as a pooled connection. Release
those before sleeping.

## Confusable with
[Circuit Breaker](circuit-breaker.md) · [Chain of Responsibility](../behavioral/chain-of-responsibility.md) · [Proxy](../structural/proxy.md) — see [disambiguation](../../references/disambiguation.md)

Retry says "try again, more slowly". Circuit Breaker says "stop trying entirely for a while".
They address different failures and are normally used together.

## Composes with
[Circuit Breaker](circuit-breaker.md) · [Command](../behavioral/command.md) · [Proxy](../structural/proxy.md) · [Decorator](../structural/decorator.md)

Retry belongs **inside** the breaker: retry the transient blips, and let the breaker count only
calls that exhausted their retries. Inverting the nesting turns every breaker-permitted call
into a retry storm.

