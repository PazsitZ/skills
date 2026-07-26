# Principles ↔ design patterns

Most SOLID fixes have a name. This maps each principle to the patterns that implement it and the
patterns that fight it.

> Pattern names here are **plain text on purpose** — the detail docs live in the separate
> `design-patterns` skill, and hard-coding a path between the two trees would break the moment either
> one moves. **Load the design-patterns skill for the pattern doc**, then come back. Do not propose a
> pattern from memory; the *Do NOT reach for this when* gate in its doc is the part that matters.

## The map

| Principle | Implemented by | In tension with |
|---|---|---|
| **SRP** | Facade · Repository · Command · Pipeline · Strategy | Facade (a facade that grows becomes the god class it hid) |
| **OCP** | Strategy · Decorator · Template Method · Visitor · Chain of Responsibility · Registry · Abstract Factory | Simple Factory (its selection switch must be edited per product) · Visitor (open to new operations, *closed* to new types) |
| **LSP** | Composite · Null Object · Template Method · Adapter · Strategy | Deep inheritance of any shape; Decorator when the wrapper changes the wrapped contract |
| **ISP** | Role interfaces · Adapter · Proxy · Facade (as a narrow door onto a wide subsystem) | Facade (when it becomes the wide interface) · generic `Repository<T>` accumulating every query |
| **DIP** | Dependency Injection · Repository · Adapter · Registry · Strategy · Ports and Adapters | Singleton · module-level global clients · Service Locator (hides the dependency instead of inverting it) |

## Reading it the other way

Which principle a pattern is really buying you, when someone asks "why are we adding this?":

| Pattern | Primary principle | What it actually buys |
|---|---|---|
| Strategy | OCP | A new algorithm is a new implementation, not a new branch |
| Decorator | OCP | Behavior added per-instance at runtime, without touching the wrapped type |
| Template Method | OCP + LSP | The skeleton is fixed; only the varying steps are subclassed |
| Visitor | OCP (operations) | New operations over a type set you must not edit — at the cost of closing the type set |
| Adapter | ISP + DIP + LSP | An incompatible or fat third-party surface becomes the narrow one your policy declared |
| Facade | SRP + ISP | Callers stop knowing a six-step subsystem sequence |
| Repository | SRP + DIP | Persistence stops being interleaved with business rules |
| Dependency Injection | DIP | Collaborators come from outside, so policy never names a detail |
| Registry | OCP + DIP | One named lookup instead of each module wiring its own |
| Null Object | LSP | Removes the `if x is None` guard the base contract should never have needed |
| Composite | LSP | One item and a tree of items honour the same contract |
| Command | SRP | An action and its arguments become a thing you can queue, log, and undo |
| Pipeline | SRP + OCP | Each transform is one stage, independently reorderable |

## Two cautions

**A pattern is not a compliance certificate.** A Strategy hierarchy whose implementations have
incompatible contracts violates LSP while looking like textbook OCP. A Repository that exposes
`executeSql(String)` violates DIP while being named after the pattern that fixes it. The pattern is
the shape; the principle is the property, and the shape does not guarantee the property.

**Most violations do not need a pattern at all.** The highest-frequency fixes in this catalog are
*extract function*, *extract module*, *pass the collaborator in*, *delete the setter*, and *narrow
the type annotation*. Reach for a named pattern when the structure genuinely needs one — the gates in
the design-patterns skill exist because reaching too early is the more common failure.
