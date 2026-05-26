# Module 4
# 🚀 Major Applications

---

## 4.1 Quantum Fourier Transform (QFT)

**Classical DFT** on $N$ points: $O(N \log N)$ with FFT

**Quantum Fourier Transform:**
$$\text{QFT}|j\rangle = \frac{1}{\sqrt{N}}\sum_{k=0}^{N-1} e^{2\pi i jk/N}|k\rangle$$

- Operates on $n = \log_2 N$ qubits
- Circuit depth: $O(n^2)$ gates — **exponentially more efficient**
- **Caveat:** reading out all amplitudes would collapse the state; useful only within larger algorithms (QPE, Shor's)

**Circuit structure:**
```
|j₁⟩ ──H──R₂──R₃──···──────────────── SWAP ──
|j₂⟩ ──────H──R₂──···──────── SWAP ──────────
|j₃⟩ ────────────H──···──────────────────────
⋮
```

---

## 4.2 Quantum Phase Estimation (QPE)

**Goal:** Given unitary $U$ and eigenstate $|u\rangle$ where $U|u\rangle = e^{2\pi i \varphi}|u\rangle$, estimate $\varphi$.

**Why it matters:**
- Core subroutine of Shor's algorithm
- Central to quantum chemistry (finding ground-state energies)
- Enables quantum simulation of Hamiltonian dynamics

**Algorithm sketch:**
1. Prepare $n$ ancilla qubits in $|0\rangle^{\otimes n}$, system in $|u\rangle$
2. Apply Hadamard to ancillas → superposition
3. Apply controlled-$U^{2^k}$ operations
4. Apply inverse QFT to ancillas
5. Measure ancillas → binary approximation of $\varphi$

**Precision:** $n$ ancilla qubits → $\varphi$ estimated to $n$ bits

---

## 4.3 Shor's Factoring Algorithm

**Problem:** Factor $N = p \times q$ (underlies RSA security)

**Classical best:** General number field sieve — sub-exponential $O(e^{(\ln N)^{1/3}})$

**Shor's algorithm:** $O((\log N)^3)$ — **polynomial!**

**Key steps:**
1. Reduce factoring to **period finding** (classical reduction)
2. Use **QFT** to find the period of $f(x) = a^x \bmod N$
3. Extract factors from the period (classical post-processing)

```
Classical pre/post-processing
        ↕
Quantum period finding (QPE + QFT)
```

> ⚠️ **Impact:** A sufficiently large quantum computer would break current public-key cryptography → post-quantum cryptography is an active research field (NIST standardization complete 2024)

---

## 4.4 Grover's Search Algorithm

**Problem:** Find a marked item in an unsorted database of $N$ items

| | Classical | Quantum (Grover) |
|-|-----------|-----------------|
| **Queries needed** | $O(N)$ | $O(\sqrt{N})$ |
| **Speedup type** | — | Quadratic |

**The oracle & diffusion operator:**

```
|ψ⟩ →  [Oracle Oƒ]  →  [Diffusion 2|ψ⟩⟨ψ|−I]  →  repeat ~√N times
```

Each iteration amplifies the amplitude of the marked state.

**Applications:**
- Combinatorial optimization (NP problems)
- Cryptanalytic attacks (reduces key security by half → AES-256 → 128-bit quantum security)

---

## 4.5 Quantum Optimization

**Variational Quantum Eigensolver (VQE)** — near-term algorithm
- Hybrid classical-quantum loop
- Parameterized quantum circuit (ansatz) minimizes $\langle \psi(\theta)|H|\psi(\theta)\rangle$
- Applications: molecular ground states, materials science

**Quantum Approximate Optimization Algorithm (QAOA)**
- Targets combinatorial problems (Max-Cut, TSP, scheduling)
- Alternating problem & mixer Hamiltonians
- Depth-$p$ circuits; performance improves with $p$

```
Classical optimizer (COBYLA, BFGS, etc.)
        ↑↓  (parameter updates / energy values)
Quantum processor (circuit evaluation)
```

**Current status:** NISQ-era algorithms show promise but quantum advantage over classical solvers not yet demonstrated at scale.

---

## 4.6 Quantum Simulation

**Digital quantum simulation:**
- Trotterize the Hamiltonian: $e^{-iHt} \approx \prod_k e^{-iH_k \Delta t}$
- Each term becomes a sequence of gates
- Error scales as $O(\Delta t^2)$ per Trotter step

**Analog quantum simulation:**
- Engineer a physical quantum system to mimic the target Hamiltonian
- Examples: cold atoms in optical lattices, trapped ions

**Target applications:**

| Domain | Problem | Quantum advantage |
|--------|---------|------------------|
| **Chemistry** | Reaction pathways, catalysis | Exact treatment of electron correlation |
| **Materials** | High-$T_c$ superconductors, batteries | Hubbard model simulation |
| **HEP** | Lattice gauge theories, QCD | Sign problem avoided |
| **Biology** | Photosynthesis, enzyme mechanisms | Quantum coherence effects |

---

# Module 5
