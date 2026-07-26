# Misreadings

Read this only after the symptom index has given you a candidate and something still does not fit —
usually because the principle you reached for is not the one the code is breaking, or because the
slogan version of it is doing the reasoning for you.

## The canonical misreading, one per principle

| Principle | Misread as | Actually means | Deciding question |
|---|---|---|---|
| **SRP** | "A class should do one thing" / "classes should be small" | A module answers to one **actor** — one group of people who would request a change | Can you name the two teams who would each ask for a change to this file? If not, it is not a violation |
| **OCP** | "Never edit existing code" | Choose *one axis* of expected change and make the module extensible along it | Which specific change do you want to be cheap? If you cannot name it, there is no axis to close against |
| **LSP** | "Subclasses must have the same method signatures" | A subtype must honour the base's **behavioural contract** — preconditions, postconditions, invariants, history | Would the base type's test suite pass unchanged against this subtype? |
| **ISP** | "Interfaces should be small" | No **client** should depend on surface it does not call | Which caller is forced to know about a method it never invokes? |
| **DIP** | "Use a DI container" / "put an interface on everything" | Source dependencies point from detail *up* to an abstraction the **policy owns** | Which package does the interface live in, and whose vocabulary is it written in? |

## The confusable pairs

### SRP vs. ISP

Both are cohesion arguments and they read almost identically, which is why reviews bounce between
them. The difference is which side of the boundary you are standing on. **SRP looks at the module and
asks who edits it.** **ISP looks at the dependency and asks who is forced to know about it.** A class
can satisfy SRP perfectly — one actor, tightly cohesive — and still violate ISP, if the type its
callers depend on is wider than what any one of them uses. The fixes differ too: SRP splits the
implementation, ISP splits the *interface* and can leave the implementation entirely alone.

**Deciding question:** are you complaining about who *changes* this code (SRP), or about who *depends*
on it (ISP)?

### DIP vs. OCP

They usually appear together — an abstraction with swappable implementations satisfies both — but
they are answering different questions. **OCP is about adding behavior without editing.** **DIP is
about which direction the source dependency points.** You can satisfy OCP with a dict of functions
inside a single module and invert nothing. You can satisfy DIP with exactly one implementation
behind a port, having made nothing extensible.

**Deciding question:** is the pain "adding variant N+1 means editing this switch" (OCP), or "I cannot
test this / cannot swap the vendor because policy imports the detail" (DIP)?

### LSP vs. OCP

OCP depends on LSP and is worthless without it. Extending via polymorphism only works if the new
implementation is genuinely substitutable; a subtype that breaks the contract turns every OCP
extension point into a landmine, because callers must now discover which implementation they got.
When an OCP-shaped design keeps producing `instanceof` checks at the call site, the defect is
usually LSP, not OCP.

**Deciding question:** does the caller have to know *which* implementation it received? If yes, the
problem is substitutability, not extensibility.

### ISP vs. LSP

An implementation that throws `UnsupportedOperationException` violates both, and the two diagnoses
suggest opposite fixes. The LSP reading says the subtype is wrong. The ISP reading says the
*interface* is wrong — it bundled capabilities not every implementor has. **The ISP fix is almost
always the correct one:** split the interface so the implementor only claims what it can do, and the
LSP violation disappears with it. Adding a `canDoX()` guard is the wrong fix; it makes the caller
responsible for a problem the type system should have prevented.

### DIP vs. DI vs. IoC

Covered in full in [dependency-inversion.md](../principles/dependency-inversion.md), and worth
repeating because it is the most common vocabulary error in review: DIP is a **principle** about
dependency direction, DI is a **technique** for passing collaborators in, IoC is a **control-flow
property** where the framework calls you. Injecting a concrete class satisfies DI and violates DIP.
A container satisfies none of them by itself.

## Where the principles conflict

They are not a consistent system. Applying all five at maximum strength produces worse code than
applying three of them with judgment.

- **OCP vs. YAGNI.** OCP wants extension points; YAGNI wants none until the second case exists. YAGNI
  should win at the first implementation, every time. OCP earns its keep at the third
- **SRP vs. cohesion.** Split far enough and you get anemic data holders plus procedural services —
  the exact coupling SRP was meant to remove, now spread over more files
- **ISP vs. cohesion.** Segregate far enough and you get single-method interfaces nobody can name or
  navigate. `Collection` keeps `size()` and `isEmpty()` together deliberately
- **DIP vs. legibility.** Every port is a jump for the reader. One implementation behind an interface
  costs the reader on every visit and pays back only when the second arrives — or when the
  collaborator is I/O and the second implementation is the test fake
- **OCP over types vs. OCP over operations.** You can be open to new *types* (polymorphism) or to new
  *operations* over a fixed type set (Visitor), not both. This is the expression problem, and no
  amount of SOLID resolves it — pick the axis that actually changes

## The contested view

Presented because it is a real disagreement among competent people, not to be argued down.

**Dan North, *CUPID: for joyful coding* (2022).** North's objection is not to any single principle
but to the *category*: principles behave like rules — you comply or you do not — whereas code quality
is better described by **properties** you can have more or less of. His replacement is CUPID:
**C**omposable, follows the **U**nix philosophy (does one thing well), **P**redictable, **I**diomatic,
**D**omain-based. He also argues that several SOLID principles are artifacts of their era — expensive
recompiles, shipped binaries, C++/Java inheritance — and read as vague or tautological once you leave
it. Counter-arguments exist and are fair; some critics read his framing as attacking the slogan
versions rather than the principles as their authors defended them.

**David Bryant Copeland, *SOLID is not solid*.** A per-principle critique. The ISP instalment
concludes it is "unhelpful but inoffensive" — true, but restating cohesion without adding a decision
procedure.

**What survives the criticism.** The specific, falsifiable cores. *Name the two actors* (SRP). *Name
the axis of change* (OCP). *The subtype passes the supertype's tests* (LSP). *No implementor stubs a
method, no caller depends on surface it never calls* (ISP). *Volatile detail depends upward on an
abstraction the policy owns* (DIP). Each of those is checkable against a specific diff. The slogan
versions — "one thing", "never modify", "small interfaces", "use interfaces" — are the parts the
criticism lands on, and they are worth abandoning.
