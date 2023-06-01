### Lecture 3

## Compiling 

create mew file
       g++ -o hello.x hello.o

To avoid multiple inclusions, we need header guards 

       #ifndef HELLO_F
       #define HELLO_F
        void hello();
       #endif

This pragma command is not in the language standard and only exists if compilers implemented it.

In hpp file 
       #pragma once
       class{}

In cpp file 
       <"your.hpp">
       functions()

## Makefile

main_folder main.cpp
include your.hpp
src your1.cpp, your1.cpp 

       CC = g++
       INCDIR = include
       CFLAGS = -c -I($INCDIR)

       output: main.o %.o
              ($CC) mail.o your1.o your2.o -o _output_ //$@
       main.o: main.cpp
              ($CC) $(CFLAGS) mail.cpp 
       src/%.o: src/%.cpp
              ($CC) $(CFLAGS) _your1.cpp your2.cpp_ //$^
       clean:
             rm -r *.o output

this are called "rules". A rule consists of three parts:

one or more targets,

zero or more dependencies

zero or more commands

       TARGET : DEPENDENCIES
       <TAB> COMMANDS

**$@** evaluates the name of the current target

**$^ **evaluates to filenames of all the prerequisites, separated by spaces.

**$< **evaluates to the name of the first dependence

**% **to specify patters in names

## Operator overloading

to redefine the behavior of operators

**friend** to access private member variables. define in class

       friend CClass::operator+ (const int& a, const &CClass c);

Outside class

       CCoords operator+(const int& b, const CCoords& c){
       result ...};

## Working with files

include the header <fstream>

define variables use for accessing the files: **std::ofstream** for output and **std::ifstream** for input

       std::ofstream filevar("test.txt");
       std::ifstream filevar2("test.txt");
       
       filevar << "1 2 3"<<std::endl;
           filevar.close();
           int a{0},b{0},c{0};
           filevar2 >> a >>b >>c;
           std::cout<<a<< " " <<b <<" "<< c<<std::endl;
           filevar2.close();
           //this will append instead of overwriting
           
           //If you don't want to overwrite 
           filevar.open("test.txt", std::ios_base::app);
           filevar << "1 2 3"<<std::endl;
           filevar.close(); 

## QUESTIONS 3
* How do you create an object file with g++?
* Why can't you just have eveything in one file?
* What is the purpose of a "header guard"?
* What does -IFOLDER_NAME mean when passed to g++?
* Do tabs matter in a Makefile?
* What does $@ mean in a Makefile?
* What does $^ mean in a Makefile?
* How to use make with a makefile that is not named Makefile?
* What does it mean if a function is a friend of a class?
* Why should non-class member operators be friends of classes?
* Which header do you need to include to work with files?
* How do you open a file in append mode?