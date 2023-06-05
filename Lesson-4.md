### Lecture 4

## Templates

       template <typename T>
        void print(const T& x){
           //all we need is the operator << be defined for the type T
           std::cout<<x<<std::endl;
       }

        double a{3.9};
        print<int>(a);

When we define the functions outside the class, we still need to specify the template keyword.

Extra templates

         template<typename T> 
         template<typename M> 
            void CMyClass<T>::print_extra(const M& val) {
            std::cout<< field1<<" "<<field2 <<" "<<val<<std::endl;    
        }

# Non-type template parameters:

In addition to templating functions/classes on types, we can also template them on "integer" numbers. By "integer" here is meant anything that is mathematically integer, not just int.

         template <typename T, short int N>
         void add_number(T& var){
            var=var+N;
        }

         int main(){
            double b{4.7};
            add_number<double,7>(b);
            std::cout<<b<<std::endl;
            return 0;
        }

# Template specialization:

Template specialization is a feature in C++ that allows you to provide custom implementations for specific template arguments. It allows you to define different behavior for a template when a particular set of template arguments is used.
             
             #include <typeinfo>
             
              template <typename T>
             void CMyClass<T>::Function(){
                if constexpr(std::is_same_v<int,T>){
                    std::cout<<"we are dealing with int"<<std::endl;
                }
                if constexpr(std::is_same_v<double,T>){
                    std::cout<<"we are dealing with double"<<std::endl;
                }
                if constexpr(std::is_integral_v<T>){
                    std::cout<<"something \"integer\" "<<std::endl;
                }else{
                    std::cout<<"something non \"integer\" "<<std::endl;
                }
            }

# Variadic templates:

You can template on a variable number of arguments

First, you need to write a "normal" print function:

             template <typename T>
             void myPrint(const T& arg){
                 std::cout<<arg<<" ";
            }
Then, you use ... (ellipsis) to tell the compiler that the number of variables can change:

             template <typename T, typename... Types>
             void myPrint(const T& arg, const Types&... args){
                std::cout<<arg<<" ";
                myPrint(args...);
            }
You need the "normal" print function here to stop the recursion.

## Containers: std::array and std::vector

#include array

                 std::array<int,5> arr;//you need to pass the number of elements just like with the static array

#include vector

std::vector provides dynamic array functionality that handles its own memory management.

2-dimentional arrays/vectors

When working with matrices, you generally want the data to be contiguous in memory, so never use something like std::vector<std::vector<int>>. Use one-dimensional storage instead and access the (i,j) elements as data[i*N+j]

## Questions 4

* what's the main advantage of using templates?

you don't need to write many functions/classes to different types on input

* why do people usually put definitions of templated functions directly into .hpp files?

Because compiler needs to see the full template definition whenever the template is used with specific types

* except on types, what else can we template on?

on non type template

* what is template specialization?

you tell the template what to do on different cases of types if you need

* what is a variadic template?

template which can take various number of parametrs 

* why using push_back for std::vector is a bad idea?

it may need to reallocate and copy the elements to a larger memory block 

* how do you pass data from std::vector to a "C-style" function that needs a pointer?

       void cStyleFunction(int* data, int size) {
           for (int i = 0; i < size; i++) {
               std::cout << data[i] << " ";
           }
           std::cout << std::endl;
       }

* why you shouldn't use a "vector of vectors"?

The elements of the nested vectors are not guaranteed to be stored in contiguous memory locations

## Snippet 4

//BAD CODE 1

                  template <typename T>
                  class CMyClass{
                   T a;
                   T b;
                 }

                  int main(){
                   CMyClass var;
                  ...
                 }

**Answer**

CMyClass T 

//BAD CODE 2

                   template <typename T, double S>
                   void add_number(T& var){
                      T=T+S;
                  }

**Answer**

                  var = var + S;

//BAD CODE 3

                    template <typename... Types>
                    void myPrint(const Types&... args){
                    std::cout<<arg<<" ";
                    myPrint(args...);
                   }

**Answer**

no MyPrint for exit from recursion 
                   
                   template <typename T>
                   void MtPrint(T& element) {
                    std::cout << element << std::cin }


//BAD CODE 4

                    template <typename T>
                    void print(const T& var){
                      std::cout<<var<<std::end;
                   }

                    struct MyClass{
                      int a;
                      int b;
                   }

                    int main(){
                    MyClass var;
                     print(var);
                   }

**Answer**

need a template specialisation for this print