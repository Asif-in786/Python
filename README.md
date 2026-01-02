# Python
Python all the contents covered.
# Python Beginner Tutorial

Welcome to this beginner-friendly Python tutorial! We'll cover the basics of Python programming step by step. Python is a great language for beginners because it's easy to read and write.

This notebook will guide you through:
- Basic syntax
- Variables and data types
- Operators
- Control flow (if statements, loops)
- Functions
- Lists and dictionaries
- Classes and objects
- File handling
- And more!

Let's start with the classic "Hello World" program.
print("hello world")
## Variables and Data Types

In Python, you don't need to declare the type of a variable. Python automatically knows the type based on the value you assign.

### Basic Data Types:
- **int**: Whole numbers (e.g., 5, -3, 100)
- **float**: Decimal numbers (e.g., 3.14, -2.5)
- **str**: Text strings (e.g., "Hello", 'World')
- **bool**: True or False values

Let's see some examples:
# Variables and Data Types Examples

# Integers
age = 25
print("Age:", age, type(age))

# Floats
height = 5.9
print("Height:", height, type(height))

# Strings
name = "Alice"
print("Name:", name, type(name))

# Booleans
is_student = True
print("Is student:", is_student, type(is_student))

# You can change variable types
x = 10
print("x as int:", x, type(x))
x = "Hello"
print("x as string:", x, type(x))
## Operators

Python has various operators for performing operations on variables and values.

### Arithmetic Operators:
- `+` : Addition
- `-` : Subtraction
- `*` : Multiplication
- `/` : Division
- `//` : Floor division
- `%` : Modulus (remainder)
- `**` : Exponentiation

### Comparison Operators:
- `==` : Equal to
- `!=` : Not equal to
- `>` : Greater than
- `<` : Less than
- `>=` : Greater than or equal to
- `<=` : Less than or equal to

### Logical Operators:
- `and` : Logical AND
- `or` : Logical OR
- `not` : Logical NOT

Let's see them in action:# Operators Examples

# Arithmetic operators
a = 10
b = 3

print("a =", a, ", b =", b)
print("a + b =", a + b)
print("a - b =", a - b)
print("a * b =", a * b)
print("a / b =", a / b)
print("a // b =", a // b)  # Floor division
print("a % b =", a % b)    # Modulus
print("a ** b =", a ** b)  # Exponentiation

# Comparison operators
print("\nComparison operators:")
print("a == b:", a == b)
print("a != b:", a != b)
print("a > b:", a > b)
print("a < b:", a < b)

# Logical operators
x = True
y = False
print("\nLogical operators:")
print("x and y:", x and y)
print("x or y:", x or y)
print("not x:", not x)## Control Flow

Control flow statements allow you to control the execution of your code based on conditions.

### If Statements
Use `if`, `elif`, and `else` to execute code based on conditions.

### Loops
- **for loops**: Iterate over a sequence (like a list or range)
- **while loops**: Repeat while a condition is true

Let's see examples:# Control Flow Examples

# If statements
age = 18

if age < 13:
    print("You are a child")
elif age < 18:
    print("You are a teenager")
else:
    print("You are an adult")

# For loop
print("\nFor loop - counting to 5:")
for i in range(1, 6):
    print(i)

# While loop
print("\nWhile loop - countdown from 3:")
count = 3
while count > 0:
    print(count)
    count -= 1
print("Blast off!")

# Loop with break and continue
print("\nLoop with break and continue:")
for num in range(1, 11):
    if num == 5:
        continue  # Skip 5
    if num == 8:
        break     # Stop at 8
    print(num)## Functions

Functions are reusable blocks of code that perform a specific task. They help organize your code and avoid repetition.

### Defining Functions
Use the `def` keyword to define a function.

### Parameters and Return Values
Functions can take parameters (inputs) and return values (outputs).

Let's see how to create and use functions:# Functions Examples

# Simple function
def greet():
    print("Hello, World!")

greet()

# Function with parameters
def greet_person(name):
    print(f"Hello, {name}!")

greet_person("Alice")
greet_person("Bob")

# Function with return value
def add_numbers(a, b):
    return a + b

result = add_numbers(5, 3)
print(f"5 + 3 = {result}")

# Function with default parameters
def power(base, exponent=2):
    return base ** exponent

print(f"2^3 = {power(2, 3)}")
print(f"5^2 = {power(5)}")  # Uses default exponent=2

# Function with multiple return values
def get_min_max(numbers):
    return min(numbers), max(numbers)

nums = [3, 1, 4, 1, 5, 9, 2]
minimum, maximum = get_min_max(nums)
print(f"Min: {minimum}, Max: {maximum}")## Lists and Dictionaries

Python has several built-in data structures for storing collections of data.

### Lists
Lists are ordered, mutable sequences. They can contain different types of items.

### Dictionaries
Dictionaries store key-value pairs. Keys must be unique and immutable.

Let's explore these data structures:# Lists and Dictionaries Examples

# Lists
fruits = ["apple", "banana", "cherry"]
print("Fruits:", fruits)

# Accessing list items
print("First fruit:", fruits[0])
print("Last fruit:", fruits[-1])

# Modifying lists
fruits.append("orange")
print("After append:", fruits)

fruits.insert(1, "grape")
print("After insert:", fruits)

fruits.remove("banana")
print("After remove:", fruits)

# List slicing
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
print("Numbers:", numbers)
print("First 5:", numbers[:5])
print("Every other:", numbers[::2])
print("Reverse:", numbers[::-1])

# Dictionaries
person = {
    "name": "Alice",
    "age": 30,
    "city": "New York"
}
print("\nPerson dictionary:", person)

# Accessing dictionary values
print("Name:", person["name"])
print("Age:", person.get("age"))

# Modifying dictionaries
person["job"] = "Engineer"
print("After adding job:", person)

person["age"] = 31
print("After updating age:", person)

# Dictionary methods
print("Keys:", list(person.keys()))
print("Values:", list(person.values()))
print("Items:", list(person.items()))

# Nested data structures
students = [
    {"name": "Alice", "grades": [85, 90, 88]},
    {"name": "Bob", "grades": [78, 82, 80]},
    {"name": "Charlie", "grades": [92, 88, 95]}
]

print("\nStudents data:")
for student in students:
    avg = sum(student["grades"]) / len(student["grades"])
    print(f"{student['name']}: Average grade = {avg:.1f}")# Classes and Objects Examples

# Simple class
class Dog:
    def __init__(self, name, breed):
        self.name = name
        self.breed = breed

    def bark(self):
        print(f"{self.name} says: Woof!")

    def info(self):
        print(f"{self.name} is a {self.breed}")

# Creating objects
dog1 = Dog("Buddy", "Golden Retriever")
dog2 = Dog("Max", "German Shepherd")

dog1.bark()
dog2.bark()

dog1.info()
dog2.info()

# Class with inheritance
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        pass  # Abstract method

class Cat(Animal):
    def speak(self):
        print(f"{self.name} says: Meow!")

class Bird(Animal):
    def speak(self):
        print(f"{self.name} says: Chirp!")

# Creating instances
cat = Cat("Whiskers")
bird = Bird("Tweety")

cat.speak()
bird.speak()

# Class with class variables and methods
class Student:
    school_name = "Python Academy"  # Class variable

    def __init__(self, name, grade):
        self.name = name
        self.grade = grade

    def get_info(self):
        return f"{self.name} is in grade {self.grade} at {self.school_name}"

    @classmethod
    def change_school(cls, new_name):
        cls.school_name = new_name

    @staticmethod
    def is_valid_grade(grade):
        return 1 <= grade <= 12

# Using the class
student1 = Student("Alice", 10)
student2 = Student("Bob", 11)

print(student1.get_info())
print(student2.get_info())

Student.change_school("Code University")
print(student1.get_info())  # School name changed for all instances

print("Is grade 13 valid?", Student.is_valid_grade(13))
print("Is grade 10 valid?", Student.is_valid_grade(10))## File Handling

Python can read from and write to files. This is essential for data persistence and working with external data.

### File Operations:
- **open()**: Open a file
- **read()**: Read file contents
- **write()**: Write to a file
- **close()**: Close the file

### File Modes:
- `'r'`: Read (default)
- `'w'`: Write (overwrites existing file)
- `'a'`: Append
- `'r+'`: Read and write

Always use `with` statement for automatic file closing!# File Handling Examples

# Writing to a file
with open('example.txt', 'w') as file:
    file.write("Hello, World!\n")
    file.write("This is a text file.\n")
    file.write("Python makes file handling easy.\n")

print("File written successfully!")

# Reading from a file
with open('example.txt', 'r') as file:
    content = file.read()
    print("File content:")
    print(content)

# Reading line by line
print("Reading line by line:")
with open('example.txt', 'r') as file:
    for line in file:
        print(line.strip())  # strip() removes newline characters

# Appending to a file
with open('example.txt', 'a') as file:
    file.write("This line was appended.\n")

print("\nAfter appending:")
with open('example.txt', 'r') as file:
    print(file.read())

# Working with CSV-like data
import csv

# Writing CSV data
with open('data.csv', 'w', newline='') as csvfile:
    writer = csv.writer(csvfile)
    writer.writerow(['Name', 'Age', 'City'])
    writer.writerow(['Alice', 25, 'New York'])
    writer.writerow(['Bob', 30, 'Los Angeles'])
    writer.writerow(['Charlie', 35, 'Chicago'])

print("CSV file created!")

# Reading CSV data
print("Reading CSV data:")
with open('data.csv', 'r') as csvfile:
    reader = csv.reader(csvfile)
    for row in reader:
        print(row)

# Using JSON
import json

# Writing JSON
data = {
    "name": "Alice",
    "age": 25,
    "city": "New York",
    "hobbies": ["reading", "coding", "hiking"]
}

with open('data.json', 'w') as jsonfile:
    json.dump(data, jsonfile, indent=4)

print("JSON file created!")

# Reading JSON
with open('data.json', 'r') as jsonfile:
    loaded_data = json.load(jsonfile)
    print("Loaded JSON data:")
    print(loaded_data)File written successfully!
File content:
Hello, World!
This is a text file.
Python makes file handling easy.

Reading line by line:
Hello, World!
This is a text file.
Python makes file handling easy.

After appending:
Hello, World!
This is a text file.
Python makes file handling easy.
This line was appended.

CSV file created!
Reading CSV data:
['Name', 'Age', 'City']
['Alice', '25', 'New York']
['Bob', '30', 'Los Angeles']
['Charlie', '35', 'Chicago']
JSON file created!
Loaded JSON data:
{'name': 'Alice', 'age': 25, 'city': 'New York', 'hobbies': ['reading', 'coding', 'hiking']}## Common Python Modules and Libraries

Python has a rich ecosystem of built-in modules and third-party libraries. Here are some essential ones:

### Built-in Modules:
- **math**: Mathematical functions
- **datetime**: Date and time handling
- **random**: Random number generation
- **os**: Operating system interface
- **sys**: System-specific parameters

### Popular Libraries:
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation and analysis
- **Matplotlib**: Data visualization
- **Requests**: HTTP library

Let's see some examples:# Common Modules Examples

# Math module
import math

print("Math module examples:")
print(f"Pi: {math.pi}")
print(f"Square root of 16: {math.sqrt(16)}")
print(f"Sine of 90 degrees: {math.sin(math.radians(90))}")
print(f"2^8: {math.pow(2, 8)}")
print(f"Factorial of 5: {math.factorial(5)}")

# Datetime module
import datetime

print("\nDatetime module examples:")
now = datetime.datetime.now()
print(f"Current date and time: {now}")
print(f"Current year: {now.year}")
print(f"Current month: {now.month}")
print(f"Current day: {now.day}")

# Formatting dates
formatted = now.strftime("%Y-%m-%d %H:%M:%S")
print(f"Formatted datetime: {formatted}")

# Random module
import random

print("\nRandom module examples:")
print(f"Random integer (1-10): {random.randint(1, 10)}")
print(f"Random float (0-1): {random.random()}")
print(f"Random choice from list: {random.choice(['apple', 'banana', 'cherry'])}")

# Random sample
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(f"Random sample of 3: {random.sample(numbers, 3)}")

# OS module
import os

print("\nOS module examples:")
print(f"Current working directory: {os.getcwd()}")
print(f"List of files in current directory: {os.listdir('.')}")
print(f"Path separator: {os.sep}")

# Check if file exists
if os.path.exists('example.txt'):
    print("example.txt exists!")
else:
    print("example.txt does not exist.")

# Sys module
import sys

print("\nSys module examples:")
print(f"Python version: {sys.version}")
print(f"Platform: {sys.platform}")
print(f"Command line arguments: {sys.argv}")

# Collections module
import collections

print("\nCollections module examples:")
# Counter
fruits = ['apple', 'banana', 'apple', 'cherry', 'banana', 'apple']
counter = collections.Counter(fruits)
print(f"Fruit counts: {counter}")

# Named tuple
Point = collections.namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(f"Point: {p}")
print(f"X coordinate: {p.x}, Y coordinate: {p.y}")

print("\nNote: For data science libraries like NumPy, Pandas, and Matplotlib,")
print("you would need to install them first with: pip install numpy pandas matplotlib")
print("Then you can import and use them for advanced data manipulation and visualization.")Math module examples:
Pi: 3.141592653589793
Square root of 16: 4.0
Sine of 90 degrees: 1.0
2^8: 256.0
Factorial of 5: 120

Datetime module examples:
Current date and time: 2026-01-02 08:31:18.095317
Current year: 2026
Current month: 1
Current day: 2
Formatted datetime: 2026-01-02 08:31:18

Random module examples:
Random integer (1-10): 1
Random float (0-1): 0.8918281629819272
Random choice from list: banana
Random sample of 3: [3, 2, 4]

OS module examples:
Current working directory: /workspaces/Python
List of files in current directory: ['.git', 'data.csv', 'Untitled-1.ipynb', 'data.json', 'README.md', 'example.txt']
Path separator: /
example.txt exists!
...

Note: For data science libraries like NumPy, Pandas, and Matplotlib,
you would need to install them first with: pip install numpy pandas matplotlib
Then you can import and use them for advanced data manipulation and visualization.
Output is truncated. View as a scrollable element or open in a text editor. Adjust cell output settings...## Congratulations! 🎉

You've completed this beginner-friendly Python tutorial! You've learned:

- ✅ Basic syntax and "Hello World"
- ✅ Variables and data types
- ✅ Operators (arithmetic, comparison, logical)
- ✅ Control flow (if statements, loops)
- ✅ Functions (definition, parameters, return values)
- ✅ Lists and dictionaries
- ✅ Classes and objects (OOP basics)
- ✅ File handling (reading/writing files, CSV, JSON)
- ✅ Common Python modules

### Next Steps:
1. **Practice**: Try modifying the examples and creating your own code
2. **Projects**: Build small projects like a calculator, todo list, or simple game
3. **Learn More**: Explore advanced topics like:
   - Exception handling (`try/except`)
   - List comprehensions
   - Lambda functions
   - Decorators
   - Web development with Flask/Django
   - Data science with Pandas and NumPy
   - Machine learning with scikit-learn

4. **Resources**:
   - Official Python documentation: https://docs.python.org/3/
   - Python tutorials: https://www.python.org/about/gettingstarted/
   - Practice platforms: LeetCode, HackerRank, Codecademy

Remember: The best way to learn programming is by doing! Keep coding and have fun! 🚀

### Your First Project Idea:
Create a simple program that:
1. Asks the user for their name
2. Asks for their favorite color
3. Stores this information in a dictionary
4. Saves it to a JSON file
5. Reads it back and displays a personalized message

Try implementing this yourself!
