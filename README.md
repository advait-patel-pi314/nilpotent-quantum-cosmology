# Nilpotent Quantum Cosmology (The WdW Bounce Engine)

This repository provides the numerical simulation frameworks and boundary verification modules for the Wheeler-DeWitt ($\text{WdW}$) equation mapped within a nilpotent mini-superspace. It demonstrates the structural resolution of the initial cosmic Big Bang singularity without requiring manual loop quantum corrections.

## 🌌 Physical Framework

In classical cosmology, tracking the initial state of the early universe as the scale factor approaches zero ($a \to 0$) drives the gravitational potential to absolute infinity. By implementing an algebraic interpolation operator over a fifth-order nilpotent ring, the explosive $1/a^2$ potential barrier is regularized into a smooth, bounded potential plateau:

$$V_0 = 2mkj^2$$

This structure guarantees a deterministic "Big Bounce" turnaround while maintaining absolute conservation of the probability current density ($\frac{\partial J}{\partial a} = 0$).

## 🛠️ Key Features

* **WdW Boundary Solver:** Numerical algorithms tracking wave function behavior directly at the cosmic origin boundary ($a = 0$).
* **Current Invariance Verifier:** Real-time logging of the total probability current density across the inversion boundary to prove zero information loss.
* **Cosmic Bounce Visualizations:** Matplotlib configurations mapping the transition from a collapsing pre-Big Bang phase to a expanding post-Bounce universe.

## 📦 Getting Started

### Prerequisites
* Python 3.8+
* SciPy / Matplotlib

### Execution
Execute the cosmic wave function simulation:
```bash
python simulate_wdw_bounce.py
