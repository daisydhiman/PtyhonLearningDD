# Python Argument Order Rules

There are **two separate systems**:

```text
1. Parameter order in the function definition
2. Argument order in the function call
```

Do not mix them.

```python
def function(parameters):   # Definition rules
    ...

function(arguments)        # Call rules
```

---

# 1. Complete parameter order in a function definition

The maximum possible signature is:

```python
def func(
    positional_only,
    /,
    positional_or_keyword,
    *args,
    keyword_only,
    **kwargs,
):
    ...
```

The fixed category order is:

```text
POSITIONAL-ONLY
        |
        /
        |
POSITIONAL-OR-KEYWORD
        |
   *args or *
        |
KEYWORD-ONLY
        |
    **kwargs
```

A real example:

```python
def demo(a, b, /, c, d=40, *args, e, f=60, **kwargs):
    print(a, b, c, d, args, e, f, kwargs)
```

Classification:

```text
a, b        positional-only
c, d        positional-or-keyword
args        extra positional arguments
e, f        keyword-only
kwargs      extra keyword arguments
```

Call:

```python
demo(
    10,
    20,
    30,
    50,
    70,
    80,
    e=90,
    f=100,
    extra=110,
)
```

Bindings:

```text
a       = 10
b       = 20
c       = 30
d       = 50
args    = (70, 80)
e       = 90
f       = 100
kwargs  = {'extra': 110}
```

---

# 2. The five real parameter categories

Python internally recognizes five parameter kinds:

```text
POSITIONAL_ONLY
POSITIONAL_OR_KEYWORD
VAR_POSITIONAL
KEYWORD_ONLY
VAR_KEYWORD
```

Using `inspect`:

```python
import inspect

def demo(a, b, /, c, *args, d, **kwargs):
    pass

for name, parameter in inspect.signature(demo).parameters.items():
    print(name, parameter.kind)
```

Conceptual output:

```text
a       POSITIONAL_ONLY
b       POSITIONAL_ONLY
c       POSITIONAL_OR_KEYWORD
args    VAR_POSITIONAL
d       KEYWORD_ONLY
kwargs  VAR_KEYWORD
```

---

# 3. Rule: positional-only parameters must come first

Parameters before `/` are positional-only.

```python
def func(a, b, /, c):
    pass
```

Valid:

```python
func(1, 2, 3)
func(1, 2, c=3)
```

Invalid:

```python
func(a=1, b=2, c=3)
```

The `/` must appear after at least one parameter.

Invalid definition:

```python
def func(/, a):
    pass
```

The slash cannot appear twice:

```python
def func(a, /, b, /):
    pass
```

That is invalid syntax.

---

# 4. Rule: normal parameters go between `/` and `*`

Normal parameters are positional-or-keyword.

```python
def func(a, b):
    pass
```

Both styles work:

```python
func(1, 2)
func(1, b=2)
func(a=1, b=2)
func(b=2, a=1)
```

With all markers:

```python
def func(a, /, b, *, c):
    pass
```

```text
a -> positional-only
b -> positional-or-keyword
c -> keyword-only
```

---

# 5. Rule: `*args` comes after normal positional parameters

```python
def func(a, b, *args):
    pass
```

Valid:

```python
func(1, 2, 3, 4, 5)
```

Bindings:

```text
a    = 1
b    = 2
args = (3, 4, 5)
```

`*args` must come after all positional-only and positional-or-keyword parameters.

Invalid:

```python
def func(*args, a, /):
    pass
```

The `/` belongs before the `*args` region.

You can only have one variable-positional parameter:

```python
def func(*args, *more):
    pass
```

Invalid syntax.

---

# 6. Rule: keyword-only parameters come after `*` or `*args`

Bare `*`:

```python
def func(a, *, b, c):
    pass
```

Here:

```text
a       positional-or-keyword
b, c    keyword-only
```

Call:

```python
func(1, b=2, c=3)
```

Invalid:

```python
func(1, 2, 3)
```

Named `*args` also creates the keyword-only boundary:

```python
def func(a, *args, b, c):
    pass
```

Here:

```text
a       positional-or-keyword
args    extra positional tuple
b, c    keyword-only
```

Call:

```python
func(1, 2, 3, b=4, c=5)
```

Bindings:

```text
a    = 1
args = (2, 3)
b    = 4
c    = 5
```

Do not add another bare `*` after `*args`.

Invalid:

```python
def func(a, *args, *, b):
    pass
```

`*args` has already started the keyword-only region.

---

# 7. Rule: `**kwargs` must be last

```python
def func(a, *args, b, **kwargs):
    pass
```

Nothing may come after `**kwargs`.

Invalid:

```python
def func(**kwargs, a):
    pass
```

Invalid:

```python
def func(**kwargs, *args):
    pass
```

`**kwargs` absorbs all remaining unmatched keyword arguments, so no parameter category can logically follow it.

---

# 8. Complete valid order

The complete legal sequence is:

```text
required positional-only
optional positional-only
/
required positional-or-keyword
optional positional-or-keyword
*args or *
required/optional keyword-only
**kwargs
```

However, default-value rules create an important restriction across the positional sections.

---

# 9. Default argument order rule

For parameters that can receive positional arguments, required parameters must come before optional parameters.

Valid:

```python
def func(a, b, c=3, d=4):
    pass
```

Invalid:

```python
def func(a, b=2, c):
    pass
```

Error:

```text
SyntaxError: non-default argument follows default argument
```

Why?

A call such as:

```python
func(1, 2)
```

would become ambiguous.

Should `2` bind to `b` or `c`?

Python avoids this ambiguity by rejecting the definition.

---

# 10. The default rule crosses the `/` boundary

This is subtle.

Invalid:

```python
def func(a=1, /, b):
    pass
```

Even though `/` separates parameter categories, both `a` and `b` can still receive positional arguments.

The combined positional sequence is:

```text
a=1, b
```

A required positional parameter follows an optional positional parameter, so it is illegal.

Also invalid:

```python
def func(a, /, b=2, c):
    pass
```

The effective positional sequence is:

```text
a, b=2, c
```

Again, required `c` follows optional `b`.

Valid:

```python
def func(a, /, b, c=3):
    pass
```

Valid:

```python
def func(a=1, /, b=2):
    pass
```

Valid:

```python
def func(a=1, /, *, b):
    pass
```

The last one is legal because `b` is keyword-only. Keyword-only parameters follow different default rules.

---

# 11. Keyword-only defaults can appear in any order

Keyword-only arguments are named explicitly, so there is no positional ambiguity.

Valid:

```python
def func(*, a=1, b, c=3, d):
    pass
```

Here:

```text
a optional keyword-only
b required keyword-only
c optional keyword-only
d required keyword-only
```

Call:

```python
func(b=2, d=4)
```

Bindings:

```text
a = 1
b = 2
c = 3
d = 4
```

This is legal because keywords identify the destination directly.

```text
Positional section:
    required must precede optional

Keyword-only section:
    required and optional can be mixed
```

---

# 12. `*args` and `**kwargs` cannot have defaults

Invalid:

```python
def func(*args=()):
    pass
```

Invalid:

```python
def func(**kwargs={}):
    pass
```

They already have automatic empty defaults:

```text
No extra positional arguments -> args = ()
No extra keyword arguments    -> kwargs = {}
```

Example:

```python
def func(*args, **kwargs):
    print(args)
    print(kwargs)

func()
```

Output:

```text
()
{}
```

These are fresh objects for the call; they are not user-defined mutable default arguments.

---

# 13. Parameter names must be unique

Invalid:

```python
def func(a, a):
    pass
```

Invalid:

```python
def func(a, /, a):
    pass
```

Invalid:

```python
def func(a, *a):
    pass
```

Every parameter occupies a distinct local variable slot and therefore requires a unique name.

---

# 14. Function-call argument order

Now forget definition syntax temporarily.

At the call site, the normal readable order is:

```text
positional arguments
*iterable unpacking
keyword arguments
**mapping unpacking
```

Example:

```python
func(
    1,
    2,
    *extra_values,
    option=True,
    **extra_options,
)
```

---

# 15. Ordinary positional arguments must precede ordinary keywords

Valid:

```python
func(1, 2, c=3)
```

Invalid:

```python
func(a=1, 2)
```

Error:

```text
SyntaxError: positional argument follows keyword argument
```

Once Python sees an ordinary keyword argument, you cannot place an ordinary positional expression after it.

Invalid:

```python
func(1, a=2, 3)
```

This is rejected by the parser before the program runs.

---

# 16. Keyword arguments may appear in any order

Given:

```python
def func(a, b, c):
    print(a, b, c)
```

All of these are valid:

```python
func(a=1, b=2, c=3)
func(c=3, b=2, a=1)
func(b=2, a=1, c=3)
```

The keyword names determine the binding, not textual position.

---

# 17. You cannot provide one parameter twice

Given:

```python
def func(a, b):
    pass
```

Invalid:

```python
func(1, a=2)
```

`a` receives:

```text
1    positionally
2    by keyword
```

Error:

```text
TypeError: func() got multiple values for argument 'a'
```

Also invalid:

```python
func(a=1, a=2)
```

Direct duplicate keyword names are normally a syntax error:

```text
SyntaxError: keyword argument repeated: a
```

---

# 18. Too many positional arguments

Given:

```python
def func(a, b):
    pass
```

Invalid:

```python
func(1, 2, 3)
```

There is no destination for `3`.

Error:

```text
TypeError: func() takes 2 positional arguments but 3 were given
```

With `*args`, it becomes valid:

```python
def func(a, b, *args):
    print(args)

func(1, 2, 3)
```

```text
args = (3,)
```

---

# 19. Unexpected keyword arguments

Given:

```python
def func(a, b):
    pass
```

Invalid:

```python
func(a=1, b=2, extra=3)
```

Error:

```text
TypeError: func() got an unexpected keyword argument 'extra'
```

With `**kwargs`, it becomes valid:

```python
def func(a, b, **kwargs):
    print(kwargs)

func(a=1, b=2, extra=3)
```

```text
kwargs = {'extra': 3}
```

---

# 20. Missing required arguments

Given:

```python
def func(a, b, *, c):
    pass
```

Invalid:

```python
func(1)
```

Missing:

```text
b -> required positional-or-keyword
c -> required keyword-only
```

You receive a `TypeError` describing the missing parameters.

Valid:

```python
func(1, 2, c=3)
```

---

# 21. `*iterable` unpacking at the call site

The call-site `*` expands an iterable into positional arguments.

```python
values = [1, 2, 3]

func(*values)
```

Equivalent to:

```python
func(1, 2, 3)
```

Multiple unpackings are allowed:

```python
first = [1, 2]
second = [3, 4]

func(*first, *second)
```

Equivalent to:

```python
func(1, 2, 3, 4)
```

You can mix regular positional values and unpacking:

```python
func(0, *first, 3)
```

Equivalent to:

```python
func(0, 1, 2, 3)
```

---

# 22. Weird exception: `*iterable` can appear after a keyword

Python allows this:

```python
def func(a, b):
    print(a, b)

func(b=20, *(10,))
```

Output:

```text
10 20
```

Although the textual order is:

```text
keyword first
starred positional second
```

Python processes the expanded positional value as a positional argument:

```text
10   -> a
b=20 -> b
```

However, this can create confusing collisions.

```python
func(a=10, *(20,))
```

The expanded `20` binds positionally to `a`, while `a=10` also tries to bind `a`.

Result:

```text
TypeError: func() got multiple values for argument 'a'
```

Legal does not mean good.

Prefer:

```python
func(*(10,), b=20)
```

Do not deliberately place `*iterable` after explicit keywords unless you have a very specific reason.

---

# 23. `**mapping` unpacking at the call site

`**mapping` expands key-value pairs into keyword arguments.

```python
options = {
    "learning_rate": 0.001,
    "epochs": 20,
}

train(**options)
```

Equivalent to:

```python
train(
    learning_rate=0.001,
    epochs=20,
)
```

The object must be a mapping with string keys.

Invalid:

```python
func(**{1: "value"})
```

Error:

```text
TypeError: keywords must be strings
```

---

# 24. Critical correction: duplicate keys across `**` do not “later win”

This is a common wrong claim.

Given:

```python
first = {"a": 1}
second = {"a": 2}
```

This function call fails:

```python
func(**first, **second)
```

It does **not** use `a=2`.

It raises:

```text
TypeError: func() got multiple values for keyword argument 'a'
```

Function calls forbid duplicate argument assignment.

However, dictionary construction behaves differently:

```python
merged = {**first, **second}
```

Result:

```python
{"a": 2}
```

Therefore:

```text
Function call:
    func(**d1, **d2)
    duplicate key -> TypeError

Dictionary construction:
    {**d1, **d2}
    later value wins
```

Do not confuse these two systems.

---

# 25. Duplicate explicit keyword plus `**mapping`

Invalid:

```python
options = {"epochs": 20}

train(epochs=10, **options)
```

`epochs` is supplied twice.

Result:

```text
TypeError: train() got multiple values for keyword argument 'epochs'
```

It does not silently override.

The same applies regardless of order:

```python
train(**options, epochs=10)
```

Still a duplicate and therefore an error.

---

# 26. Multiple `**` unpackings are allowed when keys are unique

```python
model_options = {
    "hidden_size": 128,
}

training_options = {
    "epochs": 20,
    "learning_rate": 0.001,
}

train(
    **model_options,
    **training_options,
)
```

This is valid because there are no duplicate keys.

---

# 27. `*` unpacking cannot follow `**` unpacking

Invalid:

```python
func(**options, *values)
```

Once keyword-mapping unpacking has begun, you cannot return to positional unpacking.

Error:

```text
SyntaxError: iterable argument unpacking follows keyword argument unpacking
```

Use:

```python
func(*values, **options)
```

An explicit keyword may appear after a `**mapping`:

```python
func(**options, verbose=True)
```

This is syntactically legal, provided it does not duplicate an existing key.

For clarity, the conventional form is still:

```python
func(verbose=True, **options)
```

But be careful about collisions.

---

# 28. Argument expressions and binding are separate stages

Consider:

```python
def func(a, b):
    print(a, b)

func(10, b=20)
```

There are conceptually two stages:

```text
Stage 1: evaluate argument expressions

10 -> integer object
20 -> integer object

Stage 2: bind objects to parameter slots

position 0 -> a
keyword b  -> b
```

A valid expression can still fail during binding:

```python
func(10, a=20)
```

Both values are evaluated, but binding detects that `a` receives two values.

---

# 29. Simplified CPython argument-binding algorithm

Suppose:

```python
def func(a, b, /, c, d=40, *args, e, f=60, **kwargs):
    pass
```

Call:

```python
func(10, 20, 30, 50, 70, e=80, extra=90)
```

Parameter slots:

```text
slot 0 -> a
slot 1 -> b
slot 2 -> c
slot 3 -> d
slot 4 -> e
slot 5 -> f
```

Simplified binding:

```text
Step 1: collect positional arguments

[10, 20, 30, 50, 70]

Step 2: fill positional slots left to right

10 -> a
20 -> b
30 -> c
50 -> d

Step 3: excess positional values go into *args

args = (70,)

Step 4: process keywords

e=80
    -> keyword-only slot e

extra=90
    -> no declared parameter named extra
    -> goes into **kwargs

Step 5: fill omitted optional parameters

f = 60

Step 6: verify required parameters

All required parameters supplied
```

Final state:

```text
a       = 10
b       = 20
c       = 30
d       = 50
args    = (70,)
e       = 80
f       = 60
kwargs  = {'extra': 90}
```

---

# 30. Full definition example with every rule

```python
def train(
    model,
    dataset,
    /,
    optimizer,
    epochs=10,
    *callbacks,
    batch_size,
    learning_rate=0.001,
    shuffle=True,
    **metadata,
):
    pass
```

Classification:

```text
model, dataset
    positional-only, required

optimizer
    positional-or-keyword, required

epochs
    positional-or-keyword, optional

callbacks
    extra positional arguments

batch_size
    keyword-only, required

learning_rate, shuffle
    keyword-only, optional

metadata
    extra keyword arguments
```

Valid call:

```python
train(
    model,
    dataset,
    optimizer,
    20,
    callback1,
    callback2,
    batch_size=64,
    learning_rate=0.0003,
    experiment="baseline",
)
```

Bindings:

```text
model         = model
dataset       = dataset
optimizer     = optimizer
epochs        = 20
callbacks     = (callback1, callback2)
batch_size    = 64
learning_rate = 0.0003
shuffle       = True
metadata      = {'experiment': 'baseline'}
```

---

# 31. Common invalid definitions

## Required positional after optional positional

```python
def func(a=1, b):
    pass
```

Invalid.

## Slash without parameters before it

```python
def func(/, a):
    pass
```

Invalid.

## Slash after `*`

```python
def func(*, a, /):
    pass
```

Invalid.

## Two `*args`

```python
def func(*args, *more):
    pass
```

Invalid.

## Bare `*` after `*args`

```python
def func(*args, *, option):
    pass
```

Invalid.

## Parameter after `**kwargs`

```python
def func(**kwargs, option):
    pass
```

Invalid.

## Duplicate parameter names

```python
def func(a, /, a):
    pass
```

Invalid.

---

# 32. Common invalid calls

Given:

```python
def func(a, b, /, c, *, d):
    pass
```

## Passing positional-only by keyword

```python
func(a=1, b=2, c=3, d=4)
```

Invalid.

## Passing keyword-only positionally

```python
func(1, 2, 3, 4)
```

Invalid.

## Missing required keyword-only parameter

```python
func(1, 2, 3)
```

Invalid because `d` is missing.

## Assigning the same parameter twice

```python
func(1, 2, 3, c=4, d=5)
```

Invalid because `c` gets both `3` and `4`.

## Unexpected keyword

```python
func(1, 2, 3, d=4, unknown=5)
```

Invalid because there is no `**kwargs`.

---

# 33. C/C++ comparison

C and C++ mainly use positional parameter binding:

```cpp
void func(int a, int b, int c);

func(1, 2, 3);
```

Binding:

```text
position 0 -> a
position 1 -> b
position 2 -> c
```

Python supports this but also adds named binding:

```python
func(a=1, b=2, c=3)
```

A Python signature can enforce several interfaces simultaneously:

```python
def func(a, /, b, *, c):
    pass
```

```text
a -> C/C++-style positional-only operand
b -> flexible Python parameter
c -> explicit named option
```

C++ usually requires a configuration struct or builder pattern to approximate keyword-only options.

---

# 34. Practical API-design rule

Use this pattern:

```text
Main objects/operands:
    positional

Configuration options:
    keyword-only

Unstable internal parameter names:
    positional-only

Variable extension data:
    *args or **kwargs, but only when genuinely needed
```

Good ML-style API:

```python
def evaluate(
    model,
    dataset,
    /,
    *,
    batch_size=32,
    device="cpu",
    return_predictions=False,
):
    pass
```

Readable call:

```python
evaluate(
    model,
    test_dataset,
    batch_size=64,
    device="cuda",
    return_predictions=True,
)
```

Bad version:

```python
evaluate(model, test_dataset, 64, "cuda", True)
```

The final three values are configuration, but their meanings are invisible.

---

# Final rule sheet

## Function definition

```text
positional-only
/
positional-or-keyword
*args or *
keyword-only
**kwargs
```

## Defaults

```text
Within all positionally bindable parameters:
    required before optional

Within keyword-only parameters:
    required and optional can appear in any order
```

## Function call

```text
Ordinary positional arguments before ordinary keywords

*iterable:
    expands to positional arguments

**mapping:
    expands to keyword arguments

Same parameter supplied twice:
    TypeError

Unknown positional values:
    *args or TypeError

Unknown keyword values:
    **kwargs or TypeError

Duplicate keys across ** mappings:
    TypeError, not override
```

The central mental model is:

```text
Definition determines available parameter slots and their rules.

Call creates a stream of positional values and named values.

Argument binding matches those values to slots.

Any missing, duplicate, forbidden or excess binding causes TypeError.
```