# Closures in Python

A **closure** is a function that keeps access to variables from an enclosing function scope even after the enclosing function has finished executing.

Minimal example:

```python
def outer():
    message = "Hello"

    def inner():
        return message

    return inner
```

Usage:

```python
function = outer()

print(function())
```

Output:

```text
Hello
```

The strange part is that `outer()` has already returned, so its normal execution frame is gone. Yet `inner()` can still access `message`.

Python preserves the required variable using a **cell object**.

```text
outer() executes
    |
    +-- message = "Hello"
    |
    +-- creates inner function
    |
    +-- inner refers to message
    |
    +-- Python places message in a cell
    |
    +-- returns inner
    |
outer() finishes
    |
    v
inner function still owns access to the cell
    |
    v
inner() can still retrieve "Hello"
```

---

# 1. Precise definition

A closure involves three things:

```text
1. A nested function

2. The nested function refers to a variable
   from an enclosing function scope

3. The nested function survives or is used with
   access to that captured variable
```

Example:

```python
def outer():
    value = 10

    def inner():
        return value

    return inner
```

Here:

```text
value:
    local variable of outer
    free variable inside inner

inner:
    nested function
    closure over value
```

A more precise implementation-level description is:

> A closure is a function object whose `__closure__` contains cell objects corresponding to its free variables.

---

# 2. A nested function is not automatically a closure

This is a nested function:

```python
def outer():
    def inner():
        return 10

    return inner
```

But `inner()` does not use any variable from `outer()`.

Inspect:

```python
function = outer()

print(function.__closure__)
```

Output:

```text
None
```

Therefore:

```text
nested function:
    yes

closure:
    no captured enclosing variables
```

Now:

```python
def outer():
    value = 10

    def inner():
        return value

    return inner
```

Inspect:

```python
function = outer()

print(function.__closure__)
```

This produces a tuple containing a cell.

Therefore:

```text
nested function:
    yes

captured enclosing variable:
    yes

closure:
    yes
```

---

# 3. Free variables

Consider:

```python
def outer():
    factor = 3

    def multiply(value):
        return value * factor

    return multiply
```

Inside `multiply()`:

```text
value:
    local variable

factor:
    not local
    not global
    comes from enclosing function
```

`factor` is called a **free variable** in `multiply()`.

```text
multiply local scope:
    value

multiply free variables:
    factor
```

Inspect:

```python
multiply_by_three = outer()

print(multiply_by_three.__code__.co_freevars)
```

Output:

```python
("factor",)
```

The outer function records that `factor` must become a cell variable:

```python
print(outer.__code__.co_cellvars)
```

Output:

```python
("factor",)
```

Relationship:

```text
outer sees factor as:
    cell variable

inner sees factor as:
    free variable
```

---

# 4. Cell variables versus free variables

The same binding receives different terminology depending on which function you examine.

```python
def outer():
    number = 10

    def inner():
        return number

    return inner
```

From `outer()`:

```text
number is local to outer
but inner needs it

therefore:
number becomes a cell variable
```

From `inner()`:

```text
number is not local to inner

therefore:
number is a free variable
```

Diagram:

```text
outer function
+---------------------------+
| local/cell variable       |
| number                    |
+-------------+-------------+
              |
              v
          PyCellObject
              |
              v
         PyLongObject 10
              ^
              |
+-------------+-------------+
| inner function            |
| free variable: number     |
+---------------------------+
```

---

# 5. Closure cell inspection

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

Create a closure:

```python
double = make_multiplier(2)
```

Inspect:

```python
print(double.__closure__)
```

Conceptual output:

```text
(<cell at 0x...: int object at 0x...>,)
```

Get the stored object:

```python
print(double.__closure__[0].cell_contents)
```

Output:

```text
2
```

Match cell names with cells:

```python
for name, cell in zip(
    double.__code__.co_freevars,
    double.__closure__,
    strict=True,
):
    print(name, cell.cell_contents)
```

Output:

```text
factor 2
```

The tuple positions correspond:

```text
co_freevars[0]    <-> __closure__[0]
co_freevars[1]    <-> __closure__[1]
...
```

---

# 6. Multiple captured variables

```python
def make_calculator(multiplier, offset):
    def calculate(value):
        return value * multiplier + offset

    return calculate
```

Create:

```python
calculator = make_calculator(3, 5)
```

Inspect:

```python
print(calculator.__code__.co_freevars)
```

Possible output:

```python
("multiplier", "offset")
```

Inspect cells:

```python
for name, cell in zip(
    calculator.__code__.co_freevars,
    calculator.__closure__,
    strict=True,
):
    print(name, cell.cell_contents)
```

Output:

```text
multiplier 3
offset 5
```

Call:

```python
print(calculator(10))
```

Output:

```text
35
```

---

# 7. Closures do not preserve the complete outer frame

A common wrong mental model is:

```text
The entire outer function stack frame stays alive.
```

That is usually not what is required.

Python preserves the captured cells, not necessarily every local variable in the outer frame.

```python
def outer():
    captured = "needed"
    temporary = [1, 2, 3]
    another_temporary = 100

    def inner():
        return captured

    return inner
```

Only `captured` is required by `inner()`.

Inspect:

```python
function = outer()

print(function.__code__.co_freevars)
```

Output:

```python
("captured",)
```

The other locals are not captured merely because they existed.

Mental model:

```text
outer frame:
    captured
    temporary
    another_temporary

inner requires:
    captured only

after outer returns:
    captured cell remains
    unrelated locals can be released
```

---

# 8. Closure lifetime

```python
def outer():
    value = {"data": [1, 2, 3]}

    def inner():
        return value

    return inner
```

Create:

```python
closure = outer()
```

Reference chain:

```text
closure function
      |
      v
__closure__ tuple
      |
      v
cell object
      |
      v
dictionary
      |
      v
list
```

As long as `closure` remains reachable, the captured dictionary remains reachable.

Delete the closure:

```python
del closure
```

If nothing else references the cell or dictionary, reference counting and garbage collection can release them.

Important consequence:

> A closure can accidentally keep large objects alive.

Example:

```python
def make_processor(large_dataset):
    def process(index):
        return large_dataset[index]

    return process
```

Even if you only need one small property, the closure keeps the entire `large_dataset` referenced.

---

# 9. Every outer call normally creates new cells

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

Create:

```python
double = make_multiplier(2)
triple = make_multiplier(3)
```

These closures have separate cells:

```text
double
   |
   v
cell A -> 2


triple
   |
   v
cell B -> 3
```

Check:

```python
print(double.__closure__[0] is triple.__closure__[0])
```

Output:

```text
False
```

Each call to `make_multiplier()` creates a separate closure environment.

---

# 10. Functions created in one outer call can share cells

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    def current():
        return count

    return increment, current
```

Usage:

```python
increment, current = make_counter()

print(current())
print(increment())
print(increment())
print(current())
```

Output:

```text
0
1
2
2
```

Both inner functions refer to the same `count` cell.

```text
increment ----\
               +----> shared count cell ----> 2
current ------/
```

Check:

```python
print(
    increment.__closure__[0]
    is current.__closure__[0]
)
```

Output:

```text
True
```

Closures returned from the same outer invocation may share state.

---

# 11. Reading captured variables

Read-only access requires no special keyword.

```python
def outer():
    value = 10

    def inner():
        return value

    return inner
```

Python determines at compile time that `value` inside `inner` is a free variable.

```text
inner does not assign value
    |
    v
look in enclosing function scope
```

No `nonlocal` is required merely to read it.

---

# 12. Rebinding requires `nonlocal`

Consider:

```python
def make_counter():
    count = 0

    def increment():
        count += 1
        return count

    return increment
```

Calling:

```python
counter = make_counter()
counter()
```

raises:

```text
UnboundLocalError
```

Why?

Because assignment makes `count` local to `increment()` unless declared otherwise.

The compiler sees:

```python
count += 1
```

and treats it approximately as:

```python
count = count + 1
```

Therefore:

```text
count is assigned inside increment
    |
    v
count classified as local
    |
    v
read local count before it has a value
    |
    v
UnboundLocalError
```

Fix:

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment
```

Now `count` refers to the enclosing cell.

---

# 13. What `nonlocal` means

`nonlocal` means:

> Do not create or use a local binding for this name. Use the nearest matching binding in an enclosing function scope.

```python
def outer():
    value = 10

    def inner():
        nonlocal value
        value = 20

    inner()
    return value
```

Output:

```python
print(outer())
```

```text
20
```

Diagram:

```text
outer:
    value cell -> 10

inner:
    nonlocal value
    |
    v
update same cell
    |
    v
value cell -> 20
```

---

# 14. `nonlocal` must refer to an existing enclosing binding

Invalid:

```python
def outer():
    def inner():
        nonlocal missing
        missing = 10
```

This produces a `SyntaxError`.

`nonlocal` cannot create a new variable.

There must already be a binding in an enclosing function scope.

Correct:

```python
def outer():
    missing = None

    def inner():
        nonlocal missing
        missing = 10
```

---

# 15. `nonlocal` does not target global variables

```python
value = 10

def function():
    nonlocal value
```

Invalid.

There is no enclosing function binding for `value`.

For module-level names, use:

```python
global value
```

Comparison:

```text
nonlocal:
    nearest enclosing function scope

global:
    module global namespace
```

---

# 16. Nearest enclosing scope wins

```python
def level_one():
    value = "level one"

    def level_two():
        value = "level two"

        def level_three():
            nonlocal value
            value = "changed"

        level_three()
        return value

    result = level_two()
    return value, result
```

Output:

```python
print(level_one())
```

```text
('level one', 'changed')
```

`nonlocal value` inside `level_three()` targets the nearest enclosing function binding:

```text
level_three
    |
    v
level_two.value
```

not:

```text
level_one.value
```

---

# 17. Mutation does not always require `nonlocal`

Consider:

```python
def make_collector():
    items = []

    def add(item):
        items.append(item)
        return items

    return add
```

Usage:

```python
collector = make_collector()

print(collector(10))
print(collector(20))
```

Output:

```text
[10]
[10, 20]
```

No `nonlocal` is required.

Why?

```python
items.append(item)
```

does not rebind the name `items`.

It:

1. loads the object referenced by `items`;
    
2. calls its `append()` method;
    
3. mutates that object.
    

```text
cell items
    |
    v
same list object
    |
    +-- append modifies list contents
```

The cell still points to the same list.

---

# 18. Mutation versus rebinding

## Mutation

```python
items.append(value)
```

```text
cell -> same list
list contents change
```

No `nonlocal` required.

## Rebinding

```python
items = [value]
```

```text
cell/name should point to a new list
```

Requires `nonlocal` if you intend to update the enclosing binding.

Example:

```python
def make_collector():
    items = []

    def replace(value):
        nonlocal items
        items = [value]
        return items

    return replace
```

---

# 19. Augmented assignment gotcha

This looks like mutation:

```python
items += [value]
```

But augmented assignment still performs assignment to the name.

Without `nonlocal`:

```python
def outer():
    items = []

    def inner(value):
        items += [value]

    return inner
```

Calling `inner()` raises `UnboundLocalError`.

Even though list `+=` may mutate the list in place, the language operation also stores the result back into `items`.

Conceptually:

```python
items = items.__iadd__([value])
```

The compiler sees assignment to `items`, so it classifies it as local unless `nonlocal` is declared.

Correct:

```python
def outer():
    items = []

    def inner(value):
        nonlocal items
        items += [value]
        return items

    return inner
```

---

# 20. Mutating through indexing

This does not rebind the captured name:

```python
def make_counter():
    state = {"count": 0}

    def increment():
        state["count"] += 1
        return state["count"]

    return increment
```

No `nonlocal` is needed because:

```python
state["count"] += 1
```

updates an element inside the dictionary.

The name `state` still points to the same dictionary.

Similarly:

```python
def make_counter():
    state = [0]

    def increment():
        state[0] += 1
        return state[0]

    return increment
```

This was a common workaround before Python introduced `nonlocal`.

---

# 21. Function factory

Closures are commonly used to create configured functions.

```python
def make_power(exponent):
    def power(base):
        return base**exponent

    return power
```

Create:

```python
square = make_power(2)
cube = make_power(3)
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

Two phases:

```text
configuration phase:

make_power(3)
    |
    v
capture exponent = 3
    |
    v
return configured function


execution phase:

cube(5)
    |
    v
5 ** captured exponent
    |
    v
125
```

---

# 22. Stateful closures

```python
def make_counter(start=0):
    count = start

    def increment(step=1):
        nonlocal count
        count += step
        return count

    return increment
```

Usage:

```python
counter = make_counter(10)

print(counter())
print(counter())
print(counter(5))
```

Output:

```text
11
12
17
```

The closure behaves somewhat like an object with private state.

```text
counter callable
    |
    v
hidden count cell
```

There is no direct public variable named `count`, although it can be inspected through `__closure__`.

---

# 23. Closures do not provide real security

People sometimes call closure state “private.”

It is hidden from ordinary direct access, but not securely inaccessible.

```python
counter = make_counter()

print(counter.__closure__[0].cell_contents)
```

You may be able to inspect the value.

Closures provide:

```text
encapsulation by convention
```

not:

```text
security boundary
```

Never store secrets in a closure and assume users cannot inspect them.

---

# 24. Multiple operations sharing private state

```python
def make_bank_account(initial_balance=0):
    balance = initial_balance

    def deposit(amount):
        nonlocal balance

        if amount <= 0:
            raise ValueError("Amount must be positive")

        balance += amount
        return balance

    def withdraw(amount):
        nonlocal balance

        if amount <= 0:
            raise ValueError("Amount must be positive")

        if amount > balance:
            raise ValueError("Insufficient balance")

        balance -= amount
        return balance

    def current_balance():
        return balance

    return deposit, withdraw, current_balance
```

Usage:

```python
deposit, withdraw, current = make_bank_account(100)

print(deposit(50))
print(withdraw(30))
print(current())
```

Output:

```text
150
120
120
```

All three functions share one `balance` cell.

At this point, a class may be more maintainable:

```python
class BankAccount:
    def __init__(self, initial_balance=0):
        self.balance = initial_balance

    def deposit(self, amount):
        ...

    def withdraw(self, amount):
        ...

    def current_balance(self):
        return self.balance
```

Closure state is excellent for small focused behavior. A class becomes better as the interface grows.

---

# 25. Closures in decorators

Decorators depend heavily on closures.

```python
from functools import wraps


def trace(function):
    @wraps(function)
    def wrapper(*args, **kwargs):
        print("Calling:", function.__name__)

        result = function(*args, **kwargs)

        print("Returned:", result)
        return result

    return wrapper
```

Usage:

```python
@trace
def add(a, b):
    return a + b
```

Equivalent:

```python
def add(a, b):
    return a + b

add = trace(add)
```

The returned `wrapper` closes over the original `function`.

```text
name add
    |
    v
wrapper function
    |
    v
closure cell
    |
    v
original add function
```

When `add(2, 3)` is called, the wrapper retrieves the original function from its closure cell.

---

# 26. Parameterized decorators use multiple closure layers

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

Layers:

```text
repeat(3)
    |
    +-- times cell = 3
    |
    v
decorator


decorator(greet)
    |
    +-- function cell = original greet
    |
    v
wrapper
```

The wrapper accesses:

- `times`;
    
- `function`.
    

Inspect:

```python
print(greet.__code__.co_freevars)
```

Depending on `wraps` and implementation details, the wrapper’s free variables include the captured values needed by its body.

---

# 27. Closures and callbacks

```python
def make_handler(prefix):
    def handle(message):
        print(f"{prefix}: {message}")

    return handle
```

Create:

```python
error_handler = make_handler("ERROR")
info_handler = make_handler("INFO")
```

Later:

```python
error_handler("File missing")
info_handler("Training started")
```

Closures allow callbacks to carry configuration without global variables.

```text
callback function
    +
captured context
    =
configured callback
```

---

# 28. Late binding

This is the most famous closure gotcha.

```python
functions = []

for i in range(3):
    functions.append(lambda: i)
```

Call:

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

Many learners expect:

```text
0
1
2
```

The lambdas do not each store a copied value.

They all refer to the same binding.

```text
lambda A ----\
lambda B -----+----> same i binding/cell
lambda C ----/              |
                             v
                             2
```

The loop finishes before the functions are called, leaving `i == 2`.

When each closure executes later, it reads the current value.

This is called **late binding**.

---

# 29. Important nuance: module-loop variables are global, not closure cells

At module scope:

```python
functions = []

for i in range(3):
    functions.append(lambda: i)
```

The lambdas look up global `i`.

Their `__closure__` may be `None`.

```python
print(functions[0].__closure__)
```

Output:

```text
None
```

The behavior still looks like late-bound closure behavior, but technically `i` is a global lookup.

Inside a function:

```python
def create_functions():
    functions = []

    for i in range(3):
        functions.append(lambda: i)

    return functions
```

Now `i` becomes an actual closure cell shared by the lambdas.

---

# 30. Fixing late binding with default arguments

```python
def create_functions():
    functions = []

    for i in range(3):
        functions.append(lambda i=i: i)

    return functions
```

Now:

```python
functions = create_functions()

print([function() for function in functions])
```

Output:

```text
[0, 1, 2]
```

During each lambda creation:

```text
iteration 0:
    default i stores reference to 0

iteration 1:
    default i stores reference to 1

iteration 2:
    default i stores reference to 2
```

Important:

> This fix uses default arguments, not closure capture.

Inspect:

```python
print(functions[0].__closure__)
print(functions[0].__defaults__)
```

Output conceptually:

```text
None
(0,)
```

The value is stored in the function’s default tuple, not a closure cell.

---

# 31. Default argument capture is not a deep copy

```python
configuration = {"scale": 2}

function = lambda value, config=configuration: (
    value * config["scale"]
)
```

Mutate:

```python
configuration["scale"] = 10

print(function(3))
```

Output:

```text
30
```

The default stored a reference to the dictionary.

```text
function.__defaults__[0] ----\
                              +----> same dictionary
configuration ---------------/
```

Default capture gives a snapshot of the object reference, not a deep copy of mutable contents.

---

# 32. Fixing late binding with a function factory

Often clearer:

```python
def make_function(value):
    def function():
        return value

    return function


functions = [
    make_function(i)
    for i in range(3)
]
```

Each factory call gets a separate cell:

```text
function 0 -> cell A -> 0
function 1 -> cell B -> 1
function 2 -> cell C -> 2
```

This is more explicit than the default-argument trick when the captured logic is complex.

---

# 33. Late binding in list comprehensions

Python 3 comprehensions have their own scope:

```python
functions = [
    lambda: i
    for i in range(3)
]
```

The comprehension variable `i` does not leak into the surrounding scope.

However, all lambdas created within that comprehension still share the comprehension’s one `i` cell.

Result:

```python
print([function() for function in functions])
```

Output:

```text
[2, 2, 2]
```

Fix:

```python
functions = [
    lambda i=i: i
    for i in range(3)
]
```

---

# 34. Generator-expression closure gotcha

```python
functions = (
    lambda: i
    for i in range(3)
)
```

The generator expression is lazy.

Consider:

```python
first = next(functions)
print(first())
```

This may print:

```text
0
```

Then advance:

```python
second = next(functions)

print(first())
print(second())
```

Now both may print:

```text
1
1
```

Why?

Both lambdas refer to the generator expression’s current `i` cell.

As the generator advances, the cell changes.

After complete consumption, all retained functions can return the final value.

This is more subtle than list comprehension behavior because function creation and loop advancement are both lazy.

---

# 35. Late binding in asynchronous code

A common bug:

```python
tasks = []

for user_id in user_ids:
    tasks.append(
        lambda: process_user(user_id)
    )
```

If callbacks execute later, they may all use the final `user_id`.

Fix:

```python
tasks = []

for user_id in user_ids:
    tasks.append(
        lambda user_id=user_id: process_user(user_id)
    )
```

Better when possible:

```python
for user_id in user_ids:
    schedule(process_user, user_id)
```

Pass data explicitly instead of hiding it in closure state.

---

# 36. Global variables are not closure variables

```python
rate = 2

def calculate(value):
    return value * rate
```

Inspect:

```python
print(calculate.__closure__)
```

Output:

```text
None
```

`rate` is resolved through the function’s global namespace:

```python
calculate.__globals__
```

Change:

```python
rate = 10

print(calculate(3))
```

Output:

```text
30
```

This is global late lookup, not a closure.

Compare:

```python
def make_calculator(rate):
    def calculate(value):
        return value * rate

    return calculate
```

Now `rate` is captured in a closure.

---

# 37. Closure versus global lookup

## Global

```python
rate = 2

def calculate(value):
    return value * rate
```

Internal lookup concept:

```text
LOAD_GLOBAL rate
```

Storage:

```text
calculate.__globals__["rate"]
```

## Closure

```python
def make_calculator(rate):
    def calculate(value):
        return value * rate

    return calculate
```

Internal lookup concept:

```text
LOAD_DEREF rate
```

Storage:

```text
calculate.__closure__[cell_index]
```

---

# 38. Closure bytecode

Example:

```python
def outer():
    value = 10

    def inner():
        return value

    return inner
```

Disassemble:

```python
import dis

dis.dis(outer)
```

Exact opcodes depend on Python version, but conceptually the outer function performs:

```text
MAKE_CELL       value
LOAD_CONST      10
STORE_DEREF     value

LOAD_CLOSURE    value
BUILD_TUPLE     1
LOAD_CONST      inner code object
MAKE_FUNCTION   closure
STORE_FAST      inner

LOAD_FAST       inner
RETURN_VALUE
```

The inner function conceptually performs:

```text
COPY_FREE_VARS
LOAD_DEREF      value
RETURN_VALUE
```

Important opcodes:

```text
MAKE_CELL:
    create/manage a cell for a captured local

STORE_DEREF:
    store an object into a cell

LOAD_CLOSURE:
    load the cell itself for function construction

LOAD_DEREF:
    read the object inside a closure cell

STORE_DEREF:
    update the cell through nonlocal assignment
```

---

# 39. Function creation with closure cells

At compile time, Python creates separate code objects:

```text
outer code object
inner code object
```

At runtime, calling `outer()`:

```text
outer frame
    |
    +-- creates cell for value
    +-- stores 10 in cell
    +-- creates inner PyFunctionObject
    +-- attaches closure tuple containing cell
    +-- returns inner function
```

Conceptual function object:

```text
PyFunctionObject: inner
+------------------------------+
| __code__     -> inner code   |
| __globals__  -> module dict  |
| __defaults__ -> defaults     |
| __closure__  -> tuple        |
|                  |           |
|                  v           |
|               cell -> 10     |
+------------------------------+
```

---

# 40. The cell stores a reference, not the value inline

```text
cell
  |
  v
PyObject*
  |
  v
captured object
```

For an integer:

```text
cell -> PyLongObject(10)
```

For a list:

```text
cell -> PyListObject
          |
          +-- item references
```

Rebinding:

```python
nonlocal value
value = 20
```

updates the object reference stored in the cell:

```text
before:
cell -> PyLongObject(10)

after:
cell -> PyLongObject(20)
```

It does not mutate the integer `10`.

---

# 41. Closures capture bindings, not frozen values

```python
def outer():
    value = 10

    def read():
        return value

    def change():
        nonlocal value
        value = 20

    return read, change
```

Usage:

```python
read, change = outer()

print(read())
change()
print(read())
```

Output:

```text
10
20
```

Both functions refer to the same binding/cell.

The closure did not freeze `10` permanently.

---

# 42. Deleting a nonlocal binding

Advanced example:

```python
def outer():
    value = 10

    def remove():
        nonlocal value
        del value

    def read():
        return value

    return remove, read
```

Usage:

```python
remove, read = outer()

remove()
read()
```

The cell becomes empty, and accessing the free variable raises an error.

Inspecting:

```python
read.__closure__[0].cell_contents
```

can raise:

```text
ValueError: Cell is empty
```

This is legal but rarely useful and makes closure state difficult to reason about.

---

# 43. `inspect.getclosurevars()`

Python provides:

```python
import inspect
```

Example:

```python
global_rate = 10

def outer():
    offset = 5

    def inner(value):
        return value * global_rate + offset + len([])

    return inner
```

Inspect:

```python
function = outer()

variables = inspect.getclosurevars(function)

print(variables.nonlocals)
print(variables.globals)
print(variables.builtins)
print(variables.unbound)
```

Conceptually:

```text
nonlocals:
    {'offset': 5}

globals:
    {'global_rate': 10}

builtins:
    {'len': <built-in function len>}

unbound:
    set()
```

This distinguishes closure variables from global and built-in lookups.

---

# 44. Closures and class scopes

Class bodies do not behave like normal enclosing function scopes for methods.

```python
class Example:
    value = 10

    def read(self):
        return value
```

Calling:

```python
Example().read()
```

does not automatically retrieve `Example.value`.

Bare `value` follows normal function name lookup, usually looking at globals after local/enclosing scopes.

Use:

```python
class Example:
    value = 10

    def read(self):
        return self.value
```

or:

```python
class Example:
    value = 10

    def read(self):
        return type(self).value
```

A method does not generally close over arbitrary class-body variables.

---

# 45. Special `__class__` closure cell

Python creates a special `__class__` cell when required, such as for zero-argument `super()`.

```python
class Parent:
    def greet(self):
        return "parent"


class Child(Parent):
    def greet(self):
        return super().greet() + " child"
```

`Child.greet` may have:

```python
print(Child.greet.__code__.co_freevars)
```

Output including:

```python
("__class__",)
```

The zero-argument `super()` machinery needs to know the defining class.

This is a special closure-related behavior inside class definitions.

---

# 46. Recursive nested closure

```python
def make_factorial():
    def factorial(number):
        if number <= 1:
            return 1

        return number * factorial(number - 1)

    return factorial
```

The nested function refers to its own name from the outer function’s binding.

This can create a cycle conceptually:

```text
factorial function
      |
      v
closure cell
      |
      v
factorial function
```

Python’s cyclic garbage collector can handle unreachable reference cycles like this.

Still, ordinary top-level functions are usually clearer for simple recursion.

---

# 47. Closures and garbage-collection cycles

A closure can participate in cycles:

```python
def create():
    function = None

    def inner():
        return function

    function = inner
    return inner
```

Reference chain:

```text
inner function
    |
    v
cell
    |
    v
inner function
```

Reference counting alone cannot immediately free a cycle when external references disappear.

Python’s cyclic garbage collector detects and collects many such unreachable cycles.

Do not deliberately create closure cycles unless the design requires them.

---

# 48. Thread-safety gotcha

```python
def make_counter():
    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment
```

If multiple threads call `increment()` concurrently, the read-modify-write operation is shared state.

Conceptually:

```text
Thread A reads count = 10
Thread B reads count = 10

Thread A stores 11
Thread B stores 11
```

One increment may be lost.

Do not rely on closure state being automatically thread-safe.

Use a lock:

```python
from threading import Lock


def make_counter():
    count = 0
    lock = Lock()

    def increment():
        nonlocal count

        with lock:
            count += 1
            return count

    return increment
```

---

# 49. Async concurrency gotcha

Even in one thread, asynchronous tasks can interleave around `await`.

```python
def make_async_counter():
    count = 0

    async def increment():
        nonlocal count

        old_value = count
        await some_async_operation()
        count = old_value + 1

        return count

    return increment
```

Several tasks can read the same old value before storing updates.

Use an `asyncio.Lock` when shared state must be protected.

Closure state is shared state, regardless of whether concurrency uses threads or async tasks.

---

# 50. Serialization and pickling

Nested functions and closures are often not serializable with standard `pickle`.

```python
import pickle


def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply


double = make_multiplier(2)

pickle.dumps(double)
```

This normally fails because `multiply` is a local function rather than a top-level importable function.

This matters for:

- multiprocessing with `spawn`;
    
- Windows process workers;
    
- PyTorch `DataLoader` workers;
    
- distributed task systems;
    
- saved ML pipelines;
    
- job queues.
    

Safer alternatives:

## Top-level function plus explicit argument

```python
def multiply(value, factor):
    return value * factor
```

## `functools.partial`

```python
from functools import partial

double = partial(multiply, factor=2)
```

## Callable class

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, value):
        return value * self.factor
```

Some third-party serializers can handle many closures, but do not assume that every environment can.

---

# 51. Closure versus `functools.partial`

Closure:

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

Partial:

```python
from functools import partial


def multiply(value, factor):
    return value * factor


double = partial(multiply, factor=2)
```

Use `partial()` when you are only pre-filling existing function arguments.

Use a closure when:

- captured values affect custom logic;
    
- multiple operations are combined;
    
- hidden mutable state is needed;
    
- the returned behavior is not just argument pre-filling.
    

---

# 52. Closure versus callable class

## Closure

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

## Callable class

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, value):
        return value * self.factor
```

Comparison:

```text
Closure:
    concise
    good for small behavior
    hidden state
    harder to inspect structurally
    often harder to pickle
    no multiple public methods


Callable class:
    explicit state
    easier debugging
    can expose methods/properties
    easier extension
    often better serialization
    more boilerplate
```

Use a closure for one focused callable with limited state.

Use a class when state or behavior becomes substantial.

---

# 53. Performance

Reading a closure variable is generally a little different from reading a local variable.

Conceptually:

```text
local:
    LOAD_FAST

closure:
    LOAD_DEREF
```

A closure lookup requires accessing a cell.

However, this difference is usually tiny compared with:

- function-call overhead;
    
- I/O;
    
- database access;
    
- model inference;
    
- large numerical operations.
    

Do not avoid closures for micro-performance reasons unless profiling proves they matter.

More important performance issue:

> Creating a new closure creates a new function object and often new cells.

Bad in a hot loop:

```python
for item in huge_input:
    operation = make_multiplier(2)
    result = operation(item)
```

Better:

```python
operation = make_multiplier(2)

for item in huge_input:
    result = operation(item)
```

---

# 54. C/C++ comparison

Python closure:

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor

    return multiply
```

C++ lambda:

```cpp
auto make_multiplier(int factor) {
    return [factor](int value) {
        return value * factor;
    };
}
```

Major difference:

```text
C++ [factor]:
    captures factor by value
    closure object contains a copied factor

Python:
    nested function refers to a cell/binding
    no explicit capture list
```

C++ by-reference capture:

```cpp
[&factor](int value) {
    return value * factor;
}
```

This is closer to Python’s shared-binding behavior, but Python cells have their own runtime semantics and lifetimes.

---

# 55. Python has no explicit capture list

C++ supports:

```text
[x]     capture x by value
[&x]    capture x by reference
[=]     capture used names by value
[&]     capture used names by reference
```

Python automatically determines free variables:

```python
def outer():
    x = 10
    y = 20

    def inner():
        return x

    return inner
```

Only `x` is captured.

`y` is not captured because the nested function never references it.

The compiler determines this through lexical analysis.

---

# 56. Default arguments approximate snapshot capture

Python closure:

```python
def outer():
    value = 10

    function = lambda: value

    value = 20
    return function
```

The function returns `20` because it reads the shared binding later.

Default snapshot:

```python
def outer():
    value = 10

    function = lambda value=value: value

    value = 20
    return function
```

The function returns `10`.

This resembles C++ capture-by-value, but only at the object-reference level.

Mutable objects can still change.

---

# 57. AI/ML use: configured preprocessing function

```python
def make_normalizer(mean, standard_deviation):
    if standard_deviation == 0:
        raise ValueError(
            "standard_deviation cannot be zero"
        )

    def normalize(value):
        return (
            value - mean
        ) / standard_deviation

    return normalize
```

Usage:

```python
normalize_age = make_normalizer(
    mean=30,
    standard_deviation=10,
)

print(normalize_age(40))
```

Output:

```text
1.0
```

The closure stores preprocessing parameters.

For actual NumPy arrays, use vectorized operations rather than applying this Python closure element by element.

---

# 58. AI/ML use: thresholded prediction function

```python
def make_classifier(threshold):
    def classify(probability):
        return int(probability >= threshold)

    return classify
```

Usage:

```python
strict_classifier = make_classifier(0.9)
normal_classifier = make_classifier(0.5)

print(strict_classifier(0.8))
print(normal_classifier(0.8))
```

Output:

```text
0
1
```

The model probability is the same, but decision policy differs.

This illustrates an important ML distinction:

```text
model:
    estimates probability

closure:
    captures decision threshold
```

---

# 59. AI/ML use: metric factory

```python
def make_accuracy_at_threshold(threshold):
    def metric(probabilities, labels):
        predictions = [
            probability >= threshold
            for probability in probabilities
        ]

        correct = sum(
            prediction == label
            for prediction, label in zip(
                predictions,
                labels,
                strict=True,
            )
        )

        return correct / len(labels)

    return metric
```

Create:

```python
accuracy_at_05 = make_accuracy_at_threshold(0.5)
accuracy_at_09 = make_accuracy_at_threshold(0.9)
```

This is useful when an evaluation framework expects a single callable but the metric needs configuration.

For serious production code, validate empty labels and prefer array operations.

---

# 60. AI/ML use: learning-rate schedule factory

```python
def make_decay_schedule(
    initial_rate,
    decay,
):
    def learning_rate(step):
        return initial_rate / (
            1 + decay * step
        )

    return learning_rate
```

Usage:

```python
schedule = make_decay_schedule(
    initial_rate=0.01,
    decay=0.001,
)

print(schedule(0))
print(schedule(100))
```

The closure captures configuration while the caller supplies the current training step.

---

# 61. AI/ML use: stateful early-stopping closure

```python
def make_early_stopper(patience):
    best_loss = float("inf")
    bad_epochs = 0

    def should_stop(current_loss):
        nonlocal best_loss, bad_epochs

        if current_loss < best_loss:
            best_loss = current_loss
            bad_epochs = 0
            return False

        bad_epochs += 1
        return bad_epochs >= patience

    return should_stop
```

Usage:

```python
should_stop = make_early_stopper(
    patience=3
)

for loss in [1.0, 0.8, 0.81, 0.82, 0.83]:
    print(loss, should_stop(loss))
```

This demonstrates legitimate shared state.

But in a serious ML system, a class may be better because you may need:

- current best loss;
    
- reset method;
    
- checkpoint path;
    
- serialization;
    
- detailed logging;
    
- minimum improvement threshold.
    

---

# 62. ML gotcha: hidden state damages reproducibility

A stateful closure may silently behave differently on later calls.

```python
selector = make_stateful_selector()

first_result = selector(data)
second_result = selector(data)
```

The results may differ because internal state changed.

In ML pipelines, hidden state can cause:

- non-reproducible preprocessing;
    
- order-dependent metrics;
    
- test contamination;
    
- state leakage between folds;
    
- unexpected behavior across epochs.
    

Prefer explicit state or resettable classes when reproducibility matters.

---

# 63. ML gotcha: retaining models or datasets

```python
def make_predictor(model, dataset):
    def predict(index):
        sample = dataset[index]
        return model(sample)

    return predict
```

This closure keeps both:

- `model`;
    
- `dataset`;
    

alive.

If the model holds GPU memory, deleting the external `model` name may not free that memory because the closure still references it.

```text
predictor
   |
   +-- cell -> model -> GPU-related state
   |
   +-- cell -> dataset
```

Inspect and remove closure references when debugging memory retention.

---

# 64. Common gotchas

## Gotcha 1: nested function is not always a closure

It must capture an enclosing function variable.

## Gotcha 2: globals are not closure variables

Global names live in `function.__globals__`.

## Gotcha 3: assignment makes a name local

Without `nonlocal`, rebinding a captured name causes local-variable behavior.

## Gotcha 4: mutation and rebinding differ

```python
items.append(x)   # mutation
items = [x]       # rebinding
```

## Gotcha 5: augmented assignment still assigns

```python
items += [x]
```

usually requires `nonlocal` for captured names.

## Gotcha 6: late binding

Closures read the current cell value when called, not a copied value from creation time.

## Gotcha 7: default argument fix is not a closure

```python
lambda i=i: i
```

stores `i` in `__defaults__`.

## Gotcha 8: mutable defaults and captured objects remain mutable

Snapshotting a reference does not clone its contents.

## Gotcha 9: sibling closures can share state

Changes through one closure may be visible through another.

## Gotcha 10: closures retain objects

Large datasets, models or file-related objects may remain alive unexpectedly.

## Gotcha 11: closure state is not automatically thread-safe

Use synchronization where required.

## Gotcha 12: nested functions often fail standard pickling

Important for multiprocessing and distributed ML.

## Gotcha 13: class scope is not a normal closure scope for methods

Use `self.attribute` or class qualification.

## Gotcha 14: hidden state can damage testing and reproducibility

Small convenience can become invisible complexity.

---

# 65. When closures are useful

Use closures when:

```text
one callable needs a small amount of configuration

a callback must remember context

a decorator must retain the wrapped function

a function factory creates specialized behavior

small private state is useful

you want to avoid global state
```

Good example:

```python
def make_minimum_validator(minimum):
    def validate(value):
        return value >= minimum

    return validate
```

---

# 66. When not to use closures

Prefer another design when:

- many state variables are captured;
    
- several operations must share the state;
    
- state must be inspected or reset;
    
- serialization is required;
    
- multiprocessing is required;
    
- the callable needs a large public interface;
    
- captured objects are huge;
    
- concurrency is involved;
    
- hidden state makes behavior surprising.
    

A callable class is often better for complex behavior.

---

# 67. Closure-properties summary

```text
Creation:
    nested function is created at runtime

Captured data:
    only referenced enclosing bindings

Storage:
    PyCellObject references

Lookup:
    LOAD_DEREF rather than LOAD_FAST/LOAD_GLOBAL

Lifetime:
    captured cells survive while referenced

Mutation:
    mutable captured objects can change directly

Rebinding:
    requires nonlocal

Binding time:
    normally late, at function execution

Serialization:
    standard pickle often problematic

Performance:
    small cell-access overhead
    new function/cell allocation when created

Main uses:
    factories, decorators, callbacks, small private state
```

# Final internal model

```text
def outer():
    x = object_A

    def inner():
        return x

    return inner
```

Runtime:

```text
1. outer() frame is created

2. x is classified as a cell variable
   because inner references it

3. Python creates a cell

4. cell stores reference to object_A

5. Python creates inner function object

6. inner.__closure__ stores the cell

7. outer returns inner

8. outer frame can finish

9. cell remains reachable through inner

10. inner() executes LOAD_DEREF

11. LOAD_DEREF retrieves object_A from the cell
```

The central truth is:

> A closure does not copy the enclosing function’s complete state. It keeps references to specific lexical bindings through cell objects, allowing a nested function to continue using—and sometimes modifying—those bindings after the enclosing function has returned.