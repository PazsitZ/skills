# Mediator

**Category** behavioral · **Frequency** Situational

## Intent
Route all communication between a set of objects through one coordinator, so they stop
referencing each other.

## Reach for this when
- N objects hold direct references to each other and the coupling is approaching N²
- Changing one component means editing several others that talk to it
- Interaction rules are scattered across the participants and no single place describes the
  protocol
- Components should be reusable in isolation but currently drag their peers along
- Classic cases: chat rooms, dialog boxes where enabling one field depends on three others,
  air traffic control

## Do NOT reach for this when
- Communication is one-directional and the callee should not know the caller — that is
  [Observer](observer.md), and it is easier to reuse
- You are simplifying access to a subsystem *from outside*, adding no logic and unknown to
  the subsystem — that is a [Facade](../structural/facade.md)
- There are three components with two links between them. N² of 3 is not a problem
- The coordination is really a fixed sequence — that is a
  [Pipeline](../architectural/pipeline.md) or [Template Method](template-method.md)

## Cost
The mediator becomes the place all complexity goes. It knows every colleague and every rule,
so it grows monotonically and is the hardest class in the module to change — you have traded
N² coupling for one god object. GoF notes reusable Mediators are harder to build than
reusable Observers, which is why Observer is usually the better first reach.

## Java (17+)
```java
interface ChatRoom {
    void showMessage(User sender, String message);
}

final class BasicChatRoom implements ChatRoom {          // the mediator
    public void showMessage(User sender, String message) {
        System.out.printf("%s [%s]: %s%n",
            LocalDateTime.now(), sender.name(), message);
    }
}

final class User {                                        // a colleague
    private final String name;
    private final ChatRoom room;                          // knows only the mediator

    User(String name, ChatRoom room) { this.name = name; this.room = room; }
    String name() { return name; }

    void send(String message) { room.showMessage(this, message); }
}

var room = new BasicChatRoom();
new User("John", room).send("Hi there!");                 // John never references Jane
```

**Classic form** — as above; there is no modern collapse, because the point is a real object
holding real coordination rules. Keep the mediator behind an *interface* so colleagues depend
on the contract rather than the implementation, which is what makes them independently
testable.

## Python
```python
from typing import Protocol

class ChatRoom(Protocol):
    def show_message(self, sender: "User", message: str) -> None: ...

class BasicChatRoom:                                       # the mediator
    def show_message(self, sender: "User", message: str) -> None:
        print(f"{datetime.now():%b %d, %H:%M} [{sender.name}]: {message}")

@dataclass
class User:                                                # a colleague
    name: str
    room: ChatRoom                                         # knows only the mediator

    def send(self, message: str) -> None:
        self.room.show_message(self, message)
```

**Pythonic alternative** — the pattern stands; only the base classes go away. Where it does
collapse is when the mediator has no state and one rule: then it is a function that the
colleagues are given, and `Protocol` is unnecessary.

Watch the growth. A mediator that has accumulated a method per colleague pair has become the
god object the pattern warns about — at that point split it by concern, or move to
[Observer](observer.md) so components subscribe to events rather than being wired through a
central authority. In practice, an event bus (Observer at module scale) is the more common
answer in Python codebases, and it stays reusable as the component set changes.

## Confusable with
[Facade](../structural/facade.md) · [Observer](observer.md) · [Chain of Responsibility](chain-of-responsibility.md) — see [disambiguation](../../references/disambiguation.md)

Facade is unidirectional, adds no behavior, and the subsystem does not know it exists.
Mediator is multidirectional, adds coordination logic, and colleagues hold a reference to it.

## Composes with
[Observer](observer.md) · [Composite](../structural/composite.md)

A mediator can use Observer to register colleagues dynamically, and can itself be composed
from smaller mediators via Composite.

