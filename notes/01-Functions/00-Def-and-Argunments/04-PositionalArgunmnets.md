## What Positional Arguments Are

Arguments matched to parameters strictly by their **position** -- left to right, in order. First argument fills the first parameter, second fills the second, and so on. No names involved.

```python
def connect(host, port, timeout):
    pass

connect("localhost", 8080, 30)
# host="localhost"  port=8080  timeout=30
# matched purely by order
```

---

## Normal Parameters Accept Both Positional and Keyword

This is the default behavior. A normal parameter (not `/` or `*`) can be filled either positionally or by name. The caller chooses.

```python
def foo(x, y, z):
    pass

foo(1, 2, 3)            # all positional
foo(x=1, y=2, z=3)      # all keyword
foo(1, z=3, y=2)        # mix -- positional first, then keyword in any order
foo(1, 2, z=3)          # mix -- two positional, one keyword
```

All four calls above are identical in effect. Positional-only (`/`) removes the keyword option. Keyword-only (`*`) removes the positional option. Without those, both are available.

---

## Call Site Rules

**Positional arguments must come before keyword arguments:**

```python
foo(x=1, 2, 3)    # SyntaxError: positional argument follows keyword argument
foo(1, y=2, 3)    # SyntaxError: same
```

**Same argument cannot be filled twice:**

```python
def foo(x, y):
    pass

foo(1, 2, x=3)   # TypeError: foo() got multiple values for argument 'x'
foo(1, x=2)      # TypeError: same
```

---

## Count Must Match Exactly

Too few or too many positional arguments both raise `TypeError`. Python's error messages tell you exactly what's missing.

```python
def foo(a, b, c):
    pass

foo(1)
# TypeError: foo() missing 2 required positional arguments: 'b' and 'c'

foo(1, 2, 3, 4)
# TypeError: foo() takes 3 positional arguments but 4 were given

foo()
# TypeError: foo() missing 3 required positional arguments: 'a', 'b', and 'c'
```

---

## Skipping Middle Arguments -- Must Use Keyword

You cannot skip a positional argument and fill a later one positionally. To skip, you must use keyword syntax for everything after the skip.

```python
def foo(x, y=10, z=20):
    pass

foo(1)          # x=1, y=10(default), z=20(default)
foo(1, 2)       # x=1, y=2,           z=20(default)
foo(1, 2, 3)    # x=1, y=2,           z=3

# Want to skip y and set z only:
foo(1, z=99)    # x=1, y=10(default), z=99 -- must use keyword
foo(1, , 99)    # SyntaxError -- can't skip positionally
```

---

## Order Matters -- Silent Wrong-Order Bug

The biggest positional argument gotcha. Passing arguments in the wrong order is not an error. Python just assigns them to the wrong parameters silently.

```python
def create_user(name, age, email):
    print(f"{name}, {age}, {email}")

create_user("Alice", 30, "alice@example.com")   # correct
create_user("alice@example.com", "Alice", 30)   # silently wrong
# name="alice@example.com", age="Alice", email=30
# no error, just wrong data
```

```python
def divide(a, b):
    return a / b

divide(10, 2)    # 5.0
divide(2, 10)    # 0.2  -- silent logic bug if you swapped them
```

This is why keyword-only arguments exist for functions with many parameters of the same type.

---

## Pass by Object Reference -- Mutable Argument Trap

Python does not copy arguments. The function receives a reference to the same object. For mutable objects (list, dict, set), the function can modify the original.

```python
def add_item(lst, item):
    lst.append(item)     # modifies the original object

my_list = [1, 2, 3]
add_item(my_list, 99)
print(my_list)           # [1, 2, 3, 99] -- original modified
```

**Rebinding the local name does NOT affect the caller:**

```python
def replace(lst):
    lst.append(99)    # modifies original -- caller sees this
    lst = [0, 0, 0]  # rebinds LOCAL name only -- caller does NOT see this

my_list = [1, 2, 3]
replace(my_list)
print(my_list)    # [1, 2, 3, 99] -- append happened, rebind did not
```

The function got the reference, mutated through it, then pointed its local variable elsewhere. The caller's variable still points to the original object.

**Immutable objects cannot be modified through the reference:**

```python
def try_modify(x):
    x += 1       # creates new int object, rebinds local x
    return x

n = 5
result = try_modify(n)
print(n)       # 5 -- unchanged, int is immutable
print(result)  # 6
```

**The += trap with mutable vs immutable:**

```python
def foo(lst):
    lst += [99]    # list: calls __iadd__, modifies in place, original affected

def bar(tpl):
    tpl += (99,)   # tuple: creates new tuple, rebinds local name, original unchanged

my_list = [1, 2]
foo(my_list)
print(my_list)    # [1, 2, 99] -- modified!

my_tuple = (1, 2)
bar(my_tuple)
print(my_tuple)   # (1, 2) -- unchanged
```

Same `+=` syntax, completely different behavior depending on mutability.

---

## `self` Is the First Positional Argument

In methods, `self` is a normal positional parameter. It gets filled automatically when you call via an instance, but it is just a positional argument.

```python
class Foo:
    def bar(self, x, y):
        return x + y

f = Foo()
f.bar(1, 2)        # self=f (automatic), x=1, y=2
Foo.bar(f, 1, 2)   # explicit -- same result
```

Forgetting this when calling an unbound method:

```python
Foo.bar(1, 2)
# TypeError: bar() missing 1 required positional argument: 'y'
# self=1, x=2, y is missing -- self consumed the first arg
```

---

## `*args` Absorbs All Remaining Positionals

Once `*args` is in a definition, it collects every extra positional argument. Parameters after `*args` cannot be filled positionally at all.

```python
def foo(x, *args, y):    # y is keyword-only after *args
    pass

foo(1, 2, 3, y=4)    # x=1, args=(2,3), y=4
foo(1, 2, 3, 4)      # TypeError: foo() missing 1 required keyword-only argument: 'y'
                     # 4 was absorbed by args, y never got a value
```

```python
def foo(*args):
    pass

foo(1, 2, 3)     # args=(1,2,3)
foo()            # args=()  -- empty tuple, not an error
```

---

## Unpacking at the Call Site

You can unpack any iterable into positional arguments using `*`:

```python
def foo(x, y, z):
    pass

args = [1, 2, 3]
foo(*args)          # same as foo(1, 2, 3)

foo(*[1, 2], 3)     # same -- mix literal and unpacked
foo(*[1], *[2, 3])  # Python 3.5+ -- multiple unpacking, same result
```

Count must still match:

```python
args = [1, 2]
foo(*args)      # TypeError: missing z
```

**Unpacking a dict with `*` gives keys, not values:**

```python
d = {"x": 1, "y": 2, "z": 3}
foo(*d)           # foo("x", "y", "z") -- keys positionally!
foo(**d)          # foo(x=1, y=2, z=3) -- values as keywords
```

---

## Evaluation Order -- Left to Right

Arguments are evaluated left to right before the call is made. Side effects happen in order.

```python
def foo(a, b, c):
    return a, b, c

i = 0
def next_val():
    global i
    i += 1
    return i

foo(next_val(), next_val(), next_val())   # (1, 2, 3) -- left to right
```

```python
lst = [1, 2, 3]
foo(lst.pop(), lst.pop(), lst.pop())
# lst.pop() called left to right: 3, 2, 1
# foo(3, 2, 1) -- note reverse of original order
```

---

## Type Annotations Don't Enforce

Positional arguments accept any type regardless of annotations. Python doesn't check at runtime.

```python
def add(x: int, y: int) -> int:
    return x + y

add("hello", " world")   # "hello world" -- no error
add([1, 2], [3, 4])      # [1, 2, 3, 4] -- no error
```

Annotations are for type checkers (mypy, pyright) and documentation. Not runtime guards.

---

## Gotchas

**1. None as a valid positional argument -- not an error:**

```python
def foo(x, y):
    return x + y

foo(None, None)   # TypeError: unsupported operand type(s) for +: 'NoneType' and 'NoneType'
                  # Error is inside the function, not at the call
```

`None` is a valid value to pass positionally. The error appears inside the function when you try to use it, not at the call site.

---

**2. Boolean is int -- silent type surprise:**

```python
def foo(count, size):
    return count * size

foo(True, 10)    # 10  -- True == 1
foo(False, 10)   # 0   -- False == 0
```

`bool` is a subclass of `int`. `True` and `False` are valid where integers are expected. No error.

---

**3. Positional argument fills a parameter named same as a keyword:**

```python
def foo(type, id, list):    # shadows built-in names -- bad practice but valid
    pass

foo(int, 42, [1, 2])        # works fine positionally
foo(int, 42, list=[1, 2])   # also works -- 'list' here is param name not built-in
```

---

**4. Wrong count error says "positional" even for keyword fills:**

```python
def foo(x, y, z):
    pass

foo(x=1, y=2)
# TypeError: foo() missing 1 required positional argument: 'z'
# z is described as "positional" even though it could be filled as keyword
```

---

**5. Empty iterable unpacking -- gives zero arguments:**

```python
def foo(x, y):
    pass

args = []
foo(*args)    # TypeError: foo() missing 2 required positional arguments: 'x' and 'y'
             # same as calling foo()
```

---

**6. Unpacking adds to existing positional arguments:**

```python
def foo(x, y, z):
    pass

foo(1, *[2, 3])    # x=1, y=2, z=3
foo(*[1, 2], z=3)  # x=1, y=2, z=3
foo(*[1, 2, 3], z=4)  # TypeError: got multiple values for argument 'z'
```

---

**7. Argument passed both positionally and via unpacking:**

```python
def foo(x, y):
    pass

foo(1, *[2, 3])   # TypeError: too many positional arguments (x=1, then *[2,3] gives y=2, z=3 but z doesn't exist)
```

Wait actually let me reconsider. `foo(1, *[2, 3])` is `foo(1, 2, 3)` which would be TypeError: takes 2 but 3 given.

```python
foo(1, *[2])    # OK -- foo(1, 2)
foo(*[1], *[2]) # OK -- foo(1, 2)  (Python 3.5+)
foo(*[1, 2], *[3])  # TypeError if foo takes only 2 params
```

---

## Summary

```
Positional args matched left-to-right by position
Normal params accept both positional and keyword at call site
Positional must come before keyword at call site -- SyntaxError
Same arg positional + keyword = TypeError (multiple values)
Wrong order is silent -- no error, just wrong data
Mutable args: function can modify the original object
Immutable args: function can't modify, only rebind locally
*args collects remaining positionals into a tuple
Params after *args are keyword-only
*iterable unpacks at call site into positional args
*dict gives keys, **dict gives key=value pairs
Arguments evaluated left to right before the call
Type annotations never enforced at runtime
Boolean (True/False) is valid where int expected -- no error
```