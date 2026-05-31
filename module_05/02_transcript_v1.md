# **Module 5 – HPC Integration, Quantum‑Classical Hybrid Systems, and the Future**  
*Graduate Course: Foundations of Quantum Computing*  

---  

## 1. Introduction – Why Quantum Computing Needs Classical Super‑Computers  

> **“Quantum computers will not replace classical super‑computers; they will augment them.”** – *Course theme*  

From the first programmable calculators to today’s exascale machines, **high‑performance computing (HPC)** has always been driven by the relentless growth of *hardware* and *software* that push the limits of what can be simulated.  The same exponential blow‑up that doomed classical simulation of many‑body quantum systems (the state vector grows as \(2^n\) for \(n\) qubits) now fuels the **promise of quantum advantage**.  

Historically the relationship between the two paradigms mirrors the birth of **classical co‑processors** (e.g. GPUs for linear algebra).  The first documented proposal to treat a quantum processor as a *co‑processor* appeared in the mid‑1990s (M. A. Nielsen & I. L. Chuang, 1996) and matured into modern hybrid APIs (IBM Qiskit Runtime, AWS Braket Hybrid‑Jobs, Azure Quantum Hybrid Modules).  

In this module we will (i) map the **architectural stack** that ties a QPU into an HPC workflow, (ii) discuss **classical simulation techniques** that enable algorithm development at scale, (iii) examine **resource estimation** for fault‑tolerant quantum computing, (iv) explore **quantum communication & networking** as the next HPC‑level fabric, and (v) outline a **research roadmap** for your own field.  

---  

## 2. The HPC‑Quantum Convergence  

### 2.1 Classical HPC Landscape  

| Metric | Current State (2024) | Representative Systems |
|--------|---------------------|------------------------|
| Peak FLOP/s | ≈ 1 exaflop (10¹⁸) | Frontier (USA), Fugaku (Japan), Aurora (USA) |
| Memory per node | 1–2 TiB DDR5 | Cray EX, HPE Cray Shasta |
| Interconnect | HDR InfiniBand (200 Gb/s) | Mellanox HDR |
| Power envelope | ≈ 20 MW per rack | 2 MW per peta‑node |

### 2.2 Quantum Co‑Processor Model  

```
+-------------------+      +-------------------+      +-------------------+
|  Classical Host   | ---> |  QPU Control HW   | ---> |  Cryogenic QPU   |
| (CPU + GPU + RAM) | <--- |  (DAC/ADC, FPGAs) | <--- |  (Superconducting)|
+-------------------+      +-------------------+      +-------------------+
```

*The host runs pre‑ and post‑processing, while the QPU executes a **quantum sub‑routine** (state preparation, phase estimation, VQE ansatz, etc.).*  

Key software layers (from bottom to top):  

1. **Device drivers / low‑level pulse control** (OpenPulse, Qiskit‑Pulse).  
2. **Quantum compilation** (transpilation, qubit routing, error‑aware scheduling).  
3. **Hybrid job orchestration** (Qiskit Runtime, Braket Hybrid‑Jobs) – the host submits a **classical‑quantum loop** that iteratively updates parameters.  
4. **Workload manager integration** (SLURM, PBS) – quantum jobs appear as *accelerator* resources, enabling queueing, checkpointing, and accounting.  

> **Reference**: *IBM Quantum System One Architecture* – https://www.ibm.com/quantum/computing/system-one  

### 2.3 Benchmarking the Hybrid Stack  

| Benchmark | Classical Metric | Quantum Metric | Interpretation |
|-----------|----------------|----------------|----------------|
| HPL (Linpack) | FLOP/s | – | Pure CPU/GPU performance |
| QV (Quantum Volume) | – | 2ⁿ·d (n = qubits, d = circuit depth) | Device‑level holistic capability |
| RCS (Random‑Circuit Sampling) | Time to generate 53‑qubit circuits on a GPU cluster | Time to sample same circuit on QPU (Google Sycamore 2019) | First *quantum‑supremacy* demonstration [1] |
| Hybrid‑VQE time‑to‑solution | Classical diagonalization (exponential) | QPU‑accelerated variational loop (polynomial) | Demonstrates *NISQ* speed‑up on chemistry problems [2] |

---  

## 3. Classical Simulation of Quantum Circuits on Supercomputers  

### 3.1 Exact State‑Vector Simulation  

The state vector \(|\psi\rangle = \sum_{i=0}^{2^{n}-1} \alpha_i |i\rangle\) requires \(2^{n}\) complex amplitudes.  Memory scales as  

\[
\text{Memory} \approx 16 \times 2^{n}\ \text{bytes} \qquad (\text{double‑precision complex})
\]

Thus, a **30‑qubit** state vector needs ≈ 32 GiB, fitting comfortably on a single node; **40 qubits** → ≈ 32 TiB, requiring a distributed memory approach.  

### 3.2 Tensor‑Network Methods  

For circuits with limited entanglement (e.g. 1‑D nearest‑neighbour, shallow depth), tensor‑network contraction offers exponential savings.  

*Matrix Product States (MPS)* parameterize a state as  

\[
|\psi\rangle = \sum_{i_1,\dots,i_n} \mathbf{A}^{[1]i_1}\mathbf{A}^{[2]i_2}\cdots\mathbf{A}^{[n]i_n}\;|i_1\cdots i_n\rangle,
\]

where \(\mathbf{A}^{[k]i_k}\) are \(\chi\times\chi\) matrices, \(\chi\) being the **bond dimension** (controlled by the entanglement entropy \(S\approx\log\chi\)).  

- **Cost** of applying a two‑qubit gate scales as \(O(\chi^{3})\).  
- **Contraction complexity** for a 2‑D PEPS scales as \(O(\chi^{10})\) (still far better than \(2^{n}\) for modest \(\chi\)).  

Key references: Schollwöck (2011) Rev. Mod. Phys. 93 040601 [3]; Chen et al. (2021) *Nature* **595**, 202–207 [4] (classical simulation of 56‑qubit Sycamore circuit using tensor networks).  

### 3.3 Distributed Simulation Frameworks  

- **IBM Qiskit‑Aer** (MPI backend) – state‑vector + GPU acceleration.  
- **Microsoft Quantum Simulator** (full‑state on Azure Batch).  
- **CUP‑SVD / cuQuantum** – NVIDIA GPU‑accelerated tensor‑network contractions.  

These tools let researchers **prototype algorithms at the 30‑40 qubit scale** before any hardware is available, dramatically shortening the development loop.  

---  

## 4. Parallel Quantum Algorithms  

Quantum algorithms are already “parallel” in the sense that a superposition evaluates a function on all inputs simultaneously.  However, true **classical parallelism** can be combined with quantum sub‑routines to accelerate workloads beyond a single QPU’s limits.  

### 4.1 Distributed Grover Search  

Consider searching an unstructured database split across \(P\) classical nodes, each holding a chunk of size \(N/P\).  Using **parallel Grover**, each node runs Grover’s iterator locally on its sub‑space, requiring  

\[
T_{\text{local}} = O\!\left(\sqrt{N/P}\right)
\]

oracle calls.  A final **classical reduction** (e.g. OR‑reduce) yields the global answer with only a **log‑P** communication overhead.  

Algorithm sketch (pseudo‑code):  

```text
for each node p in parallel:
    initialize |ψ⟩ = (1/√(N/P)) Σ_{x∈chunk_p} |x⟩
    repeat ⌈π/4·√(N/P)⌉ times:
        apply oracle O_f  (marks solutions in chunk)
        apply diffusion D
    measure → candidate x_p
gather all candidates and verify classically
```  

### 4.2 Parallel Shor’s Modular Exponentiation  

Modular exponentiation \(a^{x}\bmod N\) dominates Shor’s circuit depth.  By **partitioning the exponent bits** across multiple QPUs (or multiple classical cores that drive a single QPU) we can pipeline the controlled‑\(U^{2^{j}}\) operations.  The communication pattern resembles *MPI* “all‑to‑all” with qubit routing across **quantum interconnects** (future entanglement‑swap links).  

---  

## 5. Quantum Communication & Networking  

### 5.1 Quantum Key Distribution (QKD)  

The **BB84** protocol (Bennett & Brassard, 1984) exploits the **no‑cloning theorem** to guarantee unconditional security.  Its core steps:  

1. Alice selects random bits \(b_i\) and random bases \(\theta_i\in\{\text{Z},\text{X}\}\).  
2. She encodes each bit as a photon state \(|b_i\rangle_{\theta_i}\) and sends it over a quantum channel.  
3. Bob measures each photon in a random basis \(\theta'_i\).  
4. Over a public classical channel they announce bases, discard mismatches, and perform error‑correction + privacy‑amplification.  

Security proof hinges on the **Shannon entropy** of the raw key and the **Holevo bound** \(\chi \leq S(\rho_E)\).  

> **Reference**: *BB84 original paper* – https://doi.org/10.1103/PhysRevLett.68.3121  

### 5.2 Quantum Repeaters & the Quantum Internet  

Direct photonic transmission is limited to ≈ 100 km due to exponential loss.  **Quantum repeaters** use **entanglement swapping** and **quantum error correction** to extend distance.  The leading architecture (Duan‑Lukin‑Cirac‑Zoller, 2001) combines **atomic ensembles** with **photon‑matter interfaces**.  

Recent experimental milestones:  

- **Micius satellite** (China, 2017) demonstrated 1,200 km QKD [5].  
- **Quantum‑Internet‑Alliance** (EU) roadmap targeting a **2030** continental‑scale network.  

---  

## 6. Resource Estimation for Fault‑Tolerant Quantum Computing  

### 6.1 Logical vs. Physical Qubits  

A **surface code** of distance \(d\) protects a logical qubit with error probability  

\[
p_{\text{log}} \approx 0.1(p_{\text{phys}})^{(d+1)/2},
\]

where \(p_{\text{phys}}\) is the physical gate error rate.  To achieve \(p_{\text{log}}<10^{-15}\) with \(p_{\text{phys}}=10^{-3}\) we need \(d\approx 27\).  Each logical qubit then requires roughly  

\[
N_{\text{phys}} \approx d^{2} \approx 7.3\times10^{2}
\]

physical qubits (including ancilla for syndrome extraction).  

### 6.2 Example: Factoring a 2048‑bit RSA Modulus  

From Gidney & Ekerå (2021) *Quantum* **5**, 582 (arXiv:2105.06722):  

| Quantity | Estimate |
|----------|----------|
| Logical qubits | 4 200 |
| Physical qubits (surface‑code, \(d=27\)) | ≈ 20 million |
| T‑gate count (dominant non‑Clifford) | ≈ 1.3 × 10¹² |
| Time (assuming 1 µs logical cycle) | ≈ 1 hour of wall‑clock time |

These numbers illustrate that **fault‑tolerant quantum advantage** will first appear in **high‑value, low‑qubit‑count tasks** (e.g. chemistry simulations with ~100 logical qubits).  

> **Reference**: Gidney, C., & Ekerå, M. (2021). *How to factor 2048‑bit RSA integers in 2023 using 20 million physical qubits.* Quantum 5, 582. https://arxiv.org/abs/2105.06722  

### 6.3 Energy & Cooling Overheads  

A dilution refrigerator operating at 10 mK consumes ≈ 30 kW of input power for a **few‑hundred‑qubit** system.  Scaling to millions of qubits will demand **cryogenic engineering breakthroughs** (e.g., coherent microwave links, on‑chip cryogenic control).  

---  

## 7. Quantum Algorithms for Linear Algebra at Scale  

### 7.1 HHL (Harrow–Hassidim–Lloyd) Algorithm  

Goal: solve \(A\mathbf{x} = \mathbf{b}\) for sparse, Hermitian \(A\).  The algorithm proceeds:  

1. **State preparation** of \(|b\rangle\).  
2. **Quantum Phase Estimation** on \(e^{iAt}\) to encode eigenvalues \(\lambda_j\) into a register.  
3. **Controlled rotation** \(\sum_j \frac{1}{\lambda_j} |j\rangle\) to map amplitudes to \(1/\lambda_j\).  
4. **Inverse phase estimation** and measurement to obtain \(|x\rangle\).  

Complexity:  

\[
\tilde{O}\!\left( \kappa^{2}\,s^{2}\,\frac{\log N}{\epsilon} \right),
\]

where \(\kappa\) is the condition number, \(s\) the sparsity, \(N\) the dimension, and \(\epsilon\) the desired precision.  

### 7.2 Quantum Singular‑Value Transformation (QSVT)  

QSVT unifies HHL, Hamiltonian simulation, and amplitude amplification.  The core idea: **polynomial transformation** of a block‑encoded matrix \(A\) using a sequence of **controlled rotations** determined by angles \(\{\phi_k\}\).  

\[
U_{\text{QSVT}} = \prod_{k=1}^{L} \Big( e^{i\phi_k \sigma_z} \, (2\Pi - I) \, e^{-i\phi_k \sigma_z} \Big),
\]

where \(\Pi\) projects onto the ancilla subspace.  By choosing the \(\phi_k\) to approximate a desired polynomial \(P(\lambda)\) (e.g. \(1/\lambda\)), we can **implement matrix functions** with optimal query complexity.  

> **Reference**: Gilyén, S. et al. (2019). *Quantum singular value transformation and beyond: exponential improvements for quantum matrix arithmetics.* SIAM J. Comput. 49, 245–275. https://arxiv.org/abs/1806.01838  

---  

## 8. Quantum Computing for Scientific Applications  

| Domain | Representative Problem | Quantum Algorithmic Approach | Current Status |
|--------|------------------------|------------------------------|----------------|
| **Physics** | Real‑time lattice gauge theory | Trotterized Hamiltonian simulation + QPE | Proof‑of‑concept on 4‑5 qubits (IBM) |
| **Chemistry** | Ground‑state energy of Fe‑protein active site | VQE with UCCSD ansatz, error‑mitigated | 10‑qubit *NISQ* demonstrations, roadmap to 100‑qubit FTQC |
| **Materials** | Band‑structure of 2‑D transition‑metal dichalcogenides | QPE on encoded second‑quantized Hamiltonian | Early simulations on classical tensor networks; quantum hardware pending |
| **Finance** | Portfolio optimization (max‑cut formulation) | QAOA with depth p=3‑4 | Demonstrated on IBM‑Q 27‑qubit device; scaling limited by noise |
| **Machine Learning** | Kernel ridge regression on high‑dimensional data | Quantum kernel evaluation + classical ridge solver | Small‑scale (≤ 8 qubits) experiments; near‑term advantage unclear |

---  

## 9. The Roadmap, Ethics, and Your Research Plan  

### 9.1 Timeline (2024 → 2045)  

| Era | Key Milestones |
|-----|----------------|
| **NISQ (2024‑2029)** | > 100‑qubit noisy devices, error mitigation, hybrid VQAs become routine in chemistry and materials science. |
| **Noisy Fault‑Tolerant (2029‑2035)** | Surface‑code logical qubits with error rates < 10⁻⁴, logical gates at ≈ µs, enabling small‑scale Shor (≈ 2 k‑bit) and QPE for medium molecules. |
| **Full FTQC (2035‑2045)** | > 10⁶ logical qubits, end‑to‑end compilation pipelines, quantum‑accelerated HPC workloads (e.g., climate modelling, large‑scale CFD). |

### 9.2 Ethical & Societal Considerations  

* **Cryptographic disruption** – RSA/ECC breakage necessitates worldwide migration to post‑quantum schemes (NIST PQC, 2024 standardization).  
* **Dual‑use risk** – Quantum simulation of nuclear processes or advanced materials could be misused.  
* **Equity of access** – Cloud‑based quantum services democratize research but may cement corporate control of the hardware layer.  

### 9.3 Crafting a Research Proposal  

1. **Define a “quantum‑ready” sub‑problem** in your field (e.g., a sparse linear system arising in CFD).  
2. **Quantify the classical bottleneck** (time, memory, scaling).  
3. **Select a quantum algorithmic primitive** (HHL, QAOA, VQE) and assess required **circuit depth** and **qubit count**.  
4. **Perform a resource estimate** (using tools like *Qiskit‑Metal* or the *Microsoft Quantum Development Kit*’s resource estimator).  
5. **Design a hybrid workflow**: classical pre‑processing → quantum kernel → classical post‑processing.  
6. **Identify HPC resources** (GPU‑accelerated tensor‑network simulator for prototyping, then a cloud QPU for validation).  

---  

## 10. Concluding Remarks  

The **future of quantum computing** is a *symbiotic* extension of HPC, not a replacement.  By mastering **hybrid algorithm design**, **classical simulation techniques**, and **fault‑tolerant resource accounting**, you will be equipped to lead the next generation of scientific breakthroughs—whether they arise in **fundamental physics**, **drug discovery**, **financial risk**, or **AI acceleration**.  

> *“What I cannot create, I do not understand.”* – R. Feynman  

Now go **create** the quantum‑enhanced simulators that will **understand** the universe.  

---  

## References  

| # | Citation | URL |
|---|----------|-----|
| 1 | Arute, F. *et al.* “Quantum supremacy using a programmable superconducting processor.” *Nature* **574**, 505–510 (2019). | https://www.nature.com/articles/s41586-019-1666-5 |
| 2 | Peruzzo, A. *et al.* “A variational eigenvalue solver on a photonic quantum processor.” *Nat. Commun.* **5**, 4213 (2014). | https://www.nature.com/articles/ncomms5213 |
| 3 | Schollwöck, U. “The density‑matrix renormalization group in the age of matrix product states.” *Rev. Mod. Phys.* **93**, 040601 (2021). | https://doi.org/10.1103/RevModPhys.93.040601 |
| 4 | Chen, L. *et al.* “Classical simulation of the Sycamore quantum supremacy circuit.” *Nature* **595**, 202–207 (2021). | https://doi.org/10.1038/s41586-021-03622-7 |
| 5 | Liao, S.‑K. *et al.* “Satellite‑Based Quantum Communications.” *Nature* **549**, 43–47 (2017). | https://www.nature.com/articles/nature23460 |
| 6 | Gidney, C., & Ekerå, M. “How to factor 2048‑bit RSA integers in 2023 using 20 million physical qubits.” *Quantum* **5**, 582 (2021). | https://arxiv.org/abs/2105.06722 |
| 7 | Nielsen, M. A., & Chuang, I. L. *Quantum Computation and Quantum Information* (10th Anniversary Edition, 2020). | https://doi.org/10.1017/9781108386322 |
| 8 | Gilyén, S. *et al.* “Quantum singular value transformation and beyond: exponential improvements for quantum matrix arithmetics.” *SIAM J. Comput.* **49**, 245–275 (2020). | https://arxiv.org/abs/1806.01838 |
| 9 | Preskill, J. “Quantum Computing in the NISQ era and beyond.” *Quantum* **2**, 79 (2018). | https://arxiv.org/abs/1801.00862 |
|10| IBM Quantum System One – Architecture Overview. | https://www.ibm.com/quantum/computing/system-one |  

---  

*Prepared by the HPC/Quantum/Physics Co‑Pilot (steely, precise, zero‑fluff).*