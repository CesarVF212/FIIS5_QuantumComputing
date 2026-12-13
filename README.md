# Quantum Computing: Qiskit practice notebooks

A collection of notebooks for the Quantum Computing course. They go from the basic algebra of a single qubit to the Deutsch–Jozsa, Grover and Shor algorithms. All of them use Python, NumPy, Matplotlib and Qiskit (with Qiskit Aer as the simulator), and each one includes executed code, completed tables, reasoned answers and tests.

![Image](assets/cover.jpg)

## Installation

- Download the source code and create a new Python virtual environment: `python -m venv quantum_venv`.
- Activate it (`source quantum_venv/bin/activate` on Linux/macOS, `quantum_venv\Scripts\activate` on Windows).
- Install the required libraries using: `pip install -r "requirements.txt"`.
- Open the notebooks with `jupyter notebook`.

## Contents

### Topic 1. Mathematical foundations

| Notebook | Practice | Summary |
|---|---|---|
| `01_practica_02.ipynb` | 2. Algebraic and geometric representation of a qubit | Complex numbers (Cartesian and polar form), Dirac notation, inner product, orthogonality, orthonormal bases (X and Y), change of basis, and global versus relative phase. |

### Topic 2. Single-qubit gates

| Notebook | Practice | Summary |
|---|---|---|
| `2_practica2.ipynb` | 5. Single-qubit quantum gates with Qiskit | The I, X, Y, Z, H, S and T gates and rotations, built with NumPy and with Qiskit. Relative phase and interference, gate order, inverse gates, and measurement counts. |

### Topic 3. Hadamard, interference and quantum parallelism

| Notebook | Practice | Summary |
|---|---|---|
| `3_practica1.ipynb` | 6. The Hadamard gate | The property H² = I, Hadamard as a change between the Z and X bases, measurement and number of shots, uniform superpositions of several qubits, and superposition versus classical mixture. |
| `3_practica2.ipynb` | 7. Interference and quantum parallelism | The HH and HZH circuits (HZH = X, HXH = Z), constructive and destructive interference, turning phase into probability, designing circuits that always give 0, always 1 or 50/50, and why a superposition of branches cannot be fully read in one run. |

### Topic 6. Quantum algorithms

| Notebook | Practice | Summary |
|---|---|---|
| `06_practica1.ipynb` | 10. Oracles and the Deutsch–Jozsa algorithm | Reversible oracles, Deutsch's algorithm, phase kickback, generalisation to n qubits, classical versus quantum query counts, and an unknown oracle used as a black box. |
| `06_practica2_Grover.ipynb` | 11. Grover's algorithm | Searching for two target states among eight, with the oracle, the diffuser, the optimal number of iterations and a simulation with Aer. |
| `06_practica3.ipynb` | 12. Quantum Fourier transform and Shor's algorithm | The Fourier matrix, a manual QFT and `QFTGate`, the inverse QFT, periodicity, the period of a^x mod N, and factoring 15 with a 12-qubit circuit. |

## Notes

- The notebooks were run with Qiskit 2.6.3 and Qiskit Aer 0.18.4.
- Results that depend on shots change with the simulator seed set in each notebook.