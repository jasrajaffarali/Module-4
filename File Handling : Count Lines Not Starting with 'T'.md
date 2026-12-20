# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
with open("story.txt", "w") as f:
    f.write("The sun rises\nOnce upon a time\nToday is a good day\nA beautiful morning\n")

count = 0
with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith('T'):
            count = count + 1

print("Number of lines not starting with 'T':", count)

```
## Output
<img width="1917" height="1023" alt="{774D0D54-D9E9-42C5-A738-835AB5016D1B}" src="https://github.com/user-attachments/assets/51dd0d67-a22a-4f42-8af9-ccb5d1dc11f2" />

## Result
The Python program to count the number of lines in story.txt that do not start with 'T' was executed successfully and the output was verified.
