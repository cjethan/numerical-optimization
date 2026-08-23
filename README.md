# Numerical Optimization

Implementations of the optimization methods from Nocedal & Wright, *Numerical Optimization*, written for a university course in 2024.

All methods are implemented from scratch in Python using only NumPy and matplotlib - no optimization libraries. The work covers unconstrained and constrained optimization, plus an individual final project on nonsmooth problems.

## Structure

```
unconstrained/
  individual-phase/              steepest descent and Newton's method
  team-phase/
    exact-derivatives/           methods using analytical gradients and Hessians
    approximated-derivatives/    the same methods using finite-difference approximations
constrained/                     simplex and active-set methods
linear-algebra/                  QR decomposition
individual-project/              forward-backward splitting
```

## What I implemented

Part of this work was done individually and part in a group. To be precise about authorship:

**My own implementations**

- **Steepest descent and Newton's method**, evaluated on 30 test tasks: one-dimensional problems with known solutions, least-squares polynomial fits, and ill-conditioned quadratic problems built on Hilbert matrices
- **Linear conjugate gradient**, tested against steepest descent on the same Hilbert-matrix problems using exact line search
- **Newton vs. quasi-Newton runtime comparison** - finding a problem where Newton's method converges but is slower than BFGS, solving the linear system at each step rather than inverting the Hessian
- **Simplex method**
- **Forward-backward splitting** (individual final project)

**Implemented by the group**

Newton's method with Hessian modification, nonlinear conjugate gradient (Fletcher-Reeves and Polak-Ribière), BFGS and SR1, derivative approximation from function values, active-set methods, and QR decomposition.

## Notes on the structure

**Why the team phase is split in two.** Each method was run twice - once with analytical derivatives, once with derivatives approximated from function values only. The two folders hold the two halves of that comparison. Linear CG appears only under `exact-derivatives`, since it runs with exact line search and has nothing to approximate.

**The final project.** Forward-backward splitting (also known as ISTA) solves nonsmooth problems by replacing the constraint ‖x‖₁ ≤ 1 with a penalty term τ‖x‖₁ in the objective - the same construction used for L1-regularised models. The parameter τ was tuned so that the solutions match those produced by the active-set method on the same data and starting points, which served as validation against a known-good reference.

## Running the code

The notebooks run in Jupyter with NumPy and matplotlib installed. Outputs are committed, so plots and results are visible without re-running anything.
