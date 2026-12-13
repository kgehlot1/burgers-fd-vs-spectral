# Local Dots vs. Global Waves
### Finite differences vs. Fourier spectral methods on the 1D viscous Burgers' equation

A self-conducted investigative study, written after my bachelor's degree.

> **Note:** This is a personal learning project. The question is classical
> and the results have almost certainly been established before (e.g. Basdevant et al., 1986).
> I did it to deepen my own understanding of numerical methods.

## Question
How does Fourier pseudo-spectral differentiation compare with second-order
central finite differences on the viscous Burgers' equation, and when does each break down?

## Highlights
- The exact Cole–Hopf solution is used as the benchmark.
- Finite-difference error decays like N⁻²; spectral error decays exponentially.
  For ν = 0.1, going from N = 32 to 128: 1.1×10⁻² → 7×10⁻⁴ (FD) vs 4×10⁻⁴ → 3×10⁻¹³ (spectral).
- Integrating-factor RK4 removes the diffusive stiffness limit.
- When the shock is thinner than the grid, spectral methods show Gibbs ringing.
