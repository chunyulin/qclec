# Module 2 – Transition to Quantum Information & Simulation

## ⚛️ 2.1 Why Quantum Computation?

**Three motivations:**
1. **Simulation** – Feynman's original proposal: simulate quantum systems efficiently.
2. **Cryptography** – Shor's algorithm (1994) breaks RSA; quantum key distribution is provably secure.
3. **Search & Optimization** – Grover's algorithm (1996) provides quadratic speedup.

**Timeline of key ideas:**
```
1981 → Feynman proposes quantum simulator
1985 → Deutsch defines quantum Turing machine
1994 → Shor's factoring algorithm
1996 → Grover's search algorithm
2001 → First experimental 7‑qubit quantum computer (NMR)
2019 → Google claims "quantum advantage" (53 qubits)
2023+ → Error‑corrected logical qubits demonstrated
```

---

## 2.2 Classical vs. Quantum Simulation

| | Classical Simulation | Quantum Simulation |
|---|---|---|
| **State space** | $n$ bits → $n$ parameters | $n$ qubits → $2^n$ amplitudes |
| **Cost** | Exponential in system size | Polynomial (for quantum‑friendly problems) |
| **Target problems** | Deterministic, discrete | Many‑body physics, chemistry, QFT |
| **Hardware** | CPU/GPU clusters | Quantum processors |

**Example:** Simulating 50 electrons in a molecule
- Classical: $\sim 2^{50} \approx 10^{15}$ complex numbers → petabytes of memory.
- Quantum: 50 qubits (in principle) represent the state directly.

---

## 2.3 Quantum Information Basics

**Classical information unit:** bit $\in\{0,1\}$

**Quantum information unit:** qubit
$$\|\psi\rangle = \alpha|0\rangle + \beta|1\rangle,\quad|\alpha|^2+|\beta|^2=1$$

**Key quantum phenomena harnessed for computation:**
| Phenomenon | Description | Use in QC |
|---|---|---|
| **Superposition** | Qubit in multiple states at once | Parallel exploration |
| **Entanglement** | Correlations stronger than classical | Multi‑qubit algorithms |
| **Interference** | Amplitudes add/cancel | Amplify correct answers |
| **Measurement** | Collapses to definite state | Read out results |

---