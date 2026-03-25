# Quantum Computing Assignments

This repository contains Jupyter notebooks for quantum computing assignments using Qiskit.

## Files

### Assignment2.ipynb
- **Description**: Implements Simon's algorithm for a 3-bit secret string s = 011.
- **Tasks**:
  - Run the notebook and verify the circuit executes correctly.
  - Explain the roles of Hadamard gates, the oracle, and the second Hadamard layer.
- **Requirements**: Qiskit, Qiskit Aer, Matplotlib.

### Assignement2Partb_c.ipynb
- **Description**: Extends Simon's algorithm to a 5-bit secret string s = 10110.
- **Part B**: Implement the Simon oracle, construct the quantum circuit, execute with 2000 shots, and record outcomes.
- **Part C**: Use measurement outcomes to construct and solve the linear system Us = 0 (mod 2) to determine the secret string s.
- **Requirements**: Qiskit, Qiskit Aer, Matplotlib, NumPy, SymPy.

## Installation
Install required packages:
```
pip install qiskit qiskit-aer matplotlib numpy sympy
```

## Usage
Open the notebooks in Jupyter or VS Code and run the cells sequentially. Ensure the Qiskit simulator is available for execution.