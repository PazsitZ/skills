# Design Patterns Skill

A 34-pattern catalog built for **retrieval**, not for reading cover-to-cover. It exists so an
agent (or a person) can go from "this code smells like X" to one short, concrete answer,
without loading 2,000 lines of GoF prose to get there.

`SKILL.md` is the entry point and is written for the agent — start there if you want the
symptom index or the pattern catalog. This file is oriented at a human landing in the
directory: what this is, how it's organized, and how to extend it.

## Layout

```
design-patterns/
├── SKILL.md                    entry point — gate, symptom index, catalog tables
├── references/
│   └── disambiguation.md       ~24 confusable pairs, condensed to one deciding question each
└── patterns/
    ├── creational/     (7)     simple-factory, factory-method, abstract-factory,
    │                           builder, prototype, singleton, object-pool
    ├── structural/     (8)     adapter, bridge, composite, decorator, facade,
    │                           flyweight, proxy, private-class-data
    ├── behavioral/    (12)     chain-of-responsibility, command, interpreter, iterator,
    │                           mediator, memento, null-object, observer, state,
    │                           strategy, template-method, visitor
    └── architectural/  (7)     repository, dependency-injection, registry,
                               circuit-breaker, retry-backoff, pipeline, cache-aside

```

Everything links relative to the tree, so it can move as a unit (e.g. into `.claude/skills/`)
without a single link edit.

## Design principles

- **Symptom-first, not category-first.** The GoF creational/structural/behavioral split is
  how the pattern book is organized, not how a problem is searched. The primary way in is the
  symptom index in `SKILL.md` — "long `if/elif` on a type field" → candidates — with category
  kept only as secondary grouping.
- **Read the doc, don't recall the pattern.** Every entry in the symptom index and catalog
  links to a detail doc that must actually be read before the pattern is proposed. The
  *Do NOT reach for this when* section and the language-idiom collapse are where the real
  judgment calls live, and they're too easy to skip from memory.
- **The language delta is the lesson.** Every pattern doc pairs modern Java (17+/21) with
  Python. Java shows the canonical OOP shape; Python shows what it collapses to (a dict, a
  generator, an `enum`, a `dataclass`) — the difference between the two is usually the more
  useful thing to know than the pattern itself.
- **Opinionated, with dissent flagged.** Docs recommend a default rather than presenting every
  option neutrally. Where the recommendation is genuinely contested (7 of the 34 — builder,
  singleton, template-method, visitor, null-object, repository, dependency-injection), a
  `⚠ Contested` note says so explicitly rather than pretending consensus.

## Per-pattern doc template

Every file under `patterns/` follows the same eight sections, in the same order, so they can
be skimmed reliably:

`Intent` → `Reach for this when` → `Do NOT reach for this when` → `Cost` → `Java (17+)` →
`Python` → `Confusable with` → `Composes with`

`Java` and `Python` each end with a short note — a *Classic form* callout (when the textbook
shape still applies) or a *Pythonic alternative* / idiom collapse.

## Adding a pattern

1. Write `patterns/<category>/<name>.md` following the template above.
2. Add one row to the relevant table in **both** `SKILL.md` sections: the symptom index
   (§Symptom index) and the catalog (§Catalog).
3. If it's easily confused with an existing pattern, add a row to
   `references/disambiguation.md` with a one-line deciding question.
4. Re-run the link check below.

## Verifying the catalog

```bash
cd design-patterns

# every pattern doc has both language samples and all 8 template headings
for f in patterns/*/*.md; do
  grep -q '```java'   "$f" || echo "$f: no java sample"
  grep -q '```python' "$f" || echo "$f: no python sample"
  for h in '## Intent' '## Reach for this when' '## Do NOT reach for this when' \
           '## Cost' '## Java' '## Python' '## Confusable with' '## Composes with'; do
    grep -q "^$h" "$f" || echo "$f missing: $h"
  done
done

```

## Sourcing

The 27 classic (GoF + Simple Factory) patterns are paraphrased from various sources 
condensed and rewritten, not reproduced. The 7 architectural patterns are
authored from standard descriptions: Nygard's *Release It!* (Circuit Breaker), Fowler's
*Patterns of Enterprise Application Architecture* and Evans' *Domain-Driven Design*
(Repository, Registry), Fowler's *Inversion of Control Containers and the Dependency
Injection pattern* (Dependency Injection), Buschmann et al.'s *Pattern-Oriented Software
Architecture* (Pipeline, as Pipes and Filters), the AWS Architecture Blog's backoff/jitter
guidance (Retry with Backoff), and the Azure Architecture Center (Cache-Aside).

All code samples are original, written for this catalog.
