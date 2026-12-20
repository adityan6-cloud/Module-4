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
d = {'b': 4, 'a': 3, 'd': 1, 'c': 2}

print("Original Dictionary:", d)

sorted_keys = dict(sorted(d.items()))
print("Dictionary sorted by keys:", sorted_keys)

sorted_values = dict(sorted(d.items(), key=lambda item: item[1]))
print("Dictionary sorted by values:", sorted_values)
```
## Sample Output
```
Original Dictionary: {'b': 4, 'a': 3, 'd': 1, 'c': 2}
Dictionary sorted by keys: {'a': 3, 'b': 4, 'c': 2, 'd': 1}
Dictionary sorted by values: {'d': 1, 'c': 2, 'a': 3, 'b': 4}
```

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values using the sorted() function and lambda expression was successfully executed.
