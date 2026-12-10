# Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given non-negative integer is a palindrome using a `while` loop.

## 🧠 Algorithm
1. Start the program.
2. Read an integer from the user and store it in `num`.
3. Check whether the number is non-negative.
4. Store the original number in `temp` and initialize `rev` to 0.
5. Use a `while` loop to reverse the digits:
   - Calculate the last digit using `temp % 10`.
   - Append it to the reversed number using `rev = rev * 10 + temp % 10`.
   - Remove the last digit using `temp = temp // 10`.
6. Compare `rev` with `num`.
7. Display whether the number is a palindrome.
8. Stop the program.

## 🧾 Program
```python
num = int(input("Enter a number: "))

if num < 0:
    print("Please enter a non-negative integer.")
else:
    temp = num
    rev = 0

    while temp > 0:
        rev = (10 * rev) + (temp % 10)
        temp = temp // 10

    if rev == num:
        print(num, "is a palindrome.")
    else:
        print(num, "is not a palindrome.")
```

## 📤 Sample Output
```text
Enter a number: 121
121 is a palindrome.
```

Another example:
```text
Enter a number: 123
123 is not a palindrome.
```

## ✅ Result
Thus, the Python program to check whether a non-negative integer is a palindrome using a while loop was executed successfully.
