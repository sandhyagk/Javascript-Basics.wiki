# Variables
* Variable is used to store data temporarily in computer's memory. So we store data somewhere and give that memory location a name and with this name we can read the given location in the future.
* Declaring a variable using var keyword before ES6.
* Now will declare a variable using let keyword.
## Rules for naming Variables
1. It cannot be reserved keyword
2. Should be meaningful or descriptive name
3. Cannot start with number
4. Cannot contain space or hypen(-)
5. Use camel notation
6. Are Case sensitive

Eg: 1. let firstName; // undefined
    2. let firstName = "abc";

# Constants
1. If we use const keyword while initializing variable, value of the variable will not change through out the program.
Eg: const PI = 3.14;
PI = 1.41;
console.log(PI);
//output: uncaught TypeError: Assignment to constant variable at line 3
2. use let keyword if we want to change the value of the variable.



