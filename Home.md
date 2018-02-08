Go to [CSE 202 2018 Winter](https://protovision.github.io/cse_202_winter_2018/)
for course instructions.

__Additional Notes:__

* [http://en.cppreference.com/w/](http://en.cppreference.com/w/)
    * [C++ language](http://en.cppreference.com/w/cpp/language)
    * [C++ standard libraries](http://en.cppreference.com/w/cpp/header)
* [CSE 201 Command Line Lab](https://github.com/csusbdt/201-2017-fall/wiki/Command-Line)
* [Codecademy command line tutorial](https://www.codecademy.com/learn/learn-the-command-line)
* [[Vi]]

## Memory leaks

Use _valgrind_ under Linux for stats on memory leaks.

~~~
valgrind ./a.out
~~~

I read that valgrind now works under OS X.  See [stackoverflow](https://stackoverflow.com/questions/40650338/valgrind-on-macos-sierra) for details.  Based on this discussion, I decided to install from the development source.

~~~
git clone git://sourceware.org/git/valgrind.git
cd valgrind
./autogen.sh
./configure
make
sudo make install
~~~

## Lvalues and rvalues

C++ expressions evaluate to values.  When a value goes into a register,
it is called an _rvalue_; and when it goes into addressable memory,
it is called an _lvalue_.

[Standard I/O](https://protovision.github.io/cse_202_winter_2018/notes/n3/n3.html)

Stream insertion and extraction operators evaluate to their left hand sides, which allows for the following types of cascading operations.

~~~
std::cout << "Hi " << name << std::endl;
~~~

## Sleeping

To pause for 3 seconds, do the following.

~~~
system("sleep 3");
~~~

__Quiz 4__

The results of the following program is predictable because
_x_ is initialized to 0 before the assignment operation executes.

~~~
#include <iostream>

int x = x;

int main () {
  std::cout << x << std::endl; 
}
~~~

[Preprocessor](https://protovision.github.io/cse_202_winter_2018/notes/n14/n14.html)

Macros are named expressions that the preprocessor uses to insert code prior to compilation.
There are 2 types of macros: object-like and function-like.
Object-like macros associate a simple name with a string
and function-like macros associate a parametrized name with a 
parametrized string.
The following program illustrates object-like macros and function-like macros.

~~~
// This program illustrates object-like and function-like macros.
//
// In the code, OBJ is an object-like macro and FUNC(a) is a 
// function-like macro.

#include <iostream>

#define OBJ      "Hello, world!"
#define FUNC(a)  std::cout << a << std::endl;

int main() {
        std::cout << "Hello, world!" << std::endl;  // Prints "Hello, world!"
        std::cout << OBJ << std::endl;              // Prints "Hello, world!"
        FUNC("Hello, world!")                       // Prints "Hello, world!"
        FUNC(OBJ)                                   // Prints "Hello, world!"
}
~~~





<!--

## Lecture Topics

| Week | Topics<br>(C++ keywords are in _italics_.) |
|------|--------------------------------------------|
| 1    | [[Signedness]]<br>[[Integer size modifiers]]<br>[[Floating-point types]]<br>[[Literals]]<br>[[Standard I/O]]<br>[[I/O manipulators]]<br>[[Assignment (simple assignment, addition assignment, etc.)]]<br>[[Increment and decrement]]<br>[[Common mathematical functions]]<br>_[[switch]]_<br>_[[continue]]_<br>_[[break]]_ |
| 2    | [[Classes]]<br>[[Structures]]<br>[[Conversions (implicit and explicit, casting)]]<br>[[Initialization (default, value, copy, direct, aggregate)]]<br>[[Constructors (default, converting, copy)]]<br>[[Copy assignment]]<br>[[Destructor]]<br>[[Lifetime]]<br>[[Operator overloading]]<br>_[[friend]]_<br>_[[explicit]]_ |
| 3    | [[Header files]]<br>[[Preprocessor]]<br>[[Compiler flags]]<br>[[Storage duration and linkage]]<br>[[Namespaces]]<br>[[Name lookup]]<br>_[[using]]_<br>_[[using namespace]]_<br>[[Makefiles]] |
| 4    | [[Arrays]]<br>[[Strings]]<br>[[C-strings]]<br>[[Character classification functions]]<br>[[ASCII chart]]<br>[[Vectors]] |
| 5    | [[Memory model]]<br>[[Pointers]]<br>[[References]]<br>_[[new]]_<br>_[[delete]]_<br>[[Random number generation]]<br>[[Date and time]] |
| 6    | [[Iterators]]<br>[[STL algorithms]]<br>_[[pair]]_<br>_[[map]]_ |
| 7    | [[Derived classes]]<br>[[Virtual functions]]<br>[[Abstract classes]]<br>[[Polymorphic objects]]<br>_[[typeid]]_<br>_[[type_info]]_<br>_[[dynamic_cast]]_ |
| 8    | [[File I/O]]<br>[[String I/O]]<br>_[[rename]]_<br>_[[remove]]_<br>_[[tmpnam]]_<br>[[C-style I/O]] |
| 9    | [[Enumerations and enumerators]]<br>[[Unions]]<br>[[Bit fields]]<br>[[Bitmasks]]<br>_[[bitset]]_<br>[[Bitwise operators]] |
| 10   | [[Templates]]<br>[[Allocators]]<br>[[Uninitialized storage functions]] |
-->
