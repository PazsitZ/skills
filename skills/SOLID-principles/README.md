# SOLID Principles Skill

Five principle docs built for **diagnosis**, not for reading cover-to-cover. It exists so an agent
(or a person) can go from "something about this class is wrong" to one named principle, one
falsifiable test, and an explicit answer to "is this actually worth fixing?".

`SKILL.md` is the entry point and is written for the agent — start there for the gate, the symptom
index, or the catalog. This file is oriented at a human landing in the directory: what this is, how
it's organized, and how to extend it.

Built on the conventions of the sibling `design-patterns` skill, and intended to sit beside it.

## Layout

```
SOLID-principles/
├── SKILL.md                        entry point — gate, symptom index, catalog, tension table
├── principles/
│   ├── single-responsibility.md    one actor, not "one thing"
│   ├── open-closed.md              Meyer's form vs. the polymorphic form
│   ├── liskov-substitution.md      the four contract rules + the black-box-test reframing
│   ├── interface-segregation.md    role interfaces vs. header interfaces
│   └── dependency-inversion.md     DIP ≠ DI ≠ IoC
└── references/
    ├── misreadings.md              canonical misreading per principle; confusable pairs; CUPID
    ├── patterns-map.md             principle ↔ design pattern, both directions
    └── companion-principles.md     DRY, KISS, YAGNI, LoD, Composition>Inheritance, Tell-Don't-Ask
```

Everything links relative to the tree, so it can move as a unit (into `.claude/skills/`) without a
single link edit. Nothing links out of the tree — see *Why no links to design-patterns* below.

## Design principles

- **Symptom-first, not letter-first.** Nobody arrives knowing they have an ISP problem; they arrive
  with a mock that needs eight stubs. The primary way in is the symptom index in `SKILL.md`, keyed on
  what is observable in a diff. The S-O-L-I-D ordering is a mnemonic, not a retrieval structure.
- **The precise formulation is the product.** Every doc has a `What it actually says` section whose
  job is to displace the slogan: SRP is about *actors*, not method counts; OCP has two incompatible
  definitions; LSP has four contract rules the compiler cannot check; DIP is not dependency
  injection. The slogans are what make SOLID arguable in review, and they are the part the criticism
  lands on.
- **Every doc must answer "should I not do this?"** `Do NOT over-apply when` is mandatory and is
  frequently the right answer. A library that only argues *for* the principles is a machine for
  producing over-abstracted code.
- **Violation then fix, in both languages.** Each principle shows `✗ violates` and `✓ complies` in
  modern Java and in Python. A principle is only legible as a before/after, which is why this
  deviates from design-patterns' single-sample-per-language convention.
- **The language delta is a lesson in itself.** Java expresses these with `sealed`, `record`, and
  `@FunctionalInterface`; Python collapses most of them into `typing.Protocol`, module functions,
  dicts of callables, and default arguments. Where a principle is nearly free in one language and
  expensive in the other, the docs say so.
- **Opinionated, with dissent flagged.** Where the recommendation is genuinely contested (3 of the 5
  — SRP, OCP, ISP), a `⚠ Contested` note says so rather than pretending consensus. Dan North's CUPID
  critique gets a fair hearing in `references/misreadings.md`, followed by what survives it.

## Per-principle doc template

Every file under `principles/` follows the same nine sections, in the same order:

`Intent` → `What it actually says` → `Symptoms of violation` → `Do NOT over-apply when` → `Cost` →
`Java (17+)` → `Python` → `Confusable with` → `Enforced by`

- Line 1 is `# <Principle name>`; line 3 is the metadata line
  (`**Letter** S · **Coined** … · **Violation frequency** …`).
- `Java (17+)` comes before `Python`, and each contains **two fences** — `✗ violates`, then
  `✓ complies` — closing with a bolded callout: a *Modern Java note* or a *Pythonic note*.
- An optional `> ⚠ **Contested** —` blockquote sits at the end of the Python section, before
  `## Confusable with`.
- `Enforced by` names patterns as plain text and points at `../references/patterns-map.md`.

## Adding a principle

1. Write `principles/<name>.md` following the nine-section template above.
2. Add its observable symptoms to the relevant sub-table of §Symptom index in `SKILL.md` — every
   bullet in the doc's `Symptoms of violation` should have a row.
3. Add one row to §Catalog in `SKILL.md`.
4. If it is confusable with an existing principle, add a row and a deciding question to
   `references/misreadings.md`.
5. Add its patterns to both tables in `references/patterns-map.md`.
6. Re-run the checks below.

## Verifying the library

```bash
cd SOLID-principles

# every principle doc has both languages and all nine template headings
for f in principles/*.md; do
  grep -q '```java'   "$f" || echo "$f: no java sample"
  grep -q '```python' "$f" || echo "$f: no python sample"
  for h in '## Intent' '## What it actually says' '## Symptoms of violation' \
           '## Do NOT over-apply when' '## Cost' '## Java' '## Python' \
           '## Confusable with' '## Enforced by'; do
    grep -q "^$h" "$f" || echo "$f missing: $h"
  done
done

# violation/fix pairs present in both languages
for f in principles/*.md; do
  grep -q '✗ violates' "$f" || echo "$f: no violating sample"
  grep -q '✓ complies' "$f" || echo "$f: no complying sample"
done

# no cross-tree links to the design-patterns skill
grep -rn 'design-patterns/' principles/ references/ SKILL.md \
  && echo "FAIL: cross-tree link"

```

## Sourcing

Robert C. Martin, *Design Principles and Design Patterns* (2000) — the origin paper — and *Clean
Architecture* (2017) for the actor-based SRP refinement; Michael Feathers for the acronym; Bertrand
Meyer, *Object-Oriented Software Construction* (1988) for the original OCP; Barbara Liskov, *Data
Abstraction and Hierarchy* (1987) and Liskov & Wing (1994) for behavioural subtyping; Martin Fowler
on role interfaces and on *Inversion of Control Containers and the Dependency Injection Pattern*;
Mark Seemann for header interfaces; Hillel Wayne, *A better explanation of the Liskov Substitution
Principle*, for the black-box-test reframing; Dan North, *CUPID: for joyful coding* (2022) and David
Bryant Copeland, *SOLID is not solid*, for the contested view; PEP 544 for Python `Protocol`
semantics.

All code samples are original, written for this library.
