# Interpreter

**Category** behavioral · **Frequency** Rarely justified

## Intent
Represent a grammar as a class per rule, and evaluate sentences by walking the resulting tree.

> The pattern **does not address parsing** — it assumes you already have a tree. Getting text
> into that tree is the larger half of the problem, and for anything beyond a trivial grammar
> a parser generator or an existing library does it better. Reach for this only after you have
> decided a small language is genuinely warranted.

## Reach for this when
- A recurring problem in a well-defined domain really is best expressed as a **little
  language**: search filters, permission rules, pricing formulas, alert conditions
- The grammar is small, stable, and simple — a handful of rules
- Users or configuration must express logic that you cannot enumerate in code ahead of time
- You already have an AST (from a parser, or built programmatically) and need to evaluate it

## Do NOT reach for this when
- The grammar is non-trivial. Class-per-rule does not scale; use a parser generator, or a
  library (`pyparsing`, ANTLR), or embed an existing expression language
- A configuration format would do. Most "we need a DSL" moments are a YAML schema in disguise
- You would be evaluating untrusted input. A hand-written interpreter is an attack surface,
  and `eval()` is not an alternative — it is a vulnerability
- There are three fixed conditions. Write three functions
- You need to *transform* an existing tree rather than define a language — that is a
  [Visitor](visitor.md) over a [Composite](../structural/composite.md)

## Cost
One class per grammar rule, so the class count tracks grammar size and grows fast. Every
language feature users ask for is a new class plus new cases everywhere. Error messages are
notoriously poor unless you invest in them specifically — and users of a DSL judge it almost
entirely on error quality. You now own a language: it needs docs, versioning, and a
compatibility story.

## Java (17+)
```java
sealed interface Expr permits Literal, And, Or, Not, HasTag {
    boolean evaluate(Context context);
}

record Literal(boolean value)          implements Expr {
    public boolean evaluate(Context c) { return value; }
}
record HasTag(String tag)              implements Expr {
    public boolean evaluate(Context c) { return c.tags().contains(tag); }
}
record And(Expr left, Expr right)      implements Expr {
    public boolean evaluate(Context c) { return left.evaluate(c) && right.evaluate(c); }
}
record Not(Expr inner)                 implements Expr {
    public boolean evaluate(Context c) { return !inner.evaluate(c); }
}

// (urgent AND NOT archived)
Expr rule = new And(new HasTag("urgent"), new Not(new HasTag("archived")));
rule.evaluate(context);
```

**Note the structure** — the expression tree is a [Composite](../structural/composite.md),
and `evaluate(Context)` is the recursive operation over it. `sealed` lets you add further
operations (pretty-print, optimise, validate) as exhaustive `switch` functions instead of
adding a method to every rule class, which is the [Visitor](visitor.md) collapse applied here.

## Python
```python
from typing import Protocol

class Expr(Protocol):
    def evaluate(self, context: Context) -> bool: ...

@dataclass(frozen=True)
class HasTag:
    tag: str
    def evaluate(self, context: Context) -> bool:
        return self.tag in context.tags

@dataclass(frozen=True)
class And:
    left: Expr
    right: Expr
    def evaluate(self, context: Context) -> bool:
        return self.left.evaluate(context) and self.right.evaluate(context)

rule = And(HasTag("urgent"), Not(HasTag("archived")))
rule.evaluate(context)
```

**Pythonic alternative** — for a grammar this small, closures compose more directly and skip
the class hierarchy entirely:

```python
def has_tag(tag: str) -> Callable[[Context], bool]:
    return lambda ctx: tag in ctx.tags

def and_(*rules): return lambda ctx: all(r(ctx) for r in rules)
def not_(rule):   return lambda ctx: not rule(ctx)

rule = and_(has_tag("urgent"), not_(has_tag("archived")))
rule(context)
```

Keep the dataclass form when the tree must be **inspected** as data rather than just
evaluated — serialised to storage, rendered back to source text, optimised, or type-checked.
Closures are opaque: you cannot ask a lambda what it does. That inspectability is usually the
deciding factor.

Before building either, check whether the problem is already solved: JMESPath and JSONPath
for querying, CEL for policy expressions, `operator` plus a config schema for simple
comparisons.

## Confusable with
[Composite](../structural/composite.md) · [Visitor](visitor.md) · [Strategy](strategy.md) — see [disambiguation](../../references/disambiguation.md)

Nearly every Interpreter *is* a Composite; the distinction is that Interpreter treats the
hierarchy as a language with an evaluation semantics, not merely as a part–whole tree.

## Composes with
[Composite](../structural/composite.md) · [Visitor](visitor.md) · [Iterator](iterator.md) · [Flyweight](../structural/flyweight.md) · [State](state.md)

Terminal symbols repeat constantly across a tree and are ideal
[Flyweights](../structural/flyweight.md); State can model parsing contexts.

