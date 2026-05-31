Here is the course design:

---

# **Quantum Information & Computing — Graduate Course**
### Introductory Quantum Computing for Graduate Students

---

## **Course Overview**

| Module | Title | Slides | Prerequisites |
|--------|-------|--------|---------------|
| 1 | Foundations of Quantum Information | 10 | Linear algebra, basic QM |
| 2 | Quantum Gates & Circuit Models | 10 | Module 1 |
| 3 | Key Quantum Algorithms | 10 | Modules 1–2 |
| 4 | Quantum Error Correction & Fault Tolerance | 10 | Modules 1–2 |
| 5 | Quantum Machine Learning & HPC Integration | 10 | Modules 1–3 |

---

## **Module 1: Foundations of Quantum Information**

**Learning Objectives:**
- Derive Bloch-sphere coordinates from arbitrary α, β coefficients.
- Compute measurement probabilities for arbitrary POVMs.
- Construct and manipulate density matrices of mixed ensembles.
- Characterize entanglement in composite systems via Schmidt decomposition.

**Dependencies:** Linear algebra (eigenvalues, tensor products), elementary quantum mechanics (Dirac notation, superposition).

**Slide Outline (~10):**
1. Historical context: Feynman 1982, Deutsch 1985, Bell 1964
2. The postulates of quantum mechanics — state space & evolution
3. The qubit — Dirac notation, Bloch sphere parametrization
4. Single-qubit gates as rotations — Pauli, Hadamard, phase
5. Tensor products and composite Hilbert spaces
6. Entanglement — Bell states, Schmidt decomposition, Bell inequalities
7. Density matrices — pure vs mixed, trace, partial trace
8. Measurement theory — projective measurement, POVMs, trine measurement
9. Decoherence — amplitude damping, Kraus operators, master equation
10. Lab: state tomography with Qiskit — reconstructing Bell-state density matrices

---

## **Module 2: Quantum Gates & Circuit Models**

**Learning Objectives:**
- Design arbitrary single-qubit unitaries using Euler-angle decomposition.
- Synthesize multi-qubit circuits from universal gate sets.
- Analyze circuit complexity and gate count scaling.
- Implement quantum Fourier transform (QFT) circuits.

**Dependencies:** Module 1 (Bloch sphere, tensor products, unitary evolution).

**Slide Outline (~10):**
1. The quantum circuit model — wires, gates, measurement nodes
2. Universal gate sets — Solovay-Kitaev theorem, decomposition strategies
3. Single-qubit gate decomposition — Euler angles, ZYZ parameterization
4. Two-qubit entangling gates — CNOT, CZ, iSWAP, SWAP
5. Multi-qubit gate constructions — Toffoli, Fredkin, ancilla-free synthesis
6. Circuit equivalence and simplification — gate cancellation, commutation rules
7. Quantum Fourier Transform — circuit construction, complexity analysis
8. Approximate QFT — truncation of small-angle rotations
9. Circuit depth vs width — parallelization, routing constraints
10. Lab: Qiskit circuit compilation — transpilation, basis-gate mapping, depth optimization

---

## **Module 3: Key Quantum Algorithms**

**Learning Objectives:**
- Prove exponential speedup of Shor's algorithm for integer factorization.
- Demonstrate quadratic speedup of Grover's search and its optimality bound.
- Understand the oracle-query framework for quantum algorithm design.
- Implement and simulate algorithms using a quantum SDK.

**Dependencies:** Modules 1–2 (qubits, gates, QFT, circuit synthesis).

**Slide Outline (~10):**
1. Algorithmic paradigm — query complexity vs. classical bounds
2. Deutsch-Jozsa algorithm — problem statement, circuit, proof of exactness
3. Simon's algorithm — hidden subgroup problem, connection to Shor
4. Grover's algorithm — amplitude amplification, optimality proof (Bennett et al.)
5. Quantum phase estimation (QPE) — eigenvalue extraction, circuit derivation
6. Shor's algorithm — period finding, integer factorization, RSA implications
7. Amplitude amplification — generalized framework, application to optimization
8. Hamiltonian simulation — Trotter-Suzuki decomposition, complexity scaling
9. Limitations — no-go theorems, oracle separation, quantum query lower bounds
10. Lab: Shor's algorithm on simulated hardware — factor 15, circuit analysis, error propagation

---

## **Module 4: Quantum Error Correction & Fault Tolerance**

**Learning Objectives:**
- Construct and analyze stabilizer codes including the 3-qubit bit-flip, 9-qubit Shor, and [[7,1,3]] Steane codes.
- Compute code distances, logical operators, and transversal gate sets.
- Derive threshold bounds for concatenated and surface codes.
- Evaluate fault-tolerance requirements for practical quantum computation.

**Dependencies:** Modules 1–2 (density matrices, Kraus operators, circuit model).

**Slide Outline (~10):**
1. Noise models — depolarizing, amplitude damping, phase flip, Pauli channel
2. No-cloning theorem — why classical repetition fails
3. The 3-qubit bit-flip and phase-flip codes — intuition, encoding, recovery
4. The 9-qubit Shor code — concatenation, full error correction
5. Stabilizer formalism — Pauli group, stabilizer generators, tableau representation
6. The [[7,1,3]] Steane code — CSS construction, logical operators, transversal CNOT
7. Surface codes — planar layout, syndrome extraction, anyon braiding intuition
8. Fault tolerance — threshold theorem, fault-tolerant gates, concatenated schemes
9. Error correction in NISQ — variational error mitigation, dynamical decoupling
10. Lab: stabilizer simulation with Qiskit — encode, introduce noise, decode, compute logical fidelity

---

## **Module 5: Quantum Machine Learning & HPC Integration**

**Learning Objectives:**
- Design and train variational quantum circuits (VQCs) for classification tasks.
- Implement QAOA for combinatorial optimization and analyze classical-quantum trade-offs.
- Architect quantum-classical hybrid workflows for HPC clusters.
- Evaluate barren plateau phenomena and mitigation strategies.

**Dependencies:** Modules 1, 3 (qubits, algorithms, circuits).

**Slide Outline (~10):**
1. Quantum ML landscape — quantum advantage claims, NISQ-era opportunities
2. Variational Quantum Eigensolver (VQE) — Hamiltonian encoding, ansatz design, classical optimizer
3. Quantum Approximate Optimization Algorithm (QAOA) — problem/ mixer Hamiltonians, depth scaling
4. Variational Quantum Classifiers (VQC) — data encoding (angle, amplitude, basis), circuit layers
5. Quantum kernels — feature maps, kernel matrix estimation, classical simulability
6. Barren plateaus — exponentially vanishing gradients, localized ansätze, layerwise training
7. Quantum neural networks — parameter-shift rule, gradient computation, hardware-efficient ansätze
8. HPC integration — job scheduling (Slurm), GPU-accelerated simulators, distributed state-vector
9. Quantum-classical hybrid workflows — PyTorch-Qiskit, TensorFlow Quantum, callback gradients
10. Lab: QAOA for Max-Cut on HPC — submit jobs to cluster, scale qubit count, benchmark against classical solvers

---

## **Prerequisite Knowledge Map**

```
Linear Algebra ───→ Module 1 (Foundations)
Basic QM ─────────┘
                ↓
Module 2 (Gates & Circuits) ───→ Modules 3, 4
                ↓              ↙       ↘
Module 3 (Algorithms) ───→ Module 5 (ML & HPC)
Module 4 (Error Correction) ───┘
```

## **Assessment Structure**
- 5 lab exercises (20% each) → cumulative portfolio
- Final project: implement a novel variational algorithm on real/simulated hardware with HPC deployment (no exam)

---

Want me to expand any module into full slide-by-slide content (with equations, diagrams, and lab code), or export this as a HackMD/GitHub Markdown file ready for the slide-deck generation pipeline?