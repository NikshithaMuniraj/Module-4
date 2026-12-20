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
my_list = [10, 20, 30]

try:
    # Attempt to access an index that does not exist (valid indices are 0, 1, 2)
    print(my_list[5])
except IndexError:
    print("Error: The index you tried to access is out of range.")
```

## Output
<img width="1533" height="746" alt="{0A419D66-FBB3-48F5-B45B-7B64C090C425}" src="https://github.com/user-attachments/assets/94d9ab3b-0f9b-4e5d-bc9e-0f7dbb10979c" />

## Result
Thus python program is verified.
