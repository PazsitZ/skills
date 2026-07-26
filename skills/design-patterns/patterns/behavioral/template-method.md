# Template Method

**Category** behavioral · **Frequency** Common

## Intent
Fix the skeleton of an algorithm in one place and let subclasses supply individual steps.

## Reach for this when
- Several variants share an identical sequence and differ only in what each step does
- The **order must not change** — build before test before deploy — and you want that
  enforced, not merely documented
- You are writing a framework extension point: the framework calls you, not the other way round
- Duplicated methods differ only in the middle: the classic "extract the differences" refactor

## Do NOT reach for this when
- The whole algorithm varies, not just steps — that is [Strategy](strategy.md)
- Subclasses need to change the *order*. Then the skeleton is not invariant and the pattern
  is fighting you
- There is exactly one subclass. Inline it
- The steps are independent and reorderable — that is a [Pipeline](../architectural/pipeline.md)
- You would need multiple inheritance to combine step sets. That is the point at which
  composition wins outright

## Cost
Inheritance-based, so it inherits inheritance's problems: subclasses are coupled to the base
class's internals, the flow is inverted and hard to follow (the base calls down into code you
are reading upward), and a variant can only have one parent. Adding a step to the skeleton
changes every subclass. Testing a step in isolation means instantiating a subclass.

## Java (17+)
```java
abstract class Builder {
    final void build() {                    // final: the skeleton is not overridable
        test();
        lint();
        assemble();
        deploy();
    }

    protected abstract void test();
    protected abstract void lint();
    protected abstract void assemble();
    protected void deploy() { }             // hook: optional, default does nothing
}

final class AndroidBuilder extends Builder {
    protected void test()     { System.out.println("Running android tests"); }
    protected void lint()     { System.out.println("Linting android code"); }
    protected void assemble() { System.out.println("Assembling android build"); }
}
```

Mark the template method `final` — that is what makes the invariant an invariant. Distinguish
`abstract` steps (must be supplied) from **hooks** with empty defaults (may be overridden);
too many abstract steps makes the pattern painful to extend.

**Composition alternative** — pass the steps in as functions and delete the hierarchy:

```java
record BuildSteps(Runnable test, Runnable lint, Runnable assemble, Runnable deploy) {}

void build(BuildSteps steps) {              // same fixed order, no inheritance
    steps.test(); steps.lint(); steps.assemble(); steps.deploy();
}
```

## Python
```python
def build(*, test, lint, assemble, deploy=lambda: None) -> None:
    """Skeleton: order is fixed here and nowhere else."""
    test()
    lint()
    assemble()
    deploy()

build(
    test=lambda: print("Running android tests"),
    lint=lambda: print("Linting android code"),
    assemble=lambda: print("Assembling android build"),
)
```

**Pythonic alternative** — a function taking keyword-only callables. The order stays fixed in
exactly one place, the steps are ordinary functions that can be tested and reused
independently, and there is no hierarchy to navigate. Default arguments give you hooks for
free.

The `ABC` form is still right when the variants are genuinely *objects* — they hold shared
state that steps read and write, or they carry other behavior besides the steps:

```python
class Builder(ABC):
    def build(self) -> None:
        self.test(); self.lint(); self.assemble(); self.deploy()

    @abstractmethod
    def test(self) -> None: ...
    def deploy(self) -> None: ...          # hook
```

Note Python cannot make `build` non-overridable — a subclass can always redefine it. The
invariant is a convention here, not a guarantee.

> ⚠ **Contested** — "favour composition over inheritance" says pass the steps in; framework
> authors reasonably prefer the abstract-class form because subclassing is a familiar,
> discoverable extension point and keeps related steps together in one named type. Both are
> defensible. Follow the surrounding codebase.

## Confusable with
[Strategy](strategy.md) · [Factory Method](../creational/factory-method.md) · [Pipeline](../architectural/pipeline.md) — see [disambiguation](../../references/disambiguation.md)

Strategy replaces the whole algorithm by delegation; Template Method varies parts of it by
inheritance. Same goal, different granularity.

## Composes with
[Factory Method](../creational/factory-method.md) · [Strategy](strategy.md)

Factory methods are typically called *from* template methods — the template fixes the
sequence, the factory method supplies the object a step operates on.

