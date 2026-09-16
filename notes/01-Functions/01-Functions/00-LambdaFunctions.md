# Lambda Functions in Python

A lambda is a compact way to create a normal Python function object using an **expression** rather than a `def` statement.

Basic syntax:

```python
lambda parameters: expression
```

Example:

```python
square = lambda x: x * x

print(square(5))
```

Output:

```text
25
```

Equivalent `def`:

```python
def square(x):
    return x * x
```

The essential transformation is:

```text
lambda x: x * x

approximately means

def <unnamed>(x):
    return x * x
```

The `return` is implicit.

---

# 1. Lambda is an expression, while `def` is a statement

This is the most important distinction.

## `def` is a statement

```python
def add(a, b):
    return a + b
```

Executing the `def` statement:

1. creates a function object;
    
2. binds that function object to the name `add`.
    

## Lambda is an expression

```python
lambda a, b: a + b
```

Evaluating the lambda expression creates and returns a function object.

It does not automatically store that object anywhere.

```python
lambda a, b: a + b
```

The function is created and then immediately becomes unreachable because nothing refers to it.

Normally, you either assign it:

```python
add = lambda a, b: a + b
```

pass it somewhere:

```python
sorted(records, key=lambda record: record["score"])
```

or immediately call it:

```python
result = (lambda a, b: a + b)(10, 20)
```

---

# 2. Lambda creates a real function object

A lambda is not a special lightweight callback object.

```python
def normal(x):
    return x * 2

anonymous = lambda x: x * 2

print(type(normal))
print(type(anonymous))
```

Both produce:

```text
<class 'function'>
<class 'function'>
```

Both are ordinary `PyFunctionObject` instances in CPython.

Conceptually:

```text
name "anonymous"
      |
      v
+-------------------------+
| PyFunctionObject        |
+-------------------------+
| __code__                | ---> PyCodeObject
| __globals__             | ---> module namespace dictionary
| __defaults__            | ---> positional defaults
| __kwdefaults__          | ---> keyword-only defaults
| __closure__             | ---> captured cell objects
| __name__ = "<lambda>"   |
+-------------------------+
```

A lambda has the same major machinery as a function created by `def`.

---

# 3. Lambda has an implicit return

The expression after `:` becomes the returned result.

```python
double = lambda x: x * 2
```

Equivalent:

```python
def double(x):
    return x * 2
```

Another example:

```python
is_even = lambda number: number % 2 == 0
```

Equivalent:

```python
def is_even(number):
    return number % 2 == 0
```

The result is not automatically converted to `bool`. It returns whatever the expression produces.

```python
identity = lambda value: value

print(identity(10))
print(identity("hello"))
print(identity([1, 2]))
```

Output:

```text
10
hello
[1, 2]
```

---

# 4. Lambda body must be one expression

A lambda may contain exactly one expression.

Valid:

```python
lambda x: x + 1
```

Valid:

```python
lambda x: x if x >= 0 else -x
```

Valid:

```python
lambda x: [item * 2 for item in x]
```

Invalid:

```python
lambda x:
    y = x + 1
    return y
```

Invalid:

```python
lambda x: return x + 1
```

Invalid:

```python
lambda x: x = x + 1
```

The following constructs are statements and cannot appear directly as the lambda body:

```text
return
normal assignment =
for statement
while statement
if statement
try/except
with
import
class
def
raise
assert
del
global
nonlocal
```

However, expression versions of some operations are allowed.

---

# 5. One expression does not necessarily mean one physical line

This is valid:

```python
classify = lambda value: (
    "positive"
    if value > 0
    else "zero"
    if value == 0
    else "negative"
)
```

It spans multiple physical lines, but the body remains one conditional expression.

Therefore, the precise rule is:

> A lambda supports one expression, not necessarily one line.

Still, when a lambda needs complex formatting like this, a normal function is usually clearer.

---

# 6. Lambda can use the full parameter system

Lambda supports nearly the same parameter grammar as `def`.

## Positional parameters

```python
add = lambda a, b: a + b
```

## Default parameters

```python
power = lambda base, exponent=2: base**exponent

print(power(5))
print(power(5, 3))
```

Output:

```text
25
125
```

## Positional-only parameters

```python
divide = lambda numerator, denominator, /: numerator / denominator
```

Valid:

```python
divide(10, 2)
```

Invalid:

```python
divide(numerator=10, denominator=2)
```

## Keyword-only parameters

```python
scale = lambda value, *, factor: value * factor
```

Valid:

```python
scale(10, factor=3)
```

Invalid:

```python
scale(10, 3)
```

## `*args`

```python
total = lambda *values: sum(values)

print(total(1, 2, 3, 4))
```

## `**kwargs`

```python
show = lambda **options: options

print(show(device="cuda", epochs=10))
```

## Complete parameter layout

```python
func = lambda a, b=2, /, c=3, *args, d, e=5, **kwargs: (
    a,
    b,
    c,
    args,
    d,
    e,
    kwargs,
)
```

Call:

```python
result = func(
    1,
    20,
    30,
    40,
    50,
    d=60,
    extra=70,
)
```

Result:

```text
(
    1,
    20,
    30,
    (40, 50),
    60,
    5,
    {'extra': 70}
)
```

The normal argument-order rules still apply.

---

# 7. Lambdas cannot directly contain parameter annotations

This is valid with `def`:

```python
def square(value: float) -> float:
    return value * value
```

There is no equivalent direct lambda syntax such as:

```python
lambda value: float: value * value
```

That is invalid.

You can annotate the variable holding the function:

```python
from collections.abc import Callable

square: Callable[[float], float] = lambda value: value * value
```

But that annotation belongs to the variable, not directly to the lambda’s parameter metadata.

```python
print(square.__annotations__)
```

Normally:

```text
{}
```

---

# 8. Lambdas are not automatically pure

Some people assume lambda means “pure mathematical function.”

That is false in Python.

This lambda has a side effect:

```python
printer = lambda value: print(value)
```

Calling it:

```python
result = printer("hello")
```

prints:

```text
hello
```

and returns:

```python
None
```

Because `print()` is an expression that returns `None`.

A lambda can mutate an object through a method call:

```python
append_value = lambda target, value: target.append(value)

numbers = [1, 2]
result = append_value(numbers, 3)

print(numbers)
print(result)
```

Output:

```text
[1, 2, 3]
None
```

The lambda syntax does not guarantee immutability, purity or safety.

---

# 9. Conditional logic inside lambda

A normal `if` statement is not allowed, but a conditional expression is allowed.

```python
absolute = lambda x: x if x >= 0 else -x
```

Equivalent:

```python
def absolute(x):
    if x >= 0:
        return x
    else:
        return -x
```

Another example:

```python
status = lambda score: "pass" if score >= 40 else "fail"
```

Nested conditional expressions are legal:

```python
classify = lambda x: "positive" if x > 0 else "zero" if x == 0 else "negative"
```

But this rapidly becomes difficult to read.

Better:

```python
def classify(x):
    if x > 0:
        return "positive"

    if x == 0:
        return "zero"

    return "negative"
```

---

# 10. Lambda can return collections

## Return a list

```python
make_pair = lambda a, b: [a, b]
```

## Return a dictionary

```python
make_record = lambda name, age: {
    "name": name,
    "age": age,
}
```

## Return a set

```python
unique_pair = lambda a, b: {a, b}
```

## Return a tuple

Use parentheses:

```python
coordinates = lambda x, y: (x, y)
```

This parenthesization is important.

Consider:

```python
result = lambda x: x, 10
```

This is interpreted approximately as:

```python
result = (lambda x: x, 10)
```

So `result` becomes a tuple containing:

1. a lambda;
    
2. the integer `10`.
    

To make the lambda return a tuple:

```python
result = lambda x: (x, 10)
```

---

# 11. Lambda can contain comprehensions

A comprehension is an expression, so it is valid.

```python
double_all = lambda values: [value * 2 for value in values]
```

```python
even_squares = lambda values: [
    value * value
    for value in values
    if value % 2 == 0
]
```

Dictionary comprehension:

```python
index_by_name = lambda names: {
    name: index
    for index, name in enumerate(names)
}
```

Set comprehension:

```python
unique_lengths = lambda words: {
    len(word)
    for word in words
}
```

Generator expression:

```python
squares = lambda values: (
    value * value
    for value in values
)
```

But complex comprehensions inside a lambda are often less readable than a named function.

---

# 12. Assignment expressions inside lambda

Normal assignment statements are forbidden:

```python
lambda x: y = x * 2
```

Invalid.

But the walrus operator `:=` is an expression, so it can be used:

```python
calculate = lambda x: (result := x * 2)
```

Calling:

```python
print(calculate(5))
```

produces:

```text
10
```

The name `result` is local to the lambda’s execution frame and disappears after the call.

More meaningful example:

```python
normalize = lambda text: (
    cleaned
    if (cleaned := text.strip().lower())
    else "<empty>"
)
```

This is legal, but not necessarily good design.

A `def` is usually clearer:

```python
def normalize(text):
    cleaned = text.strip().lower()

    if cleaned:
        return cleaned

    return "<empty>"
```

---

# 13. Lambda does not execute its body when created

Consider:

```python
operation = lambda: print("executed")
```

At this point, `"executed"` has not been printed.

The lambda body runs only when called:

```python
operation()
```

Output:

```text
executed
```

The timeline is:

```text
Lambda expression evaluated
        |
        v
Function object created
        |
        v
Function stored in operation
        |
        v
No body execution yet
        |
        v
operation() called
        |
        v
Lambda body executes
```

A lambda is therefore useful for delayed execution, but lambda itself is not inherently asynchronous or lazy.

---

# 14. Default arguments are evaluated when the lambda is created

Lambda defaults behave exactly like `def` defaults.

```python
value = 10

func = lambda x=value: x

value = 20

print(func())
```

Output:

```text
10
```

Timeline:

```text
value = 10

lambda is created:
    default x stores reference to current integer 10

value is rebound to 20

func():
    x receives stored default 10
```

The default is stored in:

```python
func.__defaults__
```

```python
print(func.__defaults__)
```

Output:

```text
(10,)
```

---

# 15. Mutable default arguments have the same danger

This lambda has the classic mutable-default bug:

```python
collect = lambda value, bucket=[]: (
    bucket.append(value),
    bucket,
)[1]
```

Calls:

```python
print(collect(1))
print(collect(2))
print(collect(3))
```

Output:

```text
[1]
[1, 2]
[1, 2, 3]
```

The same list was reused because the default was created once.

The tuple indexing trick is also ugly and should not be used.

Use a normal function:

```python
def collect(value, bucket=None):
    if bucket is None:
        bucket = []

    bucket.append(value)
    return bucket
```

---

# 16. Lambda and LEGB scope

A lambda follows the same LEGB lookup system as a normal function:

```text
Local
Enclosing
Global
Built-in
```

Example:

```python
rate = 2

convert = lambda value: value * rate

print(convert(10))
```

Output:

```text
20
```

Now rebind `rate`:

```python
rate = 5

print(convert(10))
```

Output:

```text
50
```

The global name `rate` is resolved when the lambda is called, not permanently copied when the lambda is created.

Conceptually:

```text
convert.__globals__
        |
        v
module globals dictionary
        |
        +-- "rate" -> current object
```

---

# 17. Lambdas can create closures

Example:

```python
def make_multiplier(factor):
    return lambda value: value * factor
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

When `make_multiplier()` returns, its stack frame normally disappears.

However, `factor` is needed by the lambda, so Python stores it in a cell object.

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
       tuple
          |
          v
       cell
          |
          v
       integer 2
```

Inspect it:

```python
print(double.__closure__)
print(double.__closure__[0].cell_contents)
```

The cell contains:

```text
2
```

---

# 18. The late-binding closure gotcha

This is the most famous lambda bug.

```python
functions = []

for i in range(3):
    functions.append(lambda: i)
```

Now call them:

```python
print(functions[0]())
print(functions[1]())
print(functions[2]())
```

Output:

```text
2
2
2
```

Many beginners expect:

```text
0
1
2
```

## Why all return `2`

The lambdas do not each store a separate value of `i`.

They all refer to the same name/cell.

```text
lambda 0 ----\
lambda 1 -----+----> shared i cell
lambda 2 ----/             |
                            v
                            2
```

The loop ends with:

```python
i == 2
```

When the lambdas are called later, they all read the current value `2`.

---

# 19. Fixing late binding using a default argument

```python
functions = []

for i in range(3):
    functions.append(lambda i=i: i)
```

Now:

```python
print(functions[0]())
print(functions[1]())
print(functions[2]())
```

Output:

```text
0
1
2
```

Each lambda creation evaluates the default:

```text
iteration 0:
    lambda i=0: i

iteration 1:
    lambda i=1: i

iteration 2:
    lambda i=2: i
```

Each lambda gets a different `__defaults__` tuple.

```text
function 0.__defaults__ -> (0,)
function 1.__defaults__ -> (1,)
function 2.__defaults__ -> (2,)
```

This is not really a closure capture by value. It uses the default-argument mechanism to store a reference to the current object.

---

# 20. Default capture stores a reference, not a deep copy

Consider:

```python
config = {"scale": 2}

func = lambda value, config=config: value * config["scale"]
```

Now mutate the dictionary:

```python
config["scale"] = 10

print(func(3))
```

Output:

```text
30
```

The default stored a reference to the dictionary, not a snapshot of its contents.

```text
func.__defaults__[0] ----\
                         +----> same dictionary object
config ------------------/
```

To capture a separate copy:

```python
config = {"scale": 2}

func = lambda value, config=config.copy(): value * config["scale"]
```

For nested mutable data, a shallow copy may still be insufficient.

---

# 21. Lambda returning another lambda

A lambda can return another function:

```python
make_multiplier = lambda factor: lambda value: value * factor
```

Usage:

```python
double = make_multiplier(2)

print(double(10))
```

Output:

```text
20
```

Evaluation:

```text
make_multiplier(2)
        |
        v
outer lambda executes
        |
        v
creates inner lambda
        |
        v
inner lambda closes over factor = 2
        |
        v
returns inner lambda
```

Equivalent clearer version:

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

---

# 22. Lambda passed as an argument

Functions are first-class objects, so lambdas are often passed to other functions.

```python
def apply_operation(value, operation):
    return operation(value)
```

Call:

```python
result = apply_operation(10, lambda x: x * 3)

print(result)
```

Output:

```text
30
```

Binding:

```text
value     -> 10
operation -> lambda function object
```

Inside:

```python
operation(value)
```

becomes:

```python
lambda_function(10)
```

---

# 23. The most important use: key functions

Lambdas are especially useful for short `key=` functions.

## Sorting dictionaries

```python
students = [
    {"name": "Aman", "score": 72},
    {"name": "Riya", "score": 91},
    {"name": "Karan", "score": 84},
]
```

Sort by score:

```python
ordered = sorted(
    students,
    key=lambda student: student["score"],
)
```

The `key` function does not compare two students directly.

Python conceptually transforms each record:

```text
student record
      |
      v
key(student)
      |
      v
numeric score
```

Conceptually:

```text
Aman  -> 72
Riya  -> 91
Karan -> 84
```

Then sorting uses those keys.

---

# 24. Sorting by multiple properties

```python
students = [
    {"name": "Riya", "score": 90},
    {"name": "Aman", "score": 90},
    {"name": "Karan", "score": 80},
]
```

Sort by descending score and then ascending name:

```python
ordered = sorted(
    students,
    key=lambda student: (
        -student["score"],
        student["name"],
    ),
)
```

Returned keys:

```text
Riya  -> (-90, "Riya")
Aman  -> (-90, "Aman")
Karan -> (-80, "Karan")
```

Tuples are compared lexicographically.

---

# 25. Lambda with `min()` and `max()`

```python
students = [
    {"name": "Aman", "score": 72},
    {"name": "Riya", "score": 91},
    {"name": "Karan", "score": 84},
]
```

Highest-scoring student:

```python
best = max(
    students,
    key=lambda student: student["score"],
)
```

Lowest-scoring student:

```python
worst = min(
    students,
    key=lambda student: student["score"],
)
```

The lambda extracts the value used for comparison.

---

# 26. Lambda with `map()`

```python
numbers = [1, 2, 3, 4]

result = map(lambda number: number * number, numbers)
```

`map()` is lazy and returns an iterator:

```python
print(result)
```

Conceptually:

```text
<map object ...>
```

Convert it:

```python
print(list(result))
```

Output:

```text
[1, 4, 9, 16]
```

However, a comprehension is usually clearer:

```python
squares = [number * number for number in numbers]
```

Use `map()` when:

- you already have a named callable;
    
- you intentionally want its iterator behaviour;
    
- functional composition improves the code.
    

Do not use `map(lambda ...)` automatically.

---

# 27. Lambda with `filter()`

```python
numbers = [1, 2, 3, 4, 5, 6]

result = filter(
    lambda number: number % 2 == 0,
    numbers,
)
```

Convert:

```python
print(list(result))
```

Output:

```text
[2, 4, 6]
```

A comprehension is usually clearer:

```python
even_numbers = [
    number
    for number in numbers
    if number % 2 == 0
]
```

---

# 28. Lambda with `reduce()`

```python
from functools import reduce

numbers = [1, 2, 3, 4]

product = reduce(
    lambda accumulated, current: accumulated * current,
    numbers,
)
```

Execution:

```text
1 * 2 -> 2
2 * 3 -> 6
6 * 4 -> 24
```

Result:

```text
24
```

But when a standard operation exists, prefer it:

```python
import math

product = math.prod(numbers)
```

Or use a function from `operator`:

```python
from functools import reduce
from operator import mul

product = reduce(mul, numbers)
```

---

# 29. Better alternatives from `operator`

Many simple lambdas merely access an item or attribute.

## Dictionary item access

Instead of:

```python
sorted(records, key=lambda record: record["score"])
```

you can use:

```python
from operator import itemgetter

sorted(records, key=itemgetter("score"))
```

## Attribute access

Instead of:

```python
sorted(users, key=lambda user: user.age)
```

use:

```python
from operator import attrgetter

sorted(users, key=attrgetter("age"))
```

## Calling a method

```python
from operator import methodcaller

cleaned = map(methodcaller("strip"), lines)
```

Potential advantages:

- more descriptive intention;
    
- often easier to serialize;
    
- better introspection;
    
- sometimes slightly faster.
    

A lambda remains better when the key contains genuine custom logic.

---

# 30. `functools.partial` as an alternative

Suppose:

```python
def power(base, exponent):
    return base**exponent
```

You want a squaring function.

Lambda:

```python
square = lambda value: power(value, 2)
```

Partial:

```python
from functools import partial

square = partial(power, exponent=2)
```

`partial` means:

```text
Create a callable that calls power()
with exponent already fixed to 2.
```

`partial` may be preferable when you are only pre-filling arguments.

---

# 31. Lambda assigned to a name versus `def`

This works:

```python
square = lambda x: x * x
```

But Python style normally prefers:

```python
def square(x):
    return x * x
```

Why?

## Lambda version

```python
print(square.__name__)
```

Output:

```text
<lambda>
```

## `def` version

```python
print(square.__name__)
```

Output:

```text
square
```

A named function gives:

- better tracebacks;
    
- better debugging;
    
- a meaningful `__name__`;
    
- direct type annotations;
    
- a docstring;
    
- decorators;
    
- multiple statements;
    
- easier testing and reuse.
    

The main purpose of lambda is to create a short function **at the location where it is needed**.

If you immediately assign the lambda to a permanent meaningful name, `def` is generally better.

---

# 32. Lambda names and tracebacks

```python
divide = lambda x: 10 / x
```

Calling:

```python
divide(0)
```

The traceback points to something like:

```text
in <lambda>
```

A normal function:

```python
def divide(x):
    return 10 / x
```

produces a traceback mentioning:

```text
in divide
```

This becomes important in large projects.

Multiple lambdas on one line make debugging even worse because they share the same source-line location.

---

# 33. Lambdas do not get normal docstrings

This:

```python
func = lambda x: "documentation"
```

does not create a docstring.

It returns `"documentation"` when called.

```python
print(func.__doc__)
```

Normally:

```text
None
```

You can manually set:

```python
func.__doc__ = "Returns the documentation string."
```

But if documentation matters, use `def`.

---

# 34. Lambdas cannot use decorator syntax

A normal function can use:

```python
@decorator
def func(x):
    return x * 2
```

There is no syntax like:

```python
@decorator
lambda x: x * 2
```

Invalid.

You can manually pass the lambda through a decorator:

```python
func = decorator(lambda x: x * 2)
```

But a normal named function is generally clearer.

---

# 35. Lambda can be recursive, but should not be

This works:

```python
factorial = lambda n: 1 if n <= 1 else n * factorial(n - 1)

print(factorial(5))
```

Output:

```text
120
```

Why can an “anonymous” function call itself?

Because `factorial` is looked up globally when the function runs.

```text
lambda body
    |
    v
global lookup of name "factorial"
```

The function does not have an internal self-reference.

This means rebinding the name can break it:

```python
original = factorial
factorial = None

original(5)
```

The recursive call looks up `factorial`, now `None`, and fails.

Use `def` for recursive functions:

```python
def factorial(n):
    if n <= 1:
        return 1

    return n * factorial(n - 1)
```

---

# 36. Lambda functions have identity

Every evaluation creates a new function object.

```python
first = lambda x: x
second = lambda x: x

print(first is second)
print(first == second)
```

Output:

```text
False
False
```

Even though their code looks identical, they are separate objects.

```text
first  ---> function object A
second ---> function object B
```

Functions are normally hashable by identity, so they can be dictionary keys or set members.

---

# 37. Creating lambdas inside a loop creates many function objects

```python
functions = []

for i in range(1000):
    functions.append(lambda x, i=i: x + i)
```

This creates 1000 separate function objects.

Do not repeatedly create lambdas in a hot loop when one reusable function would work.

Bad:

```python
for item in items:
    result = apply(item, lambda x: x * 2)
```

The lambda is recreated each iteration.

Better:

```python
double = lambda x: x * 2

for item in items:
    result = apply(item, double)
```

Better still for a reusable named operation:

```python
def double(x):
    return x * 2

for item in items:
    result = apply(item, double)
```

---

# 38. Lambda is not faster than `def`

Compare:

```python
lambda x: x + 1
```

and:

```python
def increment(x):
    return x + 1
```

Their body bytecode is essentially the same:

```text
LOAD_FAST       x
LOAD_CONST      1
BINARY_OP       +
RETURN_VALUE
```

Both calls involve:

- creating a Python frame;
    
- binding arguments;
    
- executing Python bytecode;
    
- returning a Python object.
    

Lambda is shorter source syntax, not a performance optimization.

---

# 39. Simplified bytecode creation

Consider:

```python
func = lambda x: x + 1
```

At module execution, the outer bytecode conceptually does:

```text
LOAD_CONST       <code object for lambda>
MAKE_FUNCTION
STORE_NAME       func
```

The lambda’s own code object conceptually contains:

```text
LOAD_FAST        x
LOAD_CONST       1
BINARY_OP        +
RETURN_VALUE
```

For a normal function:

```python
def func(x):
    return x + 1
```

the outer creation is also approximately:

```text
LOAD_CONST       <code object for func>
MAKE_FUNCTION
STORE_NAME       func
```

The main differences are grammar, metadata and source-level capabilities, not an entirely different runtime function mechanism.

---

# 40. Inspecting a lambda

```python
import dis
import inspect

func = lambda a, b=2, *, scale=1: (a + b) * scale
```

Inspect signature:

```python
print(inspect.signature(func))
```

Output:

```text
(a, b=2, *, scale=1)
```

Inspect attributes:

```python
print(func.__name__)
print(func.__defaults__)
print(func.__kwdefaults__)
print(func.__closure__)
print(func.__code__.co_varnames)
```

Conceptual output:

```text
<lambda>
(2,)
{'scale': 1}
None
('a', 'b', 'scale')
```

Disassemble:

```python
dis.dis(func)
```

This reveals the same type of bytecode used by a `def` function.

---

# 41. Lambdas used as class attributes become methods

Functions implement the descriptor protocol.

A lambda is also a function, so this works:

```python
class Calculator:
    double = lambda self, value: value * 2
```

Usage:

```python
calculator = Calculator()

print(calculator.double(5))
```

Output:

```text
10
```

Internally:

```text
Calculator.__dict__["double"]
            |
            v
function object
            |
            v
function.__get__(calculator, Calculator)
            |
            v
bound method
```

The instance is inserted as `self`.

However, this style is poor. Use:

```python
class Calculator:
    def double(self, value):
        return value * 2
```

---

# 42. Static-method gotcha

Consider:

```python
class Converter:
    identity = lambda value: value
```

Calling through the class works:

```python
Converter.identity(10)
```

But through an instance:

```python
Converter().identity(10)
```

Python binds the instance automatically, effectively passing two arguments:

```text
lambda(instance, 10)
```

The lambda only expects one, so it fails.

To prevent binding:

```python
class Converter:
    identity = staticmethod(lambda value: value)
```

Again, a normal `def` with `@staticmethod` is clearer.

---

# 43. Lambdas and generators

A generator expression can be returned from a normal lambda:

```python
make_squares = lambda values: (
    value * value
    for value in values
)
```

Calling it returns a generator object:

```python
generator = make_squares([1, 2, 3])

print(list(generator))
```

Output:

```text
[1, 4, 9]
```

There is also a strange advanced edge case: `yield` is technically an expression, so a lambda can itself become a generator function.

```python
generator_function = lambda: (yield 10)
```

Calling it:

```python
generator = generator_function()
```

returns a generator object.

```python
print(next(generator))
```

Output:

```text
10
```

This is legal, but almost always bad style. Use a normal generator function:

```python
def generator_function():
    yield 10
```

---

# 44. There is no async lambda syntax

Python does not support:

```python
async lambda x: ...
```

Invalid.

A normal lambda can call an async function:

```python
async def fetch(value):
    return value * 2

make_request = lambda value: fetch(value)
```

Calling:

```python
coroutine = make_request(10)
```

returns a coroutine object.

It must be awaited in an async context:

```python
result = await make_request(10)
```

Important distinction:

```text
make_request is not an async function.

make_request is a normal function
that returns a coroutine object.
```

Therefore:

```python
import inspect

print(inspect.iscoroutinefunction(make_request))
```

returns:

```text
False
```

---

# 45. Serialization and multiprocessing problems

Standard Python serialization often cannot reliably pickle lambdas.

```python
import pickle

func = lambda x: x * 2

pickle.dumps(func)
```

Usually fails with an error involving:

```text
Can't pickle <lambda>
```

Standard `pickle` normally serializes functions by module and qualified name, not by serializing their complete executable body.

A top-level named function is safer:

```python
def double(x):
    return x * 2
```

This matters for:

- multiprocessing with the `spawn` start method;
    
- Windows process workers;
    
- PyTorch `DataLoader` workers;
    
- Scikit-Learn model serialization;
    
- distributed jobs;
    
- job queues;
    
- remote execution.
    

Some libraries use `cloudpickle` and can serialize many lambdas, but relying on that without checking is dangerous.

---

# 46. Scikit-Learn relevance

You may see:

```python
from sklearn.preprocessing import FunctionTransformer

transformer = FunctionTransformer(
    lambda values: values * 2
)
```

This works during the current process.

But a lambda may create serialization problems when saving the pipeline.

Safer:

```python
def double_values(values):
    return values * 2

transformer = FunctionTransformer(double_values)
```

For production ML pipelines, prefer top-level named functions when the object must be saved, loaded or sent to worker processes.

---

# 47. PyTorch relevance

You may see lambdas in transformations:

```python
transform = lambda tensor: tensor / 255.0
```

This may work in simple code.

But a lambda inside a dataset or data-loading pipeline can cause problems when worker processes need to pickle the transformation.

Safer:

```python
def normalize_tensor(tensor):
    return tensor / 255.0
```

For configurable or stateful transformations, use a callable class:

```python
class NormalizeTensor:
    def __init__(self, divisor=255.0):
        self.divisor = divisor

    def __call__(self, tensor):
        return tensor / self.divisor
```

This provides:

- a meaningful class name;
    
- configuration state;
    
- easier debugging;
    
- better serialization behaviour;
    
- room for validation.
    

---

# 48. pandas lambda usage and performance trap

A lambda is often used with pandas:

```python
df["name_length"] = df["name"].apply(lambda name: len(name))
```

This works, but `apply()` may call Python once per row or element.

That reintroduces Python-level overhead:

```text
element 1 -> Python lambda call
element 2 -> Python lambda call
element 3 -> Python lambda call
...
element N -> Python lambda call
```

Prefer vectorized operations when available:

```python
df["name_length"] = df["name"].str.len()
```

Another example:

Bad:

```python
df["total"] = df.apply(
    lambda row: row["price"] * row["quantity"],
    axis=1,
)
```

Better:

```python
df["total"] = df["price"] * df["quantity"]
```

The second version operates through compiled array code and is usually much faster.

A lambda is concise, but it does not make row-wise Python execution fast.

---

# 49. NumPy performance trap

Bad:

```python
result = np.array([
    (lambda x: x * x)(value)
    for value in array
])
```

Better:

```python
result = array * array
```

The lambda executes Python for each element. NumPy vectorization sends one bulk operation to compiled code.

```text
Lambda loop:

Python -> one element
Python -> one element
Python -> one element
...

Vectorized NumPy:

Python -> one array operation
          |
          v
compiled C/SIMD loop over complete buffer
```

---

# 50. Lambda versus C++ lambda

Python:

```python
factor = 2

multiply = lambda value: value * factor
```

C++:

```cpp
int factor = 2;

auto multiply = [&factor](int value) {
    return value * factor;
};
```

## Major differences

### Python lambda

```text
Creates a Python function object
Dynamically typed
One expression
Uses LEGB name resolution
Closures store cell objects
No explicit capture list
No direct parameter annotations
No async lambda syntax
```

### C++ lambda

```text
Compiler creates a closure-object type
Statically typed
Can contain multiple statements
Explicit capture list: [], [&], [=], [x]
Can capture by value or reference
Can specify return type
Can be generic or mutable
```

---

# 51. Python closure capture is not C++ `[=]`

Python:

```python
factor = 2
multiply = lambda value: value * factor

factor = 10

print(multiply(3))
```

Output:

```text
30
```

The lambda looks up the current captured/global value.

C++ capture by value:

```cpp
int factor = 2;

auto multiply = [factor](int value) {
    return value * factor;
};

factor = 10;
```

The lambda still uses the captured value `2`.

The closest common Python snapshot pattern is a default:

```python
factor = 2
multiply = lambda value, factor=factor: value * factor

factor = 10

print(multiply(3))
```

Output:

```text
6
```

But remember: the Python default captures an object reference, not an automatic deep copy.

---

# 52. Multiple-expression hacks are bad

Because lambda allows one expression, people sometimes abuse tuples:

```python
func = lambda x: (
    print("Input:", x),
    x * 2,
)[1]
```

This:

1. calls `print`;
    
2. calculates `x * 2`;
    
3. creates a tuple;
    
4. returns item at index `1`.
    

It works:

```python
print(func(5))
```

Output:

```text
Input: 5
10
```

But it is unreadable and allocates unnecessary objects.

Use:

```python
def func(x):
    print("Input:", x)
    return x * 2
```

Do not force statement-heavy logic into lambda syntax.

---

# 53. Exceptions cannot be handled directly

You cannot write:

```python
lambda x:
    try:
        return int(x)
    except ValueError:
        return 0
```

Use a normal function:

```python
def safe_int(value):
    try:
        return int(value)
    except ValueError:
        return 0
```

A lambda can call a helper that handles the exception:

```python
converter = lambda value: safe_int(value)
```

But if it only forwards the call, just use:

```python
converter = safe_int
```

---

# 54. Avoid unnecessary wrapper lambdas

Suppose:

```python
def process(value):
    return value * 2
```

Unnecessary:

```python
apply_to_all(values, lambda value: process(value))
```

Better:

```python
apply_to_all(values, process)
```

The wrapper lambda adds:

- another function object;
    
- another Python function call;
    
- worse traceback information;
    
- no new behaviour.
    

A wrapper lambda is justified when adapting arguments:

```python
apply_to_all(
    values,
    lambda value: process(value, mode="fast"),
)
```

Even here, `partial()` may be appropriate.

---

# 55. Good uses of lambda

Lambda is appropriate when the function is:

- short;
    
- local;
    
- obvious;
    
- used once;
    
- not worth naming;
    
- not likely to require debugging;
    
- not likely to require serialization.
    

Examples:

```python
sorted(records, key=lambda record: record["score"])
```

```python
max(points, key=lambda point: point.distance)
```

```python
button.on_click(lambda: open_file(path))
```

```python
transform = lambda x: x / 255.0
```

For the last example, ensure serialization and multiprocessing are not required.

---

# 56. Bad uses of lambda

Avoid lambda when:

- logic contains several decisions;
    
- the function is reused;
    
- the function needs documentation;
    
- the function needs type annotations;
    
- the function can raise errors requiring clear tracebacks;
    
- the function needs tests as a meaningful unit;
    
- it will be serialized;
    
- it will run in worker processes;
    
- it is recursive;
    
- it contains side-effect hacks;
    
- it is part of a public API.
    

Bad:

```python
result = lambda x: (
    process_a(x)
    if condition_a(x)
    else process_b(x)
    if condition_b(x)
    else process_c(transform(x))
)
```

Better:

```python
def process_value(x):
    if condition_a(x):
        return process_a(x)

    if condition_b(x):
        return process_b(x)

    transformed = transform(x)
    return process_c(transformed)
```

---

# 57. Important misconception: lambda is not “more functional”

These are functionally equivalent:

```python
square = lambda x: x * x
```

```python
def square(x):
    return x * x
```

Using `lambda` does not automatically make code:

- faster;
    
- more mathematical;
    
- more memory-efficient;
    
- more parallel;
    
- more Pythonic;
    
- more functional.
    

Lambda is primarily a compact expression syntax for creating a function object.

---

# 58. `def` versus lambda comparison

|Property|`def`|`lambda`|
|---|---|---|
|Grammar category|Statement|Expression|
|Body|Multiple statements|One expression|
|Return|Explicit or implicit|Expression returned implicitly|
|Function object|`PyFunctionObject`|`PyFunctionObject`|
|Meaningful name|Yes|Usually `<lambda>`|
|Direct annotations|Yes|No|
|Docstring|Yes|Not naturally|
|Decorator syntax|Yes|No|
|Closures|Yes|Yes|
|Defaults|Yes|Yes|
|`*args` and `**kwargs`|Yes|Yes|
|Positional-only `/`|Yes|Yes|
|Keyword-only `*`|Yes|Yes|
|Performance advantage|No inherent advantage|No inherent advantage|
|Best use|General functions|Short local callbacks|

---

# 59. Practical decision rule

Use lambda when you can understand it immediately:

```python
key=lambda item: item["score"]
```

Use `def` when the logic deserves a name:

```python
def calculate_adjusted_score(student):
    base_score = student["score"]
    attendance_bonus = student["attendance"] * 0.1
    penalty = student["late_submissions"] * 2

    return base_score + attendance_bonus - penalty
```

Then:

```python
sorted(students, key=calculate_adjusted_score)
```

A useful rule:

```text
Short transformation used once:
    lambda may be appropriate

Reusable business logic:
    use def

More than one meaningful operation:
    use def

Needs explanation, testing or debugging:
    use def

Crosses a process or serialization boundary:
    strongly prefer top-level def
```

# Final internal model

```text
lambda expression evaluated
          |
          v
PyCodeObject already compiled
          |
          v
MAKE_FUNCTION creates PyFunctionObject
          |
          +-- references globals
          +-- stores defaults
          +-- stores closure cells
          |
          v
function object returned by expression
          |
          v
stored, passed, returned or immediately called
```

The core truth is:

> A lambda is not a different kind of function. It is a restricted expression syntax for constructing an ordinary Python function object.

Its value is **local conciseness**. Its weakness is that conciseness quickly becomes poor readability, debugging difficulty and serialization trouble.