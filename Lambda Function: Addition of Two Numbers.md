# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a lambda function which accepts two arguments and returns their sum.

## 🧠 Algorithm
1. Start the program.
2. Read two integer values from the user.
3. Define a lambda function named `f` that accepts `a` and `b` and returns `a + b`.
4. Call the lambda function with the two input values.
5. Display the sum.
6. Stop the program.

## 🧾 Program
```python
a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))

f = lambda a, b: a + b

print("Sum:", f(a, b))
```

## 📤 Sample Output
```text
Enter the first number: 12
Enter the second number: 8
Sum: 20
```

## ✅ Result
Thus, the Python program to add two integers using a lambda function was executed successfully.
