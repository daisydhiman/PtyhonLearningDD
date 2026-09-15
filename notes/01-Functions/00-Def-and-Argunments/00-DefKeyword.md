## What `def` IS

`def` is a **statement** that executes at runtime and binds a name to a newly created function object in the current namespace. It is not a declaration. It is not compile-time. When the line runs, a function object is created and a name is bound to it -- that is all.

```python
def foo():
    return 42

# foo is now a name in the namespace pointing to a function object
# type(foo) -> <class 'function'>
# foo is an object like any other
```

---

## `def` Executes at Runtime -- Consequences

```python
if False:
    def foo(): pass

foo()    # NameError -- def never ran, object never created
```

```python
condition = True
if condition:
    def greet(): return "hi"
else:
    def greet(): return "bye"

greet()   # works -- whichever branch ran
```

This is fundamentally different from C/C++ where functions exist at compile time. In Python, if the `def` line never executes, the function does not exist.

---

## Functions Are First-Class Objects

A function is just a `PyObject` like any other. It can go anywhere any object can go.

```python
def double(x): return x * 2

# assign to a variable
fn = double

# store in a data structure
ops = [double, str.upper, abs]

# pass as argument
list(map(double, [1, 2, 3]))   # [2, 4, 6]

# return from a function
def get_op():
    return double

# set attributes on it
double.version = 1
double.author = "me"
print(double.version)   # 1
```

---

## Function Object Attributes

Every function has these built-in attributes:

```python
def foo(x: int, y=10) -> int:
    """My docstring."""
    return x + y

foo.__name__          # 'foo'           -- function name
foo.__qualname__      # 'foo'           -- qualified name (full path)
foo.__doc__           # 'My docstring.' -- first string literal if any
foo.__module__        # '__main__'      -- module where defined
foo.__defaults__      # (10,)           -- tuple of defaults, or None
foo.__annotations__   # {'x': int, 'y': ..., 'return': int}
foo.__dict__          # {}              -- writable, for custom attrs
foo.__code__          # code object     -- compiled body
foo.__globals__       # module __dict__ -- where globals are looked up
foo.__closure__       # None            -- cell objects if closure
```

`__qualname__` vs `__name__` for nested functions:

```python
class Foo:
    def bar(self):
        def inner(): pass
        return inner

f = Foo().bar()
f.__name__      # 'inner'
f.__qualname__  # 'Foo.bar.<locals>.inner'   -- full path, useful for debugging
```

---

## Silent Redefinition -- No Overloading

Python has no function overloading. Last `def` wins, no warning.

```python
def process(x):
    return x * 2

def process(x):       # silently replaces the first
    return x * 99

process(5)   # 495 -- only second one exists
```

In C++ you get a compile error for redefinition. Python just rebinds the name. If this is in a large codebase, you will not find out until the behavior is wrong.

---

## Closure-Over-Loop-Variable Trap

Every iteration of the loop creates a new function object, but all of them close over the **same** `i` variable -- not its value at that iteration.

```python
funcs = []
for i in range(3):
    def f():
        return i
    funcs.append(f)

funcs[0]()   # 2 -- not 0
funcs[1]()   # 2
funcs[2]()   # 2 -- all see final value of i
```

Fix -- capture current value using a default argument (evaluated at `def` time):

```python
funcs = []
for i in range(3):
    def f(x=i):     # x=i evaluated now, not at call time
        return x
    funcs.append(f)

funcs[0]()   # 0
funcs[1]()   # 1
funcs[2]()   # 2
```

---

## `def` Creates a New Object Every Time It Executes

```python
def make():
    def inner(): pass
    return inner

a = make()
b = make()

a is b    # False -- two different function objects
a == b    # False -- functions compare by identity by default
```

The code (bytecode) is shared, but the function objects are distinct. This matters for closures and for decorators applied inside loops.

---

## Forward Reference Works -- Names Resolved at Call Time

```python
def foo():
    return bar()    # bar not defined yet -- no error here

def bar():
    return 42

foo()    # 42 -- bar looked up when foo is CALLED, not when foo is DEFINED
```

In C/C++ you need a forward declaration. In Python, as long as `bar` exists by the time `foo` is called, it works. This enables mutual recursion naturally:

```python
def is_even(n):
    if n == 0: return True
    return is_odd(n - 1)

def is_odd(n):
    if n == 0: return False
    return is_even(n - 1)
```

---

## Recursion Limit

Python has a default recursion limit of 1000. Deep recursion raises `RecursionError`.

```python
def deep(n):
    return deep(n + 1)

deep(0)   # RecursionError: maximum recursion depth exceeded
```

```python
import sys
sys.getrecursionlimit()      # 1000
sys.setrecursionlimit(5000)  # can increase, but increasing past ~10000 risks C stack overflow
```

No tail-call optimization in CPython. Every recursive call creates a new frame. A 10000-deep recursion is 10000 frames on the call stack. Iterative solutions are safer for deep recursion.

---

## Overwriting a Function with Non-Function

```python
def foo(): return 42

foo = 99      # foo is now an int

foo()         # TypeError: 'int' object is not callable
```

No protection. `foo` is just a name. Anything can be bound to it.

---

## `del` a Function

```python
def foo(): pass

del foo

foo()    # NameError: name 'foo' is not defined
```

The name is gone. If something else holds a reference to the function object, the object survives. The name in the namespace is just a reference.

---

## `callable()` -- Check Before Calling

```python
def foo(): pass
callable(foo)    # True
callable(42)     # False
callable("hi")   # False

class Foo:
    def __call__(self): pass

callable(Foo())   # True -- any object with __call__ is callable
```

Use this when you receive an object and don't know if it's callable. Better than `isinstance(x, types.FunctionType)` which misses classes, lambdas, and objects with `__call__`.

---

## `def` vs `lambda`

```python
# lambda: expression only, anonymous, appears in expressions
double = lambda x: x * 2

# def: statement, named, multiple lines
def double(x):
    return x * 2
```

|Property|`def`|`lambda`|
|---|---|---|
|`__name__`|`'double'`|`'<lambda>'`|
|Multiple lines|yes|no|
|Type hints|yes|no (SyntaxError)|
|Docstring|yes|no|
|Statements inside|yes|no|
|Can be decorated|yes|no (not directly)|
|Both support `*args`, `**kwargs`, defaults|yes|yes|

Lambda produces the same type of object as `def` -- `<class 'function'>`. The only functional difference is lambda forces a single expression body. For anything non-trivial, use `def`.

---

## Conditional Definition Pattern

```python
import sys

if sys.platform == 'win32':
    def get_config_path():
        return r"C:\Users\config"
else:
    def get_config_path():
        return "/home/user/.config"
```

This is idiomatic Python. Two `def`s with the same name -- only one runs based on the condition. The resulting `get_config_path` function is whichever branch executed.

---

## `def` Inside `def` -- Scope Rule

The inner function is a local variable of the outer function. It only exists when the outer runs.

```python
def outer():
    def inner():        # inner is a local name in outer's scope
        return "hi"
    return inner()

inner()   # NameError -- inner doesn't exist outside outer
```

But if outer returns inner, the object escapes:

```python
def outer():
    def inner():
        return "hi"
    return inner        # return the object, not the result

fn = outer()
fn()    # "hi" -- works, the object is alive even though outer has exited
```

---

## Key Properties Summary

```
def is a statement, not a declaration
def executes at runtime -- no execution = no function
def binds a name in the current namespace (global/local/class)
Functions are objects -- passable, storable, returnable, attributable
No overloading -- same name = silent replacement
Names in function body resolved at call time, not def time
Each def execution creates a new function object
Closures capture variables by reference, not by value
Default args evaluated once at def time
Recursion limit: 1000 by default, no TCO
callable() checks for __call__, not just function type
```