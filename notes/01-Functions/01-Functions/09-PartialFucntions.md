# `functools.partial` — Partial Function Application

`functools.partial()` creates a new callable by taking an existing callable and **pre-filling some of its arguments**.

```python
from functools import partial
```

Basic syntax:

```python
partial(func, /, *args, **keywords)
```

Example:

```python
def power(base, exponent):
    return base**exponent


square = partial(power, exponent=2)

print(square(5))
print(square(10))
```

Output:

```text
25
100
```

Conceptually:

```text
square(5)

becomes

power(5, exponent=2)
```

The `partial` object remembers:

```text
original callable:
    power

stored arguments:
    exponent=2
```

It does **not** execute `power()` when the partial object is created. It executes the original callable each time the partial object is called. The official definition says stored positional arguments are prepended to new positional arguments, while new keyword arguments extend and override stored keyword arguments. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 1. Why it is called partial application

Suppose a function needs three inputs:

```python
def calculate(a, b, c):
    return a + b * c
```

Its complete application is:

```python
result = calculate(10, 20, 3)
```

Partial application supplies only part of the required information:

```python
calculate_with_c_3 = partial(
    calculate,
    c=3,
)
```

Now:

```python
result = calculate_with_c_3(10, 20)
```

Conceptually:

```text
Original function:

calculate(a, b, c)


Partially applied callable:

calculate_with_c_3(a, b)

where:
    c is permanently supplied as 3
```

“Permanently” here means stored in that partial object. As you will see, a stored keyword can still be overridden by the caller.

---

# 2. `partial()` is a higher-order function

A higher-order function accepts or returns another callable.

`partial()`:

1. receives a callable;
    
2. creates and returns a new callable object.
    

```text
original callable
        |
        v
partial(...)
        |
        v
configured callable object
```

Example:

```python
def greet(greeting, name):
    return f"{greeting}, {name}"


say_hello = partial(greet, "Hello")

print(say_hello("dx"))
```

Output:

```text
Hello, dx
```

Here:

```text
partial() input:
    greet callable

partial() output:
    say_hello callable
```

---

# 3. A partial object is not a normal Python function

```python
from functools import partial


def add(a, b):
    return a + b


add_ten = partial(add, 10)

print(type(add))
print(type(add_ten))
```

Conceptual output:

```text
<class 'function'>
<class 'functools.partial'>
```

Both are callable:

```python
print(callable(add))
print(callable(add_ten))
```

Output:

```text
True
True
```

But a partial object is a dedicated callable object, not a `function` created from a Python `def`.

It generally has no normal function:

```text
__code__
__closure__
__defaults__
```

Instead, it stores its configuration in:

```text
func
args
keywords
```

The official documentation describes partial objects as callable, weak-referenceable objects that can have custom attributes, while also noting that they do not automatically receive normal `__name__` and `__doc__` attributes. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 4. Core call-merging algorithm

Without Python 3.14 placeholders, the behavior is approximately:

```python
def simplified_partial(
    func,
    /,
    *stored_args,
    **stored_keywords,
):
    def new_callable(
        *call_args,
        **call_keywords,
    ):
        final_args = (
            *stored_args,
            *call_args,
        )

        final_keywords = (
            stored_keywords
            | call_keywords
        )

        return func(
            *final_args,
            **final_keywords,
        )

    return new_callable
```

This is only a semantic model. Real `functools.partial` returns an optimized partial object rather than a nested Python function. The argument-merging rules match the documented behavior. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 5. Stored positional arguments come first

```python
def show(a, b, c, d):
    return a, b, c, d


configured = partial(
    show,
    10,
    20,
)
```

Call:

```python
print(configured(30, 40))
```

The final call becomes:

```python
show(10, 20, 30, 40)
```

Output:

```text
(10, 20, 30, 40)
```

Diagram:

```text
Stored positional arguments:
    10, 20

New positional arguments:
    30, 40

Final positional stream:
    10, 20, 30, 40
```

Without `Placeholder`, partial positional arguments bind from the **left-hand side** of the original function signature.

---

# 6. Stored keyword arguments can be overridden

```python
def connect(
    host,
    port,
    *,
    timeout=5,
    secure=False,
):
    return host, port, timeout, secure
```

Create:

```python
local_connection = partial(
    connect,
    "localhost",
    8080,
    timeout=10,
    secure=True,
)
```

Normal call:

```python
print(local_connection())
```

Output:

```text
('localhost', 8080, 10, True)
```

Override stored values:

```python
print(
    local_connection(
        timeout=30,
        secure=False,
    )
)
```

Output:

```text
('localhost', 8080, 30, False)
```

Keyword merging follows:

```text
stored keywords
        |
        v
updated by call-time keywords
        |
        v
final keyword dictionary
```

Conceptually:

```python
final_keywords = stored_keywords | call_keywords
```

Values from `call_keywords` win when the same key appears in both. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 7. `partial()` does not lock keyword arguments

This can be surprising.

```python
def generate_report(data, *, format="text"):
    return format


json_report = partial(
    generate_report,
    format="json",
)
```

A caller can still do:

```python
print(
    json_report(
        [],
        format="xml",
    )
)
```

Output:

```text
xml
```

Therefore:

```text
partial(..., option=value)

means:
    provide this keyword by default

not:
    make this keyword impossible to change
```

To force a value, use an explicit wrapper:

```python
def json_report(data, **kwargs):
    kwargs["format"] = "json"
    return generate_report(
        data,
        **kwargs,
    )
```

Or design the public API so the option is not exposed.

---

# 8. Duplicate argument binding can still occur

Consider:

```python
def calculate(a, b):
    return a + b
```

Create:

```python
configured = partial(
    calculate,
    b=20,
)
```

This is valid:

```python
configured(10)
```

It becomes:

```python
calculate(10, b=20)
```

But this is invalid:

```python
configured(10, 30)
```

The final call becomes conceptually:

```python
calculate(
    10,
    30,
    b=20,
)
```

Parameter `b` receives:

```text
30
    positionally

20
    by keyword
```

Result:

```text
TypeError:
got multiple values for argument 'b'
```

`partial()` combines arguments; the original callable’s normal argument-binding rules are then applied.

---

# 9. Argument validity is often checked only at call time

```python
def add(a, b):
    return a + b
```

You can often create an incompatible partial object:

```python
broken = partial(add, 1, 2, 3)
```

Creating it does not necessarily bind and validate the complete signature.

The error appears when called:

```python
broken()
```

Conceptually:

```python
add(1, 2, 3)
```

Result:

```text
TypeError
```

`partial()` verifies that its first argument is callable, but most detailed signature compatibility is left to the eventual call.

---

# 10. Partial application versus default arguments

## Default parameter

```python
def power(base, exponent=2):
    return base**exponent
```

Usage:

```python
power(5)
power(5, 3)
```

The default is part of the function’s own API.

## Partial application

```python
def power(base, exponent):
    return base**exponent


square = partial(
    power,
    exponent=2,
)
```

Usage:

```python
square(5)
```

The original function remains unchanged:

```python
power(5, 3)
```

Comparison:

```text
Default argument:
    defined inside the original function signature

partial:
    creates an externally configured callable
    without changing the original function
```

Use defaults when a value is the natural default for all callers.

Use partial when one particular caller, component or workflow needs a specialized configuration.

---

# 11. Partial application is not currying

These concepts are related but different.

## Partial application

Starting with:

```text
f(a, b, c)
```

you create:

```text
g(b, c) = f(10, b, c)
```

Python:

```python
g = partial(f, 10)
```

## Currying

Currying transforms:

```text
f(a, b, c)
```

into:

```text
f(a)(b)(c)
```

Example:

```python
def curried_add(a):
    def with_b(b):
        def with_c(c):
            return a + b + c

        return with_c

    return with_b
```

Usage:

```python
result = curried_add(1)(2)(3)
```

`partial()` does not automatically transform a function into this chain.

---

# 12. `partial()` versus lambda

These may produce similar behavior:

```python
square_lambda = lambda value: power(
    value,
    2,
)
```

```python
square_partial = partial(
    power,
    exponent=2,
)
```

## Lambda

Can perform arbitrary expression logic:

```python
lambda value: power(
    abs(value),
    2,
)
```

Can reorder arguments:

```python
lambda a, b: function(b, a)
```

Can transform inputs before forwarding.

## Partial

Only pre-supplies arguments:

```python
partial(function, fixed_argument)
```

It communicates:

```text
This callable is the original operation
with part of its configuration already supplied.
```

Use `partial()` when you are merely fixing arguments.

Use lambda when you need:

- argument reordering;
    
- input transformation;
    
- conditional logic;
    
- result transformation;
    
- custom adaptation.
    

---

# 13. `partial()` versus closures

Closure:

```python
def make_power(exponent):
    def power(base):
        return base**exponent

    return power
```

Partial:

```python
def power(base, exponent):
    return base**exponent


square = partial(
    power,
    exponent=2,
)
```

Comparison:

```text
Closure:
    can contain arbitrary logic
    can hold mutable hidden state
    captures cell variables
    returns a Python function

Partial:
    only pre-fills arguments
    stores func, args and keywords
    returns a functools.partial object
    often easier to inspect structurally
```

A partial is preferable when a closure would merely forward arguments:

```python
def make_square():
    def square(value):
        return power(value, 2)

    return square
```

The extra nested function is unnecessary.

---

# 14. Python 3.14 `Placeholder`

Before Python 3.14, stored positional arguments always filled the leftmost positions.

Suppose:

```python
pow(base, exponent)
```

This:

```python
partial(pow, 2)
```

creates a function computing:

```text
2 ** exponent
```

It does not create a square function.

Python 3.14 introduced `functools.Placeholder`, which reserves holes in stored positional arguments. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

```python
from functools import (
    partial,
    Placeholder,
)
```

Now:

```python
square = partial(
    pow,
    Placeholder,
    2,
)

print(square(5))
```

Output:

```text
25
```

Final call:

```python
pow(5, 2)
```

---

# 15. Aliasing `Placeholder` as `_`

A common style is:

```python
from functools import (
    partial,
    Placeholder as _,
)
```

Then:

```python
square = partial(
    pow,
    _,
    2,
)
```

The underscore has no special language meaning here.

It is just a local variable referring to the singleton `Placeholder` object:

```text
_ ---> functools.Placeholder
```

This feature requires Python 3.14 or newer. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 16. Multiple placeholders

```python
from functools import (
    partial,
    Placeholder as _,
)


def combine(a, b, c, d):
    return a, b, c, d
```

Create:

```python
configured = partial(
    combine,
    _,
    20,
    _,
    40,
)
```

Call:

```python
print(
    configured(
        10,
        30,
    )
)
```

Output:

```text
(10, 20, 30, 40)
```

Binding:

```text
Stored layout:

Placeholder, 20, Placeholder, 40


Call-time positional arguments:

10, 30


Fill placeholders first:

10, 20, 30, 40
```

---

# 17. All placeholders must be supplied

```python
configured = partial(
    combine,
    _,
    20,
    _,
    40,
)
```

This supplies only one value:

```python
configured(10)
```

But there are two placeholders.

Result:

```text
TypeError
```

All stored positional placeholders must be filled when the partial object is called. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 18. Extra positional arguments come afterward

```python
def show(*values):
    return values


configured = partial(
    show,
    _,
    20,
)
```

Call:

```python
print(
    configured(
        10,
        30,
        40,
    )
)
```

Binding:

```text
10 fills Placeholder

stored 20 remains

extra 30 and 40 are appended
```

Final call:

```python
show(
    10,
    20,
    30,
    40,
)
```

Result:

```text
(10, 20, 30, 40)
```

The implementation fills all placeholders first and appends any remaining call-time positional arguments. ([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

---

# 19. Placeholder cannot be used as a keyword value

Invalid:

```python
configured = partial(
    function,
    option=Placeholder,
)
```

This raises `TypeError`.

`Placeholder` is specifically for reserving positional positions; it cannot reserve keyword arguments. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

For a missing keyword argument, simply do not pre-fill it:

```python
configured = partial(
    function,
    fixed_option=True,
)
```

The caller can supply other keywords normally.

---

# 20. Trailing placeholders

Current CPython 3.14 rejects a trailing placeholder:

```python
partial(
    function,
    10,
    Placeholder,
)
```

A trailing hole would not fix a later positional value and would provide little benefit over leaving that argument for call time. The current CPython implementation checks for and rejects trailing placeholders. ([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

This is valid because the placeholder is followed by a stored value:

```python
partial(
    function,
    Placeholder,
    20,
)
```

---

# 21. Applying `partial()` to another partial

```python
def calculate(a, b, c):
    return a + b + c


first = partial(
    calculate,
    10,
)

second = partial(
    first,
    20,
)
```

Calling:

```python
print(second(30))
```

is equivalent to:

```python
calculate(10, 20, 30)
```

Result:

```text
60
```

Conceptually:

```text
first:
    calculate(10, ...)

second:
    first(20, ...)

combined:
    calculate(10, 20, ...)
```

Current CPython can merge nested partial configurations internally rather than always retaining a long chain of wrapper objects. ([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

---

# 22. Nested partials with placeholders

Python 3.14 allows a later partial to fill an earlier partial’s placeholders.

```python
from functools import (
    partial,
    Placeholder as _,
)


def format_record(
    name,
    age,
    country,
):
    return (
        name,
        age,
        country,
    )
```

First:

```python
record_factory = partial(
    format_record,
    _,
    _,
    "India",
)
```

Then specialize the age:

```python
adult_record = partial(
    record_factory,
    _,
    18,
)
```

Now:

```python
print(
    adult_record("Aman")
)
```

Output:

```text
('Aman', 18, 'India')
```

When partial is applied to another partial, new positional arguments fill existing placeholders first. Supplying another `Placeholder` retains a hole for a later call. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 23. Positional-only parameters

```python
def divide(
    numerator,
    denominator,
    /,
):
    return numerator / denominator
```

You cannot write:

```python
partial(
    divide,
    numerator=10,
)
```

because `numerator` is positional-only.

Use positional storage:

```python
divide_ten_by = partial(
    divide,
    10,
)

print(divide_ten_by(2))
```

Output:

```text
5.0
```

Python 3.14 placeholders allow fixing a later positional-only argument:

```python
divide_by_ten = partial(
    divide,
    Placeholder,
    10,
)

print(divide_by_ten(50))
```

Output:

```text
5.0
```

This is one of the strongest reasons `Placeholder` was added.

---

# 24. Keyword-only parameters

```python
def train(
    model,
    dataset,
    *,
    epochs,
    learning_rate,
):
    return (
        model,
        dataset,
        epochs,
        learning_rate,
    )
```

Create a configured training callable:

```python
train_standard = partial(
    train,
    epochs=20,
    learning_rate=0.001,
)
```

Call:

```python
train_standard(
    model,
    dataset,
)
```

Keyword-only arguments are naturally suited to partial application because they clearly represent configuration.

Remember that callers can override them:

```python
train_standard(
    model,
    dataset,
    epochs=50,
)
```

---

# 25. Interaction with `*args`

```python
def show(prefix, *values):
    return prefix, values
```

Create:

```python
show_data = partial(
    show,
    "DATA",
    10,
    20,
)
```

Call:

```python
print(
    show_data(
        30,
        40,
    )
)
```

Final call:

```python
show(
    "DATA",
    10,
    20,
    30,
    40,
)
```

Result:

```text
('DATA', (10, 20, 30, 40))
```

Stored and call-time positional arguments form one positional stream.

---

# 26. Interaction with `**kwargs`

```python
def show(**options):
    return options
```

Create:

```python
configured = partial(
    show,
    mode="fast",
    retries=3,
)
```

Call:

```python
print(
    configured(
        retries=5,
        verbose=True,
    )
)
```

Result:

```python
{
    "mode": "fast",
    "retries": 5,
    "verbose": True,
}
```

Call-time keyword values override matching stored values; new keyword names are added. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 27. Introspection attributes

Every partial object exposes three central read-only attributes:

```text
func
args
keywords
```

Example:

```python
def power(base, exponent):
    return base**exponent


square = partial(
    power,
    exponent=2,
)
```

Inspect:

```python
print(square.func)
print(square.args)
print(square.keywords)
```

Conceptual output:

```text
<function power at ...>
()
{'exponent': 2}
```

Meaning:

```text
square.func:
    original callable

square.args:
    stored positional argument tuple

square.keywords:
    stored keyword argument dictionary
```

These attributes are officially documented as read-only. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 28. Read-only attribute does not mean deeply immutable

This is invalid:

```python
square.keywords = {
    "exponent": 3,
}
```

Result:

```text
AttributeError:
readonly attribute
```

However, `keywords` itself is a dictionary:

```python
square.keywords["exponent"] = 3
```

Now:

```python
print(square(5))
```

Output:

```text
125
```

The attribute cannot be rebound, but the dictionary it refers to can be mutated.

Likewise:

```text
partial.args
```

is a tuple, so the tuple cannot be modified, but it may contain mutable objects.

---

# 29. Stored objects are references, not copies

```python
def process(config, value):
    return (
        value
        * config["scale"]
    )


config = {
    "scale": 2,
}

configured = partial(
    process,
    config,
)
```

Call:

```python
print(configured(10))
```

Output:

```text
20
```

Mutate the stored dictionary:

```python
config["scale"] = 5

print(configured(10))
```

Output:

```text
50
```

Reference structure:

```text
name config ----------\
                       +---> same dictionary
partial.args[0] ------/
```

`partial()` stores object references. It does not deep-copy arguments.

---

# 30. Rebinding the external name does not replace the stored object

```python
config = {
    "scale": 2,
}

configured = partial(
    process,
    config,
)
```

Now rebind:

```python
config = {
    "scale": 100,
}
```

The partial still refers to the original dictionary:

```python
print(configured(10))
```

Output:

```text
20
```

Diagram:

```text
Before rebinding:

config --------\
                +---> dictionary A
partial -------/


After rebinding:

config ------------> dictionary B

partial -----------> dictionary A
```

Mutation affects the stored object; rebinding the external name does not.

---

# 31. Object lifetime and memory retention

A partial object retains references to:

```text
its underlying callable
stored positional objects
stored keyword objects
custom attributes
```

In CPython’s implementation, the partial structure directly stores references for the function, argument tuple, keyword dictionary and optional instance dictionary. ([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

Example:

```python
configured = partial(
    process_dataset,
    huge_dataset,
    large_model,
)
```

Even after:

```python
del huge_dataset
del large_model
```

those objects may remain alive because `configured` still references them.

```text
configured
   |
   +-- args -> huge dataset
   |
   +-- args -> large model
```

This is particularly important with:

- large datasets;
    
- models;
    
- open resources;
    
- GPU-related objects;
    
- database clients.
    

---

# 32. Partial objects do not automatically get useful names

```python
def power(base, exponent):
    """Raise base to exponent."""
    return base**exponent


square = partial(
    power,
    exponent=2,
)
```

A partial object does not automatically receive function-style `__name__` and `__doc__` values. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

You can add attributes:

```python
square.__name__ = "square"
square.__doc__ = (
    "Return the square of a value."
)
```

Partial objects support custom attributes:

```python
square.category = "math"
```

Because these are normal object attributes, they are conventions rather than automatically generated function metadata.

---

# 33. Using `update_wrapper()` on a partial

You can copy metadata:

```python
from functools import (
    partial,
    update_wrapper,
)


configured = partial(
    power,
    exponent=2,
)

update_wrapper(
    configured,
    power,
)
```

This adds metadata such as:

```text
__name__
__doc__
__annotations__
__wrapped__
```

But there is a gotcha:

```text
__wrapped__ ---> original power
```

Tools such as `inspect.signature()` may follow `__wrapped__` and display the original complete signature rather than the reduced partial signature.

For a public specialized callable, it can be better to assign a meaningful name and documentation manually or define a real wrapper function.

---

# 34. Signature inspection

```python
from inspect import signature


def connect(
    host,
    port,
    *,
    timeout=5,
):
    pass


local = partial(
    connect,
    "localhost",
    8080,
)
```

Inspection can normally derive a reduced callable signature:

```python
print(
    signature(local)
)
```

Conceptually:

```text
(*, timeout=5)
```

The partial object itself has no Python function code object with that signature. `inspect` derives the remaining interface by analyzing:

```text
underlying callable
stored positional arguments
stored keyword arguments
```

Complex callables, custom descriptors and placeholder-heavy configurations can make signature inference more complicated.

---

# 35. Partial objects can have custom attributes

```python
configured = partial(
    process,
    mode="fast",
)

configured.description = (
    "Fast processing mode"
)

configured.version = 2
```

Inspect:

```python
print(configured.__dict__)
```

Possible output:

```python
{
    "description": "Fast processing mode",
    "version": 2,
}
```

The official documentation confirms that partial objects can have attributes and support weak references. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 36. Partial objects can be pickled

Support for pickling partial objects was added in Python 3.1. ([Python documentation](https://docs.python.org/3/whatsnew/3.1.html "What’s New In Python 3.1 — Python 3.14.6 documentation"))

Example:

```python
import pickle
from functools import partial


def power(base, exponent):
    return base**exponent


square = partial(
    power,
    exponent=2,
)

serialized = pickle.dumps(square)
restored = pickle.loads(serialized)

print(restored(5))
```

Output:

```text
25
```

This works only when the complete stored state is pickleable:

```text
wrapped callable
stored positional arguments
stored keyword arguments
custom partial attributes
```

A top-level named function is usually pickleable by reference.

A lambda or local nested function usually is not reliably pickleable with standard `pickle`:

```python
square = partial(
    lambda value, exponent: (
        value**exponent
    ),
    exponent=2,
)
```

Wrapping an unpickleable callable in `partial()` does not make it pickleable.

---

# 37. Useful for multiprocessing

Because suitable partial objects can be pickled, they are often useful for passing configured callables to worker processes:

```python
def transform(
    value,
    *,
    scale,
    offset,
):
    return value * scale + offset


configured_transform = partial(
    transform,
    scale=2,
    offset=5,
)
```

A worker can receive `configured_transform` if:

- `transform` is importable and pickleable;
    
- all stored values are pickleable;
    
- the surrounding multiprocessing setup supports it.
    

Use top-level named functions for the most reliable process-worker behavior.

---

# 38. Exceptions are not changed

```python
def divide(a, b):
    return a / b


divide_by_zero = partial(
    divide,
    b=0,
)
```

Calling:

```python
divide_by_zero(10)
```

raises:

```text
ZeroDivisionError
```

`partial()` does not catch, transform or suppress exceptions.

Flow:

```text
caller
  |
  v
partial object
  |
  v
underlying function
  |
  v
exception
  |
  v
propagates to caller
```

---

# 39. Partial does not memoize results

This distinction is important after learning `lru_cache`.

```python
calls = 0


def expensive(value):
    global calls
    calls += 1
    return value * 2


configured = partial(
    expensive,
    10,
)
```

Calls:

```python
configured()
configured()
configured()
```

The original function runs three times:

```text
calls == 3
```

`partial()` remembers arguments.

`lru_cache()` remembers results.

```text
partial:
    stored arguments -> call function every time

lru_cache:
    argument key -> reuse stored result when available
```

They can be combined:

```python
from functools import (
    lru_cache,
    partial,
)


@lru_cache
def expensive(a, b):
    return compute(a, b)


configured = partial(
    expensive,
    b=10,
)
```

---

# 40. Side effects still occur every call

```python
def log_message(prefix, message):
    print(prefix, message)


log_error = partial(
    log_message,
    "ERROR:",
)
```

Every call performs the side effect:

```python
log_error("File missing")
log_error("Connection lost")
```

`partial()` only adapts arguments. It does not delay calls beyond normal invocation and does not suppress repeated execution.

---

# 41. Partial with classes

Classes are callable:

```python
class Record:
    def __init__(
        self,
        name,
        *,
        active,
    ):
        self.name = name
        self.active = active
```

Create a configured factory:

```python
make_active_record = partial(
    Record,
    active=True,
)
```

Usage:

```python
record = make_active_record(
    "Aman"
)

print(record.name)
print(record.active)
```

Output:

```text
Aman
True
```

Conceptually:

```python
make_active_record("Aman")

becomes

Record(
    "Aman",
    active=True,
)
```

`partial()` accepts any callable, not just Python function objects. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 42. Partial with callable objects

```python
class Transformer:
    def __call__(
        self,
        value,
        *,
        scale,
    ):
        return value * scale
```

Usage:

```python
transformer = Transformer()

double = partial(
    transformer,
    scale=2,
)

print(double(10))
```

Output:

```text
20
```

The stored `func` is the `Transformer` instance.

```text
partial.func ---> transformer object
```

Calling the partial eventually invokes:

```python
transformer(
    10,
    scale=2,
)
```

---

# 43. Partial with `map()`

Suppose:

```python
def power(base, exponent):
    return base**exponent
```

Create:

```python
cube = partial(
    power,
    exponent=3,
)
```

Use:

```python
numbers = [1, 2, 3, 4]

results = map(
    cube,
    numbers,
)

print(list(results))
```

Output:

```text
[1, 8, 27, 64]
```

This is cleaner than:

```python
map(
    lambda value: power(
        value,
        exponent=3,
    ),
    numbers,
)
```

when all you need is argument pre-filling.

---

# 44. Partial with `filter()`

```python
def at_least(
    value,
    *,
    minimum,
):
    return value >= minimum
```

Create:

```python
at_least_ten = partial(
    at_least,
    minimum=10,
)
```

Use:

```python
values = [3, 10, 15, 7, 20]

result = filter(
    at_least_ten,
    values,
)

print(list(result))
```

Output:

```text
[10, 15, 20]
```

---

# 45. Partial with sorting keys

```python
def adjusted_score(
    student,
    *,
    penalty,
):
    return (
        student["score"]
        - penalty
        * student["late"]
    )
```

Create:

```python
key_with_penalty = partial(
    adjusted_score,
    penalty=2,
)
```

Use:

```python
ordered = sorted(
    students,
    key=key_with_penalty,
    reverse=True,
)
```

The sorting system expects a one-argument key function. Partial adapts a configurable multi-argument function into that one-argument interface.

---

# 46. Partial with callbacks

Suppose an event system expects:

```text
callback(event)
```

But your function requires configuration:

```python
def handle_event(
    event,
    *,
    category,
    verbose,
):
    ...
```

Create:

```python
error_handler = partial(
    handle_event,
    category="error",
    verbose=True,
)
```

Register:

```python
register_callback(
    error_handler
)
```

Later, the framework calls:

```python
error_handler(event)
```

which becomes:

```python
handle_event(
    event,
    category="error",
    verbose=True,
)
```

---

# 47. Methods: `partialmethod`

For class method definitions, Python provides:

```python
from functools import partialmethod
```

Example:

```python
class Switch:
    def __init__(self):
        self.state = False

    def set_state(
        self,
        state,
    ):
        self.state = bool(state)

    turn_on = partialmethod(
        set_state,
        True,
    )

    turn_off = partialmethod(
        set_state,
        False,
    )
```

Usage:

```python
switch = Switch()

switch.turn_on()
print(switch.state)

switch.turn_off()
print(switch.state)
```

Output:

```text
True
False
```

The effective calls are:

```python
Switch.set_state(
    switch,
    True,
)
```

and:

```python
Switch.set_state(
    switch,
    False,
)
```

`partialmethod` is explicitly designed for method definitions and handles descriptor binding so that `self` is inserted before the stored arguments. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 48. Why not always use ordinary `partial` for methods?

Python 3.14 changed `functools.partial` so that it is now a method descriptor when stored on a class. Python 3.13 emitted a `FutureWarning` for the upcoming behavior change. ([Python documentation](https://docs.python.org/3/whatsnew/3.13.html "What’s New In Python 3.13 — Python 3.14.6 documentation"))

Current CPython 3.14 binds an instance to the partial object through its descriptor’s `__get__`. The partial then follows its normal rule of placing stored positional arguments before new call-time positional arguments. ([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

That means ordering can differ from `partialmethod`.

Conceptually, a class-level partial can lead to:

```text
underlying_func(
    *stored_args,
    instance,
    *new_args
)
```

Whereas `partialmethod` is designed to produce:

```text
underlying_method(
    instance,
    *stored_args,
    *new_args
)
```

For normal method specialization, use `partialmethod` because its intention and binding order are explicit.

---

# 49. Preserving old static class-attribute behavior

Before Python 3.14, a partial object stored in a class did not automatically bind like a method.

To preserve that static behavior in Python 3.14, wrap it in `staticmethod()`:

```python
class Converter:
    convert = staticmethod(
        partial(
            transform,
            mode="fast",
        )
    )
```

Python’s 3.14 migration notes explicitly recommend `staticmethod()` when the previous non-binding behavior is desired. ([Python documentation](https://docs.python.org/3/whatsnew/3.14.html "What’s new in Python 3.14 — Python 3.14.6 documentation"))

---

# 50. `partialmethod` and descriptors

`partialmethod` can work with descriptor objects such as:

```text
normal functions
classmethod
staticmethod
abstractmethod
another partialmethod
```

When the wrapped object is a descriptor, `partialmethod` delegates binding to that object’s `__get__`. When it wraps a non-descriptor callable, it dynamically creates bound-method behavior and inserts `self` before stored arguments. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

This makes it more appropriate than manually guessing method-binding behavior.

---

# 51. Async functions

```python
async def fetch(
    url,
    *,
    timeout,
):
    ...
```

Create:

```python
fetch_quickly = partial(
    fetch,
    timeout=2,
)
```

Call in async code:

```python
result = await fetch_quickly(
    url
)
```

The partial object itself is an ordinary callable.

Calling it invokes the async function, which returns a coroutine object:

```text
fetch_quickly(url)
        |
        v
fetch(url, timeout=2)
        |
        v
coroutine object
```

The coroutine must still be awaited.

Partial application does not convert async execution into synchronous execution.

---

# 52. Generator functions

```python
def generate(
    start,
    stop,
    *,
    step,
):
    current = start

    while current < stop:
        yield current
        current += step
```

Create:

```python
generate_evens = partial(
    generate,
    step=2,
)
```

Call:

```python
generator = generate_evens(
    0,
    10,
)

print(list(generator))
```

Output:

```text
[0, 2, 4, 6, 8]
```

Each partial call invokes the generator function and creates a new generator object.

Unlike `lru_cache`, partial does not store and reuse an already-consumed generator.

---

# 53. Typing a partial

Suppose:

```python
from collections.abc import Callable
from functools import partial


def power(
    base: float,
    exponent: float,
) -> float:
    return base**exponent
```

You can express the intended specialized interface:

```python
square: Callable[[float], float]

square = partial(
    power,
    exponent=2,
)
```

Static type-checker support for complex partial signatures can vary, especially with:

- overloaded functions;
    
- positional-only arguments;
    
- `Placeholder`;
    
- nested partials;
    
- callables with `ParamSpec`;
    
- generic callable objects.
    

For an important public API, a named wrapper can provide a clearer type signature:

```python
def square(value: float) -> float:
    return power(
        value,
        exponent=2,
    )
```

---

# 54. Partial and decorators

`partial()` is useful for creating decorator factories.

In fact, `functools.wraps()` is conceptually implemented by returning a partially configured `update_wrapper()` call:

```python
wraps(wrapped)
```

approximately creates:

```python
partial(
    update_wrapper,
    wrapped=wrapped,
    assigned=...,
    updated=...,
)
```

This is why:

```python
@wraps(original)
def wrapper(...):
    ...
```

works as a decorator. `wraps(original)` returns a configured callable that is ready to receive `wrapper`.

---

# 55. Partial arguments are evaluated at creation time

```python
def calculate(value, multiplier):
    return value * multiplier
```

```python
def get_multiplier():
    print("Getting multiplier")
    return 3
```

Create:

```python
configured = partial(
    calculate,
    multiplier=get_multiplier(),
)
```

Output immediately:

```text
Getting multiplier
```

The original `calculate` function was not called, but the argument expression:

```python
get_multiplier()
```

was evaluated before `partial()` received it.

General Python rule:

```text
evaluate arguments first
then call partial()
```

---

# 56. Partial creation versus execution

```python
def expensive(value):
    print("Expensive body")
    return value * 2
```

Create:

```python
configured = partial(
    expensive,
    10,
)
```

Nothing is printed.

Call:

```python
configured()
```

Now output appears:

```text
Expensive body
```

Timeline:

```text
partial creation:
    evaluate stored argument expressions
    store callable and arguments
    do not run underlying function

partial invocation:
    merge arguments
    call underlying function
```

---

# 57. Partial objects have identity

```python
first = partial(
    power,
    exponent=2,
)

second = partial(
    power,
    exponent=2,
)
```

Even though their configurations look identical:

```python
print(first is second)
print(first == second)
```

They are separate objects and ordinary equality does not compare their configurations structurally.

Conceptually:

```text
first  ---> partial object A
second ---> partial object B
```

Compare configuration explicitly when necessary:

```python
same_configuration = (
    first.func is second.func
    and first.args
    == second.args
    and first.keywords
    == second.keywords
)
```

---

# 58. Weak references

Partial objects support weak references. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

```python
import weakref


configured = partial(
    power,
    exponent=2,
)

reference = weakref.ref(
    configured
)

print(reference() is configured)
```

Output:

```text
True
```

Weak references do not keep the partial object alive.

This matters in registries or caches where the registry should not own the callable’s lifetime.

---

# 59. CPython internal object model

Current CPython 3.14 implements a partial as a dedicated extension object with fields conceptually like:

```c
typedef struct {
    PyObject_HEAD

    PyObject *fn;
    PyObject *args;
    PyObject *kw;
    PyObject *dict;
    PyObject *weakreflist;

    PyObject *placeholder;
    Py_ssize_t phcount;

    vectorcallfunc vectorcall;
} partialobject;
```

The actual source stores:

```text
fn:
    underlying callable

args:
    stored positional tuple

kw:
    stored keyword dictionary

dict:
    custom attributes

weakreflist:
    weak-reference support

placeholder and phcount:
    Python 3.14 placeholder handling

vectorcall:
    optimized calling path
```

([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

---

# 60. Simplified CPython call path

Without placeholders:

```text
partial_object(call_args, call_kwargs)
        |
        v
stored args + call args
        |
        v
stored keywords updated by call keywords
        |
        v
invoke stored function
```

With placeholders:

```text
partial_object(call_args)
        |
        v
verify enough positional values
        |
        v
fill each stored Placeholder
        |
        v
append extra positional values
        |
        v
merge keywords
        |
        v
invoke stored function
```

Current CPython uses vectorcall fast paths when possible and falls back to a more general call path when keyword merging or other conditions require it. ([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

---

# 61. Partial versus Python wrapper call overhead

Closure wrapper:

```python
def make_square():
    def square(value):
        return power(
            value,
            exponent=2,
        )

    return square
```

Call path:

```text
caller
  |
  v
Python wrapper function
  |
  v
power function
```

Partial:

```python
square = partial(
    power,
    exponent=2,
)
```

In CPython, partial is a dedicated C-level callable and can use vectorcall rather than executing a Python wrapper body. ([GitHub](https://raw.githubusercontent.com/python/cpython/v3.14.6/Modules/_functoolsmodule.c "raw.githubusercontent.com"))

This may reduce some adaptation overhead, but it does not remove the underlying function call.

Do not choose partial only for micro-performance. Choose it primarily for clarity, then profile if the call is on a genuinely hot path.

---

# 62. AI/ML use: configurable preprocessing

```python
def normalize(
    values,
    *,
    mean,
    standard_deviation,
):
    return (
        values - mean
    ) / standard_deviation
```

Create:

```python
normalize_age = partial(
    normalize,
    mean=30.0,
    standard_deviation=10.0,
)
```

Usage:

```python
normalized = normalize_age(
    age_values
)
```

This makes the preprocessing parameters explicit in one configured callable.

For numerical arrays, the underlying implementation should still use vectorized NumPy or tensor operations.

---

# 63. AI/ML use: configured metric

```python
def binary_accuracy(
    probabilities,
    targets,
    *,
    threshold,
):
    predictions = (
        probabilities
        >= threshold
    )

    return (
        predictions == targets
    ).mean()
```

Create:

```python
accuracy_at_05 = partial(
    binary_accuracy,
    threshold=0.5,
)

accuracy_at_09 = partial(
    binary_accuracy,
    threshold=0.9,
)
```

Both callables satisfy the simpler interface:

```text
metric(probabilities, targets)
```

while retaining different decision policies.

---

# 64. AI/ML use: configured loss function

```python
def loss(
    predictions,
    targets,
    *,
    reduction,
    label_smoothing,
):
    ...
```

Create:

```python
training_loss = partial(
    loss,
    reduction="mean",
    label_smoothing=0.1,
)
```

A training loop can accept:

```python
def train_step(
    model,
    batch,
    loss_function,
):
    ...
```

and receive:

```python
training_loss
```

This is dependency injection through a configured callable.

---

# 65. AI/ML use: configured training step

```python
def train_step(
    batch,
    *,
    model,
    optimizer,
    loss_function,
):
    ...
```

Create:

```python
run_training_batch = partial(
    train_step,
    model=model,
    optimizer=optimizer,
    loss_function=training_loss,
)
```

Now the loop only supplies:

```python
run_training_batch(batch)
```

Be aware that the partial retains references to:

```text
model
optimizer
loss function
```

If those objects mutate during training, the partial sees their current state because it stores references, not snapshots.

---

# 66. AI/ML stale-state gotcha

```python
run_step = partial(
    train_step,
    model=model,
)
```

Later:

```python
model = new_model
```

The partial still holds the old model object.

```text
name model -------> new model

run_step keyword -> old model
```

To use the new model:

```python
run_step = partial(
    train_step,
    model=new_model,
)
```

Or mutate the existing model object intentionally rather than rebinding the name.

This distinction is crucial in long-running training systems.

---

# 67. C++ comparison

Python:

```python
square = partial(
    power,
    exponent=2,
)
```

A C++ lambda equivalent:

```cpp
auto square = [](double value) {
    return power(value, 2);
};
```

Or with `std::bind_front` when fixing leading arguments:

```cpp
auto configured =
    std::bind_front(function, fixed_arg);
```

C++ `std::bind` supports placeholders:

```cpp
using namespace std::placeholders;

auto square =
    std::bind(power, _1, 2);
```

Python 3.14:

```python
square = partial(
    power,
    Placeholder,
    2,
)
```

Comparison:

```text
Python partial:
    dynamic callable object
    runtime argument binding
    stores Python object references
    supports keyword arguments
    Python 3.14 positional placeholders

C++ bind/lambda:
    statically typed callable object
    compiler-checked calls
    captures values/references according to rules
    can often be inlined
```

---

# 68. Common mistakes

## Mistake 1: calling the function during partial creation

Wrong:

```python
configured = partial(
    function(),
    value,
)
```

This passes the result of `function()` rather than the function object.

Correct:

```python
configured = partial(
    function,
    value,
)
```

---

## Mistake 2: expecting execution at creation time

```python
configured = partial(
    expensive,
    10,
)
```

does not call `expensive(10)`.

---

## Mistake 3: expecting result caching

Repeated calls still execute the original callable.

---

## Mistake 4: assuming stored keywords cannot be changed

Call-time keywords override stored keywords.

---

## Mistake 5: duplicate parameter binding

A stored keyword may collide with a later positional argument.

---

## Mistake 6: forgetting left-side positional binding

Before placeholders:

```python
partial(function, value)
```

always fills the first available positional position.

---

## Mistake 7: using `Placeholder` on Python 3.13 or earlier

It was added in Python 3.14. ([Python documentation](https://docs.python.org/3/whatsnew/3.14.html "What’s new in Python 3.14 — Python 3.14.6 documentation"))

---

## Mistake 8: not filling every placeholder

All placeholders must receive call-time positional values.

---

## Mistake 9: using Placeholder as a keyword value

Only positional holes are supported.

---

## Mistake 10: storing mutable configuration accidentally

Stored objects remain shared references.

---

## Mistake 11: believing read-only attributes imply immutable contents

`partial.keywords` cannot be reassigned, but its dictionary contents can be changed.

---

## Mistake 12: retaining huge objects

The partial keeps strong references to stored arguments.

---

## Mistake 13: assuming it is a normal function

A partial object has different metadata and object internals.

---

## Mistake 14: using normal partial instead of `partialmethod`

Method binding and argument order can differ.

---

## Mistake 15: assuming pickling always works

The wrapped callable and stored objects must also be pickleable.

---

## Mistake 16: hiding too much configuration

A partial with many invisible stored values can become harder to understand than a named wrapper or configuration object.

---

# 69. When `partial()` is a good choice

Use it when:

```text
you already have the correct callable

only some arguments need to be pre-filled

another API expects a simpler callable signature

the configuration is small and obvious

no extra wrapper logic is needed
```

Good:

```python
parse_binary = partial(
    int,
    base=2,
)
```

```python
at_least_ten = partial(
    at_least,
    minimum=10,
)
```

```python
metric = partial(
    accuracy,
    threshold=0.5,
)
```

```python
callback = partial(
    handle_event,
    category="training",
)
```

---

# 70. When not to use it

Prefer a `def`, closure or class when:

- argument transformation is required;
    
- arguments must be reordered on Python before 3.14;
    
- logic includes conditions;
    
- exceptions need special handling;
    
- state changes over time;
    
- a meaningful public name and documentation matter;
    
- the specialized callable is an important domain operation;
    
- many configuration values make the partial unreadable;
    
- serialization or framework introspection is uncertain;
    
- method descriptor behavior becomes confusing.
    

Instead of:

```python
process_customer = partial(
    process,
    True,
    False,
    3,
    None,
    "fast",
)
```

use:

```python
def process_customer(customer):
    return process(
        customer,
        validate=True,
        archive=False,
        retries=3,
        fallback=None,
        mode="fast",
    )
```

The second version communicates the meaning of each configuration value.

---

# Final comparison

```text
partial
    pre-fills arguments
    returns dedicated callable object
    no arbitrary wrapper logic
    stored keywords can be overridden
    inspect through func/args/keywords


lambda
    creates a Python function
    one expression
    can reorder and transform arguments
    weaker name/debug metadata


closure
    creates a Python function
    can retain configuration and mutable state
    supports arbitrary logic
    uses closure cells


default parameters
    configuration belongs to original API
    no new callable required


partialmethod
    partial application designed for methods
    handles self/descriptor binding


lru_cache
    stores previous return values
    solves repeated-computation problems
    not argument pre-filling
```

# Final internal model

```python
configured = partial(
    original,
    stored_a,
    stored_b,
    option=stored_value,
)
```

Creation:

```text
1. Evaluate original and all stored argument expressions

2. Verify original is callable

3. Create partial object

4. Store:
       func     -> original
       args     -> (stored_a, stored_b)
       keywords -> {'option': stored_value}

5. Do not execute original yet
```

Call:

```python
configured(
    call_a,
    call_b,
    option=new_value,
    extra=True,
)
```

Execution:

```text
1. Retrieve stored positional arguments

2. Fill Placeholder positions, if any

3. Append remaining call-time positional arguments

4. Copy/merge stored keywords

5. Override matching stored keywords
   with call-time keywords

6. Call original with final arguments

7. Return the original callable's result

8. Propagate any exception unchanged
```

The central truth is:

> `functools.partial` does not create new business logic and does not cache results. It creates a callable object that remembers part of another callable’s argument list and supplies those remembered arguments whenever it is invoked.