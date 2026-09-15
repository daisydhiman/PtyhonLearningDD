## What Keyword Arguments Are

Arguments passed by **name** at the call site. You explicitly say which parameter gets which value. Position becomes irrelevant when using keyword syntax.

```python
def connect(host, port, timeout):
    pass

connect(host="localhost", port=8080, timeout=30)   # all keyword
connect(port=8080, timeout=30, host="localhost")   # any order -- same result
connect("localhost", port=8080, timeout=30)        # mix -- positional first
```

---

## Order Does Not Matter -- When All Keyword

Keyword arguments can appear in any order at the call site. The name is the routing mechanism, not the position.

```python
def create_user(name, age, email, admin=False):
    pass

create_user(email="a@b.com", name="Alice", age=30)   # valid
create_user(admin=True, name="Alice", age=30, email="a@b.com")  # valid
```

---

## Call Site Rules

**Keyword arguments must come after all positional arguments:**

```python
def foo(x, y, z):
    pass

foo(x=1, 2, 3)      # SyntaxError: positional argument follows keyword argument
foo(1, y=2, z=3)    # OK -- positional first, then keywords
```

**Cannot fill the same parameter twice:**

```python
foo(1, x=2)          # TypeError: foo() got multiple values for argument 'x'
foo(x=1, x=2)        # SyntaxError: keyword argument repeated
```

**Unknown keyword argument name -- TypeError:**

```python
def foo(x, y):
    pass

foo(x=1, y=2, z=3)   # TypeError: foo() got an unexpected keyword argument 'z'
```

---

## Keyword Arguments Are Case-Sensitive

Parameter names are identifiers. `Name` and `name` are different parameters.

```python
def foo(Name):
    pass

foo(Name="Alice")   # correct
foo(name="Alice")   # TypeError: unexpected keyword argument 'name'
```

---

## Misspelling Is a Runtime Error, Not a Compile Error

Python checks keyword argument names at call time, not at definition time. A typo compiles fine and crashes only when the line executes.

```python
def fetch(url, timeout=30, retries=3):
    pass

fetch("http://api.com", time_out=60)    # TypeError: unexpected keyword argument 'time_out'
fetch("http://api.com", retry=5)        # TypeError: unexpected keyword argument 'retry'
```

Both look reasonable. Both crash at runtime. No IDE catches this without type checking tools.

---

## `**kwargs` -- Collects Extra Keyword Arguments

```python
def foo(**kwargs):
    print(kwargs)   # dict

foo(a=1, b=2, c=3)
# {'a': 1, 'b': 2, 'c': 3}

foo()
# {}  -- empty dict, not an error
```

**Insertion order preserved (Python 3.7+):**

```python
def foo(**kwargs):
    for k, v in kwargs.items():
        print(k, v)

foo(z=3, a=1, m=5)
# z 3
# a 1
# m 5    -- order of the call preserved
```

**Mix of named params and `**kwargs`:**

```python
def foo(x, y, **kwargs):
    print(x, y, kwargs)

foo(1, 2, a=3, b=4)
# 1  2  {'a': 3, 'b': 4}
# x and y consumed, rest goes to kwargs
```

---

## `**dict` Unpacking at the Call Site

You can unpack a dictionary as keyword arguments using `**`:

```python
def foo(x, y, z):
    pass

d = {"x": 1, "y": 2, "z": 3}
foo(**d)   # foo(x=1, y=2, z=3)
```

**Extra keys in the dict -- TypeError:**

```python
d = {"x": 1, "y": 2, "z": 3, "w": 4}
foo(**d)   # TypeError: unexpected keyword argument 'w'
           # function has no 'w' parameter and no **kwargs
```

**Missing keys -- TypeError:**

```python
d = {"x": 1, "y": 2}
foo(**d)   # TypeError: missing required argument 'z'
```

**Multiple `**` unpackings (Python 3.5+):**

```python
defaults = {"timeout": 30, "retries": 3}
overrides = {"timeout": 60}

fetch("http://api.com", **defaults, **overrides)
# timeout=60 (overrides wins), retries=3
# Later values override earlier ones

# But duplicate keys in TWO dicts is TypeError:
foo(**{"x": 1}, **{"x": 2})   # TypeError: keyword argument 'x' specified twice
```

**Mix `*` and `**` at call site:**

```python
def foo(a, b, c, d):
    pass

args = (1, 2)
kwargs = {"c": 3, "d": 4}
foo(*args, **kwargs)   # a=1, b=2, c=3, d=4
```

---

## Gotchas

**1. `**dict` gives keys as keyword arguments -- keys must be strings:**

```python
d = {1: "one", 2: "two"}
foo(**d)   # TypeError: keywords must be strings
```

Integer, float, or any non-string key raises TypeError immediately. Dict keys used as keyword argument names must be valid strings.

---

**2. Dict key that is a Python keyword -- works via `**` but not direct syntax:**

```python
def foo(**kwargs):
    print(kwargs)

foo(**{"class": "math", "return": "value"})
# {'class': 'math', 'return': 'value'}  -- works via ** unpacking

foo(class="math")   # SyntaxError -- 'class' is a reserved keyword
```

The `**` unpacking bypass lets you pass reserved words as keys. The direct `name=value` syntax does not. This is useful when interfacing with APIs that use reserved words as field names (some HTML/CSS attribute names).

---

**3. Positional-only parameters cannot be passed as keyword:**

```python
def foo(x, y, /):     # x and y are positional-only
    pass

foo(1, 2)         # OK
foo(x=1, y=2)     # TypeError: 'x' parameter is positional-only
foo(1, y=2)       # TypeError: 'y' parameter is positional-only
```

---

**4. Keyword argument in `**kwargs` of caller does not become positional:**

```python
def outer(**kwargs):
    inner(**kwargs)    # passes kwargs as keyword args to inner

def inner(x, y):
    print(x, y)

outer(y=2, x=1)    # inner gets x=1, y=2 -- works
outer(1, 2)        # TypeError in outer: positional args not captured by **kwargs
```

`**kwargs` only collects keyword arguments. Positional arguments are not captured.

---

**5. Same keyword passed via direct syntax AND `**` unpacking:**

```python
def foo(x, y):
    pass

foo(x=1, **{"x": 2, "y": 3})   # TypeError: keyword argument 'x' specified twice
```

---

**6. Mutating a dict used for `**` unpacking affects behavior if mutable:**

```python
def foo(**kwargs):
    print(kwargs)

config = {"host": "localhost", "port": 8080}
foo(**config)           # {'host': 'localhost', 'port': 8080}

config["host"] = "prod"
foo(**config)           # {'host': 'prod', 'port': 8080}
```

`**config` reads the dict at call time. If the dict changes between calls, the arguments change. Not a bug per se -- just something to be aware of when passing shared config dicts.

---

**7. Keyword argument names in `**kwargs` are not validated:**

```python
def foo(**kwargs):
    process(kwargs["timeout"])   # KeyError if 'timeout' not passed

foo(timout=30)   # typo -- no error at call, KeyError inside
```

When using `**kwargs`, you lose the automatic "unexpected keyword" TypeError. You must validate keys yourself.

---

**8. Keyword arguments with `functools.partial`:**

```python
from functools import partial

def power(base, exp):
    return base ** exp

square = partial(power, exp=2)     # keyword argument pre-filled
square(3)     # 9
square(5)     # 25
square(3, exp=3)   # 27 -- can still override
square(3, 3)       # TypeError: exp got multiple values -- 2 from partial, 3 positional
```

`partial` with keyword arguments is fine. But if the caller passes the same argument positionally, it conflicts with the pre-filled keyword.

---

**9. `sorted()`, `print()`, and other built-ins accept keyword arguments:**

```python
sorted([3, 1, 2], key=str, reverse=True)
print("hello", "world", sep=", ", end="!\n")
open("file.txt", encoding="utf-8", mode="r")
```

But many older C-implemented built-ins are positional-only or have limits. Check docs when in doubt.

---

**10. Keyword argument creates a new scope reference -- not a snapshot:**

This is the same as positional arguments. The value passed is a reference, not a copy. Mutable objects can still be modified.

```python
def update(data, value):
    data["key"] = value

d = {}
update(data=d, value=42)
print(d)   # {"key": 42} -- d was modified via keyword argument
```

---

## Edge Cases

**Reserved words via `**` unpacking in frameworks:**

Libraries like Flask, Django, Jinja2 pass reserved word keys through `**`:

```python
render_template("page.html", **{"class": "active", "for": "input1"})
```

This pattern appears frequently in HTML-templating contexts where attribute names collide with Python keywords.

---

**`**{}` passes nothing:**

```python
def foo(x, y):
    pass

foo(x=1, **{})     # same as foo(x=1) -- empty dict contributes nothing
foo(**{}, **{})    # same as foo()
```

---

**Keyword argument in class definition (`metaclass=`):**

```python
class Foo(Base, metaclass=Meta):
    pass
```

This is a keyword argument in the class definition syntax, not a function call. Python processes it specially.

---

**Keyword argument ordering in `**kwargs` matters for first-one-wins vs last-one-wins:**

When merging dicts via `**`, order determines which value wins for duplicate keys:

```python
defaults = {"debug": False, "timeout": 30}
user_config = {"timeout": 60}

# user_config overrides defaults for 'timeout':
config = {**defaults, **user_config}
# {"debug": False, "timeout": 60}

# defaults would override user_config:
config = {**user_config, **defaults}
# {"timeout": 30, "debug": False}  -- wrong way round
```

---

**Calling with keyword where default exists -- overrides it:**

```python
def foo(x, y=10, z=20):
    return x, y, z

foo(1)               # (1, 10, 20)
foo(1, z=99)         # (1, 10, 99) -- skipped y, overrode z
foo(1, y=99)         # (1, 99, 20) -- overrode y, z stays default
foo(1, y=99, z=99)   # (1, 99, 99) -- both overridden
```

You can override any subset of defaults with keywords, in any order, without touching the others.

---

## Summary

```
Keyword arg syntax:  name=value at call site
Order at call site:  doesn't matter when using keyword syntax
Positional first:    keyword args must come after all positional
Case sensitive:      Name != name, Timeout != timeout
Typos:               silent until runtime, TypeError then
Same arg twice:      TypeError (both direct and via **)
Unknown kwarg:       TypeError (unless function has **kwargs)
** unpacking:        dict keys become keyword arg names
dict keys:           must be strings, integers raise TypeError
Reserved words:      can't use direct syntax, ** workaround works
**kwargs:            collects extra keyword args into a dict
Order in **kwargs:   insertion order preserved (3.7+)
Positional-only /:   cannot be passed as keyword -- TypeError
Mutable still refs:  keyword passing doesn't copy objects
```