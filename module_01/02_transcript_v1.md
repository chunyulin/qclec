**Module 1 – Foundations & History**  
*From Turing to Feynman – why a quantum computer is inevitable*  

---  

### 1. Opening Essay: The Physical Nature of Computation  

Classical computing is built on the **Turing machine** abstraction: a finite‐state control that reads/writes a binary tape.  In practice, every logical operation is instantiated by a **physical device**—transistors, magnetic domains, optical switches.  Landauer’s principle (1961) showed that *erasing* a bit incurs a minimum energetic cost  

\[
\boxed{ \Delta E_{\min}=k_{\!B}T\ln2 } 
\]

where \(k_B\) is Boltzmann’s constant and \(T\) the temperature of the environment.  Bennett later proved that **reversible computation** can, in principle, avoid this cost, but the hardware overhead becomes prohibitive as we push technology to its scaling limits (CMOS leakage, quantum tunnelling).  

The *crisis* arose in the late‑1970s when physicists tried to **simulate many‑body quantum systems**.  Exact diagonalisation of a spin‑\(1/2\) chain of length \(N\) demands storing a state vector of size \(2^N\) complex amplitudes—\(O(2^N)\) memory and time.  Classical Monte‑Carlo methods succeed for bosons but **fail for fermions** because of the sign problem (exponential variance).  Feynman’s 1982 insight was therefore a logical leap: *if nature itself evolves quantum amplitudes, then a computer built from quantum systems could simulate it efficiently*[^feynman‑1982].

> **Take‑away intuition** – Classical bits are **digital** objects; qubits are **quantum‑physical** objects whose state space grows *exponentially* in the number of constituents.  The “wall” is not a technological artifact but a **complexity‑theoretic barrier** rooted in the linearity of quantum mechanics.

---

### 2. Key Historical Milestones  

| Year | Event | Why it matters |
|------|-------|----------------|
| 1980 | **Paul Benioff** proposes a quantum Hamiltonian model of a reversible computer[^benioff‑1980] | First concrete mapping of computation onto quantum dynamics. |
| 1982 | **Richard Feynman** publishes *Simulating Physics with Computers*[^feynman‑1982] | Argues that quantum systems cannot be efficiently simulated classically; seeds the field. |
| 1985 | **David Deutsch** formulates the *universal quantum computer*[^deutsch‑1985] | Introduces the notion of a programmable quantum device capable of any unitary transformation. |
| 1993–1994 | **Bernstein–Vazirani** and **Shor** develop algorithms with exponential/classical‑vs‑quantum speed‑ups[^shor‑1994] | Demonstrate *computational* advantage, moving QC from speculation to algorithmic reality. |
| 1998 | **First experimental NMR quantum computer** (Gershenfeld & Chuang) | Shows that small‑scale quantum control is experimentally feasible. |
| 2019 | **Google “Quantum Supremacy”** paper (Sycamore) demonstrates a task intractable for the best known classical supercomputers[^arute‑2019] | Provides empirical evidence that the *complexity* gap can be realized in hardware. |

These milestones are woven through the lecture series not as trivia but as **conceptual way‑points**: each one resolves a *what‑if* that shapes the subsequent technical material.

---

### 3. The Qubit – Mathematics & Geometry  

A single qubit lives in a 2‑dimensional Hilbert space spanned by \(\{|0\rangle,|1\rangle\}\).  An arbitrary pure state is  

\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle ,\qquad 
\alpha,\beta\in\mathbb{C},\;\; |\alpha|^2+|\beta|^2=1 .
\]

#### 3.1 Bloch‑Sphere Coordinates  

Factor out a global phase (physically irrelevant) and write  

\[
\alpha = \cos\frac{\theta}{2},\quad 
\beta = e^{i\phi}\sin\frac{\theta}{2},
\]

with \(\theta\in[0,\pi]\) and \(\phi\in[0,2\pi)\).  The state maps to the point  

\[
\mathbf{r} = (\sin\theta\cos\phi,\; \sin\theta\sin\phi,\; \cos\theta)
\]

on the unit sphere.  The Cartesian components can be expressed directly from \(\alpha,\beta\):

\[
\begin{aligned}
x &= 2\operatorname{Re}(\alpha^\* \beta),\\
y &= 2\operatorname{Im}(\alpha^\* \beta),\\
z &= |\alpha|^2-|\beta|^2 .
\end{aligned}
\]

*Geometric intuition*: rotations of the Bloch vector correspond to **unitary single‑qubit gates**.  For example, the Pauli‑X gate flips \((x,y,z)\to (x,-y,-z)\), i.e. a \(\pi\) rotation about the \(x\)‑axis.

#### 3.2 Measurement on the Bloch Sphere  

A projective measurement onto the computational basis yields outcomes  

\[
p(0)=|\alpha|^2 = \tfrac{1+z}{2},\qquad 
p(1)=|\beta|^2 = \tfrac{1-z}{2}.
\]

Measuring in a rotated basis (e.g. \(X\) or \(Y\) eigenbases) corresponds to projecting onto axes \((\pm x, \pm y)\).

---

### 4. Postulates of Quantum Mechanics (Working Set)  

| # | Postulate | Formal Statement | Operational Meaning |
|---|-----------|------------------|---------------------|
| 1 | **State Space** | Physical systems are described by a normalized vector \(|\psi\rangle\) in a complex Hilbert space \(\mathcal{H}\). | Encodes all accessible information. |
| 2 | **Unitary Evolution** | Isolated systems evolve via a unitary operator \(U\) with \(U^\dagger U = I\): \(|\psi(t)\rangle = U(t)|\psi(0)\rangle\). | Deterministic, reversible dynamics (Schrödinger eq.). |
| 3 | **Projective Measurement** | A measurement is a set of orthogonal projectors \(\{P_m\}\) satisfying \(\sum_m P_m = I\). Outcome \(m\) occurs with probability \(p(m)=\langle\psi|P_m|\psi\rangle\). | Collapse to eigenstate \(\frac{P_m|\psi\rangle}{\sqrt{p(m)}}\). |
| 4 | **Composite Systems** | The state space of \(n\) subsystems is the tensor product \(\bigotimes_{i=1}^n \mathcal{H}_i\). | Enables entanglement; non‑factorisable states. |

These postulates are *the toolbox* for every derivation in the course.  Throughout the semester we will repeatedly **apply** them to single‑qubit evolutions, multi‑qubit circuits, and noisy channels.

---

### 5. Generalised Measurements (POVMs)  

Projective measurements are a special case of **positive‑operator‑valued measures** (POVMs).  A POVM consists of operators \(\{E_m\}\) with  

\[
E_m \succeq 0,\qquad \sum_m E_m = I .
\]

Probabilities are \(p(m)=\langle\psi|E_m|\psi\rangle\).  Any POVM can be realized by coupling the system to an ancilla, performing a projective measurement on the joint space, and discarding the ancilla.  

*Example – Trine Measurement* (three symmetric outcomes on the equator):

\[
E_m = \frac{2}{3}\,|\psi_m\rangle\langle\psi_m|,\quad
|\psi_m\rangle = \frac{1}{\sqrt{2}}\bigl(|0\rangle + e^{i\frac{2\pi m}{3}}|1\rangle\bigr),\;\;m=0,1,2 .
\]

---

### 6. Density Matrices & Mixed States  

When a system is **classically uncertain** (e.g., prepared from a random source), its state is described by a density operator  

\[
\rho = \sum_i p_i \,|\psi_i\rangle\langle\psi_i|,\qquad p_i\ge0,\;\sum_i p_i=1 .
\]

Properties:  

* \(\rho^\dagger = \rho\) (Hermitian)  
* \(\operatorname{Tr}\rho = 1\) (unit trace)  
* \(\rho \ge 0\) (positive semidefinite)  

Unitary evolution: \(\rho' = U\rho U^\dagger\).  

**Partial trace** yields reduced states: \(\rho_A = \operatorname{Tr}_B(\rho_{AB})\).  For a Bell state \(|\Phi^+\rangle = (|00\rangle+|11\rangle)/\sqrt{2}\) the reduced density matrix is maximally mixed \(\rho_A = \tfrac{I}{2}\).

---

### 7. Noise & Quantum Channels  

Real devices suffer *decoherence*: spontaneous energy loss (amplitude damping) and phase randomisation (dephasing).  A **quantum channel** \(\mathcal{E}\) is a completely positive trace‑preserving (CPTP) map, often expressed via Kraus operators \(\{K_\ell\}\):

\[
\mathcal{E}(\rho) = \sum_\ell K_\ell \rho K_\ell^\dagger,\qquad \sum_\ell K_\ell^\dagger K_\ell = I .
\]

**Amplitude‑Damping channel** (probability \(\gamma\) of decay \(|1\rangle\to|0\rangle\)):

\[
K_0=\begin{pmatrix}1 & 0\\0 & \sqrt{1-\gamma}\end{pmatrix},
\quad
K_1=\begin{pmatrix}0 & \sqrt{\gamma}\\0 & 0\end{pmatrix}.
\]

Applying \(\mathcal{E}\) to a Bloch vector shrinks the \(x,y\) components (dephasing) and pushes \(z\) towards \(-1\) (relaxation).

---

### 8. Laboratory Exercise: First “Quantum Simulator”  

**Goal**: Build a 3‑qubit Heisenberg spin‑chain Hamiltonian  

\[
H = J \sum_{i=1}^{2} \bigl( X_i X_{i+1} + Y_i Y_{i+1} + Z_i Z_{i+1}\bigr) .
\]

*Steps (Python / NumPy)*  

1. Construct Pauli matrices \(X,Y,Z\).  
2. Form tensor products to obtain the full \(2^3\times2^3\) Hamiltonian.  
3. Diagonalise with `np.linalg.eigh` to obtain eigenvalues \(\{E_k\}\) and eigenvectors \(\{|E_k\rangle\}\).  
4. Compute expectation values \(\langle\psi|H|\psi\rangle\) for a chosen initial product state (e.g., \(|010\rangle\)).  

This exercise illustrates why the *state‑vector* size grows as \(2^N\), motivating the need for a **quantum processor** that *naturally* stores and manipulates such vectors.

---

### 9. No‑Cloning Theorem (Proof Sketch)  

Assume a universal cloning unitary \(U\) such that  

\[
U\bigl(|\psi\rangle\otimes|0\rangle\bigr) = |\psi\rangle\otimes|\psi\rangle,
\quad
U\bigl(|\phi\rangle\otimes|0\rangle\bigr) = |\phi\rangle\otimes|\phi\rangle .
\]

Take inner products of the two outputs:

\[
\langle\psi|\phi\rangle = \langle\psi|\phi\rangle^2.
\]

Unless \(\langle\psi|\phi\rangle\in\{0,1\}\), this equation cannot hold, contradicting linearity.  Hence *perfect cloning of an unknown quantum state is impossible*.

---

### 10. References  

| # | Citation | URL |
|---|----------|-----|
| 1 | P. Benioff, “The computer as a physical system: A microscopic quantum mechanical Hamiltonian model of a reversible computer,” *J. Stat. Phys.* **22**, 563 (1980). | https://doi.org/10.1007/BF01019473 |
| 2 | R. P. Feynman, “Simulating physics with computers,” *Int. J. Theor. Phys.* **21**, 467 (1982). | https://doi.org/10.1007/BF02699594 |
| 3 | J. S. Bell, “On the Einstein‑Podolsky‑Rosen paradox,” *Physics* **1**, 195 (1964). | https://doi.org/10.1103/PhysicsPhysiqueFizika.1.195 |
| 4 | D. Deutsch, “Quantum theory, the Church‑Turing principle and the universal quantum computer,” *Proc. R. Soc. A* **400**, 97 (1985). | https://doi.org/10.1098/rspa.1985.0104 |
| 5 | M. A. Nielsen & I. L. Chuang, *Quantum Computation and Quantum Information*, 10th Anniv. Ed., Cambridge University Press, 2010. | https://doi.org/10.1017/CBO9780511976667 |
| 6 | J. Preskill, *Lecture Notes on Quantum Computation*, Caltech (2024). | https://theory.caltech.edu/~preskill/ph219/ |
| 7 | A. Arute *et al.*, “Quantum supremacy using a programmable superconducting processor,” *Nature* **574**, 505 (2019). | https://doi.org/10.1038/s41586-019-1666-5 |
| 8 | P. W. Shor, “Algorithms for quantum computation: discrete logarithms and factoring,” *Proc. 35th IEEE Symp. Found. Comput. Sci.* (1994). | https://doi.org/10.1109/SFCS.1994.365700 |
| 9 | R. Laflamme, C. Miquel, J. P. Paz, & W. H. Zurek, “Decoherence and the transition from quantum to classical,” *Phys. Rev. Lett.* **77**, 198 (1996). | https://doi.org/10.1103/PhysRevLett.77.198 |

---  

#### Closing Thought  

The **foundations** we have built—Bloch‑sphere geometry, postulates, density‑matrix formalism, and the historical narrative—are the *coordinate system* for the rest of the course.  Every algorithm, error‑correction scheme, and quantum‑machine‑learning model we will study later is expressed as a **sequence of unitary evolutions and measurements** acting on the very objects defined here.  Mastery of these basics is the *minimum* prerequisite for engineering **real‑world quantum workloads** on HPC clusters.  



---  

*Prepared for the graduate course “Quantum Computing for Scientists”.*