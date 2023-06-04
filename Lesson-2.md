### Lecture 2

## Functions

void - doesn't return; int return;

## Ref and point

passing by reference:

       void add_two_ref(int& a){
           a=a+2;
       }
passing by pointer:

       void add_two_point(int* a){
            *a = *a + 2 ; 
       }

Arrays are already pointers and will always be passed "by pointer"

       void print_array(int* arr, const int N){
           //accessing "normally"
           for(int i=0;i<N;i++){
               std::cout<<arr[i]<<" ";
           }
           std::cout<<std::endl;
           //accessing with "pointer arythmetics"
           for(int i=0;i<N;i++){
               std::cout<<*(arr+i)<<" ";
           }
           std::cout<<std::endl;
}

**A pointer** is a variable that stores the memory address of whatever it points to

           int a{0};
           int* pointer{nullptr}; //doesn't have to be initialized, but it's better to put `nullptr` when you create it.
           pointer=&a; //here & means *address of the variable*

A reference is defined with the & and should be initialized at declaration. 

You can have different functions with the same name if they have a different number of type of the input parameters.

## Recursive 

Functions can call themselves, in that case they are called recursive functions.

           unsigned long long int factorial(int N){
               if(N==1){
                   return 1;
               }else{
                   return N*factorial(N-1);
               }
           }

## Class members

Classes can have member functions that act on member variables. One of the special member functions that doesn't have a return type at all is _constructor_. Constructors exist to initialize class member variables. Default constructor takes no parameters

Default contractor 

        CClass() {
        x = 0; y = 0; }

Constructor with parameters:

       CClass(double x_0, double y_0): x {x(x_0), y(y_0) {}

Can use this also to work with private members of class

       auto getx();//this is c++14 standard
       auto gety();
       void setx(double a);
       void sety(double a);
       
       void print();

If you want to write a function for class you need to initialise it in class and write it in or out class 

       void CClass::print() { std::cout << Class.x << std::endl; }

In main use this Class.print()


## QUESTIONS 2 

* What is a reference?

_allows you to refer to an object using a different name, and any modifications made through the reference are reflected in the original object_

* What is a difference between passing variables to functions by reference and by value?

_passing by reference do not copy a variable in function and can allow to modify the variable in function _

* Why do we want to pass variables to functions by reference rather than by pointer?

_to avoid debugs with pointers, because you need dereferenced using the * operator to access the value they point to_

* If the function accepts pointers (signature int function(int* a)), how do you pass a variable defined as int x to it?

       int x = 5;
       int result = function(&x);

* Why do we want to use const modifier whenever possible?

_for avoid a change of your variable which haven't to be changed _

* If you have a pointer named p, how do you access a value it points to? What is the name of that process?

       int main() {
           int x = 5;
           int* p = &x;  // p points to the address of x

           // Access the value pointed to by p using the dereference operator *
           int value = *p;

_Dereferencing the pointer allows you to access and manipulate the value stored at the memory location it points to_

* What value is stored in the pointer variable itself?

The value stored in a pointer variable itself is the memory address it holds.

* What can you say about a function that has signature void function()?

this function doesn't return anything 

* What is an auto keyword?

type that allows the compiler to automatically deduce the type of a variable based on its initializer expression

* What is function overloading?

We can write several functions with the same name if them takes for input different types 

* What is a recursive function?

This is a function that calls itself 

* What is the role of a constructor in a class?

to initialize class member variables or set default values to class members

* How can we change private member variables of a class?

we can write a function set() in within class which allow to change it   

        class MyClass {
        private:
           int privateVar;

        public:
           void setPrivateVar(int value) {
               privateVar = value;
           }
       };  


## Snippet 2

Snippet 1:

//BAD CODE 1

       void add_two(int* a){
           a=a+2;
       }
       int main(){
           int var{0};
           add_two(&var);
           std::cout<<var<<std::endl;
           return 0;
       }   

**Answer**

       *a=*a+2;

Snippet 2:

//BAD CODE 2

           void swap(int a, int b){
              int temp{a};
              a=b;
              b=a; 
           }
           int main(){
              int var1{8}, var2{9};
              swap(var1,var2);
              std::cout<<var1<<" "<<var2<<std::endl;
              return 0;
           }

**Answer**

       swap(int& a, int& b)


Snippet 3:

//BAD CODE 3

       class CMyClass{
           int a;
           CMyClass(int x):a(x){};
       }
       
       int main(){
          CMyClass c(7);
          std::cout<<"this won't work"<<std::endl;
          return 0;
       }

**Answer**
public on class

Snippet 4:

//BAD CODE 4

          int main(){
          int x=4;
          int& y;
          
          ......
          }

**Answer**
You can't initialize reference without value in which it will be point

       int& y = x;