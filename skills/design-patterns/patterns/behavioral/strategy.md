# Strategy

**Category** behavioral · **Frequency** Common

## Intent
Define a family of interchangeable algorithms and let the caller choose one at runtime.

## Reach for this when
- A long `if/elif` chain branches on a type or mode field, each branch a whole algorithm
- Two or more algorithms genuinely exist *today* for the same job (rank, encode, price, compress)
- Configuration, a feature flag, or the caller must select the algorithm
- You want each algorithm tested in isolation from the code that calls it

## Do NOT reach for this when
- Only one implementation exists and you cannot name the second. Add the seam when the second arrives
- The branching is on a *lifecycle or status* field where legal transitions matter — that is [State](state.md)
- The "strategy" would be one method with no state — use a plain function
- The variants differ only in a few steps of a shared skeleton — that is [Template Method](template-method.md)

## Cost
An interface, one implementation per algorithm, and a selection site. The concrete
algorithm stops being visible at the call site — reading the code now requires finding
what was injected. Adds a stack frame.

## Java (17+)
```java
@FunctionalInterface
interface Ranker {
    List<Doc> rank(String query, List<Doc> docs);
}

// Strategies as lambdas — no class per algorithm.
static final Map<String, Ranker> RANKERS = Map.of(
    "relevance", (q, docs) -> docs.stream()
                                  .sorted(Comparator.comparingDouble(d -> -score(q, d)))
                                  .toList(),
    "recency",   (q, docs) -> docs.stream()
                                  .sorted(Comparator.comparing(Doc::createdAt).reversed())
                                  .toList(),
    "none",      (q, docs) -> docs
);

final class SearchService {
    private final Index index;
    private final Ranker ranker;                      // injected, not constructed

    SearchService(Index index, Ranker ranker) {
        this.index = index;
        this.ranker = ranker;
    }

    List<Doc> search(String query) {
        return ranker.rank(query, index.lookup(query));
    }
}
```

**Classic form** — a named `interface Ranker` with `final class RelevanceRanker implements
Ranker` per algorithm. Use it when a strategy holds state, needs a lifecycle
(`load()` / `close()`), or takes constructor configuration. A lambda carries none of those.

## Python
```python
from typing import Protocol

class Ranker(Protocol):
    def __call__(self, query: str, docs: list[Doc]) -> list[Doc]: ...

def by_relevance(query: str, docs: list[Doc]) -> list[Doc]:
    return sorted(docs, key=lambda d: -_score(query, d))

def by_recency(query: str, docs: list[Doc]) -> list[Doc]:
    return sorted(docs, key=lambda d: d.created_at, reverse=True)

RANKERS: dict[str, Ranker] = {
    "relevance": by_relevance,
    "recency": by_recency,
    "none": lambda query, docs: docs,
}

class SearchService:
    def __init__(self, index: Index, ranker: Ranker) -> None:
        self._index = index
        self._rank = ranker                            # injected

    def search(self, query: str) -> list[Doc]:
        return self._rank(query, self._index.lookup(query))
```

**Pythonic alternative** — the code above *is* the alternative: plain functions in a dict,
typed with a `Protocol`. A class hierarchy (`ABC` plus `class RelevanceRanker(Ranker)`)
earns its weight only when a strategy carries state, needs `__aenter__` / `close()`, or is
configured at construction. One method and no state means one function.

## Confusable with
[State](state.md) · [Bridge](../structural/bridge.md) · [Decorator](../structural/decorator.md) · [Template Method](template-method.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Factory Method](../creational/factory-method.md) · [Flyweight](../structural/flyweight.md) · [Dependency Injection](../architectural/dependency-injection.md) · [Registry](../architectural/registry.md)

