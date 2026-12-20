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
def count_lines():
    count = 0
    with open("story.txt", "r") as file:
        for line in file:
            if not line.startswith("T"):
                count += 1
    print("Number of lines not starting with 'T':", count)

count_lines()
```

## Output

<img width="1530" height="740" alt="{1D46C7FB-43CE-4902-ACFF-541BFF1DFF00}" src="https://github.com/user-attachments/assets/b129026b-8cbe-47cc-97f9-01790baf4ed5" />

## Result
Thus python program is verified.
