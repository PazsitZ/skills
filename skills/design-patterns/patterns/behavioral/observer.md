# Observer

**Category** behavioral · **Frequency** Common

## Intent
Let an object notify a set of dependents automatically whenever its state changes.

## Reach for this when
- One change must reach several interested parties, and the publisher should not know who
  they are
- Subscribers register and unregister at runtime — the set is open-ended
- You are adding a hook point for extensions: plugins, lifecycle callbacks, domain events
- UI must track a model, or a cache must invalidate on writes, without the model importing
  either

## Do NOT reach for this when
- There is exactly one listener and there always will be. Call it directly
- The subscribers are fixed and known at compile time. A direct call is clearer than a
  registration you must trace to understand
- The notification must be ordered, transactional, or guaranteed delivered. Observer gives
  you none of those — you need a real queue
- Subscribers need to talk *back*, or to each other. That is a [Mediator](mediator.md)
- The listeners form a preference order and only one should act — that is
  [Chain of Responsibility](chain-of-responsibility.md)

## Cost
Control flow becomes hard to follow: nothing at the notification site says who will run, so
"what happens when I save?" requires finding every registration. Memory leaks are the classic
failure — a subscriber that never unregisters keeps itself and its whole object graph alive.
One slow or throwing observer affects everyone else unless you isolate them. Cascading
notifications can loop.

## Java (17+)
```java
interface Observer<T> {
    void onEvent(T event);
}

final class EmploymentAgency {
    private final List<Observer<JobPost>> observers = new CopyOnWriteArrayList<>();

    void attach(Observer<JobPost> observer) { observers.add(observer); }
    void detach(Observer<JobPost> observer) { observers.remove(observer); }

    void addJob(JobPost post) {
        for (var observer : observers) {
            try {
                observer.onEvent(post);
            } catch (RuntimeException e) {          // one bad observer must not
                log.warn("observer failed", e);     // break the others
            }
        }
    }
}

agency.attach(post -> System.out.println("New job: " + post.title()));
```

**Lambda collapse** — a single-method observer is a functional interface, so subscribers are
lambdas or method references; no `JobSeeker implements Observer` class needed.
`CopyOnWriteArrayList` avoids `ConcurrentModificationException` when an observer
unsubscribes during notification, which is a routine occurrence.

Java's built-in `Observable` was deprecated in Java 9 — do not use it. For anything
substantial, prefer an event bus or a reactive library over hand-rolling.

## Python
```python
from typing import Callable

Listener = Callable[[JobPost], None]

class EmploymentAgency:
    def __init__(self) -> None:
        self._listeners: list[Listener] = []

    def subscribe(self, listener: Listener) -> Callable[[], None]:
        self._listeners.append(listener)
        return lambda: self._listeners.remove(listener)   # hand back an unsubscribe

    def add_job(self, post: JobPost) -> None:
        for listener in list(self._listeners):            # copy: listeners may unsubscribe
            try:
                listener(post)
            except Exception:
                log.exception("listener failed")          # isolate failures
```

**Pythonic alternative** — a list of plain callables. No `Observer` base class, no
`on_job_posted` naming ceremony: functions, bound methods and lambdas all subscribe directly.

Two details that matter more than the pattern itself. **Return an unsubscribe callable** from
`subscribe`, as above — it is far harder to leak a subscription when the way to remove it is
handed to you. And **iterate over a copy** (`list(self._listeners)`), because a listener that
unsubscribes itself during notification will otherwise mutate the list mid-loop.

If subscribers are objects that should not be kept alive by the subscription, hold
`weakref.WeakMethod` references — but note that anonymous lambdas have no other reference and
will be collected immediately, which is its own trap. For async code, `asyncio.gather` over
listener coroutines runs them concurrently; use `return_exceptions=True` so one failure does
not cancel the rest.

## Confusable with
[Mediator](mediator.md) · [Chain of Responsibility](chain-of-responsibility.md) · [Command](command.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Mediator](mediator.md) · [Composite](../structural/composite.md) · [Command](command.md)

A Mediator can use Observer to register its colleagues dynamically rather than knowing them
up front.

