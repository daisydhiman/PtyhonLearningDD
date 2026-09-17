# `functools.wraps`

`functools.wraps` is a decorator used **inside another decorator** to make the wrapper function preserve important metadata and introspection links from the function it wraps.

Typical usage:

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print(f"Calling {function.__name__}")
        return function(*args, **kwargs)

    return wrapper
```

The central mental model is:

```text
Without @wraps:

public name
    |
    v
wrapper function
    |
    +-- metadata describes wrapper
    |
    +-- closure contains original function


With @wraps(original):

public name
    |
    v
wrapper function
    |
    +-- metadata copied from original
    +-- __wrapped__ points to original
    +-- closure still contains original
```

`wraps()` does not remove the wrapper. It makes the wrapper **present itself more accurately as a wrapper around the original function**.

---

# 1. The problem `wraps()` solves

Consider a decorator without `wraps()`:

```python
def trace(function):
    def wrapper(*args, **kwargs):
        print(f"Calling {function.__name__}")
        return function(*args, **kwargs)

    return wrapper
```

Apply it:

```python
@trace
def add(a: int, b: int) -> int:
    """Return the sum of two integers."""
    return a + b
```

The decoration is equivalent to:

```python
def add(a: int, b: int) -> int:
    """Return the sum of two integers."""
    return a + b


add = trace(add)
```

Afterward, `add` points to `wrapper`, not directly to the original function.

```python
print(add.__name__)
print(add.__qualname__)
print(add.__doc__)
print(add.__annotations__)
```

Without `wraps()`, the result is conceptually:

```text
wrapper
trace.<locals>.wrapper
None
{}
```

Why?

Because these attributes belong to the replacement wrapper function:

```text
name add
   |
   v
wrapper PyFunctionObject
```

The original function still exists inside the wrapper’s closure, but ordinary introspection sees the wrapper.

This creates problems for:

- debugging;
    
- tracebacks;
    
- documentation generators;
    
- type-related introspection;
    
- testing tools;
    
- dependency-injection systems;
    
- API frameworks;
    
- `inspect.signature`;
    
- tools that depend on function names or annotations.
    

---

# 2. Correct use of `wraps()`

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print(f"Calling {function.__name__}")
        return function(*args, **kwargs)

    return wrapper
```

Now:

```python
@trace
def add(a: int, b: int) -> int:
    """Return the sum of two integers."""
    return a + b
```

Introspection:

```python
print(add.__name__)
print(add.__qualname__)
print(add.__doc__)
print(add.__annotations__)
```

Output resembles:

```text
add
add
Return the sum of two integers.
{'a': <class 'int'>, 'b': <class 'int'>, 'return': <class 'int'>}
```

The object is still the wrapper:

```python
print(add is add.__wrapped__)
```

Output:

```text
False
```

The wrapper only carries copied metadata and a link back to the original.

---

# 3. What `@wraps(function)` really means

This:

```python
@wraps(function)
def wrapper(*args, **kwargs):
    return function(*args, **kwargs)
```

is approximately:

```python
def wrapper(*args, **kwargs):
    return function(*args, **kwargs)


wrapper = wraps(function)(wrapper)
```

The stages are:

```text
wraps(function)
      |
      v
returns a decorator configured
with the original function
      |
      v
that decorator receives wrapper
      |
      v
updates wrapper metadata
      |
      v
returns wrapper
```

This means `wraps()` is itself a **decorator factory**.

---

# 4. `wraps()` is built on `update_wrapper()`

Conceptually, `wraps()` is essentially:

```python
from functools import partial, update_wrapper


def wraps(
    wrapped,
    assigned=...,
    updated=...,
):
    return partial(
        update_wrapper,
        wrapped=wrapped,
        assigned=assigned,
        updated=updated,
    )
```

The official documentation defines `wraps()` as a convenience form equivalent to a partially configured call to `update_wrapper()`. ([Python documentation](https://docs.python.org/es/3/library/functools.html?utm_source=chatgpt.com "functools — Higher-order functions and operations on callable objects — documentación de Python - 3.14.5"))

Therefore:

```python
@wraps(original)
def wrapper(...):
    ...
```

is broadly equivalent to:

```python
def wrapper(...):
    ...


wrapper = update_wrapper(
    wrapper,
    original,
)
```

The roles are:

```text
wrapped:
    the original function

wrapper:
    the replacement function
```

Be careful with these names because they are easy to reverse.

---

# 5. Exact object relationship

Consider:

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

After:

```python
@trace
def add(a, b):
    return a + b
```

the objects look like:

```text
global name "add"
        |
        v
wrapper function object
+-----------------------------------+
| __name__       = "add"            |
| __qualname__   = "add"            |
| __doc__        = original doc     |
| __annotations__= original hints   |
| __wrapped__ -------------------------\
| __closure__ --------------------\    |
+---------------------------------|----|+
                                  |    |
                                  v    v
                           closure cell
                                  |
                                  v
                         original add function
```

Both the closure and `__wrapped__` may refer to the original function, but they serve different purposes.

```text
Closure cell:
    wrapper uses it to call the original

__wrapped__:
    introspection tools use it to discover the original
```

---

# 6. What metadata is copied

In Python 3.14, the default assigned attributes are represented by:

```python
functools.WRAPPER_ASSIGNMENTS
```

They include:

```text
__module__
__name__
__qualname__
__doc__
__annotations__
__type_params__
```

The wrapper’s `__dict__` is also updated from the wrapped object through `functools.WRAPPER_UPDATES`. The `__type_params__` attribute has been copied by default since Python 3.12. ([Python documentation](https://docs.python.org/es/3/library/functools.html?utm_source=chatgpt.com "functools — Higher-order functions and operations on callable objects — documentación de Python - 3.14.5"))

Inspect them:

```python
import functools

print(functools.WRAPPER_ASSIGNMENTS)
print(functools.WRAPPER_UPDATES)
```

Conceptually:

```text
WRAPPER_ASSIGNMENTS:
    attributes replaced on wrapper

WRAPPER_UPDATES:
    mapping attributes merged into wrapper
```

Usually:

```text
WRAPPER_UPDATES = ('__dict__',)
```

---

# 7. Assignment versus update

These two operations behave differently.

## Assigned attributes

For attributes such as `__name__`:

```python
wrapper.__name__ = wrapped.__name__
```

The wrapper’s previous value is replaced.

Conceptually:

```text
before:

wrapper.__name__ = "wrapper"
wrapped.__name__ = "add"


after:

wrapper.__name__ = "add"
```

## Updated attributes

For `__dict__`, the operation is conceptually:

```python
wrapper.__dict__.update(
    wrapped.__dict__
)
```

The wrapper dictionary object is not replaced. Entries from the original function are merged into it.

Example:

```python
def original():
    pass


original.category = "math"
original.version = 2
```

After wrapping:

```python
print(decorated.category)
print(decorated.version)
```

Those custom function attributes can be available on the wrapper.

---

# 8. `__wrapped__`

One of the most important things `update_wrapper()` adds is:

```python
wrapper.__wrapped__ = wrapped
```

The official documentation states that `__wrapped__` is automatically added and points to the wrapped callable. It is deliberately set so that it points to the immediate wrapped object even when that object already defines its own `__wrapped__`. ([Python documentation](https://docs.python.org/es/3/library/functools.html?utm_source=chatgpt.com "functools — Higher-order functions and operations on callable objects — documentación de Python - 3.14.5"))

Example:

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Tracing")
        return function(*args, **kwargs)

    return wrapper


@trace
def add(a, b):
    return a + b
```

Now:

```python
print(add.__wrapped__)
```

returns the original `add` function object.

You can call it directly:

```python
print(add.__wrapped__(2, 3))
```

Output:

```text
5
```

This bypasses the tracing wrapper.

---

# 9. `__wrapped__` is not a security boundary

Suppose:

```python
@require_admin
def delete_user(user_id):
    ...
```

If `require_admin` uses `wraps()`, then:

```python
delete_user.__wrapped__
```

may expose the undecorated callable.

Therefore, a Python decorator should not be treated as an unbreakable security boundary for code already executing inside the trusted Python process.

Real authorization must also be enforced at trusted system boundaries and data-access layers.

`__wrapped__` is intended for introspection, testing, tooling and controlled unwrapping—not secrecy.

---

# 10. `inspect.signature()` and `wraps()`

Consider:

```python
def trace(function):
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

Without `wraps()`:

```python
@trace
def train(
    model,
    dataset,
    *,
    epochs=10,
    learning_rate=0.001,
):
    pass
```

Inspect:

```python
from inspect import signature

print(signature(train))
```

You may get:

```text
(*args, **kwargs)
```

That is the wrapper’s real code-level signature.

With `@wraps(function)`, introspection normally follows `__wrapped__` and displays the original signature:

```text
(model, dataset, *, epochs=10, learning_rate=0.001)
```

`inspect.signature()` follows wrapper chains by default through its `follow_wrapped=True` behavior. ([Python documentation](https://docs.python.org/3.12/library/inspect.html?utm_source=chatgpt.com "inspect — Inspect live objects — Python 3.12.12 documentation"))

---

# 11. The wrapper’s actual signature has not changed

This is subtle and important.

```python
@wraps(function)
def wrapper(*args, **kwargs):
    ...
```

The wrapper’s actual parameters are still:

```text
*args, **kwargs
```

`wraps()` does not rewrite the wrapper’s code object.

It does not transform:

```python
def wrapper(*args, **kwargs):
```

into:

```python
def wrapper(
    model,
    dataset,
    *,
    epochs=10,
    learning_rate=0.001,
):
```

Instead:

```text
Actual wrapper call implementation:
    *args, **kwargs

Introspection-visible signature:
    normally discovered through __wrapped__
```

You can inspect the wrapper without following the chain:

```python
from inspect import signature

print(
    signature(
        train,
        follow_wrapped=False,
    )
)
```

Output:

```text
(*args, **kwargs)
```

This distinction matters when debugging argument binding.

---

# 12. `wraps()` does not copy the code object

```python
print(decorated.__code__ is decorated.__wrapped__.__code__)
```

Output:

```text
False
```

The wrapper has its own `PyCodeObject`.

```text
wrapper.__code__
    contains wrapper logic

original.__code__
    contains original function logic
```

`wraps()` does not combine or rewrite the bytecode.

It updates metadata on one function object.

---

# 13. `wraps()` does not copy defaults

Suppose:

```python
def original(a, b=10):
    return a + b
```

Wrapper:

```python
from functools import wraps


def decorate(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

After decoration:

```python
decorated = decorate(original)
```

The wrapper’s own defaults belong to its actual parameters:

```python
print(decorated.__defaults__)
```

This is usually:

```text
None
```

because:

```python
def wrapper(*args, **kwargs):
```

has no parameter defaults.

The original defaults remain on:

```python
decorated.__wrapped__.__defaults__
```

The displayed signature may still show `b=10` because inspection follows `__wrapped__`.

---

# 14. `wraps()` does not copy closure state

```python
def make_function(value):
    def original():
        return value

    return original
```

The original function has a closure.

After wrapping:

```text
wrapper closure:
    usually captures original function

original closure:
    captures value
```

Diagram:

```text
wrapper
   |
   v
cell -> original
             |
             v
         cell -> value
```

`wraps()` does not merge the original closure into the wrapper’s closure.

They remain separate function objects with separate closure structures.

---

# 15. `wraps()` does not preserve behavior automatically

This decorator uses `wraps()`:

```python
from functools import wraps


def broken(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return 999

    return wrapper
```

Apply:

```python
@broken
def add(a, b):
    return a + b
```

Now:

```python
print(add(2, 3))
```

Output:

```text
999
```

Yet:

```python
print(add.__name__)
print(add.__doc__)
```

may look like the original function.

`wraps()` preserves metadata, not semantics.

A decorator can still:

- discard arguments;
    
- suppress execution;
    
- return a different type;
    
- swallow exceptions;
    
- call the original several times;
    
- introduce state;
    
- change sync behavior;
    
- break thread safety.
    

---

# 16. `wraps()` can make a dishonest decorator look transparent

Consider:

```python
from functools import wraps


def stringify(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        result = function(*args, **kwargs)
        return str(result)

    return wrapper
```

Original:

```python
@stringify
def add(a: int, b: int) -> int:
    return a + b
```

Metadata says:

```text
return annotation: int
```

Actual result:

```python
result = add(2, 3)

print(result)
print(type(result))
```

Output:

```text
5
<class 'str'>
```

The decorator changed the public contract but copied the original annotation.

Therefore:

> Use `wraps()` automatically for transparent wrappers, but do not blindly copy metadata when the wrapper intentionally changes the public API.

The metadata must describe actual caller-visible behavior.

---

# 17. Decorator stacking and `__wrapped__` chains

```python
from functools import wraps


def first(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("first")
        return function(*args, **kwargs)

    return wrapper


def second(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("second")
        return function(*args, **kwargs)

    return wrapper
```

Apply:

```python
@first
@second
def greet():
    return "Hello"
```

Expansion:

```python
greet = first(
    second(greet)
)
```

Object chain:

```text
public greet
    |
    v
first wrapper
    |
    +-- __wrapped__
            |
            v
       second wrapper
            |
            +-- __wrapped__
                    |
                    v
              original greet
```

Inspect:

```python
print(greet.__wrapped__)
print(greet.__wrapped__.__wrapped__)
```

Each wrapper points to the immediately wrapped callable.

---

# 18. `inspect.unwrap()`

To reach the original object through a chain:

```python
import inspect

original = inspect.unwrap(greet)
```

Conceptually:

```text
current = greet

while current has __wrapped__:
    current = current.__wrapped__

return current
```

This is cleaner than manually writing:

```python
greet.__wrapped__.__wrapped__.__wrapped__
```

It also makes code independent of the number of wrapper layers.

---

# 19. Why `__wrapped__` is set last

Conceptually, `update_wrapper()`:

1. assigns selected metadata;
    
2. updates selected mapping attributes;
    
3. sets `wrapper.__wrapped__`.
    

Setting `__wrapped__` after updating `__dict__` prevents a pre-existing `__wrapped__` entry copied from the original object from replacing the correct immediate-wrapper link.

The intended chain remains:

```text
outer wrapper
    |
    v
immediately wrapped object
```

not some arbitrary object referred to by the wrapped object’s custom dictionary.

---

# 20. `update_wrapper()` directly

You do not have to use decorator syntax.

```python
from functools import update_wrapper


def original(a, b):
    """Add two values."""
    return a + b


def wrapper(*args, **kwargs):
    print("Calling")
    return original(*args, **kwargs)


update_wrapper(wrapper, original)
```

Now:

```python
print(wrapper.__name__)
print(wrapper.__doc__)
print(wrapper.__wrapped__ is original)
```

This is useful when the wrapper is created through a less conventional process.

---

# 21. `wraps()` with custom `assigned`

Signature:

```python
wraps(
    wrapped,
    assigned=WRAPPER_ASSIGNMENTS,
    updated=WRAPPER_UPDATES,
)
```

You can choose which attributes are assigned.

Example:

```python
from functools import wraps


def decorator(function):
    @wraps(
        function,
        assigned=("__name__", "__doc__"),
    )
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

Only the selected assigned attributes are copied through that mechanism.

Be careful: reducing metadata preservation can break tooling.

---

# 22. `wraps()` with `updated=()`

By default, the wrapper’s `__dict__` is updated from the wrapped function.

You can disable that:

```python
from functools import wraps


def decorator(function):
    @wraps(
        function,
        updated=(),
    )
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

Example:

```python
def original():
    pass


original.category = "important"

decorated = decorator(original)
```

With `updated=()`, this custom attribute may not be copied:

```python
hasattr(decorated, "category")
```

Potential result:

```text
False
```

The original remains available through:

```python
decorated.__wrapped__.category
```

---

# 23. Custom wrapper attributes can be overwritten

```python
def original():
    pass


original.category = "original"
```

Decorator:

```python
from functools import wraps


def decorate(function):
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    wrapper.category = "wrapper"

    wrapper = wraps(function)(wrapper)
    return wrapper
```

Because the wrapper dictionary is updated from the original dictionary, a matching original key may overwrite the wrapper’s earlier value:

```text
wrapper.category:
    "original"
```

To ensure a wrapper-specific custom attribute wins, assign it after `wraps()` has updated the wrapper:

```python
def decorate(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    wrapper.category = "wrapper"
    return wrapper
```

Ordering matters.

---

# 24. Missing attributes

`update_wrapper()` ignores assigned or updated attributes that are missing from the wrapped object. However, an `updated` attribute that does not exist on the wrapper itself can still produce `AttributeError`, because Python needs a mapping on the wrapper to update. ([Python documentation](https://docs.python.org/es/3/library/functools.html?utm_source=chatgpt.com "functools — Higher-order functions and operations on callable objects — documentación de Python - 3.14.5"))

Normal Python functions have `__dict__`, so this is usually not a problem.

It matters more when wrapping unusual callable objects.

---

# 25. Callable-object decorators

Suppose a decorator returns an instance rather than a function:

```python
class CallCounter:
    def __init__(self, function):
        self.function = function
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.function(*args, **kwargs)
```

You cannot write:

```python
@wraps(function)
class CallCounter:
    ...
```

in the same way as a nested wrapper function.

Instead, use `update_wrapper()` inside the object initializer:

```python
from functools import update_wrapper


class CallCounter:
    def __init__(self, function):
        self.function = function
        self.count = 0

        update_wrapper(self, function)

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.function(*args, **kwargs)
```

Usage:

```python
@CallCounter
def greet(name):
    """Return a greeting."""
    return f"Hello, {name}"
```

Now the callable object can expose metadata resembling the original function.

The official documentation notes that `update_wrapper()` can be used with callables other than functions. ([Python documentation](https://docs.python.org/es/3/library/functools.html?utm_source=chatgpt.com "functools — Higher-order functions and operations on callable objects — documentación de Python - 3.14.5"))

---

# 26. Callable object method-binding gotcha

A normal wrapper function stored in a class supports descriptor binding automatically.

A callable object does not automatically behave exactly like a function descriptor.

Therefore:

```python
class Example:
    @CallCounter
    def method(self):
        ...
```

may require the decorator object to implement `__get__` correctly for instance method binding.

`update_wrapper()` copies metadata. It does not implement descriptor behavior.

This reinforces the central rule:

> `wraps()` fixes metadata and introspection links, not calling semantics.

---

# 27. Methods and `__qualname__`

```python
class Calculator:
    def add(self, a, b):
        """Add two values."""
        return a + b
```

The method’s qualified name is:

```text
Calculator.add
```

Without `wraps()`:

```text
trace.<locals>.wrapper
```

With `wraps()`:

```text
Calculator.add
```

`__qualname__` is more informative than `__name__` because it includes lexical nesting or class ownership.

```text
__name__:
    add

__qualname__:
    Calculator.add
```

This helps tracebacks, logs and introspection identify where the function was defined.

---

# 28. Async functions

Consider:

```python
async def fetch_data():
    return "data"
```

A bad wrapper:

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling")
        return function(*args, **kwargs)

    return wrapper
```

`wraps()` copies metadata, but `wrapper` is still a normal synchronous function that returns a coroutine object.

It does not become an `async def` function merely because the original is async.

Correct async decorator:

```python
from functools import wraps


def trace_async(function):
    @wraps(function)
    async def wrapper(*args, **kwargs):
        print("Calling")

        result = await function(
            *args,
            **kwargs,
        )

        print("Finished")
        return result

    return wrapper
```

`wraps()` does not preserve execution category automatically. You must construct the correct wrapper type.

---

# 29. Generator functions

Original:

```python
def numbers():
    yield 1
    yield 2
```

Wrapper:

```python
def decorate(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Creating generator")
        return function(*args, **kwargs)

    return wrapper
```

The wrapper is an ordinary function returning a generator object.

`wraps()` does not turn the wrapper’s code into generator bytecode.

To make the wrapper itself a generator:

```python
def decorate(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        for item in function(*args, **kwargs):
            print("Yielding:", item)
            yield item

    return wrapper
```

Again:

```text
metadata preservation:
    wraps()

execution model:
    determined by wrapper code
```

---

# 30. `wraps()` and typing

A transparent decorator should preserve the function’s parameter and return types for static type checkers.

Use `ParamSpec` and `TypeVar`:

```python
from collections.abc import Callable
from functools import wraps
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")


def trace(
    function: Callable[P, R],
) -> Callable[P, R]:
    @wraps(function)
    def wrapper(
        *args: P.args,
        **kwargs: P.kwargs,
    ) -> R:
        print(f"Calling {function.__name__}")
        return function(*args, **kwargs)

    return wrapper
```

Meaning:

```text
Original:
    parameters P
    returns R

Wrapper:
    accepts same P
    returns same R
```

`wraps()` helps runtime introspection.

`ParamSpec` and `TypeVar` help static type checking.

These are separate systems.

---

# 31. `wraps()` does not fix bad type annotations

This is still dishonest:

```python
P = ParamSpec("P")
R = TypeVar("R")


def stringify(
    function: Callable[P, R],
) -> Callable[P, str]:
    @wraps(function)
    def wrapper(
        *args: P.args,
        **kwargs: P.kwargs,
    ) -> str:
        return str(
            function(*args, **kwargs)
        )

    return wrapper
```

`wraps()` copies the original `__annotations__`, which may say the return type is `R`, even though the wrapper returns `str`.

For decorators that change return types, you may need to explicitly replace the wrapper’s runtime annotations after `wraps()`:

```python
wrapper.__annotations__ = {
    **function.__annotations__,
    "return": str,
}
```

Even then, parameter annotations and generic typing need careful design.

---

# 32. Custom `__signature__`

For advanced decorators that intentionally change the public signature, you can construct and assign:

```python
wrapper.__signature__
```

Inspection tools may use this custom signature. Python’s `inspect` documentation describes use of `__signature__` as a CPython implementation detail rather than a universally guaranteed transformation mechanism. ([Python documentation](https://docs.python.org/3.12/library/inspect.html?utm_source=chatgpt.com "inspect — Inspect live objects — Python 3.12.12 documentation"))

This is advanced and easy to make dishonest.

Do not assign a custom signature unless the wrapper genuinely implements that caller-visible interface.

---

# 33. `wraps()` and tracebacks

`wraps()` improves function metadata, but traceback frames still come from actual executed code.

Suppose:

```python
def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

If an error occurs, the traceback may still include a frame named `wrapper` because the wrapper’s code object is executing.

Copied `__name__` does not rewrite:

```python
wrapper.__code__.co_name
```

The code object still knows it was compiled from a function named `wrapper`.

Therefore `wraps()` improves introspection, but does not make the wrapper invisible to every debugging mechanism.

---

# 34. `__name__` versus code-object name

```python
print(decorated.__name__)
print(decorated.__code__.co_name)
```

With `wraps()`, you may see:

```text
original_name
wrapper
```

Why?

```text
decorated.__name__:
    writable function metadata copied by wraps

decorated.__code__.co_name:
    immutable code-object metadata created when
    the wrapper source was compiled
```

`wraps()` updates the function object, not its underlying code object.

---

# 35. `wraps()` and closure inspection

```python
def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

Inspect:

```python
decorated = trace(original)

print(decorated.__code__.co_freevars)
```

Likely includes:

```text
('function',)
```

Cells:

```python
for name, cell in zip(
    decorated.__code__.co_freevars,
    decorated.__closure__,
    strict=True,
):
    print(name, cell.cell_contents)
```

This exposes the original function through the closure.

`wraps()` does not create that closure. Referencing `function` inside `wrapper` creates it.

`wraps()` separately creates `__wrapped__`.

---

# 36. Why both closure and `__wrapped__` are needed

Could introspection simply search the closure?

No.

Closures can contain:

- multiple cells;
    
- configuration;
    
- counters;
    
- locks;
    
- cache dictionaries;
    
- arbitrary unrelated objects.
    

Example:

```python
def retry(attempts):
    def decorator(function):
        lock = create_lock()

        @wraps(function)
        def wrapper(*args, **kwargs):
            ...

        return wrapper

    return decorator
```

Closure cells might contain:

```text
attempts
function
lock
```

There is no universal rule saying which cell is the wrapped callable.

`__wrapped__` provides an explicit standardized link.

---

# 37. Custom attributes example

```python
def original():
    pass


original.route = "/predict"
original.method = "POST"
```

Decorator:

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

After:

```python
decorated = trace(original)

print(decorated.route)
print(decorated.method)
```

These attributes are normally copied through the `__dict__` update.

This can be useful for framework metadata, but also dangerous if wrapper-specific attributes collide with original attributes.

---

# 38. Mutable custom attributes remain shared objects

```python
def original():
    pass


original.tags = ["math", "public"]

decorated = trace(original)
```

The wrapper dictionary receives a reference to the same list.

```python
print(
    decorated.tags
    is original.tags
)
```

Output:

```text
True
```

`update_wrapper()` does not deep-copy custom attribute values.

Mutation:

```python
decorated.tags.append("cached")
```

also changes:

```python
original.tags
```

This follows the normal Python reference model.

---

# 39. Metadata copying is shallow

For:

```python
wrapper.__annotations__ = wrapped.__annotations__
```

or dictionary updates, object references are copied.

Nested mutable data is not cloned.

Mental model:

```text
wrapper metadata field ----\
                            +---> same metadata object
wrapped metadata field ----/
```

Do not assume `wraps()` produces isolated metadata snapshots.

---

# 40. Performance

`@wraps(function)` performs work when the decorator is applied, usually during module import or function-definition execution.

The per-call performance overhead comes mainly from the wrapper function itself:

```text
caller
  |
  v
wrapper Python call
  |
  v
original Python call
```

`wraps()` does not add a separate function call every time the decorated function runs.

Its main runtime-call effect is indirect: it enabled the wrapper object to carry metadata and `__wrapped__`.

The wrapper layer itself causes the extra call overhead.

---

# 41. Simplified implementation model

A simplified version:

```python
def simplified_update_wrapper(
    wrapper,
    wrapped,
    assigned=(
        "__module__",
        "__name__",
        "__qualname__",
        "__doc__",
        "__annotations__",
    ),
    updated=("__dict__",),
):
    for attribute in assigned:
        try:
            value = getattr(
                wrapped,
                attribute,
            )
        except AttributeError:
            pass
        else:
            setattr(
                wrapper,
                attribute,
                value,
            )

    for attribute in updated:
        wrapper_mapping = getattr(
            wrapper,
            attribute,
        )

        wrapped_mapping = getattr(
            wrapped,
            attribute,
            {},
        )

        wrapper_mapping.update(
            wrapped_mapping
        )

    wrapper.__wrapped__ = wrapped

    return wrapper
```

And:

```python
def simplified_wraps(wrapped):
    def decorator(wrapper):
        return simplified_update_wrapper(
            wrapper,
            wrapped,
        )

    return decorator
```

The real implementation supports customizable `assigned` and `updated` collections and current-version metadata details.

---

# 42. Common mistakes

## Mistake 1: decorating the original instead of the wrapper

Correct:

```python
def decorator(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

`wraps(function)` decorates `wrapper`.

---

## Mistake 2: writing `@wraps` without the original

Wrong:

```python
@wraps
def wrapper(...):
    ...
```

`wraps` is a decorator factory and needs the wrapped callable:

```python
@wraps(function)
```

---

## Mistake 3: returning the original accidentally

```python
def decorator(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Tracing")
        return function(*args, **kwargs)

    return function
```

This discards the wrapper.

Correct:

```python
return wrapper
```

---

## Mistake 4: believing metadata means identical behavior

The wrapper remains separate code with potentially different semantics.

---

## Mistake 5: assuming the actual signature changed

The code-level wrapper may still be `(*args, **kwargs)`.

---

## Mistake 6: forgetting async behavior

`wraps()` does not turn `def wrapper` into `async def wrapper`.

---

## Mistake 7: forgetting generator behavior

It does not make an ordinary wrapper a generator function.

---

## Mistake 8: blindly copying annotations after changing the contract

If the wrapper changes input or output types, copied annotations may become false.

---

## Mistake 9: custom attribute collisions

Updating `__dict__` may overwrite wrapper-specific values.

---

## Mistake 10: assuming metadata is deep-copied

Custom mutable attributes can remain shared.

---

## Mistake 11: relying on decorators for secrecy

`__wrapped__` and closure inspection can expose the original callable.

---

## Mistake 12: thinking `wraps()` makes a callable object behave like a method

It does not implement the descriptor protocol.

---

# 43. When to use `wraps()`

Use it for nearly every decorator that:

```text
receives a callable
    |
    v
creates a wrapper callable
    |
    v
returns the wrapper as a replacement
```

Canonical template:

```python
from collections.abc import Callable
from functools import wraps
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")


def decorator(
    function: Callable[P, R],
) -> Callable[P, R]:
    @wraps(function)
    def wrapper(
        *args: P.args,
        **kwargs: P.kwargs,
    ) -> R:
        # Before
        result = function(
            *args,
            **kwargs,
        )
        # After
        return result

    return wrapper
```

This is the standard transparent-decorator structure.

---

# 44. When not to copy all original metadata blindly

Be more careful when the decorator intentionally:

- changes the parameter interface;
    
- injects or removes parameters;
    
- changes the return type;
    
- converts sync to async;
    
- returns a generator instead of a value;
    
- replaces a function with a non-function object;
    
- implements a fundamentally different operation.
    

In those cases, `wraps()` may still be useful for `__wrapped__` and some identity metadata, but annotations, signature or documentation may need to describe the new public contract.

---

# 45. AI/ML relevance

AI/ML libraries and applications frequently use decorators around:

- training functions;
    
- inference functions;
    
- experiment logging;
    
- timing;
    
- caching;
    
- validation;
    
- no-gradient or inference contexts;
    
- retry logic;
    
- device setup;
    
- request tracing.
    

Tools may inspect:

```text
function name
signature
annotations
custom attributes
__wrapped__ chain
```

Without correct metadata preservation, a decorator can make a training or inference function appear to accept only:

```text
(*args, **kwargs)
```

That can disrupt documentation, configuration binding or framework introspection.

But `wraps()` cannot make a semantically incompatible wrapper safe. It only preserves the information you tell it to preserve.

---

# 46. C/C++ comparison

There is no direct C++ equivalent that automatically copies Python-style runtime function metadata.

A C++ higher-order wrapper may preserve type information through templates:

```cpp
template <typename Function>
auto trace(Function function) {
    return [function](auto&&... args)
        -> decltype(auto)
    {
        return function(
            std::forward<decltype(args)>(args)...
        );
    };
}
```

The compiler tracks static types, while Python tools often rely on runtime metadata such as:

```text
__name__
__qualname__
__annotations__
__wrapped__
```

`functools.wraps` is partly needed because Python replaces the public function object dynamically at runtime.

---

# Final internal model

```python
from functools import wraps


def decorator(original):
    @wraps(original)
    def wrapper(*args, **kwargs):
        return original(*args, **kwargs)

    return wrapper
```

Runtime construction:

```text
1. Original function object is created

2. decorator(original) is called

3. wrapper function object is created

4. wrapper closes over original

5. wraps(original) creates a metadata decorator

6. metadata decorator updates wrapper:

       wrapper.__name__
       wrapper.__qualname__
       wrapper.__doc__
       wrapper.__annotations__
       wrapper.__module__
       wrapper.__dict__
       wrapper.__wrapped__

7. decorator returns wrapper

8. original public name is rebound to wrapper
```

Call time:

```text
caller
  |
  v
wrapper
  |
  +-- executes decorator behavior
  |
  +-- retrieves original from closure
  |
  +-- calls original
  |
  v
result
```

The central truth is:

> `functools.wraps` does not make the wrapper become the original function. It keeps the wrapper as a separate callable while copying selected metadata and adding an explicit `__wrapped__` link so humans and tools can correctly discover the function being wrapped.