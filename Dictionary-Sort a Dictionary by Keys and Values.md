<img width="1711" height="627" alt="image" src="https://github.com/user-attachments/assets/12019527-c136-4e8a-9705-491716c6d7ea" /># 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
d = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

print("Original Dictionary:", d)

sort_keys = dict(sorted(d.items()))
print("Sorted by Keys:", sort_keys)

sort_values = dict(sorted(d.items(), key=lambda item: item[1]))
print("Sorted by Values:", sort_values)
``

## Sample Output
<img width="1512" height="407" alt="image" src="https://github.com/user-attachments/assets/b1c6b532-3e85-427e-a5a5-16b1535418ec" />

## Result
Thus the program is executed successfully
