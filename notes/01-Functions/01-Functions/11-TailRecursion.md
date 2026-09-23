# Tail Recursion in Python

**Tail recursion** is recursion where the recursive call is the final operation performed by the current function call.

```python
def countdown(number):
    if number == 0:
        return "Done"

    return countdown(number - 1)
```

The recursive call:

```python
countdown(number - 1)
```

is in **tail position** because the current function immediately returns whatever that call returns.

There is no pending calculation afterward.

---

# 1. Tail call versus tail recursion

A **tail call** is any function call performed as the final action:

```python
def first(value):
    return second(value)
```

`second(value)` is a tail call, but it is not recursive because `first()` calls a different function.

A **tail-recursive call** is a tail call to the same logical function:

```python
def countdown(number):
    if number == 0:
        return

    return countdown(number - 1)
```

Therefore:

```text
Tail call:
    final action is calling another function

Tail recursion:
    final action is calling the same function
```

---

# 2. “Last line” does not automatically mean tail recursion

Consider factorial:

```python
def factorial(number):
    if number <= 1:
        return 1

    return number * factorial(number - 1)
```

The recursive call appears on the last line, but it is **not** tail recursive.

Why?

After:

```python
factorial(number - 1)
```

returns, Python must still perform:

```python
number * returned_result
```

There is pending work.

```text
factorial(4)
    waits to multiply by 4

factorial(3)
    waits to multiply by 3

factorial(2)
    waits to multiply by 2

factorial(1)
    returns 1
```

The earlier calls cannot finish until the deeper calls return.

---

# 3. Tail-recursive factorial

To make factorial tail recursive, move the pending multiplication into an accumulator:

```python
def factorial_tail(number, accumulator=1):
    if number <= 1:
        return accumulator

    return factorial_tail(
        number - 1,
        accumulator * number,
    )
```

Call:

```python
print(factorial_tail(4))
```

Output:

```text
24
```

Trace:

```text
factorial_tail(4, 1)
    |
    v
factorial_tail(3, 4)
    |
    v
factorial_tail(2, 12)
    |
    v
factorial_tail(1, 24)
    |
    v
return 24
```

There is no multiplication waiting during the return phase.

The accumulated answer is passed forward.

---

# 4. Normal recursion versus tail recursion

## Normal recursive factorial

```python
def factorial(number):
    if number <= 1:
        return 1

    return number * factorial(number - 1)
```

Descent:

```text
factorial(4)
    waiting: 4 * ?

factorial(3)
    waiting: 3 * ?

factorial(2)
    waiting: 2 * ?

factorial(1)
    returns 1
```

Unwinding:

```text
factorial(2):
    2 * 1 = 2

factorial(3):
    3 * 2 = 6

factorial(4):
    4 * 6 = 24
```

## Tail-recursive factorial

```python
def factorial_tail(number, accumulator=1):
    if number <= 1:
        return accumulator

    return factorial_tail(
        number - 1,
        accumulator * number,
    )
```

Descent:

```text
factorial_tail(4, 1)
factorial_tail(3, 4)
factorial_tail(2, 12)
factorial_tail(1, 24)
```

Return:

```text
24 travels directly back through all calls
```

Algorithmically, the tail-recursive version has no pending arithmetic during unwinding.

But in Python, the stack frames still remain.

---

# 5. Tail position

A call is in tail position when its returned value becomes the current function’s result directly, with no additional work.

## Tail position

```python
def function(value):
    return function(value - 1)
```

Parentheses do not change it:

```python
def function(value):
    return (function(value - 1))
```

Both branches can be tail recursive:

```python
def process(value):
    if value > 0:
        return process(value - 1)

    return process(value + 1)
```

Conditional expression:

```python
def process(value):
    return (
        process(value - 1)
        if value > 0
        else final_result
    )
```

The recursive branch is returned directly.

---

# 6. Calls that are not in tail position

## Pending arithmetic

```python
def function(value):
    return 1 + function(value - 1)
```

After the recursive call returns, Python must add `1`.

---

## Pending conversion

```python
def function(value):
    return str(function(value - 1))
```

Python must call `str()` after the recursion returns.

---

## Pending collection creation

```python
def function(value):
    return [function(value - 1)]
```

Python must construct the list after the recursive result returns.

---

## Pending tuple creation

```python
def function(value):
    return function(value - 1), value
```

Python must build a tuple.

---

## Nested inside another call

```python
def function(value):
    return print(function(value - 1))
```

The recursive result must be passed to `print()`.

The recursive call is not in tail position.

---

## Code after the recursive call

```python
def function(value):
    result = function(value - 1)
    print("Finished")
    return result
```

The `print()` operation remains after recursion.

---

## Recursive call without immediate return

```python
def function(value):
    function(value - 1)
    return None
```

Even though `return None` is simple, the recursive call is not the final returned expression.

---

# 7. `return outer(inner(...))`

Consider:

```python
def function(value):
    return outer(inner(value))
```

Evaluation order:

```text
1. Call inner(value)
2. Pass its result into outer(...)
3. Return outer's result
```

Therefore:

```text
inner(value):
    not a tail call

outer(...):
    tail call
```

Only the final callable whose result is directly returned is in tail position.

---

# 8. What tail-call optimization would do

A language implementing **tail-call optimization** could notice:

```python
return factorial_tail(
    number - 1,
    accumulator * number,
)
```

and reuse the current function frame.

Instead of:

```text
push frame factorial_tail(4, 1)
push frame factorial_tail(3, 4)
push frame factorial_tail(2, 12)
push frame factorial_tail(1, 24)
```

it could behave approximately like:

```text
current frame:
    number = 4
    accumulator = 1

reuse same frame:
    number = 3
    accumulator = 4

reuse same frame:
    number = 2
    accumulator = 12

reuse same frame:
    number = 1
    accumulator = 24
```

This transformation is called:

- tail-call optimization, or TCO;
    
- tail-call elimination, or TCE;
    
- tail-recursion optimization, when specifically recursive.
    

With TCO, tail recursion can execute in constant stack space.

---

# 9. Python does not perform tail-call optimization

Mainstream Python implementations, especially CPython, do not eliminate tail-recursive calls.

This:

```python
def countdown(number):
    if number == 0:
        return 0

    return countdown(number - 1)
```

still creates a new call frame for each recursive call.

```text
countdown(4) frame
    countdown(3) frame
        countdown(2) frame
            countdown(1) frame
                countdown(0) frame
```

Even though each call is in perfect tail position, Python keeps all the active frames.

Therefore, tail recursion in Python still has:

```text
Time:
    O(n)

Call-stack space:
    O(n)
```

It does not become:

```text
Call-stack space:
    O(1)
```

---

# 10. Demonstrating Python’s limitation

```python
def tail_countdown(number):
    if number == 0:
        return 0

    return tail_countdown(number - 1)
```

Check the recursion limit:

```python
import sys

print(sys.getrecursionlimit())
```

A common CPython default is around:

```text
1000
```

Calling with a sufficiently large number:

```python
tail_countdown(10_000)
```

raises:

```text
RecursionError:
maximum recursion depth exceeded
```

This happens despite the recursion being tail recursive.

---

# 11. Stack-frame trace

```python
def tail_countdown(number):
    if number == 0:
        return "Done"

    return tail_countdown(number - 1)
```

For:

```python
tail_countdown(3)
```

the stack grows:

```text
Top
+--------------------------+
| tail_countdown(0)        |
| number = 0               |
+--------------------------+
| tail_countdown(1)        |
| number = 1               |
+--------------------------+
| tail_countdown(2)        |
| number = 2               |
+--------------------------+
| tail_countdown(3)        |
| number = 3               |
+--------------------------+
| caller                   |
+--------------------------+
Bottom
```

When the base case returns `"Done"`:

```text
tail_countdown(0) returns "Done"
tail_countdown(1) returns "Done"
tail_countdown(2) returns "Done"
tail_countdown(3) returns "Done"
```

There is no meaningful computation during unwinding, but every frame still has to return.

---

# 12. Why Python keeps tail-call frames

A major design reason is preserving clear debugging and traceback behavior.

Suppose:

```python
def recurse(number):
    if number == 0:
        raise RuntimeError("failure")

    return recurse(number - 1)
```

Without tail-call elimination, the traceback can show the recursive history:

```text
recurse(5)
recurse(4)
recurse(3)
recurse(2)
recurse(1)
recurse(0)
RuntimeError
```

If the interpreter reused one frame, much of that call history would disappear.

Keeping frames preserves:

- tracebacks;
    
- debuggers;
    
- profiling information;
    
- tracing hooks;
    
- stack introspection;
    
- predictable function-call semantics.
    

Python chooses transparent call-stack behavior instead of guaranteed tail-call optimization.

---

# 13. Increasing the recursion limit is not TCO

You can write:

```python
import sys

sys.setrecursionlimit(10_000)
```

This allows more nested Python calls, but it does not reuse frames.

```text
Before:
    maximum roughly 1,000 active recursive calls

After:
    maximum configured higher

Still:
    one frame per recursive call
```

Risks:

- greater memory use;
    
- exhaustion of the native stack;
    
- interpreter crash if set excessively high;
    
- slower failure for accidentally infinite recursion.
    

Changing the limit does not make recursion stack-safe.

---

# 14. Tail recursion is usually equivalent to a loop

Tail-recursive factorial:

```python
def factorial_tail(number, accumulator=1):
    if number <= 1:
        return accumulator

    return factorial_tail(
        number - 1,
        accumulator * number,
    )
```

Iterative equivalent:

```python
def factorial_iterative(number):
    accumulator = 1

    while number > 1:
        accumulator *= number
        number -= 1

    return accumulator
```

Variable correspondence:

```text
Tail-recursive parameters:
    number
    accumulator

Loop variables:
    number
    accumulator
```

Each tail-recursive call updates the state:

```text
(number, accumulator)
    |
    v
(number - 1, accumulator * number)
```

The loop performs the same state transition:

```python
accumulator *= number
number -= 1
```

---

# 15. Converting tail recursion into iteration

General tail-recursive form:

```python
def recursive(state):
    if finished(state):
        return result(state)

    new_state = transform(state)

    return recursive(new_state)
```

Equivalent loop:

```python
def iterative(state):
    while not finished(state):
        state = transform(state)

    return result(state)
```

For multiple state values:

```python
def recursive(a, b):
    if finished(a, b):
        return result(a, b)

    new_a, new_b = transform(a, b)

    return recursive(new_a, new_b)
```

Equivalent:

```python
def iterative(a, b):
    while not finished(a, b):
        a, b = transform(a, b)

    return result(a, b)
```

This is why Python programmers usually convert tail recursion into a `while` loop.

---

# 16. Tail-recursive Fibonacci

Naive recursive Fibonacci:

```python
def fibonacci(number):
    if number < 2:
        return number

    return (
        fibonacci(number - 1)
        + fibonacci(number - 2)
    )
```

This is not tail recursive because addition remains after both calls.

A tail-recursive version can carry two consecutive Fibonacci values:

```python
def fibonacci_tail(
    number,
    current=0,
    following=1,
):
    if number == 0:
        return current

    return fibonacci_tail(
        number - 1,
        following,
        current + following,
    )
```

Trace:

```text
fibonacci_tail(5, 0, 1)
fibonacci_tail(4, 1, 1)
fibonacci_tail(3, 1, 2)
fibonacci_tail(2, 2, 3)
fibonacci_tail(1, 3, 5)
fibonacci_tail(0, 5, 8)

return 5
```

This reduces time from exponential to linear:

```text
Time:
    O(n)
```

But Python still uses linear stack depth:

```text
Stack:
    O(n)
```

Iterative version:

```python
def fibonacci_iterative(number):
    current = 0
    following = 1

    for _ in range(number):
        current, following = (
            following,
            current + following,
        )

    return current
```

This has:

```text
Time:
    O(n)

Extra stack:
    O(1)
```

---

# 17. Tail recursion does not automatically improve complexity

Consider:

```python
def process(values, accumulator=()):
    if not values:
        return accumulator

    return process(
        values[1:],
        accumulator + (values[0],),
    )
```

This is tail recursive, but it can still be inefficient.

Problems:

```python
values[1:]
```

creates a new sequence repeatedly.

And:

```python
accumulator + (values[0],)
```

creates a new tuple repeatedly.

The total copying can approach quadratic work.

Tail recursion only describes the **position of the recursive call**.

It does not guarantee:

- better time complexity;
    
- no allocation;
    
- no repeated work;
    
- efficient data structures;
    
- constant stack in Python.
    

---

# 18. Tail recursion versus head recursion

A rough distinction:

## Tail recursion

The recursive call happens last:

```python
def tail(number):
    if number == 0:
        return

    print(number)
    return tail(number - 1)
```

Output:

```text
3
2
1
```

The work occurs before recursion.

## Head-style recursion

The recursive call happens before the main work:

```python
def head(number):
    if number == 0:
        return

    head(number - 1)
    print(number)
```

Output:

```text
1
2
3
```

This is not tail recursive because `print(number)` remains after the recursive call.

---

# 19. Multiple recursive calls cannot both share one ordinary tail frame

Consider:

```python
def traverse(node):
    if node is None:
        return

    traverse(node.left)
    traverse(node.right)
```

The first recursive call:

```python
traverse(node.left)
```

is not in tail position because afterward Python must call:

```python
traverse(node.right)
```

The second call is closer to tail position because it is the final operation, but the algorithm as a whole still needs to remember the current node while processing the left subtree.

Tree algorithms often require branching state, so simple tail-call elimination would not remove the complete need for auxiliary storage.

An explicit stack is usually the iterative alternative.

---

# 20. Tail recursion and mutual recursion

```python
def is_even(number):
    if number == 0:
        return True

    return is_odd(number - 1)


def is_odd(number):
    if number == 0:
        return False

    return is_even(number - 1)
```

These calls are in tail position.

```text
is_even(4)
    |
    v
is_odd(3)
    |
    v
is_even(2)
    |
    v
is_odd(1)
    |
    v
is_even(0)
```

This is **mutual tail recursion**.

A language with general tail-call elimination could reuse frames even when the final call targets another function.

Python does not.

For a large number:

```python
is_even(100_000)
```

Python eventually raises `RecursionError`.

Iterative version:

```python
def is_even(number):
    return number % 2 == 0
```

For more complex state machines, use a loop and explicit state variable.

---

# 21. `try` and `finally` prevent true tail position

```python
def process(number):
    try:
        if number == 0:
            return 0

        return process(number - 1)
    finally:
        print("cleanup", number)
```

Although the recursive call appears in a returned expression, every frame must still execute its `finally` block.

Output:

```text
cleanup 0
cleanup 1
cleanup 2
...
```

There is pending cleanup after the deeper call returns.

Therefore, this cannot be safely eliminated as a simple tail call.

---

# 22. Context managers also require cleanup

```python
def process(number):
    with resource():
        if number == 0:
            return 0

        return process(number - 1)
```

Every active `with` block must eventually call its context manager’s exit logic.

Conceptually:

```text
enter resource for call 3
enter resource for call 2
enter resource for call 1
enter resource for call 0

exit resource for call 0
exit resource for call 1
exit resource for call 2
exit resource for call 3
```

The recursive call is not semantically free of pending work.

---

# 23. Exception handlers can require frames

```python
def process(number):
    try:
        if number == 0:
            raise ValueError

        return process(number - 1)
    except ValueError:
        return number
```

Every recursive level has an active exception handler.

When the deepest call raises, the nearest frame may handle it.

Eliminating those frames would change exception behavior.

Tail position must be understood semantically, not merely as “a call after `return`.”

---

# 24. Decorators add more frames

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling", args)
        return function(*args, **kwargs)

    return wrapper
```

Decorate:

```python
@trace
def countdown(number):
    if number == 0:
        return

    return countdown(number - 1)
```

Each recursive step can involve:

```text
wrapper frame
    |
    v
original countdown frame
    |
    v
wrapper frame
    |
    v
original countdown frame
```

Because recursive lookup uses the decorated name `countdown`, the wrapper participates in each recursion level.

This can reach recursion limits sooner and adds overhead.

`functools.wraps` preserves metadata; it does not remove wrapper frames.

---

# 25. Memoization does not remove recursive depth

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

Memoization prevents repeated computation.

It changes time complexity dramatically:

```text
Without memoization:
    exponential

With memoization:
    linear unique states
```

But the deepest chain is still:

```text
fibonacci(n)
fibonacci(n - 1)
fibonacci(n - 2)
...
fibonacci(1)
```

Depth remains:

```text
O(n)
```

For sufficiently large `n`, memoized recursion can still raise `RecursionError`.

Memoization solves repeated subproblems, not stack depth.

---

# 26. Tail recursion usually does not need memoization

Tail-recursive countdown:

```python
def countdown(number):
    if number == 0:
        return 0

    return countdown(number - 1)
```

Visits:

```text
n
n - 1
n - 2
...
0
```

Each state is encountered once.

Caching these results generally adds unnecessary:

- key creation;
    
- dictionary lookups;
    
- memory use;
    
- retained arguments and values.
    

Memoization is useful when different recursive branches revisit the same state.

Tail-recursive linear progression usually does not.

---

# 27. Trampolining: simulating stack-safe tail calls

A **trampoline** converts recursive continuation into data.

Instead of calling the next function directly, the function returns a description of the next call.

```python
from collections.abc import Callable
from dataclasses import dataclass
from typing import Any


@dataclass(frozen=True)
class Bounce:
    function: Callable[..., Any]
    args: tuple[Any, ...]
```

Trampoline loop:

```python
def trampoline(result):
    while isinstance(result, Bounce):
        result = result.function(
            *result.args
        )

    return result
```

Tail-style factorial step:

```python
def factorial_step(
    number,
    accumulator=1,
):
    if number <= 1:
        return accumulator

    return Bounce(
        factorial_step,
        (
            number - 1,
            accumulator * number,
        ),
    )
```

Run:

```python
result = trampoline(
    Bounce(
        factorial_step,
        (10_000, 1),
    )
)
```

This can process many steps without recursive Python calls.

---

# 28. How the trampoline works

Instead of:

```text
factorial(4, 1)
    calls factorial(3, 4)
        calls factorial(2, 12)
            calls factorial(1, 24)
```

it does:

```text
factorial_step(4, 1)
    returns Bounce(factorial_step, (3, 4))

trampoline loop executes it

factorial_step(3, 4)
    returns Bounce(factorial_step, (2, 12))

trampoline loop executes it

factorial_step(2, 12)
    returns Bounce(factorial_step, (1, 24))

trampoline loop executes it

factorial_step(1, 24)
    returns 24

trampoline stops
```

Stack:

```text
trampoline frame
factorial_step frame
```

Each step function returns before the next step is invoked.

This is not true recursive execution anymore. It is iteration controlled by returned call descriptions.

---

# 29. Trampoline limitations

Trampolines add complexity:

- special wrapper objects or tagged results;
    
- less natural type signatures;
    
- more allocations;
    
- harder debugging;
    
- altered tracebacks;
    
- awkward exception handling;
    
- every tail call must participate in the protocol;
    
- ordinary recursive calls still consume stack.
    

This is often worse than writing a normal loop.

Prefer:

```python
while condition:
    ...
```

unless implementing a language interpreter, continuation system, state machine or educational experiment.

---

# 30. Continuation-passing style

Tail calls are closely related to **continuation-passing style**, or CPS.

A continuation represents:

```text
What should happen with the result next?
```

Ordinary factorial:

```python
def factorial(number):
    if number <= 1:
        return 1

    return (
        number
        * factorial(number - 1)
    )
```

CPS-style concept:

```python
def factorial_cps(
    number,
    continuation,
):
    if number <= 1:
        return continuation(1)

    return factorial_cps(
        number - 1,
        lambda result: continuation(
            number * result
        ),
    )
```

However, this is still recursive in Python and creates:

- recursive calls;
    
- continuation functions;
    
- closure objects.
    

Without a trampoline or TCO, CPS does not make Python recursion stack-safe.

---

# 31. Async recursion is not automatically safe

```python
async def countdown(number):
    if number == 0:
        return 0

    return await countdown(
        number - 1
    )
```

The `await` does not give Python tail-call optimization.

The recursive coroutine chain still has nested execution state.

Async programming solves waiting and concurrency problems; it does not automatically convert recursive control flow into a constant-space loop.

Prefer an async loop:

```python
async def countdown(number):
    while number > 0:
        await perform_async_step(number)
        number -= 1

    return 0
```

---

# 32. `yield from` is not tail-call optimization

```python
def generate(number):
    if number == 0:
        return

    yield number
    yield from generate(
        number - 1
    )
```

`yield from` delegates to another iterator, but the recursive generator chain still exists.

For very deep recursive generator structures, recursion limits or deep delegation overhead can still matter.

Iterative generator:

```python
def generate(number):
    while number > 0:
        yield number
        number -= 1
```

---

# 33. Tail recursion in trees and graphs

Tail recursion is most naturally useful for linear state transitions:

```text
state 1 -> state 2 -> state 3 -> state 4
```

Trees involve branching:

```text
            node
           /    \
        left    right
```

A recursive traversal must remember what remains after one branch finishes.

Example:

```python
def inorder(node):
    if node is None:
        return

    inorder(node.left)
    print(node.value)
    inorder(node.right)
```

This cannot be converted into simple one-state tail recursion without explicitly storing pending work.

Iterative alternative:

```python
def inorder(root):
    stack = []
    current = root

    while current is not None or stack:
        while current is not None:
            stack.append(current)
            current = current.left

        current = stack.pop()
        print(current.value)
        current = current.right
```

The explicit stack replaces the recursive call stack.

---

# 34. Tail recursion in state machines

Mutual tail recursion can model states:

```python
def state_a(value):
    if finished(value):
        return value

    return state_b(transform_a(value))


def state_b(value):
    if finished(value):
        return value

    return state_a(transform_b(value))
```

In Python, a loop is safer:

```python
def run(initial_value):
    value = initial_value
    state = "A"

    while not finished(value):
        if state == "A":
            value = transform_a(value)
            state = "B"
        else:
            value = transform_b(value)
            state = "A"

    return value
```

Here the current function/state is represented explicitly rather than through recursive calls.

---

# 35. C and C++ comparison

Tail-call optimization in C and C++ is typically a compiler optimization, not an absolute guarantee for every tail call.

A compiler may transform:

```cpp
long long factorial_tail(
    int number,
    long long accumulator
) {
    if (number <= 1) {
        return accumulator;
    }

    return factorial_tail(
        number - 1,
        accumulator * number
    );
}
```

into loop-like machine code.

However, optimization may be prevented by:

- compiler settings;
    
- debugging mode;
    
- destructors or cleanup;
    
- exception handling;
    
- ABI requirements;
    
- stack-frame inspection;
    
- non-tail operations.
    

Python differs because ordinary CPython execution deliberately preserves the recursive call frames.

```text
Optimized C/C++:
    compiler may reuse stack frame

Python:
    recursive call remains an ordinary function call
```

---

# 36. Tail recursion and integer size

Tail-recursive factorial:

```python
factorial_tail(100_000)
```

has two distinct problems:

```text
1. Recursion depth
2. Enormous integer arithmetic
```

Even with hypothetical TCO, calculating a huge factorial still requires increasingly expensive big-integer multiplication and enormous memory for the result.

Tail-call optimization only addresses stack usage.

It does not make the underlying computation cheap.

---

# 37. Common misunderstandings

## “The recursive call is on the last line, so it is tail recursive.”

False:

```python
return number * recurse(number - 1)
```

Multiplication remains pending.

---

## “Using `return` makes recursion tail recursive.”

False:

```python
return str(recurse(number - 1))
```

The conversion remains pending.

---

## “Tail recursion is constant-space in every language.”

False.

It is constant-stack only when the language or implementation performs tail-call elimination.

---

## “Python optimizes tail recursion.”

Ordinary Python does not.

---

## “Increasing the recursion limit enables TCO.”

It only permits more frames.

---

## “Memoization removes stack depth.”

It removes repeated calculations, not necessarily the longest recursive chain.

---

## “Async recursion does not use stack.”

Async execution does not automatically provide tail-call elimination.

---

## “A trampoline is tail-call optimization.”

A trampoline is an explicit loop-based simulation. The recursive function returns data describing the next call.

---

## “Tail recursion is always faster.”

In Python it is commonly slower than a straightforward loop because it performs repeated function calls and frame management.

---

# 38. When tail recursion is still useful in Python

Tail recursion can still be useful for:

- understanding functional-programming concepts;
    
- translating algorithms from functional languages;
    
- proving that a recursive state transition has no pending work;
    
- designing trampolines;
    
- implementing interpreters;
    
- teaching accumulator patterns;
    
- recognizing an easy conversion to iteration.
    

But it should not normally be chosen as a stack-saving optimization in Python.

---

# 39. When to replace it with a loop

Replace tail recursion with iteration when:

- recursion depth grows with input size;
    
- input may exceed a few hundred or thousand steps;
    
- performance matters;
    
- the recursion is simply updating state variables;
    
- the function is running in production;
    
- raising the recursion limit would be required.
    

Tail recursion:

```python
def gcd_tail(a, b):
    if b == 0:
        return a

    return gcd_tail(
        b,
        a % b,
    )
```

Iterative version:

```python
def gcd_iterative(a, b):
    while b != 0:
        a, b = b, a % b

    return a
```

Both express Euclid’s algorithm.

The iterative version is more suitable for Python.

---

# 40. Decision guide

```text
Is the recursive call the direct returned result?
    |
    +-- no:
    |      not tail recursive
    |
    +-- yes:
           structurally tail recursive
           |
           v
Does Python eliminate the frame?
    |
    +-- no
           |
           v
Can depth grow large?
    |
    +-- yes:
    |      convert to loop or explicit stack
    |
    +-- no:
           recursion may be acceptable,
           but tail position gives no
           stack optimization in Python
```

# Final internal model

Tail recursion:

```python
def solve(state, accumulator):
    if finished(state):
        return accumulator

    new_state, new_accumulator = step(
        state,
        accumulator,
    )

    return solve(
        new_state,
        new_accumulator,
    )
```

What an optimizing language could do:

```text
reuse current frame
update state variables
jump to function beginning
```

What Python does:

```text
1. Evaluate new arguments

2. Load the recursive callable

3. Perform an ordinary function call

4. Create another active call frame

5. Suspend the current frame

6. Repeat until the base case

7. Return through every retained frame

8. Raise RecursionError if depth becomes excessive
```

The central truth is:

> Tail recursion means that a recursive call has no pending computation after it returns. In languages with tail-call elimination, that can allow constant stack space. Python does not perform this optimization, so tail-recursive code still creates one call frame per recursive step and should usually be rewritten as a loop for large linear problems.