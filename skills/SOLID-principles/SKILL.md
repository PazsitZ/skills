---
name: solid-principles
description: >
  The five SOLID principles with the precise formulation of each, symptom-based
  lookup, Python and modern-Java violation/fix pairs, over-application gates,
  and where the principles conflict with each other.
  USE FOR: reviewing a class or module against SOLID; naming which principle a
  piece of code violates; deciding whether a proposed abstraction is justified;
  "is this an SRP violation"; settling SRP-vs-ISP or DIP-vs-DI confusion;
  arguing for or against adding an interface.
  DO NOT USE FOR: bug fixes; single-function edits; new code under ~100 LOC;
  performance work; choosing a design pattern (that is the design-patterns
  skill); code whose structure is already settled and causing no pain.
---

# SOLID Principles

Five principles for where to put boundaries in object-oriented code. Organized for *diagnosis* —
match a symptom, read one doc — not for reading end to end.

## STOP — gate

Check these before naming a principle. If any fails, the answer is "no change".

1. **These are heuristics with a price, not laws.** Every one of the five buys a property with
   indirection, and the indirection is paid by every reader on every visit. A violation is only a
   defect if it is costing something *observable*.
2. **Name the pain, in the past tense.** "This class changes for two reasons" is a theory. "Billing
   and reporting both edited this file last sprint and conflicted" is a violation. If the pain is
   hypothetical, so is the fix.
3. **Can you name the concrete second case?** Second actor, second variant, second implementation.
   If there is one and there will only ever be one, do not add the abstraction. "We might swap it
   later" is not a second case. The one standing exception: at an I/O boundary the *test fake* is a
   real second implementation, so a seam there is justified on day one.
4. **Do not apply all five to new code.** Applied preemptively and simultaneously they produce the
   over-abstracted mess they exist to prevent. Write the first case concretely. Principles are how
   you decide where to cut when the code is already telling you it hurts.

## How to use

1. Find what you can see in the code in **§Symptom index** → one principle.
2. **Read that principle's doc before naming it in a review or proposing a refactor.** Each doc
   carries a `What it actually says` section that displaces the slogan version, and a
   `Do NOT over-apply when` gate that is frequently the correct answer.
3. If two principles both seem to fit, or the slogan is doing your reasoning for you, read
   [references/misreadings.md](references/misreadings.md).
4. If the fix looks like it has a name, [references/patterns-map.md](references/patterns-map.md)
   maps each principle to the patterns that implement it — then load the `design-patterns` skill for
   the pattern's own doc.

## Symptom index

Primary retrieval surface. Keyed on what you can *observe* in the code.

### Who changes this?

| You are seeing… | Principle | Doc |
|---|---|---|
| Two teams edit the same class for unrelated reasons and their commits collide | SRP | [→](principles/single-responsibility.md) |
| One conceptual change requires edits across six files | SRP | [→](principles/single-responsibility.md) |
| A class named `…Manager`, `…Processor`, `…Util`, or containing `And` | SRP | [→](principles/single-responsibility.md) |
| Business rules and I/O in the same method — a tax calculation that also opens a DB connection | SRP | [→](principles/single-responsibility.md) |
| A test for one behavior must construct four collaborators it never asserts against | SRP | [→](principles/single-responsibility.md) |
| Two methods on a class share no fields | SRP | [→](principles/single-responsibility.md) |

### Adding the next variant

| You are seeing… | Principle | Doc |
|---|---|---|
| A `switch`/`if-elif` on a type or provider enum that grows a branch per feature | OCP | [→](principles/open-closed.md) |
| The diff for "add feature N+1" is a copy of the diff for feature N with two identifiers changed | OCP | [→](principles/open-closed.md) |
| Adding a format / payment method / channel means touching five files the same way | OCP | [→](principles/open-closed.md) |
| A class runs `instanceof` / `isinstance` checks against its own subtypes | OCP | [→](principles/open-closed.md) |
| Merge conflicts always land on the same dispatch function | OCP | [→](principles/open-closed.md) |

### Substitutability

| You are seeing… | Principle | Doc |
|---|---|---|
| An override throws `UnsupportedOperationException` / `NotImplementedError` | LSP + ISP ⚠ | [→](principles/liskov-substitution.md) |
| Callers special-case a subtype they were promised not to care about | LSP | [→](principles/liskov-substitution.md) |
| An override tightens validation the base accepted, or silently no-ops | LSP | [→](principles/liskov-substitution.md) |
| A subtype needs an init step the base did not — "call `configure()` first" | LSP | [→](principles/liskov-substitution.md) |
| The base type's tests fail, or are skipped, against the subtype | LSP | [→](principles/liskov-substitution.md) |
| Subtype docs contain the words "unlike the base class" | LSP | [→](principles/liskov-substitution.md) |

### What callers are forced to know

| You are seeing… | Principle | Doc |
|---|---|---|
| An implementation with `pass` / `return null` / `{}` method bodies | ISP | [→](principles/interface-segregation.md) |
| A test double must stub eight methods to exercise one | ISP | [→](principles/interface-segregation.md) |
| Adding a method to an interface forces edits in five implementors that do not care | ISP | [→](principles/interface-segregation.md) |
| A caller annotates a wide type where it calls exactly one method | ISP | [→](principles/interface-segregation.md) |
| An interface named `IUserService` / `IDataManager` with sixteen methods | ISP | [→](principles/interface-segregation.md) |

### Which way the dependencies point

| You are seeing… | Principle | Doc |
|---|---|---|
| Business logic calling `new PostgresClient()`, `requests.get()`, `open()`, `datetime.now()` inline | DIP | [→](principles/dependency-inversion.md) |
| Tests need `monkeypatch` / `mock.patch` to isolate anything | DIP | [→](principles/dependency-inversion.md) |
| Unit tests require a live database, a network, or the wall clock | DIP | [→](principles/dependency-inversion.md) |
| A domain module importing `psycopg`, `boto3`, `redis`, `smtplib` | DIP | [→](principles/dependency-inversion.md) |
| The interface exists but lives in the low-level package, named after the implementation | DIP | [→](principles/dependency-inversion.md) |
| Swapping a vendor means edits throughout the application, not just the adapter | DIP | [→](principles/dependency-inversion.md) |

⚠ `UnsupportedOperationException` in an override is both an LSP and an ISP violation. **The ISP fix —
split the interface — is almost always the correct one**; see
[misreadings](references/misreadings.md).

## Catalog

| Principle | In one line | What it buys | What it costs | Doc |
|---|---|---|---|---|
| **S**ingle Responsibility | A module answers to one actor | Changes stay local; no cross-team collisions | More files, more names, wiring | [→](principles/single-responsibility.md) |
| **O**pen/Closed | Extend along a chosen axis without editing | Variant N+1 is additive | An extension point you commit to forever | [→](principles/open-closed.md) |
| **L**iskov Substitution | A subtype honours the base's behavioural contract | Callers need not know which implementation they hold | The base contract becomes unwalkable-back | [→](principles/liskov-substitution.md) |
| **I**nterface Segregation | No client depends on surface it does not call | Cheap test doubles; edits do not ripple | A name per role; harder navigation | [→](principles/interface-segregation.md) |
| **D**ependency Inversion | Volatile detail depends upward on an abstraction the policy owns | Testable without I/O; vendors are swappable | Indirection at every call; wiring moves outward | [→](principles/dependency-inversion.md) |

Origin: Robert C. Martin, *Design Principles and Design Patterns* (2000); the acronym is Michael
Feathers'. LSP predates both — Barbara Liskov, 1987. OCP predates them all — Bertrand Meyer, 1988,
in a form that differs materially from the one in use today.

## Where the five pull against each other

They are not a consistent system. Applying all of them at maximum strength produces worse code than
applying three with judgment.

| Tension | Which wins |
|---|---|
| **OCP vs. YAGNI** — extension points before the second variant | YAGNI, at the first implementation. OCP at the third |
| **SRP vs. cohesion** — split until classes are anemic data holders plus procedural services | Cohesion. Splitting data from the behavior that owns it recreates the coupling SRP removes |
| **ISP vs. cohesion** — segregate until every interface has one method | Cohesion. `Collection` keeps `size()` and `isEmpty()` together deliberately |
| **DIP vs. legibility** — a port with one implementation | Legibility, *unless* the collaborator is I/O, time, or randomness — then the test fake is the second implementation |
| **DRY vs. SRP** — a shared helper serving two actors, growing a flag per caller | SRP. Duplication is cheaper than the wrong abstraction |
| **OCP over types vs. OCP over operations** | Neither — this is the expression problem. Pick the axis that actually changes |

## Beyond the five

- [references/misreadings.md](references/misreadings.md) — the canonical misreading of each
  principle, the confusable pairs (SRP vs. ISP, DIP vs. OCP, LSP vs. OCP, DIP vs. DI vs. IoC), and
  the contested view: Dan North's CUPID and Copeland's *SOLID is not solid*, with what survives the
  criticism.
- [references/patterns-map.md](references/patterns-map.md) — each principle mapped to the design
  patterns that implement it and the ones that fight it, plus the reverse lookup. Pattern names are
  plain text; load the `design-patterns` skill for the detail docs.
- [references/companion-principles.md](references/companion-principles.md) — DRY, KISS, YAGNI, Law
  of Demeter, Composition over Inheritance, Tell-Don't-Ask: statement, the usual over-application,
  and how each interacts with SOLID.

## Language note

Every principle doc pairs modern Java (17+) with Python, violation then fix. The delta is often the
lesson. Java expresses these with `sealed` hierarchies, `record`s, and `@FunctionalInterface`;
Python collapses most of them into `typing.Protocol`, module-level functions, dicts of callables,
and default arguments. Two Python-specific consequences worth carrying:

- **ISP and DIP are nearly free.** A `Protocol` defined in the consumer's module, satisfied
  structurally by an implementation that never imports it, is both principles in three lines.
- **LSP matters more, not less.** Nothing checks a duck-typed substitution until it fails at
  runtime, and `Protocol` verifies shape but never behaviour. Run one parametrised test suite
  against every implementation.
