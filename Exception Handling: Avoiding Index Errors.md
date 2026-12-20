# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```
list1 = [10, 20, 30, 40]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
<img width="1915" height="1024" alt="{5E3173B7-BCC2-4E76-8097-D908D902A958}" src="https://github.com/user-attachments/assets/95a0540b-7769-46a8-8ff0-8e66cda43c5f" />


## Result
The Python program to handle IndexError using exception handling was executed successfully and the output was verified.
