# Graduate Course: Foundations of Quantum Computing
## For Graduate Students in Science

*Written in the Feynman spirit — physical intuition first, formalism second.*

> *"What I cannot create, I do not understand."* — R. Feynman

---

## Course Description

This course provides a rigorous yet intuitive introduction to quantum computing for graduate students with a science background (physics, chemistry, mathematics, computer science). We build from the foundations of classical computation through quantum mechanics, formal quantum theory, key algorithms, error correction, quantum machine learning, and HPC integration. Each module comprises ~10 slide decks designed for 3-hour seminars with substantial interactive problem-solving.

## Prerequisites

- Linear algebra (vector spaces, eigenvalues, tensor products)
- Basic quantum mechanics (Schrödinger equation, spin, Hilbert space)
- Classical computation (Boolean logic, Turing machines, complexity classes)
- Python programming (for lab components)

---

# Module 1 — Foundations: Classical Computation, History, and the Birth of Quantum Physics

**Module Summary & Objectives**

> **Theme**: *"Before quantum computing, there was computation — and before computation, there was physics."*

This module establishes the intellectual foundations. We begin not with qubits, but with computation itself: What is an algorithm? What can (and cannot) be computed? Then we trace the historical arc from Turing machines through Shannon's information theory to the discovery of quantum weirdness — superposition, entanglement, and the measurement problem — as the physical basis for a new kind of computing.

By the end of this module, students will be able to:

1. Define computation formally via Turing machines and circuit complexity
2. Explain Shannon entropy and its relation to information capacity
3. Describe the historical crisis in classical physics that birthed quantum mechanics
4. Articulate the physical meaning of superposition and entanglement
5. State Feynman's observation: *"Nature isn't classical, dammit, and if you want to make a simulation of nature, you'd better make it quantum mechanical."*

---

## Slide Deck 1.1 — What Is Computation? The Turing Machine Revisited

- **Slide 1**: Title — "What Is Computation? From Logic Machines to Turing"
- **Slide 2**: The intuitive notion of algorithm — a recipe, a process, a mechanical procedure
- **Slide 3**: The Turing machine: tape, head, state table — a thought experiment that captured the essence of all computation
- **Slide 4**: Church-Turing thesis: any effectively calculable function is Turing-computable
- **Slide 5**: Physical instantiation: every computation requires physical energy; Landauer's principle (erasing 1 bit costs $k_B T \ln 2$)
- **Slide 6**: The Entscheidungsproblem and Gödel's incompleteness — limits of formal systems
- **Slide 7**: Circuit model: Boolean gates (AND, OR, NOT) → universal gates (NAND alone suffices)
- **Slide 8**: Complexity classes: P vs NP — why some problems seem inherently harder
- **Slide 9**: The physical nature of information: Rolf Landauer's dictum — *Information is physical*
- **Slide 10**: Feynman's insight: if information is physical, then quantum physics changes the rules

---

## Slide Deck 1.2 — A Brief History: From Babbage to Bell

- **Slide 1**: Title — "A Brief History: Gears, Electrons, and EPR"
- **Slide 2**: Charles Babbage and Ada Lovelace — the Analytical Engine: programmable, general-purpose computation
- **Slide 3**: Alan Turing (1936): the abstract machine that defined computability
- **Slide 4**: Claude Shannon (1948): information theory, bits, entropy $H = -\sum p_i \log_2 p_i$
- **Slide 5**: von Neumann architecture — the stored-program computer
- **Slide 6**: 1964: Douglas Engelbart, 1969: ARPANET — computing goes global
- **Slide 7**: The EPR paradox (1935): Einstein, Podolsky, Rosen — "spooky action at a distance"
- **Slide 8**: John Bell (1964): Bell's inequalities — a way to experimentally test quantum nonlocality
- **Slide 9**: Aspect's experiments (1982): Bell violated — nature is nonlocal
- **Slide 10**: The pivot: if quantum mechanics governs reality and information is physical, what does quantum mechanics mean for computing?

---

## Slide Deck 1.3 — The Quantum Revolution: Physics Goes Non-Intuitive

- **Slide 1**: Title — "The Quantum Revolution: When Nature Refuses to Obey"
- **Slide 2**: The double-slit experiment — the iconic mystery: particles create interference patterns
- **Slide 3**: Wave-particle duality: matter has wave properties (de Broglie: $\lambda = h/p$)
- **Slide 4**: The Copenhagen interpretation: a system exists in superposition until measured
- **Slide 5**: The Stern-Gerlach experiment: spin quantization — discrete outcomes from continuous preparation
- **Slide 6**: Heisenberg uncertainty principle: $\Delta x \Delta p \geq \hbar/2$ — limits of simultaneous knowledge
- **Slide 7**: The Schrödinger equation: $i\hbar\frac{\partial}{\partial t}|\psi(t)\rangle = H|\psi(t)\rangle$ — evolution is deterministic and reversible
- **Slide 8**: The measurement postulate: measurement is probabilistic and irreversible — the "collapse"
- **Slide 9**: Entanglement: two particles with correlated states that defy classical explanation
- **Slide 10**: The quantum measurement problem: why does measurement work differently from evolution? (Open question)

---

## Slide Deck 1.4 — Superposition and Entanglement: The Quantum Resources

- **Slide 1**: Title — "Superposition and Entanglement: The Resources"
- **Slide 2**: Superposition: $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ — not "either/or" but "both/and"
- **Slide 3**: The Bloch sphere: geometric representation of a single qubit
- **Slide 4**: Interference: amplitudes add and cancel — the engine of quantum speedup
- **Slide 5**: Tensor products: combining systems — $|\psi\rangle \otimes |\phi\rangle$ lives in a larger space
- **Slide 6**: Entangled states: the Bell state $|\Phi^+\rangle = \frac{|00\rangle + |11\rangle}{\sqrt{2}}$ — not factorizable
- **Slide 7**: EPR correlations: measuring one Bell-particle instantaneously determines the other
- **Slide 8**: No-signaling theorem: entanglement cannot transmit information faster than light
- **Slide 9**: Monogamy of entanglement: if A is maximally entangled with B, it cannot be entangled with C
- **Slide 10**: Why entanglement is a resource: it is the fuel for quantum speedup, teleportation, and cryptography

---

## Slide Deck 1.5 — Information, Entropy, and the Quantum Bit

- **Slide 1**: Title — "Information, Entropy, and the Quantum Bit"
- **Slide 2**: Classical information: bits, strings, messages — Shannon's entropy
- **Slide 3**: Shannon entropy: $S = -\sum_i p_i \log_2 p_i$ — average information content
- **Slide 4**: Von Neumann entropy: $S(\rho) = -\text{Tr}(\rho \log_2 \rho)$ — quantum generalization
- **Slide 5**: The qubit: a two-level quantum system — continuous parameters but discrete outcomes
- **Slide 6**: Density matrices: $\rho = \sum_i p_i |\psi_i\rangle\langle\psi_i|$ — mixed vs. pure states
- **Slide 7**: Pure state: $\rho^2 = \rho$ and $\text{Tr}(\rho^2) = 1$ — maximal knowledge
- **Slide 8**: Mixed state: $\text{Tr}(\rho^2) < 1$ — classical uncertainty about quantum state
- **Slide 9**: Holevo's bound: at most $n$ classical bits from $n$ qubits — no free lunch
- **Slide 10**: Quantum information is delicate: decoherence destroys superposition and entanglement

---

## Slide Deck 1.6 — Feynman's Observation: Simulating Nature

- **Slide 1**: Title — "Feynman's Observation: Simulating Nature"
- **Slide 2**: Feynman's 1982 lecture: *"Nature isn't classical..."* — the motivation for quantum computing
- **Slide 3**: Classical simulation of quantum systems scales exponentially: $2^n$ amplitudes for $n$ particles
- **Slide 4**: The many-body problem: even 50 interacting particles require $2^{50}$ complex numbers to describe
- **Slide 5**: Quantum chemistry: solving the Schrödinger equation for molecules — the holy grail of computational chemistry
- **Slide 6**: Lattice QCD: simulating quantum chromodynamics — requires massive HPC clusters
- **Slide 7**: Quantum phase estimation: the idea that a quantum computer could naturally simulate quantum systems
- **Slide 8**: Kitaev's phase estimation (1995): a cleaner quantum algorithm for extracting eigenvalues
- **Slide 9**: The quantum advantage thesis: quantum computers are not just faster — they are qualitatively different simulators
- **Slide 10**: Modern motivation: quantum simulation for materials science, drug discovery, condensed matter physics

---

## Slide Deck 1.7 — Quantum Circuits: The Language of Quantum Computing

- **Slide 1**: Title — "Quantum Circuits: The Language of Quantum Computing"
- **Slide 2**: Circuit model: wires = qubits, gates = operations, measurement at the end
- **Slide 3**: Single-qubit gates: rotation operators on the Bloch sphere
- **Slide 4**: Multi-qubit gates: CNOT — the quantum "if-then"
- **Slide 5**: Measurement: projective measurement in the computational basis
- **Slide 6**: Reversibility: all quantum gates are unitary (reversible) — unlike classical gates
- **Slide 7**: No-cloning theorem: you cannot copy an unknown quantum state — $\alpha|0\rangle + \beta|1\rangle$ cannot be duplicated
- **Slide 8**: Teleportation circuit: transferring a qubit using entanglement and classical communication
- **Slide 9**: Superdense coding: sending 2 classical bits using 1 qubit + 1 entangled pair
- **Slide 10**: Circuit depth and width: the resource metrics for quantum programs

---

## Slide Deck 1.8 — From Physics to Computation: The Paradigm Shift

- **Slide 1**: Title — "From Physics to Computation: The Paradigm Shift"
- **Slide 2**: Classical computing: bits manipulate information; physics is irrelevant
- **Slide 3**: Quantum computing: information manipulation IS physics
- **Slide 4**: Complexity perspective: BQP (Bounded-Error Quantum Polynomial Time)
- **Slide 5**: Classical: P ⊆ BPP ⊆ NP ⊆ PSPACE
- **Slide 6**: Quantum: P ⊆ BQP ⊆ PSPACE, with BQP believed to be larger than P and incomparable with NP
- **Slide 7**: Oracles and relativization: why quantum-classical separations are hard to prove
- **Slide 8**: The "little" quantum advantage: Deutsch-Jozsa and Simon's problems
- **Slide 9**: The "big" quantum advantage: factoring (Shor), searching (Grover), simulating physics
- **Slide 10**: Current state: NISQ (Noisy Intermediate-Scale Quantum) era — 50–1000 noisy qubits

---

## Slide Deck 1.9 — Hands-On Lab: First Quantum Circuits

- **Slide 1**: Title — "Hands-On Lab: Your First Quantum Circuits"
- **Slide 2**: Setup: Qiskit, Cirq, or PennyLane — choose your framework
- **Slide 3**: Creating a single-qubit state: prepare $|+\rangle$ with a Hadamard gate
- **Slide 4**: Visualizing on the Bloch sphere — rotation gates $R_x(\theta)$, $R_y(\theta)$, $R_z(\theta)$
- **Slide 5**: Creating a Bell state: H on qubit 0, CNOT from 0 to 1
- **Slide 6**: Measuring in different bases: Z, X, and Y measurements
- **Slide 7**: Quantum randomness: running circuits 1024 times and observing statistics
- **Slide 8**: Building a GHZ state: $|000\rangle + |111\rangle$ with 3 qubits
- **Slide 9**: Debugging: reading error messages, interpreting shot distributions
- **Slide 10**: Homework: build a circuit that produces any Bell state

---

## Slide Deck 1.10 — Module 1 Review & Synthesis

- **Slide 1**: Title — "Module 1 Review & Synthesis"
- **Slide 2**: The arc: computation → information → quantum physics → quantum computing
- **Slide 3**: Key insight: quantum mechanics is not just harder classical physics — it is a different kind of physics
- **Slide 4**: Key concepts: superposition, entanglement, interference, measurement
- **Slide 5**: Key theorems: no-cloning, Holevo's bound, Bell's inequalities
- **Slide 6**: Key historical figures: Turing, Shannon, Feynman, Dirac, von Neumann, Shor, Grover
- **Slide 7**: Key complexity classes: P, NP, BQP, and their believed relationships
- **Slide 8**: Current landscape: NISQ era, hardware platforms (superconducting, trapped ions, photonics)
- **Slide 9**: Looking ahead: modules 2–5 roadmap
- **Slide 10**: Problems to solve: prepare for Module 2 (linear algebra review + Dirac notation drill)

---

# Module 2 — The Quantum Formalism: Qubits, Gates, and the Mathematical Machinery

**Module Summary & Objectives**

> **Theme**: *"The math is not a barrier — it is the ladder."*

This module develops the complete mathematical machinery of quantum computation. We build up from single-qubit operations to multi-qubit systems, develop the gate-level programming model, and master the techniques for analyzing quantum circuits. Students will learn to design, simulate, and reason about arbitrary quantum circuits.

By the end of this module, students will be able to:

1. Express quantum states in Dirac notation and represent them as vectors/matrices
2. Manipulate single- and multi-qubit gates using matrix algebra
3. Decompose arbitrary unitary operations into elementary gates
4. Analyze quantum circuits using the circuit-level and state-vector approaches
5. Implement quantum algorithms in a quantum programming framework

---

## Slide Deck 2.1 — Dirac Notation and Hilbert Space Refresher

- **Slide 1**: Title — "Dirac Notation and Hilbert Space: The Language"
- **Slide 2**: Kets and bras: $|\psi\rangle$ (ket) and $\langle\psi|$ (bra) — the dual space
- **Slide 3**: Inner products: $\langle\phi|\psi\rangle$ — complex numbers with geometric meaning
- **Slide 4**: Norm and orthogonality: $\langle\psi|\psi\rangle = 1$ for normalized states
- **Slide 5**: Hilbert space: complete inner-product space — the arena of quantum mechanics
- **Slide 6**: The computational basis: $\{|0\rangle, |1\rangle\}$ as the standard basis
- **Slide 7**: Tensor product: $|\psi\rangle \otimes |\phi\rangle$ — building multi-qubit states
- **Slide 8**: Kronecker product in practice: explicit matrix representation
- **Slide 9**: Partial trace: $\text{Tr}_B(\rho_{AB})$ — reduced density matrices
- **Slide 10**: Change of basis: rotating between $\{|0\rangle,|1\rangle\}$ and $\{|+\rangle,|-\rangle\}$

---

## Slide Deck 2.2 — Single-Qubit Gates: The Building Blocks

- **Slide 1**: Title — "Single-Qubit Gates: The Building Blocks"
- **Slide 2**: Unitary operators: $U^\dagger U = I$ — the requirement for physical evolution
- **Slide 3**: Pauli gates: $X, Y, Z$ — quantum NOT, phase flip, and bit-phase flip
- **Slide 4**: Hadamard gate: $H = \frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ — creating superposition
- **Slide 5**: Phase gates: $S = \begin{pmatrix}1&0\\0&i\end{pmatrix}$, $T = \begin{pmatrix}1&0\\0&e^{i\pi/4}\end{pmatrix}$
- **Slide 6**: Rotation gates: $R_x(\theta)$, $R_y(\theta)$, $R_z(\theta)$ on the Bloch sphere
- **Slide 7**: Global phase: $e^{i\phi}$ is physically unobservable (but matters in interference)
- **Slide 8**: Any single-qubit unitary: $U = e^{i\alpha}R_{\hat{n}}(\theta)$ — parameterization
- **Slide 9**: Gate composition: sequential gates multiply as matrices — order matters
- **Slide 10**: Gate identities: $H^2 = I$, $X^2 = I$, $HZH = X$, $HXH = Z$

---

## Slide Deck 2.3 — Multi-Qubit Gates and Entanglement Generation

- **Slide 1**: Title — "Multi-Qubit Gates and Entanglement Generation"
- **Slide 2**: CNOT: controlled-NOT — the canonical two-qubit gate
- **Slide 3**: CNOT matrix in the computational basis: $4\times 4$ matrix representation
- **Slide 4**: CNOT truth table: $|c,t\rangle \mapsto |c, t \oplus c\rangle$
- **Slide 5**: Generating Bell states with CNOT + H
- **Slide 6**: SWAP gate: exchanges two qubits — $|ab\rangle \mapsto |ba\rangle$
- **Slide 7**: Controlled-U: any unitary $U$ controlled by a qubit
- **Slide 8**: Toffoli (CCNOT): controlled-controlled-NOT — universal for classical reversible computing
- **Slide 9**: Controlled-phase gates: CZ, CP — phase based on two-qubit conditions
- **Slide 10**: Entangling power: a gate set is universal if it can generate entanglement + arbitrary single-qubit rotations

---

## Slide Deck 2.4 — Quantum Circuit Design: From Algorithm to Gate Network

- **Slide 1**: Title — "Quantum Circuit Design: From Algorithm to Gate Network"
- **Slide 2**: Circuit diagram conventions: wires, gates, measurement symbols
- **Slide 3**: Circuit depth: the critical path — the bottleneck for real hardware
- **Slide 4**: Gate decomposition: breaking complex gates into elementary gates
- **Slide 5**: Solovay-Kitaev theorem: any unitary can be approximated efficiently with a finite gate set
- **Slide 6**: Common decompositions: Toffoli from CNOTs + single-qubit gates
- **Slide 7**: Ancilla qubits: extra qubits that help reduce circuit depth
- **Slide 8**: Reversible circuit synthesis: constructing classical reversible circuits from quantum gates
- **Slide 9**: Circuit optimization: removing canceling gates, commuting gates, simplifying subcircuits
- **Slide 10**: Lab: implement a 3-qubit circuit — practice gate-level design

---

## Slide Deck 2.5 — Measurement and Quantum Operations

- **Slide 1**: Title — "Measurement and Quantum Operations"
- **Slide 2**: Projective measurement: $P_m = |\phi_m\rangle\langle\phi_m|$ — the Born rule
- **Slide 3**: Born rule: probability of outcome $m$ is $p_m = \langle\psi|P_m|\psi\rangle$
- **Slide 4**: State collapse: $|\psi\rangle \mapsto \frac{P_m|\psi\rangle}{\sqrt{p_m}}$ after measurement $m$
- **Slide 5**: Measuring in different bases: X-basis, Y-basis, arbitrary rotation + Z-measurement
- **Slide 6**: POVMs (Positive Operator-Valued Measures): generalized measurements
- **Slide 7**: Partial measurement: measuring one qubit of a multi-qubit system
- **Slide 8**: Classical-quantum channels: when a classical result controls a quantum operation
- **Slide 9**: Measurement-based quantum computation: teleportation as a computation primitive
- **Slide 10**: Lab: implement multi-basis measurement and verify Born statistics

---

## Slide Deck 2.6 — The Density Matrix Formalism

- **Slide 1**: Title — "The Density Matrix Formalism"
- **Slide 2**: Pure state: $\rho = |\psi\rangle\langle\psi|$ — complete information
- **Slide 3**: Mixed state: $\rho = \sum_i p_i |\psi_i\rangle\langle\psi_i|$ — classical uncertainty about quantum states
- **Slide 4**: Properties: Hermitian, trace 1, positive semidefinite
- **Slide 5**: Evolution: $\rho \mapsto U\rho U^\dagger$ — unitary evolution of mixed states
- **Slide 6**: Partial trace: $\rho_A = \text{Tr}_B(\rho_{AB})$ — describing a subsystem
- **Slide 7**: Reduced density matrix of a Bell state: maximally mixed — $\rho_A = I/2$
- **Slide 8**: Entanglement detection via density matrices: separability criterion
- **Slide 9**: Von Neumann entropy: $S(\rho) = -\text{Tr}(\rho \log \rho)$ — quantify mixedness
- **Slide 10**: Lab: simulate decoherence using density matrices

---

## Slide Deck 2.7 — Quantum Channel Theory: Noise and Decoherence

- **Slide 1**: Title — "Quantum Channel Theory: Noise and Decoherence"
- **Slide 2**: Quantum channels: completely positive trace-preserving (CPTP) maps
- **Slide 3**: Kraus representation: $\mathcal{E}(\rho) = \sum_k E_k \rho E_k^\dagger$, $\sum_k E_k^\dagger E_k = I$
- **Slide 4**: Bit-flip channel: $E_0 = \sqrt{1-p}I$, $E_1 = \sqrt{p}X$
- **Slide 5**: Phase-flip channel: $E_0 = \sqrt{1-p}I$, $E_1 = \sqrt{p}Z$
- **Slide 6**: Depolarizing channel: $E_k = \sqrt{p/3}\sigma_k$ for $\sigma \in \{X,Y,Z\}$
- **Slide 7**: Amplitude damping: energy relaxation (T₁ process)
- **Slide 8**: Decoherence times: T₁ (energy), T₂ (dephasing) — the hardware metrics
- **Slide 9**: Quantum error as a channel: modeling real-world quantum operations
- **Slide 10**: Lab: simulate noisy circuits and characterize error rates

---

## Slide Deck 2.8 — The Gate-Level Programming Model

- **Slide 1**: Title — "The Gate-Level Programming Model"
- **Slide 2**: Quantum assembly: QASM, OpenQASM 3 — the machine code of quantum computers
- **Slide 3**: Qiskit: creating circuits, adding gates, measuring, executing
- **Slide 4**: Cirq: Google's framework — circuit construction and scheduling
- **Slide 5**: PennyLane: quantum-machine-learning focused — autodiff for hybrid circuits
- **Slide 6**: Classical control flow in quantum circuits: conditional gates, if-then-else
- **Slide 7**: Mid-circuit measurement and feed-forward: adaptive quantum computation
- **Slide 8**: Parameterized quantum circuits (PQCs): variational ansätze
- **Slide 9**: Transpilation: mapping logical circuits to hardware-native gates
- **Slide 10**: Lab: build a complete quantum algorithm from scratch in your chosen framework

---

## Slide Deck 2.9 — Matrix Mechanics of Quantum Circuits

- **Slide 1**: Title — "Matrix Mechanics of Quantum Circuits"
- **Slide 2**: State-vector evolution: $|\psi_{\text{out}}\rangle = U_n \cdots U_1 U_0 |\psi_{\text{in}}\rangle$
- **Slide 3**

... [2673 characters truncated] ...

- **Slide 3**: State-vector evolution: $|\psi_{\text{out}}\rangle = U_n \cdots U_1 U_0 |\psi_{\text{in}}\rangle$
- **Slide 4**: Constructing full-unitary from circuit: tensor products and controlled operations
- **Slide 5**: Example: full matrix of a 2-qubit circuit step-by-step
- **Slide 6**: Example: full matrix of a 3-qubit circuit — the exponential blowup
- **Slide 7**: Efficient simulation: using sparsity and structure to avoid full matrix multiplication
- **Slide 8**: Tensor network contraction: MPS, PEPS for simulating structured circuits
- **Slide 9**: State-vector simulators: storing $2^n$ complex amplitudes — $2^{30}$ for 30 qubits ≈ 32 GB
- **Slide 10**: Lab: simulate a 5-qubit algorithm from scratch, verify the output state-vector matches theory

---

## Slide Deck 2.10 — Module 2 Review & Synthesis

- **Slide 1**: Title — "Module 2 Review & Synthesis"
- **Slide 2**: The mathematical toolkit: Dirac notation, operators, tensor products, density matrices
- **Slide 3**: The gate toolkit: Pauli, Hadamard, CNOT, phase, rotation, Toffoli
- **Slide 4**: The measurement toolkit: projective, POVM, partial, adaptive
- **Slide 5**: The channel toolkit: Kraus, noise models, decoherence
- **Slide 6**: The engineering toolkit: transpilation, optimization, hardware constraints
- **Slide 7**: Key identity: $|\psi\rangle = \sum_i \alpha_i |i\rangle$ — exponential state space
- **Slide 8**: Key theorem: Solovay-Kitaev — efficient universality
- **Slide 9**: Key insight: quantum circuits are reversible, unitary, and fragile
- **Slide 10**: Problems to solve: prepare for Module 3 (review linear algebra of eigenvalues, QFT basics)

---

# Module 3 — Quantum Algorithms and Applications: From Speedup to Real-World Impact

**Module Summary & Objectives**

> **Theme**: *"The quantum speedup is not magic — it is interference engineered at the amplitude level."*

This module is the heart of the course. We study the canonical quantum algorithms in depth: Deutsch-Jozsa, Simon's, Grover's, Shor's, and the Quantum Fourier Transform. We develop the mathematical techniques (phase kickback, amplitude amplification, period finding) that unify these algorithms, and we explore applications in chemistry, optimization, and cryptography.

By the end of this module, students will be able to:

1. Design and analyze quantum algorithms using interference and amplitude amplification
2. Implement the Quantum Fourier Transform and use it for period finding
3. Explain Shor's algorithm in complete detail — from factoring to discrete logarithms
4. Understand Grover's search and its generalization to amplitude amplification
5. Evaluate the practical applicability of quantum algorithms to real-world problems

---

## Slide Deck 3.1 — The Quantum Fourier Transform (QFT)

- **Slide 1**: Title — "The Quantum Fourier Transform (QFT)"
- **Slide 2**: Classical DFT: $X_k = \sum_{n=0}^{N-1} x_n e^{-2\pi i nk/N}$ — the frequency analysis tool
- **Slide 3**: Quantum Fourier Transform: mapping $|x\rangle \mapsto \frac{1}{\sqrt{N}}\sum_y e^{2\pi i xy/N}|y\rangle$
- **Slide 4**: QFT circuit: $O(n^2)$ gates — exponentially faster than classical FFT's $O(n2^n)$
- **Slide 5**: QFT as a sequence of Hadamard and controlled-phase gates
- **Slide 6**: Inverse QFT: undo the transformation — essential for Shor's algorithm
- **Slide 7**: QFT on entangled states: it acts on the amplitude distribution
- **Slide 8**: Periodicity and the QFT: the QFT extracts periods from quantum states
- **Slide 9**: Approximate QFT: dropping small-angle phase gates — $O(n \log n)$ gates
- **Slide 10**: Lab: implement the QFT and verify its action on basis states

---

## Slide Deck 3.2 — Period Finding and Phase Estimation

- **Slide 1**: Title — "Period Finding and Quantum Phase Estimation"
- **Slide 2**: The period-finding problem: given $f(x) = a^x \mod N$, find the period $r$
- **Slide 3**: Classical period finding: brute force — exponential in $\log N$
- **Slide 4**: Quantum approach: prepare superposition, evaluate $f$, apply QFT, measure — $O((\log N)^2)$
- **Slide 5**: Quantum Phase Estimation (QPE): extracting eigenphases of a unitary $U$
- **Slide 6**: QPE circuit: controlled-$U^{2^j}$ operations + inverse QFT
- **Slide 7**: Accuracy and precision: $n$ ancilla qubits give $n$ bits of phase precision
- **Slide 8**: QPE as a subroutine: the workhorse of many quantum algorithms
- **Slide 9**: Hamiltonian simulation via QPE: extracting energy eigenvalues
- **Slide 10**: Lab: implement QPE for a simple 2-level system

---

## Slide Deck 3.3 — Deutsch-Jozsa and Simon's Algorithms

- **Slide 1**: Title — "Deutsch-Jozsa and Simon's Algorithms: The Early Victories"
- **Slide 2**: Deutsch's algorithm (1985): determine if $f: \{0,1\} \to \{0,1\}$ is constant or balanced — 1 query vs. 2
- **Slide 3**: Deutsch-Jozsa (1992): generalization to $n$ bits — 1 query vs. $2^{n-1}+1$ classical queries
- **Slide 4**: The DJ circuit: H⊗n, oracle, H⊗n, measure
- **Slide 5**: Phase kickback: the oracle imprints the function's property onto the phase
- **Slide 6**: Simon's problem (1994): find hidden string $s$ where $f(x) = f(y) \iff x \oplus y = s$
- **Slide 7**: Simon's algorithm: quantum exponential speedup — $O(n)$ queries vs. $O(2^{n/2})$ classical
- **Slide 8**: Simon's algorithm as a blueprint: it contains the key ideas of Shor's algorithm
- **Slide 9**: The subgroup structure: the period-finding problem is a generalization of Simon's
- **Slide 10**: Lab: implement Deutsch-Jozsa and verify the oracle behavior

---

## Slide Deck 3.4 — Shor's Algorithm: Factoring in Polynomial Time

- **Slide 1**: Title — "Shor's Algorithm: Factoring in Polynomial Time"
- **Slide 2**: The factoring problem: given $N$, find $p, q$ such that $N = pq$ — classical difficulty
- **Slide 3**: Reduction to period finding: factor $N$ iff we can find the period of $f(x) = a^x \mod N$
- **Slide 4**: Classical reduction: if we know $r$ (even), then $\gcd(a^{r/2} \pm 1, N)$ yields factors
- **Slide 5**: Quantum part: prepare $\frac{1}{\sqrt{Q}}\sum_x |x\rangle|a^x \mod N\rangle$, apply QFT, measure
- **Slide 6**: Continued fractions: extracting the period from the measured value
- **Slide 7**: Classical post-processing: from period $r$ to factors $p, q$
- **Slide 8**: Full Shor circuit: two registers, modular exponentiation, QFT, measurement
- **Slide 9**: Complexity: $O((\log N)^3)$ gate operations — polynomial in the number of bits
- **Slide 10**: Lab: implement Shor's algorithm for a small number (e.g., $N = 15$)

---

## Slide Deck 3.5 — Shor's Algorithm: Discrete Logarithms and Applications

- **Slide 1**: Title — "Shor's Algorithm: Discrete Logarithms and Applications"
- **Slide 2**: Discrete logarithm: given $g, h = g^x \mod p$, find $x$ — the basis of Diffie-Hellman
- **Slide 3**: Shor's DLP algorithm: period finding in $(\mathbb{Z}/p\mathbb{Z})^\times$
- **Slide 4**: Cryptographic implications: RSA and ECDH are broken by Shor's algorithm
- **Slide 5**: Post-quantum cryptography: lattice-based, hash-based, code-based, isogeny-based
- **Slide 6**: NIST PQC standardization: CRYSTALS-Kyber, CRYSTALS-Dilithium, SPHINCS+
- **Slide 7**: "Harvest now, decrypt later": the current threat landscape
- **Slide 8**: Quantum-safe protocols: QKD (BB84) as a complementary approach
- **Slide 9**: Lattice problems: LWE (Learning With Errors) — the workhorse of PQC
- **Slide 10**: Lab: compare classical factoring (PARI/GP) with Shor's on a simulator

---

## Slide Deck 3.6 — Grover's Algorithm: Searching in $O(\sqrt{N})$

- **Slide 1**: Title — "Grover's Algorithm: Searching in $O(\sqrt{N})$"
- **Slide 2**: The search problem: find $x_0$ such that $f(x_0) = 1$ — classical $O(N)$, quantum $O(\sqrt{N})$
- **Slide 3**: Grover's iteration: $G = (2|\psi\rangle\langle\psi| - I) \cdot O_f$ — two reflections
- **Slide 4**: Geometric interpretation: rotation in the 2D subspace of "marked" and "unmarked" states
- **Slide 5**: Number of iterations: $\approx \frac{\pi}{4}\sqrt{N}$ — optimal (proved by Bennett, Bernstein, Brassard, Vazirani)
- **Slide 6**: Optimality: no quantum algorithm can do better than $\Omega(\sqrt{N})$ for unstructured search
- **Slide 7**: Amplitude amplification: Grover's technique as a general subroutine
- **Slide 8**: Applications: SAT solving, database search, collision finding, cryptographic key search
- **Slide 9**: Grover on symmetric cryptography: AES-128 becomes AES-64 equivalent — still secure with larger key
- **Slide 10**: Lab: implement Grover's search for a 2-bit and 3-bit oracle

---

## Slide Deck 3.7 — Amplitude Amplification: Generalizing Grover

- **Slide 1**: Title — "Amplitude Amplification: Generalizing Grover"
- **Slide 2**: General amplitude amplification: any quantum algorithm with success probability $p$ can be amplified to near 1
- **Slide 3**: Algorithm $\mathcal{A}$ with amplitude $\sin(\theta)$: repeat $O(1/\sin\theta)$ times
- **Slide 4**: The Grover operator as a rotation: $R_s R_a$ rotates by $2\theta$ each iteration
- **Slide 5**: Quantum counting: estimating the number of solutions using phase estimation
- **Slide 6**: Applications: optimization, Monte Carlo estimation, solving linear systems
- **Slide 7**: Quantum walks: generalization of classical random walks — quadratic speedup for search on graphs
- **Slide 8]: HHL algorithm introduction: solving linear systems $Ax = b$ exponentially
- **Slide 9**: Limitations: HHL is theoretically exponential but practically constrained by condition number and state preparation
- **Slide 10**: Lab: implement amplitude amplification for a custom problem

---

## Slide Deck 3.8 — Quantum Chemistry: Simulating Molecules

- **Slide 1**: Title — "Quantum Chemistry: Simulating Molecules"
- **Slide 2**: The electronic structure problem: solving the time-independent Schrödinger equation for electrons
- **Slide 3**: Born-Oppenheimer approximation: separate nuclear and electronic motion
- **Slide 4**: Second quantization: fermionic operators $\hat{c}_i^\dagger, \hat{c}_i$ on a Hilbert space
- **Slide 5**: Jordan-Wigner transformation: mapping fermions to qubits — $O(n)$ qubits for $n$ spin orbitals
- **Slide 6**: Variational Quantum Eigensolver (VQE): hybrid quantum-classical optimization of molecular energy
- **Slide 7**: VQE circuit: UCCSD ansatz — unitary coupled cluster — chemically motivated
- **Slide 8**: Quantum Phase Estimation for chemistry: exact eigenvalue extraction (theoretically)
- **Slide 9**: Current state: small molecules on NISQ hardware (H₂, LiH, BeH₂)
- **Slide 10**: Lab: compute the H₂ potential energy surface using VQE

---

## Slide Deck 3.9 — Quantum Optimization and Machine Learning Applications

- **Slide 1**: Title — "Quantum Optimization and Machine Learning Applications"
- **Slide 2**: QAOA (Quantum Approximate Optimization Algorithm): variational approach to combinatorial optimization
- **Slide 3**: Max-Cut problem: the canonical QAOA benchmark
- **Slide 4**: QAOA circuit: alternating between cost Hamiltonian and mixing Hamiltonian
- **Slide 5**: Parameter optimization: classical optimizer tunes angles $\gamma, \beta$
- **Slide 6**: Quantum machine learning: encoding data into quantum states
- **Slide 7**: Quantum neural networks: parameterized circuits as function approximators
- **Slide 8**: Quantum kernel methods: computing kernel matrices on quantum hardware
- **Slide 9**: Variational quantum classifiers: training quantum circuits for classification
- **Slide 10**: Lab: implement QAOA for Max-Cut on 4-6 nodes

---

## Slide Deck 3.10 — Module 3 Review & Synthesis

- **Slide 1**: Title — "Module 3 Review & Synthesis"
- **Slide 2**: The algorithm toolkit: DJ, Simon, Shor, Grover, QPE, VQE, QAOA
- **Slide 3**: The technique toolkit: phase kickback, amplitude amplification, QFT, period finding
- **Slide 4**: Shor's factorization: the crown jewel — breaking RSA
- **Slide 5**: Grover's search: optimal quadratic speedup — broad applicability
- **Slide 6**: VQE: the NISQ workhorse for quantum chemistry
- **Slide 7**: Key insight: quantum speedup comes from constructive/destructive interference of amplitudes
- **Slide 8**: Key theorem: Solovay-Kitaev — universality
- **Slide 9**: Current limitations: circuit depth, coherence time, gate fidelity
- **Slide 10**: Problems to solve: prepare for Module 4 (review classical error correction, threshold theorem)

---

# Module 4 — Error Correction, Fault Tolerance, and Quantum Machine Learning

**Module Summary & Objectives**

> **Theme**: *"Quantum information is fragile. Without error correction, there is no quantum computing."*

This module covers the two frontiers of modern quantum computing: protecting quantum information from decoherence and noise, and harnessing near-term quantum devices for machine learning applications. We study quantum error-correcting codes, fault-tolerant computation, and threshold theorems, then transition to quantum machine learning — variational circuits, quantum kernels, and hybrid algorithms.

By the end of this module, students will be able to:

1. Design and analyze quantum error-correcting codes (3-qubit, Shor, Steane, surface codes)
2. Explain fault-tolerant quantum computation and the threshold theorem
3. Implement basic quantum error correction circuits
4. Design and train variational quantum circuits for classification and regression
5. Evaluate the potential and limitations of quantum machine learning

---

## Slide Deck 4.1 — Why Quantum Error Correction Is Harder Than Classical

- **Slide 1**: Title — "Why Quantum Error Correction Is Harder"
- **Slide 2**: Classical error correction: copy bits, majority vote — trivial
- **Slide 3**: No-cloning theorem: you cannot copy an unknown quantum state
- **Slide 4**: Continuous errors: bit flip AND phase flip AND arbitrary rotation — uncountably many error types
- **Slide 5**: Measurement destroys quantum information — you cannot directly observe the error
- **Slide 6**: The key insight: measure SYMMETRIES (syndromes), not the state
- **Slide 7**: Quantum vs. classical error models: bit-flip, phase-flip, depolarizing
- **Slide 8**: The trade-off: redundancy vs. coherence — more qubits, more noise sources
- **Slide 9**: Surface code: the leading architecture — 2D lattice, nearest-neighbor interactions
- **Slide 10**: The overhead problem: ~1000 physical qubits per logical qubit at current fidelities

---

## Slide Deck 4.2 — The Three-Qubit Bit-Flip Code

- **Slide 1**: Title — "The Three-Qubit Bit-Flip Code"
- **Slide 2**: Encode: $|0\rangle \to |000\rangle$, $|1\rangle \to |111\rangle$ — redundancy without cloning
- **Slide 3**: Bit-flip error: $X$ error on any qubit — $X_1, X_2, X_3$
- **Slide 4**: Syndrome measurement: $Z_1 Z_2$ and $Z_2 Z_3$ — parity checks without measuring data
- **Slide 5**: Syndrome table: map syndrome to error and apply correction
- **Slide 6**: Why it works: errors flip the syndrome pattern, allowing identification
- **Slide 7**: Limitations: only protects against bit flips, not phase flips
- **Slide 8**: Probability of failure: $P_{\text{fail}} \approx 3p^2$ for single-error rate $p$ — quadratic suppression
- **Slide 9**: Generalization: the repetition code for $n$ qubits — $d$-error correction with $2d+1$ qubits
- **Slide 10**: Lab: implement the 3-qubit bit-flip code and measure error suppression

---

## Slide Deck 4.3 — Phase-Flip and the Shor Code

- **Slide 1**: Title — "Phase-Flip and the Shor Code"
- **Slide 2**: Phase-flip error: $Z$ — flips the relative phase: $|0\rangle + |1\rangle \to |0\rangle - |1\rangle$
- **Slide 3**: Phase-flip in the Hadamard basis: $Z$ in the Z basis is $X$ in the X basis
- **Slide 4**: Phase-flip code: encode in the X basis — $|0\rangle_L = |+++\rangle$, $|1\rangle_L = |---\rangle$
- **Slide 5**: Shor code (1995): 9 qubits — protects against both bit-flip and phase-flip
- **Slide 6**: Shor code structure: three blocks of 3, with an outer phase-flip code
- **Slide 7**: Syndrome measurement for Shor code: 8 stabilizer generators
- **Slide 8**: Arbitrary single-qubit errors: any error $E$ decomposes into $I, X, Y, Z$ — the Pauli basis
- **Slide 9**: Correcting arbitrary single-qubit errors: correcting $X$ and $Z$ corrects $Y = iXZ$
- **Slide 10**: Lab: implement the Shor code and verify correction of bit, phase, and bit-phase flip errors

---

## Slide Deck 4.4 — Stabilizer Codes: The General Framework

- **Slide 1**: Title — "Stabilizer Codes: The General Framework"
- **Slide 2**: Stabilizer group: an Abelian subgroup of the Pauli group (excluding $-I$)
- **Slide 3**: Stabilizer generators: a minimal set of commuting Pauli operators that define the code space
- **Slide 4**: The code space: simultaneous +1 eigenspace of all stabilizer generators
- **Slide 5**: Example: Steane code [[7,1,3]] — encodes 1 logical qubit in 7 physical qubits, corrects 1 error
- **Slide 6**: CSS codes (Calderbank-Shor-Steane): separate X and Z stabilizers — from classical linear codes
- **Slide 7**: Constructing CSS codes: two classical codes $C_1, C_2$ with $C_2^\perp \subset C_1$
- **Slide 8**: Surface code: the toric code on a 2D lattice — stabilizers are vertex and plaquette operators
- **Slide 9**: Surface code threshold: ~1% error rate — the highest known threshold
- **Slide 10**: Lab: simulate the Steane code and measure syndrome extraction

---

## Slide Deck 4.5 — Fault-Tolerant Quantum Computation

- **Slide 1**: Title — "Fault-Tolerant Quantum Computation"
- **Slide 2**: Fault tolerance: errors do not propagate catastrophically through the computation
- **Slide 3**: Transversal gates: apply single-qubit gates in parallel across code blocks — no intra-block errors
- **Slide 4**: No-go theorems: no universal set of transversal gates for any stabilizer code (Eastin-Knill)
- **Slide 5**: Magic state distillation: prepare high-fidelity "magic states" to enable non-transversal gates
- **Slide 6**: Fault-tolerant measurement: measuring logical operators without destroying the encoded information
- **Slide 7**: Fault-tolerant error correction: syndrome extraction that doesn't introduce uncorrectable errors
- **Slide 8**: Concatenated codes: codes inside codes — recursive error suppression
- **Slide 9**: Layout and architecture: 2D connectivity, routing, communication overhead
- **Slide 10**: Lab: simulate a small fault-tolerant circuit and count error propagation

---

## Slide Deck 4.6 — The Threshold Theorem

- **Slide 1**: Title — "The Threshold Theorem"
- **Slide 2**: Statement: if error rate per gate is below $p_{\text{th}}$, arbitrarily long quantum computation is possible
- **Slide 3**: Error rate vs. code distance: higher distance requires lower physical error rates
- **Slide 4**: Threshold values: concatenated codes (~10⁻⁴), surface code (~10⁻²)
- **Slide 5**: The trade-off: overhead grows polynomially with computation time and target accuracy
- **Slide 6**: The scaling: $O(\log(1/\epsilon))$ for error suppression to $\epsilon$
- **Slide 7**: Current hardware: IBM Eagle (127 qubits, T₁ ≈ 100 μs, gate fidelity ≈ 99.9%) — not yet fault-tolerant
- **Slide 8**: Roadmap to fault tolerance: error-mitigated NISQ → error-corrected FTQC
- **Slide 9**: Error mitigation vs. error correction: NISQ techniques (zero-noise extrapolation, readout error mitigation)
- **Slide 10**: Lab: study error rates on real quantum hardware (IBM Q Experience, Rigetti, IonQ)

---

## Slide Deck 4.7 — Quantum Machine Learning: The Landscape

- **Slide 1**: Title — "Quantum Machine Learning: The Landscape"
- **Slide 2**: What is QML? Using quantum computers to enhance or replace classical ML
- **Slide 3**: Three paradigms: (a) quantum data processing, (b) quantum-accelerated classical ML, (c) quantum-native ML
- **Slide 4**: Quantum data: naturally quantum data from physics, chemistry, finance
- **Slide 5**: Quantum-accelerated ML: HHL for linear algebra subroutines
- **Slide 6**: Quantum-native ML: variational circuits, quantum neural networks, quantum kernels
- **Slide 7**: The expressivity question: can quantum circuits represent functions classically cannot?
- **Slide 8**: The advantage question: is there a quantum advantage for real-world ML tasks?
- **Slide 9**: Current state: no definitive quantum advantage for ML on NISQ hardware
- **Slide 10**: The future: fault-tolerant quantum ML — potential exponential advantage for certain tasks

---

## Slide Deck 4.8 — Variational Quantum Algorithms

- **Slide 1**: Title — "Variational Quantum Algorithms"
- **Slide 2**: VQA paradigm: parameterized quantum circuit + classical optimizer — the hybrid loop
- **Slide 3**: VQE (Variational Quantum Eigensolver): minimize $\langle\psi(\theta)|H|\psi(\theta)\rangle$
- **Slide 4**: QAOA (Quantum Approximate Optimization Algorithm): variational approach to combinatorial optimization
- **Slide 5**: VQC (Variational Quantum Classifier): encode data, apply parameterized circuit, measure for classification
- **Slide 6**: Quantum Neural Networks (QNNs): parameterized circuits as function approximators
- **Slide 7**: The optimization landscape: barren plateaus — gradients vanish exponentially with qubit count
- **Slide 8**: Mitigating barren plateaus: local cost functions, layerwise training, problem-aware initialization
- **Slide 9**: Classical simulators: training VQAs on classical hardware before deployment
- **Slide 10**: Lab: implement a VQA for a simple optimization problem

---

## Slide Deck 4.9 — Quantum Kernels and Kernel Methods

- **Slide 1**: Title — "Quantum Kernels and Kernel Methods"
- **Slide 2**: Kernel methods: SVMs, Gaussian processes — operate via a kernel function $K(x, x')$
- **Slide 3**: Quantum kernel: $K(x, x') = |\langle\phi(x)|\phi(x')\rangle|^2$ — inner product in a quantum feature space
- **Slide 4**: Feature map: $|x\rangle \to U(x)|0\rangle^{\otimes n}$ — encoding classical data into quantum states
- **Slide 5**: Quantum advantage in kernels: feature spaces with classically intractable computation
- **Slide 6**: Expressive power: quantum kernels can represent functions that require exponentially large classical features
- **Slide 7**: Learning quantum kernels: training the feature map parameters
- **Slide 8**: The "quantum kernel learning" problem: is learning the kernel easier than learning the classifier?
- **Slide 9**: Kernel methods on NISQ: practical implementations using IBM Q, Rigetti
- **Slide 10**: Lab: implement a quantum kernel classifier for a simple dataset

---

## Slide Deck 4.10 — Module 4 Review & Synthesis

- **Slide 1**: Title — "Module 4 Review & Synthesis"
- **Slide 2**: Error correction: 3-qubit, Shor, Steane, surface codes — the stabilizer framework
- **Slide 3**: Fault tolerance: transversal gates, magic states, threshold theorem
- **Slide 4**: The overhead challenge: thousands of physical qubits per logical qubit
- **Slide 5**: QML paradigms: VQE, QAOA, VQC, quantum kernels
- **Slide 6**: The barren plateau problem: the main bottleneck for deep variational circuits
- **Slide 7**: Key insight: error correction enables reliable computation; variational algorithms enable NISQ utility
- **Slide 8**: Key theorem: threshold theorem — fault tolerance is possible
- **Slide 9**: Current status: error mitigation for NISQ, error correction for FTQC
- **Slide 10**: Problems to solve: prepare for Module 5 (HPC concepts, parallel algorithms, hybrid quantum-classical systems)

---

# Module 5 — HPC Integration, Quantum-Classical Hybrid Systems, and the Future

**Module Summary & Objectives**

> **Theme**: *"Quantum computers will not replace classical supercomputers — they will augment them."*

This module situates quantum computing within the broader landscape of high-performance computing. We explore hybrid quantum-classical architectures, quantum simulation on HPC clusters, parallel quantum algorithms, communication complexity, and the roadmap to practical quantum advantage. We conclude with applications across physics, chemistry, finance, and AI, and discuss the societal and ethical implications.

By the end of this module, students will be able to:

1. Design hybrid quantum-classical algorithms that leverage HPC infrastructure
2. Simulate quantum circuits on classical supercomputers using tensor networks and state-vector methods
3. Evaluate the resource requirements for fault-tolerant quantum computing at scale
4. Analyze quantum communication protocols and quantum network architectures
5. Formulate a research plan for quantum computing applications in their field

---

## Slide Deck 5.1 — The HPC-Quantum Convergence

- **Slide 1**: Title — "The HPC-Quantum Convergence"
- **Slide 2**: Classical HPC: exascale computing — Summit, Frontier, Fugaku, Aurora
- **Slide 3**: The scaling challenge: Moore's law slowing, energy constraints, memory wall
- **Slide 4**: Quantum as a coprocessor: CPU + GPU + QPU — the heterogeneous architecture
- **Slide 5**: Quantum-classical interfaces: how classical control systems drive quantum hardware
- **Slide 6**: Scheduling quantum workloads: queuing systems, resource allocation, job migration
- **Slide 7**: Benchmarking: HPC benchmarks (HPL, HPCG) vs. quantum benchmarks (random circuit sampling)
- **Slide 8**: Hybrid workloads: quantum subroutines within classical HPC workflows
- **Slide 9**: The cloud quantum era: IBM Quantum, AWS Braket, Azure Quantum — quantum as a service
- **Slide 10**: Lab: set up a hybrid workflow — classical pre-processing, quantum subroutine, classical post-processing

---

## Slide Deck 5.2 — Quantum Simulation on Classical Supercomputers

- **Slide 1**: Title — "Quantum Simulation on Classical Supercomputers"
- **Slide 2**: Exact diagonalization: full Hilbert space — limited to ~20 qubits ($2^{20} \approx 10^6$ complex numbers)
- **Slide 3**: Density Matrix Renormalization Group (DMRG): 1D systems — matrix product states (MPS)
- **Slide 4**: Tensor network methods: MPS, PEPS, MERA — the classical simulation toolbox
- **Slide 5**: Tensor network contraction: the computational bottleneck — scaling with bond dimension and geometry
- **Slide 6**: Quantum supremacy experiments: Google Sycamore (2019) — 53 qubits, 200 seconds vs. 10,000 years (classical claim)
- **Slide 7**: Classical rebuttal: Wang et al. (2021) — tensor network simulation in days, not millennia
- **Slide 8**: The boundary: where quantum computers become indispensable — entanglement entropy and geometry
- **Slide 9**: HPC resources for quantum simulation: GPU acceleration, distributed tensor contraction
- **Slide 10**: Lab: simulate a 1D spin chain using DMRG on HPC resources

---

## Slide Deck 5.3 — Quantum Computing with Tensor Networks

- **Slide 1**: Title — "Quantum Computing with Tensor Networks"
- **Slide 2**: Tensor networks as a unifying framework: MPS, PEPS, MERA, tree tensor networks
- **Slide 3**: MPS (Matrix Product States): the language of 1D quantum systems
- **Slide 4**: PEPS (Projected Entangled Pair States): 2D systems — harder to contract
- **Slide 5**: Tensor network simulation of quantum circuits: gate-by-gate state evolution
- **Slide 6**: Bond dimension: the resource parameter — determines accuracy and cost
- **Slide 7**: Area laws vs. volume laws: entanglement determines simulation difficulty
- **Slide 8**: Quantum circuits that are hard to simulate classically: high depth, all-to-all connectivity
- **Slide 9**: Classical-quantum comparison: tensor networks vs. quantum hardware for simulation
- **Slide 10**: Lab: implement a tensor network simulation of a shallow quantum circuit

---

## Slide Deck 5.4 — Parallel Quantum Algorithms

- **Slide 1**: Title — "Parallel Quantum Algorithms"
- **Slide 2**: Parallelism in quantum computing: inherent parallelism of superposition vs. classical parallel processing
- **Slide 3**: Quantum parallelism: evaluating $f(x)$ for all $x$ simultaneously — the catch: measurement gives only one result
- **Slide 4**: Parallel Grover: searching distributed databases — multiple processors
- **Slide 5**: Parallel Shor: distributing the modular exponentiation — communication overhead
- **Slide 6**: Quantum distributed computing: networked quantum processors
- **Slide 7**: Quantum communication complexity: how much classical/quantum information to exchange
- **Slide 8**: Quantum random walks: parallel search on graphs — quadratic speedup over classical random walks
- **Slide 9**: Parallelization in HPC: MPI + quantum subroutines — hybrid parallelism
- **Slide 10**: Lab: implement a parallel search algorithm on a multi-processor classical system

---

## Slide Deck 5.5 — Quantum Communication and Networking

- **Slide 1**: Title — "Quantum Communication and Networking"
- **Slide 2**: Quantum communication: transmitting quantum states between distant nodes
- **Slide 3**: Quantum key distribution (QKD): BB84 protocol — unconditionally secure key exchange
- **Slide 4**: E91 protocol: entanglement-based QKD — device-independent security
- **Slide 5**: Quantum repeaters: extending the range of quantum communication — entanglement swapping
- **Slide 6**: The quantum internet: linking quantum computers over long distances
- **Slide 7**: Quantum teleportation: transmitting qubits using entanglement + classical communication
- **Slide 8**: Satellite QKD: Micius satellite (2017) — 1200 km quantum key distribution
- **Slide 9**: Quantum networks: routing, switching, and synchronization — open research challenges
- **Slide 10**: Lab: simulate BB84 and verify security against eavesdropping

---

## Slide Deck 5.6 — Quantum Algorithms for Linear Algebra

- **Slide 1**: Title — "Quantum Algorithms for Linear Algebra"
- **Slide 2**: HHL algorithm (2009): solving $Ax = b$ — exponential speedup under conditions
- **Slide 3**: HHL circuit: phase estimation on $A$, controlled rotation, inverse phase estimation
- **Slide 4**: Complexity: $O(\log N \cdot \kappa^2 / \epsilon)$ — logarithmic in matrix size
- **Slide 5**: Conditions: $A$ must be sparse, well-conditioned ($\kappa$ small), and state preparation must be efficient
- **Slide 6**: Practical limitations: output is a quantum state $|x\rangle$, not a classical vector
- **Slide 7**: Applications: linear systems, least squares, differential equations, optimization
- **Slide 8**: Quantum singular value transformation (QSVT): the unifying framework for quantum linear algebra
- **Slide 9**: Quantum machine learning via linear algebra: SVMs, PCA, clustering via QSVT
- **Slide 10**: Lab: implement HHL for a 2×2 system and analyze output fidelity

---

## Slide Deck 5.7 — Resource Estimation for Fault-Tolerant Quantum Computing

- **Slide 1**: Title — "Resource Estimation for Fault-Tolerant Quantum Computing"
- **Slide 2**: What do we need to count? Qubits, gates, circuit depth, time, energy
- **Slide 3**: Logical vs. physical qubits: $N_{\text{physical}} = N_{\text{logical}} \times \text{overhead}$
- **Slide 4**: Surface code overhead: ~1000–10000 physical qubits per logical qubit
- **Slide 5**: Shor's algorithm resource estimate: ~20 million physical qubits for 2048-bit RSA
- **Slide 6**: Molecular simulation: 100–1000 logical qubits for useful chemistry (VQE or QPE)
- **Slide 7**: Gate counts: T-gate count as the primary cost metric (non-transversal)
- **Slide 8**: Time estimates: algorithm runtime considering error correction cycles
- **Slide 9**: Energy and cooling: dilution refrigerators, cryogenic control electronics
- **Slide 10**: Lab: perform a resource estimate for a specific algorithm using published methods

---

## Slide Deck 5.8 — Quantum Computing for Physics Applications

- **Slide 1**: Title — "Quantum Computing for Physics Applications"
- **Slide 2**: Lattice gauge theories: simulating QCD on quantum hardware
- **Slide 3**: Real-time dynamics: classical methods struggle with real-time evolution (sign problem)
- **Slide 4**: Quantum field theory: discretizing continuous fields on quantum circuits
- **Slide 5**: Many-body physics: computing phase diagrams, correlation functions, entanglement entropy
- **Slide 6**: Topological phases: simulating anyons, topological order, and fractional quantum Hall states
- **Slide 7**: Quantum cosmology: early universe simulations on quantum computers
- **Slide 8**: Gravitational physics: holography, AdS/CFT, and quantum entanglement in gravity
- **Slide 9**: Current projects: FermiQ, QNMR, CQCD collaborations
- **Slide 10**: Lab: simulate the transverse-field Ising model using a variational ansatz

---

## Slide Deck 5.9 — Quantum Computing for Chemistry, Materials, and Finance

- **Slide 1**: Title — "Quantum Computing for Chemistry, Materials, and Finance"
- **Slide 2**: Quantum chemistry: drug discovery, catalyst design, battery materials
- **Slide 3**: Materials science: superconductors, topological insulators, photovoltaics
- **Slide 4**: Variational methods: VQE for ground state energy, excited states, reaction pathways
- **Slide 5**: Quantum Monte Carlo: eliminating the sign problem with quantum computers
- **Slide 6**: Finance: portfolio optimization, risk analysis, derivative pricing
- **Slide 7**: Quantum Monte Carlo for finance: pricing European/American options via quantum amplitude estimation
- **Slide 8**: Cryptocurrency: blockchain security in the quantum era
- **Slide 9**: Industry players: IBM, Google, IonQ, Rigetti, Quantinuum, Pasqal, 1QBit, QC Ware
- **Slide 10**: Lab: implement a quantum portfolio optimization using QAOA

---

## Slide Deck 5.10 — The Future: Roadmap, Ethics, and Your Research

- **Slide 1**: Title — "The Future: Roadmap, Ethics, and Your Research"
- **Slide 2**: The roadmap: NISQ (now) → Noisy Fault-Tolerant (~5–10 years) → Full FTQC (~10–20 years)
- **Slide 3**: Hardware competition: superconducting vs. trapped ions vs. neutral atoms vs. photonics vs. silicon spin
- **Slide 4**: Software stack: compilation, error correction, programming languages, compilers
- **Slide 5**: The "killer app" question: what problem will make quantum computing indispensable?
- **Slide 6**: Quantum advantage: useful, not just demonstrable — the distinction between sampling and solving
- **Slide 7**: Ethical considerations: cryptography breaking, surveillance, dual-use technologies
- **Slide 8**: Accessibility: quantum education, open-source tools, democratization of quantum computing
- **Slide 9**: Your research: identify a problem in your field that quantum computing could address
- **Slide 10**: Final thoughts: Feynman's prophecy fulfilled — we are building machines that simulate nature at its fundamental level

---

# Course Summary

| Module | Title | Hours | Key Algorithms/Concepts |
|--------|-------|-------|----------------------|
| 1 | Foundations: Classical Computation, History, Quantum Physics | 3 hrs | Turing machines, Shannon entropy, superposition, entanglement |
| 2 | The Quantum Formalism: Qubits, Gates, Mathematical Machinery | 3 hrs | Dirac notation, Pauli/Hadamard/CNOT gates, density matrices, channels |
| 3 | Quantum Algorithms and Applications | 3 hrs | QFT, Shor, Grover, VQE, QAOA, phase estimation, amplitude amplification |
| 4 | Error Correction, Fault Tolerance, and Quantum Machine Learning | 3 hrs | Stabilizer codes, surface code, threshold theorem, VQA, quantum kernels |
| 5 | HPC Integration and the Future | 3 hrs | Hybrid quantum-classical, tensor networks, resource estimation, applications |

**Total: 50 slides, 15 hours of instruction, ~10 lab sessions**

---

# Recommended Texts and Resources

1. **Nielsen & Chuang** — *Quantum Computation and Quantum Information* (10th Anniversary Edition) — the canonical textbook
2. **Preskill** — *Lecture Notes on Quantum Computation* (Caltech) — freely available, rigorous
3. **Feynman** — "Simulating Physics with Computers," Int. J. Theor. Phys. 21, 467 (1982) — the original motivation
4. **Mermin** — *Quantum Computer Science* — accessible mathematical treatment
5. **Watrous** — *The Theory of Quantum Information* — rigorous complexity-theoretic perspective
6. **Qiskit Textbook** — freely available, hands-on — https://qiskit.org/textbook
7. **PennyLane SDK** — quantum machine learning focused — https://pennylane.ai

---

*Course design inspired by Richard Feynman's pedagogical philosophy: physical intuition first, mathematical formalism second, and always anchored in what nature actually does.*