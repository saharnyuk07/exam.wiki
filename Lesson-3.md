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

g++ -c hello.x hello.o

* Why can't you just have everything in one file?

can allow to reuse existing functions/class use in another project, readability of your code, compilation efficiency

* What is the purpose of a "header guard"?

To avoid multiple inclusions in header file 

* What does -IFOLDER_NAME mean when passed to g++?

is used to specify an additional directory to be included in the search path for header files

* Do tabs matter in a Makefile?

Yes

* What does $@ mean in a Makefile?

name of current target

* What does $^ mean in a Makefile?

name of all the DEPENDENCIES
 
* How to use make with a makefile that is not named Makefile?

make -f MyMakefile

* What does it mean if a function is a friend of a class?

it can use private or protected members of this class

* Why should non-class member operators be friends of classes?

to have an access to private member of class

* Which header do you need to include to work with files?

fstream

* How do you open a file in append mode?

filevar.open("text.txt", std::ios_base::app)

## Snippets 3

//BAD CODE 1

            CCoords CCoords::operator+(const int& b) {
               CCoords result;
               result.x = x + b;
               result.y = y + b;
               return result;
           }
            int main(){
            CCoords c;
            c.x=0;c.y=3;
            auto cc=2+c;
           }

**Answer**

auto cc=2+c no way, only c+2 because we have only this operator

Snippet 2

//BAD CODE 2

            class MyClass{
             int x;
             MyClass():x(0){};
           }
            std::ostream& operator<<(std::ostream& os, const MyClass& m){
            os<<m.x<<std::endl;
            return os;
           };
            int main(){
               MyClass m;
               std::cout<<m<<std::endl;
           }

**Answer**

not include in class and no friend 

        friend std::ostream& operator<<(std::ostream& os, const MyClass& m)

Snippet 3:

//BAD CODE 3

         int result;
         for(int i=0;i<N;i++){
           result=calculate_result();//valid function defined somewhere else
           std::ofstream filevar("results.txt");
           filevar<<result<<std::endl;
           filvar.close();
        }

**Answer**

will override file 

       std::ostream filevar("text.txt", std::ios_base::app);