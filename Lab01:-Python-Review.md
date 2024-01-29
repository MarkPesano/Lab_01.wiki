# Goal
The goal of the lab was to review some of the basics of python. 

# Overview
Specifically the goal of this lab was to review python syntax, markdown, formatted printing, loops, conditionals, functions, basic plotting. To review python syntax we reviewed lines of code to analyze the error, and fix the cell of code. Markdown is the ability to create a cell using text, while computing with latex language. Formatted printing practiced with the function of printing formatted statements that give a better explanation for what the code returns. To review the functions of loops, we had worked with lists previously, to show how loops can be helpful to create lists of numbers according to the line of code. By using "if and else" functions of collaboration, we reviewed the functionality of conditionals. We finally reviewed the basic plotting of sin and cosine curves along with the graphs reporting the values from a simple kinematics equation from General Physics I.


## Python Syntax
In this part of the lab, we needed to fix up the lines of code written inside the cells. For example, one line of code was using Formatted Printing but the code was written without the 'f'. I went into the cells and fixed it to present : 
```
song = "Believer"
artist = "Imagine Dragons"

print (f"{song} is sung by \n\t {artist}")
```
## Markdown
In this part of the lab, we needed to practice using the cell of text. We were supposed to write out some text in bold, italics, and both,
make a bullet list, and write out some (3 or more) kinematic equations from Gen Phys I using LaTeX. 
## Formatted Printing
This portion of the lab practiced printing statements that gave a better background to the variable we are returning. We were re-introduced to the functionality of printing a variable to a certain number of significant digits. The special ability of the formatted printing is the fact that you can express what the variable you are returning, while adding limitations to that variable. In this line of code, we printed out the value of a math problem that should return a repeating decimal: 
```
print(f"my ratio = {myratio}")

output
my ratio = 3.3333333333333335
```
We can adjust the formatted printing to only return to 2 significant numbers after the decimal by using ":.2f"
```
print(f"my ratio = {myratio:.2f}")

output
my ratio = 3.33
```
## Loops
In this section, we practiced using for and while loops to complete simple tasks.We originally used a while loop to print out the even numbers from 1-10. We first assigned a value to equal 0,(mynum). We then started using the while feature and assigned our value from before to something less than or equal to 10. We then use a google collab feature in order to have the function pass through the even numbers.
```
mynum = 0
while mynum <=10:
  if mynum %2==0:
    print(mynum)
  mynum+=1
```
We then used a for loop to perform the same task of printing out the even numbers between 1-10. We came to the same outcome using a different path by assigning an value to 0 (i). We then started the for function and used a value from before in the range from 1 to 11. I then used the same google collab feature to only print the even numbers
```
i=0

for i in range(11):
  if i %2 ==0:
    print(i)
  i+=1
```
## Conditionals 
 In this section of the lab we reviewed the use of conditionals and how to properly use them. We were tasked with testing whether or not 18/2 = 36/4. To use conditionals, I like to utilize the if and else functions until I have to use an elif statement. I basically started this problem by saying if one side of the equation equals the other, print they are equal, then I follow that with and else( which works like and "anything else") and to print out that they are not equal
```
if (18/2) == (36/4):
  print("They are equal")
else:
  print("They are not equal")
```
## Functions
Reviewing Functions is a super valuable practice because functions are hard to be comfortable using but they are essential in many code. The function ability allows you to pass in 1 argument and return a variable that corresponds to the action of the function. In this lab we used the function "feet2mile" and we converted feet to miles. To write a function, you have to define your function and then pass in your arguments. 
```
def feet2miles(feet):
  return feet/5280
```
## Basic Plotting
The basic plotting portion of the lab practiced using a Gen Phys I problem of kinematics of an object in motion. The problem includes a ball being dropped off a 50 meters high cliff at 15 m/s downward. Using functions and basic plotting, solve for the height, velocity, and acceleration graphs. I assigned the values from the problem as variables that I used in my kinematic equations. I also used linespace in order to create plenty of points on the graph so we could see a clear line.This is the code for the different functions for finding the height, velocity, and acceleration graphs. 
```
import numpy as np
import matplotlib.pyplot as plt
s0 = 50
v0 = 15
a = -9.8
t = np.linspace(0,5,100)
def height(t):
  return s0 + v0 * t+.5 *a * t**2
def velocity(t):
  return v0+a*t
def acceleration(t):
  return a*np.ones(len(t))
y = height(t)
plt.figure()
plt.plot(t,y)
plt.xlabel("Time(s)")
plt.ylabel('Height')
plt.title("Position vs.Time")
x = velocity(t)
plt.figure()
plt.table('Velocity vs. Time')
plt.plot(t,x)
plt.xlabel("Time(s)")
plt.ylabel('Velocity')

z = acceleration(t)
plt.figure()
plt.table('Accelration vs. Time')
plt.plot(t,z)
plt.legend(loc = "upper left")
plt.xlabel("Time(s)")
plt.ylabel('Acceleration')
```




