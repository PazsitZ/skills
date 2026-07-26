# Companion principles

The neighbours SOLID is habitually confused with, or quoted alongside. Each gets its statement, the
way it is routinely over-applied, and how it interacts with the five. None of them get a full doc —
if you need one of these in depth, the interaction column is the part SOLID material usually omits.

## DRY — Don't Repeat Yourself

*Every piece of knowledge must have a single, unambiguous, authoritative representation within a
system.* (Hunt & Thomas, *The Pragmatic Programmer*)

**Over-applied as:** "no two lines of code may look alike." DRY is about **knowledge**, not
characters. Two functions with identical bodies that encode two different business rules are not
duplication — they are two rules that currently agree, and merging them couples the billing team to
the reporting team's next change.

**Interaction with SOLID:** DRY over-applied manufactures precisely the coupling **SRP** exists to
remove. When a shared helper accumulates boolean flags so each caller can opt out of the parts that
do not apply to it, DRY has produced a multi-actor module. The tiebreaker: *would these two copies
change for the same reason, at the same time, at the same person's request?* If not, leave them
duplicated. Prefer the wrong abstraction's cost to be paid once (duplication) rather than daily
(a shared abstraction that fits nobody).

## KISS — Keep It Simple

*Prefer the simplest construction that solves the problem.*

**Over-applied as:** a veto on any abstraction, used to defend a 900-line function as "simple"
because it has no interfaces in it. Simple is not the same as easy, short, or flat — a long chain of
special cases is complex even with no indirection in sight.

**Interaction with SOLID:** the standing counterweight to all five. Every principle here buys a
property with indirection, and KISS is the question "is the property worth it *here*". It is the
reason each principle doc in this library has a `Do NOT over-apply when` section.

## YAGNI — You Aren't Gonna Need It

*Do not build capability for requirements you only anticipate.* (Extreme Programming)

**Over-applied as:** refusing structure that the *current* requirements already justify, or treating
"we have two cases today" as speculation.

**Interaction with SOLID:** the direct antagonist of **OCP**, and the one that should usually win
first. An extension point built before the second variant is a guess about which axis will vary, and
guesses about that are wrong more often than not. The stable sequencing: write the first case
concretely; write the second case concretely; extract the abstraction when the third arrives, by
which point the axis is observed rather than predicted. The one standing exception is **DIP** at an
I/O boundary — the test fake is a real second implementation on day one, so the seam is not
speculative.

## Law of Demeter — principle of least knowledge

*A method should only call methods on: itself, its parameters, objects it created, and its own
fields.* In practice: **one dot, not four** — `order.customer().address().city().name()` reaches
through three objects it should not know exist.

**Over-applied as:** wrapper methods on every class to satisfy the letter of the rule, which just
relocates the coupling into a layer of pass-through delegates. It also does not apply to fluent
builders or to data structures, where chaining is the point (`stream().filter().map().toList()` is
not a violation).

**Interaction with SOLID:** a chain of dots is a dependency on a whole object graph's *shape*, so it
is a **DIP** violation in miniature — the caller depends on details several levels down. It usually
signals a missing method on the nearest object: `order.shippingCity()` instead of the chain. Related
to **Tell-Don't-Ask** below.

## Composition over Inheritance

*Prefer assembling behavior from parts you hold to inheriting it from a parent.* (Gang of Four:
"favor object composition over class inheritance")

**Over-applied as:** eliminating inheritance entirely, including the cases where a genuine "is-a"
with a stable contract is the clearest expression — sealed hierarchies and algebraic-data-type-style
modelling are inheritance used well.

**Interaction with SOLID:** the most reliable structural fix for an **LSP** violation. Inheritance
inherits the base contract whether the subtype can honour it or not; composition takes only what it
needs and forwards the rest deliberately. It also serves **ISP** — a composed object implements the
role interfaces it can satisfy rather than everything an ancestor declared. When an LSP violation
resists repair, the answer is usually "this should have been a field, not a superclass."

## Tell, Don't Ask

*Tell an object to do something; do not extract its state and decide on its behalf.* Replace
`if (account.balance() >= amount) account.setBalance(account.balance() - amount)` with
`account.withdraw(amount)`.

**Over-applied as:** forbidding getters outright, which breaks serialisation, reporting, and any
legitimate query. Query methods are fine; the smell is a *decision* made outside the object that owns
the data the decision depends on.

**Interaction with SOLID:** asking-then-deciding puts a rule about an object's invariants into a
caller that does not own them, which is both an **SRP** violation (the rule now has two homes) and
an invariant leak that makes **LSP** compliance harder to guarantee. Moving the decision inside is
also what turns an anemic data holder back into a model — the failure mode that over-applied SRP
tends to produce.
