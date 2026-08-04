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

---

