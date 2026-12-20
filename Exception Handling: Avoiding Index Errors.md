# Exception Handling in Python: Avoiding Index Errors

## AIM
To write a Python program that handles an IndexError when trying to access an element beyond the available range of a list.

## ALGORITHM
1. Define a list named list1 with integer elements.
2. Use a try block to access an index beyond the list range.
3. Use an except block to catch the IndexError.
4. Print the message "You're out of list range".
5. End the program.

## PROGRAM
```python
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## OUTPUT
```text
You're out of list range
```

## RESULT
Thus, the Python program to handle IndexError using try-except statements was successfully executed.
