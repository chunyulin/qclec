This Markdown specification is designed for use with slide generation tools (like Marp, Pandoc, or Reveal.js). It follows a professional, academic aesthetic suitable for a graduate-level physics lecture.

```markdown
---
marp: true
theme: uncover
class: invert
paginate: true
backgroundColor: #0d1117
style: |
  section {
    font-family: 'Helvetica Neue', Arial, sans-serif;
    text-align: left;
    justify-content: flex-start;
  }
  h1 { color: #58a6ff; }
  h2 { color: #79c0ff; border-bottom: 1px solid #30363d; padding-bottom: 10px; }
  h3 { color: #ff7b72; }
  code { background-color: #161b22; color: #d2a8ff; }
  blockquote { 
    background: #161b22; 
    border-left: 5px solid #58a6ff; 
    padding: 10px; 
    font-style: italic;
  }
  table { width: 100%; font-size: 0.7em; }
  footer { font-size: 0.5em; color: #8b949e; }
---

# Module 3: Key Algorithms
## "Where the Magic Happens"
**Quantum Computing for Scientists**
*Graduate-level Lecture Series*

---

## 1. The Quantum Algorithm Blueprint
### The Universal Paradigm

- **Oracle Model:** Black-box unitary $U_f|x\rangle|y\rangle = |x\rangle|y \oplus f(x)\rangle$
- **Phase Kick-back:** Query registers acquire phase $(-1)^{f(x)}$ for interference.
- **Interference:** Constructive (answer) vs. Destructive (noise/wrong answers).
- **Amplitude Amplification:** Rotating state vectors toward the "good" subspace.
- **Classical Post-processing:** Using Euclidean algorithms or Continued Fractions to extract results.

> **Intuition:** Prepare a global superposition, query once, and engineer interference so that only the correct answer survives measurement.

---

## 2. Deutsch-Jozsa (DJ)
### The Complexity Prototype

**The Problem:**
Decide if $f: \{0,1\}^n \to \{0,1\}$ is **Constant** or **Balanced** using exactly **one** query.

**The Circuit ($n+1$ qubits):**
```text
|0⟩^⊗n ──H───┬───U_f───┬───H─── [Measure]
            │         │
|1⟩    ──H──┴─────────┴───────── (Phase Kick-back)
```

**Mathematical Result:**
Measuring $|0\dots0\rangle$ $\iff$ $f$ is constant.
Otherwise, $f$ is balanced.

**Complexity Gap:**
- **Classical:** $\Theta(2^{n-1}+1)$ queries (Worst case)
- **Quantum:** $1$ query, $O(n)$ gates

---

## 3. Bernstein-Vazirani (BV)
### Hiding a Secret

**The Problem:**
Find an unknown $n$-bit string $s$ hidden in an oracle:
$$U_f|x\rangle|y\rangle = |x\rangle|y \oplus (s \cdot x)\rangle$$

**The Quantum Advantage:**
While a classical computer requires $n$ queries (one for each bit), the BV algorithm extracts the entire string $s$ in **one single query**.

**Mechanism:**
The circuit is identical to DJ, but the phase kick-back maps the state directly to $|s\rangle$ upon measurement.

---

## 4. Quantum Fourier Transform (QFT)
### The Engine of Periodicity

**Definition:**
For $N = 2^n$:
$$\text{QFT}_N|x\rangle = \frac{1}{\sqrt{N}}\sum_{y=0}^{N-1} e^{2\pi i xy/N}|y\rangle$$

**Key Metrics:**
- **Gate Count:** $O(n^2)$
- **Depth:** $O(n)$
- **Circuitry:** Hadamard gates + Controlled-phase rotations $R_k$ + Bit-reversal (SWAP) network.

**Core Roles:**
1. **Period-finding** (The heart of Shor's)
2. **Phase Estimation** (The heart of HHL)

---

## 5. Shor’s Algorithm
### Breaking RSA via Period Finding

**The Strategy:**
Reduce factoring to **Order Finding**.
1. Find $r$ such that $a^r \equiv 1 \pmod N$.
2. Use $\gcd(a^{r/2} \pm 1, N)$ to extract factors.

**The Quantum Subroutine:**
Apply $U_a|x\rangle = |ax \pmod N\rangle$ to a superposition, then use **QFT** to extract the period $r$ from the phase.

**Complexity:**
- **Quantum:** $O((\log N)^3)$ (Polylogarithmic)
- **Classical:** Exponential (General Number Field Sieve)

---

## 6. Grover’s Search
### Amplitude Amplification

**The Problem:**
Search an unsorted database of $N=2^n$ items for a marked element $x^*$.

**The Iteration ($G$):**
$$G = (2|\psi\rangle\langle\psi| - I)U_f$$
*Geometric Interpretation:* Each step rotates the state vector toward the solution $|x^*\rangle$.

**Performance:**
- **Quantum Complexity:** $\Theta(\sqrt{N})$
- **Classical Complexity:** $\Theta(N)$
- **Optimality:** Proven optimal for unstructured search.

---

## 7. Quantum Phase Estimation (QPE)
### Estimating Unitary Eigenvalues

**Goal:**
Given $U|u\rangle = e^{2\pi i \phi}|u\rangle$, find $\phi$ to $t$ bits of precision.

**The Workflow:**
1. **Superposition:** Hadamard on counting register.
2. **Phase Encoding:** Controlled-$U^{2^j}$ operations.
3. **Inverse QFT:** Convert phase information into computational basis.
4. **Measurement:** Direct readout of binary expansion of $\phi$.

**Applications:**
- Hamiltonian Simulation
- Order-finding
- HHL Algorithm

---

## 8. HHL Algorithm
### Solving Linear Systems ($Ax = b$)

**The Goal:**
Prepare a state proportional to $A^{-1}|b\rangle$ for a sparse, Hermitian matrix $A$.

**The Pipeline:**
1. **State Prep:** Encode $|b\rangle$ into qubits.
2. **QPE:** Extract eigenvalues $\lambda_j$.
3. **Conditional Rotation:** Rotate ancilla by $\theta \propto 1/\lambda_j$.
4. **Uncompute & Measure:** Post-select on ancilla $|1\rangle$.

**Constraint Warning:**
- Result is a **quantum state**, not the vector itself.
- Efficiency depends on the **condition number** $\kappa$.

---

## 9. Comparative Summary

| Algorithm | Core Primitive | Speed-up | Resource |
| :--- | :--- | :--- | :--- |
| **DJ** | Interference | Exponential | $n+1$ |
| **BV** | Phase Extraction | Linear ($n$) | $n+1$ |
| **Shor** | QFT / Periodicity | Exponential | $\approx 2\log N$ |
| **Grover** | Amplitude Amp. | Quadratic ($\sqrt{N}$) | $n+1$ |
| **HHL** | QPE / Rotation | Polylog | $O(\log N) + \text{anc}$ |

---

## 10. Lab Roadmap
### Weekly Hands-On Exercises

- **W3.1:** Implement **DJ** in Qiskit ($n=4$).
- **W3.2:** Extract secret string $s$ via **BV**.
- **W3.3:** Build **QFT**; verify fidelity $\geq 0.99$.
- **W3.4:** Simulate **Shor's** order-finding for $N=15$.
- **W3.5:** Explore **Grover** iteration scaling.
- **W3.6:** **QPE** of $R_z(\pi/5)$ to 5-bit precision.
- **W3.7:** **HHL** on a $4 \times 4$ Laplacian matrix.

---

## Closing Thought

> "All quantum algorithms share a single blueprint: **prepare a global superposition, encode the problem in a phase, and design interference that isolates the answer.**"

**Next Week:** Quantum Error Correction & Noise Mitigation.

---
*Prepared for "Quantum Computing for Scientists" (Spring 2026)*
```