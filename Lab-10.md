# Lab 10: Wiki Summary
## 1. Goals
- Develop and test a simple random‐number generator for discrete distributions (e.g. a die roll).  
- Implement 1D and 2D random‐walker functions and visualize individual trajectories.  
- Compute and plot the ensemble-averaged mean‐square displacement ⟨x²⟩ (and ⟨r²⟩ in 2D) as a function of step number, and fit the linear (“diffusive”) scaling.  
- Simulate confined Brownian motion in a 10×10 box and animate the trajectory.  
## 2. Overview
1. **Random Numbers & Die Rolls**  
   - Wrote a `rolldie()` function returning 1–6 uniformly.  
   - Drew 10, 100, and 1000 samples to demonstrate convergence to a flat distribution.  

2. **1D Random Walker**  
   - Created `randomwalker(Nsteps, stepsize)` that moves ±1 at each step with equal probability.  
   - Plotted two independent walkers on the same axes to illustrate trajectory variability.  

3. **Ensemble Mean‐Square Displacement (1D)**  
   - Ran 500 walkers of 100 steps, computed ⟨x²⟩ vs. step number.  
   - Fitted a linear function ⟨x²⟩ = D · t + C and showed D ∝ stepsize².  

4. **2D Random Walk & Diffusion**  
   - Extended to `randomwalker2d(Nsteps, stepsize)`, letting x and y each step ±1.  
   - Verified that ⟨r²⟩ = ⟨x²+y²⟩ scales linearly with t, confirming 2D diffusion.  

5. **Brownian Motion in a Box**  
   - Simulated motion confined to a 10×10 box, reflecting at boundaries.  
   - Animated the (x,y) trajectory using `matplotlib.animation.FuncAnimation`.  

## 3. Important Figures
1. **Die‐Roll Histograms**  
 ![image](https://github.com/user-attachments/assets/bdaacc3b-c1ac-445b-a8df-bbce33db6c70)

2. **1D Random‐Walker Trajectories**  
![image](https://github.com/user-attachments/assets/7808612e-be4b-42f4-8ea6-c4dfc3fa8b60)

3. **⟨x²⟩ vs. Step Number (1D)**  
![image](https://github.com/user-attachments/assets/81106111-9c78-47b4-806d-c5fb46e7ba05)

4. **⟨r²⟩ vs. Step Number (2D)**  
![image](https://github.com/user-attachments/assets/b25e7ae8-7626-46c0-bbf7-168f83064990)

5. **Brownian Motion in a Box**  
![image](https://github.com/user-attachments/assets/944d82cd-0a0f-477e-81db-45da803585e2)

---
