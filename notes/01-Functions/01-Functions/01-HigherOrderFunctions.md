# Higher-Order Functions in Python

A **higher-order function** is a function that does at least one of these:

1. accepts another function or callable as an argument;
    
2. returns another function or callable.
    

```text
Normal function:

data ---> function ---> result


Higher-order function:

function ---> higher-order function ---> result

or

data ---> higher-order function ---> new function
```

Examples:

```python
def apply_twice(operation, value):
    return operation(operation(value))
```

`apply_twice()` is higher-order because it receives `operation`, which is another function.

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

`make_multiplier()` is higher-order because it returns `multiply`, another function.

---

# 1. Why Python can have higher-order functions

Python functions are **first-class objects**.

That means a function can be:

- stored in a variable;
    
- passed as an argument;
    
- returned from another function;
    
- stored in a list or dictionary;
    
- assigned as an object attribute;
    
- compared by identity;
    
- used as a dictionary key.
    

Example:

```python
def square(value):
    return value * value

operation = square
```

No function call happened here.

```text
square --------\
                +----> same function object
operation -----/
```

Check:

```python
print(operation is square)
```

Output:

```text
True
```

The difference between these two expressions is critical:

```python
operation = square
```

Store the function object.

```python
result = square(5)
```

Call the function and store its returned result.

---

# 2. Function object versus function call

Consider:

```python
def double(value):
    return value * 2
```

## Referencing the function

```python
operation = double
```

`operation` receives a reference to the function object.

## Calling the function

```python
result = double(10)
```

Python:

1. retrieves the function object;
    
2. creates or prepares its call frame;
    
3. binds `10` to `value`;
    
4. executes the function body;
    
5. returns `20`.
    

This mistake is common:

```python
def execute(operation, value):
    return operation(value)
```

Correct:

```python
execute(double, 10)
```

Incorrect:

```python
execute(double(), 10)
```

`double()` is called immediately, but it also lacks its required argument.

Another incorrect form:

```python
execute(double(10), 10)
```

Here, `double(10)` produces the integer `20`.

The call becomes conceptually:

```python
execute(20, 10)
```

Then inside:

```python
20(10)
```

This raises:

```text
TypeError: 'int' object is not callable
```

---

# 3. Basic higher-order function

```python
def apply_operation(operation, value):
    return operation(value)
```

Functions to pass:

```python
def square(value):
    return value * value


def double(value):
    return value * 2
```

Usage:

```python
print(apply_operation(square, 5))
print(apply_operation(double, 5))
```

Output:

```text
25
10
```

Binding:

```text
apply_operation(square, 5)

operation ---> square function object
value     ---> integer 5
```

Inside:

```python
operation(value)
```

becomes:

```python
square(5)
```

The higher-order function does not need to know the internal implementation of `square`.

It only requires a callable compatible with the expected interface.

---

# 4. A higher-order function can accept lambdas

```python
def apply_operation(operation, value):
    return operation(value)
```

Usage:

```python
result = apply_operation(
    lambda value: value**3,
    4,
)

print(result)
```

Output:

```text
64
```

The lambda expression creates a function object, and that object is passed to `apply_operation()`.

Conceptually:

```text
lambda expression
       |
       v
new function object
       |
       v
operation parameter
       |
       v
operation(4)
       |
       v
64
```

---

# 5. Higher-order functions accept callables, not only functions

Python has a broader concept called a **callable**.

A callable is an object that can be invoked with:

```python
object(...)
```

Functions are callable, but not every callable is a function.

Examples of callables:

- normal functions;
    
- lambda functions;
    
- bound methods;
    
- classes;
    
- objects implementing `__call__`;
    
- `functools.partial` objects;
    
- many built-in functions.
    

Check with:

```python
print(callable(len))
print(callable(int))
print(callable("hello"))
```

Output:

```text
True
True
False
```

Therefore, a more precise definition is:

> A Python higher-order function usually receives or returns callables, not necessarily only `function` objects.

---

# 6. Callable objects

A class can implement `__call__`:

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, value):
        return value * self.factor
```

Usage:

```python
triple = Multiplier(3)

print(triple(10))
```

Output:

```text
30
```

Internally:

```text
triple(10)

approximately invokes

type(triple).__call__(triple, 10)
```

Now pass it to a higher-order function:

```python
def apply_operation(operation, value):
    return operation(value)


triple = Multiplier(3)

print(apply_operation(triple, 10))
```

Output:

```text
30
```

This is useful when the operation needs persistent configuration or state.

Compared with a closure:

```python
def make_multiplier(factor):
    return lambda value: value * factor
```

Callable class:

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, value):
        return value * self.factor
```

Both create configurable callables.

The class is often better when the operation has:

- several configuration values;
    
- mutable state;
    
- multiple helper methods;
    
- debugging requirements;
    
- serialization requirements.
    

---

# 7. Returning functions

A higher-order function may create and return another function.

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

Usage:

```python
double = make_multiplier(2)
triple = make_multiplier(3)

print(double(10))
print(triple(10))
```

Output:

```text
20
30
```

Important:

```python
return multiply
```

returns the function object.

This would be different:

```python
return multiply(10)
```

That calls the inner function immediately and returns its result.

---

# 8. Returned functions and closures

In:

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

The inner function uses `factor`, which belongs to the enclosing function.

After `make_multiplier()` finishes, its normal execution frame ends. But the inner function still requires `factor`.

Python stores it in a closure cell:

```text
double
  |
  v
PyFunctionObject
  |
  +-- __code__
  |
  +-- __closure__
          |
          v
       tuple of cells
          |
          v
       cell containing 2
```

Inspect:

```python
double = make_multiplier(2)

print(double.__closure__)
print(double.__closure__[0].cell_contents)
```

The cell contains:

```text
2
```

Therefore:

```text
Higher-order function
        +
Nested function
        +
Captured enclosing variable
        =
Closure factory
```

Not every returned function is necessarily a closure.

Example:

```python
def create_function():
    def greet():
        return "hello"

    return greet
```

`greet()` does not capture any enclosing local variable, so its `__closure__` may be `None`.

---

# 9. Function factory

A function that creates configured functions is often called a **function factory**.

```python
def make_power(exponent):
    def power(base):
        return base**exponent

    return power
```

Usage:

```python
square = make_power(2)
cube = make_power(3)
fourth_power = make_power(4)

print(square(5))
print(cube(5))
print(fourth_power(5))
```

Output:

```text
25
125
625
```

Visual model:

```text
make_power(2) ---> function configured with exponent 2
make_power(3) ---> function configured with exponent 3
make_power(4) ---> function configured with exponent 4
```

This separates two stages:

```text
Configuration stage:
    make_power(3)

Execution stage:
    cube(5)
```

---

# 10. Higher-order function taking multiple functions

```python
def compose(first, second):
    def combined(value):
        return first(second(value))

    return combined
```

Functions:

```python
def double(value):
    return value * 2


def add_one(value):
    return value + 1
```

Create composition:

```python
double_after_add_one = compose(double, add_one)
```

Call:

```python
print(double_after_add_one(5))
```

Execution:

```text
input 5
   |
   v
add_one(5)
   |
   v
6
   |
   v
double(6)
   |
   v
12
```

Notice the order:

```python
first(second(value))
```

The inner function executes first.

This resembles mathematical composition:

```text
(first o second)(x) = first(second(x))
```

---

# 11. A general composition function

```python
def compose(*functions):
    def composed(value):
        result = value

        for function in reversed(functions):
            result = function(result)

        return result

    return composed
```

Usage:

```python
def add_one(value):
    return value + 1


def double(value):
    return value * 2


def square(value):
    return value * value


operation = compose(square, double, add_one)

print(operation(3))
```

Execution:

```text
3
|
+-- add_one ---> 4
|
+-- double ----> 8
|
+-- square ----> 64
```

Result:

```text
64
```

---

# 12. Callback functions

A callback is a callable passed to another component so it can be called later.

```python
def process_data(data, on_complete):
    result = [value * 2 for value in data]
    on_complete(result)
```

Callback:

```python
def show_result(result):
    print("Completed:", result)
```

Usage:

```python
process_data([1, 2, 3], show_result)
```

Output:

```text
Completed: [2, 4, 6]
```

Timeline:

```text
Caller passes callback
        |
        v
process_data starts
        |
        v
data processing happens
        |
        v
process_data invokes callback
        |
        v
caller-defined behavior runs
```

Callbacks are used in:

- graphical interfaces;
    
- network libraries;
    
- event systems;
    
- training loops;
    
- logging;
    
- model hooks;
    
- web servers;
    
- asynchronous programming.
    

---

# 13. Callback does not automatically mean asynchronous

This code uses a callback:

```python
def process(value, callback):
    result = value * 2
    callback(result)
```

But everything executes synchronously on the current thread.

```text
process starts
    |
    v
calculation
    |
    v
callback runs immediately
    |
    v
process returns
```

A callback is simply a passed callable.

It becomes asynchronous only when an event loop, thread, process, operating-system event or another scheduling mechanism invokes it later.

---

# 14. Strategy pattern using higher-order functions

Suppose you want different discount strategies:

```python
def regular_discount(price):
    return price


def student_discount(price):
    return price * 0.8


def festival_discount(price):
    return price * 0.7
```

Higher-order function:

```python
def calculate_price(price, discount_strategy):
    return discount_strategy(price)
```

Usage:

```python
print(calculate_price(1000, regular_discount))
print(calculate_price(1000, student_discount))
print(calculate_price(1000, festival_discount))
```

Output:

```text
1000
800.0
700.0
```

Instead of hardcoding:

```python
if discount_type == "student":
    ...
elif discount_type == "festival":
    ...
```

you inject the behavior as a function.

This is the strategy design pattern using first-class functions.

---

# 15. Function dispatch tables

Functions can be stored in dictionaries:

```python
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def multiply(a, b):
    return a * b
```

Dispatch table:

```python
operations = {
    "add": add,
    "subtract": subtract,
    "multiply": multiply,
}
```

Higher-order dispatcher:

```python
def calculate(operation_name, a, b):
    operation = operations[operation_name]
    return operation(a, b)
```

Usage:

```python
print(calculate("multiply", 4, 5))
```

Output:

```text
20
```

Execution:

```text
"multiply"
    |
    v
dictionary lookup
    |
    v
multiply function object
    |
    v
multiply(4, 5)
```

The dispatcher behaves as a higher-order mechanism because it retrieves and invokes function objects.

---

# 16. `map()` as a higher-order function

`map()` accepts:

1. a callable;
    
2. one or more iterables.
    

```python
numbers = [1, 2, 3, 4]

result = map(lambda value: value * value, numbers)
```

Conceptually:

```text
1 ---> lambda ---> 1
2 ---> lambda ---> 4
3 ---> lambda ---> 9
4 ---> lambda ---> 16
```

`map()` is lazy. It returns a map iterator:

```python
print(result)
```

Something like:

```text
<map object at ...>
```

Consume it:

```python
print(list(result))
```

Output:

```text
[1, 4, 9, 16]
```

After consumption:

```python
print(list(result))
```

Output:

```text
[]
```

The map iterator is exhausted.

---

# 17. `map()` with multiple iterables

```python
left = [1, 2, 3]
right = [10, 20, 30]

result = map(lambda a, b: a + b, left, right)

print(list(result))
```

Output:

```text
[11, 22, 33]
```

Conceptually:

```text
lambda(1, 10)
lambda(2, 20)
lambda(3, 30)
```

Like `zip()`, `map()` stops when the shortest iterable is exhausted.

```python
left = [1, 2, 3]
right = [10]

print(list(map(lambda a, b: a + b, left, right)))
```

Output:

```text
[11]
```

This silent truncation can hide data-length bugs.

---

# 18. `map()` versus comprehension

Using `map()`:

```python
squares = list(map(lambda value: value * value, numbers))
```

Using comprehension:

```python
squares = [value * value for value in numbers]
```

The comprehension is normally clearer.

`map()` is useful when you already have a named callable:

```python
names = ["alice", "bob", "charlie"]

upper_names = list(map(str.upper, names))
```

This is clean because no lambda is needed.

Unnecessary:

```python
upper_names = list(map(lambda name: name.upper(), names))
```

Prefer:

```python
upper_names = list(map(str.upper, names))
```

or:

```python
upper_names = [name.upper() for name in names]
```

---

# 19. `filter()` as a higher-order function

`filter()` accepts a predicate callable.

A predicate is a function whose result is interpreted as true or false.

```python
numbers = [1, 2, 3, 4, 5, 6]

result = filter(
    lambda value: value % 2 == 0,
    numbers,
)
```

Consume:

```python
print(list(result))
```

Output:

```text
[2, 4, 6]
```

Conceptually:

```text
value ---> predicate ---> truthiness

1 ---> False ---> discard
2 ---> True  ---> keep
3 ---> False ---> discard
4 ---> True  ---> keep
```

`filter()` also returns a lazy one-shot iterator.

---

# 20. `filter(None, iterable)`

If the function argument is `None`, `filter()` keeps truthy elements:

```python
values = [0, 1, "", "hello", None, [], [1], False, True]

result = filter(None, values)

print(list(result))
```

Output:

```text
[1, 'hello', [1], True]
```

This removes all falsy values, not just `None`.

That can be dangerous.

Suppose `0` is valid data:

```python
measurements = [0, None, 5, 10]
```

This:

```python
list(filter(None, measurements))
```

produces:

```text
[5, 10]
```

It incorrectly removes valid `0`.

To remove only `None`:

```python
[value for value in measurements if value is not None]
```

---

# 21. `filter()` versus comprehension

Using `filter()`:

```python
even_numbers = list(
    filter(lambda value: value % 2 == 0, numbers)
)
```

Using comprehension:

```python
even_numbers = [
    value
    for value in numbers
    if value % 2 == 0
]
```

The comprehension is usually more readable.

Higher-order functions are tools, not automatically the best syntax.

---

# 22. `reduce()` as a higher-order function

`reduce()` repeatedly combines values.

```python
from functools import reduce

numbers = [1, 2, 3, 4]

result = reduce(
    lambda accumulated, current: accumulated + current,
    numbers,
)
```

Execution:

```text
Step 1:
    accumulated = 1
    current     = 2
    result      = 3

Step 2:
    accumulated = 3
    current     = 3
    result      = 6

Step 3:
    accumulated = 6
    current     = 4
    result      = 10
```

Final result:

```text
10
```

Equivalent conceptually:

```text
(((1 + 2) + 3) + 4)
```

---

# 23. `reduce()` with an initializer

```python
result = reduce(
    lambda accumulated, current: accumulated + current,
    [1, 2, 3],
    100,
)
```

Execution begins with:

```text
accumulated = 100
current     = 1
```

Result:

```text
106
```

The initializer is especially important for empty iterables.

Without initializer:

```python
reduce(lambda a, b: a + b, [])
```

Raises:

```text
TypeError: reduce() of empty iterable with no initial value
```

With initializer:

```python
reduce(lambda a, b: a + b, [], 0)
```

Returns:

```text
0
```

---

# 24. Prefer specialized reductions when they exist

Instead of:

```python
reduce(lambda a, b: a + b, numbers)
```

use:

```python
sum(numbers)
```

Instead of:

```python
reduce(lambda a, b: a * b, numbers)
```

use:

```python
import math

math.prod(numbers)
```

Instead of manually reducing Boolean values, use:

```python
all(values)
any(values)
```

Specialized operations are usually:

- clearer;
    
- less error-prone;
    
- potentially faster;
    
- better optimized.
    

---

# 25. `sorted()` is a higher-order function

`sorted()` accepts a `key` callable:

```python
students = [
    {"name": "Aman", "score": 75},
    {"name": "Riya", "score": 92},
    {"name": "Karan", "score": 84},
]

ordered = sorted(
    students,
    key=lambda student: student["score"],
)
```

The key callable transforms each element into a comparison key.

```text
student object ---> key function ---> score
```

Conceptually:

```text
Aman  ---> 75
Riya  ---> 92
Karan ---> 84
```

Python sorts using those extracted values.

An important property: the key function is generally called once per element, not every time two elements are compared.

Conceptually, Python uses a decorate-sort-undecorate strategy:

```text
Original values
    |
    v
(value, key(value))
    |
    v
sort by generated key
    |
    v
return original values
```

---

# 26. `min()` and `max()` are higher-order functions

```python
best_student = max(
    students,
    key=lambda student: student["score"],
)
```

The `key` callable decides what property is compared.

Without `key`, Python compares the elements themselves.

With `key`:

```text
student ---> score ---> comparison
```

The returned value is still the original student dictionary, not the score.

---

# 27. `any()` and `all()` are related but not directly higher-order

These functions accept iterables, not predicate functions:

```python
any(values)
all(values)
```

You combine them with generator expressions:

```python
numbers = [2, 4, 6]

all_even = all(
    value % 2 == 0
    for value in numbers
)
```

This resembles passing a predicate, but technically `all()` receives a generator of Boolean-like results.

Equivalent conceptual pipeline:

```text
values
  |
  v
predicate expression
  |
  v
Boolean stream
  |
  v
all()
```

Both short-circuit.

---

# 28. Decorators are higher-order functions

A decorator receives a function and returns a replacement callable.

```python
def trace(function):
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)

        result = function(*args, **kwargs)

        print("Returned:", result)
        return result

    return wrapper
```

Apply manually:

```python
def add(a, b):
    return a + b


add = trace(add)
```

Execution:

```text
original add function
       |
       v
trace(add)
       |
       v
wrapper function returned
       |
       v
name add rebound to wrapper
```

Decorator syntax:

```python
@trace
def add(a, b):
    return a + b
```

is approximately equivalent to:

```python
def add(a, b):
    return a + b

add = trace(add)
```

Therefore, decorators are one of the most important practical uses of higher-order functions.

---

# 29. Decorator call chain

After decoration:

```python
@trace
def add(a, b):
    return a + b
```

Calling:

```python
add(2, 3)
```

actually invokes:

```text
name add
   |
   v
wrapper function
   |
   +-- logs call
   |
   +-- invokes original add
   |
   +-- logs result
   |
   v
returns 5
```

The wrapper closes over the original function.

```text
wrapper.__closure__
          |
          v
cell containing original add function
```

---

# 30. Preserving function metadata with `wraps`

Without special handling:

```python
print(add.__name__)
```

may output:

```text
wrapper
```

The decorated function has lost visible metadata.

Use `functools.wraps`:

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)
        return function(*args, **kwargs)

    return wrapper
```

`wraps()` is itself related to higher-order programming: it returns a decorator configured with the original function’s metadata.

It preserves attributes such as:

- `__name__`;
    
- `__qualname__`;
    
- `__doc__`;
    
- `__annotations__`;
    
- `__wrapped__`.
    

---

# 31. Parameterized decorators

A parameterized decorator adds another function layer.

```python
from functools import wraps


def repeat(times):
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
def greet():
    print("Hello")
```

Expansion:

```python
greet = repeat(3)(greet)
```

Layers:

```text
repeat(3)
    |
    v
decorator

decorator(greet)
    |
    v
wrapper
```

This is a higher-order function returning a higher-order function that returns another function.

---

# 32. `functools.partial`

`partial()` creates a new callable with some arguments pre-filled.

```python
from functools import partial


def power(base, exponent):
    return base**exponent
```

Create specialized callables:

```python
square = partial(power, exponent=2)
cube = partial(power, exponent=3)
```

Usage:

```python
print(square(5))
print(cube(5))
```

Output:

```text
25
125
```

Conceptually:

```text
square(5)

becomes

power(5, exponent=2)
```

This is higher-order behavior because `partial()` accepts a callable and returns another callable.

---

# 33. Closure versus `partial`

Closure:

```python
def make_power(exponent):
    def power(base):
        return base**exponent

    return power
```

Partial:

```python
from functools import partial


def power(base, exponent):
    return base**exponent


square = partial(power, exponent=2)
```

Use a closure when:

- configuration affects custom logic;
    
- you need hidden state;
    
- you need several captured values;
    
- behavior requires more than pre-filling arguments.
    

Use `partial()` when:

- you only need to fix some arguments;
    
- the original function already performs the correct operation;
    
- you want to avoid a useless wrapper lambda.
    

---

# 34. Higher-order functions and type hints

Basic typing:

```python
from collections.abc import Callable


def apply_operation(
    operation: Callable[[int], int],
    value: int,
) -> int:
    return operation(value)
```

Meaning:

```text
operation:
    accepts one int
    returns one int
```

For two arguments:

```python
def calculate(
    operation: Callable[[int, int], int],
    a: int,
    b: int,
) -> int:
    return operation(a, b)
```

A function factory:

```python
def make_multiplier(
    factor: int,
) -> Callable[[int], int]:
    def multiply(value: int) -> int:
        return value * factor

    return multiply
```

The annotation describes the callable’s expected signature.

It does not enforce it at runtime.

---

# 35. Flexible callable typing with `Protocol`

`Callable` can become insufficient for complex callable interfaces.

```python
from typing import Protocol


class Metric(Protocol):
    def __call__(
        self,
        predicted: list[float],
        actual: list[float],
    ) -> float:
        ...
```

Higher-order evaluator:

```python
def evaluate(
    predicted: list[float],
    actual: list[float],
    metric: Metric,
) -> float:
    return metric(predicted, actual)
```

Both a function and callable object can satisfy this protocol structurally.

---

# 36. Internal object model

Consider:

```python
def apply_operation(operation, value):
    return operation(value)


def square(value):
    return value * value


apply_operation(square, 5)
```

At the call site:

```text
Argument 0:
    pointer/reference to square PyFunctionObject

Argument 1:
    pointer/reference to PyLongObject 5
```

Inside `apply_operation`:

```text
local slot operation ---> square function object
local slot value     ---> integer 5
```

Then:

```python
operation(value)
```

Conceptually:

1. load callable from local slot;
    
2. load argument from local slot;
    
3. execute Python’s call machinery;
    
4. bind argument to the target function’s parameter;
    
5. execute target code;
    
6. receive returned object.
    

Approximate bytecode shape depends on Python version, but conceptually resembles:

```text
PUSH_NULL
LOAD_FAST       operation
LOAD_FAST       value
CALL
RETURN_VALUE
```

The higher-order function does not copy the passed function’s bytecode. It stores and invokes a reference to the callable object.

---

# 37. Call overhead

Suppose:

```python
def apply_operation(operation, value):
    return operation(value)
```

Using:

```python
apply_operation(square, 5)
```

creates two Python-level calls:

```text
Call 1:
    apply_operation(...)

Call 2:
    operation(value)
```

A direct call:

```python
square(5)
```

has only one Python-level function call.

Therefore, higher-order abstraction may introduce call overhead.

For normal application code, this is usually insignificant.

In millions of element-wise operations, it can matter.

This is why:

```python
result = [operation(value) for value in huge_data]
```

may be much slower than a vectorized NumPy operation.

---

# 38. Higher-order functions do not make code automatically fast

This:

```python
result = list(map(lambda x: x * 2, numbers))
```

still invokes Python logic for each element.

```text
element 1 ---> Python callable
element 2 ---> Python callable
element 3 ---> Python callable
...
```

NumPy:

```python
result = array * 2
```

typically performs one Python API call followed by a compiled loop:

```text
Python
  |
  v
NumPy operation
  |
  v
compiled C/SIMD loop over numeric buffer
```

Functional style and vectorization are not the same thing.

---

# 39. Higher-order functions in AI/ML

They appear everywhere.

## Loss functions

```python
def train_step(model, inputs, targets, loss_function):
    predictions = model(inputs)
    loss = loss_function(predictions, targets)

    return loss
```

The training code does not need to know which loss is used.

You can inject:

```text
mean squared error
cross-entropy
Huber loss
custom loss
```

---

## Activation functions

```python
def layer_output(values, activation):
    linear_output = compute_linear(values)
    return activation(linear_output)
```

Possible activations:

```python
relu
sigmoid
tanh
gelu
```

---

## Metrics

```python
def evaluate(predictions, targets, metric):
    return metric(predictions, targets)
```

Possible metrics:

```text
accuracy
precision
recall
F1
mean absolute error
```

---

## Data transformations

```python
def transform_dataset(dataset, transform):
    return [transform(item) for item in dataset]
```

Possible transforms:

```text
normalization
tokenization
augmentation
feature extraction
```

---

## Training callbacks

```python
def train(model, epochs, on_epoch_end=None):
    for epoch in range(epochs):
        loss = run_epoch(model)

        if on_epoch_end is not None:
            on_epoch_end(epoch, loss)
```

Usage:

```python
def log_epoch(epoch, loss):
    print(f"Epoch {epoch}: loss={loss}")


train(model, epochs=10, on_epoch_end=log_epoch)
```

Callbacks can implement:

- logging;
    
- checkpoint saving;
    
- early stopping;
    
- learning-rate changes;
    
- visualization;
    
- experiment tracking.
    

---

# 40. PyTorch modules are callable objects

A PyTorch model is generally an instance of `nn.Module`.

You write:

```python
predictions = model(inputs)
```

The model is not usually a plain Python function. It is a callable object.

Conceptually:

```text
model(inputs)
    |
    v
nn.Module.__call__
    |
    +-- manages hooks
    +-- handles framework machinery
    +-- calls forward(inputs)
```

A training function accepting `model` is therefore operating on a callable:

```python
def predict(model, inputs):
    return model(inputs)
```

Higher-order patterns in Python are broader than simply passing `def` functions.

---

# 41. Scikit-Learn callbacks and scoring functions

A scoring function may be passed into evaluation or search logic.

Conceptually:

```python
def cross_validate(model, dataset, scoring):
    ...
    score = scoring(actual, predicted)
    ...
```

This allows the same validation framework to use different evaluation behavior.

But libraries often require a particular signature. Passing a callable with the wrong argument order causes runtime failure.

---

# 42. The signature compatibility problem

Consider:

```python
def apply_binary(operation, a, b):
    return operation(a, b)
```

Correct callable:

```python
def add(a, b):
    return a + b
```

Incorrect callable:

```python
def square(value):
    return value * value
```

This fails:

```python
apply_binary(square, 2, 3)
```

because `square()` accepts one argument but receives two.

Higher-order functions create a contract:

```text
Expected callable:
    number of arguments
    argument meaning
    return value meaning
    exceptions
    side effects
```

Python does not enforce this contract at compilation time.

Type hints and tests help, but runtime errors remain possible.

---

# 43. Late-binding closure gotcha

```python
operations = []

for factor in range(1, 4):
    operations.append(
        lambda value: value * factor
    )
```

After the loop:

```python
print([operation(10) for operation in operations])
```

Output:

```text
[30, 30, 30]
```

All lambdas reference the same final `factor`, which is `3`.

Fix:

```python
operations = []

for factor in range(1, 4):
    operations.append(
        lambda value, factor=factor: value * factor
    )
```

Now:

```text
[10, 20, 30]
```

Function factories are often clearer:

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply


operations = [
    make_multiplier(factor)
    for factor in range(1, 4)
]
```

---

# 44. Captured mutable state

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment
```

Usage:

```python
counter = make_counter()

print(counter())
print(counter())
print(counter())
```

Output:

```text
1
2
3
```

The returned function owns hidden mutable closure state.

```text
counter function
      |
      v
closure cell
      |
      v
count integer reference
```

Each `count += 1` creates a new integer and updates the cell because integers are immutable.

This is useful, but hidden state can complicate:

- testing;
    
- concurrency;
    
- debugging;
    
- serialization;
    
- reproducibility.
    

In ML, hidden mutable state can be especially dangerous when reproducibility matters.

---

# 45. Exceptions propagate through higher-order functions

```python
def apply(operation, value):
    return operation(value)


def reciprocal(value):
    return 1 / value
```

Call:

```python
apply(reciprocal, 0)
```

The `ZeroDivisionError` originates inside `reciprocal`, passes through `apply`, and reaches the caller unless handled.

```text
caller
  |
  v
apply
  |
  v
reciprocal
  |
  v
ZeroDivisionError
  |
  v
propagates outward
```

A higher-order function may choose to handle errors:

```python
def safe_apply(operation, value, default=None):
    try:
        return operation(value)
    except Exception:
        return default
```

But broad exception swallowing is dangerous because it hides programming bugs.

Better:

```python
def safe_apply(operation, value, default=None):
    try:
        return operation(value)
    except (ValueError, TypeError):
        return default
```

Catch only expected failures.

---

# 46. Side effects and evaluation order

Suppose:

```python
def process(values, operation):
    return [operation(value) for value in values]
```

Callback:

```python
def noisy_double(value):
    print("Processing:", value)
    return value * 2
```

The operation has a side effect.

Higher-order functions do not guarantee purity.

In this case, iteration order affects visible output.

With lazy functions like `map()`, side effects do not happen until the iterator is consumed:

```python
mapped = map(noisy_double, [1, 2, 3])
```

Nothing has been printed yet.

Now:

```python
next(mapped)
```

prints only:

```text
Processing: 1
```

Laziness changes the timing of side effects.

---

# 47. Reusing exhausted higher-order iterators

```python
mapped = map(lambda x: x * 2, [1, 2, 3])

print(list(mapped))
print(list(mapped))
```

Output:

```text
[2, 4, 6]
[]
```

The transformation function is not the issue. The `map` object is a one-shot iterator.

The same applies to `filter()`.

Create it again if you need a second pass, or materialize it once:

```python
mapped_values = list(
    map(lambda x: x * 2, [1, 2, 3])
)
```

---

# 48. Passing bound methods

```python
class Logger:
    def write(self, message):
        print("LOG:", message)
```

Instance:

```python
logger = Logger()
```

Pass its bound method:

```python
def run(callback):
    callback("Operation completed")


run(logger.write)
```

`logger.write` is a bound method object.

It remembers the instance:

```text
bound method
    |
    +-- function: Logger.write
    |
    +-- self: logger instance
```

When called:

```python
callback("Operation completed")
```

Python effectively invokes:

```python
Logger.write(logger, "Operation completed")
```

---

# 49. Classes can be passed as callables

Classes are callable because calling a class creates an instance.

```python
def create(factory, value):
    return factory(value)
```

Usage:

```python
number = create(int, "42")
text = create(str, 42)

print(number)
print(text)
```

Output:

```text
42
42
```

Types differ:

```python
print(type(number))
print(type(text))
```

Output:

```text
<class 'int'>
<class 'str'>
```

Here, `factory` is a class object, not a function object.

This pattern is common in dependency injection and object factories.

---

# 50. Higher-order function versus ordinary wrapper

This is technically higher-order:

```python
def run(function):
    return function()
```

But it may not add meaningful value.

Higher-order abstraction is useful when it provides something such as:

- policy;
    
- repeated behavior;
    
- lifecycle management;
    
- logging;
    
- retries;
    
- validation;
    
- timing;
    
- transformation;
    
- configuration;
    
- delayed execution.
    

Useless abstraction:

```python
def call_it(function):
    return function()
```

Useful abstraction:

```python
import time


def measure_time(function, *args, **kwargs):
    start = time.perf_counter()
    result = function(*args, **kwargs)
    duration = time.perf_counter() - start

    return result, duration
```

---

# 51. Retry higher-order function

```python
def retry(operation, attempts):
    last_error = None

    for _ in range(attempts):
        try:
            return operation()
        except Exception as error:
            last_error = error

    raise last_error
```

Usage:

```python
result = retry(fetch_data, attempts=3)
```

This higher-order function controls the execution policy around another operation.

Production-quality retry logic also needs:

- specific exception types;
    
- delay or exponential backoff;
    
- maximum timeout;
    
- logging;
    
- cancellation;
    
- idempotency awareness.
    

Blindly retrying every exception can repeat dangerous side effects.

---

# 52. Timing decorator or timing HOF

Direct higher-order function:

```python
import time


def timed_call(function, *args, **kwargs):
    start = time.perf_counter()

    result = function(*args, **kwargs)

    elapsed = time.perf_counter() - start
    return result, elapsed
```

Usage:

```python
result, elapsed = timed_call(sum, range(1_000_000))
```

Decorator form:

```python
from functools import wraps
import time


def timed(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = function(*args, **kwargs)
        elapsed = time.perf_counter() - start

        print(f"{function.__name__}: {elapsed:.6f}s")
        return result

    return wrapper
```

Both use the same first-class callable principle.

---

# 53. Asynchronous callable gotcha

Suppose:

```python
async def fetch_data():
    return "data"
```

Higher-order function:

```python
def run(operation):
    return operation()
```

Call:

```python
result = run(fetch_data)
```

`result` is a coroutine object, not `"data"`.

```text
run(fetch_data)
       |
       v
fetch_data()
       |
       v
coroutine object
```

An async-aware higher-order function must await it:

```python
async def run_async(operation):
    return await operation()
```

A generic framework may need to distinguish synchronous and asynchronous callables.

Do not assume all callables return completed values.

---

# 54. Serialization and multiprocessing

Lambdas, nested functions and closures can be problematic with standard `pickle`.

Problematic:

```python
operation = lambda x: x * 2
```

Also potentially problematic:

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

The returned nested function may not be pickleable using standard function-by-name serialization.

Safer for multiprocessing and distributed ML:

```python
def double(value):
    return value * 2
```

Top-level named functions are generally easier to serialize.

Callable classes are also often useful:

```python
class Multiply:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, value):
        return value * self.factor
```

This matters for:

- process pools;
    
- Windows multiprocessing;
    
- PyTorch `DataLoader` workers;
    
- distributed task queues;
    
- saved ML pipelines.
    

---

# 55. C++ comparison

C++ supports several higher-order mechanisms.

## Function pointer

```cpp
int square(int value) {
    return value * value;
}

int apply(int (*operation)(int), int value) {
    return operation(value);
}
```

Usage:

```cpp
apply(square, 5);
```

This resembles passing a Python function.

## `std::function`

```cpp
#include <functional>

int apply(
    const std::function<int(int)>& operation,
    int value
) {
    return operation(value);
}
```

This can hold functions, lambdas and callable objects.

## Template callable

```cpp
template <typename Operation>
int apply(Operation operation, int value) {
    return operation(value);
}
```

The compiler can specialize and inline the callable.

Python equivalent:

```python
def apply(operation, value):
    return operation(value)
```

But Python performs dynamic runtime dispatch.

---

# 56. Python versus C++ higher-order behavior

```text
Python:
    callable is a heap object
    argument checking happens at runtime
    callable dispatch happens dynamically
    closures use cells
    no compiler inlining in ordinary CPython
    easier and more flexible
    higher runtime overhead

C++:
    function pointer/std::function/template/lambda
    signatures checked at compile time
    templates can inline callable behavior
    explicit capture rules
    lower-level control
    usually lower overhead
```

Python trades compile-time guarantees and raw speed for flexibility.

---

# 57. Common gotchas

## Passing result instead of function

Wrong:

```python
process(square(5))
```

when the API expects:

```python
process(square)
```

---

## Forgetting to call the passed function

```python
def apply(operation, value):
    return operation
```

This returns the callable itself.

Correct:

```python
def apply(operation, value):
    return operation(value)
```

---

## Calling too early

Wrong:

```python
callbacks.append(save_result())
```

This executes `save_result` immediately and stores its return value.

Correct:

```python
callbacks.append(save_result)
```

---

## Wrong callable signature

```python
def apply(operation):
    return operation(1, 2)
```

Passing a one-argument function fails.

---

## Late-bound closure variables

Functions created inside loops may all observe the final loop value.

---

## Hidden state

Closures and callable objects may retain state across calls, making behavior non-obvious.

---

## Lazy iterator consumption

`map()` and `filter()` do nothing until consumed and cannot be reused after exhaustion.

---

## Serialization failure

Lambdas and nested functions may break multiprocessing or model persistence.

---

## Excessive abstraction

Passing functions everywhere can make simple logic harder to follow.

---

## Per-element Python overhead

Higher-order element processing is not equivalent to NumPy vectorization.

---

# 58. When higher-order functions are useful

Use them when behavior should be configurable:

```text
Same control flow
Different operation
```

Examples:

```text
sorting algorithm + custom key
training loop + custom loss
evaluation loop + custom metric
data loader + custom transform
retry system + arbitrary operation
event system + callback
decorator + wrapped function
```

They help separate:

```text
What should happen?
```

from:

```text
When and how should it happen?
```

---

# 59. When not to use them

Do not introduce a higher-order function merely to appear advanced.

Bad abstraction:

```python
def execute_binary_operation(operation, a, b):
    return operation(a, b)


result = execute_binary_operation(
    lambda x, y: x + y,
    2,
    3,
)
```

For one simple addition:

```python
result = 2 + 3
```

is better.

Higher-order functions are valuable when they reduce duplication or enable genuine interchangeable behavior.

---

# 60. Final mental model

```text
A function is an object.

Function object
    |
    +-- can be stored
    +-- can be passed
    +-- can be returned
    +-- can be captured
    +-- can be invoked later
```

A higher-order function:

```text
Input:
    callable object
        and/or
Output:
    callable object
```

Full example:

```python
def make_transformer(preprocess, operation, postprocess):
    def transform(value):
        value = preprocess(value)
        value = operation(value)
        value = postprocess(value)

        return value

    return transform
```

Usage:

```python
def strip_text(value):
    return value.strip()


def normalize_text(value):
    return value.lower()


def add_prefix(value):
    return f"processed:{value}"


transform = make_transformer(
    strip_text,
    normalize_text,
    add_prefix,
)

print(transform("  HELLO  "))
```

Output:

```text
processed:hello
```

Internal flow:

```text
"  HELLO  "
      |
      v
strip_text
      |
      v
"HELLO"
      |
      v
normalize_text
      |
      v
"hello"
      |
      v
add_prefix
      |
      v
"processed:hello"
```

The central idea is:

> A higher-order function treats behavior itself as data: it can receive behavior, store behavior, combine behavior, delay behavior and return newly configured behavior.