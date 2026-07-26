# Open/Closed Principle

**Letter** O · **Coined** Bertrand Meyer, 1988 · **Violation frequency** Common — and commonly
over-applied

## Intent
Software entities should be open for extension, but closed for modification.

## What it actually says
There are **two** open/closed principles and they are not the same, which is most of the confusion.

**Meyer's original (1988).** A module is *open* if it can be extended; *closed* if it has a stable,
published interface other modules may depend on. Meyer's mechanism was **inheritance**: once a class
is released and has clients, you do not edit it — you subclass it. This form aged badly along with
implementation inheritance itself.

**Martin's polymorphic form (1990s onward).** Depend on an *abstraction*; add behavior by adding a
new implementation of that abstraction, not by editing the code that consumes it. The abstraction is
closed; the set of implementations is open. This is the form meant in a modern review.

The real claim is narrower than the slogan suggests: **you cannot make a module closed against every
kind of change, only against the kind you chose.** A payment processor closed against *new payment
methods* is still wide open to a change in the payment *interface*. Picking the axis is the whole
skill; picking it wrong buys you an abstraction that must be edited anyway, at a higher price.

**What it is not.** OCP is not "never edit existing code" — bug fixes are edits, and pretending
otherwise produces subclass hierarchies built to route around a two-line correction. It is not a
prohibition on `if`. And it is not free: every extension point is a permanent design commitment.

## Symptoms of violation
- A `switch` or `if/elif` on a type or provider enum that has grown a branch per feature, and every
  new feature means editing that same function
- Adding a supported file format / payment method / notification channel requires touching five
  unrelated files, all of them in the same predictable way
- The diff for "add feature N+1" looks identical to the diff for feature N — a copy-paste with two
  identifiers changed
- A core class carries `instanceof` / `isinstance` checks against its own subtypes
- Merge conflicts cluster on one function because every team adds their case to it

## Do NOT over-apply when
- **There is one implementation and you cannot name the second.** This is the single most expensive
  mistake in SOLID. An interface with one implementor is a redirect, not a seam. YAGNI wins here —
  add the abstraction when the second case actually arrives, and the refactor is cheap because the
  first case taught you where the axis really is
- The set of variants is genuinely closed and known: `NORTH, SOUTH, EAST, WEST`. An exhaustive
  `switch` over a sealed set is *better* than polymorphism, because the compiler will tell you every
  place to update if the set ever changes. Scattering four cases across four files hides that
- The variation is data, not behavior. A config table or a dict beats a class hierarchy
- You need to add new *operations* over a fixed type set rather than new *types*. OCP over types and
  OCP over operations pull in opposite directions; you cannot have both (this is the expression
  problem, and it is why Visitor exists)
- The code has no observed change pressure. A function nobody has edited in two years does not need
  to be opened

## Cost
An interface, a registration or dispatch site, and one more level of indirection at every call.
Control flow stops being readable in one file: "what happens when I process a Stripe payment?"
becomes a search for implementors. Over-eager OCP produces the *framework-in-waiting* smell — plugin
machinery, abstract bases, and configuration for variants that never materialised. That cost is paid
every day by every reader; the benefit only arrives if the second variant does.

## Java (17+)
```java
// ✗ violates — every new channel edits this method
final class Notifier {
    void send(String channel, String message) {
        switch (channel) {
            case "email" -> sendEmail(message);
            case "sms"   -> sendSms(message);
            case "push"  -> sendPush(message);       // ...and a fourth, and a fifth
            default      -> throw new IllegalArgumentException(channel);
        }
    }
}
```

```java
// ✓ complies — the abstraction is closed, the implementations are open
@FunctionalInterface
interface Channel {
    void send(String message);
}

final class Notifier {
    private final Map<String, Channel> channels;      // injected

    Notifier(Map<String, Channel> channels) { this.channels = channels; }

    void send(String channel, String message) {
        var target = channels.get(channel);
        if (target == null) throw new IllegalArgumentException(channel);
        target.send(message);
    }
}
```

**Modern Java note** — a single-method extension point is a `@FunctionalInterface`, so a new channel
is a lambda or a method reference, not a class. Java 17 also gives you the *other* correct answer:
when the variant set is genuinely fixed, declare `sealed interface Channel permits Email, Sms, Push`
and `switch` over it. The compiler then enforces exhaustiveness, and adding a permitted type breaks
the build everywhere it must — which is precisely the safety that scattering implementations across
files gives up. **Sealed + exhaustive switch is the right choice for closed sets; open interfaces are
for genuinely open ones.**

## Python
```python
# ✗ violates
def export(records: list[Record], fmt: str) -> str:
    if fmt == "csv":
        return "\n".join(",".join(r.fields) for r in records)
    elif fmt == "json":
        return json.dumps([r.as_dict() for r in records])
    elif fmt == "xml":                                  # a new branch every quarter
        ...
    raise ValueError(fmt)
```

```python
# ✓ complies
Exporter = Callable[[list[Record]], str]

def to_csv(records: list[Record]) -> str:
    return "\n".join(",".join(r.fields) for r in records)

def to_json(records: list[Record]) -> str:
    return json.dumps([r.as_dict() for r in records])

EXPORTERS: dict[str, Exporter] = {"csv": to_csv, "json": to_json}

def export(records: list[Record], fmt: str) -> str:
    try:
        return EXPORTERS[fmt](records)
    except KeyError:
        raise ValueError(f"unknown format: {fmt}") from None
```

**Pythonic note** — the extension point is a **dict of callables**, not a class hierarchy. No ABC, no
`Exporter` base, no `class CsvExporter(Exporter)` with one method. Adding XML is one function plus
one dict entry, and the dict is the registry. If registration should happen at import time, a
decorator (`@register("xml")`) turns the dict into a plugin table without adding a single class.

Escalate to `typing.Protocol` plus real classes only when an exporter needs state, configuration, or
a lifecycle (`open()` / `close()`). One function and no state means one function.

> ⚠ **Contested** — "closed for modification" is the most disputed sentence in SOLID. In a codebase
> you own, with tests and version control, editing the switch is often *cheaper and clearer* than
> the indirection that avoids it, and a growing school argues OCP mattered most in an era of shipped
> binaries and expensive recompiles. The defensible core survives: OCP earns its keep across a
> **published API or plugin boundary** you do not control, and at the third variant of anything.
> Inside a module you can refactor freely, "just change the code" is a legitimate answer.

## Confusable with
[Liskov Substitution](liskov-substitution.md) · [Dependency Inversion](dependency-inversion.md) ·
[Single Responsibility](single-responsibility.md) — see [misreadings](../references/misreadings.md)

## Enforced by
Strategy · Decorator · Template Method · Visitor · Chain of Responsibility · Registry. In tension
with Simple Factory, whose selection switch must be edited for every new product — the switch is
usually worth centralising in exactly one place rather than eliminating. See
[patterns-map](../references/patterns-map.md).
