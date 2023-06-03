# Lecture 7


## Questions 7

* what is this [](){}()?

lambda function 

* what's the general structure of a lambda function?

[CAPTURES](PARAMETERS)->RETURN_TYPE{WHAT THE FUNCTION DOES}();

* what does "mutable" keyword do in a lambda function?

The things captured by value are captured at the moment the lambda was created, not when it was called. Also, you can't change them by default. To do that, you need a keyword mutable