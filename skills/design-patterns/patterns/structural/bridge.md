# Bridge

**Category** structural · **Frequency** Situational

## Intent
Split an abstraction from its implementation so the two hierarchies can vary independently.

## Reach for this when
- Subclasses are multiplying as a **product** of two axes: N page types × M themes,
  N shapes × M renderers, N reports × M output formats
- You are about to write `AboutPageDarkTheme`, `AboutPageLightTheme`, `CareersPageDarkTheme`…
- Both axes will keep growing, and adding one value to either should cost one class, not N
- The implementation must be swappable at runtime, not fixed at compile time

## Do NOT reach for this when
- Only one axis actually varies. Then it is [Strategy](../behavioral/strategy.md) — one
  hierarchy, not two
- The second axis has exactly two values and will never grow. `N × 2` subclasses may
  genuinely be cheaper than the indirection
- The classes already exist and merely need to interoperate — Bridge is designed *up front*;
  retrofitting incompatible classes is [Adapter](adapter.md)
- The "axes" are not independent — if only certain combinations are legal, you want
  [Abstract Factory](../creational/abstract-factory.md) enforcing the pairings instead

## Cost
Two hierarchies to navigate instead of one, and an extra hop on every call. Worth it at
N × M ≥ roughly 6; below that the inheritance explosion you are avoiding is smaller than
the indirection you are adding.

## Java (17+)
```java
interface Theme {                        // implementation hierarchy
    String color();
}

record DarkTheme()  implements Theme { public String color() { return "Dark Black"; } }
record LightTheme() implements Theme { public String color() { return "Off White";  } }

abstract class WebPage {                 // abstraction hierarchy
    protected final Theme theme;         // the bridge
    protected WebPage(Theme theme) { this.theme = theme; }
    abstract String content();
}

final class About extends WebPage {
    About(Theme theme) { super(theme); }
    String content() { return "About page in " + theme.color(); }
}

var about = new About(new DarkTheme());  // any page × any theme
```

**Classic form** — this *is* the classic form. Composition over inheritance is the whole
point of the pattern, so there is no modern collapse; `record` only shortens the
implementation side. Note that `N + M` classes here replace `N × M` in the naive design.

## Python
```python
from typing import Protocol

class Theme(Protocol):
    def color(self) -> str: ...

class DarkTheme:
    def color(self) -> str: return "Dark Black"

class WebPage:
    def __init__(self, theme: Theme) -> None:
        self._theme = theme                  # the bridge

class About(WebPage):
    def content(self) -> str:
        return f"About page in {self._theme.color()}"
```

**Pythonic alternative** — when the implementation side is one method, it is a function, and
the "hierarchy" is a dict of them. The abstraction side stays a class only if it has real
behavior; otherwise both axes collapse into parameters:

```python
THEMES: dict[str, Callable[[], str]] = {"dark": lambda: "Dark Black",
                                        "light": lambda: "Off White"}

def render(page: str, theme: str) -> str:
    return f"{page} page in {THEMES[theme]()}"
```

Keep the two-hierarchy form when both sides carry several methods and real state — that is
precisely when Bridge earns its keep and the functional collapse stops being readable.

## Confusable with
[Strategy](../behavioral/strategy.md) · [Adapter](adapter.md) · [Abstract Factory](../creational/abstract-factory.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Abstract Factory](../creational/abstract-factory.md) · [Builder](../creational/builder.md)

An Abstract Factory is a natural way to create the matched abstraction/implementation pairs
a Bridge needs.

