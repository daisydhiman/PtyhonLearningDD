# Recursion in Python

**Recursion** occurs when a function solves a problem by calling itself, directly or indirectly, with a smaller or simpler version of the problem.

Basic structure:

```python
def recursive_function(problem):
    if base_condition(problem):
        return base_result

    smaller_problem = reduce_problem(problem)

    return recursive_function(smaller_problem)
```

Every correct recursive algorithm needs:

```text
1. A base case
   Stops the recursion.

2. A recursive case
   Calls the function again.

3. Progress toward the base case
   Each call must make the problem smaller or simpler.
```

Without all three, recursion either fails immediately or continues until Python raises `RecursionError`.

---

# 1. Simplest recursion example

```python
def countdown(number):
    if number == 0:
        print("Done")
        return

    print(number)
    countdown(number - 1)
```

Call:

```python
countdown(3)
```

Output:

```text
3
2
1
Done
```

Execution:

```text
countdown(3)
    |
    +-- 3 is not 0
    +-- print 3
    +-- call countdown(2)
            |
            +-- 2 is not 0
            +-- print 2
            +-- call countdown(1)
                    |
                    +-- 1 is not 0
                    +-- print 1
                    +-- call countdown(0)
                            |
                            +-- base case
                            +-- print Done
                            +-- return
```

---

# 2. Direct recursion

A function directly calls itself:

```python
def factorial(number):
    if number == 0:
        return 1

    return number * factorial(number - 1)
```

The recursive call appears inside `factorial()`:

```python
factorial(number - 1)
```

This is **direct recursion**.

---

# 3. Indirect recursion

A function may call another function that eventually calls the original function.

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

Call:

```python
print(is_even(4))
```

Flow:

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
    |
    v
True
```

This is also called **mutual recursion**.

---

# 4. Base case

The base case returns an answer without making another recursive call.

Factorial:

```python
def factorial(number):
    if number == 0:
        return 1

    return number * factorial(number - 1)
```

Base case:

```python
if number == 0:
    return 1
```

Why return `1`?

Mathematically:

```text
0! = 1
```

It also acts as the identity value for multiplication:

```text
1 × anything = anything
```

Without the base case:

```python
def factorial(number):
    return number * factorial(number - 1)
```

The calls become:

```text
factorial(3)
factorial(2)
factorial(1)
factorial(0)
factorial(-1)
factorial(-2)
...
```

Eventually:

```text
RecursionError:
maximum recursion depth exceeded
```

---

# 5. Recursive case

The recursive case expresses the problem in terms of a smaller version of itself.

For factorial:

```text
n! = n × (n - 1)!
```

Python:

```python
return number * factorial(number - 1)
```

For:

```text
4!
```

the function uses:

```text
4! = 4 × 3!
3! = 3 × 2!
2! = 2 × 1!
1! = 1 × 0!
0! = 1
```

---

# 6. Full factorial trace

```python
def factorial(number):
    if number == 0:
        return 1

    return number * factorial(number - 1)
```

Call:

```python
factorial(4)
```

## Descent phase

```text
factorial(4)
    return 4 * factorial(3)

factorial(3)
    return 3 * factorial(2)

factorial(2)
    return 2 * factorial(1)

factorial(1)
    return 1 * factorial(0)

factorial(0)
    return 1
```

At this point, the base case has been reached.

## Unwinding phase

```text
factorial(0) returns 1

factorial(1)
    returns 1 * 1
    returns 1

factorial(2)
    returns 2 * 1
    returns 2

factorial(3)
    returns 3 * 2
    returns 6

factorial(4)
    returns 4 * 6
    returns 24
```

Final result:

```text
24
```

Recursion usually has two phases:

```text
1. Descending into recursive calls
2. Unwinding while returning results
```

---

# 7. Call stack model

Every active function call has its own execution frame.

For:

```python
factorial(4)
```

the stack grows approximately like this:

```text
Top of stack
+----------------------+
| factorial(0)         |
| number = 0           |
+----------------------+
| factorial(1)         |
| number = 1           |
+----------------------+
| factorial(2)         |
| number = 2           |
+----------------------+
| factorial(3)         |
| number = 3           |
+----------------------+
| factorial(4)         |
| number = 4           |
+----------------------+
| module frame         |
+----------------------+
Bottom of stack
```

When `factorial(0)` returns, its frame becomes inactive and execution resumes in `factorial(1)`.

```text
factorial(0) returns
        |
        v
factorial(1) resumes
        |
        v
factorial(1) returns
        |
        v
factorial(2) resumes
```

Each recursive call is a separate call with its own:

- local variables;
    
- instruction position;
    
- temporary values;
    
- return destination;
    
- exception state.
    

---

# 8. Each call has separate local variables

```python
def show(number):
    local_value = number * 10

    print(
        "enter",
        number,
        local_value,
    )

    if number > 0:
        show(number - 1)

    print(
        "leave",
        number,
        local_value,
    )
```

Call:

```python
show(2)
```

Output:

```text
enter 2 20
enter 1 10
enter 0 0
leave 0 0
leave 1 10
leave 2 20
```

Every call has a separate `number` and `local_value`.

```text
show(2) frame:
    number = 2
    local_value = 20

show(1) frame:
    number = 1
    local_value = 10

show(0) frame:
    number = 0
    local_value = 0
```

The local variables are not overwritten by deeper calls because each call has its own frame.

---

# 9. Code before and after the recursive call

```python
def demonstrate(number):
    if number == 0:
        print("base")
        return

    print("before", number)

    demonstrate(number - 1)

    print("after", number)
```

Call:

```python
demonstrate(3)
```

Output:

```text
before 3
before 2
before 1
base
after 1
after 2
after 3
```

Mental model:

```text
Code before recursive call:
    executes while descending

Code after recursive call:
    executes while unwinding
```

This property is extremely important for:

- tree traversal;
    
- backtracking;
    
- reversing output;
    
- directory traversal;
    
- expression evaluation.
    

---

# 10. Printing in forward and reverse order

## Forward order

```python
def print_down(number):
    if number == 0:
        return

    print(number)
    print_down(number - 1)
```

Output for `3`:

```text
3
2
1
```

## Reverse order

```python
def print_up(number):
    if number == 0:
        return

    print_up(number - 1)
    print(number)
```

Output for `3`:

```text
1
2
3
```

The only difference is the position of `print()` relative to the recursive call.

---

# 11. Recursion must make progress

This is broken:

```python
def countdown(number):
    if number == 0:
        return

    countdown(number)
```

The argument never changes.

```text
countdown(5)
    calls countdown(5)
        calls countdown(5)
            calls countdown(5)
                ...
```

Another broken version:

```python
def countdown(number):
    if number == 0:
        return

    countdown(number + 1)
```

For positive input, it moves away from the base case.

Correct:

```python
countdown(number - 1)
```

A recursive proof of termination usually requires a **measure** that decreases:

```text
number decreases
list becomes shorter
tree moves toward leaves
directory traversal reaches files
remaining choices decrease
unprocessed input shrinks
```

---

# 12. Input validation matters

This factorial function:

```python
def factorial(number):
    if number == 0:
        return 1

    return number * factorial(number - 1)
```

works for non-negative integers.

But:

```python
factorial(-1)
```

never reaches `0` by subtracting `1`.

Safer:

```python
def factorial(number):
    if not isinstance(number, int):
        raise TypeError(
            "number must be an integer"
        )

    if number < 0:
        raise ValueError(
            "factorial is undefined "
            "for negative integers"
        )

    if number <= 1:
        return 1

    return number * factorial(number - 1)
```

Using:

```python
if number <= 1:
```

handles both `0` and `1`.

---

# 13. Recursive sum of a sequence

```python
def recursive_sum(values):
    if not values:
        return 0

    return (
        values[0]
        + recursive_sum(values[1:])
    )
```

Trace:

```text
recursive_sum([1, 2, 3])

= 1 + recursive_sum([2, 3])
= 1 + 2 + recursive_sum([3])
= 1 + 2 + 3 + recursive_sum([])
= 1 + 2 + 3 + 0
= 6
```

However, this implementation is inefficient for lists.

Why?

```python
values[1:]
```

creates a new list each time.

For a list of length `n`, repeated slicing can cause approximately quadratic copying work.

Better recursive indexing:

```python
def recursive_sum(values, index=0):
    if index == len(values):
        return 0

    return (
        values[index]
        + recursive_sum(
            values,
            index + 1,
        )
    )
```

Still, normal Python should use:

```python
sum(values)
```

---

# 14. Recursive string reversal

```python
def reverse_text(text):
    if len(text) <= 1:
        return text

    return (
        reverse_text(text[1:])
        + text[0]
    )
```

Trace:

```text
reverse_text("abc")

= reverse_text("bc") + "a"
= reverse_text("c") + "b" + "a"
= "c" + "b" + "a"
= "cba"
```

This is educational but inefficient because:

- string slicing creates new strings;
    
- string concatenation creates new strings;
    
- recursion creates many frames.
    

Practical Python:

```python
text[::-1]
```

---

# 15. Fibonacci recursion

Mathematical recurrence:

```text
F(0) = 0
F(1) = 1

F(n) = F(n - 1) + F(n - 2)
```

Python:

```python
def fibonacci(number):
    if number < 2:
        return number

    return (
        fibonacci(number - 1)
        + fibonacci(number - 2)
    )
```

This is **multiple recursion** because each non-base call makes two recursive calls.

---

# 16. Fibonacci recursion tree

For:

```python
fibonacci(5)
```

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

The same inputs are recomputed repeatedly:

```text
fib(3)
fib(2)
fib(1)
fib(0)
```

This causes exponential time complexity.

Approximate time:

```text
O(2^n)
```

More precisely, growth is related to the golden ratio:

```text
O(φ^n)
```

---

# 17. Memoized recursion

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

Now every unique `number` is computed once.

Time becomes approximately:

```text
O(n)
```

Cache memory:

```text
O(n)
```

Call-stack depth:

```text
O(n)
```

Memoization changes repeated-subproblem cost, but it does not remove recursive stack depth.

---

# 18. Recursion limit

Python deliberately limits recursion depth.

```python
import sys

print(sys.getrecursionlimit())
```

Common value:

```text
1000
```

The exact value depends on the runtime and configuration.

Example:

```python
def recurse_forever():
    recurse_forever()


recurse_forever()
```

Eventually:

```text
RecursionError:
maximum recursion depth exceeded
```

This limit helps prevent uncontrolled Python recursion from exhausting the underlying C stack.

---

# 19. Changing the recursion limit

```python
import sys

sys.setrecursionlimit(2000)
```

This changes the Python recursion limit.

It does **not** create infinite safe stack space.

Danger:

```text
Set limit too high
    |
    v
native stack may be exhausted
    |
    v
interpreter process may crash
```

Do not increase the limit merely to force a deeply recursive algorithm to work.

For large linear recursion, convert the algorithm to iteration.

---

# 20. Python does not optimize tail recursion

A tail-recursive function makes its recursive call as the final operation.

```python
def factorial_tail(
    number,
    accumulator=1,
):
    if number <= 1:
        return accumulator

    return factorial_tail(
        number - 1,
        accumulator * number,
    )
```

The recursive call is the final action.

Some languages optimize this by reusing one stack frame. Python does not.

```text
factorial_tail(1000)
```

still creates many Python calls and can reach the recursion limit.

Why Python avoids tail-call optimization:

- preserving complete tracebacks;
    
- making debugging clearer;
    
- maintaining visible call-stack semantics;
    
- language design preference.
    

Tail recursion does not provide a stack-space advantage in Python.

---

# 21. Tail-recursive factorial trace

```python
factorial_tail(4, 1)
```

Calls:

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
24
```

Even though no multiplication remains during unwinding, the frames still exist until the base result returns.

Iterative version:

```python
def factorial(number):
    result = 1

    for value in range(
        2,
        number + 1,
    ):
        result *= value

    return result
```

This uses constant call-stack space.

---

# 22. Recursion versus iteration

Recursive factorial:

```python
def factorial(number):
    if number <= 1:
        return 1

    return (
        number
        * factorial(number - 1)
    )
```

Iterative factorial:

```python
def factorial(number):
    result = 1

    while number > 1:
        result *= number
        number -= 1

    return result
```

Comparison:

```text
Recursion:
    elegant mathematical structure
    creates one frame per call
    limited depth
    easier for trees and divide-and-conquer

Iteration:
    usually faster in Python
    constant stack space
    better for long linear sequences
    explicit state variables
```

Use recursion when the problem itself is naturally recursive, not merely because recursion is possible.

---

# 23. Naturally recursive data structures

Recursion is especially useful for data that contains smaller versions of itself.

Examples:

```text
Tree:
    node contains child trees

Directory:
    directory contains files and directories

Nested list:
    list may contain other lists

Expression:
    expression contains subexpressions

JSON:
    arrays and objects may contain arrays and objects
```

---

# 24. Recursive nested-list traversal

```python
def flatten(values):
    result = []

    for value in values:
        if isinstance(value, list):
            result.extend(
                flatten(value)
            )
        else:
            result.append(value)

    return result
```

Call:

```python
nested = [
    1,
    [2, 3],
    [4, [5, 6]],
]

print(flatten(nested))
```

Output:

```text
[1, 2, 3, 4, 5, 6]
```

Structure:

```text
[
    1,
    [
        2,
        3
    ],
    [
        4,
        [
            5,
            6
        ]
    ]
]
```

Each nested list is a smaller instance of the same problem.

---

# 25. Recursive tree structure

```python
class Node:
    def __init__(
        self,
        value,
        left=None,
        right=None,
    ):
        self.value = value
        self.left = left
        self.right = right
```

Example tree:

```text
        4
       / \
      2   6
     / \ / \
    1  3 5  7
```

Construction:

```python
root = Node(
    4,
    Node(
        2,
        Node(1),
        Node(3),
    ),
    Node(
        6,
        Node(5),
        Node(7),
    ),
)
```

---

# 26. Tree traversal orders

## Preorder

Process node before children:

```python
def preorder(node):
    if node is None:
        return

    print(node.value)
    preorder(node.left)
    preorder(node.right)
```

Order:

```text
node
left
right
```

For the example tree:

```text
4 2 1 3 6 5 7
```

## Inorder

```python
def inorder(node):
    if node is None:
        return

    inorder(node.left)
    print(node.value)
    inorder(node.right)
```

Order:

```text
left
node
right
```

Result:

```text
1 2 3 4 5 6 7
```

## Postorder

```python
def postorder(node):
    if node is None:
        return

    postorder(node.left)
    postorder(node.right)
    print(node.value)
```

Order:

```text
left
right
node
```

Result:

```text
1 3 2 5 7 6 4
```

The placement of work relative to recursive calls determines traversal order.

---

# 27. Returning values from tree recursion

Count nodes:

```python
def count_nodes(node):
    if node is None:
        return 0

    left_count = count_nodes(
        node.left
    )

    right_count = count_nodes(
        node.right
    )

    return (
        1
        + left_count
        + right_count
    )
```

Mental recurrence:

```text
count(node)
    =
1
+ count(left subtree)
+ count(right subtree)
```

Base case:

```text
empty tree has 0 nodes
```

---

# 28. Tree height

```python
def tree_height(node):
    if node is None:
        return 0

    left_height = tree_height(
        node.left
    )

    right_height = tree_height(
        node.right
    )

    return (
        1
        + max(
            left_height,
            right_height,
        )
    )
```

Recurrence:

```text
height(node)
    =
1 + max(
        height(left),
        height(right)
    )
```

This is a natural recursive definition.

---

# 29. Divide and conquer

A divide-and-conquer algorithm:

1. divides a problem into smaller subproblems;
    
2. solves each subproblem recursively;
    
3. combines the results.
    

Merge sort:

```python
def merge_sort(values):
    if len(values) <= 1:
        return values

    middle = len(values) // 2

    left = merge_sort(
        values[:middle]
    )

    right = merge_sort(
        values[middle:]
    )

    return merge(left, right)
```

Structure:

```text
[8, 3, 5, 1]
       |
       v
[8, 3]     [5, 1]
  |           |
  v           v
[8] [3]     [5] [1]
```

Then results are merged upward.

---

# 30. Binary search recursion

```python
def binary_search(
    values,
    target,
    low=0,
    high=None,
):
    if high is None:
        high = len(values) - 1

    if low > high:
        return -1

    middle = (
        low + high
    ) // 2

    if values[middle] == target:
        return middle

    if target < values[middle]:
        return binary_search(
            values,
            target,
            low,
            middle - 1,
        )

    return binary_search(
        values,
        target,
        middle + 1,
        high,
    )
```

Each call cuts the search range approximately in half.

Time complexity:

```text
O(log n)
```

Stack depth:

```text
O(log n)
```

This recursive depth is usually safe for realistic sequence sizes.

---

# 31. Backtracking

Backtracking recursively explores choices and reverses decisions when a path fails.

General structure:

```python
def search(state):
    if is_solution(state):
        record_solution(state)
        return

    for choice in possible_choices(state):
        apply(choice, state)

        search(state)

        undo(choice, state)
```

The critical pattern is:

```text
choose
recurse
undo
```

---

# 32. Generate all binary strings

```python
def generate_binary_strings(
    length,
    current="",
):
    if len(current) == length:
        print(current)
        return

    generate_binary_strings(
        length,
        current + "0",
    )

    generate_binary_strings(
        length,
        current + "1",
    )
```

Call:

```python
generate_binary_strings(3)
```

Output:

```text
000
001
010
011
100
101
110
111
```

Recursion tree:

```text
          ""
        /    \
      "0"    "1"
     /  \    /  \
   00   01  10   11
  / \   / \ / \  / \
000 ...
```

Each recursive level makes one decision.

---

# 33. Backtracking with mutable state

```python
def generate_sequences(
    length,
    current,
):
    if len(current) == length:
        print(current.copy())
        return

    for value in (0, 1):
        current.append(value)

        generate_sequences(
            length,
            current,
        )

        current.pop()
```

Call:

```python
generate_sequences(
    3,
    [],
)
```

The `pop()` is essential.

```text
append choice
    |
    v
explore deeper
    |
    v
pop choice
    |
    v
restore previous state
```

Without `pop()`, state from one branch leaks into later branches.

---

# 34. Mutable state bug in recursion

Broken:

```python
def paths(node, current=[]):
    current.append(node)
    ...
```

The default list is created once and reused across separate top-level calls.

Safer:

```python
def paths(node, current=None):
    if current is None:
        current = []

    current.append(node)
    ...
```

But recursive calls must still deliberately decide whether to:

- share the same mutable object;
    
- copy it;
    
- undo changes.
    

Example copying:

```python
next_path = current + [child]
```

Example backtracking:

```python
current.append(child)
search(child, current)
current.pop()
```

---

# 35. Recursive generators

Recursion works naturally with `yield`.

```python
def flatten(values):
    for value in values:
        if isinstance(value, list):
            yield from flatten(value)
        else:
            yield value
```

Usage:

```python
nested = [
    1,
    [2, [3, 4]],
    5,
]

print(
    list(
        flatten(nested)
    )
)
```

Output:

```text
[1, 2, 3, 4, 5]
```

`yield from` delegates iteration to the recursive generator.

Conceptually:

```text
for nested_item in flatten(value):
    yield nested_item
```

---

# 36. Recursive directory traversal

Conceptual example:

```python
from pathlib import Path


def walk_directory(path):
    for child in path.iterdir():
        if child.is_dir():
            yield from walk_directory(
                child
            )
        else:
            yield child
```

Potential issues:

- symbolic-link cycles;
    
- permission errors;
    
- very deep directory structures;
    
- filesystem changes during traversal.
    

Production code should handle these deliberately.

Python already provides tools such as:

```python
Path.rglob(...)
os.walk(...)
```

Use standard library tools when they fit.

---

# 37. Cycles break naive recursion

Trees have no cycles, but general graphs may.

Graph:

```text
A -> B
B -> C
C -> A
```

Naive traversal:

```python
def visit(node):
    print(node)

    for neighbor in graph[node]:
        visit(neighbor)
```

Flow:

```text
A
B
C
A
B
C
...
```

Fix with a visited set:

```python
def visit(
    node,
    visited=None,
):
    if visited is None:
        visited = set()

    if node in visited:
        return

    visited.add(node)

    print(node)

    for neighbor in graph[node]:
        visit(
            neighbor,
            visited,
        )
```

The `visited` set creates an additional base condition:

```text
already processed node
    |
    v
stop this branch
```

---

# 38. Object cycles in nested structures

Recursive functions processing arbitrary containers must consider self-reference.

```python
values = []
values.append(values)
```

Now:

```text
values[0] is values
```

A naive recursive traversal never terminates.

You may track object identity:

```python
def inspect_nested(
    value,
    seen=None,
):
    if seen is None:
        seen = set()

    object_id = id(value)

    if object_id in seen:
        return "<cycle>"

    if isinstance(value, list):
        seen.add(object_id)

        result = [
            inspect_nested(item, seen)
            for item in value
        ]

        seen.remove(object_id)
        return result

    return value
```

---

# 39. Recursion and exceptions

If a deep recursive call raises, the exception propagates through every active caller unless handled.

```python
def divide_chain(
    values,
    index=0,
):
    if index == len(values):
        return 1

    return (
        values[index]
        / divide_chain(
            values,
            index + 1,
        )
    )
```

If a deeper call raises:

```text
deep call raises
    |
    v
caller frame exits
    |
    v
next caller exits
    |
    v
...
    |
    v
top-level caller receives exception
```

Each recursive layer may appear in the traceback.

---

# 40. Catching exceptions inside recursion

```python
def search(node):
    try:
        process(node)
    except ValueError:
        return

    for child in node.children:
        search(child)
```

This catches errors separately for each node.

But this:

```python
try:
    search(root)
except ValueError:
    ...
```

handles one propagated exception outside the entire traversal.

Exception placement changes whether:

- one branch stops;
    
- one node is skipped;
    
- the entire recursive operation stops.
    

---

# 41. `finally` during recursive unwinding

```python
def process(number):
    print("enter", number)

    try:
        if number > 0:
            process(number - 1)
    finally:
        print("cleanup", number)
```

Call:

```python
process(3)
```

Output:

```text
enter 3
enter 2
enter 1
enter 0
cleanup 0
cleanup 1
cleanup 2
cleanup 3
```

`finally` executes as frames unwind, even when an exception propagates.

This is useful for recursive resource cleanup, but avoid keeping many scarce resources open across deep recursion.

---

# 42. Recursion and closures

A recursive nested function can capture outer state.

```python
def count_values(values):
    total = 0

    def visit(value):
        nonlocal total

        if isinstance(value, list):
            for item in value:
                visit(item)
        else:
            total += 1

    visit(values)
    return total
```

Here:

```text
visit:
    recursive function

total:
    captured nonlocal state
```

This works, but returning values is often easier to reason about:

```python
def count_values(value):
    if isinstance(value, list):
        return sum(
            count_values(item)
            for item in value
        )

    return 1
```

Prefer returned results over hidden mutable state when practical.

---

# 43. Name lookup in recursive functions

```python
def factorial(number):
    if number <= 1:
        return 1

    return (
        number
        * factorial(number - 1)
    )
```

At module scope, recursive `factorial` lookup is usually a global name lookup.

If the global name is rebound:

```python
original = factorial
factorial = None
```

Then:

```python
original(5)
```

fails when the recursive body tries:

```python
factorial(4)
```

because the global name now refers to `None`.

The function object does not automatically contain a permanent self-pointer.

---

# 44. Recursive nested function name

```python
def make_factorial():
    def factorial(number):
        if number <= 1:
            return 1

        return (
            number
            * factorial(number - 1)
        )

    return factorial
```

Here the nested function may close over the `factorial` binding from the enclosing scope.

Conceptually:

```text
factorial function
        |
        v
closure cell
        |
        v
factorial function
```

This can form a reference cycle, which Python’s cyclic garbage collector can usually handle when the function becomes unreachable.

---

# 45. Recursion and decorators

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print(
            "calling",
            function.__name__,
            args,
        )

        return function(
            *args,
            **kwargs,
        )

    return wrapper
```

Decorate:

```python
@trace
def factorial(number):
    if number <= 1:
        return 1

    return (
        number
        * factorial(number - 1)
    )
```

Each recursive call uses the global name `factorial`, which points to the wrapper.

Output may show every recursive call:

```text
calling factorial (4,)
calling factorial (3,)
calling factorial (2,)
calling factorial (1,)
```

Decorator placement can therefore affect every recursive level.

---

# 46. Recursion and `lru_cache`

```python
from functools import lru_cache


@lru_cache(maxsize=None)
def solve(state):
    if is_base(state):
        return base_result(state)

    return combine(
        solve(subproblem)
        for subproblem in expand(state)
    )
```

Memoization is effective when recursive branches revisit identical subproblems.

The state must be:

- hashable;
    
- sufficient to determine the result;
    
- stable for the cache lifetime.
    

If hidden mutable state affects the answer, cached recursion becomes incorrect.

---

# 47. Memoization does not fix cycles automatically

```python
@lru_cache(maxsize=None)
def solve(node):
    return sum(
        solve(neighbor)
        for neighbor in graph[node]
    )
```

If the graph contains:

```text
A -> B -> A
```

then while computing `solve(A)`, the cache does not yet contain a completed result for `A`.

Calls continue:

```text
solve(A)
    solve(B)
        solve(A)
            solve(B)
                ...
```

Memoization stores successful completed results. It does not automatically mark an in-progress recursive call as solved.

Cycle detection still requires explicit state.

---

# 48. Recursion depth versus problem size

Linear recursion:

```python
def process(number):
    if number == 0:
        return

    process(number - 1)
```

Depth:

```text
O(n)
```

Balanced binary search:

```text
O(log n)
```

Balanced tree traversal:

```text
O(tree height)
```

Worst-case skewed tree:

```text
O(number of nodes)
```

A tree with one child per node behaves like a linked list and can exceed Python’s recursion limit.

---

# 49. Time and space complexity

Recursive factorial:

```python
def factorial(number):
    if number <= 1:
        return 1

    return number * factorial(
        number - 1
    )
```

Time:

```text
O(n)
```

Stack space:

```text
O(n)
```

Iterative factorial:

```text
Time:
    O(n)

Extra call-stack space:
    O(1)
```

Recursion can have the same time complexity but use more stack memory.

---

# 50. Recursion tree complexity

For:

```python
def function(number):
    if number <= 1:
        return 1

    return (
        function(number - 1)
        + function(number - 1)
    )
```

Recurrence:

```text
T(n) = 2T(n - 1) + O(1)
```

Number of calls doubles approximately at every level.

Time:

```text
O(2^n)
```

Depth is still:

```text
O(n)
```

Distinguish:

```text
number of total calls
```

from:

```text
maximum simultaneously active calls
```

---

# 51. Recursive algorithm design method

When designing recursion, ask:

## Step 1: What is the function supposed to return?

Example:

```text
factorial(n)
returns n!
```

## Step 2: What is the smallest valid problem?

```text
factorial(0) = 1
```

## Step 3: How can the current answer use a smaller answer?

```text
factorial(n)
=
n * factorial(n - 1)
```

## Step 4: Does every recursive call move toward the base?

```text
n -> n - 1
```

## Step 5: What is the maximum recursion depth?

```text
approximately n
```

## Step 6: Are repeated subproblems present?

If yes, consider memoization.

## Step 7: Can cycles occur?

If yes, track visited or active states.

---

# 52. How to manually trace recursion

For:

```python
def mystery(number):
    if number == 0:
        return 0

    return (
        number
        + mystery(number - 1)
    )
```

Trace using a table:

|Call|Waiting expression|
|---|---|
|`mystery(3)`|`3 + mystery(2)`|
|`mystery(2)`|`2 + mystery(1)`|
|`mystery(1)`|`1 + mystery(0)`|
|`mystery(0)`|returns `0`|

Then unwind:

|Returning call|Result|
|---|--:|
|`mystery(0)`|`0`|
|`mystery(1)`|`1 + 0 = 1`|
|`mystery(2)`|`2 + 1 = 3`|
|`mystery(3)`|`3 + 3 = 6`|

A reliable trace should record:

```text
argument values
local variables
pending expression
recursive call
returned result
```

---

# 53. Common mistakes

## Mistake 1: missing base case

```python
def function(value):
    return function(value - 1)
```

Eventually raises `RecursionError`.

## Mistake 2: base case cannot be reached

```python
def function(value):
    if value == 0:
        return

    return function(value + 1)
```

Positive values move away from zero.

## Mistake 3: forgetting to return the recursive result

Wrong:

```python
def factorial(number):
    if number <= 1:
        return 1

    factorial(number - 1)
```

Every non-base call returns `None`.

Correct:

```python
return (
    number
    * factorial(number - 1)
)
```

## Mistake 4: doing work in the wrong phase

Before the recursive call executes during descent.

After the recursive call executes during unwinding.

## Mistake 5: unnecessary slicing

```python
recursive(values[1:])
```

may repeatedly allocate new sequences.

## Mistake 6: shared mutable default state

```python
def search(node, path=[]):
```

reuses one list across top-level calls.

## Mistake 7: failing to undo backtracking state

Missing `pop()` or equivalent restoration causes branch contamination.

## Mistake 8: ignoring cycles

Graph or object cycles cause infinite recursion.

## Mistake 9: assuming tail recursion is optimized

Python keeps every call frame.

## Mistake 10: increasing recursion limit without understanding stack risk

A larger limit can crash the process.

## Mistake 11: using recursion for enormous linear input

Use iteration for long sequences.

## Mistake 12: exponential recursion without memoization

Naive Fibonacci recomputes subproblems.

---

# 54. When recursion is a good choice

Use recursion when the problem naturally contains smaller versions of itself:

```text
tree traversal
nested structures
divide-and-conquer
backtracking
graph search with cycle handling
expression parsing
filesystem traversal
dynamic programming with memoization
```

A good recursive function usually has a clear mathematical or structural recurrence.

---

# 55. When iteration is better

Prefer iteration when:

- the problem is a long linear sequence;
    
- recursion depth may be large;
    
- Python performance matters;
    
- stack-space use matters;
    
- the recursive version is harder to understand;
    
- a built-in already solves it;
    
- tail recursion would be required for safety.
    

Examples:

```python
sum(values)
```

instead of recursive sum.

```python
math.factorial(number)
```

instead of a custom factorial.

```python
os.walk(path)
```

instead of basic directory recursion when the standard behavior is sufficient.

---

# 56. Converting recursion to an explicit stack

Recursive depth-first traversal:

```python
def visit(node):
    if node is None:
        return

    print(node.value)
    visit(node.left)
    visit(node.right)
```

Iterative version:

```python
def visit(root):
    if root is None:
        return

    stack = [root]

    while stack:
        node = stack.pop()

        print(node.value)

        if node.right is not None:
            stack.append(node.right)

        if node.left is not None:
            stack.append(node.left)
```

The recursive version uses Python’s call stack.

The iterative version uses a list as an explicit stack.

```text
Recursive:
    interpreter manages stack frames

Iterative:
    program manages node stack
```

This allows traversal deeper than Python’s recursion limit.

---

# 57. C/C++ comparison

Python recursion:

```python
def factorial(number):
    if number <= 1:
        return 1

    return (
        number
        * factorial(number - 1)
    )
```

C++:

```cpp
long long factorial(int number) {
    if (number <= 1) {
        return 1;
    }

    return number * factorial(number - 1);
}
```

Both create nested calls conceptually.

Major differences:

```text
Python:
    Python frame per recursive call
    dynamic objects
    explicit recursion-depth limit
    no tail-call optimization
    higher call overhead
    arbitrary-size integers

C++:
    native stack frame
    static types
    no standard language recursion limit
    stack overflow may crash or cause undefined behavior
    compiler may optimize some calls
    fixed-size integer overflow unless using big integers
```

Python’s `RecursionError` is safer than allowing unbounded recursion to silently destroy the process, although extremely high manually configured limits can still be dangerous.

---

# 58. AI/ML relevance

Recursion appears in:

- decision trees;
    
- syntax trees;
    
- computational graphs;
    
- hierarchical clustering;
    
- recursive neural networks;
    
- search algorithms;
    
- minimax;
    
- parsing nested data;
    
- recursive feature structures;
    
- dynamic programming.
    

Example decision-tree prediction:

```python
def predict(node, sample):
    if node.is_leaf:
        return node.prediction

    feature_value = sample[
        node.feature_index
    ]

    if feature_value <= node.threshold:
        return predict(
            node.left,
            sample,
        )

    return predict(
        node.right,
        sample,
    )
```

Each decision moves into one subtree.

Depth equals the number of decisions on the selected path.

For very deep trees, iterative traversal may be safer.

---

# 59. Minimax recursion

Conceptual game-search algorithm:

```python
def minimax(
    state,
    maximizing,
):
    if state.is_terminal():
        return state.score()

    scores = [
        minimax(
            next_state,
            not maximizing,
        )
        for next_state
        in state.successors()
    ]

    if maximizing:
        return max(scores)

    return min(scores)
```

The game state contains smaller future game states.

Real implementations add:

- depth limits;
    
- alpha-beta pruning;
    
- memoization;
    
- cycle detection;
    
- heuristic evaluation.
    

---

# 60. CPython-level view

A recursive call is not a special call category.

For:

```python
factorial(number - 1)
```

Python:

1. loads the callable named `factorial`;
    
2. evaluates `number - 1`;
    
3. invokes the normal function-call machinery;
    
4. creates a new Python execution frame;
    
5. binds the new argument;
    
6. executes the same code object again.
    

Conceptually:

```text
same PyFunctionObject
        |
        v
same PyCodeObject
        |
        +-- frame for factorial(4)
        +-- frame for factorial(3)
        +-- frame for factorial(2)
        +-- frame for factorial(1)
```

The code object is shared.

The active frames are separate.

---

# 61. Same function object, multiple frames

```text
factorial function object
        |
        v
factorial code object
        |
        +---------------------+
        |                     |
        v                     v
frame A                  frame B
number = 4               number = 3
instruction position     instruction position
temporary values         temporary values
```

Recursion does not create a new function object on every call.

It creates a new call frame for the same callable.

---

# 62. Final decision guide

```text
Is the problem structurally recursive?
    |
    +-- no:
    |      prefer iteration or built-ins
    |
    +-- yes:
           |
           +-- Can depth become very large?
           |       |
           |       +-- yes:
           |       |      use an explicit stack
           |       |
           |       +-- no:
           |              recursion may be appropriate
           |
           +-- Are subproblems repeated?
           |       |
           |       +-- yes:
           |              consider memoization
           |
           +-- Can cycles occur?
                   |
                   +-- yes:
                          track visited/active state
```

# Final internal model

```python
def solve(problem):
    if is_base(problem):
        return base_answer

    smaller = make_smaller(problem)

    partial_answer = solve(smaller)

    return combine(
        problem,
        partial_answer,
    )
```

Runtime:

```text
1. Caller invokes solve(problem)

2. Python creates a function frame

3. Function checks the base case

4. If not base:
       create a smaller problem

5. Function calls itself

6. Python creates another frame

7. Calls continue until a base case returns

8. The deepest frame returns its result

9. Each suspended caller resumes

10. Each caller combines the returned value

11. Frames unwind in reverse call order

12. The original caller receives the final result
```

The central truth is:

> Recursion is ordinary function calling applied repeatedly to the same problem definition. Its power comes from expressing a problem through smaller versions of itself; its danger comes from stack growth, unreachable base cases, repeated subproblems and cyclic structures.