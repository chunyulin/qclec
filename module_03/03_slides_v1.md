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