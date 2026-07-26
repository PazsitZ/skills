# State

**Category** behavioral · **Frequency** Common

## Intent
Let an object change its behavior by swapping the object that represents its current state.

## Reach for this when
- Methods start with a long `if/elif` on a status field, and every method repeats it
- Only certain transitions are legal, and illegal ones must be rejected — an order cannot
  ship before it is paid
- Adding a new state currently means editing every method of the class
- The behavior of an operation differs entirely depending on the phase the object is in
- The state machine is real and worth naming: connection lifecycle, order workflow,
  document review, media player

## Do NOT reach for this when
- There are two states and three methods. `if self._connected:` is clearer than two classes
- The "states" are really *algorithm choices* selected by the caller and never transitioned —
  that is [Strategy](strategy.md)
- No transition rules exist; the field is just a label. Then it is data, not a state machine
- The state machine is large and formal. Beyond roughly a dozen states, a table-driven
  machine or a library beats one class per state

## Cost
One class per state, plus transition logic distributed across them — the machine as a whole
is never visible in one place, which is the pattern's real weakness. State objects need
access back to the context to trigger transitions, creating a cycle. Adding a *method* to the
interface means editing every state class (the mirror of the problem it solved).

## The transition table

Write this down before writing classes. If you cannot fill it in, you do not have a state
machine yet.

| From | Event | To | Illegal because |
|---|---|---|---|
| `Idle` | `pickUp` | `PickedUp` | — |
| `Idle` | `dial` | — | cannot dial before picking up |
| `PickedUp` | `dial` | `Calling` | — |
| `PickedUp` | `hangUp` | `Idle` | — |
| `Calling` | `hangUp` | `Idle` | — |
| `Calling` | `dial` | — | already dialling |

## Java (17+)
```java
sealed interface PhoneState permits Idle, PickedUp, Calling {
    default PhoneState pickUp() { throw new IllegalStateException("cannot pick up"); }
    default PhoneState hangUp() { throw new IllegalStateException("cannot hang up"); }
    default PhoneState dial()   { throw new IllegalStateException("cannot dial"); }
}

record Idle()     implements PhoneState { public PhoneState pickUp() { return new PickedUp(); } }
record PickedUp() implements PhoneState {
    public PhoneState dial()   { return new Calling(); }
    public PhoneState hangUp() { return new Idle(); }
}
record Calling()  implements PhoneState { public PhoneState hangUp() { return new Idle(); } }

final class Phone {
    private PhoneState state = new Idle();
    void pickUp() { state = state.pickUp(); }       // transitions return the next state
    void dial()   { state = state.dial();   }
}
```

**Note the shape** — each method *returns the next state* rather than mutating the context.
That keeps states immutable (hence `record`), makes illegal transitions a single `default`
method instead of repeated throws, and lets `sealed` tell the compiler the state set is closed.

**Classic form** — mutable state objects holding a reference back to the context and calling
`context.setState(...)`. Use it when a transition must also perform side effects on the
context; the return-the-next-state form is cleaner when transitions are pure.

## Python
```python
from enum import Enum, auto

class Phase(Enum):
    IDLE = auto()
    PICKED_UP = auto()
    CALLING = auto()

TRANSITIONS: dict[tuple[Phase, str], Phase] = {
    (Phase.IDLE,      "pick_up"): Phase.PICKED_UP,
    (Phase.PICKED_UP, "dial"):    Phase.CALLING,
    (Phase.PICKED_UP, "hang_up"): Phase.IDLE,
    (Phase.CALLING,   "hang_up"): Phase.IDLE,
}

class Phone:
    def __init__(self) -> None:
        self._phase = Phase.IDLE

    def _fire(self, event: str) -> None:
        try:
            self._phase = TRANSITIONS[(self._phase, event)]
        except KeyError:
            raise IllegalTransition(f"cannot {event} while {self._phase.name}") from None

    def pick_up(self) -> None: self._fire("pick_up")
    def dial(self) -> None:    self._fire("dial")
```

**Pythonic alternative** — an `Enum` plus a transition dict. The entire machine is legible in
one place, illegal transitions are rejected by absence rather than by a throw in every class,
and adding a state is one enum member plus its rows. This is usually the better trade in
Python; the transition table *is* the documentation.

Reach for one-class-per-state when states carry substantial behavior of their own — different
data, different collaborators, dozens of lines each — rather than just gating which
transitions are legal. For anything large or safety-critical, use a state machine library
rather than either hand-rolled form.

## Confusable with
[Strategy](strategy.md) · [Command](command.md) · [Flyweight](../structural/flyweight.md) — see [disambiguation](../../references/disambiguation.md)

Strategy and State have the same structure and differ only in intent: Strategy is chosen once
by the client, State transitions itself as a consequence of its own operations.

## Composes with
[Flyweight](../structural/flyweight.md) · [Singleton](../creational/singleton.md) · [Observer](observer.md) · [Memento](memento.md)

Stateless state objects hold nothing per-instance, so they are commonly shared — as
flyweights or singletons — rather than allocated per transition.

