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

       INSIDE CLASS for copy constructor:
       template <typename T>
       MyClass (MyClass<T> const& a): size_(a.size), data_(new int[size_]){
       //first check for self-assignment
        if (this != &p) {
       for (int i = 0; i < size_; i++ ){
          data_[i] = a.data_[I]; 
          }}

       INSIDE CLASS for assignment operator: 
       template <typename T>    
       MyClass& operator= (MyClass<T> const& a)


       
Sometimes you mihgt want to "move" your object instead of copying it (for example, if the object was temporary). There is std::move that does that for standard objects and can also do that for you if you create a move constructor and move assignment operator.