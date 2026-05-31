## Module 1 – Foundations: Classical Computation, History, and the Birth of Quantum Physics  
*Graduate Course: Foundations of Quantum Computing*  

*Written in the Feynman spirit – physical intuition first, formalism second.*  

---  

### 1.  Why start with **classical** computation?  

| Concept | Physical intuition | Formal statement |
|---------|-------------------|------------------|
| **Algorithm** | A recipe you could give to a robot: “read a bit, flip it, repeat.” | A finite‑length deterministic program that maps an input string *x* to an output string *y*. |
| **Turing Machine (TM)** | A tape of paper, a read‑write head, a finite set of states – the simplest *universal* robot. | A 7‑tuple \\(M = (Q, \\Sigma, \\Gamma, \\delta, q_0, q_{accept}, q_{reject})\\). |
| **Church–Turing thesis** | Anything you can *effectively* calculate can be simulated by a TM. | No proven theorem; a working hypothesis validated by decades of practice. |
| **Landauer’s principle** | Erasing a bit is like resetting a marble to a known slot – you must dump heat. | Minimum work: \\(W_{erase} = k_B T \ln 2\\). |
| **Complexity classes** | “Easy” problems finish in a time that grows like a low‑degree polynomial of the input size. | \\(P = \\{ \\text{problems solvable in poly‑time on a deterministic TM}\\} \\). |
| **Quantum vs. classical** | If information *is* physical, then the *laws* that govern the substrate (quantum mechanics) will affect the *rules* of computation. | BQP (bounded‑error quantum polynomial time) is the quantum analogue of BPP. |

> **Take‑away:** A computation is a physical process. When the underlying physics changes, the computational *rules* can change dramatically.  

---  

### 2.  Historical arc – from **Babbage** to **Bell**  

| Year | Milestone | Why it matters for quantum computing |
|------|-----------|--------------------------------------|
| **1822** – *Charles Babbage* | Design of the **Analytical Engine** (programmable, universal). | First concrete vision of a *general‑purpose* computing device. |
| **1843** – *Ada Lovelace* | First published algorithm (for the Engine). | Shows that *ideas* can be separated from *hardware*. |
| **1936** – *Alan Turing* | Formal definition of the **Turing Machine** (TM). | Provides the mathematically rigorous notion of *computability*. |
| **1948** – *Claude Shannon* | **Information theory**; bits, entropy \\(H = -\\sum_i p_i\\log_2 p_i\\). | Quantifies *information* as a physical resource. |
| **1950s** – *von Neumann* | Stored‑program architecture (CPU + memory). | The blueprint for every modern classical computer. |
| **1935** – *Einstein, Podolsky, Rosen* | **EPR paradox** (spooky action at a distance). | The first spotlight on **entanglement** as a non‑classical correlation. |
| **1964** – *John Bell* | **Bell’s inequalities**; experimentally testable. | Shows that any *local hidden‑variable* theory is incompatible with nature. |
| **1982** – *Alain Aspect* | First **Bell‐test** with photons (violation observed). | Empirical confirmation that quantum correlations are *real*. |
| **1982** – *Richard Feynman* | Lecture *“Simulating Physics with Computers”* (Int. J. Theor. Phys. 21, 467). | **Motivation**: a classical computer cannot efficiently simulate a quantum system – you need a *quantum* computer. |

*Pedagogical note*:  The narrative is deliberately *chronological* – students see how each advance raises a new *limitation* that later work‑arounds (e.g., Babbage’s mechanical device → Turing’s abstract TM → Feynman’s quantum simulator).  

---  

### 3.  The **quantum** revolution – core physical phenomena  

#### 3.1  Double‑slit experiment  

- **Observation**: Single electrons (or photons) sent one‑by‑one build up an *interference pattern* on a screen.  
- **Interpretation**: Each particle traverses *both* paths simultaneously; the probability amplitudes *add* and *cancel*.  

\[
P(\text{detector }x) = \big| \psi_1(x) + \psi_2(x) \big|^2
\]

#### 3.2  Wave‑particle duality  

- **de Broglie wavelength**: \\(\lambda = h/p\\).  
- Even massive particles exhibit diffraction when their momentum is low enough.  

#### 3.3  Spin and Stern–Gerlach  

- A silver atom’s magnetic moment is quantized: measuring along *z* yields only \\(|\!\uparrow\rangle\\) or \\(|\!\downarrow\rangle\\).  

#### 3.4  Heisenberg uncertainty  

\[
\Delta x\,\Delta p \ge \frac{\hbar}{2}, \qquad 
\Delta E\,\Delta t \ge \frac{\hbar}{2}
\]

- Limits the *simultaneous* knowledge of complementary observables, a resource that quantum algorithms can *exploit* (e.g., phase estimation).  

#### 3.5  Schrödinger equation (deterministic evolution)

\[
i\hbar\frac{\partial}{\partial t}\,|\psi(t)\rangle = \hat H\,|\psi(t)\rangle
\]

- **Unitary** evolution preserves norm; the only *non‑unitary* step is *measurement*.  

#### 3.6  Measurement postulate (probabilistic collapse)

Given a set of orthogonal projectors \\(\{P_m\}\\) with \\(\sum_m P_m = I\\),

\[
p_m = \langle\psi|P_m|\psi\rangle, \qquad 
|\psi\rangle \xrightarrow{\text{measure } m} \frac{P_m|\psi\rangle}{\sqrt{p_m}}
\]

---  

### 4.  **Superposition** and **Entanglement** – the computational resources  

| Resource | Formal definition | Physical picture | Example |
|----------|-------------------|------------------|---------|
| **Superposition** | \\(|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \; |\alpha|^2+|\beta|^2=1\\) | A *single* qubit lives simultaneously on a *Bloch sphere* | Hadamard gate: \\(H|0\rangle = \tfrac{|0\rangle+|1\rangle}{\sqrt2}\\) |
| **Entanglement** | \\(|\Phi^+\rangle = \tfrac{|00\rangle+|11\rangle}{\sqrt2}\\) – *non‑factorizable* \\(|\psi\rangle \neq |\psi_A\rangle\otimes|\psi_B\rangle\\) | Two particles become a *single* inseparable system; measuring one instantly fixes the other. | Bell‑state generation: H on qubit 0, CNOT(0→1). |
| **Interference** | Amplitudes add: \\(|\psi\rangle \to \sum_j \alpha_j|j\rangle\) → measurement probabilities \\(|\alpha_j|^2\\). | Constructive/destructive patterns enable *algorithmic speed‑ups*. | Phase‑kickback in Shor’s algorithm. |

---  

### 5.  Information‑theoretic view of a **qubit**  

1. **Classical bit**: entropy \\(H = -p\log_2 p-(1-p)\log_2(1-p)\\) ≤ 1 bit.  
2. **Quantum bit** (density matrix \\(\rho\\)):  

\[
\rho = \sum_i p_i |\psi_i\rangle\langle\psi_i|,\qquad 
S(\rho) = -\operatorname{Tr}(\rho\log_2\rho)
\]

- **Holevo bound**: From *n* qubits you can extract at most *n* classical bits.  

\[
\chi \le n\;\;\text{bits}
\]

- Nonetheless, *n* qubits encode a *state vector* of dimension \\(2^n\\), enabling exponential parallelism in amplitude space.  

---  

### 6.  Feynman’s Observation – the *simulation* argument  

> “*Nature isn’t classical, dammit, and if you want to make a simulation of nature, you’d better make it quantum mechanical.*” – R. Feynman (1982)  

- **Classical cost**: storing a generic *n*‑particle wavefunction requires \\(2^n\\) complex numbers → infeasible for \\(n\gtrsim 30\\).  
- **Quantum computer**: a register of *n* qubits *naturally* stores those amplitudes, and unitary gates implement the *same* linear evolution prescribed by Schrödinger’s equation.  

---  

### 7.  Key equations & algorithms introduced in Module 1  

| Item | Equation / Algorithm | Role in quantum computing |
|------|---------------------|---------------------------|
| **Landauer’s bound** | \\(W_{erase}=k_B T\ln2\\) | Sets a thermodynamic floor for *reversible* computation; motivates *reversible* (quantum) gates. |
| **Bell inequality (CHSH)** | \\(|\langle AB\rangle + \langle AB'\rangle + \langle A'B\rangle - \langle A'B'\rangle| \le 2\\) | Demonstrates *non‑local* correlations; the violation is the *resource* for protocols like teleportation. |
| **Hadamard gate** | \\(H=\frac{1}{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}\\) | Creates the canonical superposition \\(|+\rangle = H|0\rangle\\). |
| **CNOT gate** | \\( \text{CNOT}=|0\rangle\langle0|\otimes I + |1\rangle\langle1|\otimes X\\) | Generates entanglement; the primitive of *universal* quantum circuits. |
| **Quantum circuit for a Bell state** | 1. \\(H\) on qubit 0. 2. \\(\text{CNOT}_{0\to1}\\) | Concrete example of *superposition + entanglement*. |
| **Quantum Fourier Transform (QFT)** (previewed, full derivation later) | \\( |x\rangle \mapsto \frac{1}{\sqrt{2^n}}\sum_{y=0}^{2^n-1} e^{2\pi i xy/2^n}|y\rangle\\) | Core subroutine of Shor, phase estimation, and many other algorithms. |
| **Deutsch‑Jozsa oracle** (algorithmic template) | \\(U_f|x\rangle|y\rangle = |x\rangle|y\oplus f(x)\rangle\\) | Shows *quantum parallelism* plus interference yields exponential query advantage. |

---  

### 8.  Bibliographic references (open‑access URLs)  

| # | Citation (APA 7) | URL |
|---|------------------|-----|
| 1 | Turing, A. M. (1936). *On Computable Numbers, with an Application to the Entscheidungsproblem*. *Proceedings of the London Mathematical Society*, 2(42), 230–265. | https://doi.org/10.1112/plms/s2-42.1.230 |
| 2 | Shannon, C. E. (1948). *A Mathematical Theory of Communication*. *Bell System Technical Journal*, 27(3), 379–423. | https://doi.org/10.1002/j.1538-7305.1948.tb00924.x |
| 3 | Feynman, R. P. (1982). *Simulating physics with computers*. *International Journal of Theoretical Physics*, 21, 467–488. | https://doi.org/10.1007/BF02650179 |
| 4 | Bell, J. S. (1964). *On the Einstein Podolsky Rosen paradox*. *Physics Physique Физика*, 1(3), 195–200. | https://doi.org/10.1103/PhysicsPhysiqueFizika.1.195 |
| 5 | Aspect, A., Dalibard, J., & Roger, G. (1982). *Experimental test of Bell’s inequalities using time‑varying analyzers*. *Physical Review Letters*, 49(25), 1804–1807. | https://doi.org/10.1103/PhysRevLett.49.1804 |
| 6 | Landauer, R. (1961). *Irreversibility and Heat Generation in the Computing Process*. *IBM Journal of Research and Development*, 5(3), 183–191. | https://doi.org/10.1147/rd.53.0183 |
| 7 | Nielsen, M. A., & Chuang, I. L. (2010). *Quantum Computation and Quantum Information* (10th anniversary ed.). Cambridge University Press. | https://doi.org/10.1017/CBO9780511976667 |
| 8 | Preskill, J. (1998). *Lecture Notes for Physics 229: Quantum Information and Computation*. Caltech. | http://theory.caltech.edu/~preskill/ph229/ |
| 9 | Bennett, C. H., Bernstein, E., Brassard, G., & Vazirani, U. (1997). *Strengths and Weaknesses of Quantum Computing*. *SIAM Journal on Computing*, 26(5), 1510–1523. | https://doi.org/10.1137/S0097539795280421 |
|10| Grover, L. K. (1996). *A Fast Quantum Mechanical Algorithm for Database Search*. *Proceedings of the 28th Annual ACM Symposium on Theory of Computing (STOC ’96)*, 212–219. | https://doi.org/10.1145/237814.237866 |

---  

### 9.  Lecture‑style narrative (transcript)  

> **Instructor**: “Before we can *talk* about qubits, we must understand *what* a computation is in the first place. The Turing machine gives us a clean, hardware‑independent definition: a tape, a head, and a finite set of states. Anything we can describe algorithmically can be encoded on that tape. This is the **Church–Turing thesis**—our road‑map for *classical* limits.”  

> **Student**: “So why would *changing the physics* matter? A TM is just a logical abstraction.”  

> **Instructor**: “Because the *realisation* of that abstraction consumes energy, incurs thermodynamic costs, and ultimately obeys the laws of physics. Landauer showed that erasing one bit inevitably dissipates \\(k_B T\ln2\\) of heat. If the underlying physics admits *superpositions* and *entanglement*, those very same bits can behave very differently. In 1982, Feynman realized that a classical computer would need to store \\(2^n\\) amplitudes to simulate *n* quantum particles—an exponential blow‑up. A *quantum* computer, however, **stores** those amplitudes *physically* in its wavefunction.”  

> **Instructor** (whiteboard): “Consider the double‑slit. An electron’s state after the slits is \\(|\psi\rangle = \alpha|L\rangle + \beta|R\rangle\\). The probability to hit point *x* on the screen isn’t a simple sum; it’s \\(|\alpha\psi_L(x) + \beta\psi_R(x)|^2\\), which contains the interference term \\(2\Re[\alpha\beta^\* \psi_L(x)\psi_R^\*(x)]\\). This *interference* is the engine behind quantum speed‑ups.”  

> **Student**: “Is entanglement just two‑particle superposition?”  

> **Instructor**: “Not quite. Entanglement means the joint state cannot be factored: \\(|\Phi^+\rangle = \frac{|00\rangle+|11\rangle}{\sqrt2}\\) cannot be written as \\(|\psi\rangle\otimes|\phi\rangle\\). Measuring the first qubit instantly fixes the second, *without* any signal travelling between them—Bell’s theorem guarantees that no local hidden variable can explain this. The *non‑local* correlations are a *resource*; they enable teleportation, superdense coding, and the exponential advantage of Shor’s algorithm.”  

> **Instructor** (slides): *[Slide “Superposition & Entanglement: The Resources”]* – shows Bloch sphere, Bell state circuit, and the no‑signalling theorem.  

> **Instructor** (closing): “We’ve traced a line from Babbage’s gears, through Shannon’s bits, to the quantum paradoxes that shattered the classical worldview. This lineage tells us that *information* is not abstract; it is *physical*. In the next module we will formalise that intuition with Dirac notation, Hilbert spaces, and the algebra of quantum gates.”  

---  

### 10.  Summary checklist (what you should walk away with)

- **Conceptual**: Computation ↔ physical substrate; classical limits (P vs NP) vs quantum (BQP).  
- **Historical**: Key milestones (Babbage → Turing → Shannon → EPR → Bell → Feynman).  
- **Physical**: Superposition, entanglement, measurement, Schrödinger dynamics, uncertainty.  
- **Information‑theoretic**: Landauer’s bound, Holevo bound, von Neumann entropy.  
- **Algorithmic primitives**: Hadamard, CNOT, Bell‑state preparation, simple Deutsch‑Jozsa oracle.  

---  

*The remainder of the course will treat the *formal* machinery (Dirac notation, tensor products, unitary decomposition) in Module 2, then apply these tools to *speed‑up* algorithms in Modules 3‑5.*