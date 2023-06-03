#   Memory management

**FOR DINAMIC ARRAYS**

The memory your program uses is divided into a "heap" and a "stack". Stack is small (and thus fast), heap is as big as your operative memory allows. To allocate the memory on a "heap", use new, to free it, use delete or delete[]:

       int* p1 = new int;
       int* p = new int[N];
       for (int i=0, i < N, i++){
       p[i] = i;
       }
       delete p1;
       delete[] p;

If you are only allocating one object and not an array, use delete without brackets:

## Allocation inside the classes

Now have a constructor and destructor obligatory:

       template <typename, T>

       class MyClass{
       public:
       T* data;
       MyClass(const int& N);
       ~MyClass();

       };

       template <typename, T>
       
       MyClass<T>::MyClass(const int& N) {
       data = new T[N];
       for (int i = 0; i < N, i++){
       data[i] = I;
       }
                                          };
       
       template <typename, T>
       MyClass<T>::~MyClass(){
       delete [] data;
       data = nullptr;
                            };


A general rule is that, if you are having pointers in your class and need a destructor, you also need to overload assignment operator and the copy constructor. If you are sure that you will never use them, make them delete do **CMyClass& operator=(const CMyClass& a) = delete;**

If you want to:  Class A, B
B = A (and here you want to assignment to B value A) _- overload assignment operator_ or C = A (and here you want a copy of A, not A) - _copy contractor_

## ASSIGMENT OPERATOR:
          
           template <typename T>
        CMyClass<T>& CMyClass<T>::operator=(const CMyClass<T>& p){
       //first check for self-assignment
        if (this != &p) { 
       //copy non-dynamic variables
       	size=p.size;
       //free memory of existing dynamic variables
       	if (data != nullptr){
       		delete[] data;
       		data=nullptr;
           }	
       //create and copy dynamic variables
       	if(p.data==nullptr){data=nullptr;}
	        else{
	       	data = new T[size];
       		for(int i=0;i<size;i++){
	       		data[i]=p.data[i];
               };
       	}//else	
       }//of cheking for self-assignement
        return *this;
       };

## COPY CONSTRUCTOR

              template<typename T> 
        CMyClass<T>::CMyClass ( const CMyClass<T>& p ) {
       //first check for self-assignment
        if (this != &p) {
       //copy non-dynamic variables
       	size=p.size;
       //create and copy dynamic variables
       	if(p.data==nullptr){data=nullptr;}
       	else{
       		data = new T[size];
       		for(int i=0;i<size;i++){
       			data[i]=p.data[i];
               };
       	}//else
       	
       }//of cheking for self-assignement
           
       }//copy constructor 
       
Sometimes you mihgt want to "move" your object instead of copying it (for example, if the object was temporary). There is std::move that does that for standard objects and can also do that for you if you create a _move constructor_ and move _assignment operator_.

C = A and delete A

## Move contractor: 

           template<typename T> 
           CMyClass<T>::CMyClass ( CMyClass<T> && p ) {
          //first check for self-assignment
           if (this != &p) {
          //copy non-dynamic variables
          	size=p.size;
              p.size=0;
          //create and copy dynamic variables
              data=p.data;
              p.data=nullptr;
          }//of checking for self-assignment
    
          }

Now if you do

           auto obj5=std::move(obj3); 

move constructor will be called. Notice, how the above case doesn't call an assignment operator. However,

           obj5=std::move(obj2);

does.

**Class A, B**

**Copy constructor when C = A, A is not deleted**

**Assignment operator when B = A, B is deleted**

**Move contractor when C = A, A is deleted**

**Move assignment operator B = A, B old is deleted and A is deleted**


## Questions 5

* how do you allocate a dynamic array in C++?

by new [] and learn the code at the start of page

* whats the difference between delete and delete[]?

use delete then use new, and use new [] then use delete []

* when do you need to overload assignment operator for your class?

In cases then you want to assignment some value to existing value. Class A, B; B = A;

* when do you need to create a copy constructor for your class?

In cases then you want to get a copy of value to new value. Class A, B; class C = A;

* when do you need to create a move constructor for your class?

In case then you want to move all you old value to another new value (example, then you had a temporary value)

* what should you do if your class allocates resources, but you are sure you will never need a copy constructor?

You need to delete copy constructer,  CMyClass ( const CMyClass<T>& p ) = delete