# Lab 5: Modeling Simple Harmonic Motion with the Euler Method

## Goal
The objective of this lab is to use the Euler method for numerically solving the equations of motion for a system exhibiting simple harmonic motion (SHM).
## Overview
Chapter 3 key areas:

- Writing a function to calculate acceleration using Hooke's law and ensuring the direction of the force is accounted for properly.
- Writing a function to initialize position and velocity arrays and setting their initial conditions.
- Implementing the Euler method to calculate position and velocity as a function of time.
- Using plots to visualize the position and energy as functions of time and comparing different numerical methods.

## Important Figures
Throughout the lab, several figures are generated to illustrate the concepts being explored. Here are some of the important figures along with their descriptions:

### Figure 1: Position vs Time
A plot demonstrating the oscillatory nature of SHM, showing how the position of the mass changes over time.
![image](https://github.com/2005908/Computational-Physics/assets/102485133/4bd81d80-f07b-4b32-adec-ebaa01789c91)

### Figure 2: Total Energy vs Time
A graph depicting the conservation of energy within the system, plotting total energy over time.
![image](https://github.com/2005908/Computational-Physics/assets/102485133/1eaff13f-7bb2-4cb3-8598-b977ac440036)

### Figure 3: Euler vs Euler-Cromer Method
Plot of the Euler-Cromer method
![image](https://github.com/2005908/Computational-Physics/assets/102485133/650d2082-35e3-4f82-b3f4-87a833e40467)

## Sample Code Snippets
Below are some of the code snippets used to generate the figures mentioned above:

```python
# Function to calculate acceleration
def acceleration(k, m, dx):
    F = -k * dx
    a = F / m
    return a

# Function to initialize arrays
def Initialize(x0, v0, tmax, dt):
    nsteps = int(tmax/dt)
    position = np.zeros(nsteps)
    velocity = np.zeros(nsteps)
    time = np.zeros(nsteps)
    velocity[0] = v0
    position[0] = x0
    return time, position, velocity

# Function to perform Euler method calculation
def calculate(time, position, velocity, k, m, dt):
    for i in range(1, len(position)):
        time[i] = time[i-1] + dt
        position[i] = position[i-1] + velocity[i-1] * dt
        velocity[i] = velocity[i-1] + acceleration(k, m, position[i-1] - position[0]) * dt
    return time, position, velocity