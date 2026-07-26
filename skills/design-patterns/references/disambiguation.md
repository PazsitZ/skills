# Disambiguation

Read this only after the symptom index left you with more than one candidate.
Each entry gives the **deciding question** — the single distinction that settles it.

## The three-way splits

### Same structure, different intent: Adapter · Proxy · Decorator

All three wrap an object and forward to it. They are told apart by *the interface they
present*, not by their shape:

| Pattern | Interface it presents | Purpose |
|---|---|---|
| [Adapter](../patterns/structural/adapter.md) | A **different** one | Make an incompatible thing usable |
| [Proxy](../patterns/structural/proxy.md) | The **same** one | Control access — auth, laziness, caching, remoting |
| [Decorator](../patterns/structural/decorator.md) | An **enhanced** one | Add responsibilities, stackably |

Deciding question: *does the caller see a different interface, the same one, or the same
one plus more?* Only Decorator supports recursive stacking; pure Adapters do not.

### Decoupling sender from receiver: Chain · Command · Mediator · Observer

Four answers to "the sender should not know the receiver", with different trade-offs:

| Pattern | How it decouples |
|---|---|
| [Chain of Responsibility](../patterns/behavioral/chain-of-responsibility.md) | Sender's request walks a chain of candidate receivers until one accepts |
| [Command](../patterns/behavioral/command.md) | The request becomes an object; sender–receiver link is fixed at construction |
| [Mediator](../patterns/behavioral/mediator.md) | Sender and receiver reference each other only through a central coordinator |
| [Observer](../patterns/behavioral/observer.md) | Receivers register themselves at runtime; sender knows only "subscribers" |

Deciding question: *how many receivers, and who picks?* One of several, chain picks → Chain.
Exactly one, fixed early → Command. Many, all of them, registered at runtime → Observer.
Many, talking to each other rather than to a sender → Mediator.

### Creating families: Simple Factory · Factory Method · Abstract Factory

A progression of increasing flexibility and cost:

| Pattern | Who decides the class | Products per call |
|---|---|---|
| [Simple Factory](../patterns/creational/simple-factory.md) | A function, from its arguments | One |
| [Factory Method](../patterns/creational/factory-method.md) | The subclass that overrides it | One |
| [Abstract Factory](../patterns/creational/abstract-factory.md) | The factory instance you were handed | A matched family |

Designs usually start at Factory Method and evolve toward Abstract Factory, Prototype or
Builder only once more flexibility is actually needed. Do not start at the far end.

## The pairs

| Choosing between | Deciding question | Pick the first when | Pick the second when |
|---|---|---|---|
| [Strategy](../patterns/behavioral/strategy.md) vs [State](../patterns/behavioral/state.md) | Who triggers the switch? | The client picks an algorithm and it stays put — bind-once | The object switches itself as a consequence of its own transitions |
| [Strategy](../patterns/behavioral/strategy.md) vs [Template Method](../patterns/behavioral/template-method.md) | How much varies? | The *whole* algorithm is replaced, by delegation | Only *steps* vary; the skeleton and order are fixed, by inheritance |
| [Strategy](../patterns/behavioral/strategy.md) vs [Bridge](../patterns/structural/bridge.md) | How many axes vary? | One: the algorithm | Two, independently: abstraction and implementation both have hierarchies |
| [Strategy](../patterns/behavioral/strategy.md) vs [Decorator](../patterns/structural/decorator.md) | Guts or skin? | You are replacing what it *does* | You are adding to what it does, without replacing |
| [Adapter](../patterns/structural/adapter.md) vs [Bridge](../patterns/structural/bridge.md) | When was it decided? | Retrofitted — the classes already exist and don't fit | Designed up front so both sides can vary independently |
| [Adapter](../patterns/structural/adapter.md) vs [Facade](../patterns/structural/facade.md) | Is the target interface pre-existing? | You must match an interface a client already demands | You are inventing a new, simpler interface over a subsystem |
| [Facade](../patterns/structural/facade.md) vs [Mediator](../patterns/behavioral/mediator.md) | Which way do calls flow? | One way; the subsystem doesn't know the facade exists; adds no behavior | Both ways; colleagues hold a reference to it; it adds coordination logic |
| [Composite](../patterns/structural/composite.md) vs [Decorator](../patterns/structural/decorator.md) | Representation or embellishment? | Modelling a part–whole tree; many children | Adding responsibilities; exactly one wrapped child |
| [Decorator](../patterns/structural/decorator.md) vs [Proxy](../patterns/structural/proxy.md) | Does the caller opt in? | The caller assembles the wrapping deliberately, stackably | The wrapping is transparent and there is exactly one |
| [Factory Method](../patterns/creational/factory-method.md) vs [Prototype](../patterns/creational/prototype.md) | Inheritance or delegation? | Creating through subclassing; no init step needed | Creating by cloning; needs an initialize step, no subclass needed |
| [Abstract Factory](../patterns/creational/abstract-factory.md) vs [Builder](../patterns/creational/builder.md) | Family or assembly? | Several related products, each returned immediately | One complex product, assembled in steps, returned last |
| [Builder](../patterns/creational/builder.md) vs [Simple Factory](../patterns/creational/simple-factory.md) | How many steps? | Construction is multi-step with optional parts | Construction is one step behind a name |
| [Singleton](../patterns/creational/singleton.md) vs [Registry](../patterns/architectural/registry.md) | One instance, or one lookup? | The type itself must not be instantiated twice | Several distinct services need one shared, named lookup point |
| [Object Pool](../patterns/creational/object-pool.md) vs [Flyweight](../patterns/structural/flyweight.md) | Reuse or share? | Instances are checked out, used exclusively, returned | Instances are shared *simultaneously* by holding no per-client state |
| [Object Pool](../patterns/creational/object-pool.md) vs [Factory Method](../patterns/creational/factory-method.md) | Is lifecycle tracked? | The pool owns instances for their whole lifetime | The factory forgets the object the moment it returns it |
| [Command](../patterns/behavioral/command.md) vs [Memento](../patterns/behavioral/memento.md) | What is in the token? | A request — polymorphic, executable, reversible | A state snapshot — opaque, passed by value, not executable |
| [Command](../patterns/behavioral/command.md) vs [Visitor](../patterns/behavioral/visitor.md) | Fixed action or per-type action? | One action, whatever the receiver | The action varies by the concrete type it lands on |
| [Null Object](../patterns/behavioral/null-object.md) vs [Proxy](../patterns/structural/proxy.md) | Is there a real object behind it? | No — it replaces the object entirely, doing nothing | Yes — it stands in front of a real object and controls access |
| [Mediator](../patterns/behavioral/mediator.md) vs [Observer](../patterns/behavioral/observer.md) | Centralized or distributed? | One coordinator encapsulates all the interaction | Subjects and observers pair off; easier to reuse independently |
| [Iterator](../patterns/behavioral/iterator.md) vs [Visitor](../patterns/behavioral/visitor.md) | Traverse or operate? | Callers need the elements, one at a time | An operation must be applied across a whole type hierarchy |
| [Circuit Breaker](../patterns/architectural/circuit-breaker.md) vs [Retry with Backoff](../patterns/architectural/retry-backoff.md) | Blip or outage? | The dependency is *down* — stop calling it entirely | The failure is transient — call it again, more slowly |
| [Repository](../patterns/architectural/repository.md) vs [Registry](../patterns/architectural/registry.md) | Data or services? | Hiding persistence of domain entities behind a collection API | Locating shared services and configuration by name |
| [Pipeline](../patterns/architectural/pipeline.md) vs [Chain of Responsibility](../patterns/behavioral/chain-of-responsibility.md) | Do all stages run? | Yes — every stage transforms and passes along | No — the first handler that can cope consumes the request |
| [Cache-Aside](../patterns/architectural/cache-aside.md) vs [Proxy](../patterns/structural/proxy.md) | Who owns the cache logic? | The caller reads, misses, loads and populates explicitly | The cache is hidden behind the same interface as the real object |

## Structural twins to be aware of

These share a class diagram and are told apart only by intent — the diagram will not help
you, so go by the deciding question above:

- **Strategy · State · Bridge · Adapter** — all the "handle/body" idiom
- **Composite · Decorator** — both recursive composition over a common interface
- **Decorator · Proxy** — both hold a reference and forward
- **Facade · Mediator** — both centralize access to a group of classes

## When two patterns are complementary, not competing

Frequently mistaken for an either/or:

- **Composite + Decorator** — different intents, routinely used together
- **Abstract Factory + Prototype** — the factory can hold prototypes to clone
- **Abstract Factory + Factory Method** — the factory's methods usually *are* factory methods
- **Command + Memento** — the command stores the memento it needs to undo itself
- **Composite + Iterator / Visitor** — traverse a tree, or apply an operation across one
- **Chain of Responsibility + Composite** — a node's parent acts as its successor
- **Retry + Circuit Breaker** — retry inside, breaker outside; see the note in
  [circuit-breaker.md](../patterns/architectural/circuit-breaker.md)
- **Flyweight + State / Strategy** — stateless state and strategy objects are shareable
- **Template Method + Factory Method** — factory methods are typically called from template methods


