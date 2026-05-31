## Module 3 – Key Algorithms  
**“Where the Magic Happens”** – Graduate‑level lecture transcript  
*(15 h total, 2 h theory + 1 h hands‑on per week)*  

---  

### 1. The Quantum Algorithm Blueprint  

| Concept | How it appears in the algorithms |
|---------|-----------------------------------|
| **Oracle model** – a black‑box unitary `U_f|x⟩|y⟩ = |x⟩|y⊕f(x)⟩` | DJ, BV, Grover, Simon |
| **Phase kick‑back** – query registers acquire a phase `(-1)^{f(x)}` that interferes later | DJ, BV, Simon, QPE |
| **Constructive / destructive interference** – the only “computational work” | All algorithms |
| **Amplitude amplification** – rotate the state vector toward the good subspace | Grover, QPE (iterated) |
| **Classical post‑processing** – Euclidean algorithm, continued fractions, linear algebra | Shor (period → factor), HHL (solve linear system) |

> **Intuition:** The quantum circuit prepares a *global* superposition of all inputs, queries `U_f` once, then engineers interference so that *only* the answer survives measurement. Classical algorithms must explore each branch sequentially; quantum algorithms collapse the search space in a single global operation.  

> **Historical note:** The first systematic use of the oracle + interference paradigm was the **Deutsch‑Jozsa** algorithm (1992) [¹]. It proved that *with the same black‑box*, a quantum computer can achieve exponential query‑complexity reduction. This insight spurred the later algorithms (Simon 1994, Shor 1994, Grover 1996).  

---  

### 2. Deutsch‑Jozsa (DJ) – The Prototype  

**Problem.** Given a Boolean function `f:{0,1}ⁿ → {0,1}` promised to be either *constant* (all 0 or all 1) or *balanced* (half 0, half 1). Decide which case with **one** oracle query.  

**Circuit (n + 1 qubits).**  

```
|0⟩^⊗n ──H─…─H─┬─U_f─┬─H─…─H─ measurement
|1⟩          └───────┘
```

*The ancilla starts in `|1⟩`, H‑gate → `|−⟩`, gives the phase kick‑back.*  

**Derivation.**  

\[
\begin{aligned}
|0⟩^{\otimes n}|1⟩ &\xrightarrow{H^{\otimes n}\otimes H}
\frac{1}{\sqrt{2^{n}}}\sum_{x}|x⟩\frac{|0⟩-|1⟩}{\sqrt2} \\[4pt]
&\xrightarrow{U_f}
\frac{1}{\sqrt{2^{n}}}\sum_{x}(-1)^{f(x)}|x⟩\frac{|0⟩-|1⟩}{\sqrt2} \\[4pt]
&\xrightarrow{H^{\otimes n}\otimes I}
\frac{1}{2^{n}}\sum_{y}\Bigl[\sum_{x}(-1)^{f(x)}(-1)^{x\cdot y}\Bigr]|y⟩\frac{|0⟩-|1⟩}{\sqrt2}
\end{aligned}
\]

The inner sum equals `2ⁿ` for `y=0` if `f` is constant; otherwise it vanishes. Measuring the first register yields `|0…0⟩` **iff** `f` is constant.  

**Complexity.**  

*Classical*: Θ(2^{n‑1}+1) queries (worst‑case).  
*Quantum*: 1 query, O(n) gates.  

**Key references**  

- D. Deutsch & R. Jozsa, “Rapid solution of problems by quantum computation”, *Proc. R. Soc. A* 439, 553–558 (1992). DOI:10.1098/rspa.1992.0167 → https://doi.org/10.1098/rspa.1992.0167  
- M. A. Nielsen & I. L. Chuang, *Quantum Computation and Quantum Information*, Ch. 5 (10th ed.).  

---  

### 3. Bernstein‑Vazirani (BV) – Hiding a Secret  

**Problem.** An unknown n‑bit string `s` is encoded in an oracle  

\[
U_f|x⟩|y⟩ = |x⟩|y⊕(s\cdot x)⟩,\quad s·x = \bigoplus_{i}s_i x_i .
\]

Find `s` with a single query.  

**Circuit (identical to DJ but with a different oracle).**  

The final state after H‑layers is  

\[
\frac{1}{2^{n}}\sum_{y}\Bigl[\sum_{x}(-1)^{s\cdot x}(-1)^{x·y}\Bigr]|y⟩ = |s⟩ .
\]

Thus measurement directly yields `s`.  

**Historical note.** Introduced by **E. Bernstein & U. Vazirani** (1993) to illustrate that *a single query can extract `n` bits of information*—a stark contrast to the `n` classical queries required.  

**Reference**  

- E. Bernstein & U. Vazirani, “Quantum complexity theory”, *SIAM J. Comput.* 26, 1411–1473 (1997). → https://doi.org/10.1137/S0097539795283823  

---  

### 4. Quantum Fourier Transform (QFT)  

**Definition.** For `N = 2ⁿ`,

\[
\operatorname{QFT}_N|x⟩ = \frac{1}{\sqrt N}\sum_{y=0}^{N-1} e^{2\pi i xy/N}|y⟩ .
\]

**Circuit construction.**  

- Apply Hadamard to most‑significant qubit, then controlled‑phase rotations `R_k = \begin{pmatrix}1&0\\0&e^{2\pi i/2^{k}}\end{pmatrix}` with controls on less‑significant qubits.  
- Finish with a bit‑reversal (swap) network.  

**Gate count.** `O(n²)` gates, depth `O(n)`.  

**Role in algorithms.**  

- *Period‑finding* in Shor’s algorithm.  
- *Phase estimation* on an eigenstate of a unitary `U`.  

**Reference**  

- R. Cleve et al., “Quantum algorithms revisited”, *Proc. RSA* 1998 (QFT circuit). → https://arxiv.org/abs/quant‑ph/9707011  

---  

### 5. Shor’s Algorithm – Factoring via Period Finding  

#### 5.1. Classical reduction  

Factor `N` (odd composite). Choose random `a` coprime to `N`. The order `r` of `a` modulo `N` satisfies  

\[
a^{r}\equiv 1\ (\text{mod }N) .
\]

If `r` is even and `a^{r/2}≠-1 (mod N)`, then  

\[
\gcd\bigl(a^{r/2}\pm1,N\bigr)
\]

yields a non‑trivial factor.  

#### 5.2. Quantum subroutine – order‑finding  

The unitary  

\[
U_a|x⟩ = |a x\;(\text{mod }N)⟩
\]

has eigenvalues `e^{2π i k / r}`. Preparing a uniform superposition, applying `U_a^{2^j}` controlled on the counting register, then performing QFT on the counting register yields a measurement `y ≈ k·2ⁿ/r`. Continued‑fraction extraction recovers `r`.  

**Full circuit (simplified):**  

```
|0⟩^⊗n ----H---■---■---…---■---QFT---measure
               |   |         |
|0⟩^⊗m ----U_a^{2^{n-1}}—U_a^{2^{n-2}}—…—U_a^{1}
```

`n ≈ 2⎡log₂ N⎤` counting qubits, `m = ⎡log₂ N⎤` computational register.  

**Complexity.**  

- Quantum part: `O((log N)³)` gates (polylog).  
- Classical post‑processing: Euclidean algorithm + continued fractions `O((log N)³)`.  

**Historical note.** Shor’s 1994 breakthrough showed *polynomial‑time* factoring, overturning the presumed hardness underlying RSA. It sparked the first wave of quantum‑hardware investments.  

**References**  

- P. W. Shor, “Algorithms for quantum computers: Discrete logarithms and factoring”, *Proc. 35th FOCS* (1994). → https://doi.org/10.1109/SFCS.1994.365700  
- S. Aaronson, “The Limits of Quantum Computers”, *Science* 337, 1510 (2012). → https://doi.org/10.1126/science.1222741  

---  

### 6. Grover’s Search – Amplitude Amplification  

**Problem.** Find a marked element `x*` such that `f(x*)=1` among `N=2ⁿ` unsorted items.  

**Core iteration**  

\[
G = (2|\psi⟩⟨\psi| - I)\,U_f ,
\qquad |\psi⟩ = \frac{1}{\sqrt N}\sum_x |x⟩.
\]

Geometrically, each iteration rotates the state vector by `θ = 2 arcsin(1/√N)` towards `|x*⟩`. After `≈π/4·√N` iterations, measurement yields `x*` with probability > 1/2.  

**Circuit (oracle + diffusion).**  

```
|0⟩^⊗n —H—•—…—H—X—H—•—…—H—measure
           |          |
        U_f (phase flip)   Diffusion = H·(2|0⟩⟨0|‑I)·H
```

**Complexity.**  

- Query complexity `Θ(√N)`.  
- Gate complexity `O(√N·polylog N)`.  

**Optimality.** Proven optimal for unstructured search (Grover & Boyer 1996).  

**Reference**  

- L. K. Grover, “A fast quantum mechanical algorithm for database search”, *STOC* 1996. → https://doi.org/10.1145/237814.237866  

---  

### 7. Quantum Phase Estimation (QPE)  

**Goal.** Given a unitary `U` and an eigenstate `|u⟩` (`U|u⟩ = e^{2π i φ}|u⟩`), estimate the phase `φ∈[0,1)` to `t` bits of precision.  

**Algorithm**  

1. Prepare `|0⟩^{⊗t}|u⟩`.  
2. Apply Hadamards to the counting register → uniform superposition.  
3. Controlled‑`U^{2^j}` gates (j = 0…t‑1).  
4. Perform inverse QFT on counting register.  
5. Measure → binary expansion of `φ`.  

**Circuit** (standard QPE diagram).  

**Applications**  

- Order‑finding (Shor).  
- Eigenvalue estimation for Hamiltonian simulation.  
- HHL algorithm (see below).  

**Reference**  

- A. Kitaev, “Quantum measurements and the Abelian stabilizer problem”, *arXiv:9508021* (1995). → https://arxiv.org/abs/quant-ph/9511026  

---  

### 8. HHL – Solving Linear Systems  

**Problem.** Given a sparse, Hermitian matrix `A ∈ ℂ^{N×N}` and vector `|b⟩`, prepare a state proportional to `A^{-1}|b⟩`.  

**Algorithm steps**  

1. **State preparation** – encode `|b⟩` into qubits.  
2. **Quantum phase estimation** on `e^{iAt}` to obtain eigenvalues `λ_j` and eigenvectors `|u_j⟩`.  
3. **Conditional rotation** – ancilla rotation by angle proportional to `1/λ_j`.  
4. **Uncompute** the eigenvalue register (inverse QPE).  
5. **Measure** ancilla; post‑select on `|1⟩` to obtain `A^{-1}|b⟩`.  

**Complexity (idealized).**  

\[
\widetilde{O}\!\bigl(\log N \, \kappa^{2} / \epsilon\bigr)
\]

where `κ = ‖A‖·‖A^{-1}‖` is the condition number, `ε` error tolerance.  

**Limitations.**  

- Result is a *quantum state*, not the explicit vector.  
- Requires `A` to be *well‑conditioned* (`κ = poly(log N)`).  
- Success probability scales with `1/κ`.  

**Reference**  

- A. Harrow, A. Hassidim, S. Lloyd, “Quantum algorithm for linear systems of equations”, *Phys. Rev. Lett.* 103, 150502 (2009). → https://doi.org/10.1103/PhysRevLett.103.150502  

---  

### 9. Comparative Summary  

| Algorithm | Core primitive | Speed‑up | Typical resource (qubits) | Key reference |
|-----------|----------------|----------|---------------------------|---------------|
| Deutsch‑Jozsa | Phase kick‑back & interference | 1 vs Θ(2^{n‑1}) queries | n + 1 | [¹] |
| Bernstein‑Vazirani | Same as DJ, but extracts `n` bits | 1 vs n queries | n + 1 | [2] |
| Simon | Period‑finding (binary) | O(n) vs Θ(2^{n/2}) | n + n | [3] |
| QFT (subroutine) | Global phase rotation | Exponential gate reduction vs. classical DFT | n | — |
| Shor | Order‑finding via QFT | Polylog vs. exponential (factoring) | 2 log N + O(1) | [4] |
| Grover | Amplitude amplification | √N vs. N | n + 1 (oracle) | [5] |
| Phase Estimation | QPE | Precise eigenphase extraction (polylog) | t + log N | — |
| HHL | QPE + controlled rotation | polylog vs. O(N) (linear solve) | O(log N) + ancilla | [6] |

---  

### 10. Lab / Hands‑On Activities (Week‑by‑Week)  

| Week | Lab Exercise | Expected outcome |
|------|--------------|------------------|
| 3.1 | Implement DJ for `n=4` in Qiskit; verify constant vs. balanced with a single measurement. | 100 % success after one run. |
| 3.2 | BV circuit for random `s`; extract `s` from measurement. | Reconstruct `s` in ≤ 2 minutes. |
| 3.3 | Build QFT on 3 qubits; compare output amplitudes with classical FFT. | Fidelity ≥ 0.99. |
| 3.4 | Simulate order‑finding for `N=15` (Shor) using Qiskit’s `mod_exp` subroutine. | Extract factor 3 or 5. |
| 3.5 | Grover search for `N=64` marked element; explore iteration count vs. success probability. | Observe quadratic scaling. |
| 3.6 | Phase‑estimation of a known rotation (`R_z(π/5)`) to 5‑bit precision. | Phase error ≤ 2⁻⁵. |
| 3.7 | HHL on a 4×4 sparse matrix (e.g., discretised Laplacian). | Verify output state overlaps true solution > 0.9. |

---  

### 11. References (with URLs)  

1. **Deutsch, D., & Jozsa, R.** “Rapid solution of problems by quantum computation.” *Proc. R. Soc. A* **439**, 553‑558 (1992). DOI: 10.1098/rspa.1992.0167 → https://doi.org/10.1098/rspa.1992.0167  
2. **Bernstein, E., & Vazirani, U.** “Quantum complexity theory.” *SIAM J. Comput.* **26**, 1411‑1473 (1997). → https://doi.org/10.1137/S0097539795283823  
3. **Simon, D. R.** “On the power of quantum computation.” *Proc. 35th FOCS* (1994). → https://doi.org/10.1109/SFCS.1994.365701  
4. **Shor, P. W.** “Algorithms for quantum computers: Discrete logarithms and factoring.” *Proc. 35th FOCS* (1994). → https://doi.org/10.1109/SFCS.1994.365700  
5. **Grover, L. K.** “A fast quantum mechanical algorithm for database search.” *STOC* **28**, 212‑219 (1996). → https://doi.org/10.1145/237814.237866  
6. **Harrow, A., Hassidim, A., & Lloyd, S.** “Quantum algorithm for linear systems of equations.” *Phys. Rev. Lett.* **103**, 150502 (2009). → https://doi.org/10.1103/PhysRevLett.103.150502  
7. **Nielsen, M. A., & Chuang, I. L.** *Quantum Computation and Quantum Information*, 10th ed., Cambridge Univ. Press (2010). → https://doi.org/10.1017/CBO9780511976667  
8. **Preskill, J.** *Lecture Notes on Quantum Computation* (Caltech, 2024). → https://theory.caltech.edu/~preskill/ph219/  
9. **Kitaev, A.** “Quantum measurements and the Abelian stabilizer problem.” *arXiv:9511026* (1995). → https://arxiv.org/abs/quant-ph/9511026  

---  

#### Closing Thought  

All the algorithms in this module share a **single blueprint**: *prepare a global superposition, encode the problem in a phase (or amplitude), then design interference that isolates the answer.* Mastering this pattern equips you to both understand the historic milestones and to invent the next generation of quantum algorithms.  

---  

*Prepared for the graduate course **“Quantum Computing for Scientists”** (Spring 2026). All code snippets are available in the accompanying Jupyter notebooks in the course repository.*