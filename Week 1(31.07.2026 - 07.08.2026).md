# Day 1 - 31.07.2026

## Problem 1 -  Write a program to print the first N even whole numbers(including 0)

## code
```python
no_of_even_nos = int(input())
for i range(0, no_of_even_nos):
    print(i*2, end = ' ')
```
---

## Problem 2 - Write a program to print the first N odd numbers

## code
```python
n = int(input())
for i in range(0, n):
    print((i*2) + 1, end = ' ')
```
---

## Problem 3 - Find the sum of all multiples of 3 from 1 to N(inclusive). A Number is considered a multiple of 3 if it is exactly divisible by 3

## code
```python
n = int(input())
counter = 0

for i in range(1, n+1):
    if i % 3 == 0:
        counter += i
print(counter)
```
---

# Day 2 - 01.08.2026

## Problem 4 - Write a program to calculate and print the sum of digits of a given number

## code
```python
n = input()
n_arr = []

for i in n:
    n_arr.append(int(i))
print(sum(n_arr))
```
---

# NOTE 

```python
n = int(input())
arr = list(map(int, input(), split()))
```
n is the no of elements in the list and the second line gives the list with the no of elements entered by the user

## Problem 5 - Given the list of N integers, find the product of all the numbers in the list. Print the final product

## code
```python
n = int(input())
arr = list(map(int, input().split()))

ctr = 1
for i in arr:
    ctr *= i
print(ctr)
```
---

## Problem 6 - You are given a non-negative integer N. Your task is to repeatedly calculate the sum of its digits until the result becomes a single digit. Print that single-digit value.

## code
```python
n = int(input())
if n == 0:
    print(0)
else:
    result = n%9
    print(9 if result == 0 else result)
```
c



