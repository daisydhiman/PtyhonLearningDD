# Memoization with `functools.lru_cache`

**Memoization** means remembering a function’s result for a specific set of arguments so that repeating the same call can return the saved result instead of recomputing it.

Python provides this through:

```python
from functools import lru_cache
```

Basic use:

```python
from functools import lru_cache


@lru_cache(maxsize=128)
def expensive_function(value):
    print("Actually calculating")
    return value * value
```

Calls:

```python
print(expensive_function(5))
print(expensive_function(5))
```

Output:

```text
Actually calculating
25
25
```

The function body ran only once.

The second call found the saved result.

---

# 1. Core mental model

Without caching:

```text
function(5)
    |
    v
calculate result
    |
    v
25

function(5)
    |
    v
calculate again
    |
    v
25
```

With caching:

```text
first function(5)
        |
        v
cache lookup: key 5 missing
        |
        v
execute original function
        |
        v
store 5 -> 25
        |
        v
return 25


second function(5)
        |
        v
cache lookup: key 5 found
        |
        v
return cached 25
```

Officially, `lru_cache` wraps a function with a memoizing callable and stores up to `maxsize` recent calls. It is most useful when an expensive or I/O-bound operation is repeatedly called with the same arguments. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 2. What does LRU mean?

LRU means:

```text
Least Recently Used
```

When the cache reaches its size limit, the entry that has gone unused for the longest time is removed.

Suppose:

```python
@lru_cache(maxsize=3)
def calculate(value):
    return value * 10
```

Calls:

```python
calculate(1)
calculate(2)
calculate(3)
```

Cache:

```text
Most recently used                 Least recently used
        3                2                 1
```

Now call:

```python
calculate(1)
```

`1` becomes the most recently used:

```text
Most recently used                 Least recently used
        1                3                 2
```

Now call:

```python
calculate(4)
```

The cache is full, so the least recently used key, `2`, is removed:

```text
Before inserting 4:

1 -> 3 -> 2
          ^
          least recently used


After inserting 4:

4 -> 1 -> 3

2 was evicted
```

Calling `calculate(2)` again now causes a cache miss and recomputation.

---

# 3. Decorator expansion

This:

```python
@lru_cache(maxsize=128)
def calculate(value):
    return value * value
```

is approximately:

```python
def calculate(value):
    return value * value


calculate = lru_cache(maxsize=128)(
    calculate
)
```

There are two stages:

```text
lru_cache(maxsize=128)
        |
        v
returns a decorator


decorator(original_calculate)
        |
        v
returns caching wrapper


name calculate
        |
        v
caching wrapper
```

The original function remains accessible through:

```python
calculate.__wrapped__
```

Python’s documentation explicitly provides `__wrapped__` for introspection, bypassing the cache, or applying a different cache configuration. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 4. Two supported decorator forms

You can use:

```python
@lru_cache
def function(value):
    ...
```

This uses the default:

```text
maxsize = 128
typed   = False
```

Or configure it:

```python
@lru_cache(
    maxsize=256,
    typed=True,
)
def function(value):
    ...
```

Direct use as `@lru_cache` has been supported since Python 3.8. ([Python documentation](https://docs.python.org/3/whatsnew/3.8.html "What’s New In Python 3.8 — Python 3.14.6 documentation"))

---

# 5. Cache hit and cache miss

A **cache miss** occurs when no matching entry exists.

```text
function(10)
    |
    v
key 10 not present
    |
    v
execute original function
    |
    v
store result
```

A **cache hit** occurs when a matching entry exists.

```text
function(10)
    |
    v
key 10 present
    |
    v
return saved result
```

Example:

```python
from functools import lru_cache


@lru_cache(maxsize=4)
def square(value):
    print(f"Computing square({value})")
    return value * value
```

Calls:

```python
print(square(2))  # Miss
print(square(3))  # Miss
print(square(2))  # Hit
print(square(3))  # Hit
print(square(4))  # Miss
```

Output:

```text
Computing square(2)
4

Computing square(3)
9

4

9

Computing square(4)
16
```

---

# 6. Cache statistics with `cache_info()`

Decorated functions provide:

```python
function.cache_info()
```

Example:

```python
print(square.cache_info())
```

Possible output:

```text
CacheInfo(
    hits=2,
    misses=3,
    maxsize=4,
    currsize=3
)
```

Meaning:

```text
hits:
    Calls answered from cache

misses:
    Calls that required computation

maxsize:
    Maximum stored entries

currsize:
    Entries currently stored
```

The official wrapper exposes `cache_info()` specifically so you can measure effectiveness and tune `maxsize`. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

A useful metric is the hit rate:

```text
hit rate = hits / (hits + misses)
```

Example:

```text
hits   = 80
misses = 20

hit rate = 80 / 100 = 0.8 = 80%
```

A very low hit rate may mean the cache is wasting memory and adding overhead without much benefit.

---

# 7. Clearing the cache

Use:

```python
square.cache_clear()
```

This:

- removes all saved entries;
    
- resets hit and miss statistics.
    

```python
print(square.cache_info())

square.cache_clear()

print(square.cache_info())
```

After clearing:

```text
CacheInfo(
    hits=0,
    misses=0,
    maxsize=4,
    currsize=0
)
```

The official implementation resets both the cache and its statistics. ([GitHub](https://github.com/python/cpython/tree/3.14/Lib/functools.py "cpython/Lib/functools.py at 3.14 · python/cpython · GitHub"))

---

# 8. Viewing configuration

Use:

```python
square.cache_parameters()
```

Result:

```python
{
    "maxsize": 4,
    "typed": False,
}
```

This returned dictionary is informational.

Changing it does not reconfigure the existing cache:

```python
parameters = square.cache_parameters()

parameters["maxsize"] = 1000
```

The actual cache still has its original configuration. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

To change the size, redecorate the original function:

```python
square = lru_cache(maxsize=1000)(
    square.__wrapped__
)
```

---

# 9. Bypassing the cache

Because `lru_cache` preserves the original function through `__wrapped__`, you can call:

```python
result = square.__wrapped__(5)
```

This executes the original function directly.

It does not:

- check the cache;
    
- create a cache hit;
    
- store the newly computed result in the wrapper’s cache.
    

Example:

```python
@lru_cache(maxsize=4)
def calculate(value):
    print("Computing")
    return value * 2
```

```python
calculate(5)
calculate(5)
calculate.__wrapped__(5)
```

Output:

```text
Computing
Computing
```

The normal second call was cached, but the `__wrapped__` call bypassed the cache.

---

# 10. Fibonacci without memoization

A classic recursive Fibonacci function:

```python
def fibonacci(number):
    if number < 2:
        return number

    return (
        fibonacci(number - 1)
        + fibonacci(number - 2)
    )
```

For:

```python
fibonacci(5)
```

The recursion tree contains repeated work:

```text
fib(5)
├── fib(4)
│   ├── fib(3)
│   │   ├── fib(2)
│   │   │   ├── fib(1)
│   │   │   └── fib(0)
│   │   └── fib(1)
│   └── fib(2)
│       ├── fib(1)
│       └── fib(0)
└── fib(3)
    ├── fib(2)
    │   ├── fib(1)
    │   └── fib(0)
    └── fib(1)
```

Functions such as `fib(3)`, `fib(2)` and `fib(1)` are calculated repeatedly.

---

# 11. Fibonacci with `lru_cache`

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

Now each unique input is calculated once:

```text
fib(5) miss
    fib(4) miss
        fib(3) miss
            fib(2) miss
                fib(1) miss -> 1 cached
                fib(0) miss -> 0 cached
            fib(2) result -> 1 cached
            fib(1) hit
        fib(3) result -> 2 cached
        fib(2) hit
    fib(4) result -> 3 cached
    fib(3) hit
fib(5) result -> 5 cached
```

The official documentation uses Fibonacci as a dynamic-programming example and shows that later recursive calls become cache hits. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 12. Recursive calls must use the decorated name

Correct:

```python
@lru_cache(maxsize=None)
def fibonacci(number):
    if number < 2:
        return number

    return (
        fibonacci(number - 1)
        + fibonacci(number - 2)
    )
```

Inside the original function, the global name `fibonacci` points to the caching wrapper.

Therefore, recursive calls pass through the cache.

Structure:

```text
public name fibonacci
         |
         v
lru_cache wrapper
         |
         v
original fibonacci
         |
         v
recursive lookup of name fibonacci
         |
         v
wrapper again
```

If recursion bypassed the decorated name, recursive subproblems would not benefit from caching.

---

# 13. `maxsize`

## Default: `128`

```python
@lru_cache()
def function(...):
    ...
```

The cache stores up to 128 entries.

## Bounded cache

```python
@lru_cache(maxsize=256)
def function(...):
    ...
```

Once full, least-recently-used entries are evicted.

## Unlimited cache

```python
@lru_cache(maxsize=None)
def function(...):
    ...
```

No entries are evicted, so the cache can grow without bound. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

## No storage

In CPython’s implementation, `maxsize=0` disables result storage while still counting calls as misses:

```python
@lru_cache(maxsize=0)
def function(value):
    ...
```

The original function executes every time. ([GitHub](https://github.com/python/cpython/tree/3.14/Lib/functools.py "cpython/Lib/functools.py at 3.14 · python/cpython · GitHub"))

This can occasionally be useful for temporarily disabling caching while retaining the same decorated API, but it is rarely needed in normal application code.

---

# 14. `functools.cache`

Python also provides:

```python
from functools import cache
```

This:

```python
@cache
def function(value):
    ...
```

is equivalent to:

```python
@lru_cache(maxsize=None)
def function(value):
    ...
```

Because it never evicts entries, `cache` can be smaller and faster than a size-limited LRU cache, but it can also grow indefinitely. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

Use:

```text
@cache
```

when the input domain is small and safely bounded.

Use:

```text
@lru_cache(maxsize=N)
```

for long-running applications where unbounded growth is dangerous.

---

# 15. Function arguments become the cache key

Conceptually:

```python
function(10, mode="fast")
```

creates a key derived from:

```text
positional arguments:
    (10,)

keyword arguments:
    {"mode": "fast"}
```

The cache behaves conceptually like:

```python
cache[key] = result
```

This is why every argument used in the key must be hashable. Python’s official documentation states that positional and keyword arguments must be hashable because a dictionary is used for cached results. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 16. Hashable arguments

Common hashable values:

```text
int
float
str
bytes
tuple containing hashable values
frozenset
None
many immutable user-defined objects
```

Common unhashable values:

```text
list
dict
set
bytearray
most mutable containers
```

Valid:

```python
@lru_cache
def process(value):
    return value * 2


process(10)
process("hello")
process((1, 2, 3))
```

Invalid:

```python
process([1, 2, 3])
```

This raises:

```text
TypeError: unhashable type: 'list'
```

The error occurs while creating or looking up the cache key, before the original function is called.

---

# 17. A tuple is hashable only if its contents are hashable

Valid:

```python
function((1, 2, 3))
```

Invalid:

```python
function(([1, 2], [3, 4]))
```

Although the outer object is a tuple, it contains lists.

```text
tuple
  |
  +-- list -> unhashable
  +-- list -> unhashable
```

Therefore the complete tuple cannot be hashed.

Possible conversion:

```python
immutable_data = tuple(
    tuple(row)
    for row in data
)
```

But convert mutable input to immutable form only when the meaning is correct.

---

# 18. Cache keys are based on calls, not fully normalized signatures

Consider:

```python
@lru_cache
def calculate(a, b=10):
    print("Computing")
    return a + b
```

These calls can create different cache entries:

```python
calculate(5)
calculate(5, 10)
calculate(a=5, b=10)
```

Even though all three calls eventually bind:

```text
a = 5
b = 10
```

`lru_cache` creates keys from the supplied positional and keyword argument patterns rather than fully binding every call to one canonical signature representation.

Similarly, these keyword orders may produce separate entries:

```python
function(a=1, b=2)
function(b=2, a=1)
```

The current implementation preserves keyword insertion order while constructing keys, and the documentation warns that distinct argument patterns may be cached separately. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

This can reduce cache efficiency if callers use inconsistent call styles.

A good convention is to call cached functions consistently.

---

# 19. `typed=False`

Default:

```python
@lru_cache(
    maxsize=128,
    typed=False,
)
```

With `typed=False`, calls involving numerically equal values of different types may sometimes share entries.

For example:

```python
function(1)
function(1.0)
```

However, Python’s documentation deliberately says this is not an absolute rule: some types, including certain combinations such as `str` and `int`, may still be cached separately even when `typed=False`. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

Do not build program correctness around subtle key-sharing behavior when `typed=False`.

---

# 20. `typed=True`

```python
@lru_cache(
    maxsize=128,
    typed=True,
)
def identify(value):
    print("Computing")
    return type(value).__name__
```

Calls:

```python
identify(1)
identify(1.0)
```

These create separate entries because:

```text
1:
    type int

1.0:
    type float
```

The generated cache key includes immediate argument types when `typed=True`. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 21. `typed=True` applies only to immediate arguments

Consider:

```python
from decimal import Decimal
from fractions import Fraction
```

Direct arguments:

```python
function(Decimal(42))
function(Fraction(42))
```

With `typed=True`, these are distinct.

But nested inside a tuple:

```python
function(("answer", Decimal(42)))
function(("answer", Fraction(42)))
```

Type specificity is applied to the immediate tuple argument, not recursively to every contained value.

Both immediate arguments have type:

```text
tuple
```

The official docs explicitly note this immediate-argument limitation. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 22. Cached return values are stored by reference

```python
@lru_cache
def create_list(value):
    return [value]
```

Call:

```python
first = create_list(10)
second = create_list(10)

print(first is second)
```

Output:

```text
True
```

The cache returns the same stored list object.

Diagram:

```text
cache entry
    |
    v
list object [10]
    ^             ^
    |             |
first          second
```

The cache does not create a copy for each hit.

---

# 23. Mutable-result danger

```python
first = create_list(10)

first.append(20)

second = create_list(10)

print(second)
```

Output:

```python
[10, 20]
```

The cached object was mutated.

This can cause extremely confusing bugs.

Bad cached function:

```python
@lru_cache
def create_configuration(name):
    return {
        "name": name,
        "options": [],
    }
```

Every matching caller receives the same dictionary.

Safer possibilities:

```python
@lru_cache
def create_configuration(name):
    return (
        name,
        (),
    )
```

or copy at the public boundary:

```python
from copy import deepcopy


@lru_cache
def _load_configuration(name):
    return expensive_load(name)


def load_configuration(name):
    return deepcopy(
        _load_configuration(name)
    )
```

Copying has its own cost, so design deliberately.

The official documentation notes that the cache retains references to both arguments and return values until eviction or clearing. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 24. Cached arguments are also retained

```python
@lru_cache(maxsize=128)
def process(large_object):
    return expensive_result(large_object)
```

The cache keeps a reference to `large_object` as part of the key.

Even if all external names are deleted:

```python
del large_object
```

the object may remain alive because the cache still references it.

```text
cache key
    |
    v
large argument object
```

It remains reachable until:

- its entry is evicted;
    
- `cache_clear()` is called;
    
- the decorated function itself becomes unreachable.
    

This can be a major memory-retention problem.

---

# 25. Successful return values are cached; exceptions are not

Conceptually:

```text
cache miss
    |
    v
call original function
    |
    +-- returns successfully
    |       |
    |       v
    |   insert result into cache
    |
    +-- raises exception
            |
            v
        propagate exception
        no result stored
```

The CPython implementation only inserts into the cache after the wrapped function successfully returns. ([GitHub](https://github.com/python/cpython/tree/3.14/Lib/functools.py "cpython/Lib/functools.py at 3.14 · python/cpython · GitHub"))

Example:

```python
calls = 0


@lru_cache
def parse(value):
    global calls
    calls += 1

    if value == "bad":
        raise ValueError("Invalid input")

    return int(value)
```

```python
for _ in range(2):
    try:
        parse("bad")
    except ValueError:
        pass

print(calls)
```

Output:

```text
2
```

The exception was recomputed both times.

---

# 26. `None`, `False`, and zero are valid cached results

```python
@lru_cache
def lookup(key):
    print("Searching")

    if key == "missing":
        return None

    return key
```

Calls:

```python
lookup("missing")
lookup("missing")
```

`None` is cached normally.

The cache must distinguish:

```text
key absent from cache
```

from:

```text
key present with result None
```

Implementations use a unique internal sentinel for cache misses rather than using `None`. The Python fallback implementation explicitly creates a unique sentinel object for this purpose. ([GitHub](https://github.com/python/cpython/tree/3.14/Lib/functools.py "cpython/Lib/functools.py at 3.14 · python/cpython · GitHub"))

---

# 27. Functions with side effects should generally not be cached

Bad example:

```python
@lru_cache
def send_notification(user_id):
    actually_send_notification(user_id)
    return True
```

First call:

```text
notification sent
result cached
```

Second identical call:

```text
cached True returned
notification not sent
```

The function’s behavior is more than computing and returning a value.

`lru_cache` is intended for reusable computed values, not functions whose important behavior is a side effect. The official docs advise against caching functions with side effects or impure functions such as time or random generators. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 28. Impure functions produce stale or incorrect results

Bad:

```python
import time


@lru_cache
def current_time():
    return time.time()
```

Every call returns the first cached timestamp.

Bad:

```python
import random


@lru_cache
def random_number():
    return random.random()
```

The “random” function now returns the same cached value.

Also dangerous:

```python
@lru_cache
def read_file(path):
    return path.read_text()
```

If the file changes, the cached result remains old until eviction or clearing.

Caching is correct only when:

```text
same arguments
    |
    v
same valid result
```

for the intended cache lifetime.

---

# 29. Pure-function ideal

The safest cache target resembles a pure function:

```text
result depends only on explicit arguments

no meaningful side effects

same arguments imply same result

returned object is safe to reuse
```

Example:

```python
@lru_cache
def binomial_coefficient(n, k):
    ...
```

Less safe:

```python
@lru_cache
def get_user(user_id):
    return database.query(user_id)
```

The database record may change.

Caching I/O can still be valid, but then you need an explicit invalidation or expiry policy. `lru_cache` has size-based eviction, not time-based expiry.

---

# 30. `lru_cache` has no built-in TTL

TTL means:

```text
Time To Live
```

For example:

```text
cache this result for 60 seconds
```

`lru_cache` does not automatically expire an entry merely because time has passed.

Entries leave because:

- the LRU cache evicts them after reaching `maxsize`;
    
- you call `cache_clear()`;
    
- the wrapper is discarded.
    

Therefore, it is not automatically suitable for rapidly changing web, database, weather, market or user-state data.

---

# 31. Manual invalidation

Simple global clearing:

```python
get_user.cache_clear()
```

This removes every cached user.

There is no public built-in method such as:

```python
get_user.remove_only_this_key(user_id)
```

for selectively removing one `lru_cache` entry.

Possible strategies include:

```text
1. Clear the complete cache

2. Include a version number in the arguments

3. Use immutable state identifiers

4. Use a custom cache supporting key deletion

5. Use a TTL-aware caching system
```

Version-key example:

```python
@lru_cache
def load_model_configuration(
    model_id,
    configuration_version,
):
    ...
```

When configuration changes, increment the version.

The new call gets a new cache entry.

---

# 32. Method caching

```python
from functools import lru_cache


class Calculator:
    @lru_cache(maxsize=128)
    def calculate(self, value):
        print("Computing")
        return value * 2
```

Calls:

```python
first = Calculator()
second = Calculator()

first.calculate(10)
first.calculate(10)
second.calculate(10)
```

The first two calls use the same cache entry.

The call on `second` normally creates another entry because `self` is part of the cache key.

Conceptual keys:

```text
(first_instance, 10)

(second_instance, 10)
```

Python’s documentation explicitly states that cached methods include `self` in the cache. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

---

# 33. Method cache is attached at the class level

For:

```python
class Calculator:
    @lru_cache(maxsize=128)
    def calculate(self, value):
        ...
```

The wrapper is stored in:

```python
Calculator.__dict__["calculate"]
```

All instances use the same wrapper and underlying cache.

The entries differ because `self` is included in each key.

```text
shared method cache
├── (instance A, 10) -> 20
├── (instance A, 20) -> 40
├── (instance B, 10) -> 20
└── ...
```

The Python FAQ describes `lru_cache` method caching as class-level caching, in contrast to `cached_property`, which stores a value on an individual instance. ([Python documentation](https://docs.python.org/3/faq/programming.html "Programming FAQ — Python 3.14.6 documentation"))

---

# 34. Cached methods can keep instances alive

Because `self` is stored in the cache key:

```text
cache
  |
  v
self instance
```

the cache holds a strong reference to the instance.

Deleting the external name:

```python
del instance
```

does not necessarily destroy it immediately.

It may remain alive until:

- the entry is evicted;
    
- the method cache is cleared;
    
- the class and wrapper are released.
    

The Python FAQ specifically warns that instances are kept alive until they age out of an `lru_cache` or the cache is cleared. ([Python documentation](https://docs.python.org/3/faq/programming.html "Programming FAQ — Python 3.14.6 documentation"))

---

# 35. Hashability of `self`

Normal user-defined objects are generally hashable by identity unless custom equality rules remove or change hashing.

This can break:

```python
class Data:
    def __eq__(self, other):
        return self.value == other.value

    @lru_cache
    def calculate(self):
        ...
```

Defining `__eq__` without a compatible `__hash__` commonly makes instances unhashable.

Then:

```python
instance.calculate()
```

can raise:

```text
TypeError: unhashable type: 'Data'
```

Cached method arguments, including `self`, must remain hashable.

---

# 36. Mutable object state can make method caches stale

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    @lru_cache
    def calculate(self, value):
        return value * self.factor
```

Usage:

```python
multiplier = Multiplier(2)

print(multiplier.calculate(10))
```

Result:

```text
20
```

Now:

```python
multiplier.factor = 5

print(multiplier.calculate(10))
```

The result may still be:

```text
20
```

because the cache key is still conceptually:

```text
(multiplier_object, 10)
```

The internal `factor` attribute is not automatically part of the key.

Fixes include:

```text
make relevant state immutable

clear the cache when state changes

include state/version in explicit arguments

avoid caching the method

use a differently designed per-instance cache
```

---

# 37. `cached_property` versus `lru_cache`

## `cached_property`

```python
from functools import cached_property


class Dataset:
    @cached_property
    def statistics(self):
        return expensive_statistics()
```

Characteristics:

```text
no method arguments beyond self

result stored in instance.__dict__

one cached value per instance

can clear by deleting the attribute
```

## `lru_cache` method

```python
class Dataset:
    @lru_cache(maxsize=32)
    def statistics_for_column(
        self,
        column_name,
    ):
        ...
```

Characteristics:

```text
supports hashable method arguments

shared class-level wrapper/cache

self included in cache key

bounded eviction possible
```

The official FAQ compares these two approaches and notes their different object-lifetime behavior. ([Python documentation](https://docs.python.org/3/faq/programming.html "Programming FAQ — Python 3.14.6 documentation"))

---

# 38. Decorator order with methods

For static methods:

```python
class Converter:
    @staticmethod
    @lru_cache(maxsize=128)
    def convert(value):
        return expensive_conversion(value)
```

Conceptual expansion:

```python
convert = staticmethod(
    lru_cache(maxsize=128)(
        convert
    )
)
```

This lets `lru_cache` receive the ordinary function before `staticmethod` creates its descriptor.

For class methods:

```python
class Factory:
    @classmethod
    @lru_cache(maxsize=128)
    def create(cls, value):
        ...
```

Here `cls` becomes part of the cache key.

---

# 39. Thread safety

The official wrapper is thread-safe in the sense that its internal cache data structure remains coherent under concurrent updates. However, two threads may both miss the same key before either has stored its result, so the original function may execute more than once. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

Timeline:

```text
Thread A:
    lookup key X -> miss

Thread B:
    lookup key X -> miss

Thread A:
    compute function(X)

Thread B:
    compute function(X)

Thread A:
    store result

Thread B:
    sees/stores existing situation
```

Therefore thread safety does not mean:

```text
the original function is guaranteed to execute
only once for each key
```

It means the cache itself should not become structurally corrupted.

If duplicate computation is dangerous, use additional synchronization.

---

# 40. Different processes have different caches

`lru_cache` is an in-memory cache owned by the current Python process.

If four worker processes are running:

```text
Process 1 -> cache A
Process 2 -> cache B
Process 3 -> cache C
Process 4 -> cache D
```

A hit in one process does not automatically populate another process’s cache.

The cache is also lost when the process exits.

For shared or persistent caching, a separate cross-process cache architecture is needed.

---

# 41. Do not directly cache async functions

Bad:

```python
from functools import lru_cache


@lru_cache
async def fetch_data(key):
    ...
```

Calling an async function returns a coroutine object.

The cache would store and return that coroutine object, but coroutine objects are generally single-use awaitables.

A second await can fail with an error such as:

```text
cannot reuse already awaited coroutine
```

The official documentation says caching does not make sense for async functions or generators because each call should create a distinct mutable execution object. ([Python documentation](https://docs.python.org/3/library/functools.html "functools — Higher-order functions and operations on callable objects — Python 3.14.6 documentation"))

Cache completed values through an async-aware caching design instead of caching raw coroutine objects.

---

# 42. Do not cache generator functions

Bad:

```python
@lru_cache
def numbers():
    yield 1
    yield 2
    yield 3
```

First:

```python
generator = numbers()
print(list(generator))
```

Output:

```text
[1, 2, 3]
```

Second:

```python
print(list(numbers()))
```

Output may be:

```text
[]
```

because the cached result is the same already-exhausted generator object.

The cache stored:

```text
key -> generator object
```

not:

```text
key -> regenerated sequence values
```

If appropriate, cache an immutable materialized result:

```python
@lru_cache
def numbers():
    return (1, 2, 3)
```

---

# 43. Caching large NumPy arrays or tensors

Arguments to `lru_cache` must be hashable.

Normal mutable NumPy arrays and many tensors are unsuitable as keys.

Bad:

```python
@lru_cache
def process(array):
    ...
```

Even when a result is cached through some hashable identifier, storing large arrays or tensors as return values can retain substantial memory.

```text
cache entry
    |
    v
large tensor / array
    |
    v
possibly device memory or large CPU buffer
```

For AI/ML, cache small identifiers, metadata, tokenization configurations or immutable preprocessing plans more readily than huge model outputs.

---

# 44. AI/ML uses

Reasonable uses:

```text
tokenizer/configuration loading by model ID

parsing an immutable schema

converting stable labels to IDs

loading small static metadata

computing deterministic combinatorial values

compiling stable regular expressions or templates

deterministic feature-name generation

small repeated preprocessing configuration
```

Example:

```python
from functools import lru_cache


@lru_cache(maxsize=32)
def load_label_mapping(version):
    return read_immutable_mapping(version)
```

Less safe:

```text
caching live predictions indefinitely

caching mutable training batches

caching GPU tensors without memory controls

caching values that depend on current model weights

caching random augmentation

caching mutable user data without invalidation
```

---

# 45. Model-version gotcha

Suppose:

```python
@lru_cache
def predict(text):
    return model.predict(text)
```

Later, the model’s weights change.

The same text still maps to the old cached prediction because the cache key only contains:

```text
text
```

It does not include:

```text
model version
weights version
configuration version
```

Safer:

```python
@lru_cache(maxsize=10_000)
def predict(
    model_version,
    text,
):
    model = get_model(model_version)
    return model.predict(text)
```

Now changing `model_version` creates new keys.

Even then, consider memory, privacy and data freshness.

---

# 46. Training-mode gotcha

Caching a function whose output depends on hidden model state is incorrect:

```python
@lru_cache
def forward_by_sample_id(sample_id):
    return model(dataset[sample_id])
```

Its result may depend on:

- current weights;
    
- training or evaluation mode;
    
- random dropout;
    
- device;
    
- dtype;
    
- batch-normalization state;
    
- preprocessing version.
    

Those dependencies are not represented in the cache key.

Memoization requires that all relevant inputs be represented or remain fixed.

---

# 47. Privacy gotcha

Caching user-specific or sensitive results in a long-lived process can retain data in memory longer than expected.

Also be careful with keys:

```python
@lru_cache
def process_user_text(user_text):
    ...
```

The original text remains referenced as part of the cache key until eviction or clearing.

For private inputs, cache design must consider:

- retention;
    
- memory inspection;
    
- multi-user isolation;
    
- invalidation;
    
- process lifetime;
    
- logging and debugging tools.
    

---

# 48. Internal implementation model

Conceptually, a bounded LRU cache needs two structures:

```text
Dictionary:
    fast key -> cached entry lookup

Recency ordering:
    track newest and oldest entries
```

The Python fallback implementation uses:

- a dictionary;
    
- hit/miss counters;
    
- a lock;
    
- a circular doubly linked list for recency ordering.
    

Each linked-list entry stores fields corresponding to:

```text
previous
next
key
result
```

On a cache hit, the entry is moved to the most-recent position. When full, the oldest entry is reused or evicted. ([GitHub](https://github.com/python/cpython/tree/3.14/Lib/functools.py "cpython/Lib/functools.py at 3.14 · python/cpython · GitHub"))

Conceptual structure:

```text
cache dictionary
+----------------------------------+
| key A -> link A                  |
| key B -> link B                  |
| key C -> link C                  |
+----------------------------------+

circular recency list:

root
  |
  v
[oldest] <-> [...] <-> [newest]
   ^                       |
   |_______________________|
```

The active CPython runtime typically uses its accelerated `_functools` implementation, while the Python source provides the algorithmic fallback/reference structure. ([GitHub](https://github.com/python/cpython/tree/3.14/Lib/functools.py "cpython/Lib/functools.py at 3.14 · python/cpython · GitHub"))

---

# 49. Simplified caching wrapper

A simple unbounded memoizer could look like:

```python
from functools import wraps


def memoize(function):
    cache = {}

    @wraps(function)
    def wrapper(*args, **kwargs):
        key = (
            args,
            tuple(kwargs.items()),
        )

        if key in cache:
            return cache[key]

        result = function(*args, **kwargs)
        cache[key] = result

        return result

    return wrapper
```

This demonstrates:

```text
closure:
    wrapper captures cache and function

dictionary:
    arguments become key
    return value becomes value

decorator:
    original name is rebound to wrapper
```

But this homemade version lacks:

- bounded eviction;
    
- robust key creation;
    
- thread safety;
    
- statistics;
    
- `typed`;
    
- optimized internals;
    
- proper edge-case handling.
    

Use the standard library implementation.

---

# 50. Expected complexity

Conceptually, dictionary lookup is expected constant time:

```text
cache hit:
    expected O(1)
```

LRU recency updates through linked-list pointer changes are also constant-time operations:

```text
move entry to newest:
    O(1)

remove oldest:
    O(1)
```

A miss also includes the cost of the original function:

```text
miss cost:
    key construction
    + dictionary lookup
    + original computation
    + cache insertion
```

Caching is worthwhile only when saved computation is more expensive than key creation, lookup and memory management.

---

# 51. When caching can make performance worse

Example:

```python
@lru_cache
def add_one(value):
    return value + 1
```

If nearly every `value` is unique:

```text
call 1 -> miss
call 2 -> miss
call 3 -> miss
...
```

You pay for:

- hashing;
    
- key construction;
    
- dictionary lookup;
    
- recency updates;
    
- extra memory;
    

without receiving many hits.

Always inspect:

```python
function.cache_info()
```

A cache with almost no hits is often not helping.

---

# 52. Choosing `maxsize`

Small cache:

```python
@lru_cache(maxsize=16)
```

Advantages:

```text
low memory use
old data removed quickly
```

Disadvantages:

```text
useful entries may be evicted too often
```

Large cache:

```python
@lru_cache(maxsize=100_000)
```

Advantages:

```text
more possible cache hits
```

Disadvantages:

```text
high memory retention
more arguments/results held alive
possibly stale values kept longer
```

Choose based on measurements:

```python
info = function.cache_info()

print(info.hits)
print(info.misses)
print(info.currsize)
```

Do not choose a huge number merely because more caching sounds better.

---

# 53. Common mistakes

## Mistake 1: unhashable arguments

```python
cached_function([1, 2, 3])
```

Lists cannot be cache keys.

## Mistake 2: caching mutable returned objects

Every hit may return the same mutated object.

## Mistake 3: caching side effects

The side effect only happens on misses.

## Mistake 4: caching changing external data

Database, files or network results can become stale.

## Mistake 5: using `maxsize=None` without bounded inputs

Memory can grow indefinitely.

## Mistake 6: inconsistent calling styles

These may create separate entries:

```python
f(1, 2)
f(a=1, b=2)
f(b=2, a=1)
```

## Mistake 7: forgetting `self` is cached

Method caching can keep instances alive.

## Mistake 8: mutating object state used indirectly

The key may not change even though the correct result should.

## Mistake 9: caching async functions

You cache coroutine objects, not completed results.

## Mistake 10: caching generators

You may return the same exhausted generator.

## Mistake 11: believing thread-safe means compute-once

Concurrent misses may execute the function more than once.

## Mistake 12: expecting persistence

The cache disappears when the process ends.

## Mistake 13: expecting cross-process sharing

Each process has its own in-memory cache.

## Mistake 14: caching before profiling

The function may be cheap or calls may rarely repeat.

---

# 54. When `lru_cache` is appropriate

Use it when:

```text
the function is expensive enough to matter

identical calls happen repeatedly

arguments are hashable

results remain valid for the cache lifetime

returned values are safe to reuse

side effects are absent or irrelevant

memory use is controlled
```

Good shape:

```python
@lru_cache(maxsize=256)
def compute(
    immutable_input,
    configuration_version,
):
    return expensive_deterministic_result
```

---

# 55. When not to use it

Avoid it when:

```text
results must be fresh every time

the function produces side effects

arguments are huge or unhashable

results are large mutable objects

calls almost never repeat

hidden global state affects output

the function uses random behavior

the function is async or a generator

cache invalidation rules are complicated

results are security-sensitive
```

---

# 56. C++ comparison

Python:

```python
@lru_cache(maxsize=128)
def calculate(value):
    return expensive_calculation(value)
```

A simplified C++ equivalent might use:

```cpp
std::unordered_map<Key, Result> cache;
```

with a list to track LRU order:

```cpp
std::list<Key> recency;
```

Conceptual design:

```text
unordered_map:
    key -> result and list iterator

doubly linked list:
    least recent -> most recent
```

Python’s decorator handles:

- wrapping;
    
- argument-key generation;
    
- lookup;
    
- LRU ordering;
    
- eviction;
    
- statistics;
    
- locking;
    
- metadata preservation.
    

In C++, you would usually build or use a cache type explicitly.

---

# 57. Practical template

```python
from functools import lru_cache


@lru_cache(
    maxsize=256,
    typed=False,
)
def calculate(
    item_id: str,
    version: int,
) -> tuple[int, ...]:
    """
    Return a deterministic immutable result.

    The version argument ensures that changing
    source data can create a new cache key.
    """
    return expensive_calculation(
        item_id,
        version,
    )
```

Inspect:

```python
print(calculate.cache_info())
print(calculate.cache_parameters())
```

Invalidate:

```python
calculate.cache_clear()
```

Bypass:

```python
fresh_result = calculate.__wrapped__(
    item_id,
    version,
)
```

---

# Final internal model

```text
@lru_cache(maxsize=3)
def function(a, b):
    ...
```

Decoration:

```text
1. Original function object is created

2. lru_cache(maxsize=3) creates a decorator

3. Decorator receives original function

4. Caching wrapper is created

5. Wrapper stores:
       original function reference
       cache dictionary
       recency structure
       hit/miss counters
       cache settings

6. Public name is rebound to wrapper
```

Call:

```text
function(a, b)
    |
    v
create cache key from arguments
    |
    v
look up key
    |
    +-- HIT
    |     |
    |     +-- mark entry recently used
    |     +-- increment hits
    |     +-- return stored result
    |
    +-- MISS
          |
          +-- increment misses
          +-- call original function
          +-- function raises?
          |       |
          |       +-- propagate; do not cache result
          |
          +-- function returns
          +-- store key and result
          +-- cache full?
                  |
                  +-- evict least recently used
          |
          +-- return result
```

The central truth is:

> `lru_cache` trades memory for speed. It uses function arguments as a lookup key, returns previously stored result objects on cache hits, and evicts the least recently used entries when a bounded cache becomes full.