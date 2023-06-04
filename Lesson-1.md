# Lecture 1

## types

int; 
long int ;
long long int;
float;
char;
double ;
short int ;
std::string ;

## loops

for (int i=0;i<10;i++){};

while (exp){};

if {} else{};

## static arrays

        int a[7];

        for (int i = 0; i < 7; i++){

           a[i] = i;

         }
## QUESTIONS 1

* name at least 5 variable types in c++

_   int, long int, long long int, short int, float, char, std::string, doudle_
* what is "int overflow"?

_Integer overflow in C++ occurs when the result of an arithmetic operation on integers exceeds the maximum value that can be represented by the data type._

* why using namespace std might not be a good idea?

std:: helps to understand from where you use this method (from iostream)

* which header do you have to include for the access to std::cout?

   _iostream_
* what would be the simplest "legal" program in c++?

     _int main() {_
            _};_
* what is the difference in c++ between struct and class?

_in class by default all it's member are private_
* what does break statement do in a loop?

_ the break statement is used to terminate the execution of a loop prematurely_
* what does continue statement do in a loop?

_the continue statement is used to skip the remaining code within a loop iteration and move on to the next iteration_
* how do you define a static array of type int and size 7?

_int arr[7];_
* what can you use to read interactive user input?

_std::cin>> ;_

## Snippet 1 

//BAD CODE 1

         int a{8},b{8};

         if (a=b){

         std::cout<<"equal"<<std::endl

         }

**Answer:**
a==b (= is an assignment statement) and don't have ; after endl 

//BAD CODE 2

         {int a{2};}
         a=4;

**Answer:**
         it assigns a new value of 4 to the variable a after it has already been initialized with the value of 2
        
        int a = 2;
        a = 4;

//BAD CODE 3

        double x{0.5},y{0.5};
                if(x==y){
                    std::cout<<"x is equal to y"<<std::endl;
                }
**Answer:**
 they won't be equal because of double type

        double x{0.5},y{0.5};
                if(std::abs(x)== abs(y)){
                    std::cout<<"x is equal to y"<<std::endl;
                }


//BAD CODE 4

        int x{1},y{1};
        while (x<10){
           std::cout<<x<<" "<<std::endl;
           y++;
        }

**Answer:**
infinity loop x++

//BAD CODE 4

        int ar[10];
        for (int i=0;i<=10;i++){
          ar[i]=i;
        }

**Answer:**
i < 10

//BAD CODE 5

        struct mystruct{
        private:
          int a;
          int b;
        }
        int main(){
          mystruct S;
          S.a=8;
          S.b=7;
          return 0;
        }

**Answer:**
if members of class are private they can't use un code (delete private)