# Goal
Refresh basic Python syntax – including variables, printing, and imports.

Practice fundamental programming concepts – such as loops, conditionals, functions, and list manipulation.

Review Markdown notation – for creating bullet points, bold/italics, and embedding LaTeX.

Learn basic plotting – using libraries like NumPy and Matplotlib.

Understand formatted printing – limiting decimal places and using Python’s f-strings.

Build familiarity with Jupyter/Colab notebooks – running cells, fixing broken code, and restarting runtimes.
# Overview


## Fixer-Upper
Use this for every colab notebook
```python
import matplotlib.pyplot as plt
import numpy as np
import math
```
## Markdown
In Python we can use Bold Italics and Latex for markdown text

## Formatted Printing
```python
myratio = 10/3
print(f"{myratio:.2f}")
```
The following shows an example of how to use f strings to properly format and print statements and will be useful in the future.

## Lists
The following shows us how to index lists in python
```python
fib = [1,2,3,5,8,13,21,34,55,84]
# Print the second entry in the list fib.
fib[1]
# Print the last entry in the list fib.
fib[-1]
# How many entries are there in the fib list?
len(fib)

```

## Loops
The following will show 2 examples of loops in python
```python
i=0
while i<=10:
  print(i)
  i+=2

i=0
for i in range(0,11,2):
  print(I)


```

##Conditionals
Conditionals in python are <=,>=,==, and if else statements
An example of an if statement is
```python
x = 10
if x > 5:
    print(f"x = {x} is greater than 5")
else:
    print(f"x = {x} is NOT greater than 5")


```
## Functions
See below for how to write a function in python

## Learning to plot Position, Velocity, and Acceleration functions in python

Our function is written as follows:

```python
t = np.arange(0,5.1,0.1) # create an array of time values
def x(t):
  return 50+15*t+(-9.8*t**2)/2

def v(t):
  return 15-9.8*t

a = np.linspace(-9.8,-9.8,51)

'''
Plotting Each
'''
x_values = x(t)
plt.figure()
plt.plot(t,x_values)

v_values = v(t)
plt.figure()
plt.plot(t,v_values)


plt.figure()
plt.plot(t,a)
```
![image](https://github.com/2005908/Computational-Physics/assets/102485133/4fe3e23f-037a-468b-9407-a7584148781a)
![image](https://github.com/2005908/Computational-Physics/assets/102485133/3a731a36-4768-4999-ab56-e5b3a08eb222)

![image](https://github.com/2005908/Computational-Physics/assets/102485133/f157a4a8-b228-4e18-8a91-991adfff3dac)

The following are our plots for Sin and Cos in python which will be very useful for us in the future.
Here is the code
```python
theta= np.linspace(0,2*pi,100)

plt.figure()

plt.subplot(3,1,1)
plt.plot(theta, np.sin(theta),"bo", markersize= 4, alpha= .5)
plt.subplot(3,1,2)
plt.plot(theta, np.cos(theta), "k*");
plt.subplot(3,1,3)
plt.plot(theta, np.cos(theta), "k*");
plt.plot(theta,np.sin(theta), "bo")
```
![image](https://github.com/2005908/Computational-Physics/assets/102485133/284c74fb-8e96-4dd6-b70a-885ae0303853)

![image](https://github.com/2005908/Computational-Physics/assets/102485133/d3982fb1-c40a-41b6-a36d-b973d9584f8f)

