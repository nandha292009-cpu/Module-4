# Classes and Objects in Python: Calculate the Area of a Circle
## AIM
To write a Python program that calculates the area of a circle based on the radius provided by the user using a class named cse and a method mech.

## ALGORITHM
1. Get the radius of the circle from the user.
2. Define a class named cse.
3. Define a method named mech inside the class.
4. Calculate the area using the circle area formula.
5. Create an object of the class.
6. Call the mech method and print the area.
7. End the program.

## PROGRAM
```python id="x7m2qv"
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print("Area of circle:", area)

r = float(input("Enter radius: "))

obj = cse()
obj.mech(r)
```

## OUTPUT
```text id="p3v6ks"
Enter radius: 5
Area of circle: 78.5
```

## RESULT
Thus, the Python program to calculate the area of a circle using a class and method was successfully executed.
