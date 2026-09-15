## What `*args` Is

A parameter that collects all extra positional arguments into a **tuple**. The `*` is the syntax. `args` is just a name -- any valid identifier works.

```python
def foo(*args):
    print(type(args))   # <class 'tuple'>
    print(args)

foo(1, 2, 3)      # (1, 2, 3)
foo("a", "b")     # ('a', 'b')
foo()             # ()  -- empty tuple, not an error
```

---

## Always a Tuple -- Never a List

`*args` is always a tuple. Immutable. You cannot append, remove, or modify it in place.

```python
def foo(*args):
    args.append(1)    # AttributeError: 'tuple' object has no attribute 'append'
    args[0] = 99      # TypeError: 'tuple' object does not support item assignment
```

If you need to modify:

```python
def foo(*args):
    args = list(args)   # rebind local name to a new list
    args.append(99)
    return args         # original args tuple unaffected
```

---

## Can Be Empty

Calling a `*args` function with no extra arguments gives an empty tuple. Not an error.

```python
def foo(x, *args):
    print(x, args)

foo(1)            # 1  ()
foo(1, 2, 3, 4)   # 1  (2, 3, 4)
```

---

## Name Is Convention Only

`args` is the universal convention but has no special meaning. Any valid name works.

```python
def add(*numbers): return sum(numbers)
def merge(*sequences): pass
def log(*messages): pass
```

Use a descriptive name when it improves clarity. Use `*args` when the meaning is generic.

---

## Placement Rules

`*args` can appear once. Must come after all regular positional/default parameters. Cannot come after `**kwargs`.

```python
def foo(x, y, *args):          # OK -- x, y first, then rest
def foo(x=1, y=2, *args):      # OK -- defaults before *args
def foo(*args):                 # OK -- only *args
def foo(*args, x, y):          # OK -- x,y are keyword-only after *args
def foo(*args, x=1, y=2):      # OK -- keyword-only with defaults
def foo(**kwargs, *args):       # SyntaxError -- *args cannot follow **kwargs
def foo(*args1, *args2):        # SyntaxError -- only one * parameter
```

---

## Everything After `*args` Is Keyword-Only

This is automatic. Any parameter defined after `*args` cannot be filled positionally -- `*args` absorbs everything.

```python
def foo(x, *args, y):
    print(x, args, y)

foo(1, 2, 3, y=4)    # x=1, args=(2,3), y=4
foo(1, 2, 3, 4)      # TypeError: foo() missing 1 required keyword-only argument: 'y'
                     # 4 was absorbed into args, y never got a value
```

```python
def foo(*args, sep=", ", end="\n"):   # like print()
    print(sep.join(str(a) for a in args), end=end)

foo(1, 2, 3)               # 1, 2, 3
foo(1, 2, 3, sep=" | ")    # 1 | 2 | 3
```

---

## `*args` Cannot Have a Default Value

```python
def foo(*args=(1, 2)):    # SyntaxError
    pass
```

`*args` is always optional by nature -- calling with zero extra positionals gives `()`. There is no concept of a "default" for it.

---

## Type Annotation -- Applies to Each Element, Not the Tuple

```python
def foo(*args: int) -> None:
    pass
```

The annotation `int` means each individual element in `args` is expected to be `int`. The type of `args` itself is `tuple[int, ...]`. Not enforced at runtime -- just for type checkers.

---

## `*` Alone vs `*args`

Bare `*` with no name is a keyword-only separator. It makes everything after it keyword-only but collects nothing.

```python
def foo(x, *, y, z):    # * alone -- y and z must be keyword, nothing collected
    pass

def foo(x, *args, y):   # *args -- collects extras AND makes y keyword-only
    pass

foo(1, 2, 3, y=4)   # args=(2,3) with *args version
foo(1, 2, 3, y=4)   # TypeError with * alone version -- 2 and 3 have nowhere to go
```

---

## Unpacking at the Call Site -- `*iterable`

`*` at the **call site** is the inverse -- it unpacks an iterable into separate positional arguments.

```python
def foo(x, y, z):
    return x + y + z

args = [1, 2, 3]
foo(*args)           # foo(1, 2, 3) -- same as foo(1, 2, 3)

foo(*range(3))       # foo(0, 1, 2)
foo(*(1, 2, 3))      # foo(1, 2, 3)
```

**Multiple unpackings at call site (Python 3.5+):**

```python
foo(*[1, 2], *[3])          # foo(1, 2, 3)
foo(*[1], *[2], *[3])       # foo(1, 2, 3)
```

---

## Gotchas

**1. Passing a tuple without `*` -- treats it as one argument:**

```python
def foo(x, y, z):
    pass

t = (1, 2, 3)
foo(t)     # TypeError: foo() takes 3 arguments but 1 was given
           # t is passed as x, y and z are missing

foo(*t)    # correct -- foo(1, 2, 3)
```

---

**2. `*dict` at call site gives keys, not values:**

```python
def foo(*args):
    print(args)

d = {"x": 1, "y": 2, "z": 3}
foo(*d)    # ('x', 'y', 'z') -- keys only
foo(**d)   # TypeError if foo has no **kwargs -- ** for values
```

---

**3. `*string` at call site gives characters:**

```python
def foo(*args):
    print(args)

foo(*"abc")   # ('a', 'b', 'c')
foo(*"hello") # ('h', 'e', 'l', 'l', 'o')
```

Strings are iterables. `*` unpacks them character by character.

---

**4. Generator consumed on `*` unpacking:**

```python
gen = (x**2 for x in range(5))

def foo(*args):
    print(args)

foo(*gen)    # (0, 1, 4, 9, 16) -- generator fully consumed
foo(*gen)    # () -- generator exhausted, nothing to unpack
```

`*gen` materializes the entire generator before the call. It cannot be re-iterated.

---

**5. Default parameter before `*args` -- can't be skipped positionally:**

```python
def foo(x, y=10, *args):
    print(x, y, args)

foo(1)              # x=1, y=10, args=()
foo(1, 2)           # x=1, y=2,  args=()
foo(1, 2, 3, 4)     # x=1, y=2,  args=(3, 4)
foo(1, y=99)        # x=1, y=99, args=() -- keyword override works
foo(1, y=99, 2, 3)  # SyntaxError -- positional after keyword at call site
```

You cannot positionally skip `y` to get to `*args`. You can only bypass `y` by using `y=` keyword syntax.

---

**6. `*args` in call does not match a `*args` in definition -- they are different things:**

```python
def foo(*args):        # definition: collects into tuple
    print(args)

data = [1, 2, 3]
foo(*data)             # call: unpacks into separate args
# args inside foo is (1, 2, 3) -- same result but two different mechanisms
```

---

**7. Accidentally modifying a mutable object inside `args`:**

```python
def foo(*args):
    args[0].append(99)    # CAN modify mutable objects INSIDE the tuple
                           # even though the tuple itself is immutable

lst = [1, 2, 3]
foo(lst)
print(lst)   # [1, 2, 3, 99] -- list was modified through args[0]
```

`args` is an immutable tuple but the objects it contains are not. If you pass mutable objects, they can still be mutated through `args[n]`.

---

**8. Extra positional goes to `*args`, not to keyword-only params:**

```python
def foo(x, *args, y=10):
    print(x, args, y)

foo(1, 2, 3)       # x=1, args=(2,3), y=10  -- y not filled from positionals
foo(1, 2, y=99)    # x=1, args=(2,), y=99
```

---

**9. Checking length of `*args` inside function:**

```python
def foo(*args):
    if len(args) < 2:
        raise ValueError(f"Need at least 2 arguments, got {len(args)}")

foo(1)      # ValueError
foo(1, 2)   # OK
```

`args` is a tuple so `len()` works in O(1).

---

## Patterns

**Variadic accumulator:**

```python
def total(*amounts):
    return sum(amounts)

total(10, 20, 30, 40)   # 100
```

---

**Print-style function:**

```python
def log(*messages, sep=" ", prefix="[LOG]"):
    print(prefix, sep.join(str(m) for m in messages), sep=sep)

log("error", "in", "module", prefix="[ERROR]")
```

---

**Wrapper / decorator -- forward all args:**

```python
def logged(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with {args} {kwargs}")
        result = func(*args, **kwargs)
        print(f"Returned {result}")
        return result
    return wrapper

@logged
def add(x, y):
    return x + y

add(1, 2)
# Calling add with (1, 2) {}
# Returned 3
```

Every decorator that needs to be transparent must use `*args, **kwargs` to forward everything.

---

**`zip(*matrix)` -- transpose a 2D structure:**

```python
matrix = [(1, 2, 3),
          (4, 5, 6),
          (7, 8, 9)]

transposed = list(zip(*matrix))
# [(1, 4, 7), (2, 5, 8), (3, 6, 9)]
```

`*matrix` unpacks the list of tuples as separate arguments to `zip`. `zip` then weaves column-wise. Classic pattern.

---

**`print(*list)` to print items separated:**

```python
items = [1, 2, 3, 4, 5]

print(items)     # [1, 2, 3, 4, 5]  -- list as one arg
print(*items)    # 1 2 3 4 5         -- items as separate args to print
print(*items, sep=", ")  # 1, 2, 3, 4, 5
```

---

**Collecting `*args` into a container in `__init__`:**

```python
class Vector:
    def __init__(self, *components):
        self.components = components   # store as tuple

    def magnitude(self):
        return sum(c**2 for c in self.components) ** 0.5

Vector(3, 4).magnitude()          # 5.0
Vector(1, 2, 3).magnitude()       # 3.74...
Vector(1, 0, 0, 0).magnitude()    # 1.0 -- works for any dimension
```

---

**Passing `*args` through inheritance:**

```python
class Base:
    def setup(self, x, y, z):
        self.x, self.y, self.z = x, y, z

class Child(Base):
    def setup(self, *args, extra=None):
        super().setup(*args)     # forwards whatever was passed
        self.extra = extra
```

---

## Summary

```
*args collects extra positional arguments into a TUPLE
Always a tuple -- never a list, cannot be mutated in place
Always optional -- zero extra positionals gives empty ()
Name is convention -- any identifier after * works
Only ONE *args per function signature
After *args, all parameters are keyword-only
*args cannot have a default value
Type annotation on *args applies to each element, not the tuple
* alone (no name) = keyword-only separator only, collects nothing

CALL SITE:
*iterable unpacks any iterable into positional arguments
*dict gives keys only
*string gives characters
*generator consumes generator completely, cannot re-iterate
Multiple *unpackings valid in 3.5+: foo(*a, *b)
Passing tuple without * treats it as ONE argument

KEY GOTCHAS:
Mutable objects inside args CAN be modified through args[n]
Default param before *args cannot be skipped positionally
Extra positionals go to *args, not to keyword-only params after
Generator consumed on * unpack -- exhausted for future use
```