# Composite

**Category** structural · **Frequency** Common

## Intent
Let clients treat a single object and a tree of objects through the same interface.

## Reach for this when
- The domain is genuinely a part–whole tree: files and folders, org charts, UI widgets,
  nested query filters, expression trees
- Client code keeps asking "is this one item or a group?" before deciding what to do
- An operation should apply to a whole subtree as easily as to a leaf — total size, render,
  validate, evaluate
- Nesting depth is arbitrary and set by data, not by code

## Do NOT reach for this when
- The data is flat. A list is not a composite
- Depth is fixed and shallow. Two levels that will stay two levels do not need recursion
- Leaves and containers have genuinely different capabilities, and forcing a shared
  interface means leaves get `addChild()` methods that throw. That trade is the pattern's
  known weakness — take it only if uniform treatment is worth more than the honest interface
- You are wrapping to *add behavior* to one object, not to model containment — that is
  [Decorator](decorator.md), which has one child, not many

## Cost
The shared interface is either too wide (leaves must reject child operations at runtime) or
too narrow (clients must downcast to manage children). There is no third option — GoF calls
this out explicitly. Recursion over user-supplied data brings unbounded depth: cycles hang,
deep trees blow the stack.

## Java (17+)
```java
sealed interface Node permits File, Folder {
    long size();
}

record File(String name, long size) implements Node {}

record Folder(String name, List<Node> children) implements Node {
    public long size() {
        return children.stream().mapToLong(Node::size).sum();   // recurse uniformly
    }
}

Node tree = new Folder("src", List.of(
    new File("main.java", 1200),
    new Folder("util", List.of(new File("io.java", 800)))));

tree.size();   // 2000 — caller never asks "leaf or branch?"
```

**Classic form** — an abstract `Component` class carrying `add()` / `remove()` / `getChild()`
so clients can manage children uniformly. Use it when clients must *modify* the tree through
the common interface. The `sealed` version above keeps the interface honest (only `Folder`
has children) at the cost of clients needing a `switch` to add nodes — prefer it when the
tree is built once and then read.

## Python
```python
from typing import Protocol

class Node(Protocol):
    def size(self) -> int: ...

@dataclass(frozen=True)
class File:
    name: str
    size_bytes: int
    def size(self) -> int:
        return self.size_bytes

@dataclass(frozen=True)
class Folder:
    name: str
    children: tuple[Node, ...]
    def size(self) -> int:
        return sum(child.size() for child in self.children)     # recurse uniformly
```

**Pythonic alternative** — the pattern stands; duck typing just removes the base class.
Any object with `size()` participates.

Two Python-specific cautions. First, `sys.setrecursionlimit` defaults to 1000 — recursion
over user-supplied trees should be iterative (an explicit stack) if depth is untrusted.
Second, implement `__iter__` on the container so the tree works with ordinary `for` loops
and comprehensions; that is [Iterator](../behavioral/iterator.md) composed with this pattern
and it is what makes a composite feel native in Python.

## Confusable with
[Decorator](decorator.md) · [Chain of Responsibility](../behavioral/chain-of-responsibility.md) · [Interpreter](../behavioral/interpreter.md) — see [disambiguation](../../references/disambiguation.md)

## Composes with
[Iterator](../behavioral/iterator.md) · [Visitor](../behavioral/visitor.md) · [Decorator](decorator.md) · [Flyweight](flyweight.md) · [Chain of Responsibility](../behavioral/chain-of-responsibility.md) · [Builder](../creational/builder.md)

Iterator traverses a composite; Visitor applies an operation across one; Flyweight lets
identical leaves be shared; a node's parent can serve as its Chain of Responsibility
successor.

