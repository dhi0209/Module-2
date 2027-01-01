# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```python
def result(a, b):
    mod = a % b
    print("The result of", a, "%", b, "is:", mod)
a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))
result(a, b)
```

## Output
<img width="1087" height="452" alt="module 2(2)" src="https://github.com/user-attachments/assets/d2775ea8-7657-4047-8ed2-c7cba7d0cf7c" />

## Result
The expected output is verified
