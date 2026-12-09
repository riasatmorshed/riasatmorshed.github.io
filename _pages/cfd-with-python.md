---
title: "CFD with Python"
permalink: /code-and-software/cfd-with-python/
author_profile: true
---

[Back to Code and Software](/code-and-software/) · [Source code on GitHub](https://github.com/riasatmorshed/CFDwPython)

These are algorithms from a numerical methods class, mostly for CFD. Most people (me included) first write these in MATLAB. Rewriting them in Python showed me where the two languages part ways, and every script opens with a note to myself on what tripped me up.

## How to follow the code

The repository is split into six numbered folders, and the files inside each one are numbered too. Each stage builds on the one before it, so go in order: folder 01, file 01, and so on.

<div class="roadmap-strip"><a class="chip" href="#stage-1">1. Basics</a> <span class="arrow">→</span> <a class="chip" href="#stage-2">2. Conduction</a> <span class="arrow">→</span> <a class="chip" href="#stage-3">3. Convection–diffusion</a> <span class="arrow">→</span> <a class="chip" href="#stage-4">4. Time marching</a> <span class="arrow">→</span> <a class="chip" href="#stage-5">5. Linear solvers</a> <span class="arrow">→</span> <a class="chip" href="#stage-6">6. Lid-driven cavity</a></div>

<ol class="roadmap">
  <li id="stage-1">
    <span class="num">1</span>
    <h3><a href="https://github.com/riasatmorshed/CFDwPython/tree/main/01_Basics">Basics</a> <code>01_Basics/</code></h3>
    <p class="why">Get comfortable with NumPy arrays and with how a 2D grid is indexed: row 0 is the top of the domain.</p>
    <ol class="files">
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/01_Basics/01_PolynomialDerivative_FiniteDifference_Lec03.py">Polynomial derivatives and difference schemes</a> <span class="lec">Lec 03</span></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/01_Basics/02_2D_Domain_BoundaryIndexing.py">Setting up a 2D domain and its boundaries</a></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/01_Basics/03_2D_Domain_VectorizedSetup_Lec10.py">The same domain, vectorized</a> <span class="lec">Lec 10</span></li>
    </ol>
  </li>
  <li id="stage-2">
    <span class="num">2</span>
    <h3><a href="https://github.com/riasatmorshed/CFDwPython/tree/main/02_Conduction">Conduction</a> <code>02_Conduction/</code></h3>
    <p class="why">Pure diffusion, the simplest PDE. Start in 1D with finite differences, switch to finite volumes, then go 2D and add a heat source.</p>
    <ol class="files">
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/02_Conduction/01_1D_SteadyConduction_FDM_Iterative_Lec04.py">1D steady conduction, finite differences</a> <span class="lec">Lec 04</span></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/02_Conduction/02_1D_SteadyConduction_FVM_NeumannBC_Lec09.py">1D finite volumes with a Neumann boundary</a> <span class="lec">Lec 09</span></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/02_Conduction/03_2D_SteadyConduction_FVM_Jacobi_Lec12.py">2D finite volumes, Jacobi iteration</a> <span class="lec">Lec 12</span></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/02_Conduction/04_2D_SteadyConduction_FVM_SourceTerm_Lec13.py">2D with a source term</a> <span class="lec">Lec 13</span></li>
    </ol>
  </li>
  <li id="stage-3">
    <span class="num">3</span>
    <h3><a href="https://github.com/riasatmorshed/CFDwPython/tree/main/03_ConvectionDiffusion">Convection–diffusion</a> <code>03_ConvectionDiffusion/</code></h3>
    <p class="why">Add flow. Compare central differencing with upwind, and see why the Péclet number decides which one behaves.</p>
    <ol class="files">
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/03_ConvectionDiffusion/01_1D_ConvectionDiffusion_FVM_CentralDifference_Lec16.py">1D central differencing against the analytical solution</a> <span class="lec">Lec 16</span></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/03_ConvectionDiffusion/02_1D_ConvectionDiffusion_FVM_Upwind_Lec18.py">1D upwind</a> <span class="lec">Lec 18</span></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/03_ConvectionDiffusion/03_2D_ConvectionDiffusion_FVM_CentralDifference_Lec21.py">2D central differencing</a> <span class="lec">Lec 21</span></li>
    </ol>
  </li>
  <li id="stage-4">
    <span class="num">4</span>
    <h3><a href="https://github.com/riasatmorshed/CFDwPython/tree/main/04_TimeMarching">Time marching</a> <code>04_TimeMarching/</code></h3>
    <p class="why">From steady to unsteady: explicit versus implicit stepping, then Crank–Nicolson on the nonlinear Burgers equation.</p>
    <ol class="files">
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/04_TimeMarching/01_DampedOscillator_ForwardBackwardEuler.py">Forward and backward Euler on a damped oscillator</a></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/04_TimeMarching/02_2D_UnsteadyDiffusion_FDM_ForwardEuler.py">2D unsteady diffusion, explicit</a></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/04_TimeMarching/03_1D_InviscidBurgers_CrankNicolson_Draft.py">Inviscid Burgers, Crank–Nicolson (first draft)</a></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/04_TimeMarching/04_1D_InviscidBurgers_CrankNicolson_ImplicitTimeMarching.py">Inviscid Burgers, Crank–Nicolson</a></li>
    </ol>
  </li>
  <li id="stage-5">
    <span class="num">5</span>
    <h3><a href="https://github.com/riasatmorshed/CFDwPython/tree/main/05_LinearSolvers">Linear solvers</a> <code>05_LinearSolvers/</code></h3>
    <p class="why">Faster ways to solve the large linear systems: Thomas for tridiagonal matrices, then ADI (built on Thomas) and conjugate gradient, both on the Poisson equation.</p>
    <ol class="files">
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/05_LinearSolvers/01_TridiagonalSolver_ThomasAlgorithm.py">Thomas algorithm</a></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/05_LinearSolvers/02_2D_Poisson_ADI.py">Poisson equation with ADI</a></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/05_LinearSolvers/03_2D_Poisson_ConjugateGradient.py">Poisson equation with conjugate gradient</a></li>
    </ol>
  </li>
  <li id="stage-6">
    <span class="num">6</span>
    <h3><a href="https://github.com/riasatmorshed/CFDwPython/tree/main/06_LidDrivenCavity">Lid-driven cavity</a> <code>06_LidDrivenCavity/</code></h3>
    <p class="why">Everything together: incompressible flow on a staggered grid, checked against the Ghia et al. (1982) benchmark.</p>
    <ol class="files">
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/06_LidDrivenCavity/01_LidDrivenCavity_ArtificialCompressibility_Staggered.py">Artificial compressibility</a></li>
      <li><a href="https://github.com/riasatmorshed/CFDwPython/blob/main/06_LidDrivenCavity/02_LidDrivenCavity_SIMPLE_Staggered.py">SIMPLE</a></li>
    </ol>
  </li>
</ol>

## Takeaways

The lessons that mattered most, from the notes at the top of each script:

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

## What's next

I'm going to refactor the code and turn the scripts into Jupyter notebooks (`.ipynb`), so it's easier to follow along step by step, with the explanation sitting right next to the code.
