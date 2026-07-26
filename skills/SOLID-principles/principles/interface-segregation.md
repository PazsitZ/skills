# Interface Segregation Principle

**Letter** I · **Coined** Robert C. Martin, mid-1990s (Xerox printer software) ·
**Violation frequency** Common in Java/C#, rare in Python

## Intent
No client should be forced to depend on methods it does not use.

## What it actually says
The subject of the sentence is the **client**, not the interface. ISP does not say "interfaces
should be small" — it says *the dependency a caller takes on should be no wider than what the caller
uses.* A ten-method interface is fine if every client uses all ten. A three-method interface is a
violation if some client uses one and is recompiled, re-mocked, and re-broken whenever the other two
change.

Martin's target was the **fat interface**: a type whose methods are not cohesive, forcing implementors
to write stubs and callers to depend on surface they never touch. Mark Seemann calls these *header
interfaces*, because they are produced by mechanically mirroring a class's public methods, the way a
C++ header mirrors a `.cpp`. Their opposite is Fowler's **role interface**: an interface defined by
what a *caller needs*, named for the role it plays, and usually one to three methods wide.

The key move follows from that. **The consumer defines the interface, not the implementer.** If
`ReportGenerator` needs to read users, it declares `UserReader` with the one method it calls;
`PostgresUserStore` happens to satisfy it. Deriving the interface from the implementation is how fat
interfaces get made.

ISP is SRP applied to the *client-facing surface*: SRP asks who edits the module, ISP asks who
depends on it.

**What it is not.** ISP is not "one method per interface". Taken that far it destroys cohesion —
which is the failure mode below.

## Symptoms of violation
- An implementation throws `UnsupportedOperationException` / `NotImplementedError` for part of the
  interface — this is simultaneously an ISP and an [LSP](liskov-substitution.md) violation, and the
  ISP fix (split the interface) is the one that resolves both
- An implementation has methods whose body is `pass`, `return null`, or `{}`
- A test double must stub eight methods so the test can exercise one
- Adding a method to an interface forces edits in five implementors that do not care about it
- A caller depends on a type where it uses exactly one method — most visible when the parameter is a
  concrete service and the function body calls `.get()` and nothing else
- The interface name is a noun with no role in it: `IUserService`, `IDataManager`, `IRepository<T>`
  with sixteen methods

## Do NOT over-apply when
- **The methods are cohesive around one concept.** Java's `Collection` deliberately keeps `size()`,
  `isEmpty()`, `contains()`, `add()` together: callers use them as a set, and splitting them would
  buy nothing and cost a name per method. Segregation reduces coupling but *also* reduces cohesion —
  past a point the second effect dominates and you get a codebase of single-method interfaces nobody
  can navigate
- You would end up with more interface files than implementation files
- The interface has one implementor and one caller. There is no dependency to narrow
- You are in Python and reaching for `ABC` purely to express ISP. Structural typing already gives
  you segregation for free — see the note below
- The split would be along technical lines (`IReadable` / `IWritable`) when no client actually
  splits that way. Segregate along *observed client roles*, not along an aesthetic taxonomy

## Cost
Names. Every role interface needs one, and naming small interfaces well is genuinely hard —
`UserReader`, `UserFinder`, `UserLookup` all describe the same thing and a codebase will accumulate
all three. Navigation gets worse: "who implements this?" returns a class that implements six role
interfaces, and understanding what it *is* now requires assembling them. Over-segregated codebases
also push complexity into wiring, since a class implementing six interfaces must be registered under
six keys.

## Java (17+)
```java
// ✗ violates — every implementor pays for every method
interface Worker {
    void work();
    void eat();
    void attendStandup();
}

final class RobotWorker implements Worker {
    public void work() { /* ... */ }
    public void eat() { throw new UnsupportedOperationException(); }   // stub
    public void attendStandup() { }                                     // silent no-op
}
```

```java
// ✓ complies — role interfaces, defined by what callers need
@FunctionalInterface interface Workable { void work(); }
@FunctionalInterface interface Feedable { void eat(); }

final class RobotWorker implements Workable {
    public void work() { /* ... */ }
}

final class HumanWorker implements Workable, Feedable {
    public void work() { /* ... */ }
    public void eat()  { /* ... */ }
}

// the caller depends on exactly what it uses
void runShift(List<Workable> crew) { crew.forEach(Workable::work); }
```

**Modern Java note** — a role interface is very often single-method, which makes it a
`@FunctionalInterface`: implementors can be lambdas, and test doubles are one line
(`Workable w = () -> {};`) instead of an eight-method stub class. That test-double cost is the most
reliable everyday signal that an interface is too fat — if a mock needs a framework, the interface
is probably the problem.

Where a fat third-party interface cannot be changed, an Adapter that implements the fat interface and
exposes a narrow one restores segregation for your callers.

## Python
```python
# ✗ violates — the caller takes a dependency on the whole store
class UserStore:                                  # 14 methods: CRUD, migrations, bulk import...
    def get(self, user_id: str) -> User: ...
    def save(self, user: User) -> None: ...
    def bulk_import(self, path: Path) -> int: ...
    def run_migrations(self) -> None: ...
    # ...

def greet(store: UserStore, user_id: str) -> str:     # uses one method, depends on 14
    return f"Hello {store.get(user_id).name}"
```

```python
# ✓ complies — the consumer declares the role it needs
from typing import Protocol

class UserReader(Protocol):
    def get(self, user_id: str) -> User: ...

def greet(reader: UserReader, user_id: str) -> str:
    return f"Hello {reader.get(user_id).name}"

# UserStore satisfies UserReader without importing it, inheriting from it, or knowing it exists.
# So does a three-line fake:
class FakeReader:
    def get(self, user_id: str) -> User:
        return User(id=user_id, name="test")
```

**Pythonic note** — `typing.Protocol` (PEP 544) makes ISP nearly free, and it is the one principle
where Python is structurally better off than Java. The role interface lives **next to the consumer**,
in the consumer's module, and the implementation never references it: no `implements`, no
registration, no import in the direction of the caller. That is ISP and
[DIP](dependency-inversion.md) satisfied by the same three lines.

Two consequences worth internalising. First, you do not need `ABC` for this — inheriting from an
abstract base couples the implementor to the abstraction and gives up the main advantage. Reach for
`ABC` only when you want shared implementation or runtime enforcement. Second, a fat *class* is not
automatically an ISP violation in Python; the violation is in the **type annotation the caller
writes**. Narrowing `store: UserStore` to `reader: UserReader` fixes it without touching `UserStore`
at all.

> ⚠ **Contested** — ISP attracts the argument that it is true but unhelpful: it restates cohesion in
> interface-shaped terms and, applied literally, yields single-method interfaces that scatter a
> codebase. David Copeland's assessment — "unhelpful but inoffensive" — is a fair summary of the
> sceptical position. The defensible core is narrow and worth keeping: **do not force implementors to
> stub methods, and do not make callers depend on surface they never call.** Beyond that, cohesion
> is the tiebreaker, not segregation.

## Confusable with
[Single Responsibility](single-responsibility.md) · [Liskov Substitution](liskov-substitution.md) ·
[Dependency Inversion](dependency-inversion.md) — see [misreadings](../references/misreadings.md)

## Enforced by
Role interfaces · Adapter · Facade (used the other way — a narrow entry point onto a wide subsystem)
· Proxy. In tension with Facade when the facade itself grows fat, and with Repository when a generic
`Repository<T>` accumulates every query the application ever needs. See
[patterns-map](../references/patterns-map.md).
