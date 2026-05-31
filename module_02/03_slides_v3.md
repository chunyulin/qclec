**MARP Slide Deck – “Module 2 – The Quantum Formalism: Qubits, Gates, and the Mathematical Machinery”**  
*(Graduate Course: Foundations of Quantum Computing – Feynman‑style intuition first, formalism second)*  

```markdown
<!--
marp: true
theme: uncover
class: lead
paginate: true
-->
```

---  

# Module 2 – Why a New Formalism?  
- Classical bits ⇢ copyable, deletable, measured without disturbance.  
- Quantum systems ⇢ state vectors \(|\psi\rangle\) in a complex Hilbert space; measurement = irreversible projection.  
- **Feynman (1982):** “If you want to simulate nature, you’d better make it quantum mechanical.”  
- **Key shift:** *binary digit* → **qubit** that lives on the **Bloch sphere** instead of the Boolean cube.  

![Bloch sphere](https://upload.wikimedia.org/wikipedia/commons/6/6f/Bloch_sphere.svg)  

---  

# Historical Milestones Shaping the Formalism  

| Year | Event | Impact on Quantum Computing |
|------|-------|------------------------------|
| **1935** | EPR paradox | First explicit clash of locality – entanglement appears as a resource. |
| **1936** | von Neumann, *Mathematical Foundations* | Introduced kets, bras, operators → linear‑algebraic language. |
| **1970‑74** | Quantum measurement theory (Wigner, von Neumann) | Projection postulate & POVMs → formal “read‑out”. |
| **1985** | Deutsch, universal quantum computer | Quantum Turing machine & circuit model; proved quantum simulation power. |
| **1995** | Shor’s algorithm | Exponential speed‑up → *unitary* evolution & modular exponentiation become elementary. |
| **1998** | Nielsen & Chuang textbook | Standardized Dirac notation, Pauli group, stabilizer formalism. |

---  

# Core Philosophical Insight  

- **Qubit ≠ Probabilistic bit** – amplitudes are *complex* and *interfere*.  
- Power of algorithms = **coherent manipulation** of amplitudes, not randomness.  
- Consequently we need **unitary matrices**, **tensor products**, and **operator algebras**.  

---  

## 1️⃣ Dirac Notation & Hilbert Space  

- **Kets** \(|\psi\rangle\) – column vectors in \(\mathcal H\).  
- **Bras** \(\langle\psi| = (|\psi\rangle)^\dagger\).  
- **Inner product** \(\langle\phi|\psi\rangle\in\mathbb C\).  
- **Norm** \(\lVert\psi\rVert^2 = \langle\psi|\psi\rangle = 1\) (normalized).  

**Computational basis (single qubit)**  

\[
|0\rangle=\begin{pmatrix}1\\0\end{pmatrix},\qquad
|1\rangle=\begin{pmatrix}0\\1\end{pmatrix}.
\]

**General pure qubit**  

\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle,\quad |\alpha|^2+|\beta|^2=1.
\]

---  

## 2️⃣ Tensor Product – Multi‑Qubit Hilbert Space  

- Two qubits: \(\mathcal H_2 = \mathbb C^2\!\otimes\!\mathbb C^2 \cong \mathbb C^4\).  
- Basis: \(|00\rangle,|01\rangle,|10\rangle,|11\rangle\).  
- General \(n\)-qubit space: \(\mathcal H_n = (\mathbb C^2)^{\otimes n}\) (dimension \(2^n\)).  

**Kronecker product for operators**  

\[
A\!\otimes\!B=
\begin{pmatrix}
a_{00}B & a_{01}B\\[2pt]
a_{10}B & a_{11}B
\end{pmatrix}.
\]

---  

## 3️⃣ Density Matrices – Mixed States & Partial Trace  

- **Pure‑state density:** \(\rho = |\psi\rangle\langle\psi|\).  
- **Mixed state:** \(\displaystyle\rho=\sum_i p_i|\psi_i\rangle\langle\psi_i|,\;\;p_i\ge0,\;\sum_i p_i=1\).  
- **Properties:** \(\rho^\dagger=\rho,\; \text{Tr}\,\rho=1,\; \rho\ge0\).  

**Partial trace** (reduce bipartite \(\rho_{AB}\) to subsystem \(A\))  

\[
\rho_A = \operatorname{Tr}_B(\rho_{AB}).
\]

---  

## 4️⃣ Unitary Evolution & Quantum Gates  

- **Gate:** unitary matrix \(U\) (\(U^\dagger U = I\)).  
- State update: \(|\psi_{\text{out}}\rangle = U |\psi_{\text{in}}\rangle\).  

**Pauli matrices (basis of \(\mathfrak{su}(2)\))**  

\[
X=\begin{pmatrix}0&1\\1&0\end{pmatrix},\;
Y=\begin{pmatrix}0&-i\\ i&0\end{pmatrix},\;
Z=\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
\]

**General single‑qubit rotation**  

\[
U(\hat n,\theta)=e^{-i\frac{\theta}{2}\,\hat n\!\cdot\!\vec\sigma}
= \cos\frac{\theta}{2}I - i\sin\frac{\theta}{2}(\hat n\!\cdot\!\vec\sigma).
\]

---  

## 5️⃣ Measurement (Projective & POVM)  

**Projective measurement** in basis \(\{|\phi_m\rangle\}\)  

\[
p(m)=\langle\psi|P_m|\psi\rangle,\qquad
|\psi\rangle\xrightarrow{m}\frac{P_m|\psi\rangle}{\sqrt{p(m)}}.
\]

**POVM** – set \(\{E_m\}\) with \(E_m\ge0\) and \(\sum_mE_m=I\); outcome probability \(p(m)=\operatorname{Tr}(\rho E_m)\).  

---  

## 6️⃣ Universal Gate Set  

| Gate | Matrix | Role |
|------|--------|------|
| **Hadamard** \(H\) | \(\frac{1}{\sqrt2}\!\begin{pmatrix}1&1\\1&-1\end{pmatrix}\) | Superposition; swaps \(Z\)↔\(X\) basis |
| **Phase** \(S\) | \(\begin{pmatrix}1&0\\0&i\end{pmatrix}\) | \(\pi/2\) phase |
| **\(\pi/8\) (T)** | \(\begin{pmatrix}1&0\\0&e^{i\pi/4}\end{pmatrix}\) | Enables arbitrary rotations (Solovay‑Kitaev) |
| **CNOT** | \(\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&1\\0&0&1&0\end{pmatrix}\) | Entangling two‑qubit primitive |
| **CZ** | \(\operatorname{diag}(1,1,1,-1)\) | Controlled‑phase (CNOT up to Hadamards) |
| **Toffoli** (CCNOT) | \(8\times8\) | Universal reversible classical logic; decomposable into CNOT + singles |

> **Universality theorem:** Any \(n\)-qubit unitary can be approximated arbitrarily well using only the above set (Nielsen & Chuang, Ch. 4).  

---  

## 7️⃣ Single‑Qubit Gate Decomposition (Euler Angles)  

**Z‑Y‑Z decomposition**  

\[
U = e^{i\alpha}\,R_z(\beta)\,R_y(\gamma)\,R_z(\delta),
\]
where  

\[
R_z(\phi)=\begin{pmatrix}e^{-i\phi/2}&0\\0&e^{i\phi/2}\end{pmatrix},\quad
R_y(\theta)=\begin{pmatrix}\cos\frac{\theta}{2}&-\sin\frac{\theta}{2}\\\sin\frac{\theta}{2}&\cos\frac{\theta}{2}\end{pmatrix}.
\]

**Solovay‑Kitaev** → any desired unitary approximated to error \(\epsilon\) with \(O(\log^{c}(1/\epsilon))\) gates ( \(c\approx3.97\) ).  

---  

## 8️⃣ Multi‑Qubit Gate Synthesis  

- **Controlled‑U:** \(\displaystyle C\!U = |0\rangle\!\langle0|\otimes I + |1\rangle\!\langle1|\otimes U\).  
- **Toffoli (CCNOT) optimized decomposition** (CNOT‑sandwich + T‑gate ladder) – see Nielsen & Chuang Fig. 4.5.  

```text
---●---●---T---●---T†---●---T---●---T†---
   |   |       |       |   |       |
---X---X---T†--X---T---X---T†--X---T---
```  

---  

## 9️⃣ Measurement in Circuits  

1. **Mid‑circuit measurement** – collapses only measured qubit, enables feed‑forward.  
2. **POVM implementation** – embed system + ancilla, apply unitary, projectively measure ancilla.  
3. **Born rule (computational basis):**  

\[
p(x)=\bigl|\langle x|U|0^{\otimes n}\rangle\bigr|^{2},
\quad x\in\{0,1\}^{n}.
\]

---  

## 🔟 Algorithmic Illustrations (gate‑level)  

### Quantum Teleportation  

```
q0: ──H────●─────M─────┐
        │          │   │
q1: ──●─X─────●─────U───┘
        │     │
q2: ──X─────X─────
```

- Entangle q0 & q1 (Bell pair).  
- Bell measurement on (q0,q2).  
- Classical bits → Pauli corrections on q1.  

### Superdense Coding  

```
Alice:   ──X───Z───M─────────────────
          │   │   │
Bob (shared Bell pair):
          H───●───────
                │
            CNOT───
```

Two classical bits encoded in one qubit; Bob’s Bell measurement recovers them.  

---  

## 📊 Intuition Box  

| Concept | Physical Picture | Math Analogue |
|---------|------------------|---------------|
| **Superposition** | Spin‑½ pointing anywhere on Bloch sphere (not simply up/down) | Linear combination of basis vectors |
| **Entanglement** | Two dice perfectly correlated regardless of distance | Non‑factorisable tensor product state |
| **Interference** | Waves adding constructively/destructively → probability reshaping | Complex amplitudes summed; Born rule squares magnitude |
| **No‑cloning** | Cannot copy an unknown wave without disturbance | No CPTP map \(\mathcal C\) satisfying \(\mathcal C(|\psi\rangle\langle\psi|)=|\psi\rangle\langle\psi|\otimes|\psi\rangle\langle\psi|\) ∀\(|\psi\rangle\) |
| **Reversibility** | Quantum evolution deterministic & invertible (except measurement) | Unitary \(U^\dagger = U^{-1}\) |

---  

## 📚 References  

| # | Citation | URL |
|---|----------|-----|
| 1 | Nielsen & Chuang, *Quantum Computation and Quantum Information* (10th ed.) | https://doi.org/10.1017/CBO9780511976667 |
| 2 | Preskill, *Lecture Notes on Quantum Computation* (2024) | https://theory.caltech.edu/~preskill/ph219/ |
| 3 | Feynman (1982), “Simulating Physics with Computers” | https://doi.org/10.1007/BF02650179 |
| 4 | Deutsch (1985), universal quantum computer | https://doi.org/10.1098/rspa.1985.0070 |
| 5 | Shor (1997), polynomial‑time factoring | https://doi.org/10.1137/S0097539795293172 |
| 6 | Barenco et al. (1995), elementary gates | https://doi.org/10.1103/PhysRevA.52.3457 |
| 7 | Kaye, Laflamme & Mosca, *An Introduction to Quantum Computing* (2007) | https://doi.org/10.1093/acprof:oso/9780198570493.001.0001 |
| 8 | Mermin (2007), *Quantum Computer Science* | https://doi.org/10.1017/CBO9780511808505 |

---  

## 📌 Module 2 Review & Synthesis  

- **Dirac ↔ linear algebra ↔ physical intuition** – the language that lets us translate wavefunctions into circuits.  
- **Universal gate set + Solovay‑Kitaev** → any unitary implementable to arbitrary precision.  
- **Entanglement** is the computational resource; **measurement** bridges quantum to classical.  
- **Noise modelling** via CPTP maps (Kraus operators) is essential for NISQ‑era design.  
- **Toolchain:** OpenQASM 3 → transpiler → hardware‑native gate set.  

> **Next step:** Implement a 4‑qubit Quantum Fourier Transform (QFT) in OpenQASM 3, benchmark depth on your target device, and verify unitarity via matrix‑mechanics simulation.