# 🐍 Python Notes

> A consolidated, hands-on reference of Python concepts — from the basics to advanced topics — built from real learning and structured for developers at any level.

Whether you're just starting out or brushing up on a specific topic, these notes are designed to be **clear, concise, and immediately useful**. Every section includes short code snippets you can run and experiment with right away.

---

## 📋 Table of Contents

1. [Basics](#1-basics)
2. [Control Flow](#2-control-flow)
3. [Functions & Modules](#3-functions--modules)
4. [Object-Oriented Programming](#4-object-oriented-programming)
5. [Data Structures](#5-data-structures)
6. [File Handling](#6-file-handling)
7. [Error Handling](#7-error-handling)
8. [Libraries & Packages](#8-libraries--packages)
9. [Advanced Topics](#9-advanced-topics)
10. [Working with APIs](#10-working-with-apis)
11. [Testing & Debugging](#11-testing--debugging)
12. [Next Steps](#-next-steps)

---

## 1. Basics

### Variables & Data Types

Python is dynamically typed — no need to declare types explicitly.

```python
# Numeric types
age     = 25          # int
price   = 19.99       # float
score   = 3 + 4j      # complex

# Text
name    = "Karthik"   # str

# Boolean
is_active = True      # bool

# None
result  = None        # NoneType

# Check type
print(type(age))      # <class 'int'>
```

**Type conversion:**

```python
x = int("42")         # str → int
y = float(10)         # int → float
z = str(3.14)         # float → str
b = bool(0)           # int → bool (0 = False, anything else = True)
```

---

### Operators

```python
# Arithmetic
print(10 + 3)   # 13
print(10 ** 2)  # 100  (exponentiation)
print(10 // 3)  # 3    (floor division)
print(10 % 3)   # 1    (modulus)

# Comparison
print(5 > 3)    # True
print(5 == 5)   # True
print(5 != 4)   # True

# Logical
print(True and False)   # False
print(True or False)    # True
print(not True)         # False

# Assignment shorthand
x = 10
x += 5    # x = 15
x *= 2    # x = 30

# Identity & Membership
print(type(x) is int)       # True
print("a" in "Karthik")     # True
```

---

### Strings

```python
s = "Hello, Python!"

# Common methods
print(s.upper())            # HELLO, PYTHON!
print(s.lower())            # hello, python!
print(s.replace("Python", "World"))
print(s.split(", "))        # ['Hello', 'Python!']
print(s.strip())            # removes leading/trailing whitespace
print(len(s))               # 15

# f-strings (recommended formatting)
name = "Karthik"
age  = 25
print(f"My name is {name} and I am {age} years old.")

# Slicing
print(s[0:5])   # Hello
print(s[-1])    # !
print(s[::-1])  # reverse the string
```

---

## 2. Control Flow

### if / elif / else

```python
score = 85

if score >= 90:
    print("A grade")
elif score >= 75:
    print("B grade")
elif score >= 60:
    print("C grade")
else:
    print("Below passing")

# One-liner (ternary)
result = "Pass" if score >= 60 else "Fail"
```

---

### Loops

```python
# for loop
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# range()
for i in range(1, 6):      # 1, 2, 3, 4, 5
    print(i)

# while loop
count = 0
while count < 5:
    print(count)
    count += 1

# Loop control
for i in range(10):
    if i == 3:
        continue    # skip 3
    if i == 7:
        break       # stop at 7
    print(i)

# enumerate — get index + value
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")

# zip — iterate two lists together
names  = ["Alice", "Bob"]
scores = [90, 85]
for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

---

### List Comprehensions

```python
# Standard
squares = [x**2 for x in range(1, 6)]
# [1, 4, 9, 16, 25]

# With condition
evens = [x for x in range(20) if x % 2 == 0]

# Nested
matrix = [[i * j for j in range(1, 4)] for i in range(1, 4)]
```

---

## 3. Functions & Modules

### Defining Functions

```python
def greet(name, greeting="Hello"):
    """Return a greeting message."""
    return f"{greeting}, {name}!"

print(greet("Karthik"))              # Hello, Karthik!
print(greet("Karthik", "Welcome"))   # Welcome, Karthik!
```

### *args and **kwargs

```python
def sum_all(*args):
    return sum(args)

print(sum_all(1, 2, 3, 4))   # 10

def display_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

display_info(name="Karthik", role="Data Scientist")
```

### Lambda Functions

```python
square = lambda x: x ** 2
print(square(5))   # 25

# Common use with sorted/map/filter
nums = [3, 1, 4, 1, 5, 9]
print(sorted(nums, reverse=True))
print(list(map(lambda x: x * 2, nums)))
print(list(filter(lambda x: x > 3, nums)))
```

### Modules

```python
# Import entire module
import math
print(math.sqrt(16))    # 4.0
print(math.pi)          # 3.14159...

# Import specific functions
from math import ceil, floor
print(ceil(4.2))        # 5
print(floor(4.8))       # 4

# Alias
import numpy as np      # convention
import pandas as pd
```

---

## 4. Object-Oriented Programming

### Classes & Objects

```python
class Employee:
    company = "TechCorp"    # class attribute (shared by all instances)

    def __init__(self, name, role, salary):
        self.name   = name      # instance attributes
        self.role   = role
        self.salary = salary

    def describe(self):
        return f"{self.name} — {self.role} at {self.company}"

    def give_raise(self, amount):
        self.salary += amount
        return self.salary

    def __str__(self):
        return f"Employee({self.name})"

    def __repr__(self):
        return f"Employee(name={self.name!r}, role={self.role!r})"


emp = Employee("Karthik", "Data Scientist", 80000)
print(emp.describe())
print(emp.give_raise(10000))
```

### Inheritance

```python
class Manager(Employee):
    def __init__(self, name, salary, team_size):
        super().__init__(name, "Manager", salary)
        self.team_size = team_size

    def describe(self):
        base = super().describe()
        return f"{base} | Team size: {self.team_size}"


mgr = Manager("Alice", 120000, 8)
print(mgr.describe())
print(isinstance(mgr, Employee))   # True
```

### Encapsulation & Properties

```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance     # convention: protected

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value


acc = BankAccount(1000)
print(acc.balance)      # 1000
acc.balance = 1500      # uses setter
```

### Dunder (Magic) Methods

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __len__(self):
        return 2

    def __str__(self):
        return f"Vector({self.x}, {self.y})"


v1 = Vector(1, 2)
v2 = Vector(3, 4)
print(v1 + v2)    # Vector(4, 6)
```

---

## 5. Data Structures

### Lists

```python
nums = [1, 2, 3, 4, 5]

nums.append(6)          # add to end
nums.insert(0, 0)       # insert at index
nums.remove(3)          # remove first occurrence
popped = nums.pop()     # remove and return last item
nums.sort(reverse=True)
nums.reverse()

# Slicing
print(nums[1:4])        # elements 1, 2, 3
print(nums[::2])        # every other element
```

### Tuples

```python
# Immutable ordered sequence
point = (10, 20)
x, y  = point           # unpacking

coords = (1, 2, 3, 1, 2)
print(coords.count(1))  # 2
print(coords.index(3))  # 2
```

### Sets

```python
# Unordered, unique elements
tags = {"python", "data", "ml", "python"}
print(tags)             # no duplicates

tags.add("ai")
tags.discard("data")    # remove safely (no error if missing)

a = {1, 2, 3}
b = {2, 3, 4}
print(a | b)    # union:        {1, 2, 3, 4}
print(a & b)    # intersection: {2, 3}
print(a - b)    # difference:   {1}
```

### Dictionaries

```python
person = {
    "name": "Karthik",
    "role": "Data Scientist",
    "skills": ["Python", "SQL", "ML"]
}

# Access
print(person["name"])
print(person.get("age", "N/A"))     # safe access with default

# Modify
person["age"] = 25
person.update({"city": "Hyderabad"})
del person["age"]

# Iterate
for key, value in person.items():
    print(f"{key}: {value}")

# Dict comprehension
squares = {x: x**2 for x in range(1, 6)}
```

---

## 6. File Handling

```python
# Write a file
with open("notes.txt", "w") as f:
    f.write("Python is awesome!\n")
    f.writelines(["Line 2\n", "Line 3\n"])

# Read entire file
with open("notes.txt", "r") as f:
    content = f.read()
    print(content)

# Read line by line
with open("notes.txt", "r") as f:
    for line in f:
        print(line.strip())

# Append to file
with open("notes.txt", "a") as f:
    f.write("Appended line\n")
```

**File modes:**

| Mode | Description |
|------|-------------|
| `"r"` | Read (default) |
| `"w"` | Write (overwrites existing) |
| `"a"` | Append |
| `"rb"` | Read binary |
| `"x"` | Create (fails if exists) |

```python
# Working with paths
import os
from pathlib import Path

print(os.getcwd())              # current directory
Path("data").mkdir(exist_ok=True)   # create folder safely

p = Path("data/notes.txt")
print(p.exists())
print(p.suffix)     # .txt
print(p.stem)       # notes
```

---

## 7. Error Handling

```python
# Basic try/except
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error: {e}")

# Multiple exceptions
try:
    value = int(input("Enter a number: "))
    print(10 / value)
except ValueError:
    print("That's not a valid number.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
except Exception as e:
    print(f"Unexpected error: {e}")
finally:
    print("This always runs.")

# else block — runs only if no exception
try:
    data = int("42")
except ValueError:
    print("Conversion failed.")
else:
    print(f"Converted successfully: {data}")
```

### Custom Exceptions

```python
class InsufficientFundsError(Exception):
    def __init__(self, amount, balance):
        super().__init__(f"Cannot withdraw ₹{amount}. Balance: ₹{balance}")
        self.amount  = amount
        self.balance = balance


def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError(amount, balance)
    return balance - amount


try:
    withdraw(500, 1000)
except InsufficientFundsError as e:
    print(e)
```

---

## 8. Libraries & Packages

### NumPy

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5])
matrix = np.zeros((3, 3))
rand   = np.random.randn(4, 4)

# Array operations
print(arr * 2)              # element-wise
print(arr.mean())
print(arr.std())
print(np.dot(matrix, rand))
print(arr.reshape(1, -1))   # 2D row vector
```

### Pandas

```python
import pandas as pd

# Create DataFrame
df = pd.DataFrame({
    "Name":   ["Alice", "Bob", "Charlie"],
    "Age":    [25, 30, 35],
    "Salary": [60000, 80000, 70000]
})

# Explore
print(df.shape)
print(df.describe())
print(df.info())
print(df.isnull().sum())

# Select & Filter
print(df[df["Age"] > 25])
print(df[["Name", "Salary"]])

# Transform
df["Salary_K"] = df["Salary"] / 1000
df = df.rename(columns={"Age": "Years"})

# Aggregate
print(df.groupby("Years")["Salary"].mean())

# Read / Write
df.to_csv("output.csv", index=False)
df = pd.read_csv("data.csv")
```

### Matplotlib & Seaborn

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Line plot
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]

plt.figure(figsize=(8, 4))
plt.plot(x, y, marker="o", color="steelblue", label="Growth")
plt.title("Sample Line Chart")
plt.xlabel("X Axis")
plt.ylabel("Y Axis")
plt.legend()
plt.tight_layout()
plt.show()

# Seaborn — statistical visualisations
tips = sns.load_dataset("tips")
sns.boxplot(x="day", y="total_bill", data=tips)
plt.show()

sns.heatmap(tips.corr(numeric_only=True), annot=True, cmap="coolwarm")
plt.show()
```

### Scikit-learn

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test  = scaler.transform(X_test)     # transform only — no fitting

model = LogisticRegression()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)
print(accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred))
```

---

## 9. Advanced Topics

### Decorators

```python
import time

def timer(func):
    """Measure function execution time."""
    def wrapper(*args, **kwargs):
        start  = time.time()
        result = func(*args, **kwargs)
        end    = time.time()
        print(f"{func.__name__} took {end - start:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    return "done"

slow_function()

# Decorator with arguments
def repeat(n):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(n):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def say_hello():
    print("Hello!")

say_hello()   # prints 3 times
```

### Generators

```python
# Generator function — yields values lazily (memory-efficient)
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

for num in fibonacci(10):
    print(num)

# Generator expression
squares_gen = (x**2 for x in range(1000000))  # no memory cost
print(next(squares_gen))   # 0
print(next(squares_gen))   # 1
```

### Context Managers

```python
# Using with statement
with open("file.txt", "r") as f:
    data = f.read()
# file automatically closed here

# Custom context manager with class
class DatabaseConnection:
    def __enter__(self):
        print("Connecting to DB...")
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Closing DB connection.")
        return False   # don't suppress exceptions

with DatabaseConnection() as db:
    print("Running queries...")

# Custom context manager with contextlib
from contextlib import contextmanager

@contextmanager
def timer_block(label):
    start = time.time()
    yield
    print(f"{label}: {time.time() - start:.4f}s")

with timer_block("My operation"):
    time.sleep(0.5)
```

### Itertools & Functools

```python
from itertools import chain, combinations, product, groupby
from functools import reduce, partial, lru_cache

# chain — combine iterables
combined = list(chain([1, 2], [3, 4], [5]))

# lru_cache — memoize expensive function calls
@lru_cache(maxsize=None)
def factorial(n):
    return 1 if n <= 1 else n * factorial(n - 1)

# partial — fix some arguments of a function
def power(base, exp):
    return base ** exp

square = partial(power, exp=2)
cube   = partial(power, exp=3)
print(square(5))   # 25
print(cube(3))     # 27

# reduce
total = reduce(lambda x, y: x + y, [1, 2, 3, 4, 5])   # 15
```

---

## 10. Working with APIs

### Making HTTP Requests

```python
import requests

# GET request
response = requests.get("https://api.github.com/users/Karthik-1221")
print(response.status_code)    # 200
data = response.json()
print(data["name"])
print(data["public_repos"])

# With query parameters
params  = {"q": "python", "sort": "stars", "order": "desc"}
response = requests.get("https://api.github.com/search/repositories", params=params)

# POST request
payload  = {"title": "Test Post", "body": "Hello!", "userId": 1}
headers  = {"Content-Type": "application/json"}
response = requests.post("https://jsonplaceholder.typicode.com/posts",
                         json=payload, headers=headers)
print(response.status_code)   # 201
```

### Error Handling for APIs

```python
def fetch_data(url: str) -> dict:
    try:
        response = requests.get(url, timeout=10)
        response.raise_for_status()     # raises HTTPError for 4xx/5xx
        return response.json()
    except requests.exceptions.Timeout:
        print("Request timed out.")
    except requests.exceptions.HTTPError as e:
        print(f"HTTP error: {e.response.status_code}")
    except requests.exceptions.ConnectionError:
        print("Network connection failed.")
    except requests.exceptions.RequestException as e:
        print(f"Unexpected error: {e}")
    return {}
```

### Environment Variables for API Keys

```python
import os
from dotenv import load_dotenv

load_dotenv()   # loads .env file

api_key = os.getenv("MY_API_KEY")
headers = {"Authorization": f"Bearer {api_key}"}
```

> ⚠️ **Never hardcode API keys.** Always use environment variables and add `.env` to your `.gitignore`.

---

## 11. Testing & Debugging

### Unit Testing with pytest

```python
# src/calculator.py
def add(a, b):      return a + b
def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

```python
# tests/test_calculator.py
import pytest
from src.calculator import add, divide

def test_add_positive_numbers():
    assert add(2, 3) == 5

def test_add_negative_numbers():
    assert add(-1, -1) == -2

def test_divide_normal():
    assert divide(10, 2) == 5.0

def test_divide_by_zero():
    with pytest.raises(ValueError, match="Cannot divide by zero"):
        divide(10, 0)

# Parametrized tests
@pytest.mark.parametrize("a, b, expected", [
    (1, 2, 3),
    (0, 0, 0),
    (-1, 1, 0),
])
def test_add_parametrized(a, b, expected):
    assert add(a, b) == expected
```

```bash
pytest tests/              # run all tests
pytest -v                  # verbose output
pytest --cov=src           # with coverage report
```

### Debugging Techniques

```python
# print debugging (quick)
print(f"DEBUG: x={x}, type={type(x)}")

# assert statements
assert len(data) > 0, "Data cannot be empty"

# Python debugger (pdb)
import pdb
pdb.set_trace()     # execution pauses here — inspect variables interactively

# Logging (production-grade)
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s — %(levelname)s — %(message)s"
)

logger = logging.getLogger(__name__)

logger.debug("Variable value: %s", x)
logger.info("Process started")
logger.warning("Data missing — using defaults")
logger.error("Failed to connect: %s", str(e))
```

**Logging levels (low → high):**

| Level | Use For |
|-------|---------|
| `DEBUG` | Detailed diagnostic info |
| `INFO` | Confirmation of normal flow |
| `WARNING` | Something unexpected, but not breaking |
| `ERROR` | Serious problem — something failed |
| `CRITICAL` | Application cannot continue |

---

## 🚀 Next Steps

These notes are a living reference — there's always more to add, improve, and build on!

- 🔧 **Try the code** — Every snippet here is runnable. Copy, paste, and experiment in a Jupyter notebook or Python REPL
- 📁 **Explore the notebooks** — Check the `notebooks/` folder for interactive `.ipynb` files covering each section
- 🧪 **Build a small project** — Apply multiple sections together: a data analysis script (Pandas + Matplotlib + File Handling) or a mini API client (requests + Error Handling + Testing)
- 📖 **Go deeper** — Official docs for [Python](https://docs.python.org/3/), [NumPy](https://numpy.org/doc/), [Pandas](https://pandas.pydata.org/docs/), [Scikit-learn](https://scikit-learn.org/stable/documentation.html)
- 💬 **Open a Discussion** — Got a better approach to something? Spotted an error? Found a cleaner snippet? Open a GitHub Discussion — all suggestions are welcome!
- ⭐ **Star the repo** — If these notes helped you, a star helps others discover this resource

---

<div align="center">

Made with 🐍 by [Karthik Boodidha](https://www.linkedin.com/in/karthik-boodidha)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthik-boodidha)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Karthik-1221)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B35?style=flat-square&logo=codeforces&logoColor=white)](https://codebasics.io/portfolio/Karthik-Boodidha)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/boodidhakarthik)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@learndatasciencewithkarthik)

</div>
