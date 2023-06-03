# Lecture 6

## Inheritance 

We can derive a child class from the base class in different access modes: public, protected, private. For example:

       class Derived : public Base

**Public** inheritance makes public members of the base class public in the derived class, and the protected members ("protected" means friends and derived classes can access) of the base class remain protected in the derived class.
**protected** inheritance makes the public and protected members of the base class protected in the derived class.
**private** inheritance makes the public and protected members of the base class private in the derived class.

Note: private members of the base class are inaccessible to the derived class.

        class CBase {
         public:
           int x;
          protected:
           int y;
          private:
           int z;
       };

        class CPublicDerived: public CBase {
         // x is public
         // y is protected
         // z is not accessible from CPublicDerived
       };

        class CProtectedDerived: protected CBase {
         // x is protected
         // y is protected
         // z is not accessible from CProtectedDerived
       };

        class CPrivateDerived: private CBase {
         // x is private
         // y is private
         // z is not accessible from CPrivateDerived
       };

## Polymorphism: virtual functions

One of the key features of class inheritance is that a pointer to a derived class is type-compatible with a pointer to its base class. This is called runtime or dynamic polymorhism and is one of the key features of the object oriented design. 

Instead of overloading the functions (happens at compile time), you can override them. This requires a virtual keyword.

A class that declares or inherits a virtual function is called a polymorphic class.

                            #include <iostream>

                            class Polygon {
                            protected:
                                int width, height;
                            public:
                                void set_values (int a, int b)
                                { width=a; height=b; }
                                virtual int area (){ 
                                    return 0; 
                                }
                            //  virtual int area ()=0;//makes the class abstract, then you can't have an object of it
                                
                            };

                            class Rectangle: public Polygon {
                            public:
                                //override helps compiler and makes sure you don't type anything wrong
                                int area() override{ 
                                    return width * height;
                                }
                            };

                            class Triangle: public Polygon {
                            public:
                                int area() override{ 
                                    return (width * height / 2); 
                                }
                            };

                            int main () {
                            Rectangle rect;
                            Triangle trgl;
                            Polygon poly;
                            Polygon * ppoly1 = &rect;
                            Polygon * ppoly2 = &trgl;
                            Polygon * ppoly3 = &poly;
                            ppoly1->set_values (4,5);
                            ppoly2->set_values (4,5);
                            ppoly3->set_values (4,5);
                            std::cout << ppoly1->area() << std::endl;
                            std::cout << ppoly2->area() << std::endl;
                            std::cout << ppoly3->area() << std::endl;
                            return 0;
                            }

If a class has a pure virtual function (declared with =0), then it's an "abstract class" and you cannot have an object of it. It's used for interface only purposes. Virtual functions must be overriden in derived classes, otherwise they become abstract too.

## Questions 6

* what are protected class members?

is a member of a class that is accessible within the class itself and by its derived classes

* what are virtual functions?

is a member function of a base class that is declared with the virtual keyword. It is intended to be overridden by derived classes to provide their specific implementation of the function.

* what is an abstract class?

If a class has a pure virtual function (declared with =0), then it's an "abstract class" and you cannot have an object of it. It's used for interface only purposes. Virtual functions must be overriden in derived classes, otherwise they become abstract too.

* explain dynamic (runtime) polymorphism

is a feature of OOP when a pointer to a derived class is type-compatible with a pointer to its base class

* why destructors should be made virtual?

if you do not override a function a base will be called

If the destructor is not virtual, and a derived class object is destroyed through a base class pointer without a virtual destructor, it can lead to undefined behavior. In this case, the base class destructor will be called but not the derived class destructor, potentially causing memory leaks or incorrect destruction.


## Snippets 6

//BAD CODE 1

                            class Shape{
                            public:
                            virtual void print()=0;
                            virtual ~Shape(){};
                            }

                            class Circle: public Shape{
                            double r;
                            void print() override {std::cout<<r<<std::endl};
                            }

                            int main(){
                            Shape s;
                            Circle c; 
                            }

**Answer**

The class Shape is declared as an abstract class because it has a pure virtual function print() = 0. Abstract classes cannot be instantiated directly.

The member variable r in the Circle class was missing its access specifier. It should be made public so that it can be accessed in the print() function.


//BAD CODE 2

                            class Shape{
                            public:
                            virtual void print(){};
                            ~Shape(){};
                            }

                            class Polygon: public Shape{
                            double* v;
                            void print() override {std::cout<<"hi"<<std::endl};
                            Polygon(const int&N){v=new double[N];};
                            ~Polygon(){delete[] v;};
                            }

                            int main(){
                            Shape* s = new Circle(7);
                            s.print();
                            }

**Answer**

use the arrow operator (->) instead of the dot operator (.) because it's a pointer to an object

forget to delete the dynamically allocated Shape object at the end of main(), and do deconstructed virtual