# 05 Python

> **Python is your primary interview language at APPHOX. Master it completely.**

---

## Table of Contents

- [Variables & Data Types](#variables--data-types)
- [Operators](#operators)
- [Strings](#strings)
- [Lists](#lists)
- [Tuples](#tuples)
- [Sets](#sets)
- [Dictionaries](#dictionaries)
- [Control Flow](#control-flow)
- [Functions](#functions)
- [Lambda, Map, Filter, Reduce](#lambda-map-filter-reduce)
- [Comprehensions](#comprehensions)
- [Modules & Packages](#modules--packages)
- [Exception Handling](#exception-handling)
- [File Handling](#file-handling)
- [Generators & Iterators](#generators--iterators)
- [Decorators](#decorators)
- [Context Managers](#context-managers)
- [Virtual Environment & PIP](#virtual-environment--pip)
- [Async Basics](#async-basics)
- [Threading Basics](#threading-basics)
- [Multiprocessing Basics](#multiprocessing-basics)
- [Regex](#regex)
- [JSON in Python](#json-in-python)
- [Best Practices](#best-practices)
- [Interview Questions](#interview-questions)
- [Coding Questions](#coding-questions)
- [Output Questions](#output-questions)
- [Debugging Questions](#debugging-questions)
- [Scenario Questions](#scenario-questions)

---

## Variables & Data Types

### Definition
Variables are containers for storing data. Data types define what kind of data a variable holds.

### Simple Explanation
Think of variables as labeled boxes. The label is the variable name, and the box holds the value. The type of box determines what you can put inside.

### Technical Explanation
Python is **dynamically typed** — you don't need to declare the type. The interpreter infers it at runtime. Python is also **strongly typed** — it won't silently convert types.

```python
# Dynamic typing
name = "Alice"    # str
age = 25          # int
height = 5.6      # float
is_student = True # bool

# Type checking
print(type(name))     # <class 'str'>
print(type(age))      # <class 'int'>

# Type conversion
age_str = str(age)    # "25"
age_int = int("25")   # 25
```

### Mutable vs Immutable

| Type | Mutable | Example |
|------|---------|---------|
| int | No | `x = 5; x = 6` (new object) |
| float | No | `y = 3.14` |
| str | No | `s = "hello"` |
| list | Yes | `lst = [1,2]; lst[0] = 99` |
| tuple | No | `t = (1,2)` |
| dict | Yes | `d = {"a":1}; d["b"] = 2` |
| set | Yes | `s = {1,2}; s.add(3)` |

### Real-world Example
```python
# In an ERP system like Equidae 360:
horse_name = "Thunder"        # str
horse_age = 7                  # int
horse_weight = 540.5           # float
vaccinations = ["Flu", "Tetanus"]  # list
is_vaccinated = True           # bool
```

### Common Mistakes
```python
# MISTAKE: Using mutable default argument
def add_item(item, lst=[]):  # BAD: shared across calls
    lst.append(item)
    return lst

# CORRECT:
def add_item(item, lst=None):
    if lst is None:
        lst = []
    lst.append(item)
    return lst

# MISTAKE: Confusing == and is
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)  # True (same value)
print(a is b)  # False (different objects)
```

### Interview Tips
- Know the difference between mutable and immutable types
- Understand that integers are objects in Python (unlike C/Java)
- Remember: `is` checks identity, `==` checks equality

---

## Operators

### Definition
Operators are symbols that perform operations on values and variables.

### Categories

| Category | Operators | Example |
|----------|-----------|---------|
| Arithmetic | `+ - * / // % **` | `5 // 2 = 2` |
| Comparison | `== != < > <= >=` | `5 > 3 = True` |
| Logical | `and or not` | `True and False = False` |
| Assignment | `= += -= *=` | `x += 5` |
| Identity | `is is not` | `x is None` |
| Membership | `in not in` | `"a" in "apple"` |
| Bitwise | `& \| ^ ~ << >>` | `5 & 3 = 1` |

### Common Pitfalls
```python
# Division behavior
print(5 / 2)   # 2.5  (float division)
print(5 // 2)  # 2    (integer division)

# Chained comparison (Python-specific)
print(1 < 3 < 5)   # True (evaluated as 1 < 3 and 3 < 5)

# Logical operators short-circuit
def get_value():
    print("called")
    return True

result = False and get_value()  # get_value() NOT called
```

---

## Strings

### Definition
Strings are sequences of characters enclosed in quotes.

### Simple Explanation
Think of a string as a necklace of beads (characters) strung together in order.

### Technical Explanation
Strings are **immutable** sequences of Unicode characters. Python 3 strings are Unicode by default.

```python
# Creating strings
s1 = "hello"
s2 = 'world'
s3 = """multi line
string"""
s4 = f"hello {s2}"   # f-string (Python 3.6+)

# Common operations
s = "  Hello, World!  "
print(len(s))                 # 17
print(s.lower())              # "  hello, world!  "
print(s.strip())              # "Hello, World!"
print(s.split(","))           # ["  Hello", " World!  "]
print(", ".join(["a", "b"]))  # "a, b"
print(s.find("World"))        # 9
print(s.replace("World", "Python"))  # "  Hello, Python!  "
print(s[2:7])                 # "Hello"
print("Hello" in s)           # True
```

### Real-world Example
```python
# Processing user input in an API
def validate_email(email):
    if "@" not in email or "." not in email:
        return False
    username, domain = email.split("@")
    return len(username) > 0 and "." in domain

def format_horse_name(name):
    return name.strip().title()
```

### Common Mistakes
```python
# MISTAKE: Trying to modify string in place
s = "hello"
# s[0] = "H"  # TypeError!

# CORRECT:
s = "H" + s[1:]

# MISTAKE: String concatenation in loops (slow)
result = ""
for item in items:
    result += item + ","  # BAD: creates new string each iteration

# CORRECT:
result = ",".join(items)
```

### Interview Tips
- Strings are immutable — any "modification" creates a new string
- F-strings are preferred over `%` formatting and `.format()`
- `join()` is faster than `+` for concatenating many strings

---

## Lists

### Definition
Lists are ordered, mutable sequences that can hold items of any type.

### Simple Explanation
A list is like a to-do list — you can add items, remove items, reorder them, and access any item by its position.

```python
# Creating lists
fruits = ["apple", "banana", "cherry"]
mixed = [1, "hello", 3.14, True]
nested = [[1, 2], [3, 4]]
empty = []
numbers = list(range(5))  # [0, 1, 2, 3, 4]

# Accessing
print(fruits[0])      # "apple"
print(fruits[-1])     # "cherry"
print(fruits[1:3])    # ["banana", "cherry"]

# Modifying
fruits.append("date")      # Add to end
fruits.insert(1, "grape")  # Insert at index
fruits.remove("banana")    # Remove by value
popped = fruits.pop()      # Remove and return last
del fruits[0]              # Delete by index

# Useful methods
numbers = [3, 1, 4, 1, 5]
numbers.sort()             # [1, 1, 3, 4, 5]
numbers.reverse()          # [5, 4, 3, 1, 1]
print(len(numbers))        # 5
print(3 in numbers)        # True
```

### List Internals
Lists are **dynamic arrays**. They store pointers to objects. Access is O(1), append is amortized O(1), insert/delete in middle is O(n).

### Real-world Example
```python
# Processing API responses
users = [
    {"id": 1, "name": "Alice"},
    {"id": 2, "name": "Bob"},
    {"id": 3, "name": "Charlie"}
]

# Filter active users
active_users = [u for u in users if u.get("active", False)]

# Sort by name
users.sort(key=lambda u: u["name"])

# Batch processing
def process_batch(items, batch_size=100):
    for i in range(0, len(items), batch_size):
        yield items[i:i + batch_size]
```

### Common Mistakes
```python
# MISTAKE: Modifying list while iterating
numbers = [1, 2, 3, 4, 5]
for n in numbers:
    if n % 2 == 0:
        numbers.remove(n)  # BAD: skips elements!

# CORRECT:
numbers = [n for n in numbers if n % 2 != 0]

# MISTAKE: Shallow copy confusion
original = [[1, 2], [3, 4]]
shallow = original[:]      # Creates new list, but inner lists are shared
shallow[0][0] = 99
print(original[0][0])      # 99! Changed original too!

# Use deepcopy for nested structures
from copy import deepcopy
deep = deepcopy(original)
```

---

## Tuples

### Definition
Tuples are ordered, **immutable** sequences.

### Simple Explanation
A tuple is like a sealed envelope — once you put things inside, you can't change them.

```python
# Creating tuples
point = (3, 4)
single = (1,)     # Note: comma required!
empty = ()
unpack = 1, 2, 3  # Tuple packing

# Accessing (same as list)
print(point[0])   # 3

# Unpacking
x, y = point
print(x, y)       # 3 4

# Use case: returning multiple values
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([3, 1, 4, 1, 5])
```

### Why Use Tuples?

| Reason | Explanation |
|--------|-------------|
| Immutability | Safe for data that shouldn't change |
| Hashable | Can be used as dictionary keys |
| Performance | Slightly faster than lists |
| Unpacking | Elegant multiple assignment |

### Real-world Example
```python
# Database record (immutable by design)
def get_user(user_id):
    # Returns tuple (id, name, email)
    return (user_id, "Alice", "alice@example.com")

# Dictionary with tuple keys
location_cache = {
    (40.7128, -74.0060): "New York",
    (51.5074, -0.1278): "London"
}
```

---

## Sets

### Definition
Sets are **unordered** collections of **unique** elements.

### Simple Explanation
A set is like a bag of marbles — each marble is unique, and the bag has no particular order.

```python
# Creating sets
s1 = {1, 2, 3, 3, 2}    # {1, 2, 3} (duplicates removed)
s2 = set([1, 2, 2, 3])  # {1, 2, 3}
empty = set()            # {} creates an empty dict!

# Operations
s1.add(4)
s1.remove(2)
print(3 in s1)  # True - O(1) lookup!

# Set operations
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
print(a | b)  # Union:     {1,2,3,4,5,6}
print(a & b)  # Intersection: {3,4}
print(a - b)  # Difference:   {1,2}
print(a ^ b)  # Symmetric diff: {1,2,5,6}
```

### Real-world Example
```python
# Finding unique visitors
def track_unique_visitors(logs):
    visitors = set()
    for log in logs:
        visitors.add(log["user_id"])
    return visitors

# Finding common elements
def common_friends(user1_friends, user2_friends):
    return user1_friends & user2_friends

# Removing duplicates while preserving order
def unique_preserve_order(items):
    seen = set()
    result = []
    for item in items:
        if item not in seen:
            seen.add(item)
            result.append(item)
    return result
```

---

## Dictionaries

### Definition
Dictionaries store **key-value pairs** with O(1) lookup by key.

### Simple Explanation
A dictionary is like a real dictionary — you look up a word (key) to find its definition (value).

```python
# Creating dictionaries
user = {"name": "Alice", "age": 25, "email": "alice@example.com"}
empty = {}
numbers = dict(a=1, b=2, c=3)  # Keys become strings!

# Accessing
print(user["name"])        # "Alice" (raises KeyError if missing)
print(user.get("phone"))   # None (safe access)
print(user.get("phone", "N/A"))  # "N/A" (with default)

# Modifying
user["age"] = 26           # Update
user["phone"] = "123-456"  # Add new
del user["phone"]          # Remove
popped = user.pop("age")   # Remove and return

# Iterating
for key in user:
    print(key, user[key])

for key, value in user.items():
    print(f"{key}: {value}")

for value in user.values():
    print(value)

# Dictionary methods
print(list(user.keys()))    # ["name", "email"]
print(list(user.values()))  # ["Alice", "alice@example.com"]
print(list(user.items()))   # [("name", "Alice"), ("email", "alice@example.com")]
```

### Dict Internals
Python dictionaries are **hash tables**. Keys must be **hashable** (immutable). As of Python 3.7, dictionaries maintain **insertion order**.

### Real-world Example
```python
# API response handling
response = {
    "status": "success",
    "data": {
        "user": {
            "id": 1,
            "name": "Alice",
            "roles": ["admin", "editor"]
        },
        "metadata": {
            "page": 1,
            "total": 100
        }
    }
}

# Safe nested access
def get_user_role(response):
    try:
        return response["data"]["user"]["roles"]
    except KeyError:
        return []

# Default dict example
from collections import defaultdict

def group_by_department(employees):
    dept_groups = defaultdict(list)
    for emp in employees:
        dept_groups[emp["department"]].append(emp["name"])
    return dict(dept_groups)
```

### Common Mistakes
```python
# MISTAKE: Using mutable keys
# d = {[1, 2]: "value"}  # TypeError: unhashable type: 'list'

# MISTAKE: Modifying dict while iterating
user = {"name": "Alice", "age": 25, "email": "a@b.com"}
# for key in user:
#     if key == "age":
#         del user[key]  # RuntimeError: dictionary changed size during iteration!

# CORRECT:
for key in list(user.keys()):
    if key == "age":
        del user[key]
```

---

## Control Flow

### Conditional Statements

```python
# if-elif-else
def get_grade(score):
    if score >= 90:
        return "A"
    elif score >= 80:
        return "B"
    elif score >= 70:
        return "C"
    elif score >= 60:
        return "D"
    else:
        return "F"

# Ternary operator
status = "adult" if age >= 18 else "minor"

# Truthiness (Python-specific)
# False: 0, 0.0, "", [], {}, (), None, False
# Everything else is True
if not some_list:  # Better than: if len(some_list) == 0:
    print("Empty list!")
```

### Loops

```python
# For loop
for i in range(5):      # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 10, 3):  # 2, 5, 8
    print(i)

for index, value in enumerate(["a", "b", "c"]):
    print(f"{index}: {value}")

for key, value in dictionary.items():
    print(f"{key}: {value}")

# While loop
count = 0
while count < 5:
    print(count)
    count += 1

# Break, Continue, Else
for i in range(10):
    if i == 3:
        continue    # Skip 3
    if i == 7:
        break       # Stop at 7
    print(i)
else:
    print("Loop completed")  # Only runs if no break
```

---

## Functions

### Definition
Functions are reusable blocks of code that perform a specific task.

```python
# Basic function
def greet(name):
    return f"Hello, {name}!"

# Default arguments
def create_user(name, age=18, active=True):
    return {"name": name, "age": age, "active": active}

# Keyword arguments
user = create_user(age=25, name="Alice")

# *args (variable positional arguments)
def sum_all(*args):
    return sum(args)

print(sum_all(1, 2, 3, 4))  # 10

# **kwargs (variable keyword arguments)
def print_config(**kwargs):
    for key, value in kwargs.items():
        print(f"{key} = {value}")

print_config(host="localhost", port=8080, debug=True)

# Mixed
def complex_func(a, b, *args, option=True, **kwargs):
    pass

# Type hints (Python 3.5+)
def calculate_total(price: float, quantity: int, discount: float = 0.0) -> float:
    total = price * quantity
    return total * (1 - discount)

# Docstrings
def fetch_user(user_id: int) -> dict:
    """Fetch user by ID from database.
    
    Args:
        user_id: The user's unique identifier
        
    Returns:
        User dictionary with id, name, email
        
    Raises:
        ValueError: If user not found
    """
    pass
```

### Scope & Closures

```python
# LEGB rule: Local -> Enclosing -> Global -> Built-in
x = "global"

def outer():
    x = "enclosing"
    
    def inner():
        x = "local"
        print(x)
    
    inner()
    print(x)

outer()  # "local" then "enclosing"
print(x)  # "global"

# Modifying outer scope
def counter():
    count = 0
    def increment():
        nonlocal count  # Needed to modify enclosing scope
        count += 1
        return count
    return increment

c = counter()
print(c())  # 1
print(c())  # 2
```

### Real-world Example
```python
# API endpoint handler pattern
from typing import Optional, List, Dict

def get_employees(
    department: Optional[str] = None,
    min_salary: Optional[float] = None,
    sort_by: str = "name",
    limit: int = 100
) -> List[Dict]:
    """Fetch employees with optional filters."""
    query = "SELECT * FROM employees WHERE 1=1"
    params = []
    
    if department:
        query += " AND department = ?"
        params.append(department)
    if min_salary:
        query += " AND salary >= ?"
        params.append(min_salary)
    
    query += f" ORDER BY {sort_by} LIMIT ?"
    params.append(limit)
    
    return db.execute(query, params)
```

---

## Lambda, Map, Filter, Reduce

### Lambda
Small anonymous functions defined in a single line.

```python
# Syntax: lambda arguments: expression
square = lambda x: x ** 2
print(square(5))  # 25

# Sorting with lambda
users = [{"name": "Alice", "age": 25}, {"name": "Bob", "age": 20}]
users.sort(key=lambda u: u["age"])

# Conditional lambda
status = lambda age: "adult" if age >= 18 else "minor"
```

### Map
Apply a function to every item in an iterable.

```python
# map(function, iterable)
numbers = [1, 2, 3, 4]
squared = list(map(lambda x: x ** 2, numbers))  # [1, 4, 9, 16]

# Multiple iterables
a = [1, 2, 3]
b = [4, 5, 6]
summed = list(map(lambda x, y: x + y, a, b))  # [5, 7, 9]
```

### Filter
Keep items where the function returns True.

```python
# filter(function, iterable)
numbers = [1, 2, 3, 4, 5, 6]
evens = list(filter(lambda x: x % 2 == 0, numbers))  # [2, 4, 6]

# Filter with None removes falsy values
data = [0, 1, "", "hello", None, [], [1]]
clean = list(filter(None, data))  # [1, "hello", [1]]
```

### Reduce
Accumulate items into a single value.

```python
from functools import reduce

# reduce(function, iterable[, initializer])
numbers = [1, 2, 3, 4]
total = reduce(lambda a, b: a + b, numbers)  # 10
product = reduce(lambda a, b: a * b, numbers)  # 24

# With initializer
total = reduce(lambda a, b: a + b, numbers, 100)  # 110
```

### Interview Tip
**When to use each:**

- **Map**: Transform every element (same length output)
- **Filter**: Select specific elements (shorter output)
- **Reduce**: Combine into single value (one output)
- **Lambda**: Quick inline function (one expression only)

---

## Comprehensions

### Definition
Comprehensions provide a concise way to create sequences.

### List Comprehension

```python
# [expression for item in iterable if condition]

# Basic
squares = [x ** 2 for x in range(10)]

# With condition
evens = [x for x in range(20) if x % 2 == 0]

# Nested
matrix = [[i * j for j in range(3)] for i in range(3)]

# Flatten
flat = [item for sublist in matrix for item in sublist]

# With else (order changes!)
result = ["even" if x % 2 == 0 else "odd" for x in range(5)]
```

### Dict Comprehension

```python
# {key: value for item in iterable}
squares = {x: x ** 2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# Filter
active_users = {u["id"]: u["name"] for u in users if u["active"]}

# Transform
swapped = {v: k for k, v in original.items()}
```

### Set Comprehension

```python
# {expression for item in iterable}
unique_lengths = {len(word) for word in ["hello", "world", "hi", "python"]}
# {2, 5}  (duplicates removed automatically)
```

### Generator Expression

```python
# (expression for item in iterable) - lazy evaluation
total = sum(x ** 2 for x in range(1000000))  # Memory efficient!
```

### Performance Comparison

```python
# List comprehension vs loop
# Loop (slower)
result = []
for i in range(1000):
    if i % 2 == 0:
        result.append(i ** 2)

# Comprehension (faster, cleaner)
result = [i ** 2 for i in range(1000) if i % 2 == 0]
```

### When NOT to use Comprehension

```python
# BAD: Complex logic
result = [
    complex_function(x)
    for x in data
    if some_condition(x)
    and another_check(x)
    and yet_another(x)
]

# BETTER: Use a generator or loop
def process_data(data):
    for x in data:
        if all_conditions_met(x):
            yield complex_function(x)

result = list(process_data(data))
```

---

## Modules & Packages

### Modules
A module is simply a `.py` file containing Python code.

```python
# mymodule.py
def greet(name):
    return f"Hello, {name}!"

PI = 3.14159

# main.py
import mymodule
print(mymodule.greet("Alice"))
print(mymodule.PI)

# Selective import
from mymodule import greet, PI

# Alias
import mymodule as mm
```

### Packages
A package is a directory containing `__init__.py` and module files.

```
mypackage/
    __init__.py
    utils.py
    models.py
    api/
        __init__.py
        routes.py
```

```python
# Import from package
from mypackage import utils
from mypackage.api.routes import get_user

# __init__.py can expose specific names
# __init__.py:
from .utils import format_date
from .models import User

# Now import directly from package
from mypackage import format_date, User
```

### Common Built-in Modules

| Module | Use Case |
|--------|----------|
| `os` | OS interaction, file paths |
| `sys` | System parameters, Python runtime |
| `json` | JSON parsing |
| `re` | Regular expressions |
| `datetime` | Date and time handling |
| `math` | Mathematical functions |
| `random` | Random number generation |
| `collections` | Advanced data structures |
| `itertools` | Iterator tools |
| `functools` | Higher-order functions |
| `pathlib` | Object-oriented file paths |

### Real-world Example
```python
# api_service/
#    __init__.py
#    client.py
#    models.py
#    utils.py
#    exceptions.py

from api_service import APIClient, APIError, UserResponse

client = APIClient(base_url="https://api.apphox.com", api_key="...")
try:
    users = client.get_users(limit=100)
except APIError as e:
    print(f"API Error: {e.status_code} - {e.message}")
```

---

## Exception Handling

### Definition
Exception handling allows you to gracefully manage errors at runtime.

```python
# Basic try-except
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero!")

# Multiple exceptions
try:
    data = json.loads(user_input)
    value = data["key"]
except json.JSONDecodeError:
    print("Invalid JSON")
except KeyError:
    print("Key not found")
except Exception as e:
    print(f"Unexpected error: {e}")

# Try-except-else-finally
try:
    file = open("data.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found")
else:
    print(f"Read {len(content)} characters")  # Runs if no exception
finally:
    file.close()  # ALWAYS runs

# Raising exceptions
def get_user(user_id):
    if not isinstance(user_id, int):
        raise TypeError("user_id must be an integer")
    if user_id <= 0:
        raise ValueError("user_id must be positive")
    # ... fetch user
    
# Custom exceptions
class APIError(Exception):
    def __init__(self, status_code, message):
        self.status_code = status_code
        self.message = message
        super().__init__(f"API Error {status_code}: {message}")
```

### Best Practices

```python
# GOOD: Specific exceptions
try:
    user = get_user(user_id)
except ValueError as e:
    log_error(e)
    return {"error": str(e)}, 400

# BAD: Bare except
try:
    risky_operation()
except:  # Catches everything, including SystemExit!
    pass

# BETTER: Catch specific
try:
    risky_operation()
except Exception as e:  # At least catch Exception base class
    log_error(e)
    raise  # Re-raise if can't handle

# Context manager for resources
with open("file.txt", "r") as file:
    content = file.read()
# File automatically closed even if error occurs
```

### Real-world Example
```python
def fetch_equine_data(horse_id: str) -> dict:
    """Fetch horse data from Equidae 360 API."""
    try:
        response = api_client.get(f"/api/v1/horses/{horse_id}")
        response.raise_for_status()  # Raises HTTPError for 4xx/5xx
    except HTTPError as e:
        if e.response.status_code == 404:
            raise APIError(404, f"Horse {horse_id} not found")
        elif e.response.status_code == 429:
            raise APIError(429, "Rate limit exceeded. Retry later.")
        raise
    except ConnectionError:
        raise APIError(503, "Service unavailable")
    else:
        data = response.json()
        return validate_horse_data(data)
```

---

## File Handling

```python
# Reading files
with open("data.txt", "r") as file:
    content = file.read()           # Entire file as string
    lines = file.readlines()        # List of lines
    for line in file:               # Line by line (memory efficient)
        process(line)

# Writing files
with open("output.txt", "w") as file:
    file.write("Hello, World!\n")
    file.writelines(["line1\n", "line2\n"])

# Append mode
with open("log.txt", "a") as file:
    file.write("New log entry\n")

# File modes
# "r" - read (default)
# "w" - write (overwrites)
# "a" - append
# "r+" - read and write
# "b" - binary mode (e.g., "rb", "wb")

# Working with paths (modern approach)
from pathlib import Path

data_dir = Path("data")
data_dir.mkdir(exist_ok=True)
file_path = data_dir / "users.json"

if file_path.exists():
    with file_path.open("r") as f:
        data = json.load(f)

# CSV files
import csv

with open("employees.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["department"])
```

---

## Generators & Iterators

### Iterators
Any object that implements `__iter__()` and `__next__()`.

```python
# Iterable vs Iterator
my_list = [1, 2, 3]        # Iterable (has __iter__())
iterator = iter(my_list)   # Iterator (has __next__())
print(next(iterator))      # 1
print(next(iterator))      # 2
print(next(iterator))      # 3
# print(next(iterator))    # StopIteration

# Custom iterator
class CountDown:
    def __init__(self, start):
        self.current = start
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        value = self.current
        self.current -= 1
        return value

for i in CountDown(5):
    print(i)  # 5, 4, 3, 2, 1
```

### Generators
Functions that use `yield` instead of `return`. They produce values lazily.

```python
# Generator function
def count_down(n):
    while n > 0:
        yield n
        n -= 1

for i in count_down(5):
    print(i)

# Generator expressions
squares = (x ** 2 for x in range(1000000))
print(next(squares))  # 0
print(next(squares))  # 1

# Infinite generator
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
print([next(fib) for _ in range(10)])  # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

# Generator for large file processing
def read_large_file(file_path):
    with open(file_path, "r") as f:
        for line in f:
            yield line.strip()

# Send values to generator
def echo():
    while True:
        received = yield
        print(f"Received: {received}")

gen = echo()
next(gen)  # Initialize
gen.send("Hello")  # Received: Hello
gen.send(42)       # Received: 42
```

### Why Generators?

| Benefit | Explanation |
|---------|-------------|
| Memory efficient | Don't store all values in memory |
| Lazy evaluation | Compute only when needed |
| Infinite sequences | Can represent infinite data |
| Pipeline | Chain generators for data processing |

### Real-world Example
```python
def process_api_responses(api, pages=100):
    """Process API responses page by page without loading all in memory."""
    for page in range(1, pages + 1):
        response = api.get(f"/users?page={page}")
        if not response["data"]:
            break
        for user in response["data"]:
            yield transform_user(user)

# Chaining generators
def validate_users(users):
    for user in users:
        if user["email"] and "@" in user["email"]:
            yield user

def enrich_users(users):
    for user in users:
        user["domain"] = user["email"].split("@")[1]
        yield user

# Pipeline - processes one item at a time
pipeline = enrich_users(validate_users(process_api_responses(api)))
for user in pipeline:
    save_to_database(user)
```

---

## Decorators

### Definition
Decorators are functions that modify the behavior of other functions.

### Simple Explanation
A decorator is like wrapping a gift — you take a function (the gift), wrap it with additional functionality (the paper), and get an enhanced version back.

```python
# Basic decorator
def my_decorator(func):
    def wrapper():
        print("Before function call")
        func()
        print("After function call")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
# Output:
# Before function call
# Hello!
# After function call

# Decorator with arguments
def repeat(n):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(n):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")
# Hello, Alice!
# Hello, Alice!
# Hello, Alice!

# Common pattern: preserve function metadata
from functools import wraps

def log_execution(func):
    @wraps(func)  # Preserves func.__name__, func.__doc__, etc.
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"{func.__name__} took {elapsed:.2f}s")
        return result
    return wrapper

@log_execution
def process_data(data):
    """Process the given data."""
    # ... processing
    pass
```

### Real-world Examples

```python
# Authentication decorator
def require_auth(func):
    @wraps(func)
    def wrapper(request, *args, **kwargs):
        if not request.get("user"):
            return {"error": "Unauthorized"}, 401
        return func(request, *args, **kwargs)
    return wrapper

@require_auth
def get_sensitive_data(request):
    return {"secret": "data"}

# Rate limiting decorator
from functools import wraps
import time

def rate_limit(max_calls=10, period=60):
    def decorator(func):
        calls = []
        
        @wraps(func)
        def wrapper(*args, **kwargs):
            now = time.time()
            calls[:] = [c for c in calls if now - c < period]
            
            if len(calls) >= max_calls:
                raise Exception("Rate limit exceeded")
            
            calls.append(now)
            return func(*args, **kwargs)
        return wrapper
    return decorator

@rate_limit(max_calls=5, period=10)
def api_call():
    return "Success"

# Class decorators (using __call__)
class Timer:
    def __init__(self, func):
        self.func = func
    
    def __call__(self, *args, **kwargs):
        start = time.time()
        result = self.func(*args, **kwargs)
        print(f"{self.func.__name__}: {time.time() - start:.2f}s")
        return result

@Timer
def slow_function():
    time.sleep(1)
```

---

## Context Managers

### Definition
Context managers manage resources (files, connections) by setting up and tearing down automatically.

```python
# Using with statement
with open("file.txt", "r") as f:
    content = f.read()
# File automatically closed

# Creating context managers - Class-based
class DatabaseConnection:
    def __init__(self, connection_string):
        self.connection_string = connection_string
    
    def __enter__(self):
        print("Opening connection")
        self.connection = connect(self.connection_string)
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Closing connection")
        self.connection.close()
        # Return True to suppress exceptions
        return False

with DatabaseConnection("postgresql://localhost:5432/db") as conn:
    conn.execute("SELECT * FROM users")

# Creating context managers - Generator-based
from contextlib import contextmanager

@contextmanager
def transaction(db):
    print("Beginning transaction")
    try:
        yield db
        db.commit()
        print("Committed")
    except:
        db.rollback()
        print("Rolled back")
        raise

with transaction(database) as db:
    db.execute("UPDATE users SET active = true")
```

### Real-world Example
```python
@contextmanager
def api_client(base_url, api_key):
    """Context manager for API client with lifecycle management."""
    client = APIClient(base_url, api_key)
    try:
        yield client
    finally:
        client.close()

# Usage
with api_client("https://api.apphox.com", "key-123") as client:
    users = client.get("/users")
    print(users)
# Client automatically closed
```

---

## Virtual Environment & PIP

### Virtual Environment
Isolated Python environments for different projects.

```bash
# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate

# Deactivate
deactivate
```

### PIP (Package Installer for Python)

```bash
# Install packages
pip install requests
pip install flask==2.3.0  # Specific version
pip install "fastapi>=0.100"  # Version range

# Install from requirements file
pip install -r requirements.txt

# Freeze current packages
pip freeze > requirements.txt

# List installed packages
pip list

# Uninstall
pip uninstall requests

# Create requirements.txt
# requirements.txt:
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
openai==1.3.0
python-dotenv==1.0.0
```

---

## Async Basics

### Definition
Async allows concurrent execution without threads, using an event loop.

```python
import asyncio

# Basic async function
async def fetch_data(url):
    print(f"Fetching {url}")
    await asyncio.sleep(1)  # Simulate network I/O
    return f"Data from {url}"

# Running async functions
async def main():
    result = await fetch_data("https://api.example.com")
    print(result)

asyncio.run(main())

# Concurrent execution
async def fetch_all():
    urls = [
        "https://api.example.com/1",
        "https://api.example.com/2",
        "https://api.example.com/3"
    ]
    tasks = [fetch_data(url) for url in urls]
    results = await asyncio.gather(*tasks)
    return results

results = asyncio.run(fetch_all())
```

### Real-world Example
```python
import aiohttp
import asyncio

async def fetch_user(session, user_id):
    async with session.get(f"/users/{user_id}") as response:
        return await response.json()

async def fetch_all_users(user_ids):
    async with aiohttp.ClientSession(base_url="https://api.apphox.com") as session:
        tasks = [fetch_user(session, uid) for uid in user_ids]
        return await asyncio.gather(*tasks)

# Usage
user_ids = [1, 2, 3, 4, 5]
users = asyncio.run(fetch_all_users(user_ids))
```

---

## Threading Basics

```python
import threading
import time

def worker(name, delay):
    for i in range(3):
        print(f"Worker {name}: iteration {i}")
        time.sleep(delay)

# Create threads
t1 = threading.Thread(target=worker, args=("A", 0.5))
t2 = threading.Thread(target=worker, args=("B", 0.3))

# Start threads
t1.start()
t2.start()

# Wait for completion
t1.join()
t2.join()

# Thread safety with Lock
lock = threading.Lock()
shared_resource = []

def safe_append(item):
    with lock:
        shared_resource.append(item)
```

---

## Multiprocessing Basics

```python
import multiprocessing
import time

def square_numbers(numbers, result_queue):
    for n in numbers:
        result_queue.put(n ** 2)

if __name__ == "__main__":
    numbers = [1, 2, 3, 4, 5]
    result_queue = multiprocessing.Queue()
    
    process = multiprocessing.Process(
        target=square_numbers, 
        args=(numbers, result_queue)
    )
    process.start()
    process.join()
    
    while not result_queue.empty():
        print(result_queue.get())

# Threading vs Multiprocessing
# Threading: Best for I/O-bound tasks (API calls, file I/O)
# Multiprocessing: Best for CPU-bound tasks (computation)
```

---

## Regex

```python
import re

# Basic patterns
text = "Contact: alice@example.com or bob@test.org"

# Find all emails
emails = re.findall(r'\b[\w.+-]+@[\w-]+\.[\w.]+\b', text)
print(emails)  # ['alice@example.com', 'bob@test.org']

# Match at start
if re.match(r'^Contact', text):
    print("Starts with Contact")

# Search anywhere
match = re.search(r'(\w+)@(\w+)\.(\w+)', text)
if match:
    print(match.group(0))  # Full match: alice@example.com
    print(match.group(1))  # username: alice
    print(match.group(2))  # domain: example
    print(match.group(3))  # tld: com

# Substitution
phone = "Call me at 123-456-7890"
formatted = re.sub(r'(\d{3})-(\d{3})-(\d{4})', r'(\1) \2-\3', phone)
print(formatted)  # Call me at (123) 456-7890

# Common patterns
PATTERNS = {
    "email": r'\b[\w.+-]+@[\w-]+\.[\w.]+\b',
    "phone": r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b',
    "url": r'https?://[^\s]+',
    "date_iso": r'\d{4}-\d{2}-\d{2}',
}

# Validation
def validate_email(email):
    pattern = r'^[\w.+-]+@[\w-]+\.[\w.]+$'
    return bool(re.match(pattern, email))
```

---

## JSON in Python

```python
import json

# Python to JSON (serialization)
data = {
    "name": "Alice",
    "age": 25,
    "skills": ["Python", "FastAPI"],
    "active": True,
    "address": None
}

json_string = json.dumps(data, indent=2)
print(json_string)
# {
#   "name": "Alice",
#   "age": 25,
#   "skills": ["Python", "FastAPI"],
#   "active": true,
#   "address": null
# }

# JSON to Python (deserialization)
json_str = '{"name": "Bob", "age": 30, "active": false}'
parsed = json.loads(json_str)
print(parsed["name"])  # Bob

# File operations
with open("data.json", "w") as f:
    json.dump(data, f, indent=2)

with open("data.json", "r") as f:
    loaded = json.load(f)

# Custom serialization
from datetime import datetime

class CustomEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, datetime):
            return obj.isoformat()
        return super().default(obj)

data = {"timestamp": datetime.now()}
json.dumps(data, cls=CustomEncoder)
```

---

## Best Practices

### PEP 8 (Code Style)

```python
# Naming conventions
# Classes: PascalCase
class EmployeeManager:
    pass

# Functions/variables: snake_case
def get_employee_data():
    pass

employee_name = "Alice"

# Constants: UPPER_CASE
MAX_RETRIES = 3

# Imports at top
import os
import sys
from datetime import datetime
from typing import Optional, List

# Lines max 79 characters (PEP 8)
# Use blank lines to separate logical sections
```

### Patterns & Practices

```python
# EAFP (Easier to Ask Forgiveness than Permission)
# Pythonic approach
try:
    value = data["key"]
except KeyError:
    value = default

# vs LBYL (Look Before You Leap)
if "key" in data:
    value = data["key"]
else:
    value = default

# Use enumerate instead of range(len())
for i, item in enumerate(items):
    print(i, item)

# Use zip for parallel iteration
names = ["Alice", "Bob", "Charlie"]
scores = [85, 92, 78]
for name, score in zip(names, scores):
    print(f"{name}: {score}")

# Use any/all for conditions
if all(x > 0 for x in numbers):
    print("All positive")

if any(x < 0 for x in numbers):
    print("Some negative")

# Use dict.get() for safe access
value = data.get("key", default)

# Use collections
from collections import Counter, defaultdict, deque

# Counter
freq = Counter("hello world")
print(freq.most_common(2))  # [('l', 3), ('o', 2)]

# defaultdict
grouped = defaultdict(list)
for item in items:
    grouped[item["category"]].append(item)

# deque (efficient queue/stack)
queue = deque([1, 2, 3])
queue.append(4)
queue.popleft()  # 1
```

---

## Interview Questions

### Q1: Mutable vs Immutable

**Q**: What is the difference between mutable and immutable objects in Python?

**A**: Mutable objects can be changed after creation (lists, dicts, sets). Immutable objects cannot (strings, tuples, ints, frozensets). Every modification creates a new object.

---

### Q2: List vs Tuple

**Q**: When would you use a tuple instead of a list?

**A**: Use tuples for fixed data that shouldn't change (coordinates, database records), when you need hashable keys for dicts, or for performance (slightly faster). Lists for variable-length, modifiable sequences.

---

### Q3: Shallow vs Deep Copy

**Q**: Explain the difference between shallow and deep copy.

**A**: Shallow copy creates a new object but inserts references to the same nested objects. Deep copy recursively copies all nested objects. Use `copy.copy()` for shallow, `copy.deepcopy()` for deep.

---

### Q4: args and kwargs

**Q**: What are `*args` and `**kwargs` and when would you use them?

**A**: `*args` captures variable positional arguments as a tuple. `**kwargs` captures variable keyword arguments as a dict. Use them for decorators, function wrappers, or when you need to accept arbitrary arguments.

---

### Q5: Generators vs Lists

**Q**: Why use a generator instead of a list?

**A**: Generators are memory-efficient for large datasets because they produce items one at a time without storing all values. Use generators for large file processing, infinite sequences, or when you only need to iterate once.

---

### Q6: Decorator Use Cases

**Q**: Give examples of when you'd use a decorator.

**A**: Logging function calls, measuring execution time, enforcing access control, caching/memoization, rate limiting, input validation.

---

### Q7: GIL

**Q**: What is the GIL and how does it affect threading?

**A**: The Global Interpreter Lock (GIL) prevents multiple threads from executing Python bytecode simultaneously. This makes threading ineffective for CPU-bound tasks but still useful for I/O-bound tasks. Use multiprocessing for CPU-bound work.

---

### Q8: Context Managers

**Q**: What problem do context managers solve?

**A**: They ensure proper resource cleanup (files, connections, locks) even if exceptions occur. Without them, you'd need try-finally blocks everywhere.

---

## Coding Questions

**Q1**: Write a function to check if a string is a palindrome.
```python
def is_palindrome(s):
    s = s.lower().replace(" ", "")
    return s == s[::-1]
```

**Q2**: Find the second largest number in a list.
```python
def second_largest(numbers):
    if len(numbers) < 2:
        return None
    unique = list(set(numbers))
    unique.sort()
    return unique[-2] if len(unique) >= 2 else None
```

**Q3**: Implement FizzBuzz.
```python
def fizzbuzz(n):
    result = []
    for i in range(1, n + 1):
        if i % 15 == 0:
            result.append("FizzBuzz")
        elif i % 3 == 0:
            result.append("Fizz")
        elif i % 5 == 0:
            result.append("Buzz")
        else:
            result.append(str(i))
    return result
```

**Q4**: Count character frequency in a string.
```python
from collections import Counter

def char_frequency(s):
    return dict(Counter(s))

# Without Counter
def char_frequency(s):
    freq = {}
    for char in s:
        freq[char] = freq.get(char, 0) + 1
    return freq
```

**Q5**: Merge two sorted lists.
```python
def merge_sorted(a, b):
    result = []
    i = j = 0
    while i < len(a) and j < len(b):
        if a[i] < b[j]:
            result.append(a[i])
            i += 1
        else:
            result.append(b[j])
            j += 1
    result.extend(a[i:])
    result.extend(b[j:])
    return result
```

---

## Output Questions

**Q1**:
```python
x = 10
def func():
    x = 20
func()
print(x)
# Output: 10 (global x unchanged)
```

**Q2**:
```python
def func(a, b=[]):
    b.append(a)
    return b

print(func(1))  # [1]
print(func(2))  # [1, 2]  (mutable default!)
```

**Q3**:
```python
data = [1, 2, 3]
for i in range(len(data)):
    data.append(data[i] * 2)
# Infinite loop! Modifying list while iterating
```

**Q4**:
```python
print(0.1 + 0.2 == 0.3)  # False!
print(0.1 + 0.2)  # 0.30000000000000004
```

**Q5**:
```python
print(type([1, 2, 3]) is list)  # True
print(isinstance([1, 2, 3], list))  # True
```

---

## Debugging Questions

**Q1**: Fix the function that should remove duplicates:
```python
# Wrong:
def remove_duplicates(lst):
    for item in lst:
        if lst.count(item) > 1:
            lst.remove(item)
    return lst

# Correct:
def remove_duplicates(lst):
    return list(set(lst))
```

**Q2**: Fix the counter:
```python
# Wrong:
def count_words(text):
    counts = {}
    for word in text.split():
        counts[word] += 1
    return counts

# Correct:
def count_words(text):
    counts = {}
    for word in text.split():
        counts[word] = counts.get(word, 0) + 1
    return counts
```

---

## Scenario Questions

**Q1**: Your API endpoint returns data slowly. How would you debug and fix it?

**A**: Profile the endpoint — check database queries (N+1 problem?), add caching (Redis), optimize slow queries, use async for I/O operations, and paginate large responses.

---

**Q2**: A colleague's code has a bug that only appears in production. How do you approach it?

**A**: Reproduce locally with production-like data, add logging, isolate the problematic function, write a unit test that triggers the bug, fix and verify.

---

**Q3**: You need to process 10 million records from an API. How?

**A**: Use streaming/iterators, process in batches (1000 at a time), use async for concurrent API calls, save checkpoints to resume on failure, use background tasks/celery for long-running jobs.

---

## Cross-Links

- Previous → [04 Written Test](../04-Written-Test/README.md)
- Next → [06 Object Oriented Programming](../06-Object-Oriented-Programming/README.md)
- Cheat Sheet → [Python Cheat Sheet](../Cheat-Sheets/Python.md)
- Back to → [README](../README.md)

---

## Summary

Python is the primary interview language for APPHOX. Master data types, control flow, functions, comprehensions, decorators, generators, and exception handling. Practice coding problems and output prediction. Know when to use each data structure and understand Python-specific behaviors (mutable defaults, GIL, EAFP).
