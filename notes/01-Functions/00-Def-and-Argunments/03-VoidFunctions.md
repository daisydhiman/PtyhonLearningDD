## Python Has No `void`

In C/C++, `void` is a type that means "nothing returned". Python has no such keyword. Instead, every function returns something. If you don't explicitly return a value, the function returns `None`. That is what "void function" means in Python -- a function whose return value is `None`, either explicitly or implicitly.

```python
def foo(): pass
def bar(): return
def baz(): return None

foo() is None   # True
bar() is None   # True
baz() is None   # True
```

All three are identical in behavior. The difference is only stylistic intent.

---

## None Is a Real Object

Unlike C's `void` which means literally nothing exists, Python's `None` is a real object. It has a type, it can be assigned, passed, stored, and compared.

```python
type(None)             # <class 'NoneType'>
x = None               # valid assignment
lst = [None, None]     # valid in collections
isinstance(None, type(None))  # True
```

`None` is a **singleton** -- there is exactly one `None` object in the entire interpreter. Always check with `is`, not `==`:

```python
foo() is None    # correct
foo() == None    # works but triggers style warnings -- use 'is'
```

---

## Type Annotation for Void Functions

```python
def update(x: int) -> None:
    data[x] += 1
```

`-> None` is the correct annotation for a void function. It is not enforced at runtime but type checkers (mypy, pyright) will flag violations:

```python
def foo() -> None:
    return 42    # mypy error: Return value expected 'None'
                 # No runtime error though -- Python doesn't care
```

---

## Properties of None

```python
bool(None)     # False  -- None is falsy
None == False  # False  -- None is NOT False
None == 0      # False  -- None is NOT 0
None is None   # True   -- singleton comparison

str(None)      # 'None' -- string "None", not empty string
int(None)      # TypeError
len(None)      # TypeError
None + 1       # TypeError
None > 0       # TypeError
```

**None in f-strings becomes the string `"None"`:**

```python
def process(): pass

print(f"Result: {process()}")    # "Result: None"  -- not empty, not crash
```

Silently prints the word "None" into your output. Common source of garbage in logs.

---

## Void Functions Exist for Side Effects

A void function does something -- modifies state, writes to disk, prints, updates a database. The return value is irrelevant because the point is the effect.

```python
def log(msg: str) -> None:
    with open("app.log", "a") as f:
        f.write(msg + "\n")

def clear_cache() -> None:
    _cache.clear()

def update_score(player, points) -> None:
    player.score += points
```

**Call them as statements. Never assign their return value.**

---

## Built-in Void Methods -- The Gotcha Minefield

Python's mutable container methods are void. They modify in place and return `None`. This trips up everyone coming from C++ where methods often return `*this` or the modified container.

```python
lst = [3, 1, 2]
lst.sort()        # void -- modifies lst in place
lst.reverse()     # void
lst.append(4)     # void
lst.extend([5])   # void
lst.insert(0, 0)  # void
lst.remove(1)     # void
lst.clear()       # void
lst.pop()         # NOT void -- returns the removed element

d = {}
d.update({"x": 1})   # void
d.clear()             # void
d.pop("x")            # NOT void -- returns value

s = {1, 2}
s.add(3)          # void
s.discard(1)      # void
s.remove(1)       # void
s.clear()         # void
s.pop()           # NOT void -- returns arbitrary element

import random
random.shuffle(lst)   # void -- modifies in place
```

---

## Gotchas

**1. The sort/shuffle assignment trap -- most common Python bug:**

```python
lst = [3, 1, 2]
lst = lst.sort()     # lst is now None
print(lst)           # None -- you destroyed the reference

# Correct:
lst.sort()           # call for side effect
print(lst)           # [1, 2, 3]

# If you need a new sorted list:
sorted_lst = sorted(lst)   # sorted() is NOT void, returns new list
```

```python
import random
shuffled = random.shuffle(lst)   # None -- same trap
random.shuffle(lst)              # correct
```

---

**2. Chaining void methods crashes:**

```python
lst.append(1).append(2)
# append(1) returns None
# then None.append(2) -> AttributeError: 'NoneType' has no attribute 'append'
```

This is why builder patterns explicitly `return self` -- Python's built-in types don't.

```python
# Correct:
lst.append(1)
lst.append(2)
# Or:
lst += [1, 2]
```

---

**3. `if result:` check on void function -- always False:**

```python
def update(key):
    cache[key] = compute(key)
    # no return

if update("x"):   # always False -- None is falsy
    print("updated")  # never runs
```

The check is pointless. Void functions signal success/failure via exceptions, not return values. If it returned without raising, it succeeded.

---

**4. `if result is not None` vs `if result` -- different behavior:**

```python
def find(lst, val):
    for x in lst:
        if x == val:
            return x
    # no return -- returns None if not found

result = find([0, False, "", []], 0)
if result:              # WRONG -- 0 is falsy, misses the match
    print("found")

if result is not None:  # CORRECT -- 0 is not None
    print("found")
```

Never use truthiness to check "did this function find/return something". Use `is not None`.

---

**5. Void function in list comprehension:**

```python
# This runs, but produces a useless list of Nones
useless = [lst.append(x) for x in range(5)]
# useless = [None, None, None, None, None]
# lst is modified but you have a garbage list

# Correct: use a loop for side effects
for x in range(5):
    lst.append(x)
```

Comprehensions are for building new collections from expressions. Side-effect functions have no place in them.

---

**6. `map()` with void functions:**

```python
list(map(print, [1, 2, 3]))
# prints 1, 2, 3 (side effect)
# returns [None, None, None] (useless)
```

Technically works but is a misuse of `map`. Use a loop.

---

**7. `print()` is void:**

```python
result = print("hello")   # prints "hello"
result is None            # True

# Classic beginner trap:
x = print(compute())      # x is None, not the computed value
if x:                     # always False
    pass
```

---

**8. `__init__` is always void -- returning anything raises TypeError:**

```python
class Foo:
    def __init__(self):
        self.x = 10
        return 42    # TypeError: __init__() should return None
```

`__init__` initializes the object. The object itself is returned by `__new__`. `__init__` must return `None`. Bare `return` is allowed, returning anything else is a TypeError at runtime.

---

**9. None propagates silently through chained operations:**

```python
class Processor:
    def step_one(self):
        self.data = transform(self.data)
        # forgot return self

p = Processor()
p.step_one().step_two()   # AttributeError: 'NoneType' has no attribute 'step_two'
```

Every method in a chain must `return self` for chaining to work. One missing `return self` anywhere breaks the entire chain with a confusing error.

---

**10. Void function as key function -- crashes:**

```python
def categorize(x):
    print(x)   # side effect, no return -- None

lst.sort(key=categorize)
# categorize returns None for every element
# comparing None < None -> TypeError in sort
```

Functions passed to `key=`, `sorted()`, `min()`, `max()`, `filter()` must return a comparable value. A void function returns `None`, which cannot be compared.

---

**11. None vs empty return in conditional branches:**

```python
def process(x):
    if x > 0:
        return x * 2
    elif x == 0:
        return 0
    # negative case forgotten -- returns None silently

result = process(-5)
result * 2    # TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

The crash is at the multiplication, not at the function call. Far from the actual bug.

---

## Correct Usage Patterns

**Call void functions as statements:**

```python
# Good
lst.sort()
cache.clear()
log("message")

# Bad
result = lst.sort()    # pointless, result is None
```

**After calling a void function, use the original object:**

```python
lst = [3, 1, 2]
lst.sort()             # modifies lst
process(lst)           # use lst, not the return value of sort
```

**Signal failure via exceptions, not return value:**

```python
def delete_user(user_id: int) -> None:
    if user_id not in db:
        raise KeyError(f"User {user_id} not found")
    del db[user_id]
    # no return needed -- if no exception, it worked
```

**Testing void functions -- test the side effect, not the return:**

```python
def test_sort():
    lst = [3, 1, 2]
    result = lst.sort()
    assert result is None        # confirm it's void
    assert lst == [1, 2, 3]     # test the actual effect
```

---

## Quick Reference

```
void in C/C++  -->  no return value, can't assign
void in Python -->  returns None, CAN assign (it's just None)

Three forms:
  return None   explicit, intent is clear
  return        early exit
  (nothing)     procedure, never meant to return

None properties:
  type(None) = NoneType
  bool(None) = False
  None is None = True    (singleton, always use 'is')
  None == False = False  (falsy but not equal)
  str(None) = 'None'     (the word, not empty string)

Void built-ins (return None):
  list:  sort, append, extend, insert, remove, reverse, clear
  dict:  update, clear, setdefault (returns value actually), popitem
  set:   add, discard, remove, clear, update
  other: print, random.shuffle, file.write, list.__iadd__ side

NOT void (return something):
  sorted(), list.pop(), dict.pop(), set.pop(), enumerate, zip
  list + list, list * n

Checking:
  if result is not None  -- correct for "did it return a value"
  if result              -- WRONG when 0/False/"" are valid returns
```