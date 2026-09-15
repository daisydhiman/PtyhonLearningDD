# Positional-only arguments and the meaning of `/` and `*`

Python function parameters can belong to different categories depending on **how the caller is allowed to provide them**.

The complete mental model is:

```text
POSITIONAL-ONLY | POSITIONAL OR KEYWORD | KEYWORD-ONLY
                |                       |
                /                       *
```

Example:

```python
def func(a, b, /, c, d, *, e, f):
    pass
```

The parameters are divided like this:

```text
a, b        positional-only
c, d        positional or keyword
e, f        keyword-only
```

Valid call:

```python
func(1, 2, 3, 4, e=5, f=6)
```

Also valid:

```python
func(1, 2, c=3, d=4, e=5, f=6)
```

Invalid:

```python
func(a=1, b=2, c=3, d=4, e=5, f=6)
```

Because `a` and `b` are before `/`, so they cannot be passed by name.

---

# 1. What does `/` mean?

Inside a function definition, `/` means:

> Every parameter before this marker is positional-only.

```python
def divide(numerator, denominator, /):
    return numerator / denominator
```

Valid:

```python
divide(10, 2)
```

Invalid:

```python
divide(numerator=10, denominator=2)
```

Python raises something similar to:

```text
TypeError: divide() got some positional-only arguments passed as keyword arguments
```

The `/` itself is not a parameter.

It does not receive a value.

It is only a compile-time marker separating parameter categories.

```text
def divide(numerator, denominator, /):
           └──── positional-only ────┘
```

---

# 2. Why call them positional-only?

Because the argument is matched entirely by its position.

```python
divide(10, 2)
```

Python performs:

```text
position 0 -> numerator
position 1 -> denominator
```

The caller is not allowed to say:

```python
divide(denominator=2, numerator=10)
```

Even though those names exist inside the function implementation.

---

# 3. Positional-or-keyword parameters

Normal Python parameters are positional-or-keyword by default.

```python
def greet(name, message):
    print(message, name)
```

All these are valid:

```python
greet("dx", "Hello")
greet(name="dx", message="Hello")
greet("dx", message="Hello")
greet(message="Hello", name="dx")
```

Therefore:

```python
def greet(name, message):
```

is conceptually:

```text
name       POSITIONAL_OR_KEYWORD
message    POSITIONAL_OR_KEYWORD
```

No marker means normal flexible Python parameter behaviour.

---

# 4. What does bare `*` mean?

Inside a function definition, a bare `*` means:

> Every normal parameter after this marker is keyword-only.

```python
def create_user(name, *, age, active):
    print(name, age, active)
```

Valid:

```python
create_user("dx", age=19, active=True)
```

Invalid:

```python
create_user("dx", 19, True)
```

Why?

```text
name           positional or keyword
*
age, active    keyword-only
```

The caller must explicitly write:

```python
age=19
active=True
```

The bare `*` does not collect anything. It is only a boundary marker.

---

# 5. `/` and `*` together

This is the full layout:

```python
def example(a, b, /, c, d, *, e, f):
    print(a, b, c, d, e, f)
```

Visualized:

```text
def example(
    a, b,       # positional-only
    /,
    c, d,       # positional or keyword
    *,
    e, f        # keyword-only
):
```

Valid:

```python
example(1, 2, 3, 4, e=5, f=6)
```

Valid:

```python
example(1, 2, c=3, d=4, e=5, f=6)
```

Valid:

```python
example(1, 2, 3, d=4, e=5, f=6)
```

Invalid:

```python
example(a=1, b=2, c=3, d=4, e=5, f=6)
```

Invalid because `a` and `b` are positional-only.

Invalid:

```python
example(1, 2, 3, 4, 5, 6)
```

Invalid because `e` and `f` are keyword-only.

---

# 6. Complete parameter-region diagram

```text
def function(
    positional_only,
    /,
    positional_or_keyword,
    *,
    keyword_only
):
```

You can remember it as:

```text
LEFT OF /       -> position required
BETWEEN / AND * -> position or name
RIGHT OF *      -> name required
```

Or visually:

```text
STRICT POSITION        FLEXIBLE              STRICT KEYWORD

a, b              /    c, d             *    e, f
<----------------      <------------->        ---------------->
position only          either style           keyword only
```

---

# 7. Why positional-only arguments exist

At first, positional-only arguments may appear unnecessarily restrictive.

They solve several real API-design problems.

## Reason 1: parameter names do not become part of the public API

Consider:

```python
def length(sequence):
    return len(sequence)
```

Users may call:

```python
length(sequence=[1, 2, 3])
```

Now the name `sequence` has effectively become part of your public API.

If you later rename it:

```python
def length(items):
    return len(items)
```

this old code breaks:

```python
length(sequence=[1, 2, 3])
```

But with positional-only:

```python
def length(sequence, /):
    return len(sequence)
```

The caller can only write:

```python
length([1, 2, 3])
```

Now you can rename the internal parameter freely:

```python
def length(items, /):
    return len(items)
```

Caller code does not change.

This is why many built-in functions use positional-only parameters.

For example, the conceptual signature of `len` is:

```python
len(obj, /)
```

You write:

```python
len([1, 2, 3])
```

You cannot reliably write:

```python
len(obj=[1, 2, 3])
```

---

## Reason 2: some arguments are naturally positional

Consider:

```python
pow(2, 10)
```

This is natural and concise.

Writing:

```python
pow(base=2, exp=10)
```

may add no real clarity.

Similarly:

```python
divmod(10, 3)
len(values)
abs(number)
```

These operations are traditionally understood by position.

---

## Reason 3: allow keyword names to be captured separately

This is one of the most important and least obvious reasons.

Consider:

```python
def store(name, **metadata):
    print("name:", name)
    print("metadata:", metadata)
```

This call fails:

```python
store("dx", name="second-name")
```

Because Python sees two values for `name`:

```text
"dx"          supplied positionally for name
name="..."    supplied again by keyword
```

Error:

```text
TypeError: store() got multiple values for argument 'name'
```

Now make `name` positional-only:

```python
def store(name, /, **metadata):
    print("name:", name)
    print("metadata:", metadata)
```

This is now valid:

```python
store("dx", name="second-name", age=19)
```

Output:

```text
name: dx
metadata: {'name': 'second-name', 'age': 19}
```

Why?

The keyword `"name"` is not allowed to bind the positional-only parameter.

Therefore, it remains available for `**metadata`.

This allows:

```text
internal parameter name = "name"
dictionary keyword key  = "name"
```

without collision.

---

# 8. Why keyword-only arguments exist

Keyword-only arguments make APIs safer and more readable.

Consider:

```python
def connect(host, port, secure, timeout, retry):
    pass
```

A call such as:

```python
connect("example.com", 443, True, 30, 5)
```

is difficult to understand.

What are `True`, `30`, and `5`?

A safer signature is:

```python
def connect(host, port, *, secure, timeout, retry):
    pass
```

Now the call must be:

```python
connect(
    "example.com",
    443,
    secure=True,
    timeout=30,
    retry=5,
)
```

The meaning is visible at the call site.

This is especially important for parameters of the same type:

```python
def resize(image, width, height, preserve_aspect, antialias):
    pass
```

A call like this is dangerous:

```python
resize(img, 100, 200, True, False)
```

Better:

```python
def resize(
    image,
    width,
    height,
    *,
    preserve_aspect=True,
    antialias=True,
):
    pass
```

Usage:

```python
resize(
    img,
    100,
    200,
    preserve_aspect=True,
    antialias=False,
)
```

---

# 9. Difference between bare `*` and `*args`

These are related, but not identical.

## Bare `*`

```python
def func(a, *, b, c):
    pass
```

The `*` only marks the beginning of keyword-only parameters.

It collects nothing.

```text
a      positional or keyword
*
b, c   keyword-only
```

---

## Named `*args`

```python
def func(a, *args, b, c):
    print(args)
```

Here, `*args` has two jobs:

1. Collect extra positional arguments into a tuple.
    
2. Mark all following parameters as keyword-only.
    

Example:

```python
func(1, 2, 3, 4, b=5, c=6)
```

Bindings:

```text
a     = 1
args  = (2, 3, 4)
b     = 5
c     = 6
```

Therefore:

```python
def func(a, *args, b):
```

means:

```text
a       positional or keyword
args    extra positional arguments
b       keyword-only
```

You do not need another bare `*` after `*args`.

This is invalid:

```python
def func(a, *args, *, b):
    pass
```

Because `*args` has already started the keyword-only section.

---

# 10. Difference between `/` and division

The meaning of `/` depends on context.

In an expression:

```python
result = 10 / 2
```

`/` is the division operator.

Inside a function parameter list:

```python
def func(a, /):
    pass
```

`/` is a positional-only separator.

These are parsed differently by Python because they appear in different grammar positions.

```text
expression grammar:
    left / right

function parameter grammar:
    parameters_before_slash / parameters_after_slash
```

There is no runtime division occurring inside the function signature.

---

# 11. Difference between `*` in definitions and calls

The `*` symbol is highly context-sensitive in Python.

## Multiplication

```python
result = 5 * 4
```

## Repetition

```python
values = [0] * 5
```

## Collect positional arguments

```python
def func(*args):
    pass
```

## Mark keyword-only arguments

```python
def func(*, option):
    pass
```

## Unpack arguments at a call site

```python
values = [1, 2, 3]

func(*values)
```

Equivalent to:

```python
func(1, 2, 3)
```

## Unpack an iterable in a literal

```python
a = [1, 2]
b = [*a, 3, 4]
```

Result:

```python
[1, 2, 3, 4]
```

You must always interpret `*` from its syntactic context.

---

# 12. `/` exists only in function definitions

At a call site, `/` has no unpacking or separator meaning.

This is invalid:

```python
func(1, 2, /, 3)
```

The slash marker appears only in the function signature:

```python
def func(a, b, /, c):
    pass
```

The caller simply provides arguments normally:

```python
func(1, 2, 3)
```

---

# 13. Default values with positional-only arguments

Positional-only parameters may have defaults.

```python
def power(base, exponent=2, /):
    return base ** exponent
```

Valid:

```python
power(5)
power(5, 3)
```

Invalid:

```python
power(base=5)
power(5, exponent=3)
```

Even though `exponent` has a default, it remains positional-only because it appears before `/`.

Default value and passing style are separate concepts.

```text
default value     -> whether caller may omit argument
positional-only   -> whether caller may use argument name
```

---

# 14. Defaults with keyword-only arguments

Keyword-only parameters can be required or optional.

## Required keyword-only argument

```python
def save(data, *, path):
    pass
```

The caller must supply `path`:

```python
save(data, path="output.json")
```

This fails:

```python
save(data)
```

## Optional keyword-only argument

```python
def save(data, *, path="output.json"):
    pass
```

Both are valid:

```python
save(data)
save(data, path="custom.json")
```

Keyword-only does not mean required.

It only means that if supplied, the argument must be supplied by name.

---

# 15. Full valid signature order

Python parameter categories must appear in this order:

```text
1. Positional-only parameters
2. /
3. Positional-or-keyword parameters
4. *args or *
5. Keyword-only parameters
6. **kwargs
```

Complete example:

```python
def complete(
    a,
    b=10,
    /,
    c=20,
    *args,
    d,
    e=50,
    **kwargs,
):
    pass
```

Classification:

```text
a          positional-only, required
b          positional-only, optional

c          positional or keyword, optional

args       variable positional tuple

d          keyword-only, required
e          keyword-only, optional

kwargs     variable keyword dictionary
```

Example call:

```python
complete(
    1,
    2,
    3,
    4,
    5,
    d=6,
    e=7,
    extra=8,
)
```

Bindings:

```text
a       = 1
b       = 2
c       = 3
args    = (4, 5)
d       = 6
e       = 7
kwargs  = {'extra': 8}
```

---

# 16. Parameter category table

|Syntax|Category|Supplied as|
|---|---|---|
|Before `/`|Positional-only|Position only|
|Between `/` and `*`|Positional-or-keyword|Position or name|
|`*args`|Variable positional|Extra positional values|
|After `*` or `*args`|Keyword-only|Name only|
|`**kwargs`|Variable keyword|Extra named values|

---

# 17. Internal CPython representation

You already understand that a function has a `PyCodeObject`.

Python records argument-category counts in the code object.

Example:

```python
def example(a, b, /, c, *, d, e):
    pass
```

Inspect it:

```python
print(example.__code__.co_posonlyargcount)
print(example.__code__.co_argcount)
print(example.__code__.co_kwonlyargcount)
print(example.__code__.co_varnames)
```

Conceptual result:

```text
co_posonlyargcount = 2
co_argcount        = 3
co_kwonlyargcount  = 2
co_varnames        = ('a', 'b', 'c', 'd', 'e')
```

Important detail:

```text
co_argcount
```

includes:

```text
positional-only + positional-or-keyword
```

Therefore:

```text
co_argcount = 3
```

for:

```text
a, b, c
```

while:

```text
co_posonlyargcount = 2
```

tells Python that the first two of those cannot be matched by keyword.

---

# 18. Simplified argument-binding process

Suppose:

```python
def func(a, b, /, c, *, d):
    pass
```

Call:

```python
func(10, 20, c=30, d=40)
```

Conceptually, CPython performs:

```text
Function metadata:

positional-only count       = 2
total positional count      = 3
keyword-only count          = 1

Local parameter slots:

slot 0 -> a
slot 1 -> b
slot 2 -> c
slot 3 -> d
```

Step 1: assign positional arguments:

```text
10 -> slot 0 -> a
20 -> slot 1 -> b
```

Step 2: process keyword `"c"`:

```text
Is c positional-only?
No.

Does c match a positional-or-keyword parameter?
Yes.

30 -> slot 2 -> c
```

Step 3: process keyword `"d"`:

```text
Does d match a keyword-only parameter?
Yes.

40 -> slot 3 -> d
```

Final local frame:

```text
a = 10
b = 20
c = 30
d = 40
```

---

# 19. What happens if a keyword matches a positional-only name?

Consider:

```python
def func(a, /):
    print(a)
```

Call:

```python
func(a=10)
```

CPython sees the keyword `"a"` but knows that parameter slot 0 is within the positional-only region.

Therefore it refuses to bind that keyword to the slot.

Because there is no `**kwargs`, it raises `TypeError`.

Now consider:

```python
def func(a, /, **kwargs):
    print(a)
    print(kwargs)
```

Call:

```python
func(10, a=20)
```

The positional `10` binds to positional-only `a`.

The keyword `"a"` is not allowed to bind that parameter, so it is placed in `kwargs`.

Result:

```text
a = 10
kwargs = {'a': 20}
```

This behaviour is intentional, not an accident.

---

# 20. C/C++ comparison

C and C++ arguments are effectively positional at the call site.

```cpp
int divide(int numerator, int denominator);

divide(10, 2);
```

Standard C++ does not normally allow:

```cpp
divide(numerator: 10, denominator: 2);
```

Therefore, ordinary C/C++ parameters behave similarly to Python positional-only parameters from the caller’s perspective.

Python:

```python
def divide(numerator, denominator, /):
    return numerator / denominator
```

C++:

```cpp
double divide(double numerator, double denominator) {
    return numerator / denominator;
}
```

Calls:

```text
Python: divide(10, 2)
C++:    divide(10, 2)
```

However, Python allows a mixture of calling conventions:

```python
def func(a, /, b, *, c):
    pass
```

This combines:

```text
a -> C/C++-style positional calling
b -> flexible Python calling
c -> named configuration-style calling
```

C++ does not have an exact built-in equivalent to Python keyword-only arguments.

You usually simulate them using:

- configuration structs;
    
- builder patterns;
    
- option objects;
    
- designated initializers in limited contexts.
    

For example:

```cpp
struct ConnectionOptions {
    bool secure;
    int timeout;
    int retries;
};

connect("example.com", 443, {
    .secure = true,
    .timeout = 30,
    .retries = 5
});
```

Python can express this directly:

```python
connect(
    "example.com",
    443,
    secure=True,
    timeout=30,
    retries=5,
)
```

---

# 21. Inspecting parameter categories

The `inspect` module exposes the exact parameter category.

```python
import inspect

def func(a, b, /, c, *args, d, **kwargs):
    pass

signature = inspect.signature(func)

for name, parameter in signature.parameters.items():
    print(name, parameter.kind)
```

Output conceptually:

```text
a POSITIONAL_ONLY
b POSITIONAL_ONLY
c POSITIONAL_OR_KEYWORD
args VAR_POSITIONAL
d KEYWORD_ONLY
kwargs VAR_KEYWORD
```

The five internal categories are:

```python
inspect.Parameter.POSITIONAL_ONLY
inspect.Parameter.POSITIONAL_OR_KEYWORD
inspect.Parameter.VAR_POSITIONAL
inspect.Parameter.KEYWORD_ONLY
inspect.Parameter.VAR_KEYWORD
```

These five categories describe every normal Python function parameter.

---

# 22. Common gotchas

## Gotcha 1: `/` does not make later parameters keyword-only

```python
def func(a, /, b):
    pass
```

Here:

```text
a -> positional-only
b -> positional or keyword
```

Both calls are valid:

```python
func(1, 2)
func(1, b=2)
```

The `/` only affects parameters before it.

---

## Gotcha 2: `*` does not affect parameters before it

```python
def func(a, *, b):
    pass
```

Here:

```text
a -> positional or keyword
b -> keyword-only
```

Both are valid:

```python
func(1, b=2)
func(a=1, b=2)
```

The bare `*` only affects parameters after it.

---

## Gotcha 3: positional arguments must still come before keywords

Suppose:

```python
def func(a, /, b):
    pass
```

This is invalid syntax:

```python
func(1, b=2, 3)
```

Because positional arguments cannot appear after a keyword argument in a normal call.

Correct:

```python
func(1, 3)
func(1, b=3)
```

---

## Gotcha 4: positional-only does not protect against wrong order

```python
def divide(numerator, denominator, /):
    return numerator / denominator
```

These are both syntactically valid:

```python
divide(10, 2)
divide(2, 10)
```

Python cannot know which order you intended.

Positional-only arguments make names unavailable, so they can make wrong-order bugs easier when parameters have similar meanings.

Do not use positional-only arguments blindly.

---

## Gotcha 5: too many positional-only parameters reduce readability

Bad API:

```python
def configure(a, b, c, d, e, f, g, /):
    pass
```

Call:

```python
configure(1, 4, True, False, 30, 5, "fast")
```

This is unreadable.

Positional-only is best for:

- one or two obvious operands;
    
- conventional mathematical operations;
    
- values whose position is universally clear;
    
- APIs where parameter-name stability matters.
    

---

## Gotcha 6: bare `*` must be followed by named keyword-only parameters

This is invalid:

```python
def func(a, *):
    pass
```

A bare `*` must introduce at least one keyword-only parameter:

```python
def func(a, *, b):
    pass
```

A named `*args` may exist without following parameters:

```python
def func(a, *args):
    pass
```

---

## Gotcha 7: `/` must follow at least one parameter

Invalid:

```python
def func(/, a):
    pass
```

There must be at least one positional-only parameter before `/`.

Correct:

```python
def func(a, /):
    pass
```

---

# 23. When should you use positional-only arguments?

Use `/` when:

- parameter names should remain implementation details;
    
- the operation is naturally positional;
    
- you are designing a low-level or library API;
    
- you want to avoid conflicts with `**kwargs`;
    
- you need compatibility with a built-in-style API.
    

Example:

```python
def dot(left, right, /):
    return sum(a * b for a, b in zip(left, right, strict=True))
```

The operands `left` and `right` are naturally positional.

But in ordinary application code, you will use positional-only parameters much less often than keyword-only parameters.

---

# 24. When should you use keyword-only arguments?

Use `*` when:

- arguments behave like options or configuration;
    
- Boolean arguments would be unclear positionally;
    
- several arguments have the same type;
    
- swapping values would create silent bugs;
    
- you expect to add more options later;
    
- readability matters more than call brevity.
    

Good:

```python
def train_model(
    dataset,
    *,
    epochs=10,
    learning_rate=0.001,
    shuffle=True,
    verbose=False,
):
    pass
```

Usage:

```python
train_model(
    dataset,
    epochs=20,
    learning_rate=0.0005,
    shuffle=True,
)
```

Bad design:

```python
def train_model(dataset, epochs, learning_rate, shuffle, verbose):
    pass
```

Call:

```python
train_model(dataset, 20, 0.0005, True, False)
```

The first form is far safer for AI/ML code.

---

# 25. AI/ML relevance

You will frequently see keyword-only arguments in NumPy, pandas, Scikit-Learn and PyTorch-style APIs because model functions often have many options.

Example API design:

```python
def train(
    model,
    dataset,
    /,
    *,
    epochs,
    batch_size=32,
    learning_rate=0.001,
    weight_decay=0.0,
    device="cpu",
):
    pass
```

Classification:

```text
model, dataset
    positional-only
    These are the main objects being operated on.

epochs, batch_size, learning_rate, weight_decay, device
    keyword-only
    These are training configuration options.
```

Usage:

```python
train(
    model,
    dataset,
    epochs=20,
    batch_size=64,
    learning_rate=0.0003,
    device="cuda",
)
```

This is much clearer than:

```python
train(model, dataset, 20, 64, 0.0003, 0.0, "cuda")
```

The latter is a silent-bug factory.

---

# Final mental model

```text
Function definition:

def func(a, b, /, c, d, *args, e, f, **kwargs):
         └───┘     └───┘  └──┘  └───┘  └────┘
         positional  either  extra keyword extra
           only              positional only keywords
```

The essential rules are:

```text
Before /:
    Must be passed by position.

Between / and *:
    May be passed by position or keyword.

After * or *args:
    Must be passed by keyword.

*args:
    Collects extra positional arguments into a tuple.

**kwargs:
    Collects extra keyword arguments into a dictionary.
```

The most practical design rule is:

```text
Core operands          -> positional
Configuration/options  -> keyword-only
Internal unstable names -> optionally positional-only
```