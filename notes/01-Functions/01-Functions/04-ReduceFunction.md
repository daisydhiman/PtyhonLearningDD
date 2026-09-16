# Python `reduce()` Function

`reduce()` repeatedly combines an accumulated result with the next item until the entire iterable becomes **one final value**.

Unlike `map()` and `filter()`, it is not a built-in name. Import it from `functools`:

```python
from functools import reduce
```

Basic form:

```python
reduce(function, iterable)
```

With an initial accumulator:

```python
reduce(function, iterable, initial)
```

In current Python 3.14, the first two parameters are positional-only, while `initial` may also be passed by keyword. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

```python
reduce(function, iterable, initial=0)
```

---

# 1. Core mental model

Suppose:

```python
numbers = [1, 2, 3, 4]
```

Then:

```python
result = reduce(
    lambda accumulator, current: accumulator + current,
    numbers,
)
```

executes as:

```text
Step 1:
    accumulator = 1
    current     = 2

    result = 1 + 2 = 3


Step 2:
    accumulator = 3
    current     = 3

    result = 3 + 3 = 6


Step 3:
    accumulator = 6
    current     = 4

    result = 6 + 4 = 10
```

Final result:

```python
10
```

The grouping is:

```text
(((1 + 2) + 3) + 4)
```

This is called a **left fold** or **left reduction**.

Python’s documentation defines `reduce()` as applying a two-argument function cumulatively from left to right. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 2. `reduce()` versus `map()` versus `filter()`

```text
map()
    one input item -> one transformed output item

filter()
    one input item -> keep or discard original item

reduce()
    many input items -> one final accumulated result
```

Example:

```python
numbers = [1, 2, 3, 4]
```

## `map()`

```python
list(map(lambda x: x * 2, numbers))
```

Result:

```python
[2, 4, 6, 8]
```

## `filter()`

```python
list(filter(lambda x: x % 2 == 0, numbers))
```

Result:

```python
[2, 4]
```

## `reduce()`

```python
reduce(lambda acc, x: acc + x, numbers)
```

Result:

```python
10
```

---

# 3. The reduction function receives exactly two arguments

The callback normally has this conceptual signature:

```python
def operation(accumulator, current_item):
    return new_accumulator
```

Example:

```python
def add(accumulator, current):
    return accumulator + current


result = reduce(add, [1, 2, 3, 4])
```

The returned object becomes the accumulator for the next iteration.

```text
old accumulator
       +
current item
       |
       v
 reduction function
       |
       v
new accumulator
```

The callback must return the value to carry forward.

---

# 4. `reduce()` without an initial value

```python
reduce(function, iterable)
```

Without `initial`, Python uses the first item as the starting accumulator.

For:

```python
values = [10, 20, 30, 40]
```

Python begins with:

```text
accumulator = 10
```

Then processes:

```text
20
30
40
```

Conceptually:

```python
accumulator = values[0]

for current in values[1:]:
    accumulator = function(accumulator, current)
```

Therefore, for `n` elements, the callback is called:

```text
n - 1 times
```

Example:

```python
def show(accumulator, current):
    print(accumulator, current)
    return accumulator + current


result = reduce(show, [1, 2, 3, 4])
```

Output:

```text
1 2
3 3
6 4
```

---

# 5. `reduce()` with an initial value

```python
reduce(function, iterable, initial)
```

Example:

```python
result = reduce(
    lambda accumulator, current: accumulator + current,
    [1, 2, 3, 4],
    100,
)
```

Execution:

```text
initial accumulator = 100

Step 1:
    100 + 1 = 101

Step 2:
    101 + 2 = 103

Step 3:
    103 + 3 = 106

Step 4:
    106 + 4 = 110
```

Result:

```python
110
```

Grouping:

```text
((((100 + 1) + 2) + 3) + 4)
```

With an initial value, for `n` iterable elements, the callback is called:

```text
n times
```

---

# 6. `initial` is not merely a default result

The initial value participates in the actual reduction.

```python
reduce(
    lambda accumulator, current: accumulator - current,
    [1, 2, 3],
    100,
)
```

Grouping:

```text
((100 - 1) - 2) - 3
```

Result:

```python
94
```

It is not:

```text
reduce [1, 2, 3] first
then use 100 only if something fails
```

It is inserted before all iterable items.

The initial value also provides the result when the iterable is empty. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 7. Empty iterable behaviour

## Without initial value

```python
reduce(lambda a, b: a + b, [])
```

There is no first element to use as the accumulator.

Result:

```text
TypeError: reduce() of empty iterable with no initial value
```

## With initial value

```python
reduce(
    lambda a, b: a + b,
    [],
    0,
)
```

Result:

```python
0
```

The callback is never called.

```text
empty iterable
    +
initial = 0
    |
    v
return 0 directly
```

This is one reason an initial value is often safer.

---

# 8. Single-element iterable

Without initial value:

```python
def operation(a, b):
    print("called")
    return a + b


result = reduce(operation, [42])
```

Result:

```python
42
```

Nothing is printed.

The callback is called zero times because the first item itself becomes the result. This single-item behavior is explicitly documented. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

With an initial value:

```python
result = reduce(operation, [42], 10)
```

Now the callback executes once:

```text
operation(10, 42)
```

Result:

```python
52
```

---

# 9. Rough implementation

Python’s documentation gives essentially this model: ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

```python
_MISSING = object()


def my_reduce(function, iterable, initial=_MISSING):
    iterator = iter(iterable)

    if initial is _MISSING:
        accumulator = next(iterator)
    else:
        accumulator = initial

    for current in iterator:
        accumulator = function(accumulator, current)

    return accumulator
```

The sentinel is needed because `None` can be a legitimate initial value.

Bad design:

```python
def my_reduce(function, iterable, initial=None):
    if initial is None:
        # Cannot distinguish:
        # no initial supplied
        # initial explicitly supplied as None
        ...
```

Correct design uses a unique sentinel object.

---

# 10. Addition example

```python
from functools import reduce
from operator import add

result = reduce(add, [1, 2, 3, 4, 5])

print(result)
```

Output:

```text
15
```

But do not normally use `reduce()` for addition.

Use:

```python
result = sum([1, 2, 3, 4, 5])
```

`sum()` is clearer and specifically designed for addition.

---

# 11. Multiplication example

```python
result = reduce(
    lambda accumulator, current: accumulator * current,
    [1, 2, 3, 4],
)
```

Result:

```text
24
```

Execution:

```text
1 * 2 = 2
2 * 3 = 6
6 * 4 = 24
```

Better modern Python:

```python
import math

result = math.prod([1, 2, 3, 4])
```

Use `math.prod()` when the operation is ordinary multiplication.

---

# 12. Order matters

`reduce()` always combines items from left to right.

For addition:

```text
((1 + 2) + 3) + 4
```

This gives the expected result because ordinary integer addition is associative.

But subtraction exposes the ordering clearly:

```python
reduce(
    lambda accumulator, current: accumulator - current,
    [10, 3, 2],
)
```

Grouping:

```text
(10 - 3) - 2
```

Result:

```python
5
```

It is not:

```text
10 - (3 - 2)
```

which would produce:

```text
9
```

---

# 13. Argument order matters

This:

```python
reduce(
    lambda accumulator, current: accumulator - current,
    [10, 3, 2],
)
```

produces:

```text
(10 - 3) - 2 = 5
```

Changing callback argument usage:

```python
reduce(
    lambda accumulator, current: current - accumulator,
    [10, 3, 2],
)
```

executes:

```text
Step 1:
    current - accumulator
    3 - 10 = -7

Step 2:
    2 - (-7) = 9
```

Result:

```python
9
```

The names `accumulator` and `current` are conventions, but their positions are fixed:

```text
first callback argument  -> previous accumulated result
second callback argument -> next iterable item
```

---

# 14. Non-associative operations are dangerous

An operation is associative when:

```text
(a operation b) operation c
```

equals:

```text
a operation (b operation c)
```

Addition of integers is associative:

```text
(1 + 2) + 3 == 1 + (2 + 3)
```

Subtraction is not:

```text
(10 - 3) - 2 != 10 - (3 - 2)
```

Division is not:

```text
(100 / 10) / 2 = 5

100 / (10 / 2) = 20
```

Because `reduce()` is a left fold, it always uses the first grouping.

---

# 15. Floating-point reductions

Mathematically, addition is associative. IEEE 754 floating-point addition is not perfectly associative because every operation may introduce rounding.

Example:

```python
values = [1e16, -1e16, 1.0]
```

Left reduction:

```python
reduce(lambda a, b: a + b, values)
```

Conceptually:

```text
(1e16 + -1e16) + 1.0
= 0.0 + 1.0
= 1.0
```

Different order:

```python
values = [1e16, 1.0, -1e16]
```

Conceptually:

```text
(1e16 + 1.0) + -1e16
```

The `1.0` may disappear during rounding, producing:

```text
0.0
```

This is a numerical-computing issue, not a `reduce()` bug.

For more accurate floating-point summation, consider:

```python
import math

math.fsum(values)
```

---

# 16. The accumulator can have a different type

The accumulator does not have to be the same type as each source item.

Example: calculate total name length.

```python
names = ["Aman", "Riya", "Karan"]

total_length = reduce(
    lambda total, name: total + len(name),
    names,
    0,
)
```

Types:

```text
source item:
    str

accumulator:
    int
```

Execution:

```text
0 + len("Aman")  = 4
4 + len("Riya")  = 8
8 + len("Karan") = 13
```

Result:

```python
13
```

Without `initial=0`, this would fail because the first string would become the accumulator.

---

# 17. Initial value defines the accumulator type

Consider:

```python
records = [
    ("Aman", 80),
    ("Riya", 90),
    ("Karan", 70),
]
```

Build a dictionary:

```python
def add_record(accumulator, record):
    name, score = record
    accumulator[name] = score
    return accumulator


result = reduce(
    add_record,
    records,
    {},
)
```

Result:

```python
{
    "Aman": 80,
    "Riya": 90,
    "Karan": 70,
}
```

The initial `{}` establishes that the accumulator is a dictionary.

However, a dictionary comprehension is much clearer:

```python
result = {
    name: score
    for name, score in records
}
```

Do not use `reduce()` merely because it is possible.

---

# 18. Mutable accumulator gotcha

This does not work:

```python
result = reduce(
    lambda accumulator, current: accumulator.append(current),
    [1, 2, 3],
    [],
)
```

Why?

`list.append()` mutates the list and returns `None`.

First call:

```text
accumulator = []
current     = 1

accumulator.append(1)
    mutates accumulator to [1]
    returns None
```

Now the next accumulator becomes:

```python
None
```

The next iteration attempts:

```python
None.append(2)
```

and fails.

Correct helper:

```python
def append_item(accumulator, current):
    accumulator.append(current)
    return accumulator


result = reduce(
    append_item,
    [1, 2, 3],
    [],
)
```

Result:

```python
[1, 2, 3]
```

But this is still unnecessary. Use:

```python
result = list([1, 2, 3])
```

or an ordinary loop when actual processing is involved.

---

# 19. In-place mutation versus creating a new accumulator

## Creating a new list every time

```python
result = reduce(
    lambda accumulator, current: accumulator + [current],
    values,
    [],
)
```

Each iteration creates a new list:

```text
[] + [1]       -> new [1]
[1] + [2]      -> new [1, 2]
[1, 2] + [3]   -> new [1, 2, 3]
```

This repeatedly copies earlier elements.

For a large input, it can approach quadratic work:

```text
1 + 2 + 3 + ... + n
```

## Mutating one list

```python
def append_item(accumulator, current):
    accumulator.append(current)
    return accumulator
```

This avoids repeatedly copying the complete accumulated list.

But an ordinary loop is clearer:

```python
result = []

for current in values:
    result.append(current)
```

---

# 20. String-concatenation trap

This works:

```python
result = reduce(
    lambda accumulated, current: accumulated + current,
    ["AI", "-", "ML"],
)
```

Result:

```text
AI-ML
```

But repeated string concatenation can repeatedly allocate and copy strings because strings are immutable.

Prefer:

```python
result = "".join(["AI", "-", "ML"])
```

For separated text:

```python
result = " ".join(words)
```

Do not use `reduce()` where a specialized optimized operation exists.

---

# 21. Specialized alternatives are usually better

Avoid:

```python
reduce(lambda a, b: a + b, numbers)
```

Prefer:

```python
sum(numbers)
```

Avoid:

```python
reduce(lambda a, b: a * b, numbers)
```

Prefer:

```python
math.prod(numbers)
```

Avoid:

```python
reduce(lambda a, b: a if a > b else b, numbers)
```

Prefer:

```python
max(numbers)
```

Avoid:

```python
reduce(lambda a, b: a if a < b else b, numbers)
```

Prefer:

```python
min(numbers)
```

Avoid Boolean reductions:

```python
reduce(lambda a, b: a and b, conditions)
```

Prefer:

```python
all(conditions)
```

Avoid:

```python
reduce(lambda a, b: a or b, conditions)
```

Prefer:

```python
any(conditions)
```

Avoid:

```python
reduce(lambda a, b: a + b, strings)
```

Prefer:

```python
"".join(strings)
```

These alternatives are clearer and may have specialized behaviour such as short-circuiting.

---

# 22. `reduce()` does not short-circuit

Consider:

```python
conditions = [False, expensive_check(), another_check()]
```

This already evaluates all list elements before `reduce()` starts.

Even with a generator:

```python
reduce(
    lambda a, b: a and b,
    generated_conditions,
)
```

`reduce()` continues consuming the iterable until exhaustion. It does not know that `False and anything` will remain false.

By comparison:

```python
all(generated_conditions)
```

stops as soon as it encounters a falsy item.

Similarly:

```python
any(generated_conditions)
```

stops on the first truthy item.

Use `all()` and `any()` for Boolean reductions.

---

# 23. `reduce()` is eager, unlike `map()` and `filter()`

`map()` and `filter()` return lazy iterators.

`reduce()` returns the completed final value.

```python
mapped = map(function, values)
filtered = filter(predicate, values)
reduced = reduce(operation, values)
```

At these lines:

```text
mapped:
    transformation has not necessarily run

filtered:
    predicate has not necessarily run

reduced:
    iterable has been consumed
    operation has run
    final result already exists
```

Example:

```python
def operation(accumulator, current):
    print("processing", current)
    return accumulator + current


result = reduce(operation, [1, 2, 3])
```

The calls happen immediately before `reduce()` returns.

---

# 24. Generators are consumed

```python
generator = (number for number in range(5))

result = reduce(
    lambda accumulator, current: accumulator + current,
    generator,
    0,
)
```

Result:

```python
10
```

Afterward:

```python
list(generator)
```

returns:

```python
[]
```

`reduce()` consumed the generator completely.

---

# 25. Infinite iterables do not finish

```python
from itertools import count

result = reduce(
    lambda accumulator, current: accumulator + current,
    count(),
    0,
)
```

This never completes because `count()` never becomes exhausted.

Unlike `filter()` or `map()`, you cannot request only the first reduction result. There is only one result, and it is produced after complete consumption.

Limit the source first:

```python
from itertools import islice

result = reduce(
    lambda accumulator, current: accumulator + current,
    islice(count(), 10),
    0,
)
```

---

# 26. Exceptions

```python
def divide(accumulator, current):
    return accumulator / current


result = reduce(
    divide,
    [100, 5, 0, 2],
)
```

Execution:

```text
100 / 5 = 20

20 / 0
    |
    v
ZeroDivisionError
```

The reduction stops immediately.

Remaining items are not processed.

If the source is an iterator:

```text
100 consumed
5 consumed
0 consumed and caused failure
2 remains unconsumed
```

`reduce()` does not roll back prior side effects or restore consumed values.

---

# 27. Side effects

```python
history = []


def operation(accumulator, current):
    history.append((accumulator, current))
    return accumulator + current


result = reduce(operation, [1, 2, 3, 4])
```

After execution:

```python
history == [
    (1, 2),
    (3, 3),
    (6, 4),
]
```

Side effects are possible, but a reduction callback is easiest to reason about when it simply returns a new accumulator.

Hidden side effects can make the result depend on:

- previous executions;
    
- external mutable data;
    
- thread timing;
    
- evaluation order.
    

---

# 28. `reduce()` versus `itertools.accumulate()`

`reduce()` returns only the final value:

```python
reduce(
    lambda a, b: a + b,
    [1, 2, 3, 4],
)
```

Result:

```python
10
```

`accumulate()` yields every intermediate value:

```python
from itertools import accumulate

result = accumulate(
    [1, 2, 3, 4],
    lambda a, b: a + b,
)

print(list(result))
```

Result:

```python
[1, 3, 6, 10]
```

Comparison:

```text
reduce:
    1 -> 3 -> 6 -> 10
                   |
                   v
                return 10


accumulate:
    yield 1
    yield 3
    yield 6
    yield 10
```

Python’s documentation directly recommends `accumulate()` when intermediate values are required. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 29. Flattening nested lists

This is possible:

```python
nested = [
    [1, 2],
    [3, 4],
    [5, 6],
]

flat = reduce(
    lambda accumulator, current: accumulator + current,
    nested,
    [],
)
```

Result:

```python
[1, 2, 3, 4, 5, 6]
```

But it repeatedly creates and copies lists.

Better:

```python
flat = [
    value
    for group in nested
    for value in group
]
```

Or:

```python
from itertools import chain

flat = list(chain.from_iterable(nested))
```

The comprehension or `chain` communicates flattening directly.

---

# 30. Grouping data with `reduce()`

Possible:

```python
records = [
    ("fruit", "apple"),
    ("vegetable", "carrot"),
    ("fruit", "banana"),
]
```

```python
def group_record(groups, record):
    category, item = record

    groups.setdefault(category, []).append(item)
    return groups


grouped = reduce(
    group_record,
    records,
    {},
)
```

Result:

```python
{
    "fruit": ["apple", "banana"],
    "vegetable": ["carrot"],
}
```

But `defaultdict` with a loop is clearer:

```python
from collections import defaultdict

grouped = defaultdict(list)

for category, item in records:
    grouped[category].append(item)
```

Brutal rule:

> If your reduction callback mutates a large structure and needs several statements, an ordinary loop is usually easier to understand.

---

# 31. Function composition using `reduce()`

One legitimate advanced use is composing functions.

```python
def compose(*functions):
    return reduce(
        lambda outer, inner: (
            lambda value: outer(inner(value))
        ),
        functions,
    )
```

But direction is easy to get wrong.

Clearer implementation:

```python
def compose(*functions):
    def composed(value):
        result = value

        for function in reversed(functions):
            result = function(result)

        return result

    return composed
```

`reduce()` can express abstract operations compactly, but compact does not mean readable.

---

# 32. Right reduction

Python provides a left reduction:

```text
(((a op b) op c) op d)
```

There is no standard `reduce_right()`.

For a finite reversible sequence, one approximation is:

```python
result = reduce(
    lambda accumulator, current: operation(current, accumulator),
    reversed(values),
)
```

But this is easy to misuse, especially without an explicit initial value.

Example right-associated subtraction:

```text
10 - (3 - 2)
```

Can be calculated as:

```python
values = [10, 3, 2]

result = reduce(
    lambda accumulator, current: current - accumulator,
    reversed(values),
)
```

Execution:

```text
initial accumulator = 2

current = 3
3 - 2 = 1

current = 10
10 - 1 = 9
```

Result:

```python
9
```

This only works cleanly when reversing the source is possible or after materializing it.

---

# 33. Type hints

A simple homogeneous reduction:

```python
from collections.abc import Callable, Iterable
from typing import TypeVar

T = TypeVar("T")


def custom_reduce(
    function: Callable[[T, T], T],
    iterable: Iterable[T],
) -> T:
    ...
```

But reductions can have a different accumulator type:

```python
from typing import TypeVar

Item = TypeVar("Item")
Accumulator = TypeVar("Accumulator")


def custom_reduce(
    function: Callable[[Accumulator, Item], Accumulator],
    iterable: Iterable[Item],
    initial: Accumulator,
) -> Accumulator:
    ...
```

This reflects:

```text
accumulator type + item type -> accumulator type
```

Example:

```text
int accumulator + str item -> int accumulator
```

---

# 34. CPython internal model

Conceptually, the C implementation performs:

```text
receive callable
receive iterable
receive optional initial
        |
        v
iterator = iter(iterable)
        |
        v
choose starting accumulator
        |
        v
loop:
    current = next(iterator)

    accumulator = callable(
        accumulator,
        current
    )
        |
        v
return final accumulator
```

`reduce()` itself is implemented in compiled machinery, but passing a Python lambda still means one Python callback invocation per reduction step.

```text
compiled reduce loop
        |
        v
Python lambda call
        |
        v
Python bytecode
        |
        v
new accumulator object
```

So `reduce()` is not numerical vectorization.

---

# 35. Performance

For `n` elements and callback cost `T`, complete reduction costs approximately:

```text
O(n * T)
```

Memory overhead for the reduction machinery is generally constant:

```text
O(1)
```

apart from:

- the source iterable’s own memory;
    
- objects created by the callback;
    
- the size of the accumulator.
    

But accumulator design can change complexity dramatically.

Efficient:

```python
accumulator += current_number
```

Potentially inefficient:

```python
accumulator = accumulator + [current_item]
```

because a growing list may be copied every iteration.

---

# 36. AI/ML relevance

Reduction is a fundamental mathematical operation in ML:

```text
many individual values
        |
        v
one aggregate value
```

Examples:

```text
per-sample losses -> total or mean loss

feature values -> norm

predictions -> maximum confidence

Boolean checks -> all valid / any invalid

gradient values -> aggregate update information
```

However, in NumPy and PyTorch, use native reductions:

```python
array.sum()
array.mean()
array.max()
```

```python
tensor.sum()
tensor.mean()
tensor.max()
```

Do not convert numerical arrays into Python objects and run a Python lambda through `functools.reduce()`.

Native array/tensor reductions can operate using optimized compiled kernels and preserve framework behaviour such as device execution and automatic differentiation.

---

# 37. When `reduce()` is appropriate

Use it when:

```text
you have a genuine binary combining operation
+
you need exactly one final result
+
the accumulator logic is short and clear
+
no specialized built-in expresses it better
```

Potentially reasonable:

```python
reduce(merge_configs, configuration_layers, {})
```

```python
reduce(combine_intervals, intervals)
```

```python
reduce(compose_functions, functions)
```

Only when those combining operations are clearly defined and tested.

---

# 38. When not to use it

Avoid `reduce()` when:

- `sum()`, `min()`, `max()`, `any()`, `all()` or `math.prod()` works;
    
- `"".join()` expresses the operation;
    
- a comprehension is clearer;
    
- the callback contains several statements;
    
- you need intermediate values;
    
- you need early termination;
    
- you are accumulating into a mutable container;
    
- NumPy, pandas or PyTorch offers a native reduction;
    
- teammates must mentally simulate several iterations to understand it.
    

Code should not require solving a puzzle merely to appear functional.

---

# Final comparison

```text
reduce(function, iterable, initial?)

    eager
    consumes iterable
    binary callback
    returns one final value
    left-to-right
    no built-in short-circuiting


accumulate(iterable, function)

    lazy
    returns intermediate accumulated values


ordinary loop

    clearest for complex accumulation
    supports conditions, logging and error handling


specialized reduction

    sum
    math.prod
    min
    max
    any
    all
    join

    usually clearest and safest


NumPy/PyTorch reduction

    optimized bulk numerical operation
    preferred for arrays and tensors
```

# Final internal model

```text
reduce(operation, source, initial?)
        |
        +-- create iterator from source
        |
        +-- starting accumulator:
        |       initial, if supplied
        |       otherwise first source item
        |
        +-- for every remaining item:
        |       accumulator =
        |           operation(accumulator, item)
        |
        +-- return final accumulator
```

The core truth is:

> `reduce()` carries one accumulator through an iterable. Every callback result becomes the next callback’s first argument, until only one final result remains.