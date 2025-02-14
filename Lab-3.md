# Lab 03: The Euler Method for Integrating Ordinary Differential Equations
## Overview
In this lab, we explore how to integrate ordinary differential equations (ODEs) using the **Euler Method**. We apply this method to a model of radioactive decay and compare our numerical results to the exact analytical solution. We then investigate how the size of the time step (\(\Delta t\)) affects the accuracy of our numerical approximation.

---

## Background

### Ordinary Differential Equations (ODEs)
An **ordinary differential equation** describes how a function \( y(t) \) changes with respect to a single variable (often time). A general first-order ODE can be written as:

$$
\frac{dy}{dt} = f(t, y(t)),
$$

where \( y(t) \) is the unknown function, and \( f \) is a known function of \( t \) and \( y(t) \).

### Taylor Expansion
A **Taylor expansion** of \( y(t) \) about a point \( t_0 \) approximates \( y(t) \) by a polynomial whose coefficients depend on the derivatives of \( y \) at \( t_0 \). The first few terms are:

$$
y(t) \approx y(t_0) + (t - t_0) \, y'(t_0) + \frac{(t - t_0)^2}{2!} \, y''(t_0) + \cdots.
$$

This idea underpins many numerical integration techniques, including the Euler Method.

### Euler Method
The **Euler Method** is a straightforward numerical approach for solving

$$
\frac{dy}{dt} = f(t, y).
$$

If we discretize time into steps of size \(\Delta t\), we can approximate the value of \( y \) at \( t + \Delta t \) by:

$$
y_{\text{next}} = y_{\text{current}} + \Delta t \, f(t_{\text{current}}, y_{\text{current}}).
$$

1. **Initialize** \( y(t_0) = y_0 \).  
2. **Iterate**: For each step, use the slope at the current point to estimate the next point.  

The method is easy to implement but can become inaccurate if \(\Delta t\) is too large.

---

## Radioactive Decay Example

### The Decay Equation
Radioactive decay can be modeled by the ODE:

$$
\frac{dN}{dt} = -\lambda N,
$$

where:
- \( N(t) \) is the number of radioactive nuclei at time \( t \).
- \(\lambda\) is the decay constant (a positive constant).

### Analytical Solution
This equation has a well-known exact solution:

$$
N(t) = N_0 \, e^{-\lambda t},
$$

where \( N_0 \) is the initial number of nuclei at \( t = 0 \). We will compare our **Euler Method** results to this analytical solution.

---

## Implementation in Python

Below, we show step-by-step Python functions to implement the Euler Method for the radioactive decay problem. Make sure you have **NumPy** and **matplotlib** installed.

### Initialize Function
We begin by creating an `initialize()` function to set up our time array and the array for the number of nuclei:

```python
import numpy as np
import matplotlib.pyplot as plt

def initialize():
    # define time array
    tmax = 5
    dt = 0.1
    time = np.arange(0, tmax + dt, dt)
    
    # define an array for the number of nuclei
    N_0 = 100
    N_nuclei = np.zeros(len(time))
    
    # set the initial value
    N_nuclei[0] = N_0
    
    return time, N_nuclei
```
### Euler Calculation Function
Next, we write eulerCalc() to perform the Euler update at each time step:
```python
def eulerCalc(time, N_nuclei, lam):
    dt = time[1] - time[0]
    for i in range(len(time) - 1):
        # applying the Euler update
        N_nuclei[i+1] = N_nuclei[i] - lam * N_nuclei[i] * dt
    return N_nuclei

```
### Running Your Code
We can now bring everything together and visualize our results:
![image](https://github.com/user-attachments/assets/795d3aa7-a4b8-4f21-a85d-dd1ea42a0c57)
![image](https://github.com/user-attachments/assets/63bcd587-56d8-4bad-b41e-22e7659c88a6)
### Investigating Time Steps
To see how different time step sizes affect accuracy, we can vary Δt:
```python
plt.figure()

x=np.array(tp5)
f = n0 * np.exp(-x/tau)
plt.plot(x,np5,'r')

x1=np.array(tp2)
f = n0 * np.exp(-x/tau)
plt.plot(x1,np2,'b')
plt.plot(tp2,np2,'bv',label = 'dt=0.2s')
plt.plot(tp5,np5,'ro',label = 'dt=0.5s')

x2=np.array(tp05)
f = n0 * np.exp(-x/tau)
plt.plot(x2,np05,'k')
plt.plot(tp05,np05,'ks',label = 'dt=0.05s')

plt.legend()
plt.xlim()
plt.ylim()
plt.xlabel('time')
plt.ylabel('Number of Nuclei')
plt.title('Nuclei vs Time')
```

![image](https://github.com/user-attachments/assets/e5169e38-b7bb-47d4-b034-7b101bd9b4e5)

Observe how smaller Δt yields a result closer to the analytical solution, while larger Δt deviates more significantly.

