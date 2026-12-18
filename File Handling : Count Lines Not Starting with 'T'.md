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
count = 0
n = int(input())

for i in range(n):
    line = input()
    if not line.startswith('T'):
        count += 1

print(count)
```

## Output
<img width="1536" height="727" alt="image" src="https://github.com/user-attachments/assets/022fb3ee-43a0-4bba-b08a-5900be909b63" />

## Result
thus the program is executed successfully
