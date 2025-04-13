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
    - Gravitational force (Fg)
    - Normal force (perpendicular to the surface)
    - Frictional force (Ff)
    - Force of Air resistance (FAR)
  - 

### 2.2 Analysis: Sliding Down the Incline
- **Computational Approach**
  - Describe the numerical method used (e.g., Euler’s method or Runge-Kutta) to solve the motion equations.
- **Block Diagram and Functions**
  - Insert the block diagram image that outlines the computational process.
  - Break down the role of each function:
    - Function for computing acceleration.
    - Function for updating position and velocity.
    - Function for checking if the skier has reached the end of the ramp.
- **Termination Criteria**
  - Explain how you determine the end of the sliding phase (e.g., reaching a certain x-coordinate, the end of the ramp).

### 2.3 Results: Sliding Down the Incline
- **Plot Descriptions**
  - Insert the simulation plots showing:
    - Position vs. time
    - Velocity vs. time
    - Acceleration vs. time
- **Key Outcomes**
  - Report the time taken to reach the bottom of the ramp.
  - Report the skier’s final velocity.
- **Validation**
  - Compare the computed final velocity with real-world values or estimates.
  - Discuss whether the modeled values seem realistic.

## 3. PART 2: THE JUMP!

### 3.1 Model: The Jump
- **Free-Body Diagram (FBD)**
  - Insert the FBD image for the jump phase.
  - List the forces acting during the jump:
    - Gravitational force
    - Drag force (explain when and how it’s applied)
    - Lift force (explain when and how it’s applied)
- **Equations of Motion**
  - Derive the equations for the jump phase:
    - For a base case (no drag/lift): \( a_x = 0 \), \( a_y = -g \)
    - Mention modifications when including drag and/or lift.
  - State any assumptions (e.g., constant coefficients, instantaneous transition from ramp to jump).

### 3.2 Analysis: The Jump
- **Computational Procedure**
  - Describe how you use the final conditions from Part 1 as the initial conditions for the jump.
  - Explain the integration method used to simulate the projectile motion.
- **Block Diagram and Function Roles**
  - Insert the corresponding block diagram image for the jump analysis.
  - Outline which functions handle:
    - Trajectory calculations
    - Force computations
    - Determining landing (end-of-flight condition)

### 3.3 Jumping without Lift and Drag
- **Simulation Setup**
  - Note that both drag and lift coefficients are set to zero.
- **Results and Plots**
  - Insert a trajectory plot showing the jump path.
  - Insert a 3x2 plot displaying:
    - Position (x and y)
    - Velocity (x and y)
    - Acceleration (x and y)
- **Outcome**
  - Record the final landing x-coordinate.
  - Compare these results with theoretical expectations for projectile motion.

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
