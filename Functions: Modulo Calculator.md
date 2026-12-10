# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two integers and returns their modulo using the `%` operator.

## 🧠 Algorithm
1. Start the program.
2. Define a function named `result` that accepts two arguments, `a` and `b`.
3. Calculate the remainder using `a % b` and return it.
4. Read two integer values from the user.
5. Check that the second value is not zero.
6. Call the `result` function and display the returned remainder.
7. Stop the program.

## 🧾 Program
```python
def result(a, b):
    return a % b

a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))

if b != 0:
    print("Modulo:", result(a, b))
else:
    print("Modulo is undefined when the second number is zero.")
```

## 📤 Sample Output
```text
Enter the first number: 17
Enter the second number: 5
Modulo: 2
```

Another example:
```text
Enter the first number: 10
Enter the second number: 0
Modulo is undefined when the second number is zero.
```

## ✅ Result
Thus, the Python program using a user-defined function to calculate and return the modulo of two integers was executed successfully.
