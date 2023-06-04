# Lecture 7

## Lambda functions

The general possible structure of a lambda function is

       [CAPTURES](PARAMETERS)->RETURN_TYPE{WHAT THE FUNCTION DOES}();

Since we are using lambdas outside of STL, we probably need to give them names. The easiest way is let the compiler decide the type for you (it's actually different for each function)

        auto func = [](int i){ return i; };

The things captured by value are captured at the moment the lambda was created, not when it was called. Also, you can't change them by default. To do that, you need a keyword mutable

        int a{0};
        auto very_useful_lambda = [a]() mutable {a=a+2;
           std::cout << a << std::endl;
       };



## Questions 7

* what is this [](){}()?

lambda function 

* what's the general structure of a lambda function?

[CAPTURES](PARAMETERS)->RETURN_TYPE{WHAT THE FUNCTION DOES}();

* what does "mutable" keyword do in a lambda function?

The things captured by value are captured at the moment the lambda was created, not when it was called. Also, you can't change them by default. To do that, you need a keyword mutable