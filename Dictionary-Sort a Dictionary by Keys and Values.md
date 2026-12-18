# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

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
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'d': 40, 'e': 50, 'f': 60}
def merge(dict1, dict2):
    merged_dict = {**dict1, **dict2}
    return merged_dict
result = merge(dict1, dict2)
print("Merged Dictionary:", result)
```

## Sample Output
<img width="1253" height="52" alt="image" src="https://github.com/user-attachments/assets/96fa7281-8823-452c-8069-967cf2a643c5" />


## Result
Thus, the Python program merges two dictionaries and combines their key-value pairs.

