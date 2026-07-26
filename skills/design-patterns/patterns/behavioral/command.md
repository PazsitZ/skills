# Command

**Category** behavioral · **Frequency** Common

## Intent
Package an action, its receiver and its arguments into an object that can be stored, passed
around, and invoked later.

## Reach for this when
- You need **undo/redo** — the command knows how to reverse itself
- Actions must be queued, scheduled, or retried: a job queue is a queue of commands
- Actions must be logged or replayed — audit trails, event sourcing, crash recovery
- The invoker must be decoupled from the receiver: a menu item, key binding and toolbar
  button all trigger the same command without knowing what executes it
- Actions must be composed into transactions that roll back as a group

## Do NOT reach for this when
- You just want to call a method. A command object that wraps a single call with no undo,
  no queueing and no logging is ceremony
- The action is invoked immediately at the call site and never stored
- A closure would do. If the "command" is one `execute()` and nothing else, that is a
  function
- You need per-type behavior across a type hierarchy — that is a [Visitor](visitor.md)

## Cost
One class per action; a codebase can end up with hundreds. Undo is harder than it looks —
a command must capture enough state to reverse itself, and inverse operations are not always
exact. Command history holds references, so a long undo stack keeps objects alive.

## Java (17+)
```java
interface Command {
    void execute();
    void undo();
}

record TurnOn(Bulb bulb) implements Command {
    public void execute() { bulb.turnOn();  }
    public void undo()    { bulb.turnOff(); }
}

final class RemoteControl {                       // invoker
    private final Deque<Command> history = new ArrayDeque<>();

    void submit(Command command) {
        command.execute();
        history.push(command);
    }

    void undoLast() {
        if (!history.isEmpty()) history.pop().undo();
    }
}
```

**Runnable collapse** — when there is no undo and no stored state, `Runnable` (or
`Supplier<T>` for a result) is the command interface, and a lambda is the command:

```java
executor.submit(() -> bulb.turnOn());             // fire-and-forget needs no Command type
```

Keep the explicit interface as soon as you need `undo()`, serialisation, or a name to log —
a lambda has none of those.

## Python
```python
from typing import Protocol

class Command(Protocol):
    def execute(self) -> None: ...
    def undo(self) -> None: ...

@dataclass(frozen=True)
class TurnOn:
    bulb: Bulb
    def execute(self) -> None: self.bulb.turn_on()
    def undo(self) -> None:    self.bulb.turn_off()

class RemoteControl:
    def __init__(self) -> None:
        self._history: list[Command] = []

    def submit(self, command: Command) -> None:
        command.execute()
        self._history.append(command)

    def undo_last(self) -> None:
        if self._history:
            self._history.pop().undo()
```

**Pythonic alternative** — for fire-and-forget, `functools.partial` *is* a command object:
it binds the receiver and arguments into a callable you can store and invoke later.

```python
queue.append(functools.partial(bulb.turn_on))     # deferred, storable, no class
```

The class form is required the moment you need a second operation (`undo`), because a
`partial` carries only one. It is also required when commands must be serialised to a queue
or database — a `partial` cannot be pickled reliably, whereas a frozen dataclass of plain
data can. So: `partial` for deferred calls, a dataclass implementing the protocol for
anything with undo, persistence, or a name.

## Confusable with
[Memento](memento.md) · [Strategy](strategy.md) · [Visitor](visitor.md) · [Chain of Responsibility](chain-of-responsibility.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Memento](memento.md) · [Composite](../structural/composite.md) · [Prototype](../creational/prototype.md) · [Chain of Responsibility](chain-of-responsibility.md)

A command commonly holds the [Memento](memento.md) it needs to undo itself. "Macro command"
— one command executing a batch — is Command plus [Composite](../structural/composite.md).
A command copied before going on the history list is acting as a
[Prototype](../creational/prototype.md).

