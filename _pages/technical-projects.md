---
layout: archive
title: "Technical Projects"
permalink: /technical-projects/
author_profile: true
redirect_from:
  - /portfolio/
---

## Fluid Mechanics / CFD

1. **Verification of Energy Cascading in a High Reynolds Number Boundary Layer**

   Processed wind-tunnel datasets in MATLAB and used power spectral density analysis to examine Kolmogorov's −5/3 and Townsend's −1 turbulence scaling laws.

2. **Turbulence Model Comparison on Lab-Scale Oscillating Surge Wave Energy Converter**

   Compared different RANS turbulence models (k-ω SST, k-ε, etc.) effects on the dynamics of a lab-scale OSWEC implemented in Star-CCM+'s VOF (Volume of Fluid) Wave framework.

3. **Turbulent Flow over NACA 4512 Airfoil: Navier-Stokes vs. Low-Fidelity Methods**

   Evaluated the accuracy and computational efficiency of Navier-Stokes simulations against Thwaites-Walz/Moses boundary layer methods for turbulent flow analysis over a NACA 4512 airfoil.

4. **Incompressible Navier-Stokes Solver: Lid-Driven Cavity**

   Developed a MATLAB code for solving the incompressible Navier-Stokes equations using the Finite Volume Method with central differencing, staggered grid discretization, and Adam-Bashforth time integration scheme.

## Control Engineering

1. **Reusable Rocket Landing via Observer-Based LQI Output Feedback Control**

   Linearized the nonlinear planar dynamics of a reusable launch vehicle into a state-space model and verified its minimal realization, controllability and observability. Designed pole-placement state feedback within thrust saturation limits, a full-order Luenberger observer, and an LQI controller that tracks a multi-segment take-off, translation and landing trajectory in MATLAB.

2. **MIMO System Identification and LQR–Kalman Control**

   Identified and validated a reduced-order, discrete-time state-space model using supplied input-output data from a two-input, two-output black-box system. Designed LQR–Kalman output feedback control under noise and saturation constraints.

## Miscellaneous

1. **LSTM-Based Wave Forecasting Model — Nags Head, NC and Beaver Island, MI**

   Developed and validated an LSTM/RNN-based time series forecasting model for wave energy prediction utilizing real-time buoy data from NOAA. Implemented data pre-processing pipelines and model validation techniques to assess forecasting accuracy across multiple coastal sites.

2. **CoCrFeMnNi High-Entropy Alloy Microstructure Optimization**

   Developed a MATLAB code implementing the Sequential Quadratic Programming (SQP) algorithm from scratch to optimize the microstructure of the high-entropy alloy CoCrFeMnNi.
