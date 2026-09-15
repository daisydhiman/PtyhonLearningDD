## What Default Arguments Are

Parameters with a pre-assigned value. If the caller omits that argument, the default is used. If the caller provides it, the default is overridden.

```python
def foo(x, y=10, z=20):
    return x, y, z

foo(1)          # (1, 10, 20) -- y and z use defaults
foo(1, 2)       # (1, 2,  20) -- z uses default
foo(1, 2, 3)    # (1, 2,  3)  -- no defaults used
foo(1, z=99)    # (1, 10, 99) -- skip y, override z by keyword
```

---

## Evaluated ONCE at Definition Time -- The Core Property

This is the single most important fact about default arguments. The default expression runs **when the `def` statement executes**, not when the function is called. The result is stored and reused for every subsequent call.

```python
import time

def log(msg, ts=time.time()):   # time.time() called ONCE when def runs
    print(f"{ts}: {msg}")

log("first")    # same timestamp
log("second")   # same timestamp -- ts frozen at module load time
```

```python
x = 10
def foo(n=x):   # x evaluated here -- n=10 captured
    return n

x = 99
foo()    # 10 -- not 99, captured at def time
```

---

## Stored in `__defaults__`

Defaults live in a tuple on the function object, aligned to the rightmost parameters.

```python
def foo(a, b, x=10, y=20, z=30):
    pass

foo.__defaults__   # (10, 20, 30)
# mapped: x->10  y->20  z->30
# 'a' and 'b' have no defaults, not in the tuple
```

---

## Placement Rules

Defaults must be on trailing parameters. Once you start defaults, all subsequent normal parameters must also have defaults -- except keyword-only parameters after `*`.

```python
def foo(x, y=1, z):      # SyntaxError -- non-default after default
def foo(x=1, y=2):       # OK
def foo(x, y=1, *args):  # OK -- *args can follow
def foo(x, y=1, **kw):   # OK -- **kwargs can follow
def foo(x=1, *, y):      # OK -- keyword-only after * can have no default
def foo(x, *, y=1, z):   # OK -- z is keyword-only required, y is optional
```

---

## The Mutable Default Trap

The most common Python bug. A mutable object as default is created once and shared across all calls.

```python
def add_item(item, lst=[]):
    lst.append(item)
    return lst

add_item(1)   # [1]
add_item(2)   # [1, 2]    -- same list! not a new one
add_item(3)   # [1, 2, 3] -- keeps accumulating
```

Same trap with dict and set:

```python
def register(name, registry={}):
    registry[name] = True
    return registry

register("alice")   # {'alice': True}
register("bob")     # {'alice': True, 'bob': True} -- shared dict
```

**The fix -- use `None` as sentinel:**

```python
def add_item(item, lst=None):
    if lst is None:
        lst = []        # fresh list created per call
    lst.append(item)
    return lst

add_item(1)   # [1]
add_item(2)   # [2]   -- fresh list each time
```

---

## The Trap Hits `__init__` Hardest

Every instance of the class shares the same mutable default. One of the most destructive forms of this bug.

```python
class User:
    def __init__(self, name, tags=[]):    # WRONG
        self.tags = tags

a = User("Alice")
b = User("Bob")

a.tags.append("admin")
print(b.tags)   # ['admin'] -- Bob has Alice's tags!
print(a.tags is b.tags)  # True -- same list object
```

```python
class User:
    def __init__(self, name, tags=None):  # CORRECT
        self.tags = tags if tags is not None else []
```

---

## None Sentinel Fails When None is a Valid Value

When `None` is a meaningful argument (not just "not provided"), use a custom sentinel.

```python
_MISSING = object()   # unique, matches nothing else

def foo(x, y=_MISSING):
    if y is _MISSING:
        print("y was not provided at all")
    elif y is None:
        print("y was explicitly passed as None")
    else:
        print(f"y = {y}")

foo(1)         # y was not provided at all
foo(1, None)   # y was explicitly passed as None
foo(1, 0)      # y = 0
foo(1, False)  # y = False
```

This pattern appears frequently in standard library code (`dict.get`, `list.pop`, etc.).

---

## Intentional Mutable Default -- Cache Pattern

The "bug" can be a feature. A mutable default persists across calls and can be used as a per-function cache.

```python
def fib(n, _cache={0: 0, 1: 1}):
    if n not in _cache:
        _cache[n] = fib(n-1) + fib(n-2)
    return _cache[n]

fib(100)   # fast -- cache persists
```

The underscore prefix `_cache` signals "internal, don't touch". No global variable, no decorator overhead. The dict lives in `fib.__defaults__[0]`.

---

## Default Can Be Any Expression -- Evaluated Once

```python
# Function call -- called once, result stored
def foo(x=len("hello")):      # x=5, computed once
    return x

# List comprehension -- built once
def bar(items=[i*2 for i in range(5)]):   # [0,2,4,6,8] built once
    return items

# Class instance -- instantiated once
class Config:
    timeout = 30

def fetch(url, cfg=Config()):   # ONE Config instance shared
    return cfg.timeout

# Another function's return value -- called once
import os
def get_path(base=os.getcwd()):  # captured at import time, not at call time
    return base
```

---

## Gotchas

**1. Default evaluated at import time for module-level functions:**

```python
# config.py sets some global
DATABASE_URL = "localhost"

# app.py
from config import DATABASE_URL

def connect(url=DATABASE_URL):
    pass

# Later, config changes DATABASE_URL -- connect still uses the old value
```

---

**2. Default with falsy-check instead of None-check:**

```python
def foo(x, data=None):
    if not data:          # WRONG -- also triggers for [], {}, 0, "", False
        data = []
    data.append(x)
    return data

foo(1, [])     # creates new [] instead of using the passed empty list
foo(1, 0)      # creates new [] when 0 was intentionally passed

# Correct:
    if data is None:      # only triggers when nothing was passed
```

---

**3. Default holds reference -- large object stays alive:**

```python
HUGE_DATA = list(range(10_000_000))

def process(data=HUGE_DATA):
    return len(data)

del HUGE_DATA     # 'del' removes the name but NOT the object
                  # process.__defaults__[0] still holds a reference
                  # HUGE_DATA lives as long as process exists
```

---

**4. Default computed from outer variable -- does NOT track changes:**

```python
multiplier = 2

def scale(x, factor=multiplier):  # factor=2 captured here
    return x * factor

multiplier = 100
scale(5)    # 10 -- factor is still 2, not 100
```

---

**5. Comprehension as default -- built once, all mutations accumulate:**

```python
def foo(result=[x**2 for x in range(5)]):  # [0, 1, 4, 9, 16] built once
    result.append(99)
    return result

foo()   # [0, 1, 4, 9, 16, 99]
foo()   # [0, 1, 4, 9, 16, 99, 99]  -- accumulating
```

---

**6. Dataclasses reject mutable defaults -- explicitly:**

```python
from dataclasses import dataclass, field

@dataclass
class Foo:
    items: list = []                         # ValueError: mutable default not allowed
    items: list = field(default_factory=list) # correct -- factory called per instance
    config: dict = field(default_factory=lambda: {"debug": False})  # custom factory
```

Dataclasses learned from the Python mutable default mistake and refuse it at class definition time.

---

**7. Overriding default with `None` when function treats `None` specially:**

```python
def connect(host, timeout=30):
    if timeout is None:
        timeout = float('inf')   # no timeout
    # ...

connect("localhost")          # timeout=30
connect("localhost", None)    # no timeout -- None has special meaning here
connect("localhost", timeout=None)  # same
```

`None` as an argument can mean "use a different behavior", not just "use the default". Document this explicitly.

---

**8. Thread safety with mutable defaults:**

```python
import threading

def record(item, store=[]):
    store.append(item)     # multiple threads racing on same list
    return store

threads = [threading.Thread(target=record, args=(i,)) for i in range(10)]
```

The shared mutable default is not thread-safe. Multiple threads appending simultaneously can corrupt the list. Use `threading.Lock` or eliminate the mutable default.

---

## Modifying `__defaults__` at Runtime

Possible but a terrible idea:

```python
def foo(x, y=10):
    return x + y

foo(1)      # 11

foo.__defaults__ = (99,)
foo(1)      # 100 -- default changed globally for all callers
```

`__defaults__` is a tuple (immutable), so you replace the entire tuple. This affects every caller of the function permanently. The only legitimate use is in meta-programming or testing.

---

## Inspecting Defaults Properly

```python
import inspect

def foo(x, y=10, z="hello"):
    pass

sig = inspect.signature(foo)
for name, param in sig.parameters.items():
    if param.default is inspect.Parameter.empty:
        print(f"{name}: required -- no default")
    else:
        print(f"{name}: default = {param.default!r}")

# x: required -- no default
# y: default = 10
# z: default = 'hello'
```

Use `inspect.Parameter.empty` not `None` to check for "no default" -- because `None` might itself be the default.

---

## Accumulator Pattern -- Intentional Use of Mutable Default

```python
def flatten(lst, _result=None):
    if _result is None:
        _result = []
    for item in lst:
        if isinstance(item, list):
            flatten(item, _result)   # pass same list down
        else:
            _result.append(item)
    return _result

flatten([[1, [2, 3]], [4, 5]])   # [1, 2, 3, 4, 5]
```

The `_result=None` pattern creates a fresh accumulator on the first call but reuses it across recursive calls. Clean and efficient.

---

## Summary

```
Defaults evaluated ONCE at def time, not per call
Stored in func.__defaults__ as a tuple
Mutable default = shared across ALL calls -- almost always a bug
Fix: use None as sentinel, create fresh inside body
Custom sentinel: _MISSING = object() when None is a valid value
Intentional mutable default: cache pattern (document it)
Dataclasses refuse mutable defaults -- use field(default_factory=...)
None check: use 'is None' not 'if not value' -- falsy != None
Large objects in defaults stay alive (ref in __defaults__)
Outer variable change after def does NOT change the default
func.__defaults__ can be replaced at runtime -- almost never do this
inspect.Parameter.empty is the correct sentinel for "no default"
Thread safety: mutable defaults shared across threads -- protect with locks
```

