# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```
import math

class cse:
    def mech(self, r):
        area = math.pi * r ** 2
        print("Area of Circle:", area)

r = float(input("Enter radius: "))

obj = cse()
obj.mech(r)
```

## Output
<img width="1920" height="1017" alt="{A58651D2-91A1-4278-B470-6EF343030D18}" src="https://github.com/user-attachments/assets/bcf116c9-354f-4320-912a-a48dea8c625f" />

## Result
The Python program to calculate the area of a circle using classes and objects was executed successfully and the output was verified.
