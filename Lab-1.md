# Goal
Review Important python concepts

## Functions
```python
i = 0
while i <= 10:
  if i % 2 == 0:
    print(i)
    i+=1
  else:
    i+=1
```


# Overview
Learning to plot Position, Velocity, and Acceleration functions in python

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

