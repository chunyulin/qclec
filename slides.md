# 🧮 Quantum Computation

## Course Outline {#outline}

| Module | Topic |
|--------|-------|
| **1** | Foundations of Computation — the Feynman Perspective |
| **2** | From Classical to Quantum Information & Simulation |
| **3** | Qubits & Quantum Gates |
| **4** | Major Applications: QFT, QPE, Optimization, Simulation |
| **5** | QC–HPC Integration: Recent Developments |

---

## Module 1 – Foundations of Computation {#module1}

### What Is Computation?
<img src="https://upload.wikimedia.org/wikipedia/commons/6/6a/Computer_Science_-_Computation.svg" style="float:right; width:30%; margin-left:1em;" alt="Computation diagram">
- “What kind of computer are we going to use to simulate physics?” — **Richard P. Feynman, 1981**
- Computation = **physical process**; information must be encoded in physical states.
- Classical bits (0/1) vs quantum **reversibility** (unitarity).

### Reversibility & Thermodynamics
- **Landauer’s Principle (1961)**: erasing 1 bit dissipates ≥ $k_B T \ln2$ energy.
- **Bennett’s Reversible Computing (1973)**: any computation can be made thermodynamically reversible.
- Quantum mechanics is inherently reversible → path to energy‑efficient computation.

### Limits of Classical Computation
- **Church–Turing Thesis** – defines what is computable.
- **Complexity classes** – P, NP, NP‑hard; some problems are intractable.
- **Feynman’s provocation (1982)**: simulating $n$ quantum particles classically needs $2^n$ states.

---

## Module 2 – Transition to Quantum Information & Simulation {#module2}

### Why Quantum Computation?
1. **Simulation** – efficient quantum‑system simulation (Feynman).
2. **Cryptography** – Shor’s algorithm breaks RSA; QKD offers provable security.
3. **Search & Optimization** – Grover’s quadratic speedup.

### Classical vs Quantum Simulation
<img src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Quantum_vs_classical_comparison.png" style="float:right; width:30%; margin-left:1em;" alt="Classical vs Quantum simulation">
|                     | Classical Simulation | Quantum Simulation |
|---------------------|----------------------|---------------------|
| **State space**     | $n$ bits → $n$ parameters | $n$ qubits → $2^n$ amplitudes |
| **Cost**            | Exponential in size | Polynomial for many quantum problems |
| **Target problems** | Deterministic, discrete | Many‑body physics, chemistry, QFT |
| **Hardware**        | CPU/GPU clusters    | Quantum processors |

---

## Module 3 – Qubits & Quantum Gates {#module3}

### Physical Qubit Implementations
<img src="https://upload.wikimedia.org/wikipedia/commons/5/5e/Quantum_computing_technologies.svg" style="float:right; width:30%; margin-left:1em;" alt="Qubit technologies">
| Platform               | Encoding                              | Typical coherence time |
|------------------------|---------------------------------------|------------------------|
| Superconducting circuits | Energy levels of Josephson junction   | ~100 µs |
| Trapped ions           | Electronic states of ions              | Seconds‑minutes |
| Photonic               | Polarization or path of photon         | Room‑temp, fragile |
| Spin qubits            | Electron / nuclear spin                | ms‑seconds |
| Topological            | Non‑Abelian anyons                    | Theoretically very long |

### Single‑Qubit Gates (unitary 2×2)
| Gate | Symbol | Matrix | Effect |
|------|--------|--------|--------|
| Hadamard | $H$ | $\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ | Creates superposition |
| Pauli‑X | $X$ | $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ | Bit flip |
| Pauli‑Z | $Z$ | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ | Phase flip |
| Phase (S) | $S$ | $\begin{pmatrix}1&0\\0&i\end{pmatrix}$ | $90°$ phase rotation |
| T gate | $T$ | $\begin{pmatrix}1&0\\0&e^{i\pi/4}\end{pmatrix}$ | $45°$ phase rotation |

### Two‑Qubit Gate – CNOT
$$\text{CNOT}\;|c\rangle|t\rangle = |c\rangle|t\oplus c\rangle$$
Creates Bell states when combined with a Hadamard.

---

## Module 4 – Major Applications {#module4}

### Quantum Fourier Transform (QFT)
$$\text{QFT}\,|j\rangle = \frac{1}{\sqrt{N}}\sum_{k=0}^{N-1} e^{2\pi i jk/N}\,|k\rangle$$
- Operates on $n=\log_2 N$ qubits, depth $O(n^2)$. Core of QPE and Shor.

### Quantum Phase Estimation (QPE)
Goal: estimate eigenphase $\varphi$ of unitary $U$.
1. Hadamard on ancillas.
2. Controlled $U^{2^k}$.
3. Inverse QFT.
4. Measure → $\varphi$ to $n$‑bit precision.

### Shor’s Factoring
- Reduces factoring to **period finding** → solved by QPE/QFT.
- Runs in $O((\log N)^3)$ – threatens RSA.

### Grover’s Search
- Quadratic speedup: $O(\sqrt{N})$ vs $O(N)$.
- Uses oracle + diffusion to amplify the marked state.

### Variational Quantum Algorithms
- **VQE** – hybrid loop to find ground‑state energies.
- **QAOA** – approximate combinatorial optimisation.

---

## Module 5 – QC–HPC Integration {#module5}

### Hybrid Architecture
<img src="https://upload.wikimedia.org/wikipedia/commons/4/45/Quantum_classical_hybrid_architecture.svg" style="float:right; width:30%; margin-left:1em;" alt="Hybrid architecture">
- Classical HPC handles preprocessing, optimisation, error mitigation.
- QPU provides quantum sub‑routines (QPE, VQE, QAOA).

### Error Mitigation (near‑term)
- **Zero‑Noise Extrapolation**, **Probabilistic Error Cancellation**, **Symmetry Verification**, **Clifford Data Regression**, **Dynamical Decoupling**.

### Recent Hardware – Google Willow (2024)
- 105 physical qubits, first **below‑threshold error correction** (surface code, logical error < physical).

### Programming Frameworks
- **Qiskit**, **Cirq**, **PennyLane**, **Braket**, **CUDA‑Q** (GPU+QPU integration).

---

## Takeaways
- Quantum computing is a **co‑processor** for specific tasks.
- Core algorithms: QFT, QPE, Shor, Grover, VQE, QAOA.
- Integration with HPC and error‑mitigation are active research fronts.

---

*Slide deck prepared for a quantum‑computation course; Markdown format suitable for HackMD.*