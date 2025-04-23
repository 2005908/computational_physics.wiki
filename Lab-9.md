# Lab 9: Wiki Summary

## 1. Goals

The goals of this lab were to:

- **Assess the spatial distribution** of earthquakes from 1984–1986 and determine whether they align with known plate boundaries.  
- **Analyze the intensity distribution** by constructing a magnitude histogram and computing the fraction of large events.  
- **Process seismic‐waveform data** from the 1985 Mexico City earthquake: plot time‐series, compute the Fourier spectrum, and identify dominant frequencies.  
- **Translate those frequencies** into periods and, using a simple scaling law, recommend building‐height ranges to avoid resonance.  

---

## 2. Overview

1. **Earthquake catalog analysis**  
   - Pulled a CSV of all M > 2.5 quakes from 1984–1986.  
   - Used a scatter‐plot of latitude vs. longitude (scaled by magnitude) to show clustering along plate boundaries.  

2. **Magnitude distribution**  
   - Created a histogram (bins 2 to 8.5 in 0.5 steps) on a log-scaled y-axis.  
   - Computed the fraction of quakes with M > 2.5 that had M = 8.  

3. **Seismic waveform processing**  
   - Read acceleration, velocity, and displacement time‐series from a seismogram recorded in Mexico City.  
   - Plotted all three on a 3-row subplot to observe ~2 s oscillations.  
   - Applied np.fft.rfft to each channel to get the amplitude vs. frequency.  

4. **Dominant frequencies & building codes**  
   - Identified a peak around f ≈ 0.5 Hz (period T ≈ 2 s).  
   - Used the scaling law f₀ = 10 / Nₛₜₒᵣᵢₑₛ ⇒ Nₛₜₒᵣᵢₑₛ ≈ 20 stories.  
   - Recommended design changes (e.g. X-braces, tuned mass dampers) for 15–25-story buildings.  

---

## 3. Important Figures

1. **Global Distribution of Earthquakes (1984–1986)**  
   ![image](https://github.com/user-attachments/assets/7e99f9cc-d8a4-4ea7-b329-ceebb2c89853)  
   *Quakes cluster along plate boundaries—shows they are not uniformly distributed.*  

2. **Histogram of Magnitudes**  
   ![image](https://github.com/user-attachments/assets/44cd1519-82dd-4ecd-aa11-b482f455f875)
   *Log‐scaled counts highlight rarity of high‐magnitude events; only ~0.000013% at M = 8.*  

3. **Seismic Time Series (cm, cm/s, cm/s²)**  
   ![image](https://github.com/user-attachments/assets/fa175ef4-51dd-45c0-8a12-d644a3efbca7)
   *Acceleration, velocity, and displacement all exhibit ~2 s oscillations around the main shock.*  

4. **Fourier Spectrum up to Nyquist**  
   ![image](https://github.com/user-attachments/assets/92c3c14a-098f-49d8-89a4-0890753f7f80)
   *Dominant peak at ~0.5 Hz across accel/vel/displ channels.*  

---
