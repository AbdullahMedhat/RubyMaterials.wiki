# Variables

***

## Overview
Computers can do what we can't do in a very accurate and fast way than our brains, but we can control it programmatically.

## Problem
What if you told what the summation of 5 + 3? you will say eight because 
- you know the summation operation
- you know the numbers(3,5)
- The numbers are easy to sum

but what If asked you what is the summation of 2 unknown numbers, you won't know the answer, you already know the summation operation but you don't know the numbers and this is a problem... and here's the solution.

## Solution
to solve the previous problem we will use 'variables'.
'Variables' used to store data, any type of data to do whatever you need.

so the previous problem we don't the numbers, so simply we can write a code receive any unknown numbers and do the summation operation.

we will declare 2 variables for example(number1 and number2) and we will tell the computer when you got any 2 numbers tell me the summation of it.

## example:
```
puts 'Please enter the first number'
number1 = gets.chomp
puts 'Please enter the second number'
number2 = gets.chomp

summation_results = number1 + number2
puts summation_results
```

