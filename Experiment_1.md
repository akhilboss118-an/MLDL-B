MLDL USING PYTHON
Course Code: 23EC9203
Department: Electronics and Communication Engineering
Week: 1
Cycle: 1 – Python for Machine Learning
EXPERIMENT 1
Setting Up Python 3, Exploring Jupyter Notebook or Google Colab, and Writing Python Programs for Basic Data Input/Output Operations
1. Aim
To set up and explore the Python 3 programming environment using Google Colab/Jupyter Notebook and write basic Python programs to understand variables, data types, input operations, output operations, and arithmetic calculations.
2. Learning Objectives
After completing this experiment, students will be able to:
Understand the basic features and applications of Python programming.
Identify the components of the Jupyter Notebook or Google Colab environment.
Create, edit, and execute Python code cells.
Understand variables and basic Python data types.
Accept input from users using the input() function.
Display information and results using the print() function.
Perform basic arithmetic operations using Python.
Develop simple Python programs for engineering-related calculations.
3. Software Requirements
Python 3
Google Colab (Primary environment)
Jupyter Notebook (Local/offline environment)
Web browser such as Google Chrome or Microsoft Edge
Note: Google Colab is the primary environment for this course. Students can use local Jupyter Notebook as a backup when internet access is unavailable.

PART A: INTRODUCTION TO PYTHON
4. What is Python?
Python is a high-level, general-purpose programming language known for its simple syntax and readability. It is widely used in software development, data analysis, automation, Artificial Intelligence, Machine Learning, and Deep Learning.
Python allows programmers to write instructions in a clear and understandable manner.
Example:
print("Hello, World!")
Output:
Hello, World!
The above program displays the message "Hello, World!" on the screen.
5. Why Python is Used in Machine Learning
Python is widely used in Machine Learning because:
Simple syntax: Python programs are relatively easy to read and write.
Open source: Python is freely available.
Large library support: Python provides libraries for numerical calculations, data analysis, visualization, and Machine Learning.
Community support: A large developer and research community contributes tutorials and resources.
Cross-platform support: Python programs can run on Windows, Linux, and macOS.
Some important Python libraries used in this course are:
Library
Purpose
NumPy
Numerical calculations and array operations
Pandas
Data manipulation and analysis
Matplotlib
Data visualization
Scikit-learn
Machine Learning algorithms
PyTorch
Deep Learning and neural networks

These libraries will be introduced in detail in the upcoming weeks.

PART B: GETTING STARTED WITH GOOGLE COLAB / JUPYTER NOTEBOOK
6. What is Jupyter Notebook?
Jupyter Notebook is an interactive programming environment that allows users to write and execute Python code in individual cells.
It also supports explanatory text, mathematical expressions, tables, and visualizations within the same notebook.
This makes it useful for learning programming, performing experiments, and developing Machine Learning applications.
7. What is Google Colab?
Google Colab is a cloud-based notebook environment that allows users to write and execute Python programs through a web browser.
It does not require students to install Python or Jupyter Notebook locally to begin programming.
Steps to open Google Colab:
Open a web browser.
Visit https://colab.research.google.com
Sign in using a Google account.
Select New Notebook.
A new notebook will be created.
Rename the notebook as Week1_Python_Basics.
Start writing Python programs in the code cells.
8. Understanding the Notebook Interface
A notebook contains different types of cells.
1. Code Cell
A code cell is used to write and execute Python instructions.
Example:
print("Welcome to Python Programming")
To execute a code cell:
Click the cell.
Press Shift + Enter, or click the Run button.
The output will appear below the cell.
2. Text/Markdown Cell
A Markdown cell is used to write explanations, headings, notes, and mathematical expressions.
Example:
# Introduction to Python
Python is a high-level programming language.
3. Output Area
The output area displays the result produced after executing a code cell.
Important: Students should understand that code is written in code cells, whereas explanations and documentation are written in Markdown cells.


PART C: BASIC PYTHON PROGRAMMING
9. First Python Program
The print() function is used to display messages, values, and calculation results on the screen.
Program 1: Display Basic Information
print("Welcome to Machine Learning Laboratory")
print("Course Code: 23EC9203")
print("Department: Electronics and Communication Engineering")
print("My First Python Program")
Expected Output:
Welcome to Machine Learning Laboratory
Course Code: 23EC9203
Department: Electronics and Communication Engineering
My First Python Program
Explanation:
print() is a built-in Python function.
Text enclosed within quotation marks is treated as a string.
Each print() statement displays its content on a separate line.
10. Comments in Python
Comments are used to explain the purpose of code. Python ignores comments during program execution.
A single-line comment begins with the # symbol.

Example:
# This is my first Python program

print("Hello Students")
Output:
Hello Students
Explanation:
The first line is a comment. It provides information to the programmer but is not executed as a Python instruction.
Comments make programs easier to understand and maintain.
11. Variables in Python
A variable is a name used to store a value in a program.
Python automatically determines the type of value assigned to a variable.
Example:
name = "Rahul"
age = 20
percentage = 85.5

print(name)
print(age)
print(percentage)



Output:
Rahul
20
85.5
Explanation:
name stores a text value.
age stores an integer value.
percentage stores a decimal value.
The assignment operator = assigns a value to a variable.
Important: In Python, = is an assignment operator. It is not the same as the equality comparison operator ==.
12. Basic Data Types in Python
A data type defines the kind of value stored in a variable.
Python provides several built-in data types.
Data Type
Description
Example
int
Integer numbers
25
float
Decimal numbers
25.5
str
Text or string values
"Python"
bool
True or False values
True

Program 2: Understanding Data Types
student_name = "Ravi"
age = 20
percentage = 87.5
is_student = True

print("Student Name:", student_name)
print("Age:", age)
print("Percentage:", percentage)
print("Is Student:", is_student)

print(type(student_name))
print(type(age))
print(type(percentage))
print(type(is_student))
Expected Output:
Student Name: Ravi
Age: 20
Percentage: 87.5
Is Student: True

<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
Explanation:
The type() function identifies the data type of a variable.
For example:
student_name is a string.
age is an integer.
percentage is a floating-point number.
is_student is a Boolean value.
Understanding data types is important because Machine Learning programs process different types of data, including numbers, text, and categorical information.
13. Taking Input from the User
The input() function is used to accept information from the user during program execution.
Program 3: Read Student Details
name = input("Enter your name: ")
roll_no = input("Enter your roll number: ")

print("Student Name:", name)
print("Roll Number:", roll_no)
Sample Input:
Enter your name: Ravi
Enter your roll number: A24126512001
Output:
Student Name: Ravi
Roll Number: A24126512001
Explanation:
The input() function displays a message and waits for the user to enter a value.
The entered value is stored in a variable.
The print() function displays the entered information.
Important Concept:
The input() function returns the entered value as a string, even if the user enters a number.
For example:
age = input("Enter your age: ")
print(type(age))
If the user enters 20, the output will be:
<class 'str'>
To perform mathematical calculations with user input, we must convert the input into an appropriate numerical data type.
14. Type Conversion in Python
Type conversion means changing a value from one data type to another.
Common conversion functions include:
int() – Converts a value into an integer, when valid.
float() – Converts a value into a floating-point number, when valid.
str() – Converts a value into a string.
Program 4: Accept Two Numbers and Display Their Sum
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

total = a + b

print("Sum:", total)
Sample Input:
Enter first number: 10
Enter second number: 20
Output:
Sum: 30
Explanation:
input() accepts the values as strings.
int() converts the entered values into integers.
The + operator performs addition.
The calculated result is stored in the variable total.
If decimal values are required, use float() instead of int().

PART D: ARITHMETIC OPERATIONS
15. Arithmetic Operators in Python
Arithmetic operators are used to perform mathematical calculations.
Operator
Operation
Example
Result
+
Addition
10 + 5
15
-
Subtraction
10 - 5
5
*
Multiplication
10 * 5
50
/
Division
10 / 5
2.0
//
Floor division
10 // 3
3
%
Modulus (remainder)
10 % 3
1
**
Exponentiation
2 ** 3
8

Program 5: Perform Arithmetic Operations
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

print("Addition:", a + b)
print("Subtraction:", a - b)
print("Multiplication:", a * b)

if b != 0:
    print("Division:", a / b)
else:
print("Division is not possible because the second number is zero.")
Sample Input:
Enter first number: 20
Enter second number: 5
Output:
Addition: 25.0
Subtraction: 15.0
Multiplication: 100.0
Division: 4.0
Explanation:
+ performs addition.
- performs subtraction.
* performs multiplication.
/ performs division.
The condition b != 0 checks whether the second number is non-zero before division.
This program demonstrates how Python can accept input, perform calculations, and display results.


PART E: ENGINEERING-RELATED PYTHON PROGRAMS
16. Program 6: Calculate the Average of Three Subject Marks
Problem Statement:
Write a Python program to accept marks in three subjects and calculate the average.
Program:
m1 = float(input("Enter marks in Subject 1: "))
m2 = float(input("Enter marks in Subject 2: "))
m3 = float(input("Enter marks in Subject 3: "))

average = (m1 + m2 + m3) / 3

print("Average Marks:", average)
Sample Input:
Enter marks in Subject 1: 80
Enter marks in Subject 2: 85
Enter marks in Subject 3: 90
Output:
Average Marks: 85.0
Explanation:
Three subject marks are accepted from the user.
The float() function converts the inputs into decimal numbers.
The three marks are added.
The total is divided by 3 to calculate the average.
The result is displayed using print().
17. Program 7: Calculate Electrical Power
Problem Statement:
Write a Python program to calculate electrical power using voltage and current.
The electrical power formula is:
Power = Voltage × Current
[
P = V \times I
]
Where:
P = Electrical power in Watts (W)
V = Voltage in Volts (V)
I = Current in Amperes (A)
Program:
voltage = float(input("Enter voltage in volts: "))
current = float(input("Enter current in amperes: "))

power = voltage * current

print("Voltage:", voltage, "V")
print("Current:", current, "A")
print("Electrical Power:", power, "W")
Sample Input:
Enter voltage in volts: 230
Enter current in amperes: 2
Output:
Voltage: 230.0 V
Current: 2.0 A
Electrical Power: 460.0 W
Explanation:
The program accepts voltage and current values and calculates electrical power using the formula P = V × I.
This example demonstrates how Python can be used to perform basic calculations related to Electrical and Electronics Engineering.
18. Program 8: Calculate the Average of Motor Temperature Readings
Problem Statement:
A motor is monitored by recording its temperature at different time intervals. Write a Python program to calculate the average temperature from three readings.
Program:
t1 = float(input("Enter first temperature reading: "))
t2 = float(input("Enter second temperature reading: "))
t3 = float(input("Enter third temperature reading: "))

average_temperature = (t1 + t2 + t3) / 3

print("Temperature Readings:", t1, t2, t3)
print("Average Temperature:", average_temperature, "°C")
Sample Input:
Enter first temperature reading: 30
Enter second temperature reading: 32
Enter third temperature reading: 34
Output:
Temperature Readings: 30.0 32.0 34.0
Average Temperature: 32.0 °C
Explanation:
The program accepts three temperature measurements and calculates their average.
In real-world engineering applications, sensor readings can be collected over time and analyzed to understand equipment behaviour.
This is a simple introduction to the type of numerical data that may later be processed using Python libraries and Machine Learning techniques.

PART F: PRACTICE EXERCISES
19. Exercises for Students
Students should independently write and execute the following programs.
Exercise 1: Personal Information
Write a Python program to accept a student's name, roll number, department, and year of study, and display the details.
Exercise 2: Area of a Rectangle
Accept the length and breadth of a rectangle and calculate its area.
Formula:
[
Area = Length \times Breadth
]
Exercise 3: Celsius to Fahrenheit Conversion
Accept temperature in Celsius and convert it into Fahrenheit.
Formula:
[
F = \frac{9}{5}C + 32
]
Exercise 4: Simple Interest
Accept principal amount, rate of interest, and time. Calculate simple interest.
Formula:
[
SI = \frac{P \times R \times T}{100}
]
Exercise 5: Average Sensor Reading
Accept five sensor readings and calculate their average.

PART G: VIVA QUESTIONS
20. Viva-Voce Questions and Answers
1. What is Python?
Python is a high-level, general-purpose programming language known for its simple syntax and readability.
2. What is the purpose of the print() function?
The print() function displays messages, values, and results on the screen.
3. What is a variable?
A variable is a named storage location used to hold a value in a program.
4. What is the purpose of the input() function?
The input() function accepts information from the user during program execution.
5. What is a data type?
A data type specifies the kind of value stored in a variable.
6. Name four basic Python data types.
Integer, float, string, and Boolean.
7. What is the purpose of the type() function?
It identifies the data type of a variable.
8. What is type conversion?
Type conversion is the process of changing a value from one data type to another.
9. What is Jupyter Notebook?
Jupyter Notebook is an interactive environment used to write and execute code in individual cells.
10. What is Google Colab?
Google Colab is a cloud-based notebook environment used to write and execute Python programs through a web browser.
11. What is the difference between a code cell and a Markdown cell?
A code cell executes programming instructions, whereas a Markdown cell displays formatted text and explanations.
12. Why is Python useful for Machine Learning?
Python provides simple syntax and libraries for data processing, visualization, and Machine Learning.
13. Which Python function accepts user input?
input().
14. Which Python function displays output?
print().
15. Why do we use float() when accepting decimal values?
It converts the entered value into a floating-point number so that decimal calculations can be performed.

21. Result
Thus, Python 3 programming environment was explored using Google Colab/Jupyter Notebook. Basic Python programs involving variables, data types, input/output operations, type conversion, arithmetic operations, and simple engineering calculations were successfully implemented and executed.
22. Learning Outcome
After completing this experiment, students will be able to write and execute basic Python programs, accept user input, process numerical data, and display results using Python.
These programming fundamentals provide the foundation for subsequent experiments involving NumPy, Pandas, Matplotlib, Scikit-learn, and PyTorch.

Session allocation (2 hours): Excluding Lecture hour
Activity
Time
Introduction to Python and notebook environment
15 minutes
First program and comments
15 minutes
Variables and data types
20 minutes
Input, output, and type conversion
20 minutes
Arithmetic and engineering programs
30 minutes
Practice exercises and viva
20 minutes
Total
120 minutes

Reference Resources:
Python Official Documentation: https://docs.python.org/3/
Google Colab: https://colab.research.google.com/
Jupyter Documentation: https://docs.jupyter.org/
