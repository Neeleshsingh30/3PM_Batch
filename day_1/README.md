# Python Fundamentals: Complete Beginner Guide

## 1. History and Installation of Python

### 1.1 What is Python?

Python ek high-level, interpreted, general-purpose programming language
hai. Iska use computer ko instructions dene aur different types ke
software, applications aur automation programs banane ke liye hota hai.

Example:

``` python
print("Hello, Python!")
```

Output:

``` text
Hello, Python!
```

Is example mein `print()` Python ko instruction deta hai ki screen par
`Hello, Python!` display karo.

### 1.2 History of Python

Python ko **Guido van Rossum** ne develop kiya tha.

  Year   Event
  ------ --------------------------------------
  1989   Python ka development start hua.
  1991   Python ka first public release aaya.
  2000   Python 2.0 release hua.
  2008   Python 3.0 release hua.

Python ka naam British comedy show *Monty Python's Flying Circus* se
inspired hai, snake se nahi.

### 1.3 Features of Python

-   **Easy to learn:** Iska syntax readable aur comparatively simple
    hai.
-   **High-level:** Programmer ko low-level hardware details handle nahi
    karni padti.
-   **Interpreted:** Python code ko Python interpreter execute karta
    hai.
-   **Open source:** Python ko free mein use kiya ja sakta hai.
-   **Cross-platform:** Windows, Linux aur macOS par available hai.
-   **Dynamically typed:** Variable ka datatype alag se declare karna
    zaroori nahi.
-   **Object-oriented:** Python classes aur objects support karta hai.
-   **Large library collection:** NumPy, Pandas aur many other libraries
    available hain.

Example:

``` python
name = "Aman"
age = 21

print(f"{name} is {age} years old.")
```

Output:

``` text
Aman is 21 years old.
```

Is example mein datatype declare kiye bina `name` mein string aur `age`
mein integer value store ki gayi hai.

### 1.4 Python ka use kahan hota hai?

-   Artificial Intelligence aur Machine Learning
-   Data Science aur Data Analysis
-   Web Development
-   Automation
-   Scientific Computing
-   Desktop Applications

Example:

``` python
numbers = [10, 20, 30, 40]

average = sum(numbers) / len(numbers)

print("Average:", average)
```

Output:

``` text
Average: 25.0
```

Is example mein Python ka use data ke numbers ka average calculate karne
ke liye hua hai.

### 1.5 Python Installation on Windows

Python ki official website:

https://www.python.org/downloads/

Installation steps:

1.  Official website open karo.
2.  Windows ke liye latest stable Python version download karo.
3.  Downloaded installer open karo.
4.  **Add Python to PATH** checkbox select karo.
5.  **Install Now** par click karo.
6.  Installation complete hone ke baad Command Prompt open karo.

Python installation verify karne ke liye:

``` bash
python --version
```

Example output:

``` text
Python 3.x.x
```

Agar `python` command work nahi karti, toh ye command try karo:

``` bash
py --version
```

Python interpreter start karne ke liye:

``` bash
python
```

Python se bahar aane ke liye:

``` python
exit()
```

**PATH kya hai?**

PATH operating system ka environment variable hai. Ismein un directories
ke locations hote hain jahan executable programs available hote hain.
Python PATH mein configured hone par Command Prompt se alag-alag
directories mein bhi Python command run ki ja sakti hai.

------------------------------------------------------------------------

## 2. Python Shell and IDLE

### 2.1 Python Shell kya hai?

Python Shell ek interactive environment hai jahan Python statements
directly type karke execute kiye ja sakte hain. Is mode mein command
enter karte hi result mil jata hai.

Example:

``` python
>>> 10 + 20
30

>>> print("Hello")
Hello

>>> 5 * 4
20
```

Yahan `>>>` Python Shell ka prompt hai. Python expression ko execute
karke turant result display karta hai.

Ek aur example:

``` python
>>> name = "Aman"
>>> name
'Aman'
```

Variable `name` mein value assign hui aur next command mein uski value
display hui.

### 2.2 IDLE kya hai?

IDLE ka full form **Integrated Development and Learning Environment**
hai. Ye Python ke saath milne wala basic development environment hai.

IDLE mein mainly do parts hote hain:

1.  **Python Shell:** Statements ko directly execute karne ke liye.
2.  **Python Editor:** Multiple lines ka program likhne, save karne aur
    run karne ke liye.

IDLE open karne ke liye Windows Search mein `IDLE` search karo aur
Python IDLE open karo.

### 2.3 IDLE Editor mein program run karna

1.  IDLE open karo.
2.  File menu se New File select karo.
3.  Editor mein Python code likho.
4.  File ko `.py` extension ke saath save karo.
5.  Run menu se Run Module select karo ya `F5` press karo.
6.  Output Python Shell mein display hoga.

Example:

``` python
name = "Aman"
age = 21

print("Name:", name)
print("Age:", age)
```

Output:

``` text
Name: Aman
Age: 21
```

### 2.4 Python Shell aur IDLE Editor mein difference

  -----------------------------------------------------------------------
  Python Shell                        IDLE Editor
  ----------------------------------- -----------------------------------
  Commands directly execute hoti      Complete program likha ja sakta
  hain.                               hai.

  Result immediately milta hai.       Program run karne par result milta
                                      hai.

  Quick calculations aur testing ke   `.py` file save aur reuse karne ke
  liye useful hai.                    liye useful hai.

  Commands generally temporary hoti   Code file mein save rehta hai.
  hain.                               
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. First Python Program

Python ka simple first program:

``` python
print("Hello World")
```

Output:

``` text
Hello World
```

Explanation:

-   `print` Python ka built-in function hai.
-   Parentheses `()` ke andar woh value likhi jaati hai jo display karni
    hai.
-   `"Hello World"` ek string hai.
-   Python statement execute karke text screen par display karta hai.

### Example 1: Multiple lines display karna

``` python
print("My name is Aman")
print("I am learning Python")
print("Python is easy to understand")
```

Output:

``` text
My name is Aman
I am learning Python
Python is easy to understand
```

Har `print()` statement ke baad by default new line aati hai.

### Example 2: Mathematical expressions

``` python
print(10 + 20)
print(50 - 10)
print(5 * 4)
print(20 / 5)
```

Output:

``` text
30
40
20
4.0
```

Python `+`, `-`, `*` aur `/` operators se mathematical calculations
perform karta hai.

### Example 3: Comments

Comment code ke andar explanation likhne ke liye hota hai. Python
single-line comment ko execute nahi karta.

``` python
# This is a comment
print("Welcome to Python")
```

Output:

``` text
Welcome to Python
```

Multiple lines ke liye har line ke start mein `#` use kar sakte hain:

``` python
# Python is a programming language.
# Python is used in data science.
# Python is also used in automation.

print("Python Programming")
```

Output:

``` text
Python Programming
```

------------------------------------------------------------------------

## 4. Types of Modes to Run Python Programs

Python programs ko mainly do modes mein execute kiya ja sakta hai:

1.  Interactive Mode
2.  Script Mode

### 4.1 Interactive Mode

Interactive Mode mein Python Shell ke andar statements directly execute
kiye jaate hain. Har statement enter karne ke baad result immediately
milta hai.

Example:

``` python
>>> a = 10
>>> b = 20
>>> a + b
30
```

Explanation:

-   `a = 10` variable create karta hai.
-   `b = 20` doosra variable create karta hai.
-   `a + b` dono values add karta hai.
-   Result `30` immediately display hota hai.

Interactive Mode quick testing aur small calculations ke liye useful
hai.

### 4.2 Script Mode

Script Mode mein code ko Python file mein likhkar `.py` extension ke
saath save kiya jata hai. Uske baad file execute ki jaati hai.

Example: `addition.py`

``` python
a = 10
b = 20

result = a + b

print("Addition:", result)
```

Command Prompt ya terminal mein file run karo:

``` bash
python addition.py
```

Output:

``` text
Addition: 30
```

Explanation:

1.  `a` aur `b` variables create hue.
2.  Dono values add hokar `result` mein store hui.
3.  `print()` ne final result display kiya.

### 4.3 Interactive Mode vs Script Mode

  -----------------------------------------------------------------------
  Interactive Mode                    Script Mode
  ----------------------------------- -----------------------------------
  Python Shell mein execute hota hai. `.py` file execute hoti hai.

  Har command ka result immediately   Program run karne par output milta
  milta hai.                          hai.

  Quick testing ke liye useful hai.   Complete programs ke liye useful
                                      hai.

  Code ko separately save karna padta Program file mein save rehta hai.
  hai.                                
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. `print()` Function

`print()` Python ka built-in function hai. Iska use values, messages aur
calculation results ko output screen par display karne ke liye hota hai.

### 5.1 Basic Syntax

``` python
print(object, sep=' ', end='\n')
```

-   `object`: Display karne wali value.
-   `sep`: Multiple values ke beech separator. Default value ek space
    hai.
-   `end`: Output ke end mein add hone wala character. Default value
    newline `\n` hai.

### 5.2 String display karna

``` python
print("Hello Python")
```

Output:

``` text
Hello Python
```

### 5.3 Numbers display karna

``` python
print(100)
print(10.5)
print(5 + 5)
```

Output:

``` text
100
10.5
10
```

### 5.4 Multiple values display karna

``` python
print("Aman", 21, "Ahmedabad")
```

Output:

``` text
Aman 21 Ahmedabad
```

Default separator ek space hota hai.

### 5.5 `sep` parameter

`sep` ka use multiple values ke beech custom separator dene ke liye hota
hai.

Example:

``` python
print("Python", "Java", "C++", sep="-")
```

Output:

``` text
Python-Java-C++
```

Another example:

``` python
print(10, 20, 30, sep=" | ")
```

Output:

``` text
10 | 20 | 30
```

### 5.6 `end` parameter

By default `print()` ke baad cursor next line par chala jata hai.

Example:

``` python
print("Hello")
print("World")
```

Output:

``` text
Hello
World
```

`end` parameter se default newline ko change kar sakte hain.

Example:

``` python
print("Hello", end=" ")
print("World")
```

Output:

``` text
Hello World
```

Another example:

``` python
print("Python", end=" | ")
print("Programming", end=" | ")
print("Language")
```

Output:

``` text
Python | Programming | Language
```

### 5.7 Escape Characters

Escape characters special characters hote hain jo string ke andar
formatting ke liye use hote hain.

  Character   Meaning
  ----------- --------------
  `\n`        New line
  `\t`        Tab space
  `\\`        Backslash
  `\"`        Double quote
  `\'`        Single quote

**New line example:**

``` python
print("Hello\nWorld")
```

Output:

``` text
Hello
World
```

**Tab example:**

``` python
print("Name\tAge\tCity")
print("Aman\t21\tAhmedabad")
```

Output:

``` text
Name    Age    City
Aman    21     Ahmedabad
```

**Quotes example:**

``` python
print("He said, \"Python is easy.\"")
```

Output:

``` text
He said, "Python is easy."
```

### 5.8 f-string

f-string ka use string ke andar variables aur expressions ki values
display karne ke liye hota hai. String ke start mein `f` lagate hain aur
variables ko `{}` ke andar likhte hain.

Example:

``` python
name = "Aman"
age = 21

print(f"My name is {name} and my age is {age}.")
```

Output:

``` text
My name is Aman and my age is 21.
```

Expression example:

``` python
a = 10
b = 20

print(f"Sum of {a} and {b} is {a + b}")
```

Output:

``` text
Sum of 10 and 20 is 30
```

------------------------------------------------------------------------

## 6. `input()` Function

`input()` Python ka built-in function hai jo keyboard ke through user se
value receive karta hai.

### 6.1 Basic Syntax

``` python
variable = input("Message")
```

Example:

``` python
name = input("Enter your name: ")

print("Welcome", name)
```

Sample input:

``` text
Enter your name: Aman
```

Output:

``` text
Welcome Aman
```

Explanation:

1.  `input()` message display karta hai.
2.  User apna naam type karta hai.
3.  Enter press karne par input return hota hai.
4.  Returned value `name` variable mein store hoti hai.
5.  `print()` naam display karta hai.

### 6.2 `input()` ka return type

`input()` function by default hamesha string (`str`) return karta hai,
chahe user number enter kare.

Example:

``` python
age = input("Enter your age: ")

print(age)
print(type(age))
```

Sample input:

``` text
Enter your age: 21
```

Output:

``` text
21
<class 'str'>
```

Yahan `21` number jaisa dikhta hai, lekin uska datatype string hai.

### 6.3 `input()` with `int()`

Integer calculation karne ke liye input ko `int()` se convert kar sakte
hain.

Example:

``` python
num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

result = num1 + num2

print("Addition:", result)
```

Sample input:

``` text
Enter first number: 10
Enter second number: 20
```

Output:

``` text
Addition: 30
```

Agar `int()` use nahi karte, toh do string values ko `+` se jodne par
concatenation hota hai.

Example:

``` python
a = input("Enter first number: ")
b = input("Enter second number: ")

print(a + b)
```

Sample input:

``` text
10
20
```

Output:

``` text
1020
```

Kyunki dono values strings hain, isliye Python unhe add karne ke bajay
join karta hai.

### 6.4 `input()` with `float()`

Decimal values receive karne ke liye `float()` use karte hain.

Example:

``` python
price = float(input("Enter product price: "))

print("Product price:", price)
print(type(price))
```

Sample input:

``` text
Enter product price: 99.50
```

Output:

``` text
Product price: 99.5
<class 'float'>
```

### 6.5 Multiple inputs ka example

``` python
name = input("Enter name: ")
age = int(input("Enter age: "))
city = input("Enter city: ")

print(f"My name is {name}. I am {age} years old and I live in {city}.")
```

Output example:

``` text
Enter name: Aman
Enter age: 21
Enter city: Ahmedabad
My name is Aman. I am 21 years old and I live in Ahmedabad.
```

### 6.6 `print()` aur `input()` mein difference

  -----------------------------------------------------------------------
  `print()`                           `input()`
  ----------------------------------- -----------------------------------
  Output display karta hai.           User se input receive karta hai.

  Screen par values show karta hai.   Keyboard se entered value return
                                      karta hai.

  Return value `None` hoti hai.       Return value `str` hoti hai.

  Example: `print("Hello")`           Example: `input("Enter name: ")`
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 7. Variables in Python

### 7.1 Variable kya hai?

Variable ek naam hota hai jiske through program mein data ko refer aur
access kiya jata hai. Python mein variable ko value assign karne ke liye
`=` operator use hota hai.

Example:

``` python
name = "Aman"
age = 21
salary = 25000

print(name)
print(age)
print(salary)
```

Output:

``` text
Aman
21
25000
```

Explanation:

-   `name` variable mein `"Aman"` string value hai.
-   `age` variable mein `21` integer value hai.
-   `salary` variable mein `25000` integer value hai.

### 7.2 Variable kaise create hota hai?

``` python
x = 10
```

-   `x` variable ka naam hai.
-   `=` assignment operator hai.
-   `10` assigned value hai.

Example:

``` python
product_name = "Laptop"
product_price = 55000

print("Product:", product_name)
print("Price:", product_price)
```

Output:

``` text
Product: Laptop
Price: 55000
```

### 7.3 Variable Naming Rules

  ---------------------------------------------------------------------------
  Rule                    Valid Example             Invalid Example
  ----------------------- ------------------------- -------------------------
  Letter se start ho      `name = "Aman"`           
  sakta hai.                                        

  Underscore se start ho  `_total = 100`            
  sakta hai.                                        

  Number name ke beech ya `student1 = "Aman"`       `1student = "Aman"`
  end mein aa sakta hai.                            

  Spaces allowed nahi     `student_name = "Aman"`   `student name = "Aman"`
  hain.                                             

  Python keywords use     `class_name = "Python"`   `class = "Python"`
  nahi kar sakte.                                   

  Names case-sensitive    `Name` aur `name` alag    
  hote hain.              hain.                     
  ---------------------------------------------------------------------------

Example of case sensitivity:

``` python
name = "Aman"
Name = "Rahul"

print(name)
print(Name)
```

Output:

``` text
Aman
Rahul
```

### 7.4 Multiple Variable Assignment

Ek hi statement mein multiple variables ko values assign kar sakte hain.

Example:

``` python
name, age, city = "Aman", 21, "Ahmedabad"

print(name)
print(age)
print(city)
```

Output:

``` text
Aman
21
Ahmedabad
```

Same value multiple variables mein assign karna:

``` python
a = b = c = 100

print(a, b, c)
```

Output:

``` text
100 100 100
```

### 7.5 Dynamic Typing

Python dynamically typed language hai. Variable ka datatype explicitly
declare karna zaroori nahi hota. Assignment ke according datatype decide
hota hai aur variable ko baad mein doosri type ki value bhi assign kar
sakte hain.

Example:

``` python
x = 100
print(x)
print(type(x))

x = "Python"
print(x)
print(type(x))
```

Output:

``` text
100
<class 'int'>
Python
<class 'str'>
```

Pehle `x` integer tha. Baad mein usi variable mein string assign hui.

------------------------------------------------------------------------

## 8. Data Types in Python

### 8.1 Data Type kya hai?

Data type batata hai ki variable mein kis type ka data store hai. Python
mein `type()` function se kisi value ya variable ka datatype check kar
sakte hain.

Example:

``` python
a = 100
b = 10.5
c = "Python"

print(type(a))
print(type(b))
print(type(c))
```

Output:

``` text
<class 'int'>
<class 'float'>
<class 'str'>
```

### 8.2 Python ke Built-in Data Types

Python ke commonly used built-in data types:

  Category   Data Types
  ---------- ---------------------------------
  Numeric    `int`, `float`, `complex`
  Sequence   `str`, `list`, `tuple`, `range`
  Mapping    `dict`
  Set        `set`, `frozenset`
  Boolean    `bool`
  None       `NoneType`

### 8.3 Integer (`int`)

Integer whole numbers ko represent karta hai. Ismein decimal point nahi
hota.

Example:

``` python
age = 21
number_of_students = 40
temperature = -5

print(age)
print(type(age))
```

Output:

``` text
21
<class 'int'>
```

Integer values positive, negative ya zero ho sakti hain.

### 8.4 Float (`float`)

Float decimal point wali numerical values ko represent karta hai.

Example:

``` python
price = 99.50
height = 5.8
percentage = 85.75

print(price)
print(type(price))
```

Output:

``` text
99.5
<class 'float'>
```

### 8.5 Complex (`complex`)

Complex number mein real aur imaginary parts hote hain. Python mein
imaginary part ko `j` se represent kiya jata hai.

Example:

``` python
number = 10 + 5j

print(number)
print(type(number))
print(number.real)
print(number.imag)
```

Output:

``` text
(10+5j)
<class 'complex'>
10.0
5.0
```

Yahan `10` real part aur `5j` imaginary part hai.

### 8.6 String (`str`)

String characters ka sequence hota hai. Python mein string ko single
quotes, double quotes ya triple quotes mein likh sakte hain.

Example:

``` python
name = "Aman"
city = 'Ahmedabad'

print(name)
print(city)
print(type(name))
```

Output:

``` text
Aman
Ahmedabad
<class 'str'>
```

**Multiline String:**

``` python
message = """Welcome
to Python
Programming"""

print(message)
```

Output:

``` text
Welcome
to Python
Programming
```

**String Indexing:**

String ke har character ka ek index hota hai. Positive indexing `0` se
start hoti hai aur negative indexing `-1` se end mein start hoti hai.

Example:

``` python
language = "Python"

print(language[0])
print(language[1])
print(language[-1])
```

Output:

``` text
P
y
n
```

**String Slicing:**

Slicing se string ka ek portion access kar sakte hain.

Syntax:

``` python
string[start:end]
```

End index include nahi hota.

Example:

``` python
language = "Python"

print(language[0:3])
print(language[2:6])
```

Output:

``` text
Pyt
thon
```

### 8.7 Boolean (`bool`)

Boolean datatype ki sirf do values hoti hain: `True` aur `False`. Inka
use conditions aur logical results represent karne ke liye hota hai.

Example:

``` python
is_active = True
is_logged_in = False

print(is_active)
print(type(is_active))
```

Output:

``` text
True
<class 'bool'>
```

Comparison example:

``` python
age = 20

print(age >= 18)
print(age < 18)
```

Output:

``` text
True
False
```

### 8.8 List (`list`)

List ek ordered collection hai jisme multiple values store ki ja sakti
hain.

List ki properties:

-   Ordered hoti hai.
-   Mutable hoti hai, yani values change kar sakte hain.
-   Duplicate values allow karti hai.
-   Different datatypes ki values store kar sakti hai.

Example:

``` python
students = ["Aman", "Rahul", "Neha"]

print(students)
print(type(students))
```

Output:

``` text
['Aman', 'Rahul', 'Neha']
<class 'list'>
```

**List element access:**

``` python
students = ["Aman", "Rahul", "Neha"]

print(students[0])
print(students[1])
```

Output:

``` text
Aman
Rahul
```

**List mutable example:**

``` python
students = ["Aman", "Rahul", "Neha"]

students[0] = "Rohit"

print(students)
```

Output:

``` text
['Rohit', 'Rahul', 'Neha']
```

### 8.9 Tuple (`tuple`)

Tuple ek ordered collection hai jisme multiple values store hoti hain.
Tuple immutable hota hai, yani create hone ke baad uske elements ko
directly change nahi kar sakte.

Tuple ki properties:

-   Ordered hota hai.
-   Immutable hota hai.
-   Duplicate values allow karta hai.
-   Different datatypes store kar sakta hai.

Example:

``` python
colors = ("Red", "Green", "Blue")

print(colors)
print(type(colors))
print(colors[0])
```

Output:

``` text
('Red', 'Green', 'Blue')
<class 'tuple'>
Red
```

Tuple change karne ki koshish:

``` python
colors = ("Red", "Green", "Blue")

colors[0] = "Yellow"
```

Output:

``` text
TypeError
```

Kyunki tuple immutable hai.

### 8.10 Set (`set`)

Set unique elements ka collection hai. Duplicate values automatically
remove ho jaati hain.

Set ki properties:

-   Unordered hota hai.
-   Duplicate values allow nahi karta.
-   Mutable hota hai.
-   Indexing support nahi karta.

Example:

``` python
numbers = {10, 20, 30, 10, 20}

print(numbers)
print(type(numbers))
```

Possible output:

``` text
{10, 20, 30}
<class 'set'>
```

Set mein values add karna:

``` python
numbers = {10, 20, 30}

numbers.add(40)

print(numbers)
```

Output:

``` text
{10, 20, 30, 40}
```

**Empty set:**

``` python
my_set = set()

print(type(my_set))
```

Output:

``` text
<class 'set'>
```

Note: `{}` empty dictionary create karta hai, empty set nahi.

### 8.11 Dictionary (`dict`)

Dictionary data ko key-value pairs mein store karti hai. Har key ke
through uski corresponding value access kar sakte hain.

Dictionary ki properties:

-   Key-value pairs store karti hai.
-   Keys unique hoti hain.
-   Mutable hoti hai.
-   Insertion order preserve karti hai.

Example:

``` python
student = {
    "name": "Aman",
    "age": 21,
    "city": "Ahmedabad"
}

print(student)
print(type(student))
```

Output:

``` text
{'name': 'Aman', 'age': 21, 'city': 'Ahmedabad'}
<class 'dict'>
```

**Dictionary se value access karna:**

``` python
student = {
    "name": "Aman",
    "age": 21,
    "city": "Ahmedabad"
}

print(student["name"])
print(student["age"])
```

Output:

``` text
Aman
21
```

**Dictionary mein value update karna:**

``` python
student = {"name": "Aman", "age": 21}

student["age"] = 22

print(student)
```

Output:

``` text
{'name': 'Aman', 'age': 22}
```

**Dictionary mein new key-value add karna:**

``` python
student = {"name": "Aman"}

student["city"] = "Ahmedabad"

print(student)
```

Output:

``` text
{'name': 'Aman', 'city': 'Ahmedabad'}
```

### 8.12 Range (`range`)

`range()` numbers ki sequence represent karta hai. Iska use commonly
loops mein hota hai.

Example:

``` python
numbers = range(1, 6)

print(list(numbers))
print(type(numbers))
```

Output:

``` text
[1, 2, 3, 4, 5]
<class 'range'>
```

`range(1, 6)` mein 1 start value hai aur 6 excluded end value hai.

### 8.13 Frozenset (`frozenset`)

`frozenset` set ka immutable version hai. Ismein duplicate values remove
hoti hain, lekin create hone ke baad elements add ya remove nahi kar
sakte.

Example:

``` python
numbers = frozenset([10, 20, 30, 10])

print(numbers)
print(type(numbers))
```

Possible output:

``` text
frozenset({10, 20, 30})
<class 'frozenset'>
```

### 8.14 None Type (`NoneType`)

`None` ka use kisi variable mein value absent ya unavailable represent
karne ke liye hota hai.

Example:

``` python
result = None

print(result)
print(type(result))
```

Output:

``` text
None
<class 'NoneType'>
```

------------------------------------------------------------------------

## 9. Combined Practical Examples

### Example 1: Basic Information Program

``` python
name = input("Enter your name: ")
age = int(input("Enter your age: "))
city = input("Enter your city: ")

print("\nPersonal Information")
print("--------------------")
print("Name:", name)
print("Age:", age)
print("City:", city)
```

Sample input:

``` text
Enter your name: Aman
Enter your age: 21
Enter your city: Ahmedabad
```

Output:

``` text
Personal Information
--------------------
Name: Aman
Age: 21
City: Ahmedabad
```

### Example 2: Simple Calculator

``` python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

print("Addition:", num1 + num2)
print("Subtraction:", num1 - num2)
print("Multiplication:", num1 * num2)

if num2 != 0:
    print("Division:", num1 / num2)
else:
    print("Division is not possible by zero.")
```

Sample input:

``` text
Enter first number: 20
Enter second number: 10
```

Output:

``` text
Addition: 30.0
Subtraction: 10.0
Multiplication: 200.0
Division: 2.0
```

### Example 3: Student Percentage Calculator

``` python
name = input("Enter student name: ")

maths = int(input("Enter Maths marks: "))
science = int(input("Enter Science marks: "))
english = int(input("Enter English marks: "))

total = maths + science + english
percentage = (total / 300) * 100

print("\nStudent:", name)
print("Total Marks:", total)
print("Percentage:", percentage)
```

Sample input:

``` text
Enter student name: Aman
Enter Maths marks: 80
Enter Science marks: 85
Enter English marks: 90
```

Output:

``` text
Student: Aman
Total Marks: 255
Percentage: 85.0
```

------------------------------------------------------------------------
