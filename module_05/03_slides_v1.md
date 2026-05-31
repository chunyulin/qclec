# Module 5: Quantum Machine Learning & HPC Integration
## Graduate-Level Lecture Series

---

# 1. Convergence of QC and ML
### The Path to Quantum Advantage

* **Foundational Context**
    * **2002:** Nielsen & Chuang establish the gate-model formalism.
    * **2017:** Biamonte et al. define the modern QML landscape.
* **Core Motivation**
    * ML relies heavily on linear-algebraic sub-routines (inner products, eigenvalue problems).
    * Quantum architectures provide potential speed-ups for these specific primitives.
* **The Objective**
    * Formulate models on QPUs.
    * Benchmark on HPC clusters.
    * Critically assess "Quantum Advantage."

![Quantum Computing and Machine Learning Integration](https://images.unsplash.com/photo-1635070041078-e363dbe005cb?auto=format&fit=crop&q=80&w=1000)

---

# 2. Historical Milestones
### Shaping the QML Landscape

| Year | Milestone | Impact |
| :--- | :--- | :--- |
| **2008** | **HHL Algorithm** | Exponential advantage for linear systems ($Ax=b$). |
| **2014** | **VQE & QAOA** | Hybrid quantum-classical loops for NISQ hardware. |
| **2020-22**| **Quantum Kernels** | Data embedding in Hilbert space; addressed barren plateaus. |
| **2023-24**| **HPC Integration** | QPU-as-accelerator models via SLURM/PBS schedulers. |

---

# 3. Variational Quantum Algorithms (VQAs)
### The Workhorse of the NISQ Era

* **Concept:** A hybrid loop embedding a Parametrized Quantum Circuit (PQC) as a differentiable model.
* **The VQA Loop:**
    1. **Initialize:** $\theta = (\theta_1, \dots, \theta_p)$.
    2. **Execute:** Run $U(\theta)$ on QPU $\rightarrow$ State $|\psi(\theta)\rangle$.
    3. **Measure:** Estimate cost $C(\theta) = \langle\psi(\theta)|O|\psi(\theta)\rangle$.
    4. **Optimize:** Compute $\nabla_\theta C(\theta)$ and update $\theta$ via classical optimizer.

* **Parameter-Shift Rule:**
    Exact gradient for gates $U_j(\theta_j)=\exp(-i \theta_j G_j/2)$:
    $$\frac{\partial C}{\partial \theta_j} = \frac{1}{2}\big[C(\theta_j+\tfrac{\pi}{2})-C(\theta_j-\tfrac{\pi}{2})\big]$$

---

# 4. Variational Quantum Classifier (VQC)
### Mapping Classical Data to Quantum States

* **Workflow:**
    1. **Encoding Map $\phi(x)$:** Map classical vector $x \in \mathbb{R}^d$ to quantum state (Amplitude/Angle encoding).
    2. **PQC $U(\theta)$:** Apply parameterized transformations.
    3. **Readout:** Measure Pauli observable $Z$ on a designated qubit.
* **Prediction Logic:**
    $$\hat{y}(x;\theta)=\frac{1}{2}\big[1-\langle Z\rangle_{U(\theta)\phi(x)}\big]$$
* **Optimization:** Minimize Binary Cross-Entropy loss $\mathcal{L}(\theta)$.
* **Intuition:** The circuit acts as a **non-linear feature map** $\phi_{\theta}(x)$ shaped by the classical optimizer to maximize class separation.

---

# 5. The Barren Plateau Problem
### The Challenge of Trainability

* **The Phenomenon:** In deep, highly expressible circuits, gradients vanish exponentially.
* **Mathematical Scaling:**
    $$\mathbb{E}\big[\|\nabla_{\theta} C\|^2\big]\propto \frac{1}{\operatorname{poly}(2^n)}$$
* **Mitigation Strategies:**
    * Use **Shallow Ansätze** (limit circuit depth).
    * Implement **Local Cost Functions** (instead of global observables).
    * Employ **Problem-Aware Initializations** (avoid random starting points).

---

# 6. Quantum Kernel Methods
### Leveraging Hilbert-Space Overlap

* **Definition:** Replacing classical kernels $k(x,x')$ with quantum overlap:
  $$\kappa(x,x') = |\langle 0|U_\phi^\dagger(x)U_\phi(x')|0\rangle|^{2}$$
* **Quantum Kernel Estimation (QKE) Steps:**
    1. **Run Circuit:** Measure probability of returning to $|0\rangle^{\otimes n}$ for pairs $(x_i, x_j)$.
    2. **Matrix Assembly:** Construct Kernel Matrix $K_{ij}$.
    3. **Classical SVM:** Solve the dual problem $\alpha^\star = \arg\max_{\alpha}\;\mathbf{1}^\top\alpha - \frac{1}{2}\alpha^\top (YKY)\alpha$.
    4. **Predict:** $f(x)=\operatorname{sgn}\Big(\sum_i \alpha_i y_i \kappa(x_i,x) + b\Big)$.

---

# 7. Expressivity vs. Trainability
### Quantum vs. Classical Kernels

| Metric | Classical | Quantum |
| :--- | :--- | :--- |
| **Feature Dimension** | $d_{\text{class}}$ (Explicit) | $2^n$ (Implicit) |
| **Kernel Matrix Rank** | $\le d_{\text{class}}$ | $\le 2^n$ |
| **Sampling Cost** | $O(N^2 d_{\text{class}})$ | $O(N^2 n)$ (Shots per entry) |
| **Noise Sensitivity** | Low (Deterministic) | High (Shot noise, decoherence) |

---

# 8. HPC-Enabled Hybrid Workflows
### Integrating QPU into Supercomputing

* **Architecture:**
  `[SLURM] → [Dispatcher] → [QPU Service] → [Collector] → [Classical Optimizer]`
* **Scaling Strategy:**
    * **Asynchronous Calls:** Use Python/Joblib to handle QPU API latency.
    * **Distributed Optimization:** Distribute gradient evaluations across multiple compute nodes.
    * **Linear Speed-up:** Possible up to the QPU API rate limit.
* **HPC Best Practices:**
    * Implement **checkpointing** after every $N$ iterations.
    * Use `$SCRATCH` for intermediate parameter storage.

---

# 9. Benchmarking & Performance
### Critical Metrics for QML Success

| Metric | Definition | NISQ Target |
| :--- | :--- | :--- |
| **Circuit Depth ($d$)** | Sequential layers (inc. SWAPs) | $d \le 100$ |
| **Number of Shots ($S$)** | Samples per expectation value | $8192 - 65536$ |
| **Wall-clock Time ($T$)** | Total optimization time | $\le 2\,$h (for $H_2$ VQE) |
| **Fidelity ($F$)** | $\langle\psi_{\text{ideal}}|\rho_{\text{exp}}|\psi_{\text{ideal}}\rangle$ | $\ge 0.90$ (mitigated) |
| **Speed-up ($\xi$)** | $T_{\text{class}} / T_{\text{quantum}}$ | $\approx 1.2 - 2.0$ |

*Note: Apply **Error Mitigation** (Zero-Noise Extrapolation) if $p_{\text{gate}} > 10^{-3}$.*

---

# 10. Critical Discussion
### When does QML actually help?

1. **Data Access Model:** 
   * Quantum kernels require efficient state preparation or **QRAM**. 
   * Without it, classical preprocessing overhead may negate advantages.
2. **Noise Sensitivity:** 
   * Shot noise and gate errors increase kernel variance.
3. **Problem Structure:** 
   * **High-dimensional linear algebra** (e.g., HHL).
   * **Non-convex landscapes** where quantum interference enables global exploration.

**Conclusion:** A rigorous benchmarking suite against classical baselines is mandatory.

---

# 11. Practical Lab: Week 13
### Hands-on Implementation

* **Task 6.1: Gradient Verification**
    * Write parameter-shift function in Qiskit.
    * Target: Error $< 10^{-4}$ vs. finite-difference.
* **Task 6.2: Kernel Estimation**
    * Implement QKE on *Iris* dataset (4 qubits).
    * Target: SVM accuracy $\approx 0.92$.
* **Task 6.3: HPC Deployment**
    * Run VQC training loop via SLURM.
    * Target: 500 steps in $\approx 1.8\,$h.
* **Task 6.4: Error Mitigation**
    * Apply Zero-Noise Extrapolation.
    * Target: Fidelity improvement ($0.84 \rightarrow 0.91$).

**Submission:** Via GitHub Classroom (`~/workspace/qml_lab/`).