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


## Questions 6

* what are protected class members?

is a member of a class that is accessible within the class itself and by its derived classes

* what are virtual functions?
* what is an abstract class?
* explain dynamic (runtime) polymorphism
* why destructors should be made virtual?