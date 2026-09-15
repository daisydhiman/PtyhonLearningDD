## What `return` IS

`return` is a **statement** that immediately terminates the current function and hands a value back to the caller. Execution jumps out of the function the instant `return` is hit -- nothing after it in the function runs.

It is a statement, not an expression. You cannot use it on the right side of an assignment or inside an expression.

```python
x = (return 5)       # SyntaxError
[return x for x in range(10)]  # SyntaxError -- return inside comprehension
return 5             # SyntaxError -- outside any function
```

---

## Three Ways to Return None

All three are identical in behavior:

```python
def a(): return None   # explicit
def b(): return        # bare return
def c(): pass          # no return statement at all
```

Convention:

- `return None` -- when you intentionally signal "no result"
- `return` -- early exit / guard clause
- nothing -- function is a procedure, caller never checks the value

---

## Early Return and Multiple Return Points

`return` exits the function immediately regardless of where it is -- inside loops, inside `if` blocks, anywhere.

```python
def find(lst, target):
    for i, x in enumerate(lst):
        if x == target:
            return i        # exits immediately, loop abandoned
    return None             # only reached if loop completes

def classify(n):
    if n > 0:  return "positive"
    if n < 0:  return "negative"
    return "zero"
```

**Best use of multiple returns -- guard clause pattern:**

```python
# bad -- deep nesting
def process(data):
    if data is not None:
        if isinstance(data, list):
            if len(data) > 0:
                return transform(data)

# good -- return early, happy path at zero indentation
def process(data):
    if data is None:             return None
    if not isinstance(data, list): raise TypeError
    if len(data) == 0:           return []
    return transform(data)
```

---

## `return` Only Exits the Innermost Function

`return` does not propagate up. It exits the function it physically lives inside, nothing more.

```python
def outer():
    def inner():
        return "inner done"   # exits inner only
    inner()                   # return value discarded here
    return "outer done"       # outer still runs

outer()   # "outer done"
```

**Useful for nested loops** -- `return` is the cleanest way to break out of multiple loops at once:

```python
def find_2d(matrix, target):
    for i, row in enumerate(matrix):
        for j, val in enumerate(row):
            if val == target:
                return i, j       # exits both loops AND function, clean
    return None, None
```

Compare to `break` which only exits the innermost loop and requires a flag variable to escape the outer.

---

## Implicit None Trap -- Missing Return Branch

Python will not warn you. The function silently returns `None` for any branch that has no `return`.

```python
def get_discount(member_type):
    if member_type == "gold":
        return 0.20
    elif member_type == "silver":
        return 0.10
    # forgot: what if member_type is "bronze" or anything else?
    # silently returns None

discount = get_discount("bronze")
total = price * (1 - discount)   # TypeError: unsupported operand type(s) for *: 'float' and 'NoneType'
```

The crash happens far from the function, at the multiplication line. Hard to trace. Always cover all branches.

---

## `finally` ALWAYS Runs and Can Override `return`

`finally` runs no matter what -- on normal exit, on exception, on `return`. If `finally` itself has a `return`, that wins unconditionally.

```python
def foo():
    try:
        return 1
    finally:
        return 2       # overrides the try's return

foo()   # 2 -- always
```

```python
def bar():
    try:
        return 1
    finally:
        print("cleanup")   # runs, but does NOT override -- 1 is returned

bar()   # prints "cleanup", returns 1
```

```python
def baz():
    try:
        x = 1 / 0
    except ZeroDivisionError:
        return "error"
    finally:
        return "finally"   # overrides the except return too

baz()   # "finally"
```

`finally` return override is a real gotcha. Avoid `return` inside `finally` blocks. Use it only for cleanup (close files, release locks).

---

## `return` in Generators Is Completely Different

If a function has even one `yield`, it is a generator function. `return value` in a generator does **not** return the value to the caller. It raises `StopIteration` and the value is buried in `StopIteration.value`.

```python
def gen():
    yield 1
    yield 2
    return "done"     # raises StopIteration("done"), not a normal return

g = gen()
next(g)    # 1
next(g)    # 2
try:
    next(g)
except StopIteration as e:
    print(e.value)    # "done" -- only accessible here
```

Calling `gen()` does not return `"done"`. It returns a generator object. The `"done"` only surfaces when you catch `StopIteration`. Most code never sees it.

---

## Even Unreachable `yield` Makes a Generator

This is a silent trap. If `yield` appears anywhere in the function body -- even in a branch that never executes -- the whole function becomes a generator. `return value` then behaves as above.

```python
def process(data):
    if False:
        yield        # unreachable -- but makes this a generator!
    return data      # this does NOT return data normally now

result = process([1, 2, 3])
type(result)     # <class 'generator'> -- not [1, 2, 3]
```

This happens in practice when you comment out `yield` lines or refactor a generator into a regular function but leave a stray `yield`.

---

## `__init__` Must Return None

`__init__` is special. It must return `None`. Returning anything else is a `TypeError`.

```python
class Foo:
    def __init__(self):
        return 42    # TypeError: __init__() should return None (not 'int')
```

```python
class Foo:
    def __init__(self):
        return       # fine -- bare return is OK
```

`__new__` is the opposite -- it MUST return an instance (or something else if you're doing metaclass tricks).

---

## Trailing Comma Creates a Tuple

```python
def foo(): return 1,      # returns (1,) -- single-element tuple
def bar(): return (1)     # returns 1    -- just int, parens do nothing
def baz(): return (1,)    # returns (1,) -- correct single-element tuple
```

Trailing comma is the tuple creator, not parentheses. Accidental trailing comma in a return is a silent type bug.

```python
def get_score():
    return score,   # typo -- returns (score,) not score
```

---

## Context Manager Still Exits on `return`

`with` block's `__exit__` is called even when you `return` from inside it. The resource is properly cleaned up.

```python
def read_file(path):
    with open(path) as f:
        data = f.read()
        return data    # __exit__ called here, file closed before function exits
```

This is one of the reliable behaviors -- `with` blocks cannot be bypassed by `return`.

---

## Ignoring Return Values -- Sort vs Sorted

```python
result = [3, 1, 2].sort()    # sort() modifies in place, returns None
print(result)                 # None -- you lost the list reference

result = sorted([3, 1, 2])   # sorted() returns new list
print(result)                 # [1, 2, 3]
```

The same trap with other in-place methods: `list.reverse()`, `list.append()`, `dict.update()`, `set.add()` -- all return `None`. Python will not warn you if you assign their return value.

---

## Return Value Type Inconsistency

Valid Python, but a maintenance hazard:

```python
def parse(s):
    if s.isdigit():
        return int(s)   # int
    return s            # str

x = parse("42")    # int
y = parse("hi")    # str

x + 1    # fine
y + 1    # TypeError if you assumed int
```

The caller now has to check the type. `mypy`/`pyright` flag this as `int | str`. Either return a consistent type or document the contract clearly.

---

## Unreachable Code After `return` -- No Warning

```python
def foo():
    return 42
    x = 100        # never runs
    print("dead")  # never runs
```

Python silently accepts this. No warning, no error. Unlike C compilers with `-Wunreachable-code`. If you have unreachable code, you introduced it by accident and Python will not help you find it.

---

## Star Expression in Return

```python
def foo():
    return *[1, 2, 3], 4    # unpacks into tuple: (1, 2, 3, 4)

foo()    # (1, 2, 3, 4)
```

Valid since Python 3.5. Not commonly seen but useful when combining a list with extra values into a single return tuple.

---

## Return Aliasing Trap

Returning the same mutable object twice gives you two names to the same object:

```python
def foo():
    lst = [1, 2, 3]
    return lst, lst    # both point to same list

a, b = foo()
a.append(99)
b    # [1, 2, 3, 99] -- surprise
a is b  # True
```

---

## Key Properties Summary

```
return is a statement, not an expression
return immediately exits the current function only
return exits nested loops cleanly (unlike break)
return without value = return None = no return at all
implicit None returned from any branch with no return
finally always runs on return, and can override it
generator return raises StopIteration, not a regular return
unreachable yield anywhere makes the whole function a generator
__init__ must return None
trailing comma in return creates a tuple
context managers properly exit on return
no warning for unreachable code after return
```