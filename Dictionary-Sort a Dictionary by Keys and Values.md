# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## AIM
To write a Python program that sorts a dictionary's keys and values in alphabetical order.

## ALGORITHM
1. Start the program.
2. Define a dictionary with key-value pairs.
3. Sort the dictionary by keys using sorted().
4. Convert the result into a dictionary using dict().
5. Sort the dictionary by values using sorted() and lambda.
6. Display the original and sorted dictionaries.
7. End the program.

## PROGRAM
```python id="d3k8pw"
dictionary = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

sort_key = dict(sorted(dictionary.items()))

sort_value = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original Dictionary:", dictionary)
print("Sorted by Keys:", sort_key)
print("Sorted by Values:", sort_value)
```

## SAMPLE OUTPUT
```text id="p9w2kx"
Original Dictionary: {'b': 'banana', 'a': 'apple', 'c': 'cherry'}
Sorted by Keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
Sorted by Values: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
```

## RESULT
Thus, the Python program to sort a dictionary by keys and values in alphabetical order was successfully executed.

