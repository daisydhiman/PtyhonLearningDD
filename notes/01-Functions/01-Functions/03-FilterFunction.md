# Python `filter()` Function

`filter()` is a built-in higher-order function that **selects items** from an iterable according to a condition.

Basic syntax:

```python
filter(function, iterable, /)
```

Mental model:

```text
input item
    |
    v
predicate function
    |
    +-- truthy  ---> keep original item
    |
    +-- falsy   ---> discard item
```

Example:

```python
numbers = [1, 2, 3, 4, 5, 6]

result = filter(
    lambda number: number % 2 == 0,
    numbers,
)

print(list(result))
```

Output:

```text
[2, 4, 6]
```

The most important distinction is:

```text
map()       transforms items
filter()    selects items
```

---

# 1. `filter()` does not return predicate results

Consider:

```python
numbers = [1, 2, 3, 4]

result = filter(
    lambda number: number % 2 == 0,
    numbers,
)
```

The predicate produces:

```text
1 -> False
2 -> True
3 -> False
4 -> True
```

But `filter()` does not return:

```python
[False, True, False, True]
```

It returns the original items whose predicate result was truthy:

```python
[2, 4]
```

Compare with `map()`:

```python
result = map(
    lambda number: number % 2 == 0,
    numbers,
)

print(list(result))
```

Output:

```python
[False, True, False, True]
```

Therefore:

```text
map(predicate, data)
    returns predicate outputs

filter(predicate, data)
    uses predicate outputs as decisions
    returns original data items
```

---

# 2. Signature and positional-only arguments

The signature is:

```python
filter(function, iterable, /)
```

Both arguments are positional-only because they appear before `/`.

Correct:

```python
filter(is_even, numbers)
```

Incorrect:

```python
filter(
    function=is_even,
    iterable=numbers,
)
```

The `/` is a parameter separator, not division.

---

# 3. Basic named-function example

```python
def is_even(number):
    return number % 2 == 0


numbers = [1, 2, 3, 4, 5, 6]

filtered = filter(is_even, numbers)

print(list(filtered))
```

Output:

```text
[2, 4, 6]
```

Execution:

```text
is_even(1) -> False -> discard 1
is_even(2) -> True  -> keep 2
is_even(3) -> False -> discard 3
is_even(4) -> True  -> keep 4
is_even(5) -> False -> discard 5
is_even(6) -> True  -> keep 6
```

---

# 4. Pass the function object, not its result

Correct:

```python
filtered = filter(is_even, numbers)
```

You are passing a reference to the function object.

Incorrect:

```python
filtered = filter(is_even(), numbers)
```

This tries to call `is_even()` immediately without an argument.

Also wrong:

```python
filtered = filter(is_even(4), numbers)
```

`is_even(4)` returns:

```python
True
```

The call becomes conceptually:

```python
filter(True, numbers)
```

Later, when consumed, Python tries:

```python
True(item)
```

and raises:

```text
TypeError: 'bool' object is not callable
```

---

# 5. `filter()` is lazy

This is critical.

```python
def check(number):
    print("Checking:", number)
    return number % 2 == 0


filtered = filter(check, [1, 2, 3, 4])
```

At this point, nothing is printed.

The predicate has not run.

Now:

```python
print(next(filtered))
```

Output:

```text
Checking: 1
Checking: 2
2
```

One call to `next(filtered)` consumed two source items.

Why?

```text
next(filtered)
    |
    +-- read 1
    +-- check(1) -> False
    +-- discard 1
    |
    +-- read 2
    +-- check(2) -> True
    +-- return 2
```

This is different from `map()`.

With `map()`, one `next()` usually consumes exactly one item.

With `filter()`, one `next()` may consume:

- one item;
    
- several items;
    
- every remaining item;
    
- no returned item before raising `StopIteration`.
    

---

# 6. A rough Python implementation

Conceptually, `filter()` behaves like:

```python
def my_filter(function, iterable):
    for item in iterable:
        if function(item):
            yield item
```

With support for `None`:

```python
def my_filter(function, iterable):
    for item in iterable:
        condition = item if function is None else function(item)

        if condition:
            yield item
```

This is a semantic model, not the exact CPython source.

---

# 7. `filter()` returns a filter iterator

```python
filtered = filter(is_even, [1, 2, 3, 4])
```

The object is not a list:

```python
print(filtered)
```

Output resembles:

```text
<filter object at 0x...>
```

It is an iterator.

```python
print(iter(filtered) is filtered)
```

Output:

```text
True
```

It supports:

```python
next(filtered)
```

But it does not support normal sequence operations such as:

```python
len(filtered)       # TypeError
filtered[0]         # TypeError
filtered[1:3]       # TypeError
```

A filter object does not know in advance how many items will pass the condition.

It must test them.

---

# 8. Filter objects are one-shot

```python
filtered = filter(is_even, [1, 2, 3, 4])

print(list(filtered))
print(list(filtered))
```

Output:

```text
[2, 4]
[]
```

The first `list()` consumes the iterator.

After that:

```text
source exhausted
predicate no longer called
filter object remains exhausted
```

To reuse the results, materialize them:

```python
even_numbers = list(
    filter(is_even, [1, 2, 3, 4])
)

print(even_numbers)
print(even_numbers)
```

Or create a new filter object each time.

---

# 9. Partial consumption

```python
filtered = filter(
    lambda number: number > 3,
    [1, 2, 3, 4, 5, 6],
)
```

First:

```python
print(next(filtered))
```

Output:

```text
4
```

To return `4`, the filter consumed:

```text
1 -> rejected
2 -> rejected
3 -> rejected
4 -> accepted
```

Now:

```python
print(list(filtered))
```

Output:

```text
[5, 6]
```

The rejected items and returned `4` are already gone.

---

# 10. Predicate result does not have to be an actual `bool`

The predicate can return any Python object.

`filter()` checks the result using Python truthiness.

```python
def remaining_text(text):
    return text.strip()


values = ["hello", "", "   ", "python"]

filtered = filter(remaining_text, values)

print(list(filtered))
```

Output:

```python
["hello", "python"]
```

The predicate returns strings:

```text
"hello"  -> truthy
""       -> falsy
""       -> falsy
"python" -> truthy
```

A predicate conventionally returns `True` or `False`, but technically it may return any truthy or falsy object.

For clarity, explicit Boolean predicates are often better:

```python
def is_non_empty(text):
    return bool(text.strip())
```

---

# 11. Truthiness protocol used by `filter()`

For a predicate result, Python conceptually checks:

```text
__bool__()
    |
    +-- if unavailable:
            __len__()
                |
                +-- if unavailable:
                        object is truthy
```

Example:

```python
class Decision:
    def __init__(self, accepted):
        self.accepted = accepted

    def __bool__(self):
        return self.accepted
```

Predicate:

```python
def check(number):
    return Decision(number > 0)
```

Usage:

```python
values = [-2, 0, 3, 5]

print(list(filter(check, values)))
```

Output:

```text
[3, 5]
```

`filter()` truth-tests each `Decision` object.

---

# 12. `filter(None, iterable)`

Passing `None` has special meaning:

```python
filter(None, iterable)
```

It keeps items that are already truthy and removes falsy items.

Example:

```python
values = [
    0,
    1,
    "",
    "hello",
    None,
    [],
    [1],
    False,
    True,
]

result = filter(None, values)

print(list(result))
```

Output:

```python
[1, "hello", [1], True]
```

Common falsy values include:

```text
False
None
0
0.0
0j
""
b""
[]
()
{}
set()
range(0)
```

`filter(None, values)` is approximately:

```python
(item for item in values if item)
```

---

# 13. `filter(None, ...)` does not mean “remove None”

This is a major gotcha.

Suppose:

```python
measurements = [0, None, 5, 10]
```

This:

```python
cleaned = list(filter(None, measurements))
```

produces:

```python
[5, 10]
```

It removes:

```text
None
0
```

But `0` may be valid data.

To remove only `None`:

```python
cleaned = list(
    filter(
        lambda value: value is not None,
        measurements,
    )
)
```

Usually clearer:

```python
cleaned = [
    value
    for value in measurements
    if value is not None
]
```

In AI/ML datasets, zero is frequently meaningful:

- zero income;
    
- zero purchases;
    
- zero probability;
    
- zero pixel intensity;
    
- zero error;
    
- zero balance.
    

Never use `filter(None, data)` as a generic missing-value cleaner unless removing every falsy value is genuinely intended.

---

# 14. `filter(bool, iterable)` versus `filter(None, iterable)`

These usually select the same items:

```python
filter(bool, values)
filter(None, values)
```

But `filter(None, values)` is specialized.

It directly truth-tests each source item.

`filter(bool, values)` conceptually does:

```text
source item
    |
    v
bool(item)
    |
    v
truth-test returned bool
```

Use:

```python
filter(None, values)
```

when your actual intention is to keep truthy values.

---

# 15. Lambda predicates

```python
numbers = range(10)

result = filter(
    lambda number: number % 2 == 0,
    numbers,
)

print(list(result))
```

Output:

```text
[0, 2, 4, 6, 8]
```

Another:

```python
words = ["AI", "machine", "ML", "learning"]

result = filter(
    lambda word: len(word) >= 5,
    words,
)

print(list(result))
```

Output:

```python
["machine", "learning"]
```

Use a lambda when the condition is short and obvious.

Use a named function for meaningful or complicated logic:

```python
def is_valid_training_record(record):
    return (
        record["features"] is not None
        and record["target"] is not None
        and record["confidence"] >= 0.8
    )
```

Then:

```python
valid_records = filter(
    is_valid_training_record,
    records,
)
```

---

# 16. Predicate must normally accept one argument

`filter()` has one source iterable, so it passes one item per predicate call.

Correct:

```python
def is_positive(value):
    return value > 0
```

Wrong arity:

```python
def compare(a, b):
    return a > b


filtered = filter(compare, values)
```

When consumed, Python calls:

```python
compare(item)
```

But `compare()` requires two arguments, causing `TypeError`.

If each item is a pair:

```python
pairs = [
    (10, 5),
    (2, 8),
    (7, 7),
]
```

Use:

```python
result = filter(
    lambda pair: pair[0] > pair[1],
    pairs,
)
```

Output:

```python
[(10, 5)]
```

`filter()` does not automatically unpack tuple items.

---

# 17. Filtering tuple items with unpacking helpers

Given:

```python
records = [
    ("Aman", 70),
    ("Riya", 92),
    ("Karan", 35),
]
```

Lambda:

```python
passed = filter(
    lambda record: record[1] >= 40,
    records,
)
```

Named function:

```python
def has_passed(record):
    name, score = record
    return score >= 40


passed = filter(has_passed, records)
```

Output:

```python
[
    ("Aman", 70),
    ("Riya", 92),
]
```

Unlike `itertools.starmap`, there is no built-in `starfilter`.

You normally unpack inside a helper or comprehension:

```python
passed = [
    (name, score)
    for name, score in records
    if score >= 40
]
```

---

# 18. Input can be any iterable

## List

```python
filter(is_even, [1, 2, 3, 4])
```

## Tuple

```python
filter(is_even, (1, 2, 3, 4))
```

## Range

```python
filter(is_even, range(100))
```

## Generator

```python
source = (number for number in range(10))

filtered = filter(is_even, source)
```

## String

A string iterates character by character:

```python
text = "a1b2c3"

digits = filter(str.isdigit, text)

print("".join(digits))
```

Output:

```text
123
```

## Set

```python
result = filter(is_even, {1, 2, 3, 4})
```

The result follows the set’s iteration order, which should not be treated as meaningful ordering.

---

# 19. Filtering dictionaries

Iterating a dictionary directly produces keys.

```python
data = {
    "name": "dx",
    "age": 19,
    "course": "BCA",
}
```

This filters keys:

```python
result = filter(
    lambda key: len(key) > 3,
    data,
)

print(list(result))
```

Possible output:

```python
["name", "course"]
```

To filter values:

```python
result = filter(
    lambda value: isinstance(value, str),
    data.values(),
)
```

To filter key-value pairs:

```python
result = filter(
    lambda item: isinstance(item[1], str),
    data.items(),
)

print(dict(result))
```

Output:

```python
{
    "name": "dx",
    "course": "BCA",
}
```

---

# 20. `filter()` preserves original items

Suppose:

```python
records = [
    {"name": "Aman", "score": 30},
    {"name": "Riya", "score": 80},
]
```

Predicate:

```python
def passed(record):
    return record["score"] >= 40
```

Filtering:

```python
result = list(filter(passed, records))
```

The result contains the original dictionary objects.

It does not create copies.

```python
print(result[0] is records[1])
```

Output:

```text
True
```

Diagram:

```text
records[1] --------\
                    +----> same dictionary object
result[0] ---------/
```

Mutating the selected object affects the original:

```python
result[0]["score"] = 100

print(records[1]["score"])
```

Output:

```text
100
```

`filter()` selects references. It does not clone data.

---

# 21. Empty iterable

```python
result = filter(is_even, [])

print(list(result))
```

Output:

```text
[]
```

The predicate is never called because there are no source items.

---

# 22. No matching items

```python
result = filter(
    lambda number: number > 100,
    [1, 2, 3],
)

print(list(result))
```

Output:

```text
[]
```

A single `next(result)` scans all source values and then raises `StopIteration`.

```text
1 -> reject
2 -> reject
3 -> reject
source exhausted
StopIteration
```

---

# 23. All items matching

```python
result = filter(
    lambda number: number > 0,
    [1, 2, 3],
)

print(list(result))
```

Output:

```text
[1, 2, 3]
```

Although the output values are unchanged, every item still requires a predicate call and truth test.

---

# 24. Exceptions are delayed until consumption

```python
def valid_number(value):
    return 10 / value > 1


filtered = filter(
    valid_number,
    [5, 2, 0, 1],
)
```

No error occurs yet.

First:

```python
print(next(filtered))
```

Output:

```text
5
```

Second:

```python
print(next(filtered))
```

Output:

```text
2
```

Third attempt:

```python
next(filtered)
```

raises:

```text
ZeroDivisionError
```

The exception happens when the predicate is actually called for `0`.

---

# 25. Continuing after a predicate exception

```python
def check(value):
    if value == 2:
        raise ValueError("invalid value")

    return value > 0


filtered = filter(check, [1, 2, 3])
```

First:

```python
print(next(filtered))
```

Output:

```text
1
```

Next:

```python
try:
    next(filtered)
except ValueError:
    print("caught")
```

The item `2` has already been consumed.

You may continue:

```python
print(next(filtered))
```

Output:

```text
3
```

Internal state:

```text
1 -> accepted and returned
2 -> consumed, predicate raised
3 -> still available
```

The failed item is not retried automatically.

---

# 26. Side effects happen lazily

```python
checked = []

def predicate(value):
    checked.append(value)
    return value > 2


filtered = filter(predicate, [1, 2, 3, 4])

print(checked)
```

Output:

```text
[]
```

Now:

```python
print(next(filtered))
```

Output:

```text
3
```

And:

```python
print(checked)
```

Output:

```text
[1, 2, 3]
```

One `next()` triggered three predicate calls.

This makes `filter()` with side-effect-heavy predicates difficult to reason about.

Predicates should normally only answer a question:

```text
Should this item be kept?
```

They should not perform unrelated work.

---

# 27. Do not use `filter()` mainly for side effects

Bad:

```python
def log_and_check(value):
    print("Checking:", value)
    return value > 0


list(filter(log_and_check, values))
```

This works, but mixes:

- logging;
    
- selection;
    
- iterator consumption.
    

A loop is clearer:

```python
selected = []

for value in values:
    print("Checking:", value)

    if value > 0:
        selected.append(value)
```

---

# 28. Infinite iterables

Because `filter()` is lazy, it can process infinite input.

```python
from itertools import count

even_numbers = filter(
    lambda number: number % 2 == 0,
    count(),
)
```

Request a few:

```python
print(next(even_numbers))
print(next(even_numbers))
print(next(even_numbers))
```

Output:

```text
0
2
4
```

Do not do this:

```python
list(even_numbers)
```

The source never ends, so the list construction never finishes.

Use `islice`:

```python
from itertools import islice

first_five = list(
    islice(even_numbers, 5)
)
```

---

# 29. Combining `filter()` and `map()`

Suppose you want to:

1. keep positive numbers;
    
2. square the remaining numbers.
    

```python
numbers = [-3, -1, 0, 2, 4]
```

Functional pipeline:

```python
positive = filter(
    lambda number: number > 0,
    numbers,
)

squares = map(
    lambda number: number**2,
    positive,
)

print(list(squares))
```

Output:

```text
[4, 16]
```

Pipeline:

```text
numbers
   |
   v
filter(number > 0)
   |
   v
2, 4
   |
   v
map(number ** 2)
   |
   v
4, 16
```

Usually clearer as a comprehension:

```python
squares = [
    number**2
    for number in numbers
    if number > 0
]
```

---

# 30. Filter first or map first?

These are not always equivalent.

## Filter first

```python
result = map(
    transform,
    filter(predicate, values),
)
```

Flow:

```text
source -> predicate -> selected items -> transform
```

`transform()` runs only for accepted items.

## Map first

```python
result = filter(
    predicate,
    map(transform, values),
)
```

Flow:

```text
source -> transform every item -> predicate transformed items
```

These may produce different results and different performance.

Example:

```python
values = [-2, -1, 1, 2]
```

Filter positives then square:

```python
[
    value**2
    for value in values
    if value > 0
]
```

Output:

```python
[1, 4]
```

Square first, then filter positive:

```python
[
    squared
    for squared in (value**2 for value in values)
    if squared > 0
]
```

Output:

```python
[4, 1, 1, 4]
```

Order matters.

---

# 31. `filter()` versus list comprehension

Using `filter()`:

```python
even_numbers = list(
    filter(
        lambda number: number % 2 == 0,
        numbers,
    )
)
```

Using a comprehension:

```python
even_numbers = [
    number
    for number in numbers
    if number % 2 == 0
]
```

The comprehension is usually more readable.

Good `filter()` use:

```python
valid_users = list(
    filter(is_valid_user, users)
)
```

The named predicate reads clearly.

Less readable:

```python
valid_users = list(
    filter(
        lambda user: (
            user.active
            and user.email is not None
            and user.age >= 18
        ),
        users,
    )
)
```

A comprehension or named predicate may be better.

---

# 32. `filter()` versus generator expression

Filter:

```python
filtered = filter(
    lambda number: number > 0,
    numbers,
)
```

Generator expression:

```python
filtered = (
    number
    for number in numbers
    if number > 0
)
```

Both are:

- lazy;
    
- one-shot;
    
- order-preserving;
    
- capable of infinite input.
    

The generator expression often handles complex conditions more clearly:

```python
valid = (
    record
    for record in records
    if record["target"] is not None
    and record["confidence"] >= 0.8
)
```

`filter()` is often clean when a predicate function already exists:

```python
valid = filter(
    is_valid_record,
    records,
)
```

Practical rule:

```text
Existing named predicate:
    filter() can be elegant

Inline custom condition:
    comprehension/generator is often clearer
```

---

# 33. `itertools.filterfalse()`

Normal `filter()` keeps items whose predicate is truthy.

`filterfalse()` keeps items whose predicate is falsy.

```python
from itertools import filterfalse
```

Example:

```python
numbers = [1, 2, 3, 4, 5, 6]

odd_numbers = filterfalse(
    lambda number: number % 2 == 0,
    numbers,
)

print(list(odd_numbers))
```

Output:

```text
[1, 3, 5]
```

Conceptual comparison:

```text
filter(predicate, data)
    keep where predicate(item) is truthy

filterfalse(predicate, data)
    keep where predicate(item) is falsy
```

Instead of:

```python
filter(
    lambda item: not is_invalid(item),
    items,
)
```

you can write:

```python
filterfalse(
    is_invalid,
    items,
)
```

This may communicate intention more clearly.

---

# 34. `filterfalse(None, iterable)`

```python
from itertools import filterfalse

values = [0, 1, "", "hello", None, [], [1]]

falsy_values = filterfalse(None, values)

print(list(falsy_values))
```

Output:

```python
[0, "", None, [],]
```

It keeps items whose own truthiness is false.

---

# 35. Preserving order

`filter()` preserves the iteration order of its input.

```python
values = [5, 1, 8, 3, 10]

result = filter(
    lambda value: value > 4,
    values,
)

print(list(result))
```

Output:

```text
[5, 8, 10]
```

It does not sort.

It does not deduplicate.

It only removes items that fail the condition.

---

# 36. Source mutation before consumption

Because `filter()` is lazy:

```python
numbers = [1, 2, 3, 4]

filtered = filter(
    lambda number: number % 2 == 0,
    numbers,
)

numbers[1] = 10

print(list(filtered))
```

Output:

```text
[10, 4]
```

The list iterator reads values after the mutation.

Creation of `filter()` does not freeze the source data.

---

# 37. Structural mutation during filtering

This is dangerous:

```python
numbers = [1, 2, 3, 4]

def predicate(value):
    if value == 1:
        numbers.remove(2)

    return True


print(list(filter(predicate, numbers)))
```

Because the list changes while being iterated, elements may shift and be skipped.

Do not structurally modify the source container while filtering it.

Safer:

```python
result = [
    value
    for value in numbers
    if condition(value)
]
```

and mutate only after iteration is complete.

---

# 38. Filter stores references to the predicate and source iterator

```python
def is_positive(value):
    return value > 0


filtered = filter(
    is_positive,
    [-1, 2, 3],
)

is_positive = None
```

The filter still works:

```python
print(list(filtered))
```

Output:

```text
[2, 3]
```

Why?

```text
initially:

name is_positive ----\
                      +---> function object
filter.func ----------/


after is_positive = None:

name is_positive ----------> None
filter.func ----------------> original function object
```

Rebinding the external name does not change the callable already stored inside the filter object.

---

# 39. Callable objects as predicates

```python
class MinimumValue:
    def __init__(self, minimum):
        self.minimum = minimum

    def __call__(self, value):
        return value >= self.minimum
```

Usage:

```python
at_least_ten = MinimumValue(10)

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

This is useful when the predicate requires configuration or state.

---

# 40. Bound methods as predicates

```python
words = [
    "123",
    "abc",
    "45",
    "a1",
]

numeric_words = filter(
    str.isdigit,
    words,
)

print(list(numeric_words))
```

Output:

```text
["123", "45"]
```

Conceptually:

```python
str.isdigit("123")
str.isdigit("abc")
str.isdigit("45")
str.isdigit("a1")
```

No lambda is required.

---

# 41. Predicate state and reproducibility

A predicate may retain state:

```python
class KeepFirst:
    def __init__(self, limit):
        self.limit = limit
        self.count = 0

    def __call__(self, value):
        if self.count >= self.limit:
            return False

        self.count += 1
        return True
```

Usage:

```python
predicate = KeepFirst(2)

result = filter(
    predicate,
    [10, 20, 30, 40],
)

print(list(result))
```

Output:

```text
[10, 20]
```

This works, but the condition now depends on previous calls.

A predicate is no longer simply:

```text
decision = f(current_item)
```

It becomes:

```text
decision = f(current_item, hidden_state)
```

Stateful predicates can complicate:

- debugging;
    
- testing;
    
- concurrency;
    
- repeated execution;
    
- reproducibility.
    

This is particularly risky in AI/ML preprocessing pipelines.

---

# 42. NumPy truth-value gotcha

Suppose a predicate returns a multi-element NumPy array:

```python
import numpy as np

arrays = [
    np.array([1, 2]),
    np.array([0, 0]),
]

result = filter(
    lambda array: array > 0,
    arrays,
)
```

For the first item, the predicate returns:

```python
array([True, True])
```

`filter()` then tries to truth-test the entire array.

NumPy rejects this because it is ambiguous:

```text
ValueError:
The truth value of an array with more than one element is ambiguous
```

You must specify the intended reduction.

Keep arrays where any element is positive:

```python
result = filter(
    lambda array: (array > 0).any(),
    arrays,
)
```

Keep arrays where every element is positive:

```python
result = filter(
    lambda array: (array > 0).all(),
    arrays,
)
```

---

# 43. PyTorch tensor truth-value gotcha

A multi-element tensor also cannot usually be used as one Boolean decision.

Bad:

```python
result = filter(
    lambda tensor: tensor > 0,
    tensors,
)
```

The predicate may return a multi-element Boolean tensor.

Use an explicit reduction:

```python
result = filter(
    lambda tensor: (tensor > 0).any().item(),
    tensors,
)
```

or:

```python
result = filter(
    lambda tensor: (tensor > 0).all().item(),
    tensors,
)
```

But for large tensors, Python-level `filter()` is usually not the right numerical tool.

---

# 44. NumPy boolean masking is not `filter()`

Python filtering:

```python
result = list(
    filter(
        lambda value: value > 0,
        array,
    )
)
```

This processes values through Python one at a time.

NumPy masking:

```python
result = array[array > 0]
```

Mental model:

```text
Python filter:

element -> Python predicate
element -> Python predicate
element -> Python predicate
...


NumPy mask:

one array comparison request
        |
        v
compiled element-wise operation
        |
        v
Boolean mask
        |
        v
compiled selection
```

For numerical arrays, prefer:

```python
array[array > 0]
```

not Python `filter()`.

---

# 45. pandas filtering

Do not normally write:

```python
filtered_rows = filter(
    lambda row: row["score"] >= 40,
    dataframe.to_dict("records"),
)
```

This converts data and runs Python once per record.

Use pandas Boolean indexing:

```python
filtered = dataframe[
    dataframe["score"] >= 40
]
```

Combined conditions require element-wise operators:

```python
filtered = dataframe[
    (dataframe["score"] >= 40)
    & (dataframe["attendance"] >= 75)
]
```

Use:

```text
&
|
~
```

not scalar Python:

```text
and
or
not
```

for pandas Series conditions.

---

# 46. AI/ML examples

## Remove records with missing targets

```python
valid_records = filter(
    lambda record: record["target"] is not None,
    records,
)
```

## Keep predictions above a confidence threshold

```python
confident_predictions = filter(
    lambda prediction: prediction["confidence"] >= 0.9,
    predictions,
)
```

## Keep valid file extensions

```python
image_paths = filter(
    lambda path: path.suffix.lower() in {
        ".jpg",
        ".jpeg",
        ".png",
    },
    paths,
)
```

## Keep tokens longer than one character

```python
useful_tokens = filter(
    lambda token: len(token) > 1,
    tokens,
)
```

## Keep non-empty text after stripping

Be careful because `filter(None, documents)` considers `" "` truthy.

```python
documents = [
    "machine learning",
    "",
    "   ",
    "AI",
]
```

This:

```python
list(filter(None, documents))
```

keeps:

```python
["machine learning", "   ", "AI"]
```

Because `" "` is a non-empty string and therefore truthy.

Correct:

```python
clean_documents = filter(
    lambda document: bool(document.strip()),
    documents,
)
```

---

# 47. Filtering before train-test splitting can cause bias

This is not a Python-language issue, but it matters in ML.

Suppose you filter data based on information related to the target:

```python
data = filter(
    lambda row: row["future_outcome"] is favorable,
    data,
)
```

You may unintentionally create a biased or unrealistic dataset.

Filtering data is not automatically harmless preprocessing.

Always ask:

```text
Why is this row being removed?

Would this information be available at prediction time?

Does filtering alter the target distribution?

Does it remove difficult or minority cases?

Does it leak future information?
```

A perfectly implemented `filter()` can still produce a scientifically invalid dataset.

---

# 48. Performance

Suppose there are `n` source items and the predicate costs `P`.

Fully consuming the filter costs roughly:

```text
O(n * P)
```

If the predicate is constant-time:

```text
O(n)
```

Creation of the filter object is cheap.

But laziness does not eliminate work.

It only delays the work until values are requested.

Memory usage is small because the filter object stores approximately:

- predicate reference;
    
- source iterator reference;
    
- iterator state.
    

It does not store all selected values unless you convert it to a collection.

---

# 49. Simplified CPython structure

A CPython filter object is conceptually similar to:

```c
typedef struct {
    PyObject_HEAD
    PyObject *func;
    PyObject *it;
} filterobject;
```

Mental representation:

```text
filter object
+----------------------------+
| ob_refcnt                  |
| ob_type                    |
| func ---> predicate/None   |
| it   ---> source iterator  |
+----------------------------+
```

It is a dedicated iterator object, not a suspended Python generator frame.

---

# 50. Simplified internal `next()` algorithm

Conceptually:

```text
next(filter_object)
    |
    v
loop:
    |
    +-- item = next(source_iterator)
    |       |
    |       +-- exhausted?
    |               |
    |               v
    |          StopIteration
    |
    +-- if predicate is None:
    |       decision = truthiness(item)
    |
    +-- otherwise:
    |       result = predicate(item)
    |       decision = truthiness(result)
    |
    +-- decision truthy?
            |
            +-- yes -> return original item
            |
            +-- no  -> continue loop
```

This explains why one `next()` may consume many source elements.

---

# 51. Reference-count flow conceptually

For each candidate item:

```text
source iterator
      |
      v
candidate PyObject*
      |
      +-- passed to predicate
      |
      +-- predicate result truth-tested
      |
      +-- predicate result released
      |
      +-- candidate accepted?
              |
              +-- yes -> candidate returned
              |
              +-- no  -> candidate released
```

The filter returns the candidate object itself, not the predicate result.

---

# 52. `filter()` is implemented in C, but predicates may still be Python

The filter iteration machinery is implemented in compiled CPython code.

But this predicate:

```python
lambda value: value > 0
```

is an ordinary Python function.

For each candidate:

```text
C filter loop
    |
    v
Python lambda call
    |
    v
Python bytecode
    |
    v
truth test
```

Therefore, `filter()` is not equivalent to NumPy or PyTorch vectorization.

A C-implemented callable such as `str.isdigit` may reduce callback overhead compared with a Python wrapper lambda:

```python
filter(str.isdigit, words)
```

is preferable to:

```python
filter(
    lambda word: word.isdigit(),
    words,
)
```

when both express the same behavior clearly.

---

# 53. C++ comparison

Python:

```python
result = filter(is_even, numbers)
```

Traditional C++ approach with `std::copy_if`:

```cpp
#include <algorithm>
#include <vector>

std::vector<int> result;

std::copy_if(
    numbers.begin(),
    numbers.end(),
    std::back_inserter(result),
    [](int value) {
        return value % 2 == 0;
    }
);
```

`std::copy_if` eagerly copies accepted elements into an output container.

Modern C++ ranges can create a lazy filter view:

```cpp
auto result =
    numbers
    | std::views::filter([](int value) {
          return value % 2 == 0;
      });
```

This is conceptually closer to Python’s lazy `filter()`.

Comparison:

```text
Python filter:
    dynamic callable
    runtime truthiness
    lazy iterator
    returns original object references
    per-item Python overhead possible

C++ ranges filter view:
    statically typed predicate
    compile-time checking
    lazy view
    compiler may inline predicate
    usually lower overhead
```

---

# 54. Common gotchas

## Gotcha 1: expecting a list

```python
filtered = filter(predicate, values)
```

This returns a filter iterator, not a list.

---

## Gotcha 2: forgetting laziness

```python
filter(predicate, values)
```

does not execute the complete filtering process.

---

## Gotcha 3: one `next()` may consume many inputs

The filter skips rejected items internally.

---

## Gotcha 4: one-shot exhaustion

After consumption, the filter cannot restart.

---

## Gotcha 5: passing a function result

Wrong:

```python
filter(predicate(), values)
```

Correct:

```python
filter(predicate, values)
```

---

## Gotcha 6: predicate wrong arity

The predicate receives one source item.

---

## Gotcha 7: `filter(None, ...)` removes all falsy values

It does not remove only `None`.

---

## Gotcha 8: whitespace strings are truthy

```python
bool("   ")
```

is:

```text
True
```

Use `.strip()` when required.

---

## Gotcha 9: predicate output need not be Boolean

Truthiness is applied, sometimes producing surprising behavior.

---

## Gotcha 10: NumPy arrays and tensors may reject truth testing

Use `.any()` or `.all()` explicitly.

---

## Gotcha 11: selected items are original references

No copy is created.

---

## Gotcha 12: source mutation affects lazy iteration

The source is not frozen at filter creation.

---

## Gotcha 13: exceptions occur later

The line creating the filter may succeed while later consumption fails.

---

## Gotcha 14: using filter for side effects

Use a loop when side effects are the main purpose.

---

## Gotcha 15: confusing Python filtering with vectorized masking

For arrays, DataFrames and tensors, prefer their native Boolean indexing.

---

# 55. When `filter()` is a good choice

Use it when you have:

```text
one clear predicate
+
one iterable
+
need to keep original matching items
+
lazy processing is useful
```

Good examples:

```python
filter(str.isdigit, words)
```

```python
filter(is_valid_record, records)
```

```python
filter(None, values)
```

when removing all falsy values is genuinely intended.

```python
filter(path.exists, paths)
```

assuming filesystem checks and delayed side effects are acceptable.

---

# 56. When not to use it

Avoid `filter()` when:

- a comprehension is clearer;
    
- the condition requires several statements;
    
- you need per-item exception handling;
    
- side effects are the main goal;
    
- you need indexing or repeated traversal;
    
- a NumPy/pandas/PyTorch Boolean mask exists;
    
- the predicate has complicated hidden state;
    
- you need to transform items as well as select them;
    
- delayed execution would be confusing.
    

---

# 57. Final comparison

```text
filter(predicate, iterable)

    lazy
    one-shot
    keeps original items
    uses truthiness
    clean with named predicates


[item for item in iterable if condition]

    eager list
    highly readable
    supports inline conditions naturally


(item for item in iterable if condition)

    lazy
    one-shot
    often clearer for custom conditions


ordinary for loop

    best for multiple statements
    logging
    error handling
    side effects
    break/continue


NumPy/pandas/PyTorch mask

    vectorized
    compiled bulk operation
    correct choice for numerical/tabular data
```

# Final internal model

```text
filter(predicate, source)
        |
        +-- call iter(source)
        +-- store source iterator
        +-- store predicate or None
        +-- return filter object
        |
        v
next(filter_object)
        |
        +-- retrieve candidate
        +-- evaluate predicate/truthiness
        |
        +-- falsy:
        |       discard candidate
        |       continue scanning
        |
        +-- truthy:
                return original candidate
```

The core truth is:

> `filter()` does not calculate a new value for each input. It lazily scans the input and returns the original items whose predicate results are truthy.