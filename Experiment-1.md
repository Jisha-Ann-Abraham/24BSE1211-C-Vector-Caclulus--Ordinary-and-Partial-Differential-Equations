

# Experiment 1: Introducing Python as a Tool for Computational Mathematics

## 1. Aim

To introduce Python programming as a tool for computational mathematics by performing basic programming operations, including arithmetic calculations, variable declaration, data type identification, list manipulation, looping constructs, conditional statements, function definition, file handling, and exception handling.

## 2. Theory

Python is a high-level, interpreted, general-purpose programming language widely used in scientific computing, engineering applications, data analysis, and mathematical problem-solving. Its simple syntax and extensive library support make it an effective tool for computational mathematics.

This experiment introduces the fundamental concepts of Python programming.

**1. Printing Output**

The `print()` function is used to display messages, values, and computational results on the screen.

**2. Basic Arithmetic Operations**

Python supports fundamental arithmetic operations such as:
- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)

These operations are essential for performing mathematical computations.

**3. Variables and Data Types**

Variables are used to store data in a program. Python supports different data types, including:
- Integer (`int`): Stores whole numbers.
- Float (`float`): Stores decimal numbers.
- String (`str`): Stores sequences of characters.

**4. Lists**

A list is an ordered and mutable collection of elements. Python provides various operations to manipulate lists, such as:
- Accessing elements using index values.
- Adding elements using `append()`.
- Removing elements using `remove()`.

**5. Looping Constructs**

Loops are used to execute a block of statements repeatedly.
- `for` loop: Executes statements for each element in a sequence.
- `while` loop: Executes statements as long as a specified condition is true.

**6. Conditional Statements**

Conditional statements control the execution of a program based on specified conditions. Python provides `if`, `elif`, and `else` statements for decision-making.

**7. Functions**

Functions are reusable blocks of code designed to perform specific tasks. They are defined using the `def` keyword and can accept arguments and return values.

**8. File Handling**

Python supports reading from and writing to files. The `open()` function is used to access files, while different modes such as `w` and `r` are used for writing and reading data, respectively.

**9. Exception Handling**

Exception handling is used to manage runtime errors and prevent unexpected program termination. Python provides `try`, `except`, and `finally` blocks to handle exceptions effectively.

**Student Identification Seed:**

The last two digits of the student's roll number are used as the identification seed (`ROLL_SEED`). This value is incorporated into the conditional statement to generate a student-specific numerical value.

## 3. Algorithm

1. Start the program.
2. Initialize the student identification seed using the last two digits of the roll number.
3. Display the message "Hello, World!" using the `print()` function.
4. Declare two variables and perform basic arithmetic operations such as addition, subtraction, multiplication, and division.
5. Declare variables of integer, float, and string data types and display their values.
6. Create a list of fruits, access its elements, add a new element using `append()`, and remove an element using `remove()`.
7. Demonstrate the `for` loop and `while` loop by generating a sequence of numbers.
8. Calculate a number using the student identification seed and check whether it is positive, negative, or zero using conditional statements.
9. Define a function to greet a given name and call the function with different arguments.
10. Create a text file, write data into it, read the contents, and display them.
11. Demonstrate exception handling by performing a division-by-zero operation using `try`, `except`, and `finally` blocks.
12. Display the appropriate output for each operation.
13. Stop the program.

## 4. Case

Write and execute foundational Python programs demonstrating:

1. Hello World.
2. Basic Arithmetic Operations (a = 5, b = 3).
3. Variables and Data Types (x = 10, y = 3.14, z = "Python").
4. List creation and manipulation (fruits = ["apple", "banana", "cherry"]).
5. `for` and `while` loops.
6. `if-elif-else` conditional statements.
7. Function definition and calling.
8. File reading and writing (`example.txt`).
9. Exception handling for division by zero (10/0).

## 5. Python Program

```python
# Student Identification Seed (Enter last 2 digits of your Roll Number)
ROLL_SEED = 42  # Modify this value (e.g., 01 to 99)

# 1. Hello World
print("1. Hello, World!")

# 2. Basic Arithmetic Operations
a = 5
b = 3
print(f"2. Arithmetic (a={a}, b={b}) -> Addition: {a + b} | Subtraction: {a - b} | Multiplication: {a * b} | Division: {a / b:.4f}")

# 3. Variables and Data Types
x = 10
y = 3.14
z = "Python"
print(f"3. Data Types -> Integer: {x} | Float: {y} | String: {z}")

# 4. Lists: Creating, accessing, adding, and removing elements
fruits = ["apple", "banana", "cherry"]
print("4. Initial List:", fruits, "| First fruit:", fruits[0])
fruits.append("orange")
print("   Updated list after append:", fruits)
fruits.remove("banana")
print("   List after removal:", fruits)

# 5. Loops: For loop and While loop
for_iters = [i for i in range(5)]
print("5. For loop iterations:", for_iters)
count = 0
while_iters = []
while count < 5:
    while_iters.append(count)
    count += 1
print("   While loop iterations:", while_iters)

# 6. Conditional Statements (if, elif, else)
number = 7 + (ROLL_SEED % 5)
if number > 0:
    print(f"6. Conditional Check ({number}): Positive number")
elif number == 0:
    print("6. Conditional Check: Zero")
else:
    print("6. Conditional Check: Negative number")

# 7. Functions: Defining and calling functions
def greet(name):
    return "Hello, " + name

print("7. Function Calls:", greet("Alice"), "|", greet("Bob"))

# 8. Reading and Writing Files
with open("example.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write(f"This is a simple file verified for Roll Seed {ROLL_SEED}.")

with open("example.txt", "r") as file:
    content = file.read()
    print("8. File content:\n" + content)

# 9. Basic Exception Handling (try, except, finally)
try:
    result = 10 / 0
except ZeroDivisionError:
    print("9. Error: Division by zero is not allowed.")
finally:
    print("   Finally block: This will always execute.")
```

## 6. Result and Discussion

The basic concepts of Python programming were successfully implemented and executed. Arithmetic operations, data types, lists, loops, conditional statements, functions, file handling, and exception handling were demonstrated. The experiment provided a foundation for using Python in computational mathematics and solving mathematical problems.


Google Colab File: [Colab File](https://colab.research.google.com/drive/1xm6YVpEQEEWgmU5anjMn5m18UrrxNgjF)
---
