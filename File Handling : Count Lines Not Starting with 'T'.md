# File Handling in Python: Count Lines Not Starting with 'T'

## AIM
To write a Python program that counts the number of lines in a text file story.txt that do not start with the alphabet 'T'.

## ALGORITHM
1. Open the file story.txt in read mode.
2. Initialize a counter count to zero.
3. Read each line using a for loop.
4. Check whether the line does not start with 'T'.
5. If true, increment count by 1.
6. Print the total count.
7. End the program.

## PROGRAM
```python id="f7k2mp"
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("Number of lines:", count)
```

## OUTPUT
```text id="b5w8nx"
Number of lines: 3
```

## RESULT
Thus, the Python program to count the number of lines that do not start with the alphabet 'T' in a text file was successfully executed.
