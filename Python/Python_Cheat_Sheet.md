# Python Cheat Sheet

## Basics

| Concept | Example |
|---|---|
| Variable assignment | `x = 10` |
| Multiple assignment | `a, b, c = 1, 2, 3` |
| Swap variables | `a, b = b, a` |
| Print | `print("Hello", x, sep=", ")` |
| Input | `name = input("Enter name: ")` |
| Comments | `# single line` |
| Multiline comment | `""" docstring / block """` |
| Type checking | `type(x)`, `isinstance(x, int)` |
| Type casting | `int()`, `float()`, `str()`, `bool()`, `list()` |

## Data Types

| Type | Example |
|---|---|
| `int` | `42`, `0xFF`, `0b1010`, `0o17` |
| `float` | `3.14`, `1e-3` |
| `complex` | `2 + 3j` |
| `bool` | `True`, `False` |
| `str` | `"hello"`, `'world'`, `"""multi"""` |
| `list` | `[1, 2, 3]` |
| `tuple` | `(1, 2, 3)` |
| `set` | `{1, 2, 3}` |
| `dict` | `{"a": 1, "b": 2}` |
| `NoneType` | `None` |

## Operators

### Arithmetic
| Operator | Description | Example |
|---|---|---|
| `+` `-` `*` `/` | Basic math | `7 / 2 → 3.5` |
| `//` | Floor division | `7 // 2 → 3` |
| `%` | Modulo | `7 % 2 → 1` |
| `**` | Exponent | `2 ** 10 → 1024` |

### Comparison
`==`, `!=`, `<`, `>`, `<=`, `>=`

### Logical
`and`, `or`, `not`

### Bitwise
`&` (AND), `|` (OR), `^` (XOR), `~` (NOT), `<<` (left shift), `>>` (right shift)

### Identity & Membership
`is`, `is not`, `in`, `not in`

### Assignment Shortcuts
`+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`, `&=`, `|=`, `^=`

### Walrus Operator (3.8+)
`if (n := len(data)) > 10:` — assign and use in one expression

## Strings

```python
s = "Hello, World!"
```

| Operation | Example | Result |
|---|---|---|
| Index | `s[0]` | `'H'` |
| Slice | `s[0:5]` | `'Hello'` |
| Negative index | `s[-1]` | `'!'` |
| Step slice | `s[::2]` | `'Hlo ol!'` |
| Reverse | `s[::-1]` | `'!dlroW ,olleH'` |
| Length | `len(s)` | `13` |
| Upper / Lower | `s.upper()`, `s.lower()` | |
| Strip whitespace | `s.strip()`, `s.lstrip()`, `s.rstrip()` | |
| Split | `s.split(", ")` | `['Hello', 'World!']` |
| Join | `", ".join(["a","b"])` | `'a, b'` |
| Replace | `s.replace("World", "Python")` | |
| Find | `s.find("World")` | `7` (-1 if not found) |
| Starts/Ends | `s.startswith("He")`, `s.endswith("!")` | |
| Count | `s.count("l")` | `3` |
| Format | `f"x = {x:.2f}"` | f-string |
| Format | `"x = {:.2f}".format(x)` | .format() |

### F-String Formatting
```python
f"{value:.2f}"      # 2 decimal places
f"{value:>10}"      # right-align, width 10
f"{value:0>5}"      # zero-padded, width 5
f"{value:,}"        # thousands separator
f"{value:%}"        # percentage
f"{value!r}"        # repr()
```

## Lists

```python
lst = [1, 2, 3, 4, 5]
```

| Operation | Example |
|---|---|
| Append | `lst.append(6)` |
| Insert | `lst.insert(0, 0)` |
| Extend | `lst.extend([7, 8])` |
| Remove (by value) | `lst.remove(3)` |
| Pop (by index) | `lst.pop()`, `lst.pop(0)` |
| Index | `lst.index(4)` |
| Count | `lst.count(2)` |
| Sort | `lst.sort()`, `lst.sort(reverse=True)` |
| Sort (new list) | `sorted(lst, key=func)` |
| Reverse | `lst.reverse()` |
| Copy | `lst.copy()` or `lst[:]` |
| Clear | `lst.clear()` |
| Slice | `lst[1:3]`, `lst[::2]` |
| List comprehension | `[x**2 for x in range(10)]` |
| Filtered | `[x for x in lst if x > 2]` |
| Nested | `[x*y for x in A for y in B]` |
| Unpack | `a, *rest, z = lst` |
| Flatten | `[x for sub in nested for x in sub]` |
| Zip | `list(zip(lst1, lst2))` |
| Enumerate | `for i, v in enumerate(lst):` |

## Tuples

```python
t = (1, 2, 3)
```

- Immutable — cannot modify after creation
- `t.count(val)`, `t.index(val)`
- Packing/unpacking: `a, b, c = t`
- Single-element tuple: `t = (1,)` (note the comma)
- Named tuples: `from collections import namedtuple`

## Dictionaries

```python
d = {"name": "Alice", "age": 30}
```

| Operation | Example |
|---|---|
| Access | `d["name"]` or `d.get("name", default)` |
| Set | `d["email"] = "a@b.com"` |
| Delete | `del d["age"]` or `d.pop("age")` |
| Keys | `d.keys()` |
| Values | `d.values()` |
| Items | `d.items()` |
| Check key | `"name" in d` |
| Update/merge | `d.update({"age": 31})` |
| Comprehension | `{k: v for k, v in items}` |
| setdefault | `d.setdefault("key", [])` |
| Merge (3.9+) | `d1 | d2` |

## Sets

```python
s = {1, 2, 3}
```

| Operation | Example |
|---|---|
| Add | `s.add(4)` |
| Remove | `s.remove(2)` (KeyError if missing) |
| Discard | `s.discard(2)` (no error) |
| Union | `s1 | s2` or `s1.union(s2)` |
| Intersection | `s1 & s2` |
| Difference | `s1 - s2` |
| Symmetric diff | `s1 ^ s2` |
| Subset/Superset | `s1 <= s2`, `s1 >= s2` |
| Comprehension | `{x**2 for x in range(10)}` |

## Control Flow

### Conditionals
```python
if condition:
    ...
elif other:
    ...
else:
    ...
```

### Ternary
```python
result = "yes" if condition else "no"
```

### Match-Case (3.10+)
```python
match command:
    case "start":
        ...
    case "stop" | "quit":
        ...
    case _:
        ...  # default
```

### Loops
```python
for item in iterable:       # for loop
    if skip: continue
    if done: break
else:                        # runs if no break

while condition:             # while loop
    ...
```

### Useful Loop Patterns
```python
for i in range(10):                    # 0–9
for i in range(2, 10, 2):             # 2, 4, 6, 8
for i, val in enumerate(lst):         # index + value
for a, b in zip(lst1, lst2):          # parallel iteration
for key, val in d.items():            # dict iteration
for x in reversed(lst):              # reverse
from itertools import product, combinations, permutations
```

## Functions

```python
def greet(name, greeting="Hello"):
    """Docstring."""
    return f"{greeting}, {name}!"

# Lambda
square = lambda x: x ** 2

# *args and **kwargs
def func(*args, **kwargs):
    ...

# Type hints
def add(a: int, b: int) -> int:
    return a + b

# Decorator
def decorator(func):
    def wrapper(*args, **kwargs):
        ...
        return func(*args, **kwargs)
    return wrapper

@decorator
def my_function():
    ...
```

### Built-in Functions (Selection)
`len()`, `range()`, `enumerate()`, `zip()`, `map()`, `filter()`, `sorted()`, `reversed()`, `sum()`, `min()`, `max()`, `abs()`, `round()`, `any()`, `all()`, `isinstance()`, `hasattr()`, `getattr()`, `setattr()`, `id()`, `hash()`, `callable()`, `dir()`, `vars()`, `help()`, `open()`, `print()`, `input()`, `iter()`, `next()`

## Classes

```python
class Animal:
    species_count = 0               # class variable

    def __init__(self, name: str):
        self.name = name            # instance variable
        Animal.species_count += 1

    def speak(self) -> str:
        return "..."

    def __repr__(self):
        return f"Animal({self.name!r})"

    @classmethod
    def get_count(cls):
        return cls.species_count

    @staticmethod
    def is_animal(obj):
        return isinstance(obj, Animal)

    @property
    def upper_name(self):
        return self.name.upper()

# Inheritance
class Dog(Animal):
    def speak(self):
        return "Woof!"

# Dataclasses (3.7+)
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float
    z: float = 0.0
```

### Common Dunder Methods
`__init__`, `__repr__`, `__str__`, `__len__`, `__getitem__`, `__setitem__`, `__iter__`, `__next__`, `__eq__`, `__lt__`, `__hash__`, `__call__`, `__enter__`, `__exit__`, `__add__`, `__contains__`

## Error Handling

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error: {e}")
except (TypeError, ValueError):
    ...
except Exception as e:
    ...  # catch-all
else:
    ...  # runs if no exception
finally:
    ...  # always runs

# Raise
raise ValueError("Invalid input")

# Custom exception
class MyError(Exception):
    pass

# Assert
assert x > 0, "x must be positive"
```

## File I/O

```python
# Read
with open("file.txt", "r") as f:
    content = f.read()          # entire file
    lines = f.readlines()       # list of lines

# Write
with open("file.txt", "w") as f:
    f.write("Hello\n")

# Append
with open("file.txt", "a") as f:
    f.write("More\n")

# Read line by line (memory efficient)
with open("file.txt") as f:
    for line in f:
        print(line.strip())

# JSON
import json
data = json.loads(json_string)
json_string = json.dumps(data, indent=2)
with open("data.json") as f:
    data = json.load(f)

# CSV
import csv
with open("data.csv") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)

# pathlib (modern)
from pathlib import Path
p = Path("folder/file.txt")
p.read_text()
p.write_text("content")
p.exists(), p.is_file(), p.is_dir()
p.parent, p.stem, p.suffix
list(Path(".").glob("*.py"))
```

## Comprehensions & Generators

```python
# List comprehension
squares = [x**2 for x in range(10)]

# Dict comprehension
d = {k: v for k, v in zip(keys, values)}

# Set comprehension
unique = {x % 5 for x in range(20)}

# Generator expression (lazy, memory-efficient)
gen = (x**2 for x in range(10))

# Generator function
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b
```

## Common Standard Library Modules

| Module | Use |
|---|---|
| `os` | OS interface, env vars, paths |
| `sys` | System-specific params, `sys.argv` |
| `pathlib` | Object-oriented file paths |
| `math` | `sqrt`, `pi`, `e`, `ceil`, `floor`, `log` |
| `random` | `randint`, `choice`, `shuffle`, `sample` |
| `datetime` | Dates, times, timedeltas |
| `collections` | `Counter`, `defaultdict`, `deque`, `namedtuple`, `OrderedDict` |
| `itertools` | `chain`, `product`, `combinations`, `permutations`, `groupby` |
| `functools` | `lru_cache`, `partial`, `reduce` |
| `re` | Regular expressions |
| `json` | JSON encode/decode |
| `csv` | CSV read/write |
| `copy` | `copy()`, `deepcopy()` |
| `typing` | Type hints: `List`, `Dict`, `Optional`, `Union`, `Tuple` |
| `dataclasses` | `@dataclass` decorator |
| `enum` | Enumerations |
| `logging` | Logging framework |
| `unittest` | Unit testing |
| `argparse` | CLI argument parsing |
| `subprocess` | Run external commands |
| `threading` | Thread-based parallelism |
| `multiprocessing` | Process-based parallelism |
| `asyncio` | Async/await concurrency |
| `http.server` | Simple HTTP server |
| `urllib` | URL handling |
| `sqlite3` | SQLite database |
| `pickle` | Object serialization |
| `hashlib` | Hashing: `md5`, `sha256` |

## Popular Third-Party Libraries

| Library | Use |
|---|---|
| `numpy` | Numerical arrays, linear algebra |
| `pandas` | DataFrames, data analysis |
| `matplotlib` | Plotting and visualization |
| `scipy` | Scientific computing |
| `scikit-learn` | Machine learning |
| `requests` | HTTP requests |
| `flask` / `fastapi` | Web frameworks |
| `django` | Full-stack web framework |
| `sqlalchemy` | Database ORM |
| `pytest` | Testing framework |
| `black` / `ruff` | Code formatting / linting |
| `pydantic` | Data validation |
| `pillow` | Image processing |
| `beautifulsoup4` | HTML/XML parsing |
| `selenium` | Browser automation |

## Virtual Environments & Packages

```bash
# Create venv
python -m venv myenv

# Activate
source myenv/bin/activate       # Linux/Mac
myenv\Scripts\activate          # Windows

# Deactivate
deactivate

# Install packages
pip install package_name
pip install -r requirements.txt

# Freeze dependencies
pip freeze > requirements.txt
```

## Useful One-Liners & Patterns

```python
# Flatten a list
flat = [x for sub in nested for x in sub]

# Count occurrences
from collections import Counter
counts = Counter(lst)

# Dictionary from two lists
d = dict(zip(keys, values))

# Remove duplicates preserving order
seen = set()
unique = [x for x in lst if x not in seen and not seen.add(x)]

# Chained comparison
if 0 < x < 100:

# Multiple return values
def stats(data):
    return min(data), max(data), sum(data)/len(data)

lo, hi, avg = stats(data)

# Defaultdict for grouping
from collections import defaultdict
groups = defaultdict(list)
for item in data:
    groups[item.category].append(item)

# Context manager
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.time()
    yield
    print(f"Elapsed: {time.time() - start:.2f}s")

with timer():
    do_work()
```

## Async/Await

```python
import asyncio

async def fetch_data(url):
    await asyncio.sleep(1)   # simulate I/O
    return "data"

async def main():
    results = await asyncio.gather(
        fetch_data("url1"),
        fetch_data("url2"),
    )

asyncio.run(main())
```

## Quick Reference: Common Gotchas

| Gotcha | Explanation |
|---|---|
| Mutable default args | `def f(lst=[])` — shared across calls. Use `None` instead. |
| `is` vs `==` | `is` checks identity, `==` checks equality |
| Shallow vs deep copy | `lst.copy()` is shallow; use `copy.deepcopy()` for nested |
| Integer caching | `a is b` may be `True` for small ints (-5 to 256) |
| Late binding closures | Lambdas in loops capture variable, not value |
| `dict` ordering | Insertion-ordered since 3.7+ |
| Global variables | Use `global x` or `nonlocal x` to modify outer scope |
| String immutability | Strings can't be modified in-place |
| Floating point | `0.1 + 0.2 != 0.3` — use `math.isclose()` |

---

*Applies to Python 3.7+. Some features require later versions as noted.*
