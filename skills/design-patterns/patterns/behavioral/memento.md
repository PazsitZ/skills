# Memento

**Category** behavioral · **Frequency** Situational

## Intent
Capture an object's internal state into an opaque token so it can be restored later, without
exposing the object's internals.

## Reach for this when
- You need undo, rollback, or "revert to last saved" — an editor, a form, a drawing tool
- A speculative operation may need to be abandoned and the prior state restored
- Checkpoints must be taken during a long process so it can resume rather than restart
- The state to preserve is genuinely private and should not become public API just to be saved

## Do NOT reach for this when
- The object is immutable. "Restoring" is just keeping the old reference — there is nothing
  to capture
- The state is already public and serialisable. Copy it; a dedicated memento type adds nothing
- You need to undo *actions* rather than restore *state*. A [Command](command.md) that knows
  its own inverse is usually smaller and composes better
- The state is large and snapshots are frequent. Memory grows with history length; you need
  deltas, not snapshots
- What you actually want is version history for the user. That is a domain feature with
  storage and retention concerns, not a pattern

## Cost
Memory scales with the number of snapshots held. Deep state means deep copies, which are
slow and easy to get subtly wrong — a shallow memento that shares a mutable list silently
fails to isolate anything. Every new field on the originator must be added to the memento and
its restore path, and forgetting one produces a partial restore that is very hard to diagnose.

## Java (17+)
```java
final class Editor {
    private String content = "";

    record Snapshot(String content) {}              // the memento: opaque to callers

    void type(String words) { content = content + " " + words; }
    String content() { return content; }

    Snapshot save() { return new Snapshot(content); }
    void restore(Snapshot snapshot) { content = snapshot.content(); }
}

var editor = new Editor();
editor.type("This is the first sentence.");
var saved = editor.save();                          // caretaker holds it, cannot read it usefully

editor.type("And this is second.");
editor.restore(saved);                              // back to the first sentence
```

**Nested record** — declaring `Snapshot` inside `Editor` is what preserves encapsulation:
the caretaker can hold and pass the token but has no business interpreting it, and only
`Editor` knows how to apply it. A `record` gives immutability for free, which matters — a
mutable memento can be altered after capture and is then not a snapshot of anything.

## Python
```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class EditorState:                                  # the memento
    content: str
    cursor: int

class Editor:
    def __init__(self) -> None:
        self._state = EditorState(content="", cursor=0)

    def type(self, words: str) -> None:
        self._state = replace(self._state,
                              content=f"{self._state.content} {words}".strip())

    def save(self) -> EditorState:
        return self._state                          # already immutable — no copy needed

    def restore(self, snapshot: EditorState) -> None:
        self._state = snapshot
```

**Pythonic alternative** — hold the mutable state in a **frozen dataclass** and the pattern
mostly disappears: `save()` returns the current state object, and because it cannot change,
no copying is required at all. Mutation becomes `replace()`, which produces a new state and
leaves every previously-saved snapshot valid. This removes the deep-copy hazard entirely,
which is the pattern's main source of bugs.

If the state must stay mutable, `copy.deepcopy(self.__dict__)` is the blunt version — correct
but slow, and it copies things you may not want copied (open files, connections). Prefer an
explicit snapshot type listing exactly the fields that matter.

For undo specifically, pair this with [Command](command.md): each command stores the memento
it needs to reverse itself, and the undo stack is a list of commands rather than a list of
whole-object snapshots.

## Confusable with
[Command](command.md) · [Prototype](../creational/prototype.md) · [Private Class Data](../structural/private-class-data.md) — see [disambiguation](../../references/disambiguation.md)

Command and Memento are both tokens passed around and used later. A Command is a *request*
and is polymorphic; a Memento is *state* and is passed by value with a deliberately narrow
interface.

## Composes with
[Command](command.md) · [Iterator](iterator.md) · [State](state.md)

An iterator can hold a memento to capture its position in a traversal.

