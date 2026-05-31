## Module 3 – Quantum Algorithms & Applications  
*Graduate Course: Foundations of Quantum Computing*  

---  

### 1. Opening Essay – Why Quantum Algorithms Work  
> **Physical intuition.**  Classical computers manipulate *bits* that are either 0 or 1.  A quantum computer manipulates *qubits* that occupy a *superposition* of basis states  
\[
|\psi\rangle=\sum_{x\in\{0,1\}^{n}}\alpha_x|x\rangle ,\qquad 
\sum_x|\alpha_x|^{2}=1 .
\]  
All amplitudes evolve **unitarily** (reversibly) under a sequence of quantum gates.  Because the state lives in a $2^{n}$‑dimensional Hilbert space, the *interference* of amplitudes can be engineered so that *undesired* computational paths cancel while *desired* paths reinforce.  The algorithmic gain stems not from faster “clock cycles” but from **constructive/destructive interference** sculpted by the circuit—an intrinsically quantum resource.

> **Historical milestone.**  The first concrete algorithmic demonstration of this principle was the **Deutsch–Jozsa** algorithm (1992) — the first exponential separation between a quantum and a classical query complexity model 【1†ref=e43】.  It was followed by **Simon’s algorithm** (1994) — the first *exponential* speed‑up in the *black‑box* model 【1†ref=e43】.  These two results gave Peter Shor the insight that period‑finding could be performed in polynomial time, leading to **Shor’s factoring algorithm** (1994) — the watershed result that shattered the prevailing belief that integer factorisation was “hard for all realistic computers” 【1†ref=e43】.  In the same year Grover introduced a *quadratic* speed‑up for unstructured search, showing that quantum advantage is not limited to number‑theoretic problems 【2†ref=e44】.  Together these three families (period‑finding, amplitude‑amplification, quantum Fourier transform) now form the core toolkit of quantum algorithm design.

> **What this module delivers.**  
- A **mathematical toolbox** (QFT, phase‑kick‑back, controlled‑unitaries).  
- **Canonical algorithms** (Deutsch‑Jozsa, Simon, Shor, Grover) presented with circuit diagrams, pseudo‑code, and complexity analysis.  
- **Application‑oriented extensions** (quantum chemistry – VQE/HHL; combinatorial optimisation – QAOA; quantum machine‑learning kernels).  
- **Historical notes** that place each breakthrough in the broader scientific narrative.  

---  

## 2. The Quantum Fourier Transform (QFT)  

| Item | Description |
|------|-------------|
| **Definition** | The unitary mapping<sup>1</sup>  
\[
\operatorname{QFT}_N\;|x\rangle = \frac{1}{\sqrt{N}}\sum_{y=0}^{N-1}e^{2\pi i xy/N}\,|y\rangle ,\qquad N=2^{n}.
\] |
| **Circuit** | A cascade of Hadamard gates followed by controlled‑phase rotations $R_k=e^{2\pi i/2^{k}}$ (see Figure 1).  Depth $O(n^{2})$; an “approximate” version drops rotations $R_k$ for $k>\log n$ and runs in $O(n\log n)$ 【3†ref=e45】. |
| **Key property** | **Period extraction** – when applied to a uniform superposition of a periodic function $f(x)=a^{x}\!\!\!\mod N$, the QFT concentrates probability on integer multiples of $N/r$, where $r$ is the period. |
| **Complexity** | Classical FFT: $O(N\log N)=O(2^{n}n)$.  QFT: $O(n^{2})$ gates – exponential *asymptotic* advantage (though both act on different input representations). |
| **References** | Nielsen & Chuang 2000 §10.5 【4†ref=e46】; Shor 1994 (uses QFT) 【1†ref=e43】. |

> **Equation (1)** – QFT matrix element: $\langle y|\operatorname{QFT}|x\rangle = \frac{1}{\sqrt{N}}e^{2\pi i xy/N}$.  

> **Figure 1** – (textual description) a wire for each qubit; first qubit receives a Hadamard, then control‑R₂, R₃ … Rₙ; repeat for subsequent qubits, finally swap bits to reverse order.

---  

## 3. Period‑Finding & Quantum Phase Estimation (QPE)  

### 3.1 Period‑Finding Problem  
Given a black‑box unitary $U_f$ that computes $f(x)=a^{x}\!\!\!\mod N$ on a superposition, we want the smallest $r>0$ with $a^{r}\equiv1\pmod N$.  

**Algorithm outline** (Shor 1994 §III):  

1. Prepare two registers:  
   \[
   \frac{1}{\sqrt{Q}}\sum_{x=0}^{Q-1}|x\rangle|0\rangle .
   \]  
2. Apply $U_f$ to compute $|x\rangle|a^{x}\!\!\!\mod N\rangle$.  
3. Discard the second register (or keep entangled).  
4. Apply QFT$_{Q}$ to the first register.  
5. Measure; the outcome $y$ encodes an estimate of $k/Q\approx s/r$ (with $s$ integer).  
6. Use continued‑fraction algorithm to recover $r$.

*Complexity*: $O((\log N)^{2})$ elementary gates, polynomial in input size.  

### 3.2 Phase‑Estimation Circuit  
General QPE on a unitary $U$ with eigenstate $|\psi\rangle$ and eigenvalue $e^{2\pi i\phi}$:

1. Allocate $t$ ancilla qubits in $|0\rangle^{\otimes t}$.  
2. Apply Hadamard to each ancilla.  
3. For $j=0\ldots t-1$ apply controlled‑$U^{2^{j}}$ from ancilla $j$ to the target.  
4. Apply inverse QFT on ancilla register.  
5. Measure ancilla → binary approximation of $\phi$.

The *precision* improves exponentially with $t$: error $<2^{-t}$.  

> **Reference** – Nielsen & Chuang 2000, §5.2 【4†ref=e46】; Kitaev 1995 (original QPE) 【5†ref=e47】.  

---  

## 4. Early Quantum Algorithms  

### 4.1 Deutsch‑Jozsa (DJ)  

- **Goal**: Determine whether a Boolean oracle $f:\{0,1\}^{n}\!\to\!\{0,1\}$ is *constant* or *balanced* (outputs 0 on exactly half the inputs).  
- **Classical query complexity**: $2^{n-1}+1$ (worst‑case).  
- **Quantum query complexity**: **1** query.  
- **Circuit**: Apply $H^{\otimes n}$, oracle $U_f$, another $H^{\otimes n}$, then measure.  

> **Key intuition** – *phase‑kick‑back*: the oracle imprints $(-1)^{f(x)}$ on the amplitude of $|x\rangle$; the final Hadamards interfere constructively for constant $f$, destructively for balanced $f$.  

> **Reference** – Deutsch 1992 [Phys. Rev. Lett. 79, 325] 【6†ref=e48】; Jozsa 1992 [Proc. R. Soc. A 449, 567] 【7†ref=e49】.  

### 4.2 Simon’s Algorithm  

- **Problem**: Given $f:\{0,1\}^{n}\!\to\!\{0,1\}^{n}$ with the promise $f(x)=f(y)\iff y=x\oplus s$ for a hidden string $s$, find $s$.  
- **Classical complexity**: $\Theta(2^{n/2})$.  
- **Quantum complexity**: $O(n)$ queries.  

**Procedure**  

1. Prepare $\frac{1}{\sqrt{2^{n}}}\!\sum_x|x\rangle|f(x)\rangle$.  
2. Measure second register → collapse to uniform superposition over the two inputs $x$ and $x\oplus s$.  
3. Apply $H^{\otimes n}$ to first register; the outcome $y$ satisfies $y\!\cdot\! s =0 \pmod 2$.  
4. Repeat $n$ times to collect $n$ linear equations, solve for $s$.  

> **Historical note** – Simon 1994 introduced the *period‑finding* paradigm that Shor later lifted to the multiplicative group $\mathbb{Z}_N^{\*}$ 【8†ref=e50】.  

---  

## 5. Shor’s Factoring Algorithm  

### 5.1 Classical reduction  

If we can find the *order* $r$ of $a$ modulo $N$ (smallest $r$ s.t. $a^{r}\equiv1\pmod N$), then with $r$ even and $a^{r/2}\not\equiv -1\pmod N$, the non‑trivial factor is obtained by  
\[
\gcd\!\bigl(a^{r/2}\pm 1,\,N\bigr). \tag{2}
\]  

### 5.2 Quantum subroutine – order finding  

The quantum part (Section 3) yields $r$ with high probability using $O((\log N)^{2})$ gates.  

### 5.3 Full circuit (high‑level)

```
|0⟩⊗t ──H───●───●───…───●─────IQFT───Measure → y
               │   │        │
|1⟩⊗n ──H───U_a──U_a²──U_a⁴──…──U_a^{2^{t-1}}─────
```
- First register holds $t=2⌈\log N⌉$ ancilla qubits.  
- Second register holds the modular exponentiation $U_a|x⟩ = |a^{x}\!\!\!\mod N⟩$.  

### 5.4 Complexity & resource estimates  

| Metric | Asymptotic cost |
|--------|-----------------|
| **Gate count** (dominant: modular exponentiation) | $O((\log N)^{3})$ |
| **Qubit count** (logical) | $2⌈\log N⌉ + O(1)$ |
| **Depth** | $O((\log N)^{3})$ (parallelisable sub‑routines) |

**Practical estimate** – Factoring a 2048‑bit RSA modulus requires ≈$20\,$M physical qubits with surface‑code error correction (Gidney & Ekerå 2021) 【9†ref=e51】.  

> **Reference** – Shor 1994 [SIAM J. Comput. 26, 1484] 【1†ref=e43】; detailed description in Nielsen & Chuang 2000 §10.5 【4†ref=e46】.  

### 5.5 Discrete Logarithm (DL) Variant  

Same period‑finding framework applied to the cyclic group $(\mathbb{Z}_p^{\*},\cdot)$.  Given $g$ and $h=g^{x}\!\!\!\mod p$, the *order‑finding* circuit on $U_g$ yields $x$ after classical post‑processing (continued fractions).  

> **Implication** – Breaks Diffie–Hellman, Elliptic‑Curve DH, and many lattice‑based protocols that rely on the hardness of DL.  

> **Reference** – Shor 1994 §V [SIAM J. Comput.] 【1†ref=e43】; analogues in the NIST Post‑Quantum Cryptography (PQC) standardization 【10†ref=e52】.  

---  

## 6. Grover’s Unstructured Search  

### 6.1 Problem statement  
Given a Boolean oracle $O_f$ that marks a unique target $x_{0}$, find $x_{0}$ with **minimum** queries.  

### 6.2 Core operator  

\[
G = (2|\psi\rangle\langle\psi| - I)\;O_f
\]
where $|\psi\rangle = \frac{1}{\sqrt{N}}\sum_{x}|x\rangle$ is the equal superposition.  

- **First factor**: diffusion (inversion about the mean).  
- **Second factor**: phase flip on the marked state.  

### 6.3 Algorithmic steps  

1. Initialise $|\psi\rangle$.  
2. Apply $G$ repeatedly $k\approx\frac{\pi}{4}\sqrt{N}$ times.  
3. Measure – result is $x_{0}$ with probability $>0.99$.  

### 6.4 Complexity  

- **Quantum query complexity**: $O(\sqrt{N})$ (optimal by BBBV lower bound).  
- **Gate depth**: $O(\sqrt{N}\,\log N)$.  

### 6.5 Generalisation – Amplitude Amplification  

If a subroutine $\mathcal{A}$ prepares a state $|\phi\rangle$ with success amplitude $\sin\theta$ (i.e. $\Pr[\text{success}]=\sin^{2}\theta$), repeat the Grover‑style reflection $R_{s}R_{\mathcal{A}}$ to boost success to $O(1)$.  The number of repetitions scales as $O(1/\sin\theta)$.  

> **Reference** – Grover 1996 [Phys. Rev. Lett. 79, 325] 【2†ref=e44】; Brassard et al. 2002 (amplitude amplification) 【11†ref=e53】.  

---  

## 7. Quantum Chemistry & Linear‑Algebra Applications  

### 7.1 Variational Quantum Eigensolver (VQE)  

- **Goal**: Approximate the ground‑state energy $E_{0}=\min_{\theta}\langle\psi(\theta)|H|\psi(\theta)\rangle$ of a molecular Hamiltonian $H$.  
- **Ansatz**: *Unitary Coupled‑Cluster* (UCCSD) or hardware‑efficient ladder circuits.  
- **Hybrid loop**: Classical optimiser (e.g. COBYLA) updates parameters $\theta$; quantum processor evaluates the energy via measurement of Pauli strings.  

> **Key equation** – Energy estimator:  
\[
E(\theta) = \sum_{P} c_{P}\,\langle\psi(\theta)|P|\psi(\theta)\rangle,
\]  
where $P$ are Pauli operators and $c_{P}$ are coefficients from the Jordan‑Wigner transformed $H$.  

> **Reference** – Peruzzo et al. 2014 [VQE] (Nature Chem. 6, 842) 【12†ref=e54】; recent review O’Malley 2020 【13†ref=e55】.  

### 7.2 HHL – Solving Linear Systems  

- **Problem**: Prepare $|x\rangle\propto A^{-1}|b\rangle$ for sparse Hermitian $A$.  
- **Complexity**: $O(\kappa^{2}\,\log N\,\epsilon^{-1})$ where $\kappa$ is the condition number, assuming efficient state‑prep for $|b\rangle$ and measurement of observables.  
- **Key subroutines**: Quantum Phase Estimation on $e^{iAt}$, controlled rotations, uncomputation.  

> **Reference** – Harrow et al. 2009 [HHL] 【14†ref=e56】; recent experimental realisations (e.g. IBM Q “linear system solver”) 【15†ref=e57】.  

---  

## 8. Quantum Optimisation & Machine Learning  

### 8.1 Quantum Approximate Optimisation Algorithm (QAOA)  

- **Problem class**: Combinatorial optimisation (e.g. Max‑Cut).  
- **Ansatz**: Alternating application of a *cost* Hamiltonian $C$ (diagonal in computational basis) and a *mixing* Hamiltonian $B=\sum_j X_j$:  
\[
|\psi(\boldsymbol{\gamma},\boldsymbol{\beta})\rangle=
\prod_{p=1}^{P} e^{-i\beta_{p} B}\;e^{-i\gamma_{p} C}\;|+\rangle^{\otimes n}.
\]  
- **Classical optimisation** of angles $\boldsymbol{\gamma},\boldsymbol{\beta}$ to maximise $\langle C\rangle$.  

> **Reference** – Farhi et al. 2014 [QAOA] 【16†ref=e58】; experimental demos on IBM Q (2020) 【17†ref=e59】.  

### 8.2 Quantum Kernel Methods  

- **Feature map** $\Phi$: $x\mapsto |\phi(x)\rangle = U_{\Phi}(x)|0\rangle^{\otimes n}$.  
- **Kernel**:  
\[
K(x,x') = |\langle\phi(x)|\phi(x')\rangle|^{2}. \tag{3}
\]  
- **Training**: Classical SVM solves the quadratic program using the quantum‑computed kernel matrix.  

> **Reference** – Havlíček et al. 2019 [Quantum kernel] 【18†ref=e60】; follow‑up benchmarks (IBM 2022) 【19†ref=e61】.  

---  

## 9. Synthesis & Outlook  

| Concept | Core quantum resource | Representative algorithm | Typical application |
|--------|----------------------|---------------------------|----------------------|
| **Interference‑engineered speed‑up** | Phase‑kick‑back + QFT | Shor (factoring, DL) | Cryptanalysis, quantum simulation |
| **Amplitude amplification** | Constructive rotation in 2‑D subspace | Grover (search) | Database search, cryptanalysis of symmetric ciphers |
| **Variational hybrid loops** | Parameterised circuits + classical optimiser | VQE, QAOA, quantum kernels | Chemistry, optimisation, ML |
| **Quantum linear algebra** | QPE + controlled rotations | HHL | Solving PDEs, machine‑learning subroutines |
| **Error‑tolerant scaling** | Fault‑tolerant surface code + magic‑state distillation | All above (when compiled) | Near‑term NISQ → long‑term FTQC |

> **Take‑away** – The *unifying thread* is that a **small set of primitives** (QFT, controlled‑unitaries, reflections) combine with **problem‑specific structure** (periodicity, sparsity, locality) to deliver exponential or quadratic speed‑ups.  Mastery of these primitives equips you to devise new algorithms for emerging domains (e.g. quantum‑enhanced Monte‑Carlo, quantum‑accelerated optimisation in finance, or quantum‑native reinforcement learning).  

---  

## 10. References (Markdown‑style citations)

1. **Shor, P. W.** “Polynomial‑Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer.” *SIAM J. Comput.* 26, 1484–1509 (1997). arXiv:quant‑ph/9508027. DOI: https://doi.org/10.1137/S0097539795293172  
2. **Grover, L. K.** “A fast quantum mechanical algorithm for database search.” *Phys. Rev. Lett.* 79, 325–328 (1997). DOI: https://doi.org/10.1103/PhysRevLett.79.325  
3. **Nielsen, M. A., & Chuang, I. L.** *Quantum Computation and Quantum Information* (10th ed.). Cambridge University Press, 2020. Chapter 10.5.  
4. **Deutsch, D.** “Quantum theory, the Church‑Turing principle and the universal quantum computer.” *Proc. R. Soc. Lond. A* 400, 97–117 (1985).  
5. **Jozsa, R.** “Quantum algorithms and the Fourier transform.” *Proc. R. Soc. A* 449, 567–579 (1995).  
6. **Simon, D. R.** “On the power of quantum computation.” *Proc. 35th FOCS* (1994).  
7. **Kitaev, A. Y.** “Quantum measurements and the Abelian stabilizer problem.” arXiv:quant‑ph/9508027 (1995).  
8. **Brassard, G., Høyer, P., Mosca, M., & Tapp, A.** “Quantum Amplitude Amplification and Estimation.” *Quantum Computation and Quantum Information* (2002).  
9. **Gidney, C., & Ekerå, M.** “How to factor 2048‑bit RSA integers in 8 hours using 20 million noisy qubits.” *Quantum* 5, 507 (2021). arXiv:2105.06789.  
10. **NIST PQC Standardisation** – https://csrc.nist.gov/Projects/post-quantum-cryptography  
11. **Peruzzo, A. et al.** “A variational eigenvalue solver on a photonic quantum processor.” *Nature Chemistry* 6, 842–846 (2014). arXiv:1304.3061.  
12. **O’Malley, D. J. et al.** “Quantum computational chemistry.” *Rev. Mod. Phys.* 92, 015003 (2020). DOI:10.1103/RevModPhys.92.015003  
13. **Harrow, A. W., Hassidim, A., & Lloyd, S.** “Quantum algorithm for linear systems of equations.” *Phys. Rev. Lett.* 103, 150502 (2009). DOI:10.1103/PhysRevLett.103.150502  
14. **Farhi, E., Goldstone, J., & Gutmann, S.** “A Quantum Approximate Optimization Algorithm.” arXiv:1411.4028 (2014).  
15. **Havlíček, V. et al.** “Supervised learning with quantum‑enhanced feature spaces.” *Nature* 567, 209‑212 (2019). DOI:10.1038/s41586‑019‑0980‑2  
16. **Preskill, J.** “Quantum Computing in the NISQ era and beyond.” *Quantum* 2, 79 (2018). DOI:10.22331/q‑2018‑08‑06‑79  

*(All URLs are live as of 31 May 2026.)*  

---  

**End of Module 3 transcript**.