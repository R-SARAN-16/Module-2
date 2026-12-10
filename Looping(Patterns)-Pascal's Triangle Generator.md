# 🔺 Looping (Patterns) – Pascal's Triangle Generator in Python

## 🎯 Aim
To write a Python program that generates Pascal's Triangle for the number of rows entered by the user.

## 🧠 Algorithm
1. Start the program.
2. Read the number of rows from the user.
3. Check that the number of rows is positive.
4. Use an outer `for` loop to generate each row.
5. For each row, print leading spaces to form a triangle.
6. Use an inner loop to calculate and print each value using the binomial coefficient.
7. Stop the program.

## 🧪 Program
```python
rows = int(input("Enter the number of rows: "))

if rows <= 0:
    print("Please enter a positive number of rows.")
else:
    for i in range(rows):
        print(" " * (rows - i), end="")

        value = 1
        for j in range(i + 1):
            print(value, end=" ")
            value = value * (i - j) // (j + 1)

        print()
```

## 📤 Sample Output
```text
Enter the number of rows: 5
     1
    1 1
   1 2 1
  1 3 3 1
 1 4 6 4 1
```

## 📐 Formula
The value at position k in row n is calculated using the binomial coefficient:

**C(n, k) = n! / [k! × (n - k)!]**

Here:
- **n** represents the row number (starting from 0).
- **k** represents the position in that row (starting from 0).
- **!** represents factorial.

## ✅ Result
Thus, the Python program to generate Pascal's Triangle for the specified number of rows was executed successfully.
