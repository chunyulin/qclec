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