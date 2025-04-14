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
 The following plots are for the skii jump without any drag or lift
As we can see when we negate lift and drag our plots become linear, this is because our horizontal acceleration is not incorporated leaving us with a graph solely dependent on only gravity.
### 3.4 The Effect of Drag on the Trajectory of the Skier
- **Simulation Setup**
  - Introduce a non-zero drag coefficient while keeping lift at zero.
- **Results and Plots**
  - Insert the new trajectory plot and corresponding 3x2 plot.
- **Outcome Analysis**
  - Report how the landing position changes (e.g., a shorter jump compared to the no-drag case).
  - Explain the effect of drag on the jump length and overall dynamics.

### 3.5 The Effect of Lift on the Trajectory of the Skier
- **Simulation Setup**
  - Introduce a non-zero lift coefficient while keeping drag at zero.
- **Results and Plots**
  - Insert the trajectory and 3x2 dynamic plots for the lift-only case.
- **Outcome Analysis**
  - Report the landing x-coordinate.
  - Describe how the introduction of lift alters the trajectory and increases jump length.

### 3.6 Toward a More Realistic Model: Drag and Lift
- **Simulation Setup**
  - Combine both drag and lift forces in your simulation.
- **Results and Plots**
  - Insert the trajectory plot and 3x2 plot for the combined forces case.
- **Comparative Summary Table**
  - Create a table summarizing:
    - Time in air
    - Jump Length (final x position)
  - Rows for:
    - No drag, no lift
    - Drag only
    - Lift only
    - Both drag and lift
- **Interpretation**
  - Compare the results of all four cases.
  - Discuss how realistic the combined model is relative to real-world ski jump performance.

## 4. THE EFFECT OF ANGLE BETWEEN THE SKIS OR ANGLE RELATIVE TO HORIZONTAL
- **Parameter Description**
  - Explain which angle you are modeling (angle between the skis or angle relative to the horizontal).
- **Experimental Setup**
  - Describe how you varied the angle in your simulation.
- **Results and Comparison**
  - Insert the figure showing the impact of changing the angle on the jump trajectory.
  - Discuss trends:
    - How does adjusting the angle affect the time of flight?
    - How does it impact the jump length compared to your optimal (or best) jump from Part 2?
  - Highlight any key findings from these experiments.

## 5. SUMMARY
- **Restate the Project Goal**
  - Concisely restate the overall aim of modeling the ski jump.
- **Summarize Part 1**
  - Summarize the key findings from the sliding phase (time, velocity, and model accuracy).
- **Summarize Part 2**
  - Summarize the outcome of the jump phase:
    - Effects of no drag/lift vs. with drag and/or lift.
    - Implications of aerodynamic forces on jump performance.
- **Summarize Part 3**
  - Briefly state what the angle study revealed about optimizing jump distance.
- **Future Enhancements**
  - Suggest potential improvements for the model (e.g., more advanced friction models, time-varying coefficients, 3D simulation aspects).

## 6. REFERENCES
- **Project Notebook**
  - Provide a link to your midterm project notebook.
- **Additional Notebooks**
  - Link to any supporting or related notebooks you used.
- **External Resources**
  - Include any textbooks, articles, or websites that were referenced for theory and methods.
