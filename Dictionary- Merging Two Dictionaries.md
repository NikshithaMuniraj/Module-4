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
dict2 = {'b': 3, 'c': 4}

# Merge dict1 and dict2
merged_dict = dict1 | dict2

print(merged_dict)
```

## Output
<img width="1534" height="741" alt="{CDE057CC-FEA6-4672-AA8F-28B67694B4D5}" src="https://github.com/user-attachments/assets/da56e3d2-b3e3-4664-9480-89c78850650f" />

## Result
Thus python program is verified
