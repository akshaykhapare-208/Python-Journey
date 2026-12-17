# Chapter 02 — Variables & Data Types in Python 🐍

Beginner-friendly Python notes, examples, outputs, practical exercises and interview preparation.

## Table of Contents

- [Part 1 — Variables](#part-1--variables)
- [Part 2 — Data Types](#part-2--data-types)
- [Part 3 — Individual Data Types](#part-3--individual-data-types)
- [Part 4 — Important Concepts](#part-4--important-concepts)
- [Part 5 — Practical Programs](#part-5--practical-programs)
- [Part 6 — Practice Questions](#part-6--practice-questions)
- [Part 7 — Mini Projects](#part-7--mini-projects)
- [Part 8 — Interview Questions](#part-8--interview-questions)
- [Part 9 — Revision Mind Map](#part-9--revision-mind-map)
- [Part 10 — Golden Points](#part-10--golden-points)
- [Repository Structure](#repository-structure)
- [Learning Progress](#learning-progress)

Variables help us refer to information, while data types define what kind of information it is.

## Part 1 — Variables

### 1. What is a Variable?

A variable is a named reference used to access and manipulate a value in a program. Think of it as a label attached to an object in memory.

```python
name = "Akshay"
marks = 85
course = "BSc IT"
```

```text
name   ─────→ "Akshay"
marks  ─────→ 85
course ─────→ "BSc IT"
```

Technically, Python variables are names referencing objects, not containers directly holding values.

### 2. Creating a Variable

Syntax: `variable_name = value`

```python
name = "Akshay"
city = "Mumbai"
marks = 85
print(name)
print(city)
print(marks)
```

Output:

```text
Akshay
Mumbai
85
```

| Element | Meaning |
|---|---|
| `name` | Variable name |
| `=` | Assignment operator |
| `"Akshay"` | Value |
| `print()` | Displays output |

### 3. How Variables Work Internally

```python
x = 10
x = 20
print(x)
```

Output: `20`

```text
Before: x ─────→ 10
After:  x ─────→ 20
```

Python binds the name `x` to an integer object. Changing that binding is called **reassignment**.

### 4. Variable Naming Rules

| Rule | Valid | Invalid |
|---|---|---|
| Letters allowed | `name` | — |
| Digits allowed after first character | `student1` | `1student` |
| Underscores allowed | `student_name` | `student-name` |
| No spaces | `full_name` | `full name` |
| No reserved keywords | `student_class` | `class` |
| Case-sensitive | `name`, `Name` | — |
| No symbols such as @ | `price` | `@price` |

```python
name = "Akshay"
student_name = "Akshay"
marks1 = 85
_total = 100
```

### 5. Naming Conventions

| Convention | Example | Common use |
|---|---|---|
| Snake case | `student_name` | Python variables and functions |
| Camel case | `studentName` | JavaScript |
| Pascal case | `StudentName` | Python classes |
| Upper snake case | `MAX_MARKS` | Constants |

Prefer descriptive names:

```python
total_amount = 500
discount = 100
final_amount = total_amount - discount
```

### 6. Case Sensitivity

```python
name = "Python"
Name = "Java"
NAME = "JavaScript"
print(name, Name, NAME)
```

Output: `Python Java JavaScript`

These are three different names.

### 7. Multiple Assignment

```python
a, b, c = 10, 20, 30
print(a, b, c)  # 10 20 30

a = b = c = 100
print(a, b, c)  # 100 100 100

a = 10
b = 20
a, b = b, a
print(a, b)  # 20 10
```

### 8. Dynamic Typing

Python does not require manual variable type declarations. Types belong to objects, and a name may refer to objects of different types over time.

Java:

```java
int marks = 85;
String name = "Akshay";
```

Python:

```python
marks = 85
name = "Akshay"
x = 100
print(type(x))
x = "Python"
print(type(x))
x = 10.5
print(type(x))
```

Output:

```text
<class 'int'>
<class 'str'>
<class 'float'>
```

### 9. Constants

A constant is a value intended to remain unchanged.

```python
PI = 3.14159
MAX_MARKS = 100
DAYS_IN_WEEK = 7
```

| Variable | Constant |
|---|---|
| May change | Intended to remain unchanged |
| Usually lowercase | Usually uppercase |
| `marks = 85` | `MAX_MARKS = 100` |

Python does not strictly enforce ordinary constants; uppercase is a convention.

### 10. Deleting Variables

```python
x = 100
print(x)
del x
print(x)
```

Output (last line raises an error):

```text
100
NameError: name 'x' is not defined
```

`del` removes a name binding, not necessarily the object if other references exist.

## Part 2 — Data Types

### 11. What is a Data Type?

A data type defines the nature of a value and the operations supported by it.

| Variable | Value | Type |
|---|---|---|
| `name` | `"Akshay"` | String |
| `marks` | `85` | Integer |
| `price` | `99.50` | Float |
| `is_passed` | `True` | Boolean |

### 12. Classification of Built-in Types

```text
Python Data Types
├── Numeric: int, float, complex
├── Text: str
├── Boolean: bool
├── Sequence: list, tuple, range (also str)
├── Set: set, frozenset
├── Mapping: dict
├── Binary: bytes, bytearray, memoryview
└── None: NoneType
```

| Category | Type | Example |
|---|---|---|
| Numeric | `int` | `100` |
| Numeric | `float` | `10.5` |
| Numeric | `complex` | `2 + 3j` |
| Text | `str` | `"Python"` |
| Boolean | `bool` | `True` |
| Sequence | `list` | `[1, 2, 3]` |
| Sequence | `tuple` | `(1, 2, 3)` |
| Sequence | `range` | `range(5)` |
| Set | `set` | `{1, 2, 3}` |
| Set | `frozenset` | `frozenset({1, 2})` |
| Mapping | `dict` | `{"name": "Akshay"}` |
| Binary | `bytes` | `b"Hello"` |
| Binary | `bytearray` | `bytearray(5)` |
| Binary | `memoryview` | `memoryview(b"Hello")` |
| None | `NoneType` | `None` |

## Part 3 — Individual Data Types

### 13. Integer (`int`)

Whole numbers, positive, negative or zero. Useful for counts and quantities. Python integers can be very large, limited primarily by memory.

```python
a = 100
b = -50
c = 0
print(type(a))  # <class 'int'>
number = 123456789123456789123456789
print(number)
```

### 14. Float (`float`)

Floating-point numbers, commonly used for decimals, measurements and averages.

```python
price = 99.99
temperature = 36.5
percentage = 85.75
print(type(price))  # <class 'float'>
print(0.1 + 0.2)   # 0.30000000000000004
```

Some decimal values cannot be represented exactly in binary floating point. Use the `decimal` module when exact decimal arithmetic is needed.

### 15. Complex (`complex`)

A number with real and imaginary parts, useful in scientific computing.

```python
number = 3 + 4j
print(type(number))
print(number.real)
print(number.imag)
```

Output:

```text
<class 'complex'>
3.0
4.0
```

### 16. String (`str`)

An immutable sequence of Unicode characters used for text.

```python
a = 'Hello'
b = "Hello"
c = """Hello
Python"""
```

String indexing:

```text
Character: P  Y  T  H  O  N
Index:     0  1  2  3  4  5
Negative: -6 -5 -4 -3 -2 -1
```

```python
language = "PYTHON"
print(language[0])  # P
print(language[3])  # H
print(language[-1]) # N
first = "Hello"
second = "Python"
print(first + " " + second)  # Hello Python
print(len(second))          # 6
print(second.upper())       # PYTHON
print(second.lower())       # python
```

### 17. Boolean (`bool`)

Represents `True` or `False`. Used in conditions and decisions.

```python
is_student = True
is_completed = False
print(type(is_student))  # <class 'bool'>
print(10 > 5)            # True
print(10 < 5)            # False
print(10 == 10)          # True
marks = 75
is_passed = marks >= 35
print(is_passed)         # True
```

### 18. List (`list`)

An ordered, mutable collection that allows duplicates and mixed types.

```text
Index:       0        1        2
          [Apple,   Mango,   Banana]
```

```python
fruits = ["Apple", "Mango", "Banana"]
print(fruits[0])
fruits[1] = "Orange"
fruits.append("Grapes")
print(fruits)
```

Output:

```text
Apple
['Apple', 'Orange', 'Banana', 'Grapes']
```

### 19. Tuple (`tuple`)

An ordered, immutable collection. Useful for fixed coordinates and records.

```python
coordinates = (10, 20, 30)
print(coordinates)
print(type(coordinates))
a = (10)
b = (10,)
print(type(a))
print(type(b))
```

Output:

```text
(10, 20, 30)
<class 'tuple'>
<class 'int'>
<class 'tuple'>
```

A single-element tuple requires a comma. Tuple element references cannot be reassigned.

### 20. Set (`set`)

An unordered collection of unique, hashable elements.

```python
numbers = {10, 20, 30, 10, 20}
print(numbers)  # Possible output: {10, 20, 30}
numbers.add(40)
numbers.remove(20)
print(numbers)
a = set()
b = {}
print(type(a))  # <class 'set'>
print(type(b))  # <class 'dict'>
```

The display order of a set is not guaranteed. Empty curly brackets create a dictionary.

### 21. Dictionary (`dict`)

A mutable collection of key-value pairs, preserving insertion order.

```python
student = {"name": "Akshay", "course": "BSc IT", "marks": 85}
print(student["name"])
student["marks"] = 90
student["city"] = "Mumbai"
print(student)
```

Output:

```text
Akshay
{'name': 'Akshay', 'course': 'BSc IT', 'marks': 90, 'city': 'Mumbai'}
```

Keys must be unique and hashable; values may repeat. Useful in APIs, JSON, databases and data analytics.

### 22. Range (`range`)

An immutable, memory-efficient sequence of integers, commonly used in loops.

```python
print(list(range(5)))         # [0, 1, 2, 3, 4]
print(list(range(2, 11, 2)))  # [2, 4, 6, 8, 10]
```

Syntax: `range(start, stop, step)`. The stop boundary is excluded.

### 23. None (`NoneType`)

Represents the absence of a value.

```python
result = None
print(result)        # None
print(type(result))  # <class 'NoneType'>
result = 85
```

| Value | Meaning |
|---|---|
| `None` | Absence of a value |
| `0` | Numeric zero |
| `""` | Empty string |
| `False` | Boolean false |
| `[]` | Empty list |

These are different values, although all are false in Boolean contexts.

### 24. Frozenset (`frozenset`)

An immutable version of a set.

```python
numbers = frozenset({10, 20, 30})
print(numbers)
print(type(numbers))  # <class 'frozenset'>
```

Elements cannot be added or removed after creation.

### 25. Binary Data Types

Used for raw byte-based information such as files and network data.

| Type | Meaning | Mutable? |
|---|---|---|
| `bytes` | Sequence of bytes | No |
| `bytearray` | Changeable sequence of bytes | Yes |
| `memoryview` | Access to underlying buffer | Depends on buffer |

```python
data = b"Hello"
print(data)        # b'Hello'
print(type(data))  # <class 'bytes'>
```

## Part 4 — Important Concepts

### 26. Checking Types

```python
a = 100
b = 10.5
c = "Python"
d = True
e = [1, 2, 3]
print(type(a))  # <class 'int'>
print(type(b))  # <class 'float'>
print(type(c))  # <class 'str'>
print(type(d))  # <class 'bool'>
print(type(e))  # <class 'list'>
print(isinstance(a, int))  # True
print(isinstance(a, str))  # False
```

`type()` returns an object's type. `isinstance()` also recognizes subclasses.

### 27. Mutable vs Immutable

Mutable objects can be modified after creation; immutable objects cannot have their value changed after creation.

| Mutable | Immutable |
|---|---|
| List | Integer, float, complex |
| Dictionary | String, Boolean |
| Set | Tuple, frozenset |
| Bytearray | Bytes, range, NoneType |

```python
numbers = [10, 20, 30]
numbers[0] = 100
print(numbers)  # [100, 20, 30]
```

```python
name = "Python"
# name[0] = "J"  # TypeError: strings do not support item assignment
name = "Jython"
print(name)
```

A tuple cannot have its element references replaced, but mutable objects inside it may still change.

### 28. Shared References

```python
a = 10
b = a
a = 20
print(a, b)  # 20 10
```

```python
a = [10, 20]
b = a
a.append(30)
print(a)  # [10, 20, 30]
print(b)  # [10, 20, 30]
```

```text
a ───┐
     ├──→ [10, 20, 30]
b ───┘
```

Both names reference the same list. To create a separate list:

```python
a = [10, 20]
b = a.copy()
a.append(30)
print(a)  # [10, 20, 30]
print(b)  # [10, 20]
```

`copy()` creates a shallow copy; nested objects may still be shared.

### 29. Type Conversion (Type Casting)

Converting a value from one type to another.

```text
Type conversion
├── Implicit: automatic
└── Explicit: manual
```

```python
result = 10 + 2.5
print(result)        # 12.5
print(type(result))  # <class 'float'>
a = "100"
b = int(a)
print(type(a))      # <class 'str'>
print(type(b))      # <class 'int'>
```

| Function | Example | Result |
|---|---|---|
| `int()` | `int("100")` | `100` |
| `float()` | `float("10.5")` | `10.5` |
| `str()` | `str(100)` | `"100"` |
| `bool()` | `bool(1)` | `True` |
| `list()` | `list("ABC")` | `['A', 'B', 'C']` |
| `tuple()` | `tuple([1, 2])` | `(1, 2)` |
| `set()` | `set([1, 1, 2])` | `{1, 2}` |
| `dict()` | `dict([("a", 1)])` | `{'a': 1}` |

`int("Python")` raises `ValueError` because the text does not represent an integer.

### 30. Input and Data Types

`input()` always returns a string when it successfully reads input.

```python
a = input("Enter first number: ")
b = input("Enter second number: ")
print(a + b)
```

Input `10` and `20` produces `1020` because strings are concatenated.

Correct version:

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
print(a + b)
```

Output for the same inputs: `30`.

### 31. Dynamic vs Strong Typing

| Concept | Meaning |
|---|---|
| Dynamic typing | Names can refer to objects of different types |
| Strong typing | Incompatible types are not freely mixed |

```python
a = 10
b = "20"
# print(a + b)  # TypeError
print(a + int(b))  # 30
```

Python is dynamically typed and commonly described as strongly typed.

### 32. List vs Tuple vs Set vs Dictionary

| Feature | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Syntax | `[]` | `()` | `{1, 2}` | `{"a": 1}` |
| Ordered | Yes | Yes | No | Insertion ordered |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | No | Values only |
| Access | Index | Index | Membership | Key |
| Use | Collection | Fixed collection | Unique items | Structured records |

```text
What do you want to store?
├── Multiple items → List
├── Fixed collection → Tuple
├── Unique items → Set
└── Key-value data → Dictionary
```

## Part 5 — Practical Programs

### Practical 1 — Student Details

**AIM:** Understand variables and different data types.

**CODE:**

```python
name = "Akshay"
course = "BSc IT"
marks = 85
percentage = 85.5
is_passed = True
print("Name:", name)
print("Course:", course)
print("Marks:", marks)
print("Percentage:", percentage)
print("Passed:", is_passed)
```

**OUTPUT:**

```text
Name: Akshay
Course: BSc IT
Marks: 85
Percentage: 85.5
Passed: True
```

### Practical 2 — Identify Data Types

**AIM:** Identify types using `type()`.

**CODE:**

```python
a = 100
b = 25.5
c = "Python"
d = True
print(type(a))
print(type(b))
print(type(c))
print(type(d))
```

**OUTPUT:**

```text
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

### Practical 3 — Swap Two Variables

**AIM:** Exchange values.

**CODE:**

```python
a = 10
b = 20
a, b = b, a
print("A:", a)
print("B:", b)
```

**OUTPUT:**

```text
A: 20
B: 10
```

### Practical 4 — Average Marks

**AIM:** Perform numeric calculations.

**CODE:**

```python
python = 80
sql = 90
excel = 85
average = (python + sql + excel) / 3
print("Average:", average)
```

**OUTPUT:** `Average: 85.0`

### Practical 5 — Remove Duplicates

**AIM:** Understand sets.

**CODE:**

```python
numbers = [10, 20, 10, 30, 20]
unique_numbers = set(numbers)
print(unique_numbers)
```

**POSSIBLE OUTPUT:** `{10, 20, 30}`

### Practical 6 — Product Billing

**AIM:** Use variables, numeric types and input.

**CODE:**

```python
product = input("Product name: ")
price = float(input("Product price: "))
quantity = int(input("Quantity: "))
total = price * quantity
print("Product:", product)
print("Total:", total)
```

**OUTPUT:**

```text
Product name: Notebook
Product price: 50
Quantity: 4
Product: Notebook
Total: 200.0
```

## Part 6 — Practice Questions

- [ ] Store and display personal details.
- [ ] Create five variables of different types.
- [ ] Identify the type of each variable.
- [ ] Add two numbers using variables.
- [ ] Swap two numbers without a third variable.
- [ ] Calculate the area of a rectangle.
- [ ] Convert Celsius to Fahrenheit.
- [ ] Calculate the average of five subjects.
- [ ] Convert a numeric string into an integer.
- [ ] Create a list of five programming languages.
- [ ] Remove duplicates using a set.
- [ ] Create a student dictionary.
- [ ] Update a dictionary value.
- [ ] Experiment with shared list references.
- [ ] Create a product billing program.

## Part 7 — Mini Projects

| Project | Concepts |
|---|---|
| Personal Information Card | Variables and strings |
| Simple Calculator | Integers and floats |
| Student Marks Calculator | Numeric calculations |
| Temperature Converter | Float and type conversion |
| Shopping Bill Generator | User input |
| Employee Information System | Dictionaries |
| Unique Customer ID Collection | Lists and sets |
| Sales Summary Calculator | Numeric data and collections |
| Product Inventory Record | Dictionaries and lists |
| Basic Dataset Summary | Data types and calculations |

For data analytics, prioritize numeric types, lists, dictionaries, missing values and type conversion before learning NumPy and Pandas.

## Part 8 — Interview Questions

| Question | Short answer |
|---|---|
| What is a variable? | A name referencing an object. |
| What is a data type? | The nature of a value and supported operations. |
| Is Python dynamically typed? | Yes. |
| Is Python strongly typed? | Yes, in the conventional sense. |
| How do you check a type? | `type()` or `isinstance()`. |
| Integer vs float? | Whole numbers vs floating-point numbers. |
| What is mutable? | An object that can be modified. |
| What is immutable? | An object whose value cannot be modified. |
| Are strings mutable? | No. |
| Are lists mutable? | Yes. |
| List vs tuple? | List is mutable; tuple is immutable. |
| Can sets have duplicates? | No. |
| Can dictionaries have duplicate keys? | No. |
| What does None represent? | Absence of a value. |
| What is type conversion? | Converting between types. |
| What does input return? | A string. |
| How to create an empty set? | `set()`. |
| Does Python support constants? | By convention, not strict enforcement. |
| What does del do? | Can remove a variable binding. |
| What if two names reference one list? | Mutations are visible through both names. |

## Part 9 — Revision Mind Map

```text
Variables & Data Types
├── Variables
│   ├── Assignment and reassignment
│   ├── Naming rules and conventions
│   ├── Dynamic typing
│   ├── Constants
│   └── References and deletion
└── Data Types
    ├── Numeric: int, float, complex
    ├── String and Boolean
    ├── None
    ├── Collections: list, tuple, set, dict
    ├── Range and binary types
    └── Important concepts
        ├── Mutability
        ├── Type checking
        ├── Type conversion
        └── Shared references
```

## Part 10 — Golden Points

1. A variable is a name that refers to an object.
2. Python does not require explicit variable type declarations.
3. Variable names are case-sensitive.
4. Snake case is recommended for variable names.
5. Every Python object has a data type.
6. `type()` identifies an object's type.
7. Lists, dictionaries and sets are mutable.
8. Integers, strings, floats and tuples are immutable.
9. `input()` returns a string.
10. Type conversion converts compatible values between types.

## Repository Structure

```text
PYTHON-LEARNING/
├── 00-Computer-Programming-Fundamentals/
│   └── README.md
├── 01-Introduction-to-Python/
│   └── README.md
├── 02-Variables-and-Data-Types/
│   ├── README.md
│   ├── 01_variables.py
│   ├── 02_naming_conventions.py
│   ├── 03_numeric_types.py
│   ├── 04_strings.py
│   ├── 05_booleans.py
│   ├── 06_lists.py
│   ├── 07_tuples.py
│   ├── 08_sets.py
│   ├── 09_dictionaries.py
│   ├── 10_type_conversion.py
│   ├── 11_mutability.py
│   ├── 12_practice.py
│   └── projects/
│       ├── marks_calculator.py
│       ├── temperature_converter.py
│       └── billing_system.py
└── 03-Operators/
```

## Learning Progress

| Chapter | Topic | Status |
|---|---|---|
| 00 | Computer and Programming Fundamentals | Covered |
| 01 | Introduction to Python | Covered |
| 02 | Variables and Data Types | Covered |
| 03 | Operators | Next |
| 04 | Input and Output | Pending |
| 05 | Conditional Statements | Pending |
| 06 | Loops | Pending |
| 07 | Strings in Depth | Pending |
| 08 | Lists in Depth | Pending |
| 09 | Tuples in Depth | Pending |
| 10 | Sets in Depth | Pending |
| 11 | Dictionaries in Depth | Pending |
| 12 | Functions | Pending |

```text
VARIABLE  = Name used to access information
VALUE     = Actual information
DATA TYPE = Kind of information
REFERENCE = Connection between a name and an object
```
