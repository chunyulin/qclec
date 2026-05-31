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