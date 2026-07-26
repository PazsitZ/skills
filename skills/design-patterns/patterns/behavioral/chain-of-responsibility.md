# Chain of Responsibility

**Category** behavioral · **Frequency** Situational

## Intent
Offer a request to a sequence of candidate handlers until one accepts it.

## Reach for this when
- Several handlers *could* deal with a request and which one applies is known only at runtime
- Handlers have a natural preference order — try the cheap one, fall back to the expensive one
- The set of handlers should be configurable or extensible without editing the sender
- Fallback across providers: try the primary, then the secondary, then the cache

## Do NOT reach for this when
- **Every** stage must run and transform the value — that is a
  [Pipeline](../architectural/pipeline.md). Chain stops at the first acceptor; a pipeline
  never stops
- Exactly one handler is ever correct and it can be looked up. Use a dict; walking a chain
  to find what a lookup would give you directly is slower and harder to follow
- The order does not matter. Then there is no chain, just a set
- Nobody may handle the request and that must be an error. Chains fail silently by default —
  you have to add an explicit end-of-chain case, and forgetting to is the classic bug

## Cost
No guarantee anyone handles the request. Debugging means tracing the whole chain to find
where a request was swallowed or why the wrong handler took it. Handler order is set far
from the handlers themselves, so behavior changes with wiring that is invisible at the point
of failure. Long chains cost a call per link.

## Java (17+)
```java
abstract class Account {
    private Account next;
    protected double balance;

    Account setNext(Account next) { this.next = next; return next; }

    void pay(double amount) {
        if (canPay(amount)) {
            System.out.printf("Paid %.2f using %s%n", amount, getClass().getSimpleName());
        } else if (next != null) {
            next.pay(amount);                       // pass it on
        } else {
            throw new IllegalStateException("no account has sufficient balance");
        }
    }

    private boolean canPay(double amount) { return balance >= amount; }
}

var bank = new Bank(100);
bank.setNext(new Paypal(200)).setNext(new Bitcoin(300));
bank.pay(259);      // Bank declines → Paypal declines → Bitcoin pays
```

**Classic form** — as above. The modern alternative for simple cases is a `List<Handler>`
plus a loop, which keeps the ordering visible in one place instead of scattered across
`setNext` calls:

```java
handlers.stream().filter(h -> h.canHandle(request)).findFirst()
        .orElseThrow(() -> new IllegalStateException("unhandled"))
        .handle(request);
```

## Python
```python
from typing import Callable, Iterable

Handler = Callable[[Request], Response | None]     # None means "not mine"

def dispatch(handlers: Iterable[Handler], request: Request) -> Response:
    for handle in handlers:
        response = handle(request)
        if response is not None:
            return response
    raise NoHandlerError(request)                  # explicit end of chain
```

**Pythonic alternative** — an ordered list of callables and a `for` loop, not a linked list
of objects each holding `self._next`. The loop puts the chain's order in one readable place,
makes it trivially reconfigurable, and removes the recursion. The `next`-pointer form earns
its place only when handlers must genuinely restructure the chain at runtime, or when a
[Composite](../structural/composite.md) tree supplies the successors (a node's parent).

Keep the "unhandled" case explicit — raising at the end of the loop, as above. A chain that
silently returns `None` when nothing matched is the most common bug in this pattern.

## Confusable with
[Pipeline](../architectural/pipeline.md) · [Decorator](../structural/decorator.md) · [Command](command.md) · [Mediator](mediator.md) · [Observer](observer.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Command](command.md) · [Composite](../structural/composite.md) · [Circuit Breaker](../architectural/circuit-breaker.md)

"Fallback chain" — try providers in preference order, skipping any the breaker knows is
down — is this pattern plus [Circuit Breaker](../architectural/circuit-breaker.md).

