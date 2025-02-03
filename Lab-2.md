# Lab 2 Plotting
## Goal
Learn how to code and visualize any function or set of data provided to us
## Overview
In lab 2 we learn for to use numpy and matplotlib to plot functions and several math functions which will be useful for the rest of the course

Below will be the bread and butter code we will need to plot almost every function 
``` python
import matplotlib.pyplot as plt
import numpy as np
plt.figure()
plt.plot(x,y)
plt.xlim()
plt.ylim()
plt.xlabel('')
plt.ylabel('')
plt.title('Hertzsprung-Russell Diagram')
```

## Useful Plot Commands
Other than our bread and butter there are several other functions which may be useful in the future
```python
# linspace creates an array of values, the first input is the min, second is max, and the last tells the function how many values to randomize
np.linspace(0,2,200)
# Scatter performs similarly to plt.plot however it creates a scatter plot, c=temps changes the color code and can input an array.
plt.scatter(temp,mag,c=temp)
# plt.subplot allows us to create multiple plots in the same figure, the amount of plots are unlimited but keep in mind that you are limited by figure size. First 2 values create the table size, and the last value indexes the exact plot you want to plot anything on
plt.subplot(2,2,4)
# plt.imshow prints out an image that was previously defined
plt.imshow(myimage)
# We can use files.upload to upload a file from our computer
from google.colab import files
uploaded = files.upload()
# NP min max take the min and max value of an array
np.min()
np.max()
# Polyval calculates the polynomial for each point at x, most useful after taking the polyfit to create an array function according to our calculated fit line.
np.polyval(c,xline)
# Polyfit creates our best fit line function, it can create quadratic and linear functions
np.polyfit(hertz,volts,1)
# np.mean Calculates the mean of our data
np.mean
# np.std calculates the std of our data
np.std
# plt.hist creates a histogram and inputs a single array
plt.hist(gauss_values)
# plt.axvline() creates a vertical line at a single location
plt.axvline()
```
## How to read and load data from a txt file or other source
Lets start with our data and quickly run through how each function operates and its purpose
``` python
!wget https://websites.umich.edu/~mejn/cp/data/millikan.txt
!ls
star_data = np.loadtxt('millikan.txt')
#load in the first column of data
hertz = star_data[:,0]
#load in the second column of data
volts = star_data[:,1]
```
wget takes a txt or other file from the internet and reads it into our colab file, when loading in it will tell you the name of the file as saved in the colab notebook

ls shows all the files in our directory of colab

np.loadtxt loads in our data into our cell

hertz = star_data[:,0] loads in all of our data in the first column, this indexes as an array and we can also take in all values in the first row or also take in specific values/value

## Important Figures
In todays lab we created many plots including histograms, 3d plots and diagrams
![image](https://github.com/user-attachments/assets/5bc5f88c-ba73-423c-a9a0-b3757bed23e9)
![image](https://github.com/user-attachments/assets/d296593c-2917-4162-81c1-0037f4c4eba1)
![image](https://github.com/user-attachments/assets/b5540cbd-eec1-4087-b23f-faaf14729f82)


