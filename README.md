# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To convert a decimal number into its binary equivalent using Python’s built-in function.

## 🧠 Algorithm
1.Start

2.Take input from the user for a decimal number.

3.Use Python’s built-in bin() function to convert the decimal number to binary.

          bin(number) returns a string representing the binary value prefixed with 0b.

4.Print the binary result.

5.End
## 🧾 Program
```
def decimal_to_binary(decimal_number):
    return bin(decimal_number)
decimal_number=int(input())
binary_number=decimal_to_binary(decimal_number)
print(binary_number)
```

## Output
<img width="767" height="261" alt="image" src="https://github.com/user-attachments/assets/a55dac95-8c29-439b-8b93-b4c97a9f5405" />


## Result
The program successfully converts any given decimal number into its binary form.

# Functions in Python: Division Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their division using the / operator.


## 🧠 Algorithm
1.Start

2.Define a function func(a, b) that returns the result of a / b.

3.Input the first number a (dividend).

4.Input the second number b (divisor).

5.Call the function func(a, b) and store/print the result.

6.End
## 🧾 Program
```
def func(a,b):
    return a/b
a=int(input())
b=int(input())
print(func(a,b))
```

## Output
<img width="694" height="260" alt="image" src="https://github.com/user-attachments/assets/0b91b9f1-9141-4183-9bab-40a02895f84b" />


## Result
Thus,the Python program that defines a function which accepts two values and returns their division using the / operator is created successfully.

# Lambda Function in Python: Multiplication of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` ,`b`and `c` and returns their multiplication.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a * b`*`c`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```
i=int(input())
j=int(input())
z=int(input())

f = lambda a, b,c: a*b*c

print(f(i, j,z))
```
## Output
<img width="802" height="324" alt="image" src="https://github.com/user-attachments/assets/ca063c4d-fa96-4026-be79-7e7022b33ca4" />


## Result
Thus,the Python program that defines a lambda function which takes two arguments a ,b and c and returns their multiplication is created successfully.

# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
def pascal_triangle(n):
    for i in range(n):
        row=[1]
        for j in range(1,i):
            row.append(prev_row[j-1]+prev_row[j])
        if i>0:
            row.append(1)
        print(" ".join(map(str,row)))
        prev_row=row
n=int(input())
pascal_triangle(n)
```

## Sample Output
<img width="996" height="573" alt="image" src="https://github.com/user-attachments/assets/ea5a4121-c588-4082-afc4-b103ae1a30da" />


## Result
Thus,the Python program that generates Pascal's Triangle using numbers. The number of rows is accepted from the user is created successfully.


## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```
num=int(input())
temp=num
rev=0
while temp>0:
    digit=temp%10
    rev=rev*10+digit
    temp//=10
    
if rev==num:
    print(f"The given number {num} is a Palindrome".format(num))
else:
    print(f"The given number {num} is not a palindrome".format(num))

```
## Output
<img width="1071" height="270" alt="image" src="https://github.com/user-attachments/assets/d1375190-43d0-4bb3-8000-15b58f6fb716" />


## Result
Thus,the Python program that checks whether a given number is a palindrome using loops is created successfully
