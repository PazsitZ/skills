# Factory Method

**Category** creational · **Frequency** Common

## Intent
Let a subclass decide which concrete class to instantiate, while the base class owns the
surrounding process.

## Reach for this when
- A base class runs generic logic but the *type* it needs to work on varies per subclass
- The caller genuinely cannot know the concrete class — only the subclass can
- You are writing a framework: the framework defines the flow, users supply the products
- Subclasses already exist for other reasons and creation naturally belongs to them

## Do NOT reach for this when
- The class can be selected from an argument value — that is a
  [Simple Factory](simple-factory.md), and it needs no inheritance
- You would create a subclass *solely* to override the factory method. Pass a callable
  instead; a whole subclass to supply one constructor is inheritance used as a parameter
- A matched family of products is needed — that is [Abstract Factory](abstract-factory.md)

## Cost
Couples creation to the inheritance hierarchy, so subclasses proliferate: one per product
type, even when they differ in nothing else. Each new product means a new class.

## Java (17+)
```java
interface Interviewer {
    void askQuestions();
}

abstract class HiringManager {
    protected abstract Interviewer makeInterviewer();   // the factory method

    final void takeInterview() {                        // the invariant process
        var interviewer = makeInterviewer();
        interviewer.askQuestions();
    }
}

final class DevelopmentManager extends HiringManager {
    protected Interviewer makeInterviewer() {
        return () -> System.out.println("Asking about design patterns");
    }
}
```

**Supplier collapse** — when the subclass exists only to supply the product, replace the
hierarchy with a constructor parameter and delete the subclasses:

```java
final class HiringManager {
    private final Supplier<Interviewer> makeInterviewer;

    HiringManager(Supplier<Interviewer> makeInterviewer) {
        this.makeInterviewer = makeInterviewer;
    }

    void takeInterview() { makeInterviewer.get().askQuestions(); }
}

var devManager = new HiringManager(DeveloperInterviewer::new);
```

Keep the classic abstract-method form when subclasses carry *other* behavior too, or when
you are publishing a framework extension point that users subclass by design.

## Python
```python
from abc import ABC, abstractmethod

class HiringManager(ABC):
    @abstractmethod
    def make_interviewer(self) -> Interviewer: ...

    def take_interview(self) -> None:          # the invariant process
        self.make_interviewer().ask_questions()

class DevelopmentManager(HiringManager):
    def make_interviewer(self) -> Interviewer:
        return Developer()
```

**Pythonic alternative** — pass the factory in. A class whose only variation is "which
constructor do I call" wants a callable attribute, not a subclass:

```python
class HiringManager:
    def __init__(self, make_interviewer: Callable[[], Interviewer]) -> None:
        self._make_interviewer = make_interviewer

    def take_interview(self) -> None:
        self._make_interviewer().ask_questions()

dev_manager = HiringManager(Developer)         # the class itself is the factory
```

Because classes are first-class callables, `Developer` is passed directly — no wrapper, no
subclass. `classmethod` constructors (`Doc.from_json`, `Doc.from_row`) are the other common
Python spelling and cover most cases where you would otherwise reach for this pattern.

## Confusable with
[Simple Factory](simple-factory.md) · [Abstract Factory](abstract-factory.md) · [Prototype](prototype.md) · [Template Method](../behavioral/template-method.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Template Method](../behavioral/template-method.md) · [Abstract Factory](abstract-factory.md) · [Iterator](../behavioral/iterator.md) · [Registry](../architectural/registry.md)

Factory methods are usually *called from* template methods — the template fixes the
sequence, the factory method supplies the participant.

