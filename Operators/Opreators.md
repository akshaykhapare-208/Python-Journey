# Chapter 05 — Operators in Python 🐍

Beginner-friendly notes with simple explanations, diagrams, practical programs, exercises and interview questions.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Arithmetic operators](#2-arithmetic-operators)
3. [Assignment operators](#3-assignment-operators)
4. [Comparison operators](#4-comparison-operators)
5. [Logical operators](#5-logical-operators)
6. [Membership operators](#6-membership-operators)
7. [Identity operators](#7-identity-operators)
8. [Bitwise operators](#8-bitwise-operators)
9. [Operator precedence](#9-operator-precedence)
10. [Operators with different data types](#10-operators-with-different-data-types)
11. [Advanced concepts](#11-advanced-concepts)
12. [Practical programs](#12-practical-programs)
13. [Common mistakes](#13-common-mistakes)
14. [Practice questions](#14-practice-questions)
15. [Interview questions](#15-interview-questions)
16. [Revision mind map](#16-revision-mind-map)

## 1. Introduction

**Definition:** An operator is a symbol or keyword that performs an operation on one or more values.

Think of operators as tools in a calculator: addition, subtraction, comparison and so on.

```python
result = 10 + 20
print(result)
```

Output: `30`

```text
      10     +     20
       │     │      │
   Operand Operator Operand
       └─────┴──────┘
          Expression
              ↓
             30
```

- **Operator:** Performs the operation, such as `+`.
- **Operand:** A value on which an operator acts, such as `10`.
- **Expression:** A combination of values and operators that produces a value, such as `10 + 20`.
- **Assignment:** Binds a name to a value, such as `result = 30`.

### Types of operators

| Category | Purpose | Examples |
|---|---|---|
| Arithmetic | Perform calculations | `+`, `-`, `*`, `/`, `//`, `%`, `**` |
| Assignment | Assign or update values | `=`, `+=`, `-=` |
| Comparison | Compare values | `==`, `!=`, `>`, `<` |
| Logical | Combine or reverse conditions | `and`, `or`, `not` |
| Membership | Check whether a value exists in a collection | `in`, `not in` |
| Identity | Check whether references point to the same object | `is`, `is not` |
| Bitwise | Work with binary bits | `&`, `\|`, `^`, `~`, `<<`, `>>` |

## 2. Arithmetic operators

Arithmetic operators perform mathematical calculations.

| Operator | Name | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 3` | 13 |
| `-` | Subtraction | `10 - 3` | 7 |
| `*` | Multiplication | `10 * 3` | 30 |
| `/` | True division | `10 / 3` | 3.3333333333333335 |
| `//` | Floor division | `10 // 3` | 3 |
| `%` | Modulo | `10 % 3` | 1 |
| `**` | Exponentiation | `2 ** 3` | 8 |

```python
a = 10
b = 3
print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

Output:

```text
13
7
30
3.3333333333333335
3
1
1000
```

### Division vs floor division vs modulo

Imagine distributing 10 pencils equally among 3 students.

```text
Student A:  ✏ ✏ ✏
Student B:  ✏ ✏ ✏
Student C:  ✏ ✏ ✏
Remaining:  ✏

10 / 3  = 3.333...  (ordinary division)
10 // 3 = 3         (whole groups)
10 % 3  = 1         (remainder)
```

Floor division rounds down toward negative infinity, not toward zero.

```python
print(-10 // 3)  # -4
print(-10 % 3)   # 2
```

For integers with a nonzero divisor, `a == (a // b) * b + a % b`.

### Modulo in everyday programming

```python
print(12 % 2)  # 0: even number
print(13 % 2)  # 1: odd number

minutes = 135
print(minutes // 60, minutes % 60)
```

Output: `0`, `1`, and `2 15` on separate lines.

### Exponentiation

```python
print(2 ** 3)    # 2 × 2 × 2 = 8
print(25 ** 0.5) # 5.0 (square root)
```

Do not use `^` for powers. In Python, it means bitwise XOR.

## 3. Assignment operators

Assignment operators assign or update values.

```python
score = 100
score += 10
print(score)
```

Output: `110`

| Operator | Example | Equivalent for ordinary numbers | Result starting at x = 10 |
|---|---|---|---|
| `=` | `x = 3` | Assign 3 | 3 |
| `+=` | `x += 3` | `x = x + 3` | 13 |
| `-=` | `x -= 3` | `x = x - 3` | 7 |
| `*=` | `x *= 3` | `x = x * 3` | 30 |
| `/=` | `x /= 3` | `x = x / 3` | 3.3333333333333335 |
| `//=` | `x //= 3` | `x = x // 3` | 3 |
| `%=` | `x %= 3` | `x = x % 3` | 1 |
| `**=` | `x **= 3` | `x = x ** 3` | 1000 |

Each row begins with a fresh value of x = 10.

```python
stock = 50
stock += 20  # New stock
stock -= 15  # Items sold
print(stock)
```

Output: `55`

Python does not provide increment and decrement operators like Java's `++` and `--`. Use `x += 1` and `x -= 1`.

For mutable objects, augmented assignment can modify an object in place, rather than creating a new one.

## 4. Comparison operators

Comparison operators compare values and normally return Boolean results: `True` or `False`.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | Equal to | `10 == 10` | True |
| `!=` | Not equal to | `10 != 5` | True |
| `>` | Greater than | `10 > 5` | True |
| `<` | Less than | `10 < 5` | False |
| `>=` | Greater than or equal to | `10 >= 10` | True |
| `<=` | Less than or equal to | `10 <= 5` | False |

```python
marks = 75
print(marks >= 35)
```

Output: `True`

### = vs ==

```python
x = 10       # Assignment
print(x == 10)  # Comparison
```

### Chained comparison

```python
marks = 85
print(0 <= marks <= 100)
```

Output: `True`

For simple variables, this is equivalent to `0 <= marks and marks <= 100`. In a chained comparison, each middle expression is evaluated only once.

## 5. Logical operators

Logical operators combine conditions. Imagine checking two requirements before completing a task.

| Operator | Meaning for Boolean operands | Example | Result |
|---|---|---|---|
| `and` | Both must be true | `True and False` | False |
| `or` | At least one must be true | `True or False` | True |
| `not` | Reverses truth | `not True` | False |

### Truth table

| A | B | A and B | A or B |
|---|---|---|---|
| True | True | True | True |
| True | False | False | True |
| False | True | False | True |
| False | False | False | False |

| A | not A |
|---|---|
| True | False |
| False | True |

### AND example

```python
marks = 75
attendance = 80
print(marks >= 35 and attendance >= 75)
```

Output: `True`. Both requirements are satisfied.

### OR example

```python
has_python_skill = True
has_sql_skill = False
print(has_python_skill or has_sql_skill)
```

Output: `True`. At least one condition is satisfied.

### NOT example

```python
completed = False
print(not completed)
```

Output: `True`.

### Truthiness and short-circuit evaluation

Empty strings, empty collections, zero and None are false in Boolean contexts.

```python
print(bool(""))        # False
print(bool("False"))   # True (nonempty string)
print(bool(0))         # False
```

Python stops evaluating an AND expression if the first operand is falsy, and an OR expression if the first operand is truthy.

```python
divisor = 0
print(divisor != 0 and 10 / divisor > 2)
```

Output: `False`, without division by zero.

Unlike `not`, the operators `and` and `or` can return an operand rather than a Boolean.

```python
print("" or "Unknown")  # Unknown
print("Python" and 5)   # 5
```

## 6. Membership operators

Membership operators check whether a value is present in a collection or text.

| Operator | Meaning |
|---|---|
| `in` | Value is present |
| `not in` | Value is absent |

```python
languages = ["Python", "Java", "SQL"]
print("Python" in languages)
print("C++" not in languages)
print("Py" in "Python")
```

Output:

```text
True
True
True
```

For dictionaries, membership checks keys by default.

```python
student = {"name": "Akshay", "marks": 85}
print("name" in student)             # True
print("Akshay" in student)           # False
print("Akshay" in student.values())  # True
```

Useful for searching products, checking column names and verifying records.

## 7. Identity operators

Identity operators check whether two names refer to the same object.

| Operator | Meaning |
|---|---|
| `is` | Same object |
| `is not` | Different objects |

```python
a = [10, 20]
b = [10, 20]
c = a

print(a == b)
print(a is b)
print(a is c)
```

Output:

```text
True
False
True
```

```text
a ───┐
     ├──→ [10, 20]  Object 1
c ───┘

b ──────→ [10, 20]  Object 2
```

- `==` compares values.
- `is` compares object identity.

Use `is None` to check for None. Do not use `is` to compare ordinary numbers or strings because object reuse is not guaranteed.

```python
result = None
print(result is None)  # True
```

## 8. Bitwise operators

Bitwise operators work with individual binary digits of integers. A bit is either 0 or 1.

```text
Decimal 5 = 0101
Decimal 3 = 0011
```

| Operator | Name | Example | Result |
|---|---|---|---|
| `&` | AND | `5 & 3` | 1 |
| `\|` | OR | `5 \| 3` | 7 |
| `^` | XOR | `5 ^ 3` | 6 |
| `~` | NOT (complement) | `~5` | -6 |
| `<<` | Left shift | `5 << 1` | 10 |
| `>>` | Right shift | `5 >> 1` | 2 |

### Bitwise AND

A result bit is 1 only when both corresponding bits are 1.

```text
  0101  (5)
& 0011  (3)
------
  0001  (1)
```

### Bitwise OR

A result bit is 1 when at least one corresponding bit is 1.

```text
  0101  (5)
| 0011  (3)
------
  0111  (7)
```

### Bitwise XOR

A result bit is 1 when corresponding bits are different.

```text
  0101  (5)
^ 0011  (3)
------
  0110  (6)
```

### Bitwise NOT

Flips bits. Python integers behave as if they have infinitely many sign bits, so `~x = -x - 1`.

```python
print(~5)  # -6
```

### Left and right shifts

```text
Left shift:  0101 → 1010  (5 → 10)
Right shift: 0101 → 0010  (5 → 2)
```

Left shift by n multiplies an integer by 2**n. Right shift by n performs floor division by 2**n.

```python
print(bin(5))
print(5 << 1)
print(5 >> 1)
```

Output:

```text
0b101
10
2
```

Bitwise operations are helpful in systems programming, flags and binary data processing. Beginners can revisit them after mastering basic operators.

## 9. Operator precedence

Precedence determines which operations happen first.

```python
print(10 + 5 * 2)    # 20
print((10 + 5) * 2)  # 30
```

```text
10 + 5 * 2
     └───┘ = 10
10 + 10
   ↓
  20
```

Common operators from highest to lowest precedence:

| Priority | Operators |
|---|---|
| 1 | Parenthesized expressions |
| 2 | `**` |
| 3 | Unary `+`, `-`, `~` |
| 4 | `*`, `/`, `//`, `%`, `@` |
| 5 | `+`, `-` |
| 6 | `<<`, `>>` |
| 7 | `&` |
| 8 | `^` |
| 9 | Bitwise OR |
| 10 | Comparisons, identity, membership |
| 11 | `not` |
| 12 | `and` |
| 13 | `or` |

Most binary operators at the same precedence group left to right. Exponentiation groups right to left. Comparisons support chaining.

```python
print(20 - 5 - 3)  # 12
print(2 ** 3 ** 2) # 512 (2 ** (3 ** 2))
print(-2 ** 2)     # -4
print((-2) ** 2)   # 4
```

Use parentheses to make complex expressions easy to read.

## 10. Operators with different data types

An operator's behavior can depend on the operands' types.

| Expression | Result | Meaning |
|---|---|---|
| `10 + 20` | 30 | Number addition |
| `"10" + "20"` | "1020" | String concatenation |
| `"Hi" * 3` | "HiHiHi" | String repetition |
| `[1, 2] + [3]` | [1, 2, 3] | List concatenation |
| `[0] * 3` | [0, 0, 0] | List repetition |
| `{1, 2} & {2, 3}` | {2} | Set intersection |
| `10 + 2.5` | 12.5 | Mixed numeric arithmetic |

```python
print("Hello" + " Python")
print("Python " * 3)
print([1, 2] + [3, 4])
```

Adding an integer directly to a string raises TypeError.

```python
print("Score: " + str(85))  # Score: 85
```

### Set operators

```python
a = {1, 2, 3}
b = {3, 4, 5}
print(sorted(a | b))  # [1, 2, 3, 4, 5] union
print(sorted(a & b))  # [3] intersection
print(sorted(a - b))  # [1, 2] difference
print(sorted(a ^ b))  # [1, 2, 4, 5] symmetric difference
```

## 11. Advanced concepts

Learn these after you are comfortable with the basic categories.

### Unary and binary operators

- Unary: works with one operand, e.g. `-10`, `not True`.
- Binary: works with two operands, e.g. `10 + 20`.

### Conditional expression

```python
marks = 75
result = "Pass" if marks >= 35 else "Fail"
print(result)
```

Output: `Pass`. The expression selects one of two values based on a condition.

### Assignment expression (walrus operator)

Introduced in Python 3.8, `:=` assigns a name and produces the assigned value within an expression.

```python
if (length := len("Python")) > 5:
    print(length)
```

Output: `6`. Ordinary assignment is usually clearer for beginner programs.

### Matrix multiplication

The `@` operator is used for matrix multiplication by supporting types, such as NumPy arrays. Ordinary Python lists do not implement matrix multiplication with `@`.

### Operator overloading

Classes can define how operators behave on objects. For example, Python uses different addition behavior for integers and strings. Revisit custom operator behavior when studying object-oriented programming.

## 12. Practical programs

Run each example separately in your Python editor.

### Practical 1 — Basic calculator

**AIM:** Perform arithmetic on two numbers.

**CODE:**

```python
a = int(input("First number: "))
b = int(input("Second number: "))

print("Sum:", a + b)
print("Difference:", a - b)
print("Product:", a * b)
if b != 0:
    print("Division:", a / b)
else:
    print("Cannot divide by zero")
```

**OUTPUT:**

```text
First number: 10
Second number: 2
Sum: 12
Difference: 8
Product: 20
Division: 5.0
```

### Practical 2 — Even or odd

**AIM:** Use the modulo operator to check a number.

**CODE:**

```python
number = int(input("Number: "))
print("Is even:", number % 2 == 0)
```

**OUTPUT:**

```text
Number: 12
Is even: True
```

### Practical 3 — Student result

**AIM:** Combine comparison and logical operators.

**CODE:**

```python
marks = 85
attendance = 90
eligible = marks >= 35 and attendance >= 75
print("Eligible:", eligible)
```

**OUTPUT:** `Eligible: True`

### Practical 4 — Convert minutes into hours

**AIM:** Use floor division and modulo together.

**CODE:**

```python
minutes = 145
hours = minutes // 60
remaining = minutes % 60
print(hours, "hours", remaining, "minutes")
```

**OUTPUT:** `2 hours 25 minutes`

### Practical 5 — Discount calculator

**AIM:** Apply arithmetic and assignment operators.

**CODE:**

```python
price = 500
discount = 10
price -= price * discount / 100
print("Final price:", price)
```

**OUTPUT:** `Final price: 450.0`

For actual monetary applications, consider exact decimal arithmetic and appropriate rounding rules.

### Practical 6 — Search for a product

**AIM:** Use a membership operator.

**CODE:**

```python
products = ["Laptop", "Keyboard", "Mouse"]
product = input("Search product: ")
print("Available:", product in products)
```

**OUTPUT:**

```text
Search product: Mouse
Available: True
```

### Practical 7 — Sales growth (data analytics)

**AIM:** Calculate the percentage change in sales.

**CODE:**

```python
previous_sales = 1000
current_sales = 1250
if previous_sales != 0:
    growth = (current_sales - previous_sales) / previous_sales * 100
    print("Growth:", growth, "%")
```

**OUTPUT:** `Growth: 25.0 %`

## 13. Common mistakes

| Mistake | Correct approach |
|---|---|
| Using = to compare values | Use == |
| Using ^ for a power | Use ** |
| Expecting / to return an integer | Use // for floor division |
| Assuming // always truncates toward zero | It rounds toward negative infinity |
| Dividing by zero | Check the divisor first |
| Adding numeric input as strings | Convert with int() or float() |
| Using is for value comparison | Use == |
| Using & instead of and for ordinary conditions | Use and |
| Forgetting operator precedence | Use parentheses |
| Assuming and and or always return Booleans | They may return operand values |

## 14. Practice questions

Try these without looking for solutions.

| No. | Task | Level |
|---|---|---|
| 1 | Perform all seven arithmetic operations on two numbers | Basic |
| 2 | Calculate the area and perimeter of a rectangle | Basic |
| 3 | Find the remainder of a division | Basic |
| 4 | Find the square and cube of a number | Basic |
| 5 | Check whether a number is divisible by 5 | Basic |
| 6 | Convert seconds into minutes and remaining seconds | Basic |
| 7 | Update a product's stock using += and -= | Basic |
| 8 | Compare two student scores | Basic |
| 9 | Check whether marks are between 0 and 100 | Basic |
| 10 | Check whether a word exists in a list | Basic |
| 11 | Check whether a dictionary contains a key | Basic |
| 12 | Predict the result of 5 + 3 * 2 ** 2 | Intermediate |
| 13 | Explain the difference between is and == using lists | Intermediate |
| 14 | Calculate 6 & 3 in binary | Intermediate |
| 15 | Build a sales growth calculator with a zero check | Intermediate |
| 16 | Build a simple shopping bill with discount | Intermediate |

### Mini projects

- Basic calculator
- Time converter
- Student eligibility checker
- Shopping bill generator
- Product search
- Sales growth calculator

## 15. Interview questions

| Question | Short answer |
|---|---|
| What is an operator? | A symbol or keyword that performs an operation. |
| What is an operand? | A value on which an operator acts. |
| What is the difference between = and ==? | Assignment versus value comparison. |
| What does / return for two integers? | A float. |
| What does // do? | Floor division. |
| What is the use of %? | Computing a remainder. |
| Which operator calculates powers? | ** |
| What are logical operators? | and, or and not. |
| What is short-circuit evaluation? | Skipping the second operand when the first determines the result. |
| What are membership operators? | in and not in. |
| What is the difference between is and ==? | Object identity versus value equality. |
| What is the difference between & and and? | Bitwise AND versus logical AND. |
| What does precedence mean? | The grouping priority of operators in an expression. |
| What does 2 ** 3 ** 2 equal? | 512. |
| Does Python have ++ and -- increment operators? | No; use += 1 and -= 1. |

## 16. Revision mind map

```text
OPERATORS IN PYTHON
├── Arithmetic      + - * / // % **
├── Assignment      = += -= *= /=
├── Comparison      == != > < >= <=
├── Logical         and or not
├── Membership      in, not in
├── Identity        is, is not
├── Bitwise         & | ^ ~ << >>
└── Key concepts
    ├── Operands and expressions
    ├── Precedence and grouping
    ├── Truthiness
    └── Short-circuit evaluation
```

### 10 golden points to remember

1. Operators perform operations on values.
2. Arithmetic operators are used for calculations.
3. Assignment binds a variable name to a value.
4. Comparison operators help make decisions.
5. Logical operators combine conditions.
6. Membership checks whether values are present.
7. Identity is different from value equality.
8. Modulo helps check divisibility.
9. Parentheses make the order of operations clear.
10. Always test boundary cases, including zero and empty values.

### Suggested GitHub folder

```text
05-Operators-in-Python/
├── README.md
├── 01_arithmetic.py
├── 02_assignment.py
├── 03_comparison.py
├── 04_logical.py
├── 05_membership.py
├── 06_identity.py
├── 07_bitwise.py
├── 08_precedence.py
└── projects/
    ├── calculator.py
    ├── time_converter.py
    └── sales_growth.py
```

### Learning checklist

- [ ] Understand all seven main operator categories.
- [ ] Practice arithmetic and comparisons.
- [ ] Understand how logical conditions work.
- [ ] Predict outputs using precedence rules.
- [ ] Complete the practical programs independently.

**Next topic:** Conditional Statements in Python.
