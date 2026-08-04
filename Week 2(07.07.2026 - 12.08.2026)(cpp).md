# Day 1 (08.08.2026)

## Problem 1 - Check whether a number is even or odd
---
## code

```cpp
std::string even_or_odd(int number) 
{
  return number % 2 == 0 ? "Even" : "Odd"; //This is a method called ternary operator, it is just a shortform of writing a if-else statement
  /*
    number % 2 == 0 -> the condition for checking odd or even
    ? -> indicate to the code that it is a conditional statement (is it true?)
    : - the colon represents the else statement
  */
}
```
---

# <span style = "color:red"> Roadmap to get better in C++ and start making games
## Week 1 - Recap the basic already learnt by doing some simple problems in C++
  - GOAL -> To be a bit confident with the bare basics of C++ already learnt. Things to achieve
    - Get clear about variables, for loops, while and while do loops
    - Get clear about getting user input and outputing to the console
    - Get clear about functions in C++
  - NUMBER OF PROBLEM TO SOLVE THIS WEEK(04.08.2026 - 09.08.2026) -> 20

---

## Problem 2 - Calculate a person's age from the current year and the year of birth as inputs

```C++
#include <iostream>
int calculate_age(present_year, year_of_birth){
  cin >> present_year;
  cin >> year_of_birth;

  return present_year - year_of_birth;
}

int main(){
  int py;
  int yob;

  cout << "You are " << calculate_age(py, yob) << " years old"
  return 0;
}
```
---

## Problem 3 - Convert Seconds into Hours

```C++
#include <iostream>
#include <iomanip> //contains functions like:
/*
std::setw(int n): Sets the field width for the next output to exactly n characters.

std::setfill(char c): Fills the empty spaces of a width-limited field with character c (instead of spaces).

std::setprecision(int n): Sets the decimal precision for floating-point numbers.std::fixed: Forces floating-point numbers to display in fixed-point notation (used with setprecision to set exact digits after the decimal).

std::scientific: Forces floating-point numbers to display in scientific (exponential) notation.std::left / 

std::right: Aligns the text output to the left or right within the specified setw width.
*/
using namespace std;

float converttohrs(float seconds){
  cin >> seconds;
  return seconds / 3600;
}

int main(){
  int sec;
  cout << fixed << setprecision(3) // forces standard decimal notation with a precision of 3 digits
  cout << converttohrs(sec) << endl;
  return 0;
}
```
## note -> not all the code is documented, only the tricky ones or the ones that took a long time to solve will be in this document 

---

# TODAY(DAY 1 (04.08.2026)) - SOLVED -> 6 PROBLEMS


