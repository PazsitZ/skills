---
name: design-patterns
description: >
  Catalog of 34 design patterns (GoF creational/structural/behavioral plus
  service-architecture) with symptom-based selection, Python and modern-Java
  samples, and when-NOT-to-use gates.
  USE FOR: choosing or naming a design pattern; refactoring a class or module
  whose structure has gone wrong; "should this be a Strategy / Factory /
  Observer"; deciding between two similar patterns; reviewing a design for a
  named pattern.
  DO NOT USE FOR: bug fixes; single-function edits; new code under ~100 LOC;
  performance tuning; any change where the structure is already settled and
  working.
---

# Design Patterns

A pattern catalog organized for *retrieval*, not for reading. Match a symptom,
then read exactly one detail doc.

## STOP — gate

Check these before going further. If any fails, the answer is "no pattern".

1. **Patterns are solutions *to* problems, not solutions *finding* problems.**
   A pattern applied without the problem it solves is pure cost.
2. **Can you name the concrete second implementation?** If there is one
   implementation and there will only ever be one, do not add an interface.
   "We might need to swap it later" is not a second implementation.
3. **Is the code actually painful right now?** Not "could theoretically grow".
   Patterns pay for themselves at the second or third variant, not the first.
4. **Prefer the language-idiom collapse.** Most GoF patterns compress to a
   function, a dict, a generator, an enum, or a record in a modern language.
   Every detail doc names the collapse. Reach for the classic class hierarchy
   only when the doc says the collapse does not apply.

## How to use

1. Find the symptom in **§Symptom index** below → 1–3 candidate patterns.
2. If more than one candidate survives, read
   [references/disambiguation.md](references/disambiguation.md).
3. **Read the candidate's detail doc before proposing or implementing it.**
   Do not describe a pattern from memory. The doc carries the
   *Do NOT reach for this when* gate and the language-idiom collapse — and the
   collapse is frequently the correct answer, so skipping the doc is how you end
   up writing a five-class Strategy hierarchy where a dict belongs.

## Symptom index

Primary retrieval surface. Keyed on what you can *observe* in the code.

### Creating things

| You are seeing… | Consider | Category |
|---|---|---|
| Constructor takes 5+ params, several optional or boolean | [Builder](patterns/creational/builder.md) | creational |
| Direct construction of a concrete class scattered across many call sites | [Simple Factory](patterns/creational/simple-factory.md) | creational |
| The concrete class to build is chosen by a subclass, not by the caller | [Factory Method](patterns/creational/factory-method.md) | creational |
| A *family* of objects must match each other; mismatched combinations are bugs | [Abstract Factory](patterns/creational/abstract-factory.md) | creational |
| Setup is expensive and new instances are mostly copies of an existing one | [Prototype](patterns/creational/prototype.md) | creational |
| Acquiring a reusable resource is expensive (connections, threads, buffers) | [Object Pool](patterns/creational/object-pool.md) | creational |
| Exactly one instance must coordinate the whole process | [Singleton](patterns/creational/singleton.md) ⚠ | creational |

### Composing things

| You are seeing… | Consider | Category |
|---|---|---|
| A class has the behavior you need but the wrong interface, and you cannot edit it | [Adapter](patterns/structural/adapter.md) | structural |
| Two axes of variation are multiplying subclasses (N shapes × M renderers) | [Bridge](patterns/structural/bridge.md) | structural |
| Callers branch on "is this a single item or a group of items?" | [Composite](patterns/structural/composite.md) | structural |
| Responsibilities must be added to *some* instances at runtime, stackably | [Decorator](patterns/structural/decorator.md) | structural |
| Callers must know a 6-step startup sequence spanning several classes | [Facade](patterns/structural/facade.md) | structural |
| Very many near-identical objects; memory or allocation cost dominates | [Flyweight](patterns/structural/flyweight.md) | structural |
| You need access control, lazy loading, or caching in front of an object, same interface | [Proxy](patterns/structural/proxy.md) | structural |
| Fields are mutable and written from outside the owning class | [Private Class Data](patterns/structural/private-class-data.md) | structural |

### Coordinating behavior

| You are seeing… | Consider | Category |
|---|---|---|
| Long `if/elif` on a type or mode field, each branch a different algorithm | [Strategy](patterns/behavioral/strategy.md) | behavioral |
| Long `if/elif` on a lifecycle/status field, and legal transitions depend on it | [State](patterns/behavioral/state.md) | behavioral |
| A request should be offered to several handlers in order until one takes it | [Chain of Responsibility](patterns/behavioral/chain-of-responsibility.md) | behavioral |
| You need undo/redo, queueing, retry, or an audit log of actions | [Command](patterns/behavioral/command.md) | behavioral |
| You need to snapshot an object's state and restore it later | [Memento](patterns/behavioral/memento.md) | behavioral |
| N objects all reference each other directly; coupling is N² | [Mediator](patterns/behavioral/mediator.md) | behavioral |
| One change must notify an open-ended set of listeners | [Observer](patterns/behavioral/observer.md) | behavioral |
| Traversal logic is leaking into callers; storage shape is exposed | [Iterator](patterns/behavioral/iterator.md) | behavioral |
| Same algorithm skeleton every time, only individual steps differ | [Template Method](patterns/behavioral/template-method.md) | behavioral |
| New *operations* are needed over a fixed set of types you shouldn't edit | [Visitor](patterns/behavioral/visitor.md) | behavioral |
| `if x is None` guards repeated at every call site | [Null Object](patterns/behavioral/null-object.md) | behavioral |
| You are parsing or evaluating a small expression grammar or DSL | [Interpreter](patterns/behavioral/interpreter.md) | behavioral |

### Structuring a service

| You are seeing… | Consider | Category |
|---|---|---|
| Data access (SQL, HTTP, file I/O) interleaved with business logic | [Repository](patterns/architectural/repository.md) | architectural |
| Classes construct their own collaborators; tests need patching to isolate anything | [Dependency Injection](patterns/architectural/dependency-injection.md) | architectural |
| The same config or shared service is looked up by several modules, each its own way | [Registry](patterns/architectural/registry.md) | architectural |
| A failing remote dependency keeps being called while it is down | [Circuit Breaker](patterns/architectural/circuit-breaker.md) | architectural |
| Transient faults (timeouts, 429, 503) surface to the user as hard errors | [Retry with Backoff](patterns/architectural/retry-backoff.md) | architectural |
| One function performs 5 sequential transforms; steps need reordering or reuse | [Pipeline](patterns/architectural/pipeline.md) | architectural |
| Expensive reads repeated for data that changes slowly | [Cache-Aside](patterns/architectural/cache-aside.md) | architectural |

## Catalog

`Frequency` is how often the pattern is the *right* answer in practice, not how
often it is taught.

### Creational — how objects get made

| Pattern | Intent | Frequency | Doc |
|---|---|---|---|
| Simple Factory | Hand back a built instance without exposing construction logic | Common | [→](patterns/creational/simple-factory.md) |
| Factory Method | Let subclasses decide which concrete class to instantiate | Common | [→](patterns/creational/factory-method.md) |
| Abstract Factory | Create families of related objects that must be used together | Situational | [→](patterns/creational/abstract-factory.md) |
| Builder | Construct an object across multiple steps instead of one huge constructor | Common | [→](patterns/creational/builder.md) |
| Prototype | Create new objects by cloning a configured exemplar | Situational | [→](patterns/creational/prototype.md) |
| Singleton | Guarantee one instance with a global access point | Situational ⚠ | [→](patterns/creational/singleton.md) |
| Object Pool | Recycle expensive-to-acquire objects rather than re-creating them | Situational | [→](patterns/creational/object-pool.md) |

### Structural — how objects compose

| Pattern | Intent | Frequency | Doc |
|---|---|---|---|
| Adapter | Wrap an incompatible interface to match what the client expects | Common | [→](patterns/structural/adapter.md) |
| Bridge | Split abstraction from implementation so both vary independently | Situational | [→](patterns/structural/bridge.md) |
| Composite | Let clients treat a single object and a tree of objects identically | Common | [→](patterns/structural/composite.md) |
| Decorator | Add responsibilities to one object at runtime by wrapping it | Common | [→](patterns/structural/decorator.md) |
| Facade | Present one simple interface onto a complex subsystem | Common | [→](patterns/structural/facade.md) |
| Flyweight | Share intrinsic state across many objects to cut memory | Situational | [→](patterns/structural/flyweight.md) |
| Proxy | Stand in for another object with the same interface, adding control | Common | [→](patterns/structural/proxy.md) |
| Private Class Data | Strip write access to state after construction | Rarely justified | [→](patterns/structural/private-class-data.md) |

### Behavioral — how objects communicate

| Pattern | Intent | Frequency | Doc |
|---|---|---|---|
| Chain of Responsibility | Pass a request along handlers until one handles it | Situational | [→](patterns/behavioral/chain-of-responsibility.md) |
| Command | Package an action and its arguments as an object | Common | [→](patterns/behavioral/command.md) |
| Interpreter | Model a grammar as classes and evaluate sentences in it | Rarely justified | [→](patterns/behavioral/interpreter.md) |
| Iterator | Traverse a collection without exposing its representation | Common | [→](patterns/behavioral/iterator.md) |
| Mediator | Route all inter-object communication through one coordinator | Situational | [→](patterns/behavioral/mediator.md) |
| Memento | Capture and later restore an object's internal state | Situational | [→](patterns/behavioral/memento.md) |
| Null Object | Supply a do-nothing implementation instead of `None` | Common | [→](patterns/behavioral/null-object.md) |
| Observer | Notify a registered set of dependents when state changes | Common | [→](patterns/behavioral/observer.md) |
| State | Change behavior by swapping the object representing current state | Common | [→](patterns/behavioral/state.md) |
| Strategy | Make interchangeable algorithms selectable at runtime | Common | [→](patterns/behavioral/strategy.md) |
| Template Method | Fix the algorithm's skeleton, defer individual steps | Common | [→](patterns/behavioral/template-method.md) |
| Visitor | Add operations over a type hierarchy without modifying it | Situational | [→](patterns/behavioral/visitor.md) |

### Architectural — service and resilience

Not GoF. These describe module and service structure rather than object wiring.

| Pattern | Intent | Frequency | Doc |
|---|---|---|---|
| Repository | Hide persistence behind a collection-like interface | Common | [→](patterns/architectural/repository.md) |
| Dependency Injection | Pass collaborators in; never construct them internally | Common | [→](patterns/architectural/dependency-injection.md) |
| Registry | Give shared services and config exactly one named lookup | Situational | [→](patterns/architectural/registry.md) |
| Circuit Breaker | Stop calling a dependency that is failing, then probe for recovery | Common | [→](patterns/architectural/circuit-breaker.md) |
| Retry with Backoff | Re-attempt transient faults with growing, jittered delays | Common | [→](patterns/architectural/retry-backoff.md) |
| Pipeline | Compose a transformation as ordered, independent stages | Common | [→](patterns/architectural/pipeline.md) |
| Cache-Aside | Read through a cache; on miss load, populate, return | Common | [→](patterns/architectural/cache-aside.md) |

## Compositions

Common pairings that are *not* separate patterns — do not go looking for a doc.

| Composite name | Is really | Use when |
|---|---|---|
| Provider adapter | Adapter + Strategy | Several vendors behind one interface, chosen at runtime |
| Fallback chain | Chain of Responsibility + Circuit Breaker | Try providers in preference order, skipping ones known to be down |
| Macro command | Command + Composite | One command that executes a batch of commands |
| Plugin registry | Registry + Factory Method | Named plugins registered at import, built on demand |
| Undo stack | Command + Memento | Command holds the memento needed to reverse itself |
| Abstract factory of prototypes | Abstract Factory + Prototype | Family members are cloned from exemplars, not constructed |


