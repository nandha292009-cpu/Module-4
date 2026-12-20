## Dictionary Operations in Python: Merging Two Dictionaries
## AIM
To write a Python program that merges two dictionaries and combines their key-value pairs.

## ALGORITHM
1. Define two dictionaries dict1 and dict2.
2. Define a function named merge().
3. Use the ** operator to merge both dictionaries.
4. If a key exists in both, dict2 value will overwrite dict1 value.
5. Call the merge() function.
6. Print the merged dictionary.

## PROGRAM
```python id="f8d2kw"
def merge(dict1, dict2):
    return {**dict1, **dict2}

dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

result = merge(dict1, dict2)

print("Merged dictionary:", result)
```

## OUTPUT
```text id="k7m2vx"
Merged dictionary: {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

## RESULT
Thus, the Python program to merge two dictionaries using the ** unpacking operator was successfully executed.
