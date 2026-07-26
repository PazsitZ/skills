# Skills

A collection of Claude Code skills for object-oriented design work: pattern selection and
principle-based diagnosis. Each skill is self-contained under `skills/` and can be dropped into
`.claude/skills/` as a unit.

## What's here

| Skill | Use it to |
|---|---|
| [design-patterns](skills/design-patterns/README.md) | Go from "this code smells like X" to a named GoF (or architectural) pattern, with a symptom index and 34 detail docs. |
| [SOLID-principles](skills/SOLID-principles/README.md) | Go from "something about this class is wrong" to a named SOLID principle, a falsifiable test, and whether it's worth fixing. |

Both are entered through their `SKILL.md` (the agent-facing index — gate, symptom lookup,
catalog). Each skill's own `README.md` is oriented at a human landing in that directory: what it
is, how it's organized, how to extend it. Start here only for the repo-level view; for anything
about a specific skill, its own README is authoritative.

## Shared design principles

These two skills are built as a pair and follow the same conventions:

- **Symptom-first retrieval, not category-first browsing.** Both are meant to be searched from an
  observed code smell, not read cover-to-cover. Category (GoF creational/structural/behavioral,
  or the S-O-L-I-D letters) is kept only as secondary grouping.
- **A gate before a recommendation.** Both `SKILL.md` files open with a STOP section — patterns
  and principles are heuristics with a cost, and the default answer to "does this apply" is often
  "no."
- **Read the doc, don't recall the answer.** Every entry in a symptom index links to one detail
  doc that must actually be read before anything is proposed. The judgment calls (when *not* to
  use something, the language-idiom collapse) live in prose that's too easy to skip from memory.
- **Java (17+) paired with Python, every time.** Java shows the canonical OOP shape; Python shows
  what it collapses to. The delta between the two languages is usually the more useful thing to
  learn than the pattern or principle itself.
- **Opinionated, with dissent flagged.** Both recommend a default instead of presenting every
  option neutrally, and both mark the genuinely contested calls with `⚠ Contested` rather than
  pretending consensus.
