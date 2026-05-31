# Quantum Computing for Scientists: A Graduate Course
### *Or, as Feynman might say: "What nature doesn't know how to do, we must do ourselves — but let's ask nature to do the doing."*

---

## Course Overview

| Item | Detail |
|------|--------|
| **Level** | Graduate (MSc/PhD) — science background (physics, maths, CS, chemistry) |
| **Duration** | 15 weeks · 3 hours/week (one extended lecture-lab) |
| **Prerequisites** | Linear algebra (tensor products, eigen-decomposition), basic quantum mechanics (Dirac notation, Hermitian operators), probability theory |
| **Tools** | Python, Qiskit, Qutip, NumPy, PyTorch/JAX (for QML modules), SLURM/cluster basics |
| **Pedagogy** | Derivation-first · visual intuition · simulation-lab hybrid · every 3-hr slot = 2h theory + 1h hands-on |

---

## Module 1 — Foundations & History: *From Turing to Feynman*

**Module Key Summary:** *Establish the physical nature of computation. Show why classical computing hits a wall — both in principle (reversibility, Landauer's principle) and practice (simulation of quantum many-body systems). Plant the seed: if nature is quantum, computation should be too.*

### Slide Decks (10)

| # | Slide Title | Core Content | Lab / Activity |
|---|------------|-------------|----------------|
| 1.1 | **What Is Computation, Physically?** | Turing machine as an abstract machine; Landauer's principle; erasure costs $k_B T \ln 2$; computation as physical process | Thought experiment: "Could a Maxwell's demon compute?" |
| 1.2 | **The Classical Bit Is a Lie (and a Useful One)** | Boolean logic; NAND as universal gate; CMOS energy scaling limits; Bennett's reversible computation | Build a reversible (Toffoli) gate in Logisim |
| 1.3 | **The Crisis That Birthed QC: Simulating Nature** | Feynman's 1982 insight — exponential Hilbert space; the $2^N$ wall; why classical Monte Carlo fails for fermions | Numerical exercise: store state vector for $N=20$ qubits in memory |
| 1.4 | **A Brief History: Benioff → Deutsch → Shor** | Timeline: 1980 Benioff QC model, 1985 Deutsch universal QC, 1993 Bernstein-Vazirani, 1994 Shor's algorithm, 1998 experimental NMR QC | Literature discussion: "What made Shor's paper different?" |
| 1.5 | **The Church-Turing Thesis — and Its Quantum Extension** | Physical Church-Turing thesis; strong vs. weak; BQP class intuition; complexity landscape (P ⊆ BPP ⊆ BQP ⊆ PSPACE) | Read Shor's 2002 "Why I'm optimistic" excerpt |
| 1.6 | **The Qubit: Not a Bit With Feelings** | Two-level quantum system; Dirac notation; $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$; normalization; global vs. relative phase | Bloch sphere visualisation in Python |
| 1.7 | **The Bloch Sphere: Your New Best Friend** | Mapping $(\alpha, \beta) \to (\theta, \phi)$; pure states as surface points; mixed states inside; geometric intuition for rotations | Interactive Bloch sphere with Jupyter widget |
| 1.8 | **Postulates of Quantum Mechanics (The Working Set)** | State vector → Unitary evolution → Projective measurement → Composite systems (tensor product) | Worked examples: prepare, evolve, measure $|+\rangle$, $|-\rangle$, $|i\rangle$ |
| 1.9 | **Measurement: The Act That Changes Everything** | Born rule; projective vs. POVM; collapse; no-cloning theorem (proof sketch) | Qiskit: measure in X and Z bases — compare statistics |
| 1.10 | **Module 1 Capstone: Build Your First "Quantum" Simulator** | Numpy eigenvalue problem: simulate a 3-qubit spin chain Hamiltonian; compute expectation values vs. exact diagonalisation | Hand-on: Python simulation of Heisenberg chain (3 spins) |

**Module 1 Objectives:**
- Derive Bloch-sphere coordinates from arbitrary $\alpha, \beta$
- State all four working postulates of QM and apply them to single-qubit examples
- Explain *why* classical computers cannot efficiently simulate quantum systems
- Compute no-cloning impossibility from linearity of quantum evolution

---

## Module 2 — Quantum Gates & Circuits: *The Engineer's Toolkit*

**Module Key Summary:** *Translate formalism into circuits. Learn the gate vocabulary. Understand how quantum interference — not just superposition — does the computational work. Build mental models for multi-qubit operations and identify the universal gate set.*

### Slide Decks (10)

| # | Slide Title | Core Content | Lab / Activity |
|---|------------|-------------|----------------|
| 2.1 | **Single-Qubit Gates as Rotations** | $X, Y, Z, H, S, T$ as rotation matrices; Euler angle decomposition; $R_x(\theta), R_y(\theta), R_z(\theta)$ | Qiskit: compile arbitrary single-qubit unitary from $R_z$-$R_y$-$R_z$ |
| 2.2 | **The Hadamard: Creating Superposition (and Interference)** | $H|0\rangle = |+\rangle$, $H|1\rangle = |-\rangle$; $H$ twice = identity; interference as gate cancellation | Circuit: two-path interference experiment |
| 2.3 | **Multi-Qubit Gates: CNOT, CZ, SWAP** | Controlled operations; truth tables; matrix representations; SWAP decomposition into 3 CNOTs | Qiskit: decompose arbitrary two-qubit gate |
| 2.4 | **Entanglement: Einstein's "Spooky" Resource** | Bell states; Schmidt decomposition (intuitive); tensor product structure; monogamy of entanglement | Qiskit: create all 4 Bell states; measure Bell inequalities (CHSH) |
| 2.5 | **The Universal Gate Set** | {H, T, CNOT} universality; Solovay-Kitaev intuition; why T is the "expensive" gate | Approximate $R_z(\pi/7)$ to depth-5 using {H, T} |
| 2.6 | **Quantum Circuits: Wiring the Universe** | Circuit diagram syntax; depth vs. width; gate counting; circuit equivalence | Convert 3 circuit representations of the same unitary |
| 2.7 | **Teleportation: Sending Information Without Sending Matter** | Bell measurement; classical communication channel; state reconstruction; no-FTL paradox resolution | Qiskit: full teleportation circuit with measurement |
| 2.8 | **Superdense Coding & Other "Paradoxes"** | Sending 2 classical bits via 1 qubit + shared entanglement; protocol walkthrough | Qiskit: superdense coding circuit |
| 2.9 | **Density Matrices & Mixed States (Practitioner's View)** | Pure vs. mixed; partial trace; decoherence channels (amplitude, phase flip); Kraus operators | Qutip: simulate amplitude-damping channel on a qubit |
| 2.10 | **Module 2 Capstone: Build a Quantum Circuit Compiler** | Given a unitary matrix, decompose into {H, T, CNOT}; validate fidelity; benchmark depth | Python: 2-qubit unitary decomposition (Braun-Kaufman method) |

**Module 2 Objectives:**
- Construct any single-qubit unitary from rotation gates; decompose arbitrary 2-qubit gates into {H, T, CNOT}
- Compute entanglement entropy of Bell states and product states
- Execute and interpret teleportation and superdense coding protocols
- Model decoherence using Kraus operators and trace out subsystems

---

## Module 3 — Key Algorithms: *Where the Magic Happens*

**Module Key Summary:** *Study the algorithms that prove quantum advantage. Each algorithm is a masterclass in a different technique: interference (Deutsch-Jozsa), amplitude amplification (Grover), period-finding (Shor), phase estimation (QPE). The unifying thread: quantum interference extracts global properties exponentially faster.*

### Slide Decks (10)

| # | Slide Title | Core Content | Lab / Activity |
|---|------------|-------------|----------------|
| 3.1 | **The Quantum Algorithm Blueprint** | Oracle model; query complexity; phase kickback; constructive/destructive interference as algorithmic engine | Identify the "blueprint" in Deutsch-Jozsa, Grover, Shor |
| 3.2 | **Deutsch-Jozsa: The Prototype** | 1-query vs. $2^{N-1}+1$ classical query; phase oracle; interference proof | Qiskit: DJ algorithm for N=3; constant vs. balanced oracle |
| 3.3 | **Bernstein-Vazirani: Hiding a Secret** | Hidden string $s$; single query reveals $s$; comparison to DJ | Qiskit: BV algorithm; verify with different hidden strings |
| 3.4 | **Quantum Fourier Transform (QFT)** | Discrete Fourier transform on amplitudes; circuit construction ($O(N^2)$ gates); inverse QFT; period-finding connection | Qiskit: QFT on 3 qubits; verify period detection |
| 3.5 | **Shor's Algorithm — Part I: Factoring as Period Finding** | Reduce factoring to period-finding; $f(x) = a^x \bmod N$; classical post-processing (continued fractions) | Classical Python: simulate period-finding for small $N$ |
| 3.6 | **Shor's Algorithm — Part II: The Quantum Circuit** | QFT-based period estimation; modular exponentiation circuit; EDP (elementary divisors problem) | Qiskit: Shor's for $N=15$ (using QCVV decomposition for exp) |
| 3.7 | **Grover's Search: Amplitude Amplification** | Unstructured search $O(\sqrt{N})$ vs. classical $O(N)$; oracle + diffusion operator; geometric interpretation | Qiskit: Grover for N=4 and N=8; verify quadratic speedup |
| 3.8 | **Phase Estimation & Applications** | Eigenvalue extraction; Hamiltonian simulation connection; precision scaling; foundation for Shor | Qiskit: QPE on a known unitary; verify eigenphase |
| 3.9 | **HHL Algorithm: Solving Linear Systems** | $Ax = b$ in $O(\log N)$; conditions (sparsity, condition number $\kappa$); state preparation; limitations | Python: simulate HHL for 2×2 system; analyse accuracy |
| 3.10 | **Module 3 Capstone: Algorithm Showdown** | Benchmark DJ, BV, Grover, Shor; compare query complexity vs. classical; measure success probability | Write a comparison report + Qiskit notebooks |

**Module 3 Objectives:**
- Prove the query complexity advantage of Deutsch-Jozsa and Bernstein-Vazirani
- Implement and explain Shor's algorithm as QFT + modular exponentiation
- Construct Grover's diffusion operator geometrically; derive $O(\sqrt{N})$ query complexity
- Explain HHL's conditions, runtime dependence on $\kappa$, and output limitations

---

## Module 4 — Error Correction & Noisy Quantum Computing: *Nature Fights Back*

**Module Key Summary:** *Quantum states are fragile. This module introduces the physics of noise, the no-cloning constraint that makes error correction non-trivial, and the three landmark codes (3-bit, 3-phase, Shor). Establish the threshold theorem intuition — you can beat noise if it's weak enough.*

### Slide Decks (10)

| # | Slide Title | Core Content | Lab / Activity |
|---|------------|-------------|----------------|
| 4.1 | **The Decoherence Problem: Why Qubits Die** | $T_1$ (relaxation), $T_2$ (dephasing); physical mechanisms (thermal, magnetic, charge noise); error rate landscape (superconducting ~$10^{-3}$, trapped ion ~$10^{-4}$) | Read IBM Quantum error rate dashboard; tabulate $T_1, T_2$ for 5 real devices |
| 4.2 | **Why You Can't Just Copy** | No-cloning theorem (proof); why classical error correction doesn't work; syndrome measurement as indirect information extraction | Exercise: show that cloning would violate linearity |
| 4.3 | **The 3-Qubit Bit-Flip Code** | $|0_L\rangle = |000\rangle$, $|1_L\rangle = |111\rangle$; syndrome measurement; majority vote; correction circuit | Qiskit: encode, flip, detect, correct |
| 4.4 | **The 3-Qubit Phase-Flip Code** | $|0_L\rangle = |+++\rangle$, $|1_L\rangle = |---\rangle$; Hadamard basis; $Z$ errors become $X$ errors in $H$ basis | Qiskit: phase-flip code; verify $Z$ error correction |
| 4.5 | **The Shor Code: 9 Qubits Against Everything** | Concatenation: bit-flip + phase-flip; 9-qubit logical states; syndrome extraction for $X$ and $Z$ errors | Circuit diagram exercise: Shor code syndrome extraction |
| 4.6 | **The Steane Code: A CSS Code** | [[7,1,3]] code; stabilizer formalism (intuitive); $C_4$ and $Z_4$ stabilizers; transversal gates; fault tolerance intuition | Qiskit: implement Steane code encoder |
| 4.7 | **Stabilizer Formalism (The Working Lens)** | Pauli group; stabilizer states; stabilizer circuits; Gottesman-Knill theorem; why classical simulation is easy for Clifford gates | Qiskit: simulate stabilizer circuits with Aer |
| 4.8 | **The Threshold Theorem** | Error rate threshold $p < p_{th}$; concatenation codes; surface code intuition; 2D layout; overhead estimates (~1000 physical → 1 logical) | Calculate overhead: if $p_{th} \sim 10^{-3}$ and physical error $10^{-4}$, how many levels? |
| 4.9 | **Characterising Noise: Tomography & Process Tomography** | Single-qubit state tomography (Module 1 revisit); process matrix $\chi$; χ-matrix reconstruction; randomized benchmarking | Qiskit: randomized benchmarking on real device |
| 4.10 | **Module 4 Capstone: Build a Fault-Tolerant Primitive** | Implement a logical CNOT on the Steane code; simulate with noise; compute logical error rate vs. physical error rate | Qiskit Terra: noisy simulation of logical gate |

**Module 4 Objectives:**
- Execute syndrome extraction for 3-qubit bit-flip, phase-flip, and Shor codes
- Identify stabilizer generators for CSS codes; verify commutation relations
- State the threshold theorem and estimate physical-to-logical qubit overhead
- Perform randomized benchmarking on real quantum hardware

---

## Module 5 — Quantum Machine Learning & HPC Integration: *The Frontier*

**Module Key Summary:** *Where quantum meets classical intelligence. Variational quantum algorithms (VQAs) bridge NISQ-era hardware with ML workflows. This module covers quantum neural networks, quantum kernel methods, and — crucially — how to integrate quantum processors into HPC clusters via hybrid quantum-classical workflows.*

### Slide Decks (10)

| # | Slide Title | Core Content | Lab / Activity |
|---|------------|-------------|----------------|
| 5.1 | **ML Meets QC: Why Combine Them?** | VQA paradigm; parameterised quantum circuits as learnable models; hybrid optimisation loop; quantum advantage for ML — what's realistic? | Identify which ML tasks have quantum speedup claims vs. hype |
| 5.2 | **Variational Quantum Eigensolver (VQE)** | Energy minimisation ansatz; Hamiltonian decomposition into Pauli terms; classical optimiser loop; ansatz design (UCC, hardware-efficient) | Qiskit: VQE for H₂ molecule ground state |
| 5.3 | **Quantum Approximate Optimization Algorithm (QAOA)** | MaxCut formulation; $|\gamma, \beta\rangle$ ansatz; $p$ layers; connection to adiabatic QC | Qiskit: QAOA for MaxCut on 4-node graph |
| 5.4 | **Variational Quantum Classifier (VQC)** | Encoding data (amplitude, angle); trainable rotation layers; measurement as classification; barren plateaux problem | Qiskit: VQC on Iris dataset (binary); measure barren plateau scaling |
| 5.5 | **Quantum Kernels & SVM** | $\kappa(x_i, x_j) = |\langle\phi(x_i)|\phi(x_j)\rangle|^2$; feature maps; quantum kernel matrix estimation; when are quantum kernels superior? | Python: compare quantum vs. RBF kernel on synthetic data |
| 5.6 | **Barren Plateaux & Expressibility** | Gradient vanishing in deep circuits; entangling vs. non-entangling ansatz; locality of cost functions; how to design trainable circuits | Experiment: plot gradient norm vs. circuit depth |
| 5.7 | **Quantum Natural Gradient & Optimisers** | Fubini-Study metric tensor; QNG; SPSA optimiser; Adam for quantum; convergence comparison | Qiskit: compare SPSA vs. Adam on VQE |
| 5.8 | **Hybrid Quantum-Classical Workflows on HPC** | QPU-as-accelerator model; job scheduling (SLURM); async optimiser loops; checkpointing; scaling to 1000s of parameter updates | Design a SLURM job script for VQE with 500 optimisation steps |
| 5.9 | **HPC + QC: Distributed Quantum Simulation** | Distributed tensor networks; MPI for quantum state vectors; GPU acceleration (CuQuantum); scaling to 40+ qubits | Qiskit + PyTorch: train a quantum neural net across GPU cluster |
| 5.10 | **Capstone: End-to-End VQA Pipeline** | VQE or VQC on real hardware; full HPC job; report on fidelity/accuracy vs. classical baseline; critique the result | Complete project: write-up + reproducibility notebook |

**Module 5 Objectives:**
- Implement VQE for molecular Hamiltonians and QAOA for combinatorial optimisation
- Design a variational quantum classifier; diagnose and mitigate barren plateaux
- Compute and evaluate quantum kernel matrices; compare with classical kernels
- Deploy a hybrid VQA workflow on an HPC cluster using SLURM job scheduling

---

## Logical Progression Map

```
Module 1: Foundations & History
    │  "Why do we need quantum computing? Because nature is quantum."
    │
    ▼
Module 2: Quantum Gates & Circuits
    │  "Now you have qubits — here's how to manipulate them."
    │
    ▼
Module 3: Key Algorithms
    │  "Now let's do something useful with those gates."
    │
    ▼
Module 4: Error Correction
    │  "Reality is noisy — here's how to fight back."
    │
    ▼
Module 5: QML & HPC Integration
    │  "Now let's use noisy intermediate-scale quantum devices
    │   to solve real problems on a real supercomputer."
```

---

## Recommended Texts & References

| Priority | Reference | Why |
|----------|-----------|-----|
| **Primary** | Nielsen & Chuang, *Quantum Computation and Quantum Information* (10th Anniv. Ed.) | The bible |
| **Supplement** | Preskill, *Lecture Notes on Quantum Computation* (Caltech) | Free online; unmatched clarity |
| **Algorithms** | Watrous, *Theory of Quantum Information* | Complexity-theoretic rigour |
| **QML** | Biamonte et al., *Quantum Machine Learning*, Nature 549, 195 (2017) | Foundational review |
| **HPC Integration** | Endo et al., *Hybrid Quantum-Classical Computing*, PRX Quantum 2, 030200 (2021) | Practical workflow guide |
| **Experimental** | Arute et al., *Quantum Supremacy Using a Programmable Superconducting Processor*, Nature 574, 505 (2019) | Sycamore paper |

---

## Assessment Scheme

| Component | Weight |
|-----------|--------|
| Weekly simulation labs (15 total, best 12 count) | 30% |
| Mid-term: derivations + circuit design (Modules 1–2) | 20% |
| Algorithm implementation project (Module 3) | 20% |
| Final project: VQA on HPC cluster with real QPU access (Module 5) | 30% |

---

*This course is designed so that by the end, a graduate student can — given a Hamiltonian or a dataset — walk into a quantum lab or HPC cluster and build something that runs on real quantum hardware. Not just simulate. **Run.** That's the Feynman standard: if you can't make it go, you don't understand it.*