# Python lectures

Questions 

* **How do you create markdown cell in Jupyter? (with keyboard commands)**

B + M

* **How do you delete a cell in Jupyter (with keyboard command)?**

DD

* **How do you add a cell above the current one in Jupyter (with keyboard command)?**

A

* **What advantage does conda environment provide over a system-wide installation of python?**

Conda environments offer greater flexibility, reproducibility, and ease of package management compared to a system-wide installation of Python.

* **What does it mean that variables are dynamically typed in python?**

In Python, dynamically typed variables refer to variables that can hold values of any data type, and their type can be changed during the execution of the program.

* **What's the difference between python and C/C++ integers?**

In C/C++, integers have fixed memory sizes based on the data type (int, long, long long). In Python, integers can dynamically allocate memory to accommodate any size of integer. This allows Python integers to represent a large numbers without explicitly specifying the memory size.

* **Explain the difference between lists, sets and tuples in python.**

lists can be changed and can have dublicates,set can be changed and can't have dublicates, tuples can't be changed and can have duplicates 

* **What does negative index mean when accessing list elements?**

In Python, negative indexing allows you to access elements in a list from the end instead of the beginning

* **How do you print the first N elements of a list?**

by slicing the list 

       ls = [1,2,3,4,5]
        N = 3
        print(ls[:N])

* **How do you print every Nth element of a list?**

by slicing the list 

       ls = [1,2,3,4,5]
        N = 3
        print(ls[::N])


* **How do you print the reverse list?**

by slicing the list 

        ls = [1,2,3,4,5]
        N = 3

        print(ls[::-1])

* **Give an example of a list comprehension.**

        [x**2 for x in range(10)]
        [x for x in range(10) if x % 2 == 0]
        [(x,y) for x in range(5) for y in range(5) if x+y<3]

* **Give an example of cell and line magic commands in Jupyter.**

firstly need to do %lsmagic

%timeit, %whos

* **Write a "hello world" function in python (syntax errors are not ok in hello world even on paper).**

       def hello_world():
           print("Hello, world!")
       
        hello_world()

* **What are keyword function arguments in python and what is their advantage?**

In Python, keyword function arguments allow you to pass arguments to a function using the syntax **parameter_name=value** instead of relying on the order of arguments.

* **Why shouldn't you do from numpy import *?**

Importing all symbols from a module can introduce performance overhead. It forces the interpreter to load and parse all the symbols, even if you don't use them in your code. This can increase the memory usage and impact the overall execution speed of your program.

* **What is the advantage of using numpy arrays over lists? What are the dangers?**

Performance: NumPy arrays are optimized for performance.

Memory Efficiency: NumPy arrays are more memory-efficient compared to lists. 

NumPy arrays provide a wide range of built-in functions and methods on arrays.

If you assign this to something, this acts like a "reference" instead of copy

* **What's the most widely used package for plotting in python?**

matplotlib

* **What's the purpose of __str__ method in a python class?**

The __str__ method in a Python class is used to define a string representation of an object. It allows you to define how the object should be represented as a string when you explicitly convert it or print it.

       class Person:
           def __init__(self, name, age):
               self.name = name
               self.age = age

           def __str__(self):
               return f"Person(name='{self.name}', age={self.age})"

           # Create a Person object
            person = Person("Alice", 25)

* **What package can you use in python for symbolic calculations?**

SumPy

* **What are decorators? Write an example (minor syntax errors are ok here)**

Decorators are functions used to modify other functions, that is allowing the user to add new functionality to an existing object without modifying its structure. We also can use decorators with classes.

             def change_sign(func):
                def wrapper(*args, **kwargs):
                    return -func(*args, **kwargs)
                return wrapper
            
            @change_sign
             def my_f(x):
                return 7*x
            
            @change_sign
             def product(x,y):
                return x*y
            
             print(my_f(x))
             print(product(x,y))

* **Name two ways of calling c++ code from python.**

Using a C++ library with Python bindings

Using CPython's C API

* **What is pandas? Name at least 5 functions from that package.**

Pandas is an Python package that is widely used for data analysis and machine learning.

       import pandas as pd
        df = pd.read_csv("some_example.csv")
        df.describe()
        df.head()
        df.info()
        df.tail()
        df.dropna()
        df.reset_index()