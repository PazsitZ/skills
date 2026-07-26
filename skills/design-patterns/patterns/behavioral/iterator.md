# Iterator

**Category** behavioral · **Frequency** Common

## Intent
Walk the elements of a collection without exposing how the collection stores them.

## Reach for this when
- Callers are reaching into internals (`obj._items[i]`) to loop over something
- The storage shape should be free to change — list today, tree or remote page tomorrow —
  without breaking every caller
- The sequence is large, infinite, or expensive, and should be produced lazily
- Several traversal orders are needed over the same structure (in-order, breadth-first)
- Elements arrive incrementally: paginated APIs, streamed rows, tailed files

## Do NOT reach for this when
- The language's native iteration already works. In Python, if `for x in thing` does the
  right thing, you are done — do not add a `.get_iterator()` method
- The collection is a small list you own and callers may legitimately index into
- Callers need random access, not sequential access. An iterator is the wrong shape
- The operation is really "apply this across a type hierarchy" — that is a
  [Visitor](visitor.md)

## Cost
Lazy iteration means the underlying data can change mid-traversal — most implementations
either fail fast or produce undefined results. Single-pass iterators are exhausted after one
use, which surprises callers who iterate twice. Errors surface during consumption rather
than at the call that created the iterator, which moves the traceback away from the cause.

## Java (17+)
```java
final class StationList implements Iterable<RadioStation> {
    private final List<RadioStation> stations = new ArrayList<>();

    void add(RadioStation station) { stations.add(station); }

    public Iterator<RadioStation> iterator() {      // storage stays private
        return Collections.unmodifiableList(stations).iterator();
    }
}

for (var station : stationList) {                   // native for-each
    System.out.println(station.frequency());
}
```

**Stream collapse** — for transformation and filtering rather than plain traversal, expose a
`Stream<T>` instead. It is lazy, composable, and does not require implementing `Iterator`:

```java
Stream<RadioStation> above100() {
    return stations.stream().filter(s -> s.frequency() > 100);
}
```

Implementing `Iterator` by hand (`hasNext`/`next`) is rarely necessary — delegate to an
existing collection's iterator, or generate one from a `Stream`.

## Python
```python
class StationList:
    def __init__(self) -> None:
        self._stations: list[RadioStation] = []

    def __iter__(self) -> Iterator[RadioStation]:
        return iter(self._stations)                 # storage stays private

    def __len__(self) -> int:
        return len(self._stations)

for station in station_list:                        # native, no method call
    print(station.frequency)
```

**Pythonic alternative** — implement `__iter__` and the object works with `for`,
comprehensions, `zip`, `sum`, `sorted`, unpacking and every function that takes an iterable.
Never expose a `get_iterator()` method; that is the Java spelling.

For anything computed, a **generator** replaces the iterator class entirely — no `__next__`,
no `StopIteration`, no state fields:

```python
def above_100(self) -> Iterator[RadioStation]:
    for station in self._stations:
        if station.frequency > 100:
            yield station                           # lazy, resumable, one function
```

Generators are the single largest collapse in this catalogue: a class with four methods and
a cursor field becomes one function with a `yield`. Use `itertools` before writing traversal
logic by hand — `islice`, `chain`, `groupby` and `tee` cover most of it.

Note that generators are single-pass. If callers may iterate twice, return a fresh generator
from `__iter__` each time rather than storing one.

## Confusable with
[Visitor](visitor.md) · [Composite](../structural/composite.md) · [Pipeline](../architectural/pipeline.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Composite](../structural/composite.md) · [Memento](memento.md) · [Factory Method](../creational/factory-method.md) · [Pipeline](../architectural/pipeline.md)

An iterator traverses a [Composite](../structural/composite.md); it can hold a
[Memento](memento.md) to capture its position; polymorphic iterators are built by
[Factory Methods](../creational/factory-method.md).

