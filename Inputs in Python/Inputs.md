# Chapter 04 — Input in Python 🐍

A beginner-friendly guide to accepting user input, converting data types, validating information and building interactive programs using Python 3.

## Table of Contents

- [1. What is input?](#1-what-is-input)
- [2. The input function](#2-the-input-function)
- [3. How input works](#3-how-input-works)
- [4. Input and data types](#4-input-and-data-types)
- [5. Type conversion](#5-type-conversion)
- [6. Multiple inputs](#6-multiple-inputs)
- [7. Input as collections](#7-input-as-collections)
- [8. Cleaning input](#8-cleaning-input)
- [9. Boolean input](#9-boolean-input)
- [10. Input validation](#10-input-validation)
- [11. Common errors](#11-common-errors)
- [12. Practical programs](#12-practical-programs)
- [13. Advanced input methods](#13-advanced-input-methods)
- [14. Practice questions and projects](#14-practice-questions-and-projects)
- [15. Interview questions](#15-interview-questions)
- [16. Revision mind map](#16-revision-mind-map)

## 1. What is input?

**Definition:** Input is information supplied to a program so that it can process the information and produce a result.

A calculator accepts numbers, a search box accepts text, and a billing application accepts product quantities. All are examples of input.

```text
INPUT                 PROCESSING             OUTPUT
10, 20    ──────────> 10 + 20    ──────────> 30
```

| Stage | Meaning | Python example |
|---|---|---|
| Input | Receive information | `input()` |
| Processing | Work with information | `a + b` |
| Output | Display the result | `print()` |

### Static vs dynamic input

Static values are written directly in your code (hardcoded). User input is supplied while the program runs.

```python
# Hardcoded value
name = "Python"
print(name)

# User-supplied value
name = input("Enter your name: ")
print(name)
```

The second program can work with different names without editing the source code.

## 2. The input function

Python provides the built-in `input()` function to read a line of text from standard input, usually the keyboard when running in a terminal.

### Syntax

```python
variable = input("Prompt message: ")
```

| Part | Meaning |
|---|---|
| `variable` | Name that refers to the returned value |
| `=` | Assignment operator |
| `input()` | Reads a line of text |
| `"Prompt message: "` | Optional message displayed to the user |

### First interactive program

**AIM:** Accept and display a user's name.

**CODE:**

```python
name = input("Enter your name: ")
print("Welcome", name)
```

**OUTPUT (example):**

```text
Enter your name: Akshay
Welcome Akshay
```

The prompt is optional. `input()` without a prompt still reads a line, but the user may not know what to enter.

## 3. How input works

```text
        Program reaches input()
                   |
          Displays the prompt
                   |
           Waits for a line
                   |
      User types and presses Enter
                   |
       Returns text as a string
                   |
       Assigns it to a variable
                   |
         Continues execution
```

```python
name = input("Name: ")
print("Hello", name)
print("Program finished")
```

The two `print()` statements run after the input line is received. The final newline is removed by `input()`, but other spaces are generally preserved.

## 4. Input and data types

**The most important rule: `input()` always returns a string when it successfully reads input.**

```python
value = input("Enter a number: ")
print(value)
print(type(value))
```

```text
Enter a number: 100
100
<class 'str'>
```

| User enters | Returned value | Type |
|---|---|---|
| 100 | `"100"` | `str` |
| 10.5 | `"10.5"` | `str` |
| True | `"True"` | `str` |
| Python | `"Python"` | `str` |
| Only Enter | `""` | `str` |

### Why this matters

```python
a = input("First number: ")
b = input("Second number: ")
print(a + b)
```

```text
First number: 10
Second number: 20
1020
```

Python joins two strings instead of adding numbers. This is called **string concatenation**.

## 5. Type conversion

Type conversion changes a compatible value from one data type into another.

```text
Keyboard --> input() --> "25" (str) --> int() --> 25 (int)
```

### Integer input

```python
quantity = int(input("Enter quantity: "))
print(quantity + 5)
```

```text
Enter quantity: 10
15
```

Python evaluates the inner `input()` first, then converts its result using `int()`.

### Float input

```python
price = float(input("Enter price: "))
print(price * 2)
```

```text
Enter price: 12.5
25.0
```

### String input

```python
city = input("Enter city: ")
print(city)
```

No conversion is needed for ordinary text.

| Desired type | Code | Example input |
|---|---|---|
| String | `input()` | Mumbai |
| Integer | `int(input())` | 100 |
| Float | `float(input())` | 25.5 |
| Complex | `complex(input())` | 2+3j |
| Boolean | `input().strip().lower() == "yes"` | yes |

### Important conversion rules

```python
print(int("25"))       # 25
print(float("25"))     # 25.0
print(int(25.9))        # 25 (truncates toward zero)
```

`int("25.9")` and `int("hello")` raise `ValueError`. Do not convert identifiers such as phone numbers, postal codes or IDs to integers unless arithmetic is actually needed; leading zeros may be lost.

## 6. Multiple inputs

### A. Separate prompts (recommended for beginners)

```python
name = input("Name: ")
marks = int(input("Marks: "))
print(name, marks)
```

### B. Multiple values on one line

`split()` separates a string into a list of strings. Without an argument it splits on whitespace.

```python
a, b = input("Enter two words: ").split()
print(a)
print(b)
```

```text
Enter two words: Hello Python
Hello
Python
```

Exactly two values are required here because there are two variable names.

### C. Multiple integers with map()

```python
a, b = map(int, input("Enter two numbers: ").split())
print("Sum:", a + b)
```

```text
Enter two numbers: 10 20
Sum: 30
```

```text
"10 20" --> split() --> ["10", "20"]
        --> map(int, ...) --> integer values 10, 20
        --> unpack into a and b
```

`map()` applies a function to each item and returns an iterator. Unpacking consumes its values.

### D. Comma-separated input

```python
a, b = map(int, input("Enter two numbers separated by commas: ").split(","))
print(a + b)
```

Example input: `10,20`. Output: `30`.

## 7. Input as collections

### List of words

```python
fruits = input("Enter fruit names: ").split()
print(fruits)
```

Input: `Apple Mango Banana`

Output: `['Apple', 'Mango', 'Banana']`

### List of integers

```python
numbers = list(map(int, input("Enter numbers: ").split()))
print(numbers)
print("Total:", sum(numbers))
```

Input: `10 20 30`

```text
[10, 20, 30]
Total: 60
```

### Tuple input

```python
coordinates = tuple(map(int, input("Coordinates: ").split()))
print(coordinates)
```

Input: `10 20` → `(10, 20)`.

### Set input

```python
unique = set(input("Enter words: ").split())
print(sorted(unique))
```

Input: `apple mango apple` → `['apple', 'mango']` (sorted for predictable display).

### Dictionary input

```python
student = {
    "name": input("Name: "),
    "marks": int(input("Marks: "))
}
print(student)
```

Example output: `{'name': 'Akshay', 'marks': 85}`.

## 8. Cleaning input

Users may accidentally enter spaces or use different capitalization.

| Method | Purpose | Example result |
|---|---|---|
| `.strip()` | Remove surrounding whitespace | `"  Python  "` → `"Python"` |
| `.lower()` | Convert to lowercase | `"YES"` → `"yes"` |
| `.upper()` | Convert to uppercase | `"yes"` → `"YES"` |
| `.split()` | Separate whitespace-delimited words | `"a b"` → `["a", "b"]` |
| `.replace()` | Replace matching text | `"a-b"` → `"a b"` |

```python
name = input("Name: ").strip()
choice = input("Continue? (yes/no): ").strip().lower()
print(name, choice)
```

Cleaning is especially useful for data analytics and CSV-style inputs. Do not remove internal spaces from names unless your task specifically requires it.

## 9. Boolean input

A common mistake is to use `bool(input())` to interpret yes/no answers.

```python
print(bool("False"))  # True
print(bool("no"))     # True
print(bool(""))       # False
```

Any non-empty string is truthy, even the string `"False"`.

### Correct approach

```python
answer = input("Are you a student? (yes/no): ").strip().lower()

if answer == "yes":
    is_student = True
elif answer == "no":
    is_student = False
else:
    is_student = None
    print("Invalid answer")

print(is_student)
```

This explicitly recognizes valid answers instead of treating arbitrary text as a Boolean response.

## 10. Input validation

**Input validation** means checking whether supplied data is acceptable before using it. The following examples introduce conditions, loops and exception handling; you can revisit them after learning those chapters.

### A. Check empty input

```python
name = input("Name: ").strip()
if not name:
    print("Name cannot be empty")
else:
    print("Welcome", name)
```

### B. Validate a numeric range

```python
try:
    marks = int(input("Marks (0-100): "))
    if 0 <= marks <= 100:
        print("Valid marks")
    else:
        print("Marks must be between 0 and 100")
except ValueError:
    print("Enter a whole number")
```

### C. Keep asking until input is valid

```python
while True:
    try:
        quantity = int(input("Positive quantity: "))
        if quantity > 0:
            break
        print("Quantity must be positive")
    except ValueError:
        print("Enter a whole number")

print("Quantity:", quantity)
```

```text
Read input --> Convert --> Validate --> Valid? --> Yes --> Continue
                                          |
                                          No
                                          |
                                    Ask again
```

### D. Default values

```python
city = input("City [Mumbai]: ").strip() or "Mumbai"
print(city)
```

Pressing Enter without supplying a city uses the default. Validate converted numeric values separately if you use defaults for numbers.

## 11. Common errors

| Error or mistake | Cause | Solution |
|---|---|---|
| `1020` instead of `30` | Adding strings | Convert with `int()` |
| `ValueError` | Invalid numeric text | Validate or use `try/except` |
| `TypeError` | Mixing incompatible types | Convert to compatible types |
| Unpacking `ValueError` | Wrong number of items | Check the number of inputs |
| `NameError` | Variable name is undefined | Check spelling and assignment |
| `EOFError` | No more input is available | Provide input or handle end-of-file |
| `KeyboardInterrupt` | User interrupts execution, commonly Ctrl+C | Restart or handle cancellation appropriately |

Avoid using `eval(input())` to parse user input. It can execute arbitrary Python code. Use explicit conversions or a suitable data parser instead.

## 12. Practical programs

### Practical 1 — Personal information card

**AIM:** Accept and display text and numeric information.

**CODE:**

```python
name = input("Name: ")
course = input("Course: ")
roll = input("Roll number: ")
print("Name:", name)
print("Course:", course)
print("Roll number:", roll)
```

**OUTPUT:**

```text
Name: Akshay
Course: BSc IT
Roll number: 007
Name: Akshay
Course: BSc IT
Roll number: 007
```

The roll number is stored as text to preserve leading zeros.

### Practical 2 — Add two numbers

**AIM:** Accept integers and calculate their sum.

**CODE:**

```python
a = int(input("First number: "))
b = int(input("Second number: "))
print("Sum:", a + b)
```

**OUTPUT:**

```text
First number: 10
Second number: 20
Sum: 30
```

### Practical 3 — Rectangle area calculator

**AIM:** Accept decimal measurements.

**CODE:**

```python
length = float(input("Length: "))
width = float(input("Width: "))
print("Area:", length * width)
```

**OUTPUT:**

```text
Length: 5.5
Width: 4
Area: 22.0
```

### Practical 4 — Student marks calculator

**AIM:** Accept multiple numbers and calculate their average.

**CODE:**

```python
marks = list(map(float, input("Enter three marks: ").split()))
if len(marks) == 3 and all(0 <= m <= 100 for m in marks):
    print("Average:", sum(marks) / len(marks))
else:
    print("Enter exactly three valid marks")
```

**OUTPUT:**

```text
Enter three marks: 80 90 85
Average: 85.0
```

This example checks the count and range but assumes the supplied values are numeric.

### Practical 5 — Simple bill generator

**AIM:** Combine string, integer and decimal input.

**CODE:**

```python
product = input("Product: ")
price = float(input("Price: "))
quantity = int(input("Quantity: "))
print(f"{product}: Rs. {price * quantity:.2f}")
```

**OUTPUT:**

```text
Product: Notebook
Price: 50
Quantity: 4
Notebook: Rs. 200.00
```

This is a learning example; real billing systems should validate values and use exact decimal arithmetic where appropriate.

### Practical 6 — Basic dataset summary

**AIM:** Accept a series of numbers and calculate useful statistics.

**CODE:**

```python
values = list(map(float, input("Enter values: ").split()))
if values:
    print("Count:", len(values))
    print("Total:", sum(values))
    print("Minimum:", min(values))
    print("Maximum:", max(values))
    print("Average:", sum(values) / len(values))
else:
    print("No values entered")
```

**OUTPUT:**

```text
Enter values: 10 20 30
Count: 3
Total: 60.0
Minimum: 10.0
Maximum: 30.0
Average: 20.0
```

This is a small foundation for data analytics. The example assumes numeric input.

## 13. Advanced input methods

Learn these later when you are comfortable with basic input.

| Method | Use |
|---|---|
| `input()` | Read one line of interactive text |
| `sys.stdin.readline()` | Read one line directly from standard input |
| `sys.argv` | Receive command-line arguments |
| `argparse` | Build structured command-line interfaces |
| `open()` | Read information from files |

### Standard input

```python
import sys

line = sys.stdin.readline()
print(line.rstrip("\n"))
```

Unlike `input()`, `readline()` normally retains the line ending and returns an empty string at end-of-file.

### Command-line arguments

```python
# main.py
import sys

if len(sys.argv) > 1:
    print("Hello", sys.argv[1])
else:
    print("Provide a name")
```

Run: `python main.py Akshay`

Output: `Hello Akshay`

### Running programs in VS Code

1. Create a folder named `04-Input-in-Python`.
2. Create a file named `main.py` inside it.
3. Write and save your Python code.
4. Open the integrated terminal in that folder.
5. Run `python main.py` (or `py main.py` on Windows if needed).
6. Enter your values in the terminal when prompted.

If the editor's output panel does not accept typing, run your program in the terminal instead.

## 14. Practice questions and projects

| No. | Exercise | Level |
|---|---|---|
| 1 | Accept and display a name | Basic |
| 2 | Add, subtract and multiply two entered numbers | Basic |
| 3 | Calculate rectangle area | Basic |
| 4 | Convert Celsius to Fahrenheit | Basic |
| 5 | Convert minutes into hours and remaining minutes | Basic |
| 6 | Accept five subject marks and calculate their average | Basic |
| 7 | Accept a list of integers on one line | Intermediate |
| 8 | Remove duplicate entered words | Intermediate |
| 9 | Create a student dictionary from input | Intermediate |
| 10 | Validate a yes/no answer | Intermediate |
| 11 | Reject empty names | Intermediate |
| 12 | Keep asking until a valid integer is supplied | Intermediate |
| 13 | Build a menu-driven calculator | Challenge |
| 14 | Build a sales summary calculator | Challenge |
| 15 | Build a shopping bill generator with validation | Challenge |

### Suggested GitHub structure

```text
04-Input-in-Python/
├── README.md
├── 01_basic_input.py
├── 02_numeric_input.py
├── 03_multiple_inputs.py
├── 04_collection_input.py
├── 05_input_validation.py
└── projects/
    ├── marks_calculator.py
    ├── billing_system.py
    └── dataset_summary.py
```

## 15. Interview questions

| Question | Short answer |
|---|---|
| What is input? | Information supplied to a program. |
| What does `input()` do? | Reads a line of text from standard input. |
| What is its return type? | `str` on successful input. |
| How do you accept an integer? | `int(input())`. |
| How do you accept a decimal number? | `float(input())`. |
| Is the input prompt mandatory? | No. |
| What happens when only Enter is pressed? | An empty string is returned. |
| What does `split()` do? | Separates text into a list of strings. |
| What does `map(int, ...)` do? | Produces an iterator of converted integers. |
| What does `strip()` do? | Removes surrounding whitespace by default. |
| Why does `bool("False")` return True? | The string is non-empty. |
| What is input validation? | Checking whether supplied data is acceptable. |
| What happens with `int("abc")`? | It raises `ValueError`. |
| Why avoid `eval(input())`? | It can execute arbitrary code. |
| How do you read multiple integers? | `list(map(int, input().split()))`. |

## 16. Revision mind map

```text
INPUT IN PYTHON
├── input()
│   ├── Optional prompt
│   ├── Reads a line
│   └── Returns string
├── Type conversion
│   ├── int()
│   ├── float()
│   └── Explicit Boolean comparison
├── Multiple values
│   ├── split()
│   ├── map()
│   └── Unpacking
├── Collections
│   ├── list
│   ├── tuple
│   ├── set
│   └── dict
└── Validation
    ├── strip() / lower()
    ├── Conditions
    ├── try / except
    └── Retry loops
```

### Ten golden points to remember

1. Input makes programs interactive.
2. `input()` returns a string.
3. Use `int()` for whole numbers.
4. Use `float()` for floating-point numbers.
5. Use `split()` for multiple values on one line.
6. Use `map()` to apply conversion to multiple items.
7. Use `strip()` to remove surrounding spaces.
8. Do not use `bool(input())` to interpret yes/no answers.
9. Validate input before processing it.
10. Practice by building interactive programs, not just memorizing syntax.

**Final concept:** Input → Convert → Validate → Process → Output.

**Next recommended topic:** Operators in Python (then output formatting, conditions and loops).
