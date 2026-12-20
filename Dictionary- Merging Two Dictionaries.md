## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

def merge(d1, d2):
    return {**d1, **d2}

merged = merge(dict1, dict2)
print(merged)

```

## Output
<img width="1918" height="1019" alt="{1D395EF5-012B-4C81-B90E-4DA14B457BA7}" src="https://github.com/user-attachments/assets/09541a99-6d3a-46a1-bf4f-85a9a52c4b37" />

## Result
The Python program to merge two dictionaries using the ** unpacking operator was executed successfully and the output was verified.
