# Midterm Write-up
Chester Gould

## 1. INTRODUCTION
Skii jumps are a great sport to study for computational physics, mainly due to the lack of variables that play into it. Unlike other olympic sports such as soccer, or basketball. The main forces that apply to a good skii jump come down to gravitational and aerodynamic effects. This makes Skii jumping essential to model computationally since it provides the insight to skiiers on how to optimize their skii jumps. Using computational physics we can model  the skiiers jump before they perform it, and maximize their performance.

We can model the skiiers jump by using the Euler method, The Euler method approximates the position of the skiier by small time steps, and an acceleration function that we determine using the known forces acting on the skiier.

For our model we are using the local Olympic skii jump in Lake Placid, it is very steep and high speeds can be easily accomplished.

## 2. PART 1: SLIDING DOWN THE INCLINE

### 2.1 Model and Forces
  - ![image](https://github.com/user-attachments/assets/d3724ccf-95c5-42d7-bfb1-0d7d3e6a6b36)
  - Forces depicted in the diagram:
    - Gravitational force (Fg) = mgsin(theta)
    - Normal force (perpendicular to the surface) = mgcos(theta)
    - Frictional force (Ff) = u(k)mgcos(theta)
    - Force of Air resistance (FAR) = B2/m(vvx)
  - All 4 forces are equal to ma(x), ma(y) = 0, with the only force acting in the y direction being Fn, giving us our Fn equation
  - ax = gsin(theta)-u(k)gcos(theta)- B2/m(vvx)

### 2.2 Analysis: Sliding Down the Incline
- Using the Euler method, we first obtain a B2 parameter for our air resistance, this is dependent on Cross sectional Area, Drag coefficient value, and density of air, This B2 Function is actually our most instrumental value when we model our data since most of the rest of our computational steps do not vary and are estimates based on our B2 value. We then create an acceleration function dependent on B2 and a friction value which we input into a calculate function. Our calculate function first initializes arrays for x, vx, and time, all values which we will be outputting to our model. For each time step(we use 0.01 seconds) We estimate the position of the skiier based on its last position and the acceleration of the skiier at that exact position. For modeling skii jumps the Euler method can be proven incredibly accurate since we are taking into account the change of acceleration and velocity over time of the jump. 

### 2.3 Results: Sliding Down the Incline
-![image](https://github.com/user-attachments/assets/bd221c6e-aa74-4548-8cd1-90e647ed0ae7)
- Values
  - The time it takes the skiier to reach the bottom of the jump is 6.7 seconds.
  - The skiiers final velocity was recorded as 90 m/s
- **Validation**
  - In a real world skii jump we can estimate the velocity to be 30 m/s and time to be 2.5 seconds before the jump.
  - The discrepancy in values can be explained by the skii jump at lake placid being a statistical anomaly, with a longer and faster slope.

## 3. PART 2: THE JUMP!

### 3.1 Model: The Jump
  - ![image](https://github.com/user-attachments/assets/d60622ef-75b5-419f-a643-d222eceb721e)
  - Forces acting during the jump:
    - Gravitational force = mg
    - Drag force = 1/2(Cd*pair*A*v^2
    - Lift force = 1/2(Cl*pair*A*v^2)
- **Equations of Motion**
  - We use our same get B2 function to calculate Bl and Bd which are based on area coefficients and density.
  - Ax = (-Bl/m)*v*vy-(Bd/m)*v*vx
  - Ay = (-Bl/m)*v*vx-(Bd/m)*v*vy-g


### 3.2 Analysis: The Jump
- **Computational Procedure**
  - For the jump portion of the skii jump we use our calculated initial value and speed from part 1 as initial values and use the Euler method to calculate x,y,vx,vy,ax,ay arrays which we model the skiier while they are in air

### 3.3 Jumping without Lift and Drag
-![image](https://github.com/user-attachments/assets/f867ee1d-2a86-4c6d-96ed-92e3810011da)

-The following plots are for the skii jump without any drag or lift
As we can see when we negate lift and drag our plots become linear, this is because our horizontal acceleration is not incorporated leaving us with a graph solely dependent on only gravity.
### 3.4 The Effect of Drag on the Trajectory of the Skier
- ![image](https://github.com/user-attachments/assets/0c17b6c3-8bd4-4f13-9672-2a3aec3325be)

- **Outcome Analysis**
  - As we can see when we introduce drag the distance that the skiier does not change at all however our velocity and acceleration graphs show a major impact when compared to no drag. This means that drag plays a major factor when accounting for lift also, but drag alone only makes the skiier accelerate faster.

### 3.5 The Effect of Lift on the Trajectory of the Skier
- ![image](https://github.com/user-attachments/assets/04b60263-8cc0-4dac-9f5e-cfe7a4397bf3)

 - When introducing lift we see that the skiier lands at the ground at a much greater distance, meaning lift must be the main contributor to the success of a skii jump. The goal of a skii jump being to gain the greatest distance possible, only achievable by maximizing the efficiency of our lift.


### 3.6 Toward a More Realistic Model: Drag and Lift
- ![image](https://github.com/user-attachments/assets/a7c85558-fc96-48fa-8454-0da6a4293e1f)

  -As we can see when we introduce drag and lift the distance that the skiier goes increases by a whole 80m, and we can see by our velocity graphs that we instead obtain a quadratic representation of the skiier in air. We can conclude from this that the force of lift on the skiier plays a major role when it comes to skii jumping, and that the Area and mass of the skiier may actually be the main values concerning the best possible jump a skiier can get.
- **Interpretation**
  - Lift and drag are what turn a skiiers velocity from a linear trajectory to a quadratic one, meaning they are the key components to a skii jump. To obtain the best possible jump we must maximize the acceleration given by lift, this can be changed by the skiier by maximizing their Area, Mass, and the drag coefficient.

## 4. THE EFFECT OF ANGLE BETWEEN THE SKIS OR ANGLE RELATIVE TO HORIZONTAL
- **Parameter Description**
  - To maximize the drag and lift of our skiier we can also take into account the angle that the skiiers skiis are to the horizontal while in air, this effects the ratio of drag and lift that the skiier experiences. In our computational analysis we accounted for alphas of (14.5,21,29, and 36.5)
- **Results and Comparison**
  - ![image](https://github.com/user-attachments/assets/1582b5df-8545-4aab-940d-aa81b088676a)
  - Trends:
    - When modeling our data we see that there is indeed a perfect ratio of drag and lift that can be achieved, this value is not a maximum or minimum and must take a highly skilled skii jumper to maximize. We found through computational analysis that this alpha was 21.5 in which we obtained the longest jump.
    - When accounting for alpha and maximing our drag and lift ratio we discovered that it actually greatly increased the distance of our jump, further explaining our conclusion that drag and lift are the major factors that affect distance when trying to obtain the greatest distance.

## 5. SUMMARY
- Our goal of this project was to see how computational physics is important to the real world and can be used to model important events such as skii jumps in order to maximize the efficiency and further advance our understanding of how the real world works.
  - For our skii jumps we wanted to use the Euler method to obtain the best most accurate way to model skii jumpers and identify the factors that play into getting the greatest jump
- **Part 1**
  - From part 1 we analyzed the components of the skii jump that factor in before the skiier is in air, this showed to be important since our initial values before the skiiers takeoff greatly affect the outcome of the skii jump
- **Part 2**
  - The skiier in air uncovered a few things:
    - The effect of drag and lift on a skiier plays a major factor in the speed and distance that the skiier can obtain.
    - The skiier has many factors that can be maximized in order to ensure they get the greatest jump, such as Area and Mass.
- **Part 3**
  - By modeling the skiier at different alphas we further revealed the importance of the lift drag ratio that the skiier must obtain when trying to obtain the greatest jump. For our model it showed an alpha of 21.5 yielded the greatest ratio for our skiier and played a major factor when determining the different variables that affect a skiier.

## 6. REFERENCES
- **Project Notebook**
  - (https://colab.research.google.com/drive/1MRdl5q2g4zZfqoF7N4CWAJgltUsWWlH0?usp=sharing)

