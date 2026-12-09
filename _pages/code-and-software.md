---
layout: archive
title: "Code and Software"
permalink: /code-and-software/
author_profile: true
---

1. **[Python Cummins Equation Solver](/code-and-software/cummins-equation-solver/)** (in progress) ([GitHub](https://github.com/riasatmorshed/1DOF_CumminsEquationSolver))

   A Python solver for the Cummins equation, the standard time-domain model of wave energy converter motion, in the spirit of WEC-Sim. Because it runs in Python, it doesn't need a MATLAB license. The page walks through an educational notebook and shows the solver checked against WEC-Sim.

2. **CFD with Python** ([GitHub](https://github.com/riasatmorshed/CFDwPython))

   These are algorithms from a numerical methods class, mostly for CFD:

   - 1D and 2D conduction and convection–diffusion with finite volumes
   - the Thomas algorithm
   - ADI and conjugate gradient for the Poisson equation
   - Euler and Crank–Nicolson time marching
   - a lid-driven cavity, solved with both artificial compressibility and SIMPLE

   Most people (me included) first write these in MATLAB. Rewriting them in Python showed me where the two languages part ways, and every script opens with a note to myself on what tripped me up. The most important lessons:

   - **`=` doesn't copy an array.** `T_old = T` just gives the same array a second name, so the "old" solution quietly changes along with the new one. Write `T_old = T.copy()`, and put it at the start of each iteration. This one came back in almost every script.
   - **Indexing starts at 0, and ranges stop one short.** With N grid points the last one is `N-1`, and `range(1, N-1)` covers the interior. A backward sweep is `range(N-2, 0, -1)`. `np.linspace` includes the end point while `np.arange` doesn't, so pair `np.linspace(0, L, N)` with `h = L/(N-1)`.
   - **Negative indices wrap around silently.** At the first node, `T[i-1]` doesn't throw an error the way MATLAB would; it quietly reads the last node. Boundary nodes need their own treatment. In finite volumes, a Neumann boundary also gets a half cell (`Δx/2`), while interior nodes use the full `Δx`.
   - **Mind the shapes.**
     - `np.zeros((1, N))` needs the double parentheses.
     - A row vector, a 1D array and a list behave differently: a list is indexed `lst[i][j]`, not `lst[i, j]`.
     - Arrays need `.flatten()` before plotting.
     - The inverse is `np.linalg.inv`, not `np.inv`.
   - **Rows run downward.** In a 2D array, row `i = 0` is the top of the domain, so north is `[i-1, j]` and south is `[i+1, j]`. Pure diffusion hides it if you get this backwards, but in convection–diffusion the coefficients flip.
   - **Re-apply boundary conditions every iteration**, and track convergence (I used the L1 norm of the change) so you can plot it.
   - **Know where the tools live.** NumPy has no ODE integrator but SciPy does. SciPy's `odeint` expects `f(y, t)` unless you pass `tfirst=True`. In Spyder, `#%%` splits a script into MATLAB-style cells.
