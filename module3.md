# Module 3
# 🔲 Qubits & Quantum Gates

---

## 3.1 The Qubit

**Physical implementations:**

| Platform | Qubit encoding | Typical coherence time |
|----------|---------------|----------------------|
| Superconducting circuits | Energy levels of Josephson junction | ~100 µs |
| Trapped ions | Electronic states of ions | ~seconds to minutes |
| Photonic | Polarization or path of photon | Room temp, fragile |
| Spin qubits | Electron/nuclear spin | ~ms to seconds |
| Topological | Non-Abelian anyons | Theoretically very long |

**Bloch sphere representation:**

$$|\psi\rangle = \cos\frac{\theta}{2}|0\rangle + e^{i\phi}\sin\frac{\theta}{2}|1\rangle$$

- North pole = $|0\rangle$, South pole = $|1\rangle$
- Any point on surface = valid single-qubit state

---

## 3.2 Single-Qubit Gates

All single-qubit gates are **2×2 unitary matrices** ($U^\dagger U = I$):

| Gate | Symbol | Matrix | Effect |
|------|--------|--------|--------|
| **Hadamard** | $H$ | $\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ | Creates superposition |
| **Pauli-X** | $X$ | $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ | Bit flip ($|0\rangle \leftrightarrow |1\rangle$) |
| **Pauli-Z** | $Z$ | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ | Phase flip |
| **Phase (S)** | $S$ | $\begin{pmatrix}1&0\\0&i\end{pmatrix}$ | $90°$ phase rotation |
| **T gate** | $T$ | $\begin{pmatrix}1&0\\0&e^{i\pi/4}\end{pmatrix}$ | $45°$ phase rotation |

---

## 3.3 Two-Qubit Gates & Entanglement

**CNOT (Controlled-NOT)** — the workhorse of quantum circuits:

$$\text{CNOT}|c\rangle|t\rangle = |c\rangle|t \oplus c\rangle$$

Matrix form:
$$\text{CNOT} = \begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&1\\0&0&1&0\end{pmatrix}$$

**Creating a Bell state (maximally entangled):**

```
|00⟩ → H⊗I → (|0⟩+|1⟩)/√2 ⊗ |0⟩ → CNOT → (|00⟩+|11⟩)/√2
```

No classical description of the two qubits separately can reproduce correlations of a Bell state.

---

## 3.4 Quantum Circuits

**Circuit model:** sequence of gates applied to a register of qubits

```
q0: ──H──●──────M──
         │
q1: ─────X──H──M──
```

**Universal gate sets** — a small set that can approximate *any* unitary:
- $\{H, T, \text{CNOT}\}$ is universal
- Analogous to NAND universality in classical computing

**Circuit depth:** number of sequential gate layers → proxy for runtime  
**Circuit width:** number of qubits → proxy for memory

---

## 3.5 Quantum Error & Noise

Real qubits are noisy. Key error types:

| Error | Description |
|-------|-------------|
| **Bit flip** | $|0\rangle \to |1\rangle$ (X error) |
| **Phase flip** | $|+\rangle \to |-\rangle$ (Z error) |
| **Decoherence** | Entanglement with environment |
| **Gate error** | Imperfect unitary application |

**Quantum Error Correction (QEC):**
- Shor (1995), Steane (1996): encode 1 logical qubit in 7+ physical qubits
- **Surface code** (leading approach): threshold ~1% physical error rate
- Current frontier: fault-tolerant logical qubits

---

# Module 4
