# Visitor

**Category** behavioral · **Frequency** Situational

## Intent
Add new operations over a fixed set of types without modifying those types.

## Reach for this when
- The **type set is stable** but operations keep being added: an AST gets a type checker,
  then a formatter, then an optimiser
- Each new operation would otherwise mean editing every class in the hierarchy
- An operation spans the hierarchy and needs to accumulate state across nodes — computing a
  total, collecting errors, emitting code
- The types are third-party or generated and you cannot add methods to them

## Do NOT reach for this when
- **New types get added often.** Every new type forces a new method on the visitor interface
  and on every existing visitor. Visitor trades "easy to add operations" for "painful to add
  types" — check which axis actually moves before adopting it
- There is one operation. A function with a `match` or `switch` is clearer
- The operation needs the types' private state. Visitor forces wide public accessors, which
  breaks the encapsulation it claims to respect
- You only need to traverse and read — that is an [Iterator](iterator.md)

## Cost
The double-dispatch ceremony (`accept` calling `visit`) is boilerplate that obscures intent
for readers who do not know the pattern. It couples the hierarchy to the visitor interface
permanently. Adding one type is a change across every visitor in the codebase. Traversal
order gets tangled with the operation unless you separate them deliberately.

## Java (17+)
```java
sealed interface Animal permits Monkey, Lion, Dolphin {}

record Monkey()  implements Animal {}
record Lion()    implements Animal {}
record Dolphin() implements Animal {}

String speak(Animal animal) {
    return switch (animal) {                     // exhaustive: compiler checks it
        case Monkey m  -> "Ooh oo aa aa!";
        case Lion l    -> "Roaaar!";
        case Dolphin d -> "Tuut tuttu tuutt!";
    };
}

String jump(Animal animal) {                     // a new operation: one new function
    return switch (animal) {
        case Monkey m  -> "Jumped 20 feet high, onto the tree!";
        case Lion l    -> "Jumped 7 feet, back on the ground!";
        case Dolphin d -> "Walked on water a little and disappeared";
    };
}
```

**This is the collapse** — `sealed` plus pattern-matching `switch` gives you everything
Visitor provides: operations added without touching the types, and exhaustiveness checked at
compile time (miss a case and it will not compile). No `accept`, no `visit`, no interface.

**Classic form** — the double-dispatch version:

```java
interface AnimalOperation { void visitMonkey(Monkey m); void visitLion(Lion l); }
interface Animal { void accept(AnimalOperation op); }
```

Use it when the type set is **open** — third parties add subtypes you cannot enumerate, so
`sealed` is unavailable. Also required on Java versions before pattern matching for `switch`
(finalised in Java 21).

## Python
```python
from functools import singledispatch

@singledispatch
def speak(animal) -> str:
    raise NotImplementedError(f"no speak() for {type(animal).__name__}")

@speak.register
def _(animal: Monkey) -> str:  return "Ooh oo aa aa!"

@speak.register
def _(animal: Lion) -> str:    return "Roaaar!"

@speak.register
def _(animal: Dolphin) -> str: return "Tuut tuttu tuutt!"
```

**Pythonic alternative** — `functools.singledispatch` is the visitor, built in. Dispatch is
on the first argument's type, new operations are new dispatch groups, and the animal classes
never learn that `speak` exists. Adding an operation touches nothing else.

`match` statements are the other spelling, and read better when the operation is one function
with a handful of cases:

```python
def speak(animal: Animal) -> str:
    match animal:
        case Monkey():  return "Ooh oo aa aa!"
        case Lion():    return "Roaaar!"
        case _:         raise NotImplementedError(animal)
```

Neither gets you Java's exhaustiveness guarantee — Python cannot tell you a case is missing,
so keep the `raise` on the fallback rather than returning a default. Do not write
`accept`/`visit` double dispatch in Python; it exists solely to work around static single
dispatch, which Python does not have.

> ⚠ **Contested** — whether to reach for `singledispatch` at all is arguable. A plain
> `if isinstance(...)` chain is more obvious to most readers and perfectly fine for three
> types in one function; `singledispatch` pays off once the operation set grows or extensions
> live in other modules. Do not convert working `isinstance` code on principle.

## Confusable with
[Iterator](iterator.md) · [Command](command.md) · [Strategy](strategy.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Composite](../structural/composite.md) · [Iterator](iterator.md) · [Interpreter](interpreter.md)

Visitor applies an operation across a [Composite](../structural/composite.md); the two are
routinely paired, since an AST is a composite and every pass over it is a visitor.

