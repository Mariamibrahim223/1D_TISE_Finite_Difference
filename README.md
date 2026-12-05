# Numerical Solutions of the 1D Time-Independent Schrödinger Equation

## Project Overview

This project explores numerical solutions of the one-dimensional time-independent Schrödinger equation for different quantum-mechanical potential configurations.

The main objective is to investigate how the shape of a potential influences the energy spectrum and spatial behavior of quantum wavefunctions, using numerical linear algebra and finite-difference methods.

The project uses a discretized Hamiltonian operator to transform the continuous Schrödinger equation into a matrix eigenvalue problem. The resulting eigenvalues represent the allowed energy levels, while the corresponding eigenvectors approximate the stationary-state wavefunctions.

Five potential configurations are investigated independently:

1. Potential Step
2. Potential Barrier
3. Infinite Square Well
4. Linear Harmonic Oscillator
5. Periodic Potential

Each case includes its physical formulation, mathematical derivation, numerical implementation, visualization, and discussion of the results.

## Physical and Mathematical Framework

The starting point is the time-independent Schrödinger equation:

\[
-\frac{\hbar^2}{2m}\frac{d^2\psi(x)}{dx^2}
+V(x)\psi(x)=E\psi(x).
\]

The second spatial derivative is approximated using the central finite-difference scheme:

\[
\frac{d^2\psi_i}{dx^2}
\approx
\frac{\psi_{i+1}-2\psi_i+\psi_{i-1}}{\Delta x^2}.
\]

This approximation transforms the differential equation into a discrete matrix eigenvalue problem:

\[
H\boldsymbol{\psi}=E\boldsymbol{\psi}.
\]

The Hamiltonian is represented by a tridiagonal matrix, whose diagonal elements describe the local kinetic and potential contributions, while the off-diagonal elements describe the coupling between neighboring grid points.

The eigenvalue problem is solved numerically using Python and SciPy.

## Case Studies

### 01. Potential Step

A particle encounters a sudden change in potential energy:

\[
V(x)=
\begin{cases}
0, & x<0,\\
V_0, & x\geq 0.
\end{cases}
\]

The problem introduces the behavior of quantum wavefunctions across an abrupt potential discontinuity.

**Main objectives:**
- Examine the spatial behavior of stationary states.
- Investigate the influence of the potential height.
- Study the effect of the potential discontinuity on the energy spectrum.

### 02. Potential Barrier

A finite potential barrier is introduced:

\[
V(x)=
\begin{cases}
0, & x<0,\\
V_0, & 0\leq x\leq a,\\
0, & x>a.
\end{cases}
\]

This configuration provides a framework for investigating quantum confinement and the behavior of wavefunctions in the presence of a finite barrier.

**Main objectives:**
- Investigate wavefunction behavior inside and outside the barrier.
- Examine the influence of barrier height and width.
- Explore the relationship between potential configuration and allowed energy states.

### 03. Infinite Square Well

The infinite square well confines a particle within a finite region:

\[
V(x)=
\begin{cases}
0, & 0\leq x\leq L,\\
\infty, & \text{otherwise}.
\end{cases}
\]

This case provides an important benchmark because its analytical energy eigenvalues and eigenfunctions are known exactly.

**Main objectives:**
- Calculate the discrete energy spectrum.
- Obtain the corresponding stationary-state wavefunctions.
- Compare numerical eigenvalues with analytical predictions.
- Investigate the spatial structure of different quantum states.

### 04. Linear Harmonic Oscillator

The harmonic oscillator is described by the quadratic potential:

\[
V(x)=\frac{1}{2}m\omega^2x^2.
\]

It is one of the fundamental models in quantum mechanics and provides a useful test of numerical eigenvalue methods.

**Main objectives:**
- Calculate the oscillator energy spectrum.
- Investigate the spatial distribution of the eigenfunctions.
- Compare numerical energy levels with analytical predictions.
- Examine the behavior of higher excited states.

### 05. Periodic Potential

A periodic potential satisfies:

\[
V(x+a)=V(x),
\]

where \(a\) is the lattice period.

The project introduces a spatially periodic potential and explores its influence on the calculated eigenstates and energy spectrum.

Bloch's theorem provides the theoretical foundation for extending this case to the calculation of electronic energy bands in periodic systems.

**Main objectives:**
- Investigate the effect of periodic modulation on quantum states.
- Examine the calculated eigenfunctions in a periodic potential.
- Establish a foundation for studying Bloch states and energy-band structures.

## Computational Tools

The project is implemented in Python using:

- **NumPy:** Numerical arrays and mathematical operations.
- **SciPy:** Numerical eigenvalue and eigenvector calculations.
- **Matplotlib:** Scientific plotting and visualization.
- **Jupyter Notebook:** Interactive mathematical derivations, implementation, and analysis.

## Repository Organization

Each potential configuration is presented in a separate notebook to make the calculations independently accessible and reproducible.

The notebooks follow a consistent structure:

1. Physical problem and assumptions.
2. Analytical formulation.
3. Finite-difference discretization.
4. Hamiltonian construction.
5. Numerical eigenvalue solution.
6. Wavefunction normalization.
7. Visualization and physical interpretation.
8. Validation and numerical discussion.

## How to Run

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/schrodinger-equation-numerical-solutions.git
```

Navigate to the project directory:

```bash
cd schrodinger-equation-numerical-solutions
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open any notebook inside the `notebooks/` directory and execute its cells sequentially.

## Future Improvements

Possible extensions include:

- Grid-convergence and numerical-error analysis.
- Comparison with exact analytical solutions.
- Investigation of transmission and reflection coefficients.
- Time-dependent Schrödinger equation simulations.
- Bloch boundary conditions and energy-band calculations.
- Extension to two-dimensional quantum systems.

## Project Scope

This repository is intended as a computational physics study connecting the analytical formulation of quantum-mechanical systems with their numerical implementation.

The emphasis is on understanding the mathematical and physical foundations of each calculation rather than treating numerical computation as a black-box procedure.
