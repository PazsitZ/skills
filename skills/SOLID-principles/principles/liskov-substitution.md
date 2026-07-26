# Liskov Substitution Principle

**Letter** L · **Coined** Barbara Liskov, 1987 (formalised with Jeannette Wing, 1994) ·
**Violation frequency** Common, and usually silent

## Intent
Anywhere the base type is expected, a subtype must work without the caller knowing or caring.

## What it actually says
Liskov's formulation is about *provable properties*:

> Let `P(x)` be a property provable about objects `x` of type `T`. Then `P(y)` should be true for
> objects `y` of type `S` where `S` is a subtype of `T`.

Martin's practical restatement: functions that use a base type must be able to use any derived type
without knowing it. The reason this is the hardest of the five is that the compiler enforces almost
none of it. A subclass that satisfies every type signature can still break every caller.

**The four rules** (design-by-contract, extended by Liskov & Wing for aliasing):

| Rule | Meaning | Violation looks like |
|---|---|---|
| Preconditions cannot be **strengthened** | The subtype must accept everything the base accepted | Base takes any `int`; override rejects negatives |
| Postconditions cannot be **weakened** | The subtype must guarantee everything the base guaranteed | Base guarantees a sorted list; override returns it unsorted |
| **Invariants** must be preserved | Whatever was always true of the base stays true | Base guarantees `0 ≤ balance`; override permits overdraft |
| **History constraint** | The subtype must not permit state changes the base forbids | Base is immutable after construction; subtype adds a setter |

Contravariant parameters and covariant return types are the *signature shadow* of rules 1 and 2 —
the part a type checker can see. Behavioural compatibility is strictly larger than signature
compatibility, so passing the compiler proves nothing.

**The operational test.** Hillel Wayne's reframing is the most usable version: *a subtype must pass
all of the supertype's black-box tests.* This turns four abstract rules into one mechanical check,
and it catches the history constraint — which only shows up across a *sequence* of calls — where
per-method reasoning does not.

**What it is not.** LSP is not about inheritance specifically. It applies to any substitutability
claim: interface implementations, duck-typed objects, `Protocol` conformance, a mock standing in for
a real client, a fake in-memory repository replacing Postgres. Anywhere something claims to be a
drop-in, LSP is the rule it can break.

## Symptoms of violation
- An override throws `UnsupportedOperationException` / `NotImplementedError` — the loudest possible
  signal, and it is *always* a violation
- Callers do `if (x instanceof Square)` / `isinstance(x, Square)` to special-case a subtype they were
  promised not to care about
- An override tightens validation: the base accepts `null` or an empty list, the subtype rejects it
- An override silently no-ops where the base performed the action
- A subtype adds a required initialisation step the base did not have — "call `configure()` before
  first use" appears only in the subclass docstring
- The base class's test suite fails, or is quietly skipped, when run against the subtype
- Documentation for the subtype contains the words "unlike the base class"

## Do NOT over-apply when
- The two types are genuinely unrelated and the inheritance was a mistake to begin with. The fix is
  to delete the hierarchy, not to contort the subtype into compliance
- The base type is an implementation detail with exactly one user in one module. Substitutability
  costs nothing to preserve, but nothing depends on it either — do not build ceremony around it
- You would satisfy the letter by widening the base contract into meaninglessness. A base method
  documented as "may or may not do anything, may throw anything" is technically substitutable and
  practically useless. That is compliance theatre
- You are tempted to add `canDoX()` capability queries to every base type so callers can guard. That
  pushes the violation onto the caller and makes it their permanent problem — split the interface
  instead ([Interface Segregation](interface-segregation.md))

## Cost
Mostly a cost on *design freedom*, not on code. Honouring LSP means the base contract is a promise
you cannot walk back: every future subtype is bound by it, so a base type that over-promises becomes
a cage. The practical expense is that fixing a violation usually means restructuring the hierarchy —
splitting an interface, or replacing inheritance with composition — which is a much larger change
than the one-line override that introduced it.

## Java (17+)
```java
// ✗ violates — Square strengthens an invariant Rectangle's callers rely on
class Rectangle {
    protected int width, height;
    void setWidth(int w)  { this.width = w; }
    void setHeight(int h) { this.height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    @Override void setWidth(int w)  { this.width = this.height = w; }
    @Override void setHeight(int h) { this.width = this.height = h; }
}

// this passes for Rectangle and fails for Square — the caller cannot tell which it has
void resize(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20;          // Square: 16
}
```

```java
// ✓ complies — no mutable-rectangle contract to break
sealed interface Shape permits Rectangle, Square {
    int area();
}

record Rectangle(int width, int height) implements Shape {
    public int area() { return width * height; }
}

record Square(int side) implements Shape {
    public int area() { return side * side; }
}
```

**Modern Java note** — the square/rectangle problem is not really about geometry, it is about
**mutability**. Immutable `record`s have no setters, so there is no independent-dimension contract
for `Square` to break, and both types substitute for `Shape` perfectly. `sealed` bounds the
hierarchy so an exhaustive `switch` over `Shape` is compiler-checked. Whenever an LSP violation
resists fixing, check whether removing the setters dissolves it — it very often does.

Note also that Java lets a subtype *narrow* a checked exception or widen a return type
(covariance), but nothing stops an override from throwing an unchecked exception the base never
did. The compiler will not save you here.

## Python
```python
# ✗ violates — the override strengthens a precondition and weakens a postcondition
class Repository:
    def find(self, key: str) -> Record | None:
        """Returns the record, or None if absent. Any string key is accepted."""

class CachedRepository(Repository):
    def find(self, key: str) -> Record | None:
        if not key.startswith("user:"):                  # precondition strengthened
            raise ValueError("only user keys supported")
        if key not in self._cache:
            raise KeyError(key)                          # postcondition weakened: was None
        return self._cache[key]
```

```python
# ✓ complies — a Protocol states the contract, and the implementation honours it
from typing import Protocol

class Repository(Protocol):
    def find(self, key: str) -> Record | None:
        """Any string key. Returns the record, or None if absent. Never raises on a miss."""
        ...

class CachedRepository:                                  # no inheritance needed
    def __init__(self, inner: Repository) -> None:
        self._inner = inner
        self._cache: dict[str, Record] = {}

    def find(self, key: str) -> Record | None:
        if key not in self._cache:
            found = self._inner.find(key)
            if found is None:
                return None
            self._cache[key] = found
        return self._cache[key]
```

**Pythonic note** — `typing.Protocol` gives you substitutability with **no inheritance at all**:
`CachedRepository` satisfies `Repository` structurally, so there is no base class whose behaviour it
could accidentally override. That removes the most common source of LSP violations outright. What
`Protocol` does *not* check is behaviour — mypy is happy with a `find` that raises on every miss.

Two practices close that gap. Write the contract in the `Protocol`'s docstring, not just the
signature — "never raises on a miss" is the part that matters. Then **run the same test suite
against every implementation**: a parametrised fixture over `[InMemoryRepo, PostgresRepo,
CachedRepo]` is the black-box test rule made executable, and it is the only mechanism in Python that
actually catches the history constraint.

Duck typing makes LSP *more* important in Python, not less. Anything can claim to be a
`Repository` at runtime; nothing checks it until the call fails in production.

## Confusable with
[Open/Closed](open-closed.md) · [Interface Segregation](interface-segregation.md) — see
[misreadings](../references/misreadings.md)

## Enforced by
Composite · Null Object · Template Method · Adapter · Strategy. In tension with deep inheritance
hierarchies of any shape — the reliable structural fix for a violation is composition plus
delegation. See [patterns-map](../references/patterns-map.md).
