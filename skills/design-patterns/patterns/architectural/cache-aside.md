# Cache-Aside

**Category** architectural · **Frequency** Common

## Intent
Check the cache first; on a miss, load from the source, populate the cache, and return.

## Reach for this when
- Reads greatly outnumber writes and the same values are requested repeatedly
- The source is slow or expensive: a remote API, a complex query, a heavy computation
- Stale data is tolerable for a bounded window, and you can say how long
- The working set is much smaller than the total data set — otherwise you cache everything and
  hit nothing

## Do NOT reach for this when
- **Correctness requires freshness.** Balances, permissions, inventory counts. A stale
  authorisation decision is a security bug
- Writes are frequent relative to reads. Invalidation then costs more than the hits save
- You have not measured. Caching a fast operation adds a network hop and a consistency problem
  in exchange for nothing
- Every key is requested once. A cache with no reuse is pure overhead
- The library already caches. HTTP clients honour `Cache-Control`; ORMs have identity maps

## Cost
**Invalidation.** Every write path must now remember to invalidate, and the one that forgets
produces a bug that reproduces only under specific timing. Two sources of truth that can
disagree. Cache stampede: when a hot key expires, every concurrent caller misses at once and
they all hit the source together. Cold-start latency after a deploy. Memory that needs bounding
and eviction.

## The three write strategies

| Strategy | Write path | Consistency | Notes |
|---|---|---|---|
| **Cache-aside** | Write source, then invalidate cache | Eventual | Simplest; brief stale window between the two steps |
| **Write-through** | Write cache and source together | Strong-ish | Slower writes; cache never stale |
| **Write-behind** | Write cache, flush to source later | Weak | Fastest writes; data loss window on crash |

Cache-aside is the default. Invalidate rather than update on write — updating races with
concurrent readers, deleting does not.

## Java (17+)
```java
final class CachedUserRepository implements UserRepository {
    private final UserRepository source;
    private final Cache<UserId, User> cache;       // e.g. Caffeine, with expiry and max size

    public Optional<User> findById(UserId id) {
        var cached = cache.getIfPresent(id);
        if (cached != null) return Optional.of(cached);          // hit

        var loaded = source.findById(id);                        // miss: load…
        loaded.ifPresent(user -> cache.put(id, user));           // …and populate
        return loaded;
    }

    public void save(User user) {
        source.save(user);                          // source first…
        cache.invalidate(user.id());                // …then invalidate, never update
    }
}
```

**Use a real cache library** — Caffeine gives you size bounds, TTL, and per-key locking so a
hot key is loaded once rather than by every concurrent misser. `Cache.get(key, loader)` does
the whole read path atomically and is what you should actually call; the expanded version above
just shows the steps.

## Python
```python
class CachedUserRepository:
    def __init__(self, source: UserRepository, cache: Cache, ttl: int = 300) -> None:
        self._source, self._cache, self._ttl = source, cache, ttl

    async def get(self, user_id: UserId) -> User | None:
        cached = await self._cache.get(f"user:{user_id}")
        if cached is not None:
            return User.model_validate_json(cached)              # hit

        user = await self._source.get(user_id)                   # miss: load…
        if user is not None:
            await self._cache.set(f"user:{user_id}",
                                  user.model_dump_json(), ex=self._ttl)   # …populate
        return user

    async def save(self, user: User) -> None:
        await self._source.save(user)                            # source first…
        await self._cache.delete(f"user:{user.id}")              # …then invalidate
```

**Pythonic alternative** — for in-process caching of pure functions, `@functools.lru_cache` or
`@functools.cache` is the whole pattern in one decorator, and `.cache_clear()` gives tests a
reset. It has no TTL, so use it only where entries stay valid for the process's lifetime.

Three things that matter more than the code shape:

- **Namespace and version your keys** (`user:v2:{id}`). Deploying a changed serialisation format
  against old cached values produces deserialisation errors in production; bumping the version
  in the key sidesteps the whole class of problem.
- **Add jitter to the TTL.** Items written together expire together, and everything misses at
  once — the same thundering-herd problem as in
  [Retry with Backoff](retry-backoff.md). `ex=ttl + random.randint(0, ttl // 10)` spreads it.
- **Fail open.** A cache outage should degrade to source reads, not to errors. Wrap cache calls
  so a connection failure logs and returns a miss.

## Confusable with
[Proxy](../structural/proxy.md) · [Flyweight](../structural/flyweight.md) · [Object Pool](../creational/object-pool.md) · [Repository](repository.md) — see [disambiguation](../../references/disambiguation.md)

Cache-aside puts the load-and-populate logic in the caller. Hiding it behind the same interface
as the real object — as in the example above — is Cache-aside implemented *as* a
[Proxy](../structural/proxy.md), which is the usual packaging.

## Composes with
[Proxy](../structural/proxy.md) · [Repository](repository.md) · [Decorator](../structural/decorator.md) · [Circuit Breaker](circuit-breaker.md)

A cache is the natural fallback when a circuit breaker is open: serve stale rather than fail.

