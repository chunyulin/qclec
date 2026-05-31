**Awesome MARP slide deck** – *Module 1 – Foundations: Classical Computation → Quantum Physics*  

---  

# Why Begin with **Classical** Computation?  

- **Algorithm** – recipe a robot can follow → deterministic program *x → y*  
- **Turing Machine** – tape + head + finite states = universal mechanical computer  
- **Church–Turing Thesis** – anything effectively calculable ≈ TM simulation (empirical hypothesis)  
- **Landauer’s Principle** – bit‑erase ⇒ heat ≥ \(k_B T\ln2\) (thermodynamic floor)  
- **Complexity P** – poly‑time “easy” problems on a deterministic TM  
- **Quantum vs. Classical** – physical substrate changes the *rules* → BQP ↔ BPP  

> *Take‑away*: Computation is a **physical process**; change the physics, change the computation.  

---  

# From **Babbage** to **Bell** – Milestones  

| Year | Milestone | Why it matters for QC |
|------|-----------|-----------------------|
| **1822** | Babbage’s *Analytical Engine* | First universal‑program concept |
| **1843** | Ada Lovelace’s algorithm | Separates *ideas* from hardware |
| **1936** | Turing’s **TM** | Formal notion of computability |
| **1948** | Shannon’s **information theory** | Bits ↔ physical entropy |
| **1950s** | von Neumann architecture | Blueprint of all modern computers |
| **1935** | EPR paradox | Introduces *entanglement* |
| **1964** | Bell’s inequalities | Shows *non‑local* quantum correlations |
| **1982** | Aspect’s Bell‑test | Empirical proof of entanglement |
| **1982** | Feynman’s *simulating physics* lecture | Classical simulation ≈ exponential → need **quantum** computers |

---  

# Double‑Slit Experiment  

- **Single particles** (e‑/photon) fired one‑by‑one → interference pattern builds up  
- **Interpretation**: particle traverses *both* paths; amplitudes **add** and **cancel**  

\[
P(x)=\big|\psi_1(x)+\psi_2(x)\big|^2
\]  

![double‑slit](https://upload.wikimedia.org/wikipedia/commons/6/6f/Double-slit_experiment_results_Tanamura_2006.jpg)  

---  

# Wave‑Particle Duality  

- **de Broglie wavelength** \(\lambda = h/p\)  
- Massive particles diffract when momentum is low enough → *matter waves*  

---  

# Spin & Stern–Gerlach  

- Silver atoms → quantized magnetic moment  
- Measurement along **z** yields only \(|\!\uparrow\rangle\) or \(|\!\downarrow\rangle\)  

![Stern–Gerlach](https://upload.wikimedia.org/wikipedia/commons/2/2b/Stern-Gerlach_experiment.svg)  

---  

# Heisenberg Uncertainty  

\[
\Delta x\,\Delta p \ge \frac{\hbar}{2},\qquad 
\Delta E\,\Delta t \ge \frac{\hbar}{2}
\]  

- Limits simultaneous knowledge of complementary observables  
- Quantum algorithms *exploit* this resource (e.g. phase estimation)  

---  

# Schrödinger Equation (Unitary Evolution)  

\[
i\hbar\frac{\partial}{\partial t}\,|\psi(t)\rangle = \hat H\,|\psi(t)\rangle
\]  

- Purely **unitary** → norm preserved  
- **Measurement** is the only non‑unitary step  

---  

# Measurement Postulate  

Projectors \(\{P_m\}\) with \(\sum_m P_m = I\):  

\[
p_m = \langle\psi|P_m|\psi\rangle,\qquad
|\psi\rangle \xrightarrow{\text{measure } m}
\frac{P_m|\psi\rangle}{\sqrt{p_m}}
\]  

---  

# **Superposition** & **Entanglement** – Computational Resources  

| Resource | Formal definition | Physical picture | Example |
|----------|-------------------|------------------|---------|
| **Superposition** | \(|\psi\rangle = \alpha|0\rangle + \beta|1\rangle,\; |\alpha|^2+|\beta|^2=1\) | Qubit lives on the **Bloch sphere** | Hadamard: \(H|0\rangle = (|0\rangle+|1\rangle)/\sqrt2\) |
| **Entanglement** | \(|\Phi^+\rangle = (|00\rangle+|11\rangle)/\sqrt2\) – non‑factorisable | Two particles form a *single* inseparable system | Bell‑state circuit: **H** → **CNOT** |
| **Interference** | Amplitudes add → probabilities \(|\alpha_j|^2\) | Constructive/destructive patterns give algorithmic speed‑up | Phase‑kickback in **Shor** |

---  

# Information‑Theoretic View of a **Qubit**  

1. **Classical bit** entropy \(H\le 1\) bit.  
2. **Quantum bit** (density matrix \(\rho\))  

\[
\rho = \sum_i p_i |\psi_i\rangle\!\langle\psi_i|,\qquad
S(\rho) = -\operatorname{Tr}(\rho\log_2\rho)
\]  

- **Holevo bound** \( \chi \le n\) bits from *n* qubits  
- *n* qubits encode a state vector of dimension \(2^n\) → exponential amplitude space  

---  

# Feynman’s Simulation Argument  

> “*Nature isn’t classical, dammit… you must make the simulation quantum.*” – R. Feynman (1982)  

- **Classical cost**: generic \(n\)-particle wavefunction needs \(2^n\) complex numbers → infeasible for \(n\gtrsim30\)  
- **Quantum computer**: \(n\) qubits *physically* store those amplitudes; unitary gates enact Schrödinger evolution directly  

---  

# Key Equations & Primitive Algorithms  

| Item | Equation / Gate | Role |
|------|----------------|------|
| Landauer’s bound | \(W_{erase}=k_B T\ln2\) | Thermodynamic floor → motivates reversible (quantum) gates |
| Bell‑CHSH inequality | \(|\langle AB\rangle + \langle AB'\rangle + \langle A'B\rangle - \langle A'B'\rangle| \le 2\) | Guarantees *non‑local* resource for teleportation, superdense coding |
| Hadamard | \(H=\frac{1}{\sqrt2}\!\begin{pmatrix}1&1\\1&-1\end{pmatrix}\) | Creates \(|+\rangle\) superposition |
| CNOT | \(\text{CNOT}=|0\rangle\!\langle0|\!\otimes I + |1\rangle\!\langle1|\!\otimes X\) | Generates entanglement; universal primitive |
| Bell‑state circuit | 1️⃣ \(H\) on qubit 0 2️⃣ \(\text{CNOT}_{0\to1}\) | Concrete **superposition + entanglement** demo |
| QFT (preview) | \(|x\rangle \mapsto \frac{1}{\sqrt{2^n}}\sum_{y} e^{2\pi i xy/2^n}|y\rangle\) | Core of Shor, phase estimation |
| Deutsch‑Jozsa oracle | \(U_f|x\rangle|y\rangle = |x\rangle|y\oplus f(x)\rangle\) | Shows exponential *query* advantage via interference |

---  

# Bibliography (Open‑Access)  

| # | Citation (APA 7) | URL |
|---|------------------|-----|
| 1 | Turing, A. M. (1936). *On Computable Numbers…* *Proc. London Math. Soc.*, 2(42), 230–265. | https://doi.org/10.1112/plms/s2-42.1.230 |
| 2 | Shannon, C. E. (1948). *A Mathematical Theory of Communication*. *Bell Syst. Tech. J.*, 27, 379–423. | https://doi.org/10.1002/j.1538-7305.1948.tb00924.x |
| 3 | Feynman, R. P. (1982). *Simulating physics with computers*. *Int. J. Theor. Phys.*, 21, 467–488. | https://doi.org/10.1007/BF02650179 |
| 4 | Bell, J. S. (1964). *On the Einstein Podolsky Rosen paradox*. *Physique Fizika*, 1, 195–200. | https://doi.org/10.1103/PhysicsPhysiqueFizika.1.195 |
| 5 | Aspect, A., Dalibard, J., & Roger, G. (1982). *Experimental test of Bell’s inequalities…* *Phys. Rev. Lett.*, 49, 1804–1807. | https://doi.org/10.1103/PhysRevLett.49.1804 |
| 6 | Landauer, R. (1961). *Irreversibility and Heat Generation…* *IBM J. Res. Dev.*, 5, 183–191. | https://doi.org/10.1147/rd.53.0183 |
| 7 | Nielsen, M. A., & Chuang, I. L. (2010). *Quantum Computation and Quantum Information* (10th ed.). Cambridge Univ. Press. | https://doi.org/10.1017/CBO9780511976667 |
| 8 | Preskill, J. (1998). *Lecture Notes for Physics 229: Quantum Information and Computation*. Caltech. | http://theory.caltech.edu/~preskill/ph229/ |
| 9 | Bennett, C. H., et al. (1997). *Strengths and Weaknesses of Quantum Computing*. *SIAM J. Comput.*, 26, 1510–1523. | https://doi.org/10.1137/S0097539795280421 |
|10| Grover, L. K. (1996). *A Fast Quantum Mechanical Algorithm for Database Search*. *STOC ’96*, 212–219. | https://doi.org/10.1145/237814.237866 |

---  

# Lecture‑Style Narrative (Excerpt)  

> **Instructor**: “Before we speak of qubits we must ask *what* a computation is. The Turing machine gives a clean, hardware‑independent definition: a tape, a head, a finite state set. The **Church–Turing thesis** tells us that anything we can algorithmically describe can be encoded on that tape.”  

> **Student**: “Why should the *physics* of the substrate matter? A TM is just a logical abstraction.”  

> **Instructor**: “Because the *realisation* of that abstraction consumes energy and obeys the laws of nature. **Landauer** proved erasing a bit dumps at least \(k_BT\ln2\) of heat. If the underlying physics permits *superposition* and *entanglement*, bits behave very differently. Feynman realized that a classical computer would need to store \(2^n\) amplitudes to simulate \(n\) quantum particles—impractical beyond \(n\approx30\). A **quantum** register of \(n\) qubits **stores** those amplitudes *physically* and unitary gates implement the same linear evolution.”  

> **Instructor** (whiteboard): “Double‑slit → state after the slits is \(|\psi\rangle = \alpha|L\rangle+\beta|R\rangle\). The screen probability is \(|\alpha\psi_L(x)+\beta\psi_R(x)|^2\) – the **interference term** fuels quantum speed‑ups.”  

> **Student**: “Is entanglement just two‑particle superposition?”  

> **Instructor**: “No. Entanglement means the joint state cannot be factored: \(|\Phi^+\rangle\neq|\psi\rangle\!\otimes\!|\phi\rangle\). Measuring one instantly fixes the other—Bell’s theorem guarantees *no* local hidden‑variable explanation. Those **non‑local** correlations are the engine behind teleportation, superdense coding, and Shor’s algorithm.”  

---  

# Summary Checklist  

- **Conceptual**: Computation ↔ physical substrate; classical limits (P) vs quantum (BQP)  
- **Historical**: Babbage → Turing → Shannon → EPR → Bell → Feynman  
- **Physical Phenomena**: Superposition, Entanglement, Measurement, Schrödinger dynamics, Uncertainty  
- **Info‑Theory**: Landauer’s bound, Holevo bound, von Neumann entropy  
- **Algorithmic Primitives**: Hadamard, CNOT, Bell‑state circuit, QFT preview, Deutsch‑Jozsa oracle  

---  

*Next up*: Formal Dirac notation, Hilbert spaces, and the algebra of quantum gates (Module 2).

---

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

---

**MARP Slide Deck – Module 3 : Quantum Algorithms & Applications**  
*(Graduate Course – Foundations of Quantum Computing)*  

---  

## 1️⃣ Why Quantum Algorithms Work  
- **Qubit superposition** \( |\psi\rangle=\sum_{x}\alpha_x|x\rangle,\;\sum|\alpha_x|^2=1 \)  
- **Unitary evolution** → interference of amplitudes  
- **Constructive / destructive interference** engineered by circuits → algorithmic gain (not faster clocks)  
- **Milestones**  
  - **Deutsch‑Jozsa** (1992) – first exponential query‑complexity separation  
  - **Simon** (1994) – exponential speed‑up in black‑box model  
  - **Shor** (1994) – polynomial‑time factoring, shattered “hard‑for‑all‑computers” belief  
  - **Grover** (1996) – quadratic speed‑up for unstructured search  

---  

## 2️⃣ Quantum Fourier Transform (QFT)  
- **Definition** \( \operatorname{QFT}_N|x\rangle=\frac{1}{\sqrt N}\sum_{y=0}^{N-1}e^{2\pi i xy/N}|y\rangle,\;N=2^n \)  
- **Circuit** – cascade of Hadamard + controlled‑phase \(R_k=e^{2\pi i/2^k}\) rotations (depth \(O(n^2)\)).  
- **Key property** – maps periodic superpositions to peaks at multiples of \(N/r\).  
- **Complexity** – Classical FFT \(O(N\log N)\) vs. QFT \(O(n^2)\) gates.  

![](https://upload.wikimedia.org/wikipedia/commons/6/6e/Quantum_Fourier_transform_circuit.png)  

---  

## 3️⃣ Period‑Finding & Quantum Phase Estimation (QPE)  

### 3.1 Period‑Finding (Shor)  
1. Prepare \(\frac1{\sqrt Q}\sum_{x=0}^{Q-1}|x\rangle|0\rangle\)  
2. Apply modular‑exponentiation \(U_f\) → \(|x\rangle|a^x\bmod N\rangle\)  
3. QFT on first register → measurement gives \(y\approx s/r\)  
4. Continued‑fraction post‑processing → order \(r\)  

### 3.2 Phase‑Estimation Circuit  
1. Ancilla \(|0\rangle^{\otimes t}\) → Hadamards  
2. Controlled‑\(U^{2^j}\) for each ancilla \(j\)  
3. Inverse QFT on ancilla → binary estimate of \(\phi\) (error \(<2^{-t}\))  

![](https://upload.wikimedia.org/wikipedia/commons/4/43/Quantum_phase_estimation_circuit.png)  

---  

## 4️⃣ Deutsch‑Jozsa (DJ) Algorithm  
- **Goal**: Decide if oracle \(f\) is *constant* or *balanced*.  
- **Classical queries**: \(2^{n-1}+1\) (worst case)  
- **Quantum queries**: **1**  
- **Circuit**: \(H^{\otimes n}\) → oracle \(U_f\) → \(H^{\otimes n}\) → measure  
- **Intuition** – *phase‑kick‑back* creates global constructive/destructive interference.  

---  

## 5️⃣ Simon’s Algorithm  
- **Problem**: Find hidden string \(s\) s.t. \(f(x)=f(y)\iff y=x\oplus s\).  
- **Classical**: \(\Theta(2^{n/2})\) queries  
- **Quantum**: \(O(n)\) queries  
- **Steps**  
  1. Superposition \(\sum_x|x\rangle|f(x)\rangle\)  
  2. Measure second register → collapse to \(|x\rangle+|x\oplus s\rangle\)  
  3. Hadamards on first register → obtain \(y\) with \(y\cdot s=0\) (mod 2)  
  4. Repeat \(n\) times → solve linear system for \(s\)  

---  

## 6️⃣ Shor’s Factoring Algorithm  

| Component | Details |
|-----------|---------|
| **Classical reduction** | From order‑finding to \(\gcd\bigl(a^{r/2}\pm1,\,N\bigr)\) (Eq. 2). |
| **Quantum sub‑routine** | Order‑finding via QPE (Section 3). |
| **High‑level circuit** | \(\displaystyle\begin{aligned}&|0\rangle^{\otimes t}\xrightarrow{H}&\bullet&\bullet&\dots&\bullet&\xrightarrow{\text{IQFT}}\\ &|1\rangle^{\otimes n}&U_a&U_a^2&\dots&U_a^{2^{t-1}}&\end{aligned}\) |
| **Resources** | Gate count \(O((\log N)^3)\); logical qubits \(2\lceil\log N\rceil+O(1)\). |
| **Practical estimate** – 2048‑bit RSA requires ≈ 20 M physical qubits (surface‑code)【9】. |

![](https://upload.wikimedia.org/wikipedia/commons/6/66/Shor%27s_algorithm_circuit.png)  

---  

## 7️⃣ Grover’s Unstructured Search  

- **Oracle** \(O_f\) flips phase of marked state \(|x_0\rangle\).  
- **Diffusion operator** \(D=2|\psi\rangle\langle\psi|-I\) (inversion about the mean).  
- **Grover iterate** \(G=DO_f\).  
- **Iterations** \(k\approx\frac{\pi}{4}\sqrt{N}\) → success \(>0.99\).  
- **Complexity** Query \(O(\sqrt N)\) (optimal); depth \(O(\sqrt N\log N)\).  

![](https://upload.wikimedia.org/wikipedia/commons/4/49/Grover_algorithm_circuit.png)  

---  

## 8️⃣ Quantum Chemistry & Linear‑Algebra  

### 8.1 Variational Quantum Eigensolver (VQE)  
- **Goal**: Minimise \(E(\theta)=\langle\psi(\theta)|H|\psi(\theta)\rangle\).  
- **Ansatz** – UCCSD or hardware‑efficient ladders.  
- **Hybrid loop** – Classical optimiser updates \(\theta\); quantum device measures Pauli expectations.  

### 8.2 HHL – Solving Linear Systems  
- **Problem**: Prepare \(|x\rangle\propto A^{-1}|b\rangle\).  
- **Cost** \(O(\kappa^{2}\log N\,\epsilon^{-1})\) (condition number \(\kappa\)).  
- **Core sub‑routines** – QPE on \(e^{iAt}\), controlled rotations, uncomputation.  

---  

## 9️⃣ Quantum Optimisation & Machine Learning  

### 9.1 QAOA (Quantum Approximate Optimisation Algorithm)  
- **Ansatz** \(|\psi(\boldsymbol\gamma,\boldsymbol\beta)\rangle=\prod_{p=1}^{P}e^{-i\beta_p B}e^{-i\gamma_p C}|+\rangle^{\otimes n}\)  
- **Cost Hamiltonian** \(C\) encodes problem (e.g. Max‑Cut).  
- **Mixing Hamiltonian** \(B=\sum_j X_j\).  
- **Classical optimiser** tunes \(\gamma,\beta\) to maximise \(\langle C\rangle\).  

### 9.2 Quantum Kernel Methods  
- **Feature map** \(|\phi(x)\rangle = U_\Phi(x)|0\rangle^{\otimes n}\)  
- **Kernel** \(K(x,x') = |\langle\phi(x)|\phi(x')\rangle|^{2}\) (Eq. 3)  
- **Training** – Classical SVM uses quantum‑computed kernel matrix.  

![](https://upload.wikimedia.org/wikipedia/commons/1/16/QAOA_circuit.png)  

---  

## 🔟 Synthesis & Outlook  

| Resource | Primitive | Representative Algorithm | Typical Domain |
|----------|-----------|--------------------------|----------------|
| **Interference** | Phase‑kick‑back + QFT | Shor (factoring, DL) | Cryptanalysis, simulation |
| **Amplitude amplification** | Grover diffusion | Grover search | Database, symmetric‑cipher analysis |
| **Variational hybrid** | Parameterised circuits + optimiser | VQE, QAOA, quantum kernels | Chemistry, optimisation, ML |
| **Quantum linear algebra** | QPE + controlled rotations | HHL | PDE solving, ML subroutines |
| **Fault‑tolerant scaling** | Surface‑code + magic‑state distillation | All FTQC algorithms | Long‑term scalable quantum computing |

**Take‑away** – Master the **small set of primitives** (QFT, controlled‑unitaries, reflections) and combine them with problem‑specific structure (periodicity, sparsity, locality) to craft new quantum algorithms for emerging fields (Monte‑Carlo, finance optimisation, quantum‑native RL).  

---  

## 📚 References  

1. Shor, P. W. *Polynomial‑Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer.* SIAM J. Comput. 26, 1484–1509 (1997).  
2. Grover, L. K. *A fast quantum mechanical algorithm for database search.* Phys. Rev. Lett. 79, 325–328 (1997).  
3. Nielsen, M. A., & Chuang, I. L. *Quantum Computation and Quantum Information* (10th ed., 2020), §10.5.  
4. Deutsch, D. *Quantum theory, the Church‑Turing principle and the universal quantum computer.* Proc. R. Soc. A 400, 97–117 (1985).  
5. Jozsa, R. *Quantum algorithms and the Fourier transform.* Proc. R. Soc. A 449, 567–579 (1995).  
6. Simon, D. R. *On the power of quantum computation.* Proc. 35th FOCS (1994).  
7. Kitaev, A. Y. *Quantum measurements and the Abelian stabilizer problem.* arXiv:quant‑ph/9508027 (1995).  
8. Brassard, G., et al. *Quantum Amplitude Amplification and Estimation.* (2002).  
9. Gidney, C., & Ekerå, M. *How to factor 2048‑bit RSA integers in 8 h using 20 M noisy qubits.* Quantum 5, 507 (2021).  
10. NIST PQC Standardisation – https://csrc.nist.gov/Projects/post-quantum-cryptography  
11. Peruzzo, A. et al. *A variational eigenvalue solver on a photonic quantum processor.* Nat. Chem. 6, 842–846 (2014).  
12. O’Malley, D. J. et al. *Quantum computational chemistry.* Rev. Mod. Phys. 92, 015003 (2020).  
13. Harrow, A. W., Hassidim, A., & Lloyd, S. *Quantum algorithm for linear systems of equations.* Phys. Rev. Lett. 103, 150502 (2009).  
14. Farhi, E., Goldstone, J., & Gutmann, S. *A Quantum Approximate Optimization Algorithm.* arXiv:1411.4028 (2014).  
15. Havlíček, V. et al. *Supervised learning with quantum‑enhanced feature spaces.* Nature 567, 209‑212 (2019).  
16. Preskill, J. *Quantum Computing in the NISQ era and beyond.* Quantum 2, 79 (2018).  

---  

*The slides are ready for import into any MARP‑compatible presentation tool.*

---

---  
marp: true  
paginate: true  
theme: default  
class: lead  

# Module 4 – Error‑Correction, Fault‑Tolerance, & Quantum‑Machine‑Learning  
*Foundations of Quantum Computing*  

---  

## Why Protect Quantum Information?  

- **Classical bits** → copy, majority‑vote, refresh – no cost.  
- **Qubits** → **no‑cloning** (Wootters & Zurek, 1982).  
- **Errors**: discrete flips vs. **continuous rotations** on the Bloch sphere.  
- **Measurement** collapses the state → back‑action.  

<img src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Quantum_no-cloning_theorem.png" style="float:right; width:35%; margin-left:1em;" alt="No‑cloning illustration">

*Historical note (1995‑96)* – Shor’s fault‑tolerant paper + Steane’s [[7,1,3]] CSS code showed that a handful of physical qubits can protect a logical qubit against any single‑qubit error.

---  

## The Quantum Error‑Correction Paradigm  

1. **Encoding** – map \(|\psi\rangle_L = \alpha|0_L\rangle+\beta|1_L\rangle\) into an **entangled subspace** of \(n\) physical qubits.  
2. **Stabilizer generators** \(\{S_i\}\subset\mathcal{P}_n\) define the codespace (+1 eigenspace).  
3. **Syndrome measurement** – measure each \(S_i\) **without** collapsing logical info → syndrome \(\mathbf{s}\in\{0,1\}^m\).  
4. **Recovery** – classical lookup \(\mathbf{s}\rightarrow R(\mathbf{s})\in\{I,X,Y,Z\}^n\); apply \(R\).  
5. **Fault‑tolerance** – gates must not propagate >1 error per block (e.g. transversal gates).  

> **Knill–Laflamme condition**  
> \[
> \langle i_L|E_a^\dagger E_b|j_L\rangle
> = C_{ab}\,\delta_{ij},\quad\forall\,E_{a,b}\in\mathcal{E}
> \]  

---  

## Canonical Codes (quick reference)  

| Code | Physical qubits \(n\) | Logical qubits \(k\) | Distance \(d\) | Highlight |
|------|----------------------|----------------------|----------------|-----------|
| 3‑qubit **bit‑flip** | 3 | 1 | 1 | Corrects a single \(X\). |
| 3‑qubit **phase‑flip** | 3 | 1 | 1 | Corrects a single \(Z\). |
| **Shor** \([[9,1,3]]\) | 9 | 1 | 3 | Concatenated bit‑ & phase‑flip. |
| **Steane** \([[7,1,3]]\) | 7 | 1 | 3 | CSS from Hamming \([7,4,3]\); transversal Clifford. |
| Surface / Toric \([[d^2,1,d]]\) | \(\approx d^2\) | 1 | \(d\) | Nearest‑neighbour stabilizers, ~1 % threshold. |
| Golay \([[23,1,7]]\) | 23 | 1 | 7 | Historic low‑rate code. |

---  

## 3‑Qubit Bit‑Flip Code (recap)  

- **Encoding**: \(|0\rangle\!\to\!|000\rangle,\;|1\rangle\!\to\!|111\rangle\)  
- **Stabilizers**: \(S_1=Z_1Z_2,\;S_2=Z_2Z_3\)  

| Syndrome \((s_1,s_2)\) | Error | Recovery |
|------------------------|-------|----------|
| (0,0) | none | \(I\) |
| (1,0) | \(X_1\) | \(X_1\) |
| (0,1) | \(X_3\) | \(X_3\) |
| (1,1) | \(X_2\) | \(X_2\) |

Failure probability \(P_{\text{fail}}\approx 3p^2\) → **quadratic suppression**.

---  

## Steane \([[7,1,3]]\) Stabilizers  

\[
\begin{aligned}
S_1 &= X X X X I I I,\quad &S_4 &= Z Z Z Z I I I,\\
S_2 &= X X I I X X I,\quad &S_5 &= Z Z I I Z Z I,\\
S_3 &= X I X I X I X,\quad &S_6 &= Z I Z I Z I Z.
\end{aligned}
\]  

- Defines a 2‑dimensional codespace (one logical qubit).  
- **All Clifford gates are transversal** (e.g., logical Hadamard = \(H^{\otimes 7}\)).  

---  

## Fault‑Tolerant Quantum Computation  

| Concept | How it works |
|---------|--------------|
| **Transversal gate** | Same single‑qubit gate on each block → errors never spread inside a block. |
| **Magic‑state distillation** | Purify noisy \(|T\rangle\) ancilla → teleport logical \(T\) gate. |
| **Syndrome extraction** | Ancilla \(|+\rangle\), controlled‑Pauli, measure ancilla → syndrome without logical collapse. |
| **Fault‑tolerant measurement** | Measure each physical qubit, then majority‑vote (or use cat‑states). |
| **Concatenated codes** | Encode each physical qubit of a code with another code recursively. |

> **Threshold theorem** (Aharonov & Ben‑Or, 1997)  
> If physical error rate \(p < p_{\text{th}}\) (≈ \(10^{-2}\) for surface, \(10^{-4}\) for concatenated Steane), arbitrarily long FT computation is possible.  

Logical error after \(L\) concatenation levels:  

\[
p_{\text{logical}} \approx \left(\frac{p}{p_{\text{th}}}\right)^{2^{L}} .
\]  

---  

## Quantum Machine Learning (NISQ Frontier)  

| Paradigm | Core idea | Example |
|----------|-----------|---------|
| **Variational Quantum Algorithms** | Parameterized circuit + classical optimizer | VQE, QAOA |
| **Quantum Kernels** | Overlap \(|\langle\phi(x)|\phi(x')\rangle|^2\) as kernel | Havlíček *et al.*, 2019 |
| **Quantum Neural Networks** | Stacked PQCs with measurement‑based activations | Schuld *et al.*, 2021 |
| **Hybrid Classical‑Quantum** | Classical pre‑/post‑processing + quantum subroutine | QCNN for phase‑recognition |

### Barren‑Plateau Phenomenon  

For deep random PQCs, gradient variance scales as  

\[
\operatorname{Var}\big[\partial_{\theta_i}C(\boldsymbol{\theta})\big] \in \mathcal{O}\!\big(2^{-n}\big),
\]  

making optimization intractable unless the ansatz is **local**, **layer‑wise**, or **problem‑aware**.

---  

## Pseudocode: Generic Stabilizer QEC Cycle  

```python
def qec_cycle(state, stabilizers, ancilla):
    """
    1️⃣ Prepare ancilla |0>^m (already zeroed)
    2️⃣ For each stabilizer S_i:
         – Decompose into X/Z Paulis.
         – Apply controlled‑Pauli from data → ancilla[i].
    3️⃣ Measure ancilla → syndrome s (list of 0/1).
    4️⃣ Lookup recovery R(s) from a pre‑computed table.
    5️⃣ Apply R to data qubits.
    """
    for i, S in enumerate(stabilizers):
        for qubit, pauli in S:               # S = [(q, 'X'), …]
            if pauli == 'X':
                CNOT(data[qubit], ancilla[i])
            elif pauli == 'Z':
                CZ(data[qubit], ancilla[i])
    syndrome = [measure(a) for a in ancilla]   # mid‑circuit Z‑measure
    recovery = lookup_table[tuple(syndrome)]
    for q, op in recovery:
        if   op == 'X': X(q)
        elif op == 'Z': Z(q)
        elif op == 'Y': Y(q)
    return state
```

---  

## Pseudocode: Variational Quantum Eigensolver (VQE)  

```python
def VQE(H, ansatz, optimizer, shots=8192):
    """
    H = [(coeff, pauli_string), …]   # Hamiltonian decomposition
    ansatz(theta) → quantum circuit preparing |ψ(θ)>
    optimizer – classical routine (COBYLA, Adam …)
    """
    def cost(theta):
        psi = ansatz(theta)
        E = 0.0
        for coeff, pauli in H:
            exp = measure_expectation(psi, pauli, shots)
            E += coeff * exp
        return E

    theta_opt = optimizer(cost, theta0=random_initial())
    return theta_opt, cost(theta_opt)
```

---  

## Quantum Kernel via SWAP‑Test  

```python
def quantum_kernel(x, x_prime, feature_map, shots=4096):
    phi_x  = feature_map(x)      # |φ(x)>
    phi_xp = feature_map(x_prime)
    anc = |0⟩
    H(anc)
    controlled_swap(anc, phi_x, phi_xp)   # multi‑qubit CSWAP
    H(anc)
    p0 = measure(anc, shots) / shots      # prob. ancilla = 0
    return 2 * p0 - 1                      # = |⟨φ(x)|φ(x')⟩|²
```

---  

## Resource Estimates: Fault‑Tolerant Shor (RSA‑2048)  

| Quantity | Approx. value | Source |
|----------|----------------|--------|
| Logical qubits (modular exp.) | ~ 4 000 | Gidney & Ekerå 2021 |
| Physical qubits (surface, \(p_{\text{th}}≈10^{-2}\)) | 2 × 10⁷ | idem |
| T‑gate count | \(≈10^{11}\) | idem |
| Total runtime (1 µs logical gate) | ≈ 8 h | idem |

*Take‑away*: Fully fault‑tolerant algorithms demand **millions** of physical qubits; NISQ‑level VQAs remain the only practical route today.

---  

## Connecting the Dots  

1. **QEC** provides the *reliable substrate* for logical qubits.  
2. **Fault‑tolerance** is the *software engineering discipline* that keeps errors from cascading.  
3. **QML** lives in the *NISQ regime*—we often **mitigate** rather than fully correct errors (zero‑noise extrapolation, readout mitigation). Understanding QEC informs where a VQA’s output can be trusted.  

---  

## Suggested Homework  

1. **Bit‑flip code** – implement on Qiskit simulator; plot logical error vs. physical error \(p\).  
2. **Surface‑code distance‑3** – simulate syndrome extraction; verify unique syndromes for single‑qubit Pauli errors.  
3. **VQC for binary Iris classification** – train with/without readout error mitigation; compare accuracy curves.  

---  

## References  

1. P. W. Shor, *Fault‑tolerant quantum computation*, **Proc. RSA** 1996. https://doi.org/10.1103/PhysRevA.52.2494  
2. A. Steane, *Error correcting codes in quantum theory*, **Phys. Rev. Lett.** 1996. https://doi.org/10.1103/PhysRevLett.77.793  
3. M. A. Nielsen & I. L. Chuang, *Quantum Computation and Quantum Information* (10th ed., 2023). https://doi.org/10.1017/CBO9780511976667  
4. J. Preskill, *Quantum Computing in the NISQ era and beyond* (Caltech notes). https://theory.berkeley.edu/~preskill/ph219/  
5. S. Bravyi & A. Kitaev, *Universal quantum computation with ideal Clifford gates and noisy ancillas*, **Phys. Rev. A** 2005. https://doi.org/10.1103/PhysRevA.71.022316  
6. D. McClean *et al.*, *Barren plateaus in quantum neural network training landscapes*, **Nat. Commun.** 2021. https://doi.org/10.1038/s41467-021-22202-0  
7. V. Havlíček *et al.*, *Supervised learning with quantum‑enhanced feature spaces*, **Nature** 2019. https://doi.org/10.1038/s41586-019-0980-2  
8. S. Gidney & M. Ekerå, *How to factor 2048‑bit RSA with 20 million physical qubits*, **Quantum** 2021. https://doi.org/10.22331/q-2021-04-14-588  
9. Wikipedia: *Quantum error correction* – overview & stabilizer formalism. https://en.wikipedia.org/wiki/Quantum_error_correction  
10. Wikipedia: *Steane code* – CSS construction & stabilizers. https://en.wikipedia.org/wiki/Steane_code

---

---  
# Module 5 – HPC Integration & Quantum‑Classical Hybrids  
*Foundations of Quantum Computing*  

![](https://upload.wikimedia.org/wikipedia/commons/5/5f/Hybrid_computer.svg)  

---  
# 1️⃣ Why Quantum Needs Classical Super‑Computers  

- Quantum advantage relies on **exponential state‑space** ( \(2^{n}\) ) vs. classical scaling.  
- Classical HPC provides:  
  - **Pre‑/post‑processing** (data movement, I/O, checkpointing)  
  - **Large‑scale simulation** for algorithm prototyping  
  - **Resource‑estimation & error‑correction scheduling**  
- History → Classical co‑processors → modern **quantum co‑processor** (mid‑90s proposal, today’s hybrid APIs).  

---  
# 2️⃣ HPC Landscape (2024)  

| Metric | Value | Example |
|--------|------|--------|
| Peak FLOP/s | ≈ 1 exaflop (10¹⁸) | Frontier, Fugaku, Aurora |
| Memory / node | 1–2 TiB DDR5 | Cray EX, HPE Shasta |
| Interconnect | HDR InfiniBand (200 Gb/s) | Mellanox HDR |
| Power / rack | ≈ 20 MW | 2 MW per peta‑node |

---  
# 3️⃣ Quantum Co‑Processor Model  

```
+-------------------+   +-------------------+   +-------------------+
| Classical Host    | → | QPU Control HW    | → | Cryogenic QPU    |
| (CPU+GPU+RAM)     | ← | (DAC/ADC, FPGAs)  | ← | (Superconducting)|
+-------------------+   +-------------------+   +-------------------+
```  

Software stack (bottom → top):  

1. **Device drivers / pulse control** (OpenPulse)  
2. **Quantum compilation** (transpilation, routing)  
3. **Hybrid job orchestration** (Qiskit Runtime, Braket Hybrid‑Jobs)  
4. **Workload‑manager integration** (SLURM/PBS as *accelerator* resource)  

---  
# 4️⃣ Benchmarking the Hybrid Stack  

| Benchmark | Classical Metric | Quantum Metric | Take‑away |
|----------|----------------|----------------|-----------|
| HPL (Linpack) | FLOP/s | – | Pure CPU/GPU speed |
| Quantum Volume | – | 2ⁿ·d | Device‑level capability |
| RCS (Random‑Circuit Sampling) | GPU circuit generation time | QPU sampling time (Sycamore) | First quantum‑supremacy |
| Hybrid‑VQE TtS | Exponential diagonalization | Polynomial variational loop | NISQ speed‑up for chemistry |

---  
# 5️⃣ Exact State‑Vector Simulation  

- State \(|ψ⟩ = Σ_{i=0}^{2^{n}-1} α_i|i⟩\) → **16 × 2ⁿ bytes** (double‑precision complex).  
- 30 qubits ≈ 32 GiB (single node) → 40 qubits ≈ 32 TiB (needs distributed memory).  

![](https://upload.wikimedia.org/wikipedia/commons/6/6b/Quantum_state_vector.png)  

---  
# 6️⃣ Tensor‑Network Simulations  

- **Matrix Product States (MPS)**  
  \[
  |\psi⟩ = Σ_{i_1…i_n} A^{[1]i_1} A^{[2]i_2} … A^{[n]i_n}|i_1…i_n⟩
  \]  
- Bond dimension \(\chi\) → entanglement \(S≈\logχ\).  
- Two‑qubit gate cost \(O(χ³)\); 2‑D PEPS contraction \(O(χ^{10})\).  
- Classic result: 56‑qubit Sycamore circuit simulated with tensor nets (≈ 0.5 M core‑hours).  

---  
# 7️⃣ Distributed Simulation Frameworks  

- **Qiskit‑Aer (MPI + GPU)** – full‑state & Kraus‑operator noise.  
- **Microsoft Quantum Simulator** – Azure Batch full‑state.  
- **cuQuantum / CUP‑SVD** – NVIDIA GPU‑accelerated tensor‑network contraction.  

*Provides a “sandbox” to prototype algorithms up to 30‑40 qubits before hardware is available.*  

---  
# 8️⃣ Parallel Quantum Algorithms  

## Distributed Grover Search  
- Data split across **P** nodes → local Grover √(N/P) iterations.  
- Final OR‑reduce needs only **log P** communication.  

## Parallel Shor’s Modular Exponentiation  
- Partition exponent bits across QPUs / classical cores.  
- MPI‑style *all‑to‑all* routing of qubits via future quantum interconnects.  

---  
# 9️⃣ Quantum Communication & Networking  

**BB84 QKD** – security from no‑cloning & Holevo bound.  
**Quantum repeaters** (Duan‑Lukin‑Cirac‑Zoller) → entanglement swapping → > 1000 km scaling.  

Milestones:  

- **Micius satellite** – 1200 km QKD (2017).  
- **Quantum‑Internet‑Alliance** roadmap → continental network by 2030.  

---  
# 🔟 Fault‑Tolerant Resource Estimation  

- Surface‑code distance **d** → logical error ≈ 0.1 pₚₕᵧˢ⁽ᵈ⁺¹⁾⁄₂.  
- For **pₚₕᵧ = 10⁻³**, need **d ≈ 27** → ~730 physical qubits per logical qubit.  

**Factoring a 2048‑bit RSA** (Gidney & Ekerå 2021)  

| Metric | Estimate |
|--------|----------|
| Logical qubits | 4 200 |
| Physical qubits (d = 27) | ≈ 20 M |
| T‑gate count | 1.3 × 10¹² |
| Wall‑clock time (1 µs cycle) | ~1 hour |

---  
# 1️⃣1️⃣ Quantum Linear‑Algebra Primitives  

**HHL** – solves \(A\mathbf{x}= \mathbf{b}\) in  
\(\tilde O(\kappa^{2}s^{2}\log N/ε)\).  

**QSVT** – polynomial transformation of block‑encoded matrices:  

\[
U_{\text{QSVT}} = \prod_{k=1}^{L}
\big(e^{iφ_k σ_z}(2Π\!-\!I)e^{-iφ_k σ_z}\big)
\]  

Enables optimal implementations of matrix inversion, exponentiation, and more.  

---  
# 1️⃣2️⃣ Scientific Applications  

| Domain | Problem | Quantum Approach | Status |
|--------|--------|------------------|--------|
| Physics | Lattice gauge dynamics | Trotterized Hamiltonian sim + QPE | 4‑5 qubit demos |
| Chemistry | Ground‑state energies | VQE (UCCSD) + error mitigation | 10‑qubit NISQ runs |
| Materials | Band structures | QPE on second‑quantized Hamiltonian | Tensor‑network prototypes |
| Finance | Portfolio max‑cut | QAOA (p = 3‑4) | IBM‑Q 27‑qubit runs |
| ML | Kernel ridge regression | Quantum kernel eval + classical solver | ≤ 8 qubits, early stage |

---  
# 1️⃣3️⃣ Roadmap & Ethics  

**Timeline**  

| Era | Milestones |
|-----|------------|
| NISQ (2024‑2029) | > 100‑qubit noisy devices, routine VQAs |
| Noisy FT (2029‑2035) | Surface‑code logical qubits < 10⁻⁴ error, small‑scale Shor |
| Full FT (2035‑2045) | > 10⁶ logical qubits, quantum‑accelerated HPC workloads |

**Ethical considerations**  

- Immediate **cryptographic disruption** → migration to NIST PQC.  
- **Dual‑use** risk (nuclear, advanced materials).  
- **Access equity** – cloud services vs. centralized hardware control.  

---  
# 1️⃣4️⃣ Building Your Research Proposal  

1. Identify a **quantum‑ready sub‑problem** (e.g., sparse linear system in CFD).  
2. Quantify classical bottleneck (time, memory).  
3. Choose a quantum primitive (HHL, QAOA, VQE).  
4. Run **resource estimator** (Qiskit‑Metal, Q#. ResourceEstimator).  
5. Design a **hybrid workflow**: classical pre‑process → quantum kernel → classical post‑process.  
6. Map to HPC resources (GPU‑tensor‑network sim → cloud QPU).  

---  
# 1️⃣5️⃣ Closing Thought  

> *“What I cannot create, I do not understand.”* – R. Feynman  

Quantum computers are **extensions of HPC**, not replacements. Mastering hybrid algorithms, simulation techniques, and fault‑tolerant budgeting equips you to drive the next wave of scientific breakthroughs.  

---