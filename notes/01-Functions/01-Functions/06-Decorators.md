# Python Decorators

A **decorator** is a callable that receives another function or class and returns a replacement object.

The basic transformation is:

```python
def original():
    return "result"

original = decorator(original)
```

The `@` syntax is only cleaner syntax for that rebinding:

```python
@decorator
def original():
    return "result"
```

The central mental model is:

```text
original function object
          |
          v
      decorator
          |
          v
replacement object
          |
          v
original name rebound to replacement
```

Usually the replacement is a wrapper function, but Python does not require that.

---

# 1. The simplest decorator

```python
def decorate(function):
    def wrapper():
        print("Before function")
        result = function()
        print("After function")
        return result

    return wrapper
```

Apply manually:

```python
def greet():
    return "Hello"

greet = decorate(greet)
```

Now:

```python
print(greet())
```

Output:

```text
Before function
After function
Hello
```

The name `greet` no longer points directly to the original function.

```text
Before decoration:

greet ---> original greet function


After decoration:

greet ---> wrapper function
              |
              v
         closure cell
              |
              v
       original greet function
```

The wrapper retains the original function through a closure.

---

# 2. `@decorator` syntax

This:

```python
@decorate
def greet():
    return "Hello"
```

is approximately equivalent to:

```python
def greet():
    return "Hello"

greet = decorate(greet)
```

The `@decorate` line is not executed every time `greet()` is called.

It is applied when the function definition executes.

At module level, that normally means during module import.

---

# 3. Decoration time versus call time

```python
def decorate(function):
    print("Decorator executed")

    def wrapper():
        print("Wrapper executed")
        return function()

    return wrapper
```

Now:

```python
@decorate
def greet():
    print("Original function executed")
```

When Python reaches the definition:

```text
Decorator executed
```

The wrapper has not run yet.

Later:

```python
greet()
```

Output:

```text
Wrapper executed
Original function executed
```

Timeline:

```text
MODULE EXECUTION / IMPORT TIME
------------------------------
create original function
call decorate(original)
receive wrapper
bind name greet to wrapper


CALL TIME
---------
call wrapper
wrapper calls original
original body executes
```

This difference matters because decorators can perform side effects at import time.

---

# 4. A decorator is a higher-order function

A normal function might receive data:

```python
def square(value):
    return value * value
```

A decorator receives behavior:

```python
def decorate(function):
    ...
```

and normally returns new behavior:

```python
return wrapper
```

Therefore, decorators are higher-order functions:

```text
callable in
    |
    v
decorator
    |
    v
callable out
```

---

# 5. Decorators depend on closures

```python
def decorate(function):
    def wrapper():
        return function()

    return wrapper
```

After `decorate()` returns, its frame ends, but `wrapper()` still needs `function`.

Therefore, `function` becomes a captured free variable.

Inspect:

```python
def greet():
    return "Hello"


decorated = decorate(greet)

print(decorated.__code__.co_freevars)
```

Output:

```text
('function',)
```

Inspect the cell:

```python
print(decorated.__closure__[0].cell_contents)
```

It contains the original `greet` function.

Internal structure:

```text
wrapper PyFunctionObject
+--------------------------------+
| __code__                       |
| __globals__                    |
| __closure__ ---> tuple         |
|                    |           |
|                    v           |
|                 cell           |
|                    |           |
|                    v           |
|             original function  |
+--------------------------------+
```

---

# 6. The decorator does not have to return a function

Python only requires that the decorator return an object.

```python
def replace_with_number(function):
    return 42
```

Apply:

```python
@replace_with_number
def greet():
    return "Hello"
```

Now:

```python
print(greet)
```

Output:

```text
42
```

This fails:

```python
greet()
```

because the name now refers to an integer.

Therefore, the precise definition is:

> A decorator receives a function or class and returns the object that will replace the decorated name.

Returning a wrapper callable is the common pattern, not a language requirement.

---

# 7. Generic wrappers require `*args` and `**kwargs`

This wrapper only supports functions with no parameters:

```python
def trace(function):
    def wrapper():
        print("Calling function")
        return function()

    return wrapper
```

It fails for:

```python
@trace
def add(a, b):
    return a + b
```

because the wrapper accepts no arguments.

Generic version:

```python
def trace(function):
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)
        return function(*args, **kwargs)

    return wrapper
```

Now:

```python
@trace
def add(a, b):
    return a + b


print(add(10, 20))
```

Output:

```text
Calling: add
30
```

Binding flow:

```text
add(10, 20)
    |
    v
wrapper(10, 20)

wrapper:
    args   = (10, 20)
    kwargs = {}

function(*args, **kwargs)
    |
    v
original_add(10, 20)
```

Keyword call:

```python
add(a=10, b=20)
```

becomes:

```text
wrapper:
    args   = ()
    kwargs = {'a': 10, 'b': 20}
```

---

# 8. Always return the original result

Incorrect:

```python
def trace(function):
    def wrapper(*args, **kwargs):
        print("Calling function")
        function(*args, **kwargs)

    return wrapper
```

The original result is discarded.

```python
@trace
def add(a, b):
    return a + b


result = add(10, 20)

print(result)
```

Output:

```text
None
```

Correct:

```python
def trace(function):
    def wrapper(*args, **kwargs):
        print("Calling function")
        result = function(*args, **kwargs)
        return result

    return wrapper
```

A transparent decorator should normally preserve:

- arguments;
    
- returned value;
    
- exception behavior;
    
- sync/async behavior;
    
- generator behavior;
    
- metadata.
    

---

# 9. Exceptions propagate through wrappers

```python
def trace(function):
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)
        return function(*args, **kwargs)

    return wrapper
```

Decorated function:

```python
@trace
def divide(a, b):
    return a / b
```

Call:

```python
divide(10, 0)
```

Flow:

```text
caller
  |
  v
wrapper
  |
  v
original divide
  |
  v
ZeroDivisionError
  |
  v
propagates through wrapper
```

Unless the wrapper explicitly catches it, the exception reaches the caller.

A decorator can handle errors:

```python
def return_default(default):
    def decorator(function):
        def wrapper(*args, **kwargs):
            try:
                return function(*args, **kwargs)
            except ValueError:
                return default

        return wrapper

    return decorator
```

But catch only expected exceptions. This is dangerous:

```python
except Exception:
    return default
```

because it can hide programming bugs.

---

# 10. Function metadata is lost without `functools.wraps`

```python
def trace(function):
    def wrapper(*args, **kwargs):
        return function(*args, **kwargs)

    return wrapper
```

Apply:

```python
@trace
def add(a: int, b: int) -> int:
    """Add two integers."""
    return a + b
```

Inspect:

```python
print(add.__name__)
print(add.__doc__)
```

Without metadata preservation, the output is approximately:

```text
wrapper
None
```

The name `add` points to the wrapper, whose name is `"wrapper"`.

This harms:

- tracebacks;
    
- debugging;
    
- generated documentation;
    
- IDE information;
    
- introspection;
    
- dependency-injection frameworks;
    
- API frameworks;
    
- testing tools.
    

---

# 11. `functools.wraps`

Correct decorator:

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)
        return function(*args, **kwargs)

    return wrapper
```

Now:

```python
@trace
def add(a: int, b: int) -> int:
    """Add two integers."""
    return a + b
```

Inspect:

```python
print(add.__name__)
print(add.__doc__)
print(add.__annotations__)
```

The wrapper presents the original function’s metadata.

`wraps()` also adds:

```python
add.__wrapped__
```

which points to the original function.

```python
print(add.__wrapped__(10, 20))
```

This calls the undecorated function directly.

Structure:

```text
name add
   |
   v
wrapper function
   |
   +-- __wrapped__ ---> original add
   |
   +-- closure cell ---> original add
```

`functools.wraps` should be used for almost every normal function decorator.

---

# 12. `wraps()` is itself a decorator factory

This line:

```python
@wraps(function)
def wrapper(...):
    ...
```

means approximately:

```python
def wrapper(...):
    ...

wrapper = wraps(function)(wrapper)
```

Stages:

```text
wraps(function)
      |
      v
returns a metadata-copying decorator
      |
      v
that decorator receives wrapper
      |
      v
returns updated wrapper
```

So decorators are used to build decorators.

---

# 13. Simple timing decorator

```python
from functools import wraps
from time import perf_counter


def timed(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        start = perf_counter()

        try:
            return function(*args, **kwargs)
        finally:
            elapsed = perf_counter() - start
            print(
                f"{function.__name__}: "
                f"{elapsed:.6f} seconds"
            )

    return wrapper
```

Usage:

```python
@timed
def calculate():
    return sum(range(1_000_000))
```

Why `finally`?

If the original function raises, timing is still printed.

```text
wrapper starts timer
    |
    v
original function
    |
    +-- returns normally
    |
    +-- or raises exception
    |
    v
finally always measures time
```

---

# 14. Logging decorator

```python
from functools import wraps


def log_calls(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print(
            f"CALL {function.__name__}"
            f" args={args!r}"
            f" kwargs={kwargs!r}"
        )

        result = function(*args, **kwargs)

        print(
            f"RETURN {function.__name__}"
            f" result={result!r}"
        )

        return result

    return wrapper
```

Be careful in real systems:

- arguments may contain passwords;
    
- tensors or arrays may be enormous;
    
- objects may have expensive `repr`;
    
- personal information may be logged;
    
- model inputs may be private.
    

A correct decorator can still create security or performance problems.

---

# 15. Decorators with configuration arguments

Suppose you want:

```python
@repeat(3)
def greet():
    print("Hello")
```

`repeat(3)` must run first and return the actual decorator.

```python
from functools import wraps


def repeat(times):
    if times < 1:
        raise ValueError("times must be at least 1")

    def decorator(function):
        @wraps(function)
        def wrapper(*args, **kwargs):
            result = None

            for _ in range(times):
                result = function(*args, **kwargs)

            return result

        return wrapper

    return decorator
```

Usage:

```python
@repeat(3)
def greet(name):
    print(f"Hello, {name}")
```

Expansion:

```python
def greet(name):
    print(f"Hello, {name}")

greet = repeat(3)(greet)
```

Layers:

```text
repeat(3)
    |
    v
decorator function

decorator(original_greet)
    |
    v
wrapper function
```

---

# 16. Three different argument groups

In a parameterized decorator, do not mix these three levels:

```python
def repeat(times):                  # Decorator configuration
    def decorator(function):        # Decorated function object
        def wrapper(*args, **kwargs):  # Function-call arguments
            ...
```

Visualized:

```text
@repeat(3)
def greet("dx")
```

Actually:

```text
Decoration configuration:
    times = 3

Decorated target:
    function = original greet

Later call:
    args = ("dx",)
    kwargs = {}
```

These happen at different times.

---

# 17. `@decorator` versus `@decorator()`

These are not automatically equivalent.

## Direct decorator

```python
@trace
def function():
    ...
```

Expansion:

```python
function = trace(function)
```

`trace` receives the original function directly.

## Decorator factory

```python
@repeat(3)
def function():
    ...
```

Expansion:

```python
function = repeat(3)(function)
```

`repeat(3)` receives configuration and returns a decorator.

## Empty-parentheses factory

```python
@configured()
def function():
    ...
```

Expansion:

```python
function = configured()(function)
```

Even with no arguments, parentheses mean the first callable is being invoked as a factory.

---

# 18. Decorator supporting both forms

Sometimes an API supports:

```python
@trace
def first():
    ...
```

and:

```python
@trace(show_result=True)
def second():
    ...
```

A possible implementation:

```python
from functools import wraps


def trace(
    function=None,
    *,
    show_result=False,
):
    def decorator(target):
        @wraps(target)
        def wrapper(*args, **kwargs):
            print("Calling:", target.__name__)

            result = target(*args, **kwargs)

            if show_result:
                print("Result:", result)

            return result

        return wrapper

    if function is None:
        return decorator

    return decorator(function)
```

Behavior:

```text
@trace
    function receives original target directly

@trace(show_result=True)
    function remains None
    trace returns decorator
```

This pattern is powerful but adds complexity. Separate decorators are often easier to understand.

---

# 19. Stacking multiple decorators

```python
@first
@second
@third
def function():
    ...
```

Application is bottom-up:

```python
function = first(
    second(
        third(function)
    )
)
```

Structure:

```text
name function
      |
      v
first wrapper
      |
      v
second wrapper
      |
      v
third wrapper
      |
      v
original function
```

Call flow:

```text
enter first
    |
    v
enter second
    |
    v
enter third
    |
    v
original function
    |
    v
leave third
    |
    v
leave second
    |
    v
leave first
```

---

# 20. Stacking order changes behavior

Consider:

```python
@authentication
@cache
def get_private_data(user_id):
    ...
```

Equivalent:

```python
get_private_data = authentication(
    cache(get_private_data)
)
```

Call order:

```text
authentication check
        |
        v
cache lookup
        |
        v
original function
```

Reverse order:

```python
@cache
@authentication
def get_private_data(user_id):
    ...
```

Equivalent:

```python
get_private_data = cache(
    authentication(get_private_data)
)
```

Now cache logic runs before authentication.

That could accidentally return cached private data without repeating the authorization check.

Decorator order is not cosmetic. It is architecture.

---

# 21. Expression evaluation versus application order

For:

```python
@first_factory()
@second_factory()
def function():
    ...
```

There are two relevant orders:

```text
Decorator expressions:
    evaluated from top to bottom

Decorator application:
    applied from bottom to top
```

Conceptually:

```text
evaluate first_factory()
evaluate second_factory()

create original function

apply second decorator
apply first decorator
```

This only becomes visible when decorator factories have side effects.

Decorator factories should generally avoid unnecessary import-time side effects.

---

# 22. A decorator can prevent the original call

```python
from functools import wraps


def disabled(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print(
            f"{function.__name__} is disabled"
        )
        return None

    return wrapper
```

The wrapper never calls `function`.

Decorators may:

- call the original once;
    
- call it several times;
    
- delay it;
    
- cache its result;
    
- replace arguments;
    
- replace the result;
    
- suppress the call completely;
    
- route to another implementation.
    

A decorator is not required to be transparent.

---

# 23. Modifying arguments

```python
from functools import wraps


def normalize_text_arguments(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        normalized_args = tuple(
            argument.strip().lower()
            if isinstance(argument, str)
            else argument
            for argument in args
        )

        normalized_kwargs = {
            key: (
                value.strip().lower()
                if isinstance(value, str)
                else value
            )
            for key, value in kwargs.items()
        }

        return function(
            *normalized_args,
            **normalized_kwargs,
        )

    return wrapper
```

Usage:

```python
@normalize_text_arguments
def compare(left, right):
    return left == right


print(compare(" HELLO ", "hello"))
```

Output:

```text
True
```

Gotcha: silently changing arguments can make debugging difficult. Use argument-transforming decorators only when the behavior is obvious and documented.

---

# 24. Modifying return values

```python
from functools import wraps


def ensure_list(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        result = function(*args, **kwargs)

        if isinstance(result, list):
            return result

        return [result]

    return wrapper
```

A decorator may alter the function’s contract.

If the original annotation says:

```python
def load() -> str:
```

but the decorator returns `list[str]`, the public type contract becomes misleading.

Transparent decorators should preserve return types whenever possible.

---

# 25. Stateful decorator through a closure

```python
from functools import wraps


def count_calls(function):
    count = 0

    @wraps(function)
    def wrapper(*args, **kwargs):
        nonlocal count

        count += 1
        print(
            f"{function.__name__} "
            f"called {count} times"
        )

        return function(*args, **kwargs)

    return wrapper
```

Usage:

```python
@count_calls
def greet():
    return "Hello"


greet()
greet()
greet()
```

The wrapper captures:

```text
function
count
```

State:

```text
wrapper
   |
   +-- cell -> original function
   |
   +-- cell -> count
```

Gotchas:

- state is shared across all calls;
    
- state persists until the wrapper is released;
    
- it may not be thread-safe;
    
- it may make tests order-dependent;
    
- standard pickling can become difficult.
    

---

# 26. Stateful decorator with attributes

Instead of hiding the count only in a closure:

```python
from functools import wraps


def count_calls(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        wrapper.call_count += 1
        return function(*args, **kwargs)

    wrapper.call_count = 0
    return wrapper
```

Usage:

```python
@count_calls
def greet():
    return "Hello"


greet()
greet()

print(greet.call_count)
```

Output:

```text
2
```

This state is more visible, but callers can also modify it:

```python
greet.call_count = -100
```

It is not protected.

---

# 27. Caching decorator

A simplified cache:

```python
from functools import wraps


def cache(function):
    stored_results = {}

    @wraps(function)
    def wrapper(*args, **kwargs):
        key = (
            args,
            tuple(sorted(kwargs.items())),
        )

        if key not in stored_results:
            stored_results[key] = function(
                *args,
                **kwargs,
            )

        return stored_results[key]

    return wrapper
```

Gotchas:

- arguments must be hashable;
    
- mutable results are returned by reference;
    
- the cache can grow forever;
    
- sorting keyword items assumes sortable keys;
    
- equivalent calls may create different keys;
    
- exceptions are not cached here;
    
- thread safety is not handled;
    
- instance methods may keep instances alive through keys.
    

Use standard tools such as `functools.lru_cache` instead of casually building production caches.

---

# 28. Recursive functions and decorators

```python
def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__, args)
        return function(*args, **kwargs)

    return wrapper
```

Decorate:

```python
@trace
def factorial(number):
    if number <= 1:
        return 1

    return number * factorial(number - 1)
```

Inside the original function, the global name `factorial` now points to the wrapper.

Therefore recursive calls normally pass through the decorator again:

```text
wrapper factorial(3)
    |
    v
original factorial(3)
    |
    v
wrapper factorial(2)
    |
    v
original factorial(2)
    |
    v
wrapper factorial(1)
```

This is important for:

- tracing;
    
- caching;
    
- timing;
    
- recursion limits;
    
- call counts.
    

The captured `function` is the original function, but recursive global name lookup may resolve to the decorated wrapper.

---

# 29. Decorating methods

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling:", function.__qualname__)
        return function(*args, **kwargs)

    return wrapper
```

Apply:

```python
class Calculator:
    @trace
    def add(self, a, b):
        return a + b
```

Usage:

```python
calculator = Calculator()

print(calculator.add(2, 3))
```

The wrapper itself is a function stored in the class dictionary.

Functions implement the descriptor protocol, so instance access creates a bound method:

```text
Calculator.__dict__["add"]
           |
           v
wrapper function
           |
           v
wrapper.__get__(calculator, Calculator)
           |
           v
bound wrapper method
```

Calling:

```python
calculator.add(2, 3)
```

conceptually becomes:

```python
wrapper(calculator, 2, 3)
```

Then the wrapper calls:

```python
original_add(calculator, 2, 3)
```

`self` passes through `*args`.

---

# 30. `staticmethod`, `classmethod`, and decorator order

For a custom function decorator, this is usually the straightforward order:

```python
class Example:
    @staticmethod
    @trace
    def static_operation(value):
        return value * 2
```

Expansion:

```python
static_operation = staticmethod(
    trace(static_operation)
)
```

`trace` receives the raw function, and `staticmethod` then turns the wrapper into a static method descriptor.

For a class method:

```python
class Example:
    @classmethod
    @trace
    def create(cls, value):
        return cls(value)
```

Expansion:

```python
create = classmethod(
    trace(create)
)
```

The wrapper receives `cls` naturally when bound.

Reversing them:

```python
@trace
@classmethod
def create(...):
```

means the custom decorator receives a `classmethod` descriptor object rather than the original function.

That may not behave like an ordinary function.

Practical rule:

```text
@staticmethod / @classmethod
@custom_function_decorator
def method(...):
```

unless the custom decorator was explicitly written to handle descriptor objects.

---

# 31. Properties and decorator order

Typical order:

```python
class User:
    def __init__(self, name):
        self._name = name

    @property
    @trace
    def name(self):
        return self._name
```

Expansion:

```python
name = property(
    trace(name)
)
```

The property uses the decorated getter.

Reversing the order:

```python
@trace
@property
def name(...):
```

passes a property object into `trace`, not a normal function. A generic function decorator may break.

---

# 32. Built-ins such as `property` are decorators

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius
```

Approximately:

```python
def radius(self):
    return self._radius

radius = property(radius)
```

`property()` receives a function and returns a descriptor object.

This proves again that a decorator does not need to return a function.

Other standard decorator-like tools include:

```text
staticmethod
classmethod
property
```

They return descriptor objects with special class-access behavior.

---

# 33. Decorating classes

A class decorator receives a class object.

```python
registry = {}


def register(cls):
    registry[cls.__name__] = cls
    return cls
```

Usage:

```python
@register
class LinearModel:
    pass
```

Equivalent:

```python
class LinearModel:
    pass

LinearModel = register(LinearModel)
```

Now:

```python
print(registry)
```

contains the class.

Class decorators are useful for:

- registration;
    
- validation;
    
- injecting methods;
    
- adding metadata;
    
- converting classes;
    
- framework integration.
    

A standard example is `@dataclass`.

---

# 34. Class decorator with arguments

```python
registry = {}


def register_as(name):
    def decorator(cls):
        registry[name] = cls
        return cls

    return decorator
```

Usage:

```python
@register_as("linear")
class LinearModel:
    pass
```

Expansion:

```python
LinearModel = register_as("linear")(
    LinearModel
)
```

The class object already exists before the decorator receives it.

---

# 35. Decorator that modifies a class

```python
def add_description(description):
    def decorator(cls):
        cls.description = description
        return cls

    return decorator
```

Usage:

```python
@add_description("A simple model")
class Model:
    pass
```

Now:

```python
print(Model.description)
```

Output:

```text
A simple model
```

This mutates the original class object and returns it.

A decorator could instead create and return an entirely different class.

---

# 36. Class decorators versus metaclasses

Class decorator:

```text
class is created
    |
    v
decorator receives completed class
    |
    v
returns replacement
```

Metaclass:

```text
participates in creating the class itself
```

Use class decorators when post-creation transformation is enough.

Use metaclasses only when you genuinely need control over class construction across a hierarchy.

Class decorators are generally simpler and more explicit.

---

# 37. Decorators implemented as callable classes

A decorator itself can be an object.

```python
from functools import update_wrapper


class CountCalls:
    def __init__(self, function):
        self.function = function
        self.count = 0

        update_wrapper(self, function)

    def __call__(self, *args, **kwargs):
        self.count += 1

        return self.function(
            *args,
            **kwargs,
        )
```

Usage:

```python
@CountCalls
def greet():
    return "Hello"
```

Now `greet` is a `CountCalls` instance:

```python
print(type(greet))
print(greet())
print(greet.count)
```

The class instance is callable because it defines `__call__`.

---

# 38. Callable-class decorator method gotcha

A function wrapper naturally implements method binding through the function descriptor protocol.

A plain callable object does not automatically behave exactly like a function descriptor.

```python
class Decorator:
    def __init__(self, function):
        self.function = function

    def __call__(self, *args, **kwargs):
        return self.function(*args, **kwargs)
```

Used on a method:

```python
class Example:
    @Decorator
    def method(self, value):
        return value
```

Depending on implementation, instance access may not insert `self` correctly because `Decorator` is an object stored in the class dictionary, not an ordinary function.

A method-capable callable decorator may need `__get__`:

```python
from types import MethodType


class Decorator:
    def __init__(self, function):
        self.function = function

    def __call__(self, *args, **kwargs):
        return self.function(*args, **kwargs)

    def __get__(self, instance, owner):
        if instance is None:
            return self

        return MethodType(self, instance)
```

Even then, decorator state may be shared across all class instances.

Function-based decorators are usually safer for methods.

---

# 39. Async function decorators

Incorrect async wrapper:

```python
def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling")
        return function(*args, **kwargs)

    return wrapper
```

If `function` is async, calling the wrapper returns a coroutine object. The wrapper itself is still a normal synchronous function.

An async-aware decorator:

```python
from functools import wraps


def trace_async(function):
    @wraps(function)
    async def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)

        result = await function(
            *args,
            **kwargs,
        )

        print("Returned:", result)
        return result

    return wrapper
```

Usage:

```python
@trace_async
async def fetch_data():
    return "data"
```

Call:

```python
result = await fetch_data()
```

The wrapper must `await` the original coroutine.

---

# 40. Generic sync/async decorator gotcha

A decorator that accepts arbitrary functions may need to detect whether the target is asynchronous.

Do not blindly make every wrapper synchronous or asynchronous.

```text
sync original + sync wrapper:
    normal result

async original + sync wrapper:
    returns coroutine without awaiting

async original + async wrapper:
    can await result

sync original + async wrapper:
    decorated function unexpectedly becomes async
```

Changing a synchronous API into an asynchronous one is a major contract change.

---

# 41. Generator function decorators

```python
def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Creating generator")
        return function(*args, **kwargs)

    return wrapper
```

For:

```python
@trace
def numbers():
    yield 1
    yield 2
```

Calling:

```python
generator = numbers()
```

prints:

```text
Creating generator
```

But the generator body has not necessarily executed yet.

The wrapper only returned the generator object.

If you need to trace iteration:

```python
from functools import wraps


def trace_generator(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        generator = function(
            *args,
            **kwargs,
        )

        for item in generator:
            print("Yielding:", item)
            yield item

    return wrapper
```

This wrapper becomes a generator function itself.

Important distinction:

```text
decorating generator creation
    versus
decorating generator iteration
```

---

# 42. Context-managing decorators

A decorator can guarantee setup and cleanup:

```python
from functools import wraps


def managed(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        resource = acquire_resource()

        try:
            return function(
                *args,
                **kwargs,
            )
        finally:
            release_resource(resource)

    return wrapper
```

This resembles a context manager around every function call.

Gotcha: if the function returns a lazy generator, cleanup may happen immediately after generator creation rather than after iteration. Lazy return values require special handling.

---

# 43. Retrying decorator

```python
from functools import wraps
from time import sleep


def retry(
    attempts,
    *,
    delay=0.0,
    exceptions=(Exception,),
):
    if attempts < 1:
        raise ValueError(
            "attempts must be at least 1"
        )

    def decorator(function):
        @wraps(function)
        def wrapper(*args, **kwargs):
            last_error = None

            for attempt in range(attempts):
                try:
                    return function(
                        *args,
                        **kwargs,
                    )
                except exceptions as error:
                    last_error = error

                    if attempt + 1 < attempts:
                        sleep(delay)

            raise last_error

        return wrapper

    return decorator
```

Brutal production gotchas:

- retry only expected transient failures;
    
- repeated operations must be safe to repeat;
    
- retries can duplicate payments or writes;
    
- use backoff and maximum time;
    
- log attempts carefully;
    
- support cancellation;
    
- do not retry programmer errors.
    

---

# 44. Authorization decorator

Conceptual example:

```python
from functools import wraps


def require_role(required_role):
    def decorator(function):
        @wraps(function)
        def wrapper(user, *args, **kwargs):
            if required_role not in user.roles:
                raise PermissionError(
                    "Insufficient permission"
                )

            return function(
                user,
                *args,
                **kwargs,
            )

        return wrapper

    return decorator
```

Usage:

```python
@require_role("admin")
def delete_account(user, account_id):
    ...
```

Security-critical decorators must never rely only on UI hiding or client-side checks. Enforcement must occur at the trusted server boundary.

---

# 45. Validation decorator

```python
from functools import wraps


def require_positive(function):
    @wraps(function)
    def wrapper(value, *args, **kwargs):
        if value <= 0:
            raise ValueError(
                "value must be positive"
            )

        return function(
            value,
            *args,
            **kwargs,
        )

    return wrapper
```

This assumes the first argument is the validated value.

It breaks for methods because the first argument is `self`.

Generic decorators should either:

- understand the exact target signature;
    
- bind arguments by name using `inspect`;
    
- be narrowly documented;
    
- avoid guessing positional meanings.
    

---

# 46. Inspecting and binding arguments

A decorator can use the original signature:

```python
from functools import wraps
from inspect import signature


def require_non_negative(parameter_name):
    def decorator(function):
        function_signature = signature(function)

        @wraps(function)
        def wrapper(*args, **kwargs):
            bound = function_signature.bind(
                *args,
                **kwargs,
            )

            bound.apply_defaults()

            value = bound.arguments[
                parameter_name
            ]

            if value < 0:
                raise ValueError(
                    f"{parameter_name} "
                    "must be non-negative"
                )

            return function(
                *args,
                **kwargs,
            )

        return wrapper

    return decorator
```

This is more robust than assuming a fixed argument position.

However, introspection adds complexity and some overhead.

---

# 47. Signature preservation

Even with `@wraps`, the wrapper’s actual runtime parameters may be:

```python
*args, **kwargs
```

But inspection tools often follow `__wrapped__` and present the original signature.

```python
from inspect import signature

print(signature(decorated_function))
```

may show:

```text
(a, b, *, option=False)
```

instead of:

```text
(*args, **kwargs)
```

Without `wraps`, frameworks that inspect signatures may misunderstand the decorated function.

---

# 48. Typing decorators with `ParamSpec`

A weak type annotation:

```python
from collections.abc import Callable
from typing import Any


def trace(
    function: Callable[..., Any],
) -> Callable[..., Any]:
    ...
```

This loses the original parameter and return types.

Better:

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
        print("Calling:", function.__name__)

        return function(
            *args,
            **kwargs,
        )

    return wrapper
```

Meaning:

```text
If original accepts parameter pattern P
and returns R,

decorated callable also accepts P
and returns R.
```

This is the correct model for transparent decorators.

---

# 49. Decorators that change signatures

Suppose the decorator injects a context argument:

```python
def with_context(function):
    def wrapper(*args, **kwargs):
        context = create_context()

        return function(
            context,
            *args,
            **kwargs,
        )

    return wrapper
```

The public wrapper signature differs from the original target signature.

Such decorators require more advanced typing and careful documentation.

Not every decorator can honestly be typed as:

```text
Callable[P, R] -> Callable[P, R]
```

That is only true when the external signature is preserved.

---

# 50. Decoration inside another function

```python
def create():
    @trace
    def local_function():
        return "result"

    return local_function
```

Every call to `create()`:

1. creates a new original `local_function`;
    
2. calls `trace()` again;
    
3. creates a new wrapper;
    
4. returns that wrapper.
    

```text
create call 1 -> original A -> wrapper A
create call 2 -> original B -> wrapper B
```

Decorating nested functions can allocate new function and closure objects repeatedly.

Do not put decorator creation in hot loops unnecessarily.

---

# 51. Decoration inside loops

```python
decorated_functions = []

for function in functions:
    decorated_functions.append(
        trace(function)
    )
```

This is manual decoration and is valid.

Be cautious if the decorator factory closes over loop variables:

```python
decorators = []

for level in range(3):
    decorators.append(
        lambda function: log_at_level(
            function,
            level,
        )
    )
```

The same late-binding problems from closures apply.

---

# 52. Decoration and inheritance

Decorating a method modifies the method stored on that class.

```python
class Parent:
    @trace
    def run(self):
        ...
```

A subclass inheriting `run` inherits the decorated method.

But if the subclass overrides it:

```python
class Child(Parent):
    def run(self):
        ...
```

the new method is not automatically decorated.

Decorators do not create a magical rule that applies to future overrides unless a metaclass, descriptor, base-class hook, or class decorator enforces it.

---

# 53. Unwrapping decorated functions

With `@wraps`, you can access:

```python
function.__wrapped__
```

For multiple decorators:

```python
@first
@second
def function():
    ...
```

the chain may be:

```text
outer wrapper
    |
    +-- __wrapped__ -> inner wrapper
                            |
                            +-- __wrapped__ -> original
```

Use:

```python
import inspect

original = inspect.unwrap(function)
```

This follows the `__wrapped__` chain.

Useful for:

- testing original logic;
    
- introspection;
    
- debugging;
    
- avoiding one wrapper layer intentionally.
    

Bypassing security or validation decorators in production code is dangerous.

---

# 54. Decorator identity

Every normal decorator application can create a new wrapper object.

```python
def function():
    pass


first = trace(function)
second = trace(function)

print(first is second)
```

Output:

```text
False
```

Even though both wrappers call the same original function, they are distinct function objects with distinct closure tuples.

---

# 55. Decorating the same function repeatedly

```python
function = trace(function)
function = trace(function)
```

Now the function has two tracing layers.

Call:

```text
outer trace
    |
    v
inner trace
    |
    v
original
```

Some decorators are not idempotent.

Applying them twice may cause:

- duplicate logging;
    
- duplicate validation;
    
- nested transactions;
    
- repeated retries;
    
- repeated caching;
    
- unexpected type conversion.
    

---

# 56. Import-time consequences

At module level:

```python
@register
class Model:
    ...
```

or:

```python
@validate_configuration
def train():
    ...
```

The decorators execute during module import.

Therefore, a decorator that:

- connects to a database;
    
- reads large files;
    
- starts threads;
    
- performs network requests;
    
- initializes a GPU;
    
- mutates global state;
    

can make imports slow, fragile, or order-dependent.

Decoration-time work should usually be lightweight.

Call-time work belongs in the wrapper.

---

# 57. Standard-library decorator examples

## `functools.lru_cache`

Caches calls based on arguments.

```python
from functools import lru_cache


@lru_cache(maxsize=None)
def fibonacci(number):
    if number < 2:
        return number

    return (
        fibonacci(number - 1)
        + fibonacci(number - 2)
    )
```

## `functools.singledispatch`

Selects implementation based on the first argument’s type.

## `property`

Transforms methods into managed attributes.

## `staticmethod`

Disables ordinary instance-method binding.

## `classmethod`

Binds the class instead of an instance.

## `dataclasses.dataclass`

Transforms a completed class by generating or modifying class behavior.

These show that decorators cover much more than logging wrappers.

---

# 58. AI/ML use: timing training operations

```python
from functools import wraps
from time import perf_counter


def timed(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        start = perf_counter()

        result = function(
            *args,
            **kwargs,
        )

        elapsed = perf_counter() - start

        print(
            f"{function.__name__}: "
            f"{elapsed:.3f}s"
        )

        return result

    return wrapper
```

Useful for:

- data loading;
    
- preprocessing;
    
- training epochs;
    
- evaluation;
    
- model serialization.
    

For GPU work, simple CPU wall-clock timing may be misleading because GPU operations can be asynchronous. Proper device synchronization or framework-specific profiling may be required.

---

# 59. AI/ML use: experiment logging

```python
def log_experiment(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        run_id = start_run(
            function.__name__,
            args,
            kwargs,
        )

        try:
            result = function(
                *args,
                **kwargs,
            )

            finish_run(
                run_id,
                status="success",
            )

            return result
        except Exception:
            finish_run(
                run_id,
                status="failed",
            )
            raise

    return wrapper
```

Gotchas:

- do not log entire datasets;
    
- do not log model weights accidentally;
    
- redact secrets;
    
- preserve exceptions;
    
- ensure failed runs close correctly;
    
- avoid changing reproducibility through hidden state.
    

---

# 60. AI/ML use: inference-mode wrappers

A model-inference decorator may set up a framework context around a call:

```text
enter inference context
    |
    v
call prediction function
    |
    v
exit context
```

Important design questions:

- Does it work for generators?
    
- Does it work for async inference?
    
- Does it modify global or thread-local state?
    
- Does it preserve device context?
    
- Does it hide gradients unexpectedly?
    
- Does it restore prior state after exceptions?
    

Decorators around numerical frameworks must respect the framework’s execution model.

---

# 61. AI/ML gotcha: decorating model methods

A model method may be inspected, serialized, traced, compiled, or invoked through framework hooks.

A casual Python decorator can interfere with:

- method signatures;
    
- serialization;
    
- graph tracing;
    
- compilation;
    
- device movement;
    
- hook execution;
    
- distributed execution;
    
- introspection.
    

Use framework-supported mechanisms when the framework expects control over calls.

A wrapper that appears harmless in ordinary Python may block optimization or serialization.

---

# 62. AI/ML gotcha: hidden mutable decorator state

```python
@count_calls
def predict(sample):
    ...
```

The counter persists across:

- datasets;
    
- tests;
    
- evaluation runs;
    
- possibly users;
    
- potentially threads.
    

This may make metrics depend on execution history.

Production AI systems should prefer explicit experiment or request state over invisible process-global wrapper state.

---

# 63. CPython execution model

For:

```python
@trace
def add(a, b):
    return a + b
```

At module execution, Python conceptually performs:

```text
load trace callable

load add code object
MAKE_FUNCTION
    -> original add function object

call trace(original_add)
    -> wrapper object

STORE_NAME add
    -> bind add to wrapper
```

Approximate conceptual bytecode:

```text
LOAD_NAME       trace
LOAD_CONST      <code object add>
MAKE_FUNCTION
CALL
STORE_NAME      add
```

Exact opcodes vary by Python version.

There is no permanent special “decorated function” runtime category.

After definition, Python just has the object returned by the decorator.

---

# 64. Multiple decorator internals

For:

```python
@first
@second
def function():
    ...
```

Conceptually:

```text
load first
load second

create original function

call second(original)
    -> inner replacement

call first(inner replacement)
    -> outer replacement

store outer replacement as function
```

At call time, normal callable dispatch occurs through those returned objects.

The `@` syntax does not create a new calling convention.

---

# 65. C/C++ comparison

Python decorators do not have one exact C++ equivalent.

Related C++ mechanisms include:

```text
function wrappers
templates
higher-order functions
macros
RAII guards
proxy objects
attributes
metaprogramming
```

Python:

```python
@trace
def add(a, b):
    return a + b
```

C++ wrapper-style equivalent:

```cpp
template <typename Function>
auto trace(Function function) {
    return [function](auto&&... args) {
        std::cout << "Calling\n";

        return function(
            std::forward<decltype(args)>(args)...
        );
    };
}
```

Python decoration happens dynamically at runtime when the definition executes.

C++ templates and lambdas are usually resolved and optimized much more heavily at compile time.

---

# 66. Common gotchas

## Gotcha 1: forgetting to return the wrapper

Wrong:

```python
def decorator(function):
    def wrapper():
        return function()

    # Missing return wrapper
```

The decorated name becomes `None`.

---

## Gotcha 2: calling the function during decoration

Wrong:

```python
def decorator(function):
    return function()
```

This executes the target immediately and replaces it with its result.

Usually correct:

```python
return wrapper
```

---

## Gotcha 3: forgetting to call the original

```python
def wrapper(*args, **kwargs):
    print("Before")
    return None
```

The original function never runs.

---

## Gotcha 4: forgetting to return the original result

The decorated function silently starts returning `None`.

---

## Gotcha 5: not accepting arbitrary arguments

A zero-argument wrapper breaks functions with parameters.

---

## Gotcha 6: not forwarding keyword arguments

```python
function(*args)
```

drops `kwargs`.

Correct:

```python
function(*args, **kwargs)
```

---

## Gotcha 7: missing `@wraps`

Metadata, introspection, documentation, and framework behavior may break.

---

## Gotcha 8: confusing decoration-time and call-time execution

The decorator factory runs during definition; the wrapper runs during calls.

---

## Gotcha 9: wrong stacking order

The outermost decorator runs first during calls but is applied last during decoration.

---

## Gotcha 10: using `@decorator()` when only `@decorator` is supported

The former calls the decorator with no function argument.

---

## Gotcha 11: using `@decorator` when a factory is required

A parameterized decorator expects configuration first.

---

## Gotcha 12: changing sync/async behavior

A sync wrapper around async code may return an unawaited coroutine.

---

## Gotcha 13: generator cleanup occurs too early

Wrapping generator creation is different from wrapping generator iteration.

---

## Gotcha 14: callable-class decorators may break method binding

They may need descriptor support.

---

## Gotcha 15: hidden state is shared

Closure or decorator-instance state persists across calls.

---

## Gotcha 16: wrappers can retain large objects

A decorator closure may keep:

- models;
    
- datasets;
    
- caches;
    
- database clients;
    
- GPU-related objects;
    

alive longer than expected.

---

## Gotcha 17: serialization problems

Nested wrappers often cannot be serialized by standard `pickle` as easily as top-level functions.

---

## Gotcha 18: import-time side effects

Decorators execute while modules and class bodies are being executed.

---

## Gotcha 19: modifying signatures or contracts silently

Argument and result transformations can confuse callers and type checkers.

---

## Gotcha 20: decorating framework-controlled methods carelessly

The wrapper may interfere with hooks, introspection, tracing, serialization, or optimization.

---

# 67. When decorators are appropriate

Use decorators when the same cross-cutting behavior applies to many functions:

```text
logging
timing
authorization
validation
caching
retry policy
transaction management
registration
metrics
tracing
resource setup and cleanup
```

The useful pattern is:

```text
core function:
    what the operation does

decorator:
    policy around how the operation runs
```

Example:

```text
save_model():
    performs model saving

@retry(...):
    controls transient retry behavior

@timed:
    measures duration

@require_permission:
    enforces access
```

---

# 68. When not to use decorators

Avoid decorators when:

- behavior applies to only one small function;
    
- the wrapper makes control flow invisible;
    
- call order becomes difficult to understand;
    
- state needs to be explicit;
    
- arguments or results change substantially;
    
- debugging becomes harder than duplicated code;
    
- framework integration may break;
    
- a context manager is clearer;
    
- composition or an ordinary function call is clearer.
    

Bad abstraction:

```python
@normalize
@validate
@retry
@cache
@log
@time
@transaction
def process(...):
    ...
```

This can become impossible to reason about without expanding seven wrapper layers.

Decorators are useful precisely because they hide repetitive mechanics. Too many decorators hide the program itself.

---

# Final mental model

```python
@decorator
def function(arguments):
    body
```

means:

```python
def function(arguments):
    body

function = decorator(function)
```

For a wrapper decorator:

```text
1. Function definition executes

2. Original function object is created

3. Decorator receives original function

4. Decorator creates wrapper function

5. Wrapper captures original through a closure

6. Decorator returns wrapper

7. Original name is rebound to wrapper

8. Caller invokes name

9. Wrapper executes

10. Wrapper may call original

11. Original result or modified result is returned
```

The central truth is:

> A decorator does not magically modify a function’s code. It receives the function object and rebinds the function’s name to whatever object the decorator returns.