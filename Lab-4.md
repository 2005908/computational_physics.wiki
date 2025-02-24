# Goal
Use the Euler method to model systems that are changing with time.

If we can describe how the system changes with time, then we can determine how it changes by stepping it forward using tiny intervals of time.

# Overview
2-Dimensional motion is quite simple and relies on Gravity and Air resistance, using the Euler method we can take a time interval and estimate the velocity and position of an object which we can plot the trajectory.
# Important Figures

## Projectile Motion with Air Resistance

This section explains how to calculate the acceleration of a projectile considering both gravity and air resistance. The following Python function computes the acceleration components in the x and y directions:

```python
def accely(v,vy,m,B2):
  g= 9.8
  f = -(B2/m)*v*vy +g
  return -f

def accelx(v,vx,m,b2):
  f = -(b2/m)*v*vx
  return -f
print(accelx(v0,v0x,m,B2))

```

## Figures
The figures below represent the projectile motion under various conditions. Each graph has been generated from the simulation code provided in the repository.

### Figure 1: Vertical Displacement (Y) vs. Time

Vertical displacement of the projectile over time.

### Figure 2: Horizontal Displacement (X) vs. Time

Horizontal displacement of the projectile over time.

### Figure 3: Horizontal Velocity (Vx) vs. Time

Horizontal velocity decrease due to air resistance over time.

### Figure 4: Vertical Velocity (Vy) vs. Time

Vertical velocity changes as the projectile reaches its apex and descends.

### Figure 5: Trajectory at Various Angles

Projectile trajectories at various launch angles.

![image](https://github.com/2005908/Computational-Physics/assets/102485133/aa472ead-f8a5-4a12-bbc0-46ee9bbe24a4)

![image](https://github.com/2005908/Computational-Physics/assets/102485133/823d54fb-1a1a-48e3-92e5-9174b164527c)


