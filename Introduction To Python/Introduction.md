# Introduction to Python 🐍

A beginner-friendly guide to Python, with definitions, examples, diagrams, practice programs and interview questions.

## Table of Contents

1. [What is Python?](#1-what-is-python)
2. [History](#2-history-of-python)
3. [Features](#3-features-of-python)
4. [Why learn Python?](#4-why-learn-python)
5. [Applications](#5-applications-of-python)
6. [How Python works](#6-how-python-works-internally)
7. [Terminology](#7-understanding-python-terminology)
8. [Development environment](#8-python-development-environment)
9. [Installation](#9-installing-and-running-python)
10. [First program](#10-your-first-python-program)
11. [Execution modes](#11-python-execution-modes)
12. [Syntax](#12-basic-rules-of-python-syntax)
13. [Comments](#13-comments-in-python)
14. [Keywords](#14-python-keywords)
15. [Advantages and disadvantages](#15-advantages-and-disadvantages)
16. [Practice programs](#16-basic-python-practice-programs)
17. [Mind map](#17-mind-map)
18. [Revision points](#18-ten-important-points-to-remember)
19. [Interview questions](#19-basic-interview-questions)
20. [Learning progress](#20-python-learning-progress)

## 1. What is Python?

Python is a **high-level, general-purpose, interpreted programming language** used to develop software, automate tasks, analyze data and build artificial intelligence applications. Its simple, readable syntax makes it suitable for beginners.

**Definition for notes:** Python is a high-level, interpreted programming language that supports object-oriented programming and emphasizes simplicity and code readability.

## 2. History of Python

| Information | Details |
|---|---|
| Creator | Guido van Rossum |
| Development started | 1989 |
| First released | 1991 |
| Developed in | Netherlands |
| File extension | `.py` |
| License | Open source |
| Influenced by | ABC programming language |
| Name inspired by | Monty Python's Flying Circus |

Python was named after a comedy television show, not the snake.

## 3. Features of Python

| Feature | Explanation |
|---|---|
| Easy to learn | Simple, readable syntax |
| High-level | No need to directly manage hardware |
| Interpreted | Executes through a Python runtime |
| Open source | Free to use and modify |
| Portable | Works on Windows, Linux and macOS |
| Dynamically typed | No need to manually declare variable types |
| Object-oriented | Supports classes and objects |
| General-purpose | Useful for many kinds of applications |
| Large standard library | Many ready-to-use features |
| Extensible | Can work with languages such as C and C++ |

## 4. Why Learn Python?

Python lets you concentrate on problem-solving rather than complicated syntax.

**Java:**

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

**Python:**

```python
print("Hello World")
```

Both produce:

```text
Hello World
```

## 5. Applications of Python

```text
                     PYTHON
                        |
    +-----------+-------+-------+-----------+
    |           |               |           |
   AI &       Data             Web       Automation
    ML      Analytics      Development
    |           |               |           |
 TensorFlow   Pandas          Django      pathlib
 PyTorch      NumPy           Flask       openpyxl
 Scikit-learn Matplotlib      FastAPI     Selenium
```

| Field | Applications |
|---|---|
| Artificial Intelligence | Chatbots and intelligent applications |
| Machine Learning | Predictions and recommendation systems |
| Data Analytics | Cleaning, analyzing and visualizing data |
| Data Science | Statistical analysis and predictive models |
| Web Development | Backend servers and APIs |
| Automation | Repetitive computer tasks |
| Cybersecurity | Security analysis and defensive tools |
| Game Development | Simple games using Pygame |
| Software Testing | Automated application testing |
| Desktop Applications | GUI applications using Tkinter |
| Scientific Computing | Mathematical and scientific calculations |
| Internet of Things | Sensors and connected devices |

## 6. How Python Works Internally

The processor understands machine instructions, not ordinary Python source code directly. In CPython, the standard implementation, execution follows this process:

```text
       Programmer
            ↓
    Python Source Code (.py)
            ↓
     Python Compiler
            ↓
         Bytecode
            ↓
  Python Virtual Machine
            ↓
          Output
```

| Stage | Explanation |
|---|---|
| Source code | Instructions written by the programmer |
| Compiler | Converts source code into bytecode |
| Bytecode | Intermediate instructions understood by the runtime |
| Python Virtual Machine | Executes bytecode |
| Output | Result of the program |

Python is commonly called interpreted, although CPython internally uses both compilation and interpretation.

## 7. Understanding Python Terminology

### High-level language

Write instructions without directly managing hardware or machine code.

```python
print(10 + 20)
```

### Dynamically typed language

Python determines the types of objects at runtime.

```python
x = 100
name = "Python"
price = 99.50
```

These values are an integer, string and floating-point number respectively.

### General-purpose language

Useful for websites, automation, AI, data analytics and many other tasks.

### Object-oriented language

Supports classes and objects, as well as procedural and functional programming.

### Platform-independent

The same program can generally run across operating systems when the necessary environment and dependencies are available.

```text
          Python Code
               |
     +---------+---------+
     ↓         ↓         ↓
  Windows    Linux     macOS
```

## 8. Python Development Environment

| Tool | Purpose |
|---|---|
| Python Interpreter | Executes Python programs |
| VS Code | Editor for writing and managing code |
| IDLE | Basic Python development environment |
| PyCharm | Python IDE |
| Jupyter Notebook | Interactive coding and data analysis |
| Google Colab | Runs Python in the browser |
| Terminal | Runs commands and programs |
| pip | Installs external Python packages |
| Git | Tracks changes to code |
| GitHub | Hosts repositories and projects |

**Recommended beginner setup:** Python 3 + VS Code + Python extension.

## 9. Installing and Running Python

Download Python from [python.org](https://www.python.org/downloads/). On Windows, enable **Add Python to PATH** if the installer offers it.

Check the installation in your terminal:

```bash
python --version
```

Alternatively, on Windows:

```bash
py --version
```

Suggested folder structure:

```text
PYTHON-LEARNING/
├── 01-Introduction/
│   ├── main.py
│   └── README.md
├── 02-Variables/
├── 03-Data-Types/
├── 04-Operators/
└── 05-Conditions/
```

Create `main.py`:

```python
print("Hello World")
```

Run it in the terminal from its folder:

```bash
python main.py
```

## 10. Your First Python Program

**AIM:** Display a message.

**CODE:**

```python
print("Hello World")
print("I am learning Python")
```

**OUTPUT:**

```text
Hello World
I am learning Python
```

| Element | Meaning |
|---|---|
| `print` | Built-in function that displays output |
| `()` | Parentheses containing arguments |
| `"Hello World"` | String or text value |
| Quotation marks | Surround text literals |

Each `print()` displays output on a new line by default.

## 11. Python Execution Modes

### Interactive mode

Enter instructions directly into the Python shell and get immediate results.

```pycon
>>> 10 + 20
30
>>> print("Hello")
Hello
```

### Script mode

Write instructions in a `.py` file and execute it.

```python
# main.py
a = 10
b = 20
print(a + b)
```

```bash
python main.py
```

| Interactive mode | Script mode |
|---|---|
| Immediate results | Executes a saved program |
| Useful for testing | Useful for projects |
| Code entered in shell | Code written in file |
| Suitable for experiments | Suitable for application development |

## 12. Basic Rules of Python Syntax

Syntax means the rules for writing valid instructions.

### Case sensitivity

```python
name = "Python"
Name = "Java"
print(name)
print(Name)
```

Output: `Python` followed by `Java` on a new line. The variable names are different.

### Indentation

Spaces at the start of a line define blocks of code. Four spaces per indentation level is the standard convention.

Correct:

```python
if 10 > 5:
    print("Correct")
```

Incorrect (causes an indentation error):

```python
if 10 > 5:
print("Correct")
```

### Semicolons are not required

```python
print("Hello")
print("Python")
```

### Strings require quotation marks

```python
print("Hello")
print('Hello')
```

## 13. Comments in Python

Comments explain code and are not executed.

```python
# This is a comment
print("Hello Python")
```

For multiple lines, use `#` on each line:

```python
# This program displays
# a simple welcome message
# using the print function
print("Welcome")
```

Triple-quoted strings are string literals, not true comments. They may be used as docstrings in appropriate locations.

```python
"""This is a multiline string.
It can also be a docstring in appropriate locations.
"""
```

## 14. Python Keywords

Keywords are reserved words with special meanings. They cannot be used as ordinary variable names.

| Keyword | Purpose |
|---|---|
| `if` | Check a condition |
| `else` | Alternative branch |
| `elif` | Check another condition |
| `for` | Create a loop |
| `while` | Repeat based on a condition |
| `def` | Define a function |
| `class` | Define a class |
| `return` | Return a value |
| `import` | Import a module |
| `True` | Boolean true |
| `False` | Boolean false |
| `None` | Absence of a value |
| `try` | Exception handling |
| `except` | Handle an exception |
| `break` | Exit a loop |
| `continue` | Skip to the next iteration |

Display Python's keywords:

```python
import keyword
print(keyword.kwlist)
```

## 15. Advantages and Disadvantages

| Advantages | Disadvantages |
|---|---|
| Easy to learn | Often slower than compiled C or C++ |
| Readable syntax | Can consume more memory |
| Free and open source | Less common in native mobile development |
| Large developer community | Not ideal for low-level system programming |
| Extensive libraries | Some type errors appear at runtime |
| Rapid application development | Dependency management can become complicated |
| Multiple programming styles | Pure Python can be slower for CPU-intensive tasks |
| Useful across IT fields | Not commonly used for browser frontend development |

## 16. Basic Python Practice Programs

### Program 1 — Display personal information

```python
print("Name: Akshay")
print("Course: BSc IT")
print("Language: Python")
```

### Program 2 — Perform calculations

```python
print(10 + 5)
print(10 - 5)
print(10 * 5)
print(10 / 5)
```

Output:

```text
15
5
50
2.0
```

### Program 3 — Accept user input

```python
name = input("Enter your name: ")
print("Welcome", name)
```

Output:

```text
Enter your name: Akshay
Welcome Akshay
```

### Program 4 — Add two numbers

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
print("Sum:", a + b)
```

Output:

```text
Enter first number: 10
Enter second number: 20
Sum: 30
```

## 17. Mind Map

```text
                    INTRODUCTION TO PYTHON
                              |
        +-------------+-------+--------+--------------+
        |             |                |              |
      Basics       Features         Execution     Applications
        |             |                |              |
    Definition    High-level       Source Code       AI/ML
    History       Interpreted      Compilation       Data Science
    Syntax        Open Source      Bytecode          Web Development
    Comments      Portable         Execution         Automation
    Keywords      Dynamic Typing   Output            Testing
        |
        ↓
    Development Tools
        ├── Python Interpreter
        ├── VS Code
        ├── Terminal
        ├── pip
        └── Git & GitHub
```

## 18. Ten Important Points to Remember

1. Python was created by Guido van Rossum and released in 1991.
2. Python is a high-level, general-purpose programming language.
3. Python is free and open source.
4. Python files use the `.py` extension.
5. Python is dynamically typed and case-sensitive.
6. Python uses indentation to define blocks of code.
7. `print()` displays output.
8. `input()` accepts user input as text.
9. `#` is used to write comments.
10. Python is widely used in AI, analytics, automation and web development.

## 19. Basic Interview Questions

| Question | Short answer |
|---|---|
| What is Python? | A high-level, general-purpose programming language. |
| Who developed Python? | Guido van Rossum. |
| When was Python released? | 1991. |
| Is Python compiled or interpreted? | CPython compiles to bytecode and interprets it. |
| Is Python case-sensitive? | Yes. |
| What is the Python file extension? | `.py` |
| What is indentation? | Spaces used to define code blocks. |
| What is dynamic typing? | Types belong to objects and are determined at runtime. |
| What is pip? | A package installation tool for Python. |
| What is a comment? | Explanatory text that is not executed. |
| Is Python object-oriented? | Yes, it supports OOP and other paradigms. |
| What is Python bytecode? | Intermediate instructions executed by the runtime. |

## 20. Python Learning Progress

| Chapter | Topic | Status |
|---|---|---|
| 00 | Computer and Programming Fundamentals | ✅ Covered |
| 01 | Introduction to Python | ✅ Covered |
| 02 | Variables and Constants | ⬜ Next |
| 03 | Data Types | ⬜ |
| 04 | Type Conversion | ⬜ |
| 05 | Operators | ⬜ |
| 06 | Input and Output | ⬜ |
| 07 | Conditional Statements | ⬜ |
| 08 | Loops | ⬜ |
| 09 | Strings | ⬜ |
| 10 | Lists | ⬜ |
| 11 | Tuples | ⬜ |
| 12 | Sets | ⬜ |
| 13 | Dictionaries | ⬜ |
| 14 | Functions | ⬜ |
| 15 | Recursion | ⬜ |
| 16 | Modules and Packages | ⬜ |
| 17 | File Handling | ⬜ |
| 18 | Exception Handling | ⬜ |
| 19 | Object-Oriented Programming | ⬜ |
| 20 | Advanced Python | ⬜ |
| 21 | Data Structures and Algorithms | ⬜ |
| 22 | Real-World Projects | ⬜ |

**Learning objective:** Before moving to variables and data types, understand what Python is, how it executes programs, how to run a Python file and its basic syntax rules.
