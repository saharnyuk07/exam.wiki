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



        