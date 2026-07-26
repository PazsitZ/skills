# Single Responsibility Principle

**Letter** S · **Coined** Robert C. Martin, 2000 · **Violation frequency** Very common

## Intent
A module should have one, and only one, reason to change.

## What it actually says
The 2000 formulation — "a class should have only one reason to change" — is the most quoted and
least useful sentence in SOLID, because "reason" is undefined. Martin spent two decades narrowing
it, and the *Clean Architecture* wording is the one to use:

> A module should be responsible to one, and only one, **actor.**

An actor is a group of people who would ask for the same change: the billing team, the compliance
officer, the DBA, the front-end. Not a technical concern — a *person who files the ticket*. The
question is therefore not "does this class do more than one thing?" but **"who would ask me to
change this file, and are they the same group of people?"**

Martin's companion phrasing covers the inverse failure: *gather together the things that change
for the same reasons; separate those things that change for different reasons.* SRP fails in two
directions, and over-splitting is as much a violation as under-splitting.

**What it is not.** SRP is not "a class should do one thing", not "a class should be short", and not
"a method per concern". A 400-line parser serving exactly one actor is compliant. A 40-line class
holding one method for the tax team and one for the reporting team is not.

## Symptoms of violation
- The class is edited by two teams for unrelated reasons, and their commits keep colliding
- One conceptual change requires edits across six files — the responsibility got smeared rather
  than split (Fowler's *shotgun surgery*; the mirror image of the god class)
- The name contains `And`, `Manager`, `Processor`, `Util`, or `Helper` — a name that could not be
  made specific because the contents are not one thing
- Business rules and I/O sit in the same method: a tax calculation that also opens a DB connection
  and formats currency for a PDF
- A test for one behavior has to construct four collaborators it never asserts against
- Two methods on the class share no fields — the class is two classes sharing a filename

## Do NOT over-apply when
- The split would produce classes with no state and one method each, mutually dependent. That is
  not separation, it is a call graph spread across files
- Everything in the module changes for the same reason today, however long the file is. Length is
  not the metric; **divergent change** is
- The second "responsibility" is a guess about the future. Split when the second actor shows up,
  not in anticipation of one
- You are about to split cohesive data from the behavior that operates on it. That yields an anemic
  data holder plus a procedural service, which is the coupling SRP exists to remove, relocated
- The result would be a class whose only job is to hold a reference to another class

## Cost
More files, more names, more indirection. Reading one behavior end-to-end now means opening three
files instead of one, and each seam is a place where the abstraction can be wrong. Aggressive SRP
also makes construction expensive — five small collaborators must be wired somewhere, which is how
teams end up needing a DI container they did not otherwise want. The judgment call is always the
same: is the change pressure real, or hypothetical?

## Java (17+)
```java
// ✗ violates — three actors share one file
final class Invoice {
    private final List<LineItem> items;

    // asked for by the finance team
    BigDecimal total() {
        return items.stream().map(LineItem::amount)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    // asked for by the DBA — schema changes land here
    void save(Connection conn) throws SQLException {
        var ps = conn.prepareStatement("INSERT INTO invoice (total) VALUES (?)");
        ps.setBigDecimal(1, total());
        ps.executeUpdate();
    }

    // asked for by marketing — layout changes land here too
    String toHtml() {
        return "<table>" + items.stream().map(this::row).collect(joining()) + "</table>";
    }
}
```

```java
// ✓ complies — one actor each
record Invoice(List<LineItem> items) {
    BigDecimal total() {                                  // finance
        return items.stream().map(LineItem::amount)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

final class InvoiceRepository {                           // DBA
    private final DataSource dataSource;
    InvoiceRepository(DataSource dataSource) { this.dataSource = dataSource; }
    void save(Invoice invoice) { /* ... */ }
}

final class InvoiceHtmlView {                             // marketing
    String render(Invoice invoice) { /* ... */ }
}
```

**Modern Java note** — `record Invoice` keeps the data and the *rule that operates on that data*
(`total()`) together, which is the "gather what changes together" half of SRP. The split is between
the rule and its two representations, not between the data and its behavior. Resist the reflex to
strip `total()` out into an `InvoiceCalculator`: that would be the anemic-model failure, and the
finance team is the only actor for both the fields and the sum.

## Python
```python
# ✗ violates — the report team and the ops team both edit this class
class UserReport:
    def __init__(self, users: list[User]) -> None:
        self._users = users

    def active_count(self) -> int:                    # report team
        return sum(1 for u in self._users if u.is_active)

    def to_csv(self) -> str:                          # report team
        return "\n".join(f"{u.id},{u.name}" for u in self._users)

    def email_to_admins(self, smtp_host: str) -> None:   # ops team
        with smtplib.SMTP(smtp_host) as smtp:
            smtp.send_message(self._build_message())
```

```python
# ✓ complies
@dataclass(frozen=True)
class UserReport:
    users: list[User]

    @property
    def active_count(self) -> int:
        return sum(1 for u in self.users if u.is_active)


def render_csv(report: UserReport) -> str:            # a function, not a CsvRenderer class
    return "\n".join(f"{u.id},{u.name}" for u in report.users)


class AdminNotifier:                                  # holds a collaborator, so it stays a class
    def __init__(self, smtp: SMTPClient) -> None:
        self._smtp = smtp

    def send(self, body: str) -> None:
        self._smtp.send_message(body)
```

**Pythonic note** — the extracted responsibility is usually a **module-level function**, not a class.
`render_csv(report)` is a complete separation: different file, different actor, independently
testable, zero construction ceremony. Reach for a class only when the responsibility carries state
or a collaborator, as `AdminNotifier` does. A `class CsvRenderer` with one method and no fields is a
function that has been made harder to call.

The natural unit of SRP in Python is the **module**, not the class. `pricing.py`, `persistence.py`,
`views.py` — one actor per module is the split that survives contact with a real codebase, and it
costs nothing at the call site because imports are free.

> ⚠ **Contested** — "one reason to change" is unfalsifiable on its own: any class can be described
> as having one responsibility at a sufficiently vague altitude, or five at a sufficiently fine one.
> Critics reasonably call it a rationalisation device rather than a rule. The actor framing is what
> makes it testable — *name the two teams* — and if you cannot name them, you do not have a
> violation, you have an aesthetic preference.

## Confusable with
[Interface Segregation](interface-segregation.md) · [Open/Closed](open-closed.md) — see
[misreadings](../references/misreadings.md)

## Enforced by
Facade · Repository · Command · Pipeline · Strategy — plus the two non-pattern moves that do most
of the work: extract function, and extract module. See
[patterns-map](../references/patterns-map.md).
