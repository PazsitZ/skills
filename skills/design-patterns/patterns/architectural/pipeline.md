# Pipeline

**Category** architectural · **Frequency** Common

## Intent
Compose a transformation as an ordered series of independent stages, each taking the previous
stage's output.

## Reach for this when
- One function performs several sequential transforms and has grown past comfortable reading
- Stages should be reorderable, reusable, or individually skippable by configuration
- Each stage is genuinely independent — it needs only its input, not the whole context
- Data volume is large or unbounded and should stream rather than materialise at each step
- Classic cases: ETL, request/response middleware, text processing, image transforms

## Do NOT reach for this when
- Only the first matching stage should run — that is
  [Chain of Responsibility](../behavioral/chain-of-responsibility.md). A pipeline runs
  everything; a chain stops at the first acceptor
- Stages need to reach back into each other or share mutable context. Then they are not
  independent, and the pipeline is a fiction that makes coupling harder to see
- There are two steps. `parse(clean(text))` is already a pipeline
- The order must never vary and steps must not be individually replaced — that is a
  [Template Method](../behavioral/template-method.md)
- Branching or looping is needed. A pipeline is linear by definition; conditional routing
  wants a state machine or a workflow engine

## Cost
Errors lose their origin: a failure three stages in reports a value whose provenance is not
obvious, so stages need to carry context or the traceback becomes useless. Debugging means
inspecting between stages, which requires deliberate instrumentation. Rigid stage signatures
make it awkward when one stage needs something an earlier one discarded — the usual fix is
passing a context object, which quietly reintroduces the coupling.

## Java (17+)
```java
@FunctionalInterface
interface Stage<T> extends UnaryOperator<T> { }

static <T> Stage<T> pipeline(List<Stage<T>> stages) {
    return stages.stream()
                 .reduce(Stage.identity(), (f, g) -> x -> g.apply(f.apply(x)),
                         (f, g) -> x -> g.apply(f.apply(x)));
}

var clean = pipeline(List.of(
    String::strip,
    String::toLowerCase,
    s -> s.replaceAll("\\s+", " ")));

clean.apply("  Hello   WORLD  ");     // "hello world"
```

**Stream collapse** — when the pipeline runs over a *collection*, `Stream` is already the
pattern and needs no scaffolding. It is lazy, composable and short-circuiting:

```java
documents.stream()
         .map(Document::text)
         .filter(not(String::isBlank))
         .map(Normalizer::normalize)
         .toList();
```

Build an explicit `Stage` list only when the composition must be assembled from configuration
at runtime, or when stages need names for logging and metrics.

## Python
```python
from functools import reduce
from typing import Callable, Iterable

Stage = Callable[[str], str]

def pipeline(*stages: Stage) -> Stage:
    return lambda value: reduce(lambda acc, stage: stage(acc), stages, value)

clean = pipeline(
    str.strip,
    str.lower,
    lambda s: re.sub(r"\s+", " ", s),
)

clean("  Hello   WORLD  ")            # "hello world"
```

**Pythonic alternative** — for streaming data, chain **generators**. Each stage is a generator
function consuming an iterable and yielding transformed items, so nothing is materialised and
memory stays flat regardless of input size:

```python
def strip_all(lines: Iterable[str]) -> Iterator[str]:
    for line in lines:
        yield line.strip()

def drop_blank(lines: Iterable[str]) -> Iterator[str]:
    for line in lines:
        if line:
            yield line

for line in drop_blank(strip_all(read_lines(path))):   # lazy end to end
    process(line)
```

This is the higher-leverage form: it handles files larger than memory, composes with
`itertools`, and each stage is independently testable with a list literal. Note the ordering
reads inside-out — for long chains, a `reduce`-based `pipeline()` helper as above restores
left-to-right reading.

Give stages names when you need diagnostics: a list of `(name, func)` pairs lets you log or
time each step, which is otherwise the hardest part of debugging a pipeline.

## Confusable with
[Chain of Responsibility](../behavioral/chain-of-responsibility.md) · [Decorator](../structural/decorator.md) · [Template Method](../behavioral/template-method.md) · [Iterator](../behavioral/iterator.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Iterator](../behavioral/iterator.md) · [Strategy](../behavioral/strategy.md) · [Registry](registry.md) · [Command](../behavioral/command.md)

A registry of named stages plus a config-driven order is how pipelines are usually made
runtime-configurable.

