# 🧮 Quantum Computation
### From Classical Foundations to HPC Integration
**A Course for Undergraduate & Graduate Students**

---

## 📋 Course Outline

| Module | Topic |
|--------|-------|
| **1** | Foundations of Computation — the Feynman Perspective |
| **2** | From Classical to Quantum Information & Simulation |
| **3** | Qubits & Quantum Gates |
| **4** | Major Applications: QFT, QPE, Optimization, Simulation |
| **5** | QC–HPC Integration: Recent Developments |

---

# Module 1
# 🔬 Foundations of Computation
### *After Feynman Lectures on Computation (1985–1986)*

---

## 1.1 What Is Computation?

> *"What kind of computer are we going to use to simulate physics?"*
> — Richard P. Feynman, 1981

- **Computation** = physical process: information must be encoded in physical states
- Any physical system that can store, manipulate, and read out information can compute
- Classical computing is based on **bits**: deterministic 0 or 1
- The laws of physics ultimately determine the limits of what can be computed

---

## 1.2 Reversibility & Thermodynamics

**Landauer's Principle** (1961)
- Erasing 1 bit of information dissipates at least $k_B T \ln 2$ of energy
- Irreversible computation → mandatory heat generation

**Bennett's Reversible Computing** (1973)
- Any computation can be made thermodynamically reversible
- No energy cost for reversible logical operations

**Key insight:** Quantum mechanics is inherently reversible (unitarity) → opens path to energy-efficient computation

---

## 1.3 Limits of Classical Computation

| Concept | Classical | Implication |
|---------|-----------|-------------|
| **Church–Turing Thesis** | Any computable function can be computed by a Turing machine | Defines what is computable |
| **Complexity classes** | P, NP, NP-hard | Some problems are intractably hard |
| **Simulating physics** | Exponential cost for quantum systems | Classical computers hit a wall |

**Feynman's provocation (1982):** A classical computer simulating $n$ quantum particles needs $2^n$ states. *Nature computes quantum mechanically — so why not us?*

---

## 1.4 Information is Physical

```
Classical bit:     |0⟩ or |1⟩    — a light switch
Classical register: n bits → 2ⁿ possible states (one at a time)
Quantum register:  n qubits → superposition of all 2ⁿ states simultaneously
```

> *"Information is not a disembodied abstract entity; it is always tied to a physical representation."*
> — Rolf Landauer

---

# Module 2
# ⚛️ Transition to Quantum Information & Simulation

---

## 2.1 Why Quantum Computation?

**Three motivations:**

1. **Simulation** — Feynman's original proposal: simulate quantum systems efficiently
2. **Cryptography** — Shor's algorithm (1994) breaks RSA; quantum key distribution is provably secure
3. **Search & Optimization** — Grover's algorithm (1996) provides quadratic speedup

**Timeline of key ideas:**

```
1981 → Feynman proposes quantum simulator
1985 → Deutsch defines quantum Turing machine
1994 → Shor's factoring algorithm
1996 → Grover's search algorithm
2001 → First experimental 7-qubit quantum computer (NMR)
2019 → Google claims "quantum advantage" (53 qubits)
2023+ → Error-corrected logical qubits demonstrated
```

---

## 2.2 Classical vs. Quantum Simulation

| | Classical Simulation | Quantum Simulation |
|-|---------------------|-------------------|
| **State space** | $n$ bits → $n$ parameters | $n$ qubits → $2^n$ amplitudes |
| **Cost** | Exponential in system size | Polynomial (for quantum problems) |
| **Target problems** | Deterministic, discrete | Many-body physics, chemistry, QFT |
| **Hardware** | CPU/GPU clusters | Quantum processors |

**Example:** Simulating 50 electrons in a molecule
- Classical: $\sim 2^{50} \approx 10^{15}$ complex numbers → petabytes of memory
- Quantum: 50 qubits (in principle)

---

## 2.3 Quantum Information Basics

**Classical information unit:** bit ∈ {0, 1}

**Quantum information unit:** qubit

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \quad |\alpha|^2 + |\beta|^2 = 1$$

**Key quantum phenomena harnessed for computation:**

| Phenomenon | Description | Use in QC |
|-----------|-------------|-----------|
| **Superposition** | Qubit in multiple states at once | Parallel exploration |
| **Entanglement** | Correlations stronger than classical | Multi-qubit algorithms |
| **Interference** | Amplitudes add/cancel | Amplify correct answers |
| **Measurement** | Collapses to definite state | Read out results |

---

# Module 3
# 🔲 Qubits & Quantum Gates

---

## 3.1 The Qubit

**Physical implementations:**

| Platform | Qubit encoding | Typical coherence time |
|----------|---------------|----------------------|
| Superconducting circuits | Energy levels of Josephson junction | ~100 µs |
| Trapped ions | Electronic states of ions | ~seconds to minutes |
| Photonic | Polarization or path of photon | Room temp, fragile |
| Spin qubits | Electron/nuclear spin | ~ms to seconds |
| Topological | Non-Abelian anyons | Theoretically very long |

**Bloch sphere representation:**

$$|\psi\rangle = \cos\frac{\theta}{2}|0\rangle + e^{i\phi}\sin\frac{\theta}{2}|1\rangle$$

- North pole = $|0\rangle$, South pole = $|1\rangle$
- Any point on surface = valid single-qubit state

---

## 3.2 Single-Qubit Gates

All single-qubit gates are **2×2 unitary matrices** ($U^\dagger U = I$):

| Gate | Symbol | Matrix | Effect |
|------|--------|--------|--------|
| **Hadamard** | $H$ | $\frac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ | Creates superposition |
| **Pauli-X** | $X$ | $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ | Bit flip ($|0\rangle \leftrightarrow |1\rangle$) |
| **Pauli-Z** | $Z$ | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ | Phase flip |
| **Phase (S)** | $S$ | $\begin{pmatrix}1&0\\0&i\end{pmatrix}$ | $90°$ phase rotation |
| **T gate** | $T$ | $\begin{pmatrix}1&0\\0&e^{i\pi/4}\end{pmatrix}$ | $45°$ phase rotation |

---

## 3.3 Two-Qubit Gates & Entanglement

**CNOT (Controlled-NOT)** — the workhorse of quantum circuits:

$$\text{CNOT}|c\rangle|t\rangle = |c\rangle|t \oplus c\rangle$$

Matrix form:
$$\text{CNOT} = \begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&1\\0&0&1&0\end{pmatrix}$$

**Creating a Bell state (maximally entangled):**

```
|00⟩ → H⊗I → (|0⟩+|1⟩)/√2 ⊗ |0⟩ → CNOT → (|00⟩+|11⟩)/√2
```

No classical description of the two qubits separately can reproduce correlations of a Bell state.

---

## 3.4 Quantum Circuits

**Circuit model:** sequence of gates applied to a register of qubits

```
q0: ──H──●──────M──
         │
q1: ─────X──H──M──
```

**Universal gate sets** — a small set that can approximate *any* unitary:
- $\{H, T, \text{CNOT}\}$ is universal
- Analogous to NAND universality in classical computing

**Circuit depth:** number of sequential gate layers → proxy for runtime  
**Circuit width:** number of qubits → proxy for memory

---

## 3.5 Quantum Error & Noise

Real qubits are noisy. Key error types:

| Error | Description |
|-------|-------------|
| **Bit flip** | $|0\rangle \to |1\rangle$ (X error) |
| **Phase flip** | $|+\rangle \to |-\rangle$ (Z error) |
| **Decoherence** | Entanglement with environment |
| **Gate error** | Imperfect unitary application |

**Quantum Error Correction (QEC):**
- Shor (1995), Steane (1996): encode 1 logical qubit in 7+ physical qubits
- **Surface code** (leading approach): threshold ~1% physical error rate
- Current frontier: fault-tolerant logical qubits

---

# Module 4
# 🚀 Major Applications

---

## 4.1 Quantum Fourier Transform (QFT)

**Classical DFT** on $N$ points: $O(N \log N)$ with FFT

**Quantum Fourier Transform:**
$$\text{QFT}|j\rangle = \frac{1}{\sqrt{N}}\sum_{k=0}^{N-1} e^{2\pi i jk/N}|k\rangle$$

- Operates on $n = \log_2 N$ qubits
- Circuit depth: $O(n^2)$ gates — **exponentially more efficient**
- **Caveat:** reading out all amplitudes would collapse the state; useful only within larger algorithms (QPE, Shor's)

**Circuit structure:**
```
|j₁⟩ ──H──R₂──R₃──···──────────────── SWAP ──
|j₂⟩ ──────H──R₂──···──────── SWAP ──────────
|j₃⟩ ────────────H──···──────────────────────
⋮
```

---

## 4.2 Quantum Phase Estimation (QPE)

**Goal:** Given unitary $U$ and eigenstate $|u\rangle$ where $U|u\rangle = e^{2\pi i \varphi}|u\rangle$, estimate $\varphi$.

**Why it matters:**
- Core subroutine of Shor's algorithm
- Central to quantum chemistry (finding ground-state energies)
- Enables quantum simulation of Hamiltonian dynamics

**Algorithm sketch:**
1. Prepare $n$ ancilla qubits in $|0\rangle^{\otimes n}$, system in $|u\rangle$
2. Apply Hadamard to ancillas → superposition
3. Apply controlled-$U^{2^k}$ operations
4. Apply inverse QFT to ancillas
5. Measure ancillas → binary approximation of $\varphi$

**Precision:** $n$ ancilla qubits → $\varphi$ estimated to $n$ bits

---

## 4.3 Shor's Factoring Algorithm

**Problem:** Factor $N = p \times q$ (underlies RSA security)

**Classical best:** General number field sieve — sub-exponential $O(e^{(\ln N)^{1/3}})$

**Shor's algorithm:** $O((\log N)^3)$ — **polynomial!**

**Key steps:**
1. Reduce factoring to **period finding** (classical reduction)
2. Use **QFT** to find the period of $f(x) = a^x \bmod N$
3. Extract factors from the period (classical post-processing)

```
Classical pre/post-processing
        ↕
Quantum period finding (QPE + QFT)
```

> ⚠️ **Impact:** A sufficiently large quantum computer would break current public-key cryptography → post-quantum cryptography is an active research field (NIST standardization complete 2024)

---

## 4.4 Grover's Search Algorithm

**Problem:** Find a marked item in an unsorted database of $N$ items

| | Classical | Quantum (Grover) |
|-|-----------|-----------------|
| **Queries needed** | $O(N)$ | $O(\sqrt{N})$ |
| **Speedup type** | — | Quadratic |

**The oracle & diffusion operator:**

```
|ψ⟩ →  [Oracle Oƒ]  →  [Diffusion 2|ψ⟩⟨ψ|−I]  →  repeat ~√N times
```

Each iteration amplifies the amplitude of the marked state.

**Applications:**
- Combinatorial optimization (NP problems)
- Cryptanalytic attacks (reduces key security by half → AES-256 → 128-bit quantum security)

---

## 4.5 Quantum Optimization

**Variational Quantum Eigensolver (VQE)** — near-term algorithm
- Hybrid classical-quantum loop
- Parameterized quantum circuit (ansatz) minimizes $\langle \psi(\theta)|H|\psi(\theta)\rangle$
- Applications: molecular ground states, materials science

**Quantum Approximate Optimization Algorithm (QAOA)**
- Targets combinatorial problems (Max-Cut, TSP, scheduling)
- Alternating problem & mixer Hamiltonians
- Depth-$p$ circuits; performance improves with $p$

```
Classical optimizer (COBYLA, BFGS, etc.)
        ↑↓  (parameter updates / energy values)
Quantum processor (circuit evaluation)
```

**Current status:** NISQ-era algorithms show promise but quantum advantage over classical solvers not yet demonstrated at scale.

---

## 4.6 Quantum Simulation

**Digital quantum simulation:**
- Trotterize the Hamiltonian: $e^{-iHt} \approx \prod_k e^{-iH_k \Delta t}$
- Each term becomes a sequence of gates
- Error scales as $O(\Delta t^2)$ per Trotter step

**Analog quantum simulation:**
- Engineer a physical quantum system to mimic the target Hamiltonian
- Examples: cold atoms in optical lattices, trapped ions

**Target applications:**

| Domain | Problem | Quantum advantage |
|--------|---------|------------------|
| **Chemistry** | Reaction pathways, catalysis | Exact treatment of electron correlation |
| **Materials** | High-$T_c$ superconductors, batteries | Hubbard model simulation |
| **HEP** | Lattice gauge theories, QCD | Sign problem avoided |
| **Biology** | Photosynthesis, enzyme mechanisms | Quantum coherence effects |

---

# Module 5
# 🖥️ QC–HPC Integration
### *Recent Developments (2022–2025)*

---

## 5.1 The NISQ Era & Beyond

**NISQ** = Noisy Intermediate-Scale Quantum (Preskill, 2018)
- 50–1000 qubits, no full error correction
- Useful for variational/hybrid algorithms, quantum simulation
- Not yet "quantum advantage" for practical problems

**Post-NISQ roadmap (major vendors, 2024–2030):**

| Year | IBM Roadmap | Google Roadmap |
|------|------------|----------------|
| 2023 | Heron (133q) | ~1000 physical qubits |
| 2024 | Flamingo, modular architecture | Willow (105q, error-corrected) |
| 2025+ | 100k+ physical qubits (target) | Fault-tolerant logical qubits |
| 2029+ | Fault-tolerant quantum computing | Large-scale factoring |

---

## 5.2 Hybrid Quantum-Classical Computing

**Why hybrid?**
- Quantum hardware excels at specific subroutines
- Classical HPC handles pre/post-processing, optimization loops, error mitigation

**Architecture patterns:**

```
┌─────────────────────────────────────────────┐
│              HPC Cluster                     │
│  ┌──────────┐    ┌──────────┐               │
│  │ CPU Nodes│←──→│GPU Nodes │               │
│  └────┬─────┘    └──────────┘               │
│       │ classical ↕ quantum interface        │
│  ┌────▼─────────────────────────────────┐   │
│  │       Quantum Processing Unit (QPU)   │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

**Latency challenge:** QPU gate times ~50ns, but classical communication overhead ~µs–ms → limits tightly-coupled hybrid loops

---

## 5.3 QC–HPC Integration Initiatives

**National & international programs:**

| Program | Country | Focus |
|---------|---------|-------|
| **NQIA / DARPA Quantum** | USA | Fault-tolerant QC, sensing |
| **Quantum Flagship** | EU | €1B program, full stack research |
| **Q-NEXT, QSC** | USA (DOE) | HPC+QC co-design at national labs |
| **QuEra / Pasqal collaborations** | USA/France | Neutral-atom QPU integration |
| **RIKEN/Fugaku+QPU** | Japan | Supercomputer-QPU co-design |

**Cloud QC platforms with HPC integration:**
- IBM Quantum + IBM HPC (Qiskit Runtime)
- AWS Braket + EC2
- Azure Quantum + Azure HPC
- Google Cloud + Google QPU

---

## 5.4 Quantum Error Mitigation (Near-Term)

Full QEC is years away. Current mitigation strategies:

| Technique | Idea | Overhead |
|-----------|------|----------|
| **Zero-Noise Extrapolation (ZNE)** | Run at multiple noise levels, extrapolate to zero | 3–10× circuit runs |
| **Probabilistic Error Cancellation** | Sample quasi-probability decomposition of error inverse | Exponential in error rate |
| **Symmetry Verification** | Post-select on physical symmetries | Shots overhead |
| **Clifford Data Regression** | Learn noise model, subtract classically | Classical compute cost |
| **Dynamical Decoupling** | Pulse sequences that average out environmental noise | Pulse overhead |

**IBM's 2023 result:** Error-mitigated 127-qubit circuits produced classically-verifiable results on utility-scale problems.

---

## 5.5 Google Willow & Logical Qubits (2024)

**Google Willow chip (December 2024):**
- 105 physical qubits
- First demonstration of **below-threshold error correction**: adding more qubits *reduces* logical error rate
- Surface code: $d=3,5,7$ codes, error rates suppressed $\Lambda \approx 2.14\times$ per code distance
- Random Circuit Sampling benchmark: classical simulation estimated at $10^{25}$ years on current supercomputers

**Key milestone:** Logical qubit error rate below physical qubit error rate — a requirement for scalable fault-tolerant QC

---

## 5.6 QC for Scientific HPC Workloads

**Most promising near-term HPC use cases:**

```
High Priority
├── Quantum chemistry (VQE, QPE for molecules)
├── Materials science (band structure, defects)
├── Linear systems (HHL algorithm — caveats apply)
└── Monte Carlo acceleration (quantum walk speedups)

Medium Priority
├── Optimization (QAOA for combinatorial problems)
├── Machine learning (quantum kernels, sampling)
└── Fluid dynamics (lattice Boltzmann on QPU)

Longer Term
├── Cryptanalysis (Shor's at scale)
├── Logistics & finance (quadratic speedups)
└── Drug discovery pipelines
```

---

## 5.7 Programming Models & Frameworks

| Framework | Language | Target hardware | Focus |
|-----------|----------|----------------|-------|
| **Qiskit** (IBM) | Python | IBM QPU, simulators | Full stack, widely used |
| **Cirq** (Google) | Python | Google, simulators | Low-level circuit control |
| **PennyLane** (Xanadu) | Python | Hardware-agnostic | Quantum ML, autodiff |
| **Braket** (AWS) | Python | Multi-vendor | Cloud deployment |
| **CUDA-Q** (NVIDIA) | C++/Python | GPU + QPU hybrid | HPC integration |
| **OpenQASM 3** | Assembly-like | Hardware-agnostic | Circuit specification |

**NVIDIA CUDA-Q** — emblematic of QC–HPC convergence:
- Extends CUDA programming model to QPUs
- Quantum kernels compiled alongside GPU kernels
- Targets supercomputer-scale hybrid workloads

---

# 📝 Summary & Takeaways

---

## What We've Covered

```
Feynman (1981)          Quantum gates          QFT / QPE
"Simulate physics       |ψ⟩ = α|0⟩ + β|1⟩     Shor / Grover
 with physics"          Unitary evolution       VQE / QAOA
      ↓                       ↓                     ↓
Classical limits      Qubit hardware         Hybrid QC–HPC
Church–Turing         Error & noise          CUDA-Q, Qiskit
Reversibility         QEC roadmap            National programs
```

**The big picture:** Quantum computing is not a replacement for classical HPC — it is a *co-processor* for problems with inherent quantum structure.

---

## Key Equations to Know

| Formula | Meaning |
|---------|---------|
| $\|\psi\rangle = \alpha\|0\rangle + \beta\|1\rangle$ | General qubit state |
| $\|\alpha\|^2 + \|\beta\|^2 = 1$ | Normalization |
| $U^\dagger U = I$ | Unitarity (reversibility) |
| $\text{QFT}\|j\rangle = \frac{1}{\sqrt{N}}\sum_k e^{2\pi ijk/N}\|k\rangle$ | Quantum Fourier Transform |
| $\langle\psi(\theta)\|H\|\psi(\theta)\rangle \geq E_0$ | Variational principle (VQE) |
| $k_B T \ln 2$ | Landauer limit for bit erasure |

---

## Recommended Reading

**Textbooks:**
- Nielsen & Chuang, *Quantum Computation and Quantum Information* (2000) — the bible
- Feynman, *Feynman Lectures on Computation* (1996)
- Preskill, *Lecture Notes on Quantum Information* (online, free)

**Papers:**
- Feynman (1982), *Simulating Physics with Computers*, Int. J. Theor. Phys.
- Shor (1994), *Algorithms for Quantum Computation*, FOCS
- Grover (1996), *A Fast Quantum Mechanical Algorithm for Database Search*, STOC
- Arute et al. (2019), *Quantum supremacy using a programmable superconducting processor*, Nature
- Acharya et al. (2024), *Quantum error correction below the surface code threshold*, Nature (Google Willow)

**Online platforms:**
- IBM Quantum Experience (free QPU access)
- Quirk (browser-based circuit simulator)
- [quantumcomputing.stackexchange.com](https://quantumcomputing.stackexchange.com)

---

## 🔭 Open Questions for Discussion

1. What does "quantum advantage" really mean, and has it been achieved?
2. Is Grover's quadratic speedup ever practically relevant for real databases?
3. How does quantum error correction change the resource estimates for Shor's algorithm?
4. What is the "quantum volume" metric, and what does it measure?
5. If we had a fault-tolerant quantum computer today, what would be the *first* practical problem we'd solve?

---

*Slides prepared for a quantum computation course for undergraduate/graduate students.*
*Format: HackMD Markdown — paste directly into [hackmd.io](https://hackmd.io)*
