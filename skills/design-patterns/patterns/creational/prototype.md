# Prototype

**Category** creational · **Frequency** Situational

## Intent
Create new objects by copying a configured exemplar rather than constructing from scratch.

## Reach for this when
- Building from scratch is expensive — heavy parsing, I/O, or computation already done once
- New instances differ from an existing one in only a field or two
- The exact class to create is known only at runtime, as an instance you were handed
- You need many variants of a laboriously configured template object

## Do NOT reach for this when
- Construction is cheap. Cloning to avoid a constructor call is a pessimisation
- The object holds resources that cannot be duplicated — sockets, file handles, locks.
  A copy that shares them is a bug waiting to surface
- The object is immutable. There is nothing to gain: share the instance
- You would need a deep copy of a large graph. That is often slower than rebuilding, and
  much harder to reason about

## Cost
Every clone must decide, per field, between sharing and copying. Get one wrong and two
objects silently share mutable state — among the hardest bugs to trace. Cyclic references
and non-copyable members each need explicit handling.

## Java (17+)
```java
record Sheep(String name, String category, List<String> tags) {

    Sheep {                                   // compact constructor: defensive copy
        tags = List.copyOf(tags);
    }

    Sheep withName(String name) {             // "clone and modify"
        return new Sheep(name, category, tags);
    }
}

var original = new Sheep("Jolly", "Mountain Sheep", List.of("woolly"));
var cloned   = original.withName("Dolly");    // same category and tags
```

**Classic form** — a `Cloneable` interface with an overridden `clone()`. Avoid it: Java's
`clone()` is widely considered a design mistake (no constructor runs, `Cloneable` declares
no methods, shallow by default). Prefer a copy constructor or a `withX()` method on a
record. Reach for the classic form only when working inside an existing `Cloneable`
hierarchy you do not control.

## Python
```python
from dataclasses import dataclass, replace, field

@dataclass(frozen=True)
class Sheep:
    name: str
    category: str = "Mountain Sheep"
    tags: tuple[str, ...] = ()

original = Sheep("Jolly")
cloned   = replace(original, name="Dolly")    # copy with overrides
```

**Pythonic alternative** — `dataclasses.replace()` *is* the Prototype pattern, and it is
one line. Reach for `copy.deepcopy()` only when the object is a genuinely deep mutable
graph; it is slow and it will happily copy things you did not want copied.

When a class needs custom copy semantics — sharing a connection pool while copying
everything else — implement `__copy__` / `__deepcopy__` rather than writing a bespoke
`.clone()` method, so `copy.copy()` and `copy.deepcopy()` keep working:

```python
def __deepcopy__(self, memo):
    new = copy.copy(self)                     # shallow: keeps the shared pool
    new.rows = copy.deepcopy(self.rows, memo) # deep: only the parts that need it
    return new
```

Note the mutable-default trap this pattern often collides with: use
`field(default_factory=list)`, never `tags: list = []`.

## Confusable with
[Factory Method](factory-method.md) · [Abstract Factory](abstract-factory.md) · [Memento](../behavioral/memento.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Abstract Factory](abstract-factory.md) · [Composite](../structural/composite.md) · [Decorator](../structural/decorator.md) · [Command](../behavioral/command.md)

Designs leaning heavily on Composite and Decorator often want Prototype too — cloning a
configured subtree beats rebuilding it node by node.

