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

First lets analyze the start data
```python
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]
# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better
plt.plot(temp,mag,'b*',alpha=.2)

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Temperature (K)')
plt.ylabel('Magnitude')

# add a title
plt.title('Hertzsprung-Russell Diagram')

# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(12000,15,"White Dwarfs")

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000,0,"Giants")
```
![image](https://github.com/user-attachments/assets/5bc5f88c-ba73-423c-a9a0-b3757bed23e9)

Next lets look at the histogram
```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=1000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a solid vertical line at the average
# you can pick the color, but it should be different from the histogram
# use plt.axvline()
plt.axvline(np.mean(gauss_values),color='y')
# add code to plot dotted vertical lines at
# you can pick the color, but it should be different from the histogram
# average + std
# average - std
plt.axvline(np.mean(gauss_values)+np.std(gauss_values),color='r',linestyle='--')
plt.axvline(np.mean(gauss_values)-np.std(gauss_values),color='g',linestyle='--')
# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
# When we increase the sample size we notice that the Mean and STD vary a lot less than when using smaller sample sizes, STD will always be around 1 and mean will be around +-0.1.
```
![image](https://github.com/user-attachments/assets/d296593c-2917-4162-81c1-0037f4c4eba1)

Lastly lets look at the 3d plot
```python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title('Kid going down a slide at a waterpark')
```
![image](https://github.com/user-attachments/assets/b5540cbd-eec1-4087-b23f-faaf14729f82)


