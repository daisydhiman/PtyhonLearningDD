## What It Actually IS

There is no such thing as returning multiple values in Python. When you write `return a, b, c`, the comma builds a **tuple**. One object is returned. Unpacking on the receiving end splits that tuple into names. The "multiple return values" feature is entirely tuple + unpacking sugar.

```python
def foo():
    return 1, 2, 3

result = foo()
type(result)   # <class 'tuple'>
result         # (1, 2, 3)

a, b, c = foo()   # unpacking
```

---

## Tuple Construction -- Comma is the Operator, Not Parentheses

```python
def foo(): return 1, 2, 3      # tuple -- (1, 2, 3)
def bar(): return (1, 2, 3)    # same -- parens just for grouping
def baz(): return (1,)         # single-element tuple
def qux(): return 1,           # also single-element tuple -- trailing comma
def bad(): return (1)          # NOT a tuple -- just int 1
```

The comma makes the tuple. Parentheses do nothing on their own.

---

## Basic Unpacking

```python
a, b, c = (1, 2, 3)

# works on any iterable -- not just tuples
a, b, c = [1, 2, 3]          # list
a, b, c = range(3)            # range
a, b, c = "abc"               # string -- a='a' b='b' c='c'
a, b    = {"x": 1, "y": 2}   # dict -- gives KEYS only, not values
```

Count must match exactly or you get `ValueError`:

```python
a, b    = (1, 2, 3)   # ValueError: too many values to unpack
a, b, c = (1, 2)      # ValueError: not enough values to unpack
```

---

## Star Unpacking -- Collect the Rest

```python
first, *rest        = (1, 2, 3, 4, 5)   # first=1,  rest=[2,3,4,5]
*init, last         = (1, 2, 3, 4, 5)   # init=[1,2,3,4],  last=5
first, *mid, last   = (1, 2, 3, 4, 5)   # first=1, mid=[2,3,4], last=5
```

**Star always gives a list -- never a tuple:**

```python
first, *rest = (1, 2, 3)
type(rest)   # <class 'list'> -- always, regardless of source type
```

**Star collects zero items -- empty list, not an error:**

```python
a, *b, c = (1, 2)   # a=1, b=[], c=2   -- b is [] not None, not error
```

**Only one star per unpacking:**

```python
a, *b, *c = (1, 2, 3)   # SyntaxError -- two starred expressions
```

---

## Nested Unpacking

```python
(a, b), (c, d) = (1, 2), (3, 4)
# a=1 b=2 c=3 d=4

(a, b), c = (1, 2), 3
# a=1 b=2 c=3

# Star works in nested too
(a, *b), c = (1, 2, 3, 4), 5
# a=1 b=[2,3,4] c=5

# In for loops
data = [(1, (2, 3)), (4, (5, 6))]
for x, (y, z) in data:
    print(x, y, z)    # 1 2 3 then 4 5 6
```

Structure must match or `ValueError`:

```python
(a, b), c = (1, 2, 3)   # ValueError: too many values -- (1,2,3) can't unpack as ((a,b), c)
```

---

## Gotchas

**1. Positional dependency -- silent swap bug:**

```python
def get_range():
    return lo, hi      # caller must know this order

hi, lo = get_range()   # swapped silently, no error, logic bug
```

No protection. If you swap the names on the left, Python swaps the values quietly.

---

**2. Aliasing trap -- same mutable returned twice:**

```python
def foo():
    lst = [1, 2, 3]
    return lst, lst    # two references to same object

a, b = foo()
a is b         # True
a.append(99)
b              # [1, 2, 3, 99] -- surprise
```

Unpacking does not copy. It just binds names to the objects inside the tuple. If the tuple contains the same object twice, you get aliasing.

---

**3. Unpacking None -- TypeError not ValueError:**

```python
def foo():
    if condition:
        return 1, 2
    # forgot else -- returns None implicitly

a, b = foo()   # TypeError: cannot unpack non-iterable NoneType object
```

Not a `ValueError` like wrong-count mismatches. Crashes differently. Happens when a return branch is missing.

---

**4. Dict unpacking gives keys not values:**

```python
a, b = {"x": 1, "y": 2}
# a = 'x'
# b = 'y'    -- keys only!

# For values:
a, b = {"x": 1, "y": 2}.values()

# For pairs:
(k1, v1), (k2, v2) = {"x": 1, "y": 2}.items()
```

---

**5. Set unpacking -- order not guaranteed:**

```python
a, b, c = {3, 1, 2}   # could be any order -- sets have no defined order
```

Never unpack a set when order matters.

---

**6. Generator consumed on unpack:**

```python
gen = (x * 2 for x in range(3))
a, b, c = gen      # consumes the generator

a, b, c = gen      # ValueError: not enough values -- generator exhausted
```

Generators are one-shot. Once consumed by unpacking, they are gone.

---

**7. Multiple throwaway `_` -- last one wins:**

```python
a, _, b, _, c = (1, 2, 3, 4, 5)
# _ ends up as 4 -- reassigned each time
# a=1, b=3, c=5, _=4
```

`_` is a real variable. It just gets overwritten each assignment. In interactive Python, `_` also holds the last expression result, so `_` at module level is especially polluted.

---

**8. Chained unpacking -- confusing behavior:**

```python
a = b = 1, 2      # BOTH a and b get the tuple (1,2) -- NOT a=1, b=2
print(a)          # (1, 2)
print(b)          # (1, 2)

a, b = c, d = 1, 2   # a=1, b=2 AND c=1, d=2 -- unpacking both
```

`a = b = 1, 2` looks like a swap or double assignment but it is just multiple-target assignment of the same tuple.

---

**9. Single-element tuple unpack:**

```python
def foo():
    return 42,      # returns (42,)

a, = foo()     # correct -- note the trailing comma on the left
a = foo()      # a = (42,) -- the tuple itself, NOT 42
```

Unpacking a single-element tuple requires the trailing comma on the left side. Easy to forget.

---

**10. Augmented unpacking does not exist:**

```python
a, b += 1, 2   # SyntaxError -- no such thing
```

---

## Edge Cases

**String is iterable -- unpacks character by character:**

```python
a, b, c = "xyz"   # a='x' b='y' c='z'
a, b = "hi"       # a='h' b='i'
a, b = "hello"    # ValueError: too many values
```

**Swap idiom -- no temp variable:**

```python
a, b = b, a
```

Right side `b, a` builds a tuple first, then left side unpacks it. No temp variable needed. Works because the right side is fully evaluated before any assignment happens.

```python
# Proof it evaluates right side first:
a, b = 1, 2
a, b = b, a + b    # b=1 (old b), a+b=3 (old a+old b) -> a=1, b=3... wait

a, b = 1, 2
a, b = b, a + b
# right side evaluated: (b=2, a+b=3)  using OLD values
# then: a=2, b=3
```

**Unpacking with `enumerate`, `zip`, `divmod`:**

```python
for i, val in enumerate([10, 20, 30]):       # common pattern
    pass

for a, b in zip([1, 2], [3, 4]):             # parallel iteration
    pass

q, r = divmod(17, 5)                         # q=3, r=2
k, v = {"only_key": 99}.popitem()

first, *rest = open("file.txt").readlines()  # header and body
```

**Unpacking in function call -- different syntax, same idea:**

```python
def foo(a, b, c): pass

args = (1, 2, 3)
foo(*args)             # unpacks tuple into positional args

pairs = [(1, 2), (3, 4)]
[foo(*pair) for pair in pairs]   # unpack each pair as args
```

---

## Named Tuple -- The Fix for Positional Dependency

Plain tuple return is fragile because callers must know the order. Named tuple gives both positional unpacking AND named attribute access.

```python
from typing import NamedTuple

class Stats(NamedTuple):
    mean: float
    std: float
    min: float
    max: float

def compute(data):
    n = len(data)
    mean = sum(data) / n
    return Stats(
        mean=mean,
        std=(sum((x-mean)**2 for x in data)/n)**0.5,
        min=min(data),
        max=max(data)
    )

s = compute([1, 2, 3, 4, 5])

s.mean          # named access -- unambiguous
s.min           # no positional guessing
mean, std, mn, mx = s    # still unpackable like a tuple
s[0]            # index access also works
isinstance(s, tuple)     # True -- it IS a tuple underneath
```

Dataclass is NOT unpackable by default:

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

x, y = Point(1, 2)   # TypeError -- no __iter__
```

Use `NamedTuple` when you need both named access and unpacking. Use `dataclass` when you need mutability or methods but don't need tuple unpacking.

---

## Summary Table

```
CONSTRUCTION
  return a, b      ->  tuple (a, b)
  return (a, b)    ->  same
  return a,        ->  tuple (a,)   single-element
  return (a)       ->  just a       NOT a tuple

UNPACKING
  x, y     = t    ->  exact count required
  x, *y    = t    ->  y gets list of rest, can be empty
  *x, y    = t    ->  x gets list of init
  x,*y,z   = t    ->  need at least 2 elements

STAR RULES
  always gives list not tuple
  only one star per assignment
  empty collection is [] not error
  can appear in nested: (a, *b), c = ...

ERRORS
  wrong count      ->  ValueError
  unpack None      ->  TypeError
  unpack int/float ->  TypeError
  two stars        ->  SyntaxError
  a, b += ...      ->  SyntaxError
```