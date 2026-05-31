# **Module 5 – Quantum Machine Learning & HPC Integration**  
*Graduate‑Level Lecture Transcript*  

---  

## 1. Introduction & Historical Context  

The convergence of quantum computing (QC) and machine learning (ML) began in earnest after the seminal **2002** paper *“Quantum Computation and Quantum Information”* (Nielsen & Chuang) cemented the gate‑model formalism, and **2017** saw the first comprehensive review of quantum‑enhanced learning, *Quantum Machine Learning* (Biamonte et al.) [1]. The motivation is simple: many ML tasks involve linear‑algebraic sub‑routines (e.g. inner products, eigenvalue problems) that admit quantum speed‑ups under certain data‑access assumptions.  

Historically, three milestones shaped today’s QML landscape:  

| Year | Milestone | Impact |
|------|-----------|--------|
| **2008** | *Harrow‑Hassidim‑Lloyd (HHL) algorithm* for solving linear systems [2] | Introduced the notion of *exponential* advantage for a specific ML primitive (solving $Ax=b$). |
| **2014** | *Variational Quantum Eigensolver (VQE)* and *Quantum Approximate Optimization Algorithm (QAOA)* [3] | Demonstrated that hybrid quantum‑classical loops could run on noisy intermediate‑scale quantum (NISQ) hardware. |
| **2020‑2022** | *Quantum kernel methods* (Havlíček et al.) [4] and *Quantum natural gradient* (Stokes et al.) [5] | Provided concrete routes to embed classical data in quantum Hilbert space and to address barren‑plateau training issues. |
| **2023‑2024** | Integration of QPU‑as‑accelerator models into HPC schedulers (SLURM, PBS) [6] | Made it feasible to launch thousands of quantum‑classical hybrid optimisation steps on supercomputers. |

These developments collectively justify a dedicated module that teaches **how to formulate ML models on a quantum processor**, **how to benchmark them on HPC clusters**, and **how to critically assess claimed quantum advantages**.

---

## 2. Variational Quantum Algorithms (VQAs)  

VQAs are the workhorse of NISQ‑era QML. They embed a parametrised quantum circuit (PQC) as a differentiable model, closing the loop with a classical optimiser.

### 2.1 General VQA Template  

```text
initialize parameters θ = (θ₁,…,θₚ)  
repeat until convergence:
    1. Run PQC U(θ) on quantum hardware → state |ψ(θ)⟩
    2. Measure observable(s) O → estimate cost C(θ) = ⟨ψ(θ)|O|ψ(θ)⟩
    3. Compute gradient ∇θ C(θ) (parameter‑shift rule or stochastic estimator)
    4. Update θ ← optimizer(θ, ∇θ C(θ))
```

#### 2.1.1 Parameter‑Shift Gradient Rule  

For a gate of the form $U_j(\theta_j)=\exp(-i \theta_j G_j/2)$ with $G_j^2=I$, the exact gradient is  

\[
\frac{\partial C}{\partial \theta_j}
=
\frac{1}{2}\big[C(\theta_j+\tfrac{\pi}{2})-C(\theta_j-\tfrac{\pi}{2})\big] .
\]  

*Reference*: Mitarai et al., *“Quantum circuit learning”* [7].

### 2.2 Variational Quantum Classifier (VQC)  

A VQC maps a classical feature vector $x\in\mathbb{R}^d$ to a quantum state via an **encoding map** $\phi(x)$ (e.g., amplitude or angle encoding), applies a PQC $U(\theta)$, and measures a Pauli observable $Z$ on a designated readout qubit. The **prediction** is  

\[
\hat{y}(x;\theta)=\frac{1}{2}\big[1-\langle Z\rangle_{U(\theta)\phi(x)}\big] .
\]  

Training minimises a binary cross‑entropy loss  

\[
\mathcal{L}(\theta)= -\frac{1}{N}\sum_{i=1}^{N}\big[ y_i\log\hat{y}_i+(1-y_i)\log(1-\hat{y}_i) \big].
\]  

*Key intuition*: the circuit creates a **non‑linear feature map** $\phi_{\theta}(x)$ whose inner products are quantum‑enhanced; the classical optimiser then shapes this map to separate the data.

### 2.3 Barren Plateaux  

Deep, highly expressible circuits tend to exhibit exponentially vanishing gradients:  

\[
\mathbb{E}\big[\|\nabla_{\theta} C\|^2\big]\propto \frac{1}{\operatorname{poly}(2^n)} .
\]  

Mitigation strategies (see Section 2.5) include: shallow ansätze, *local* cost functions, and *problem‑aware* initialisations.

---

## 3. Quantum Kernel Methods  

Quantum kernels replace the classical kernel $k(x,x')$ with the **Hilbert‑space overlap** induced by a data‑encoding unitary $U_\phi(x)$:  

\[
\kappa(x,x') = |\langle 0|U_\phi^\dagger(x)U_\phi(x')|0\rangle|^{2}.
\]  

The **Quantum Kernel Estimation (QKE)** algorithm proceeds:

1. For each training pair $(x_i,x_j)$, run the circuit $U_\phi^\dagger(x_i)U_\phi(x_j)$ and measure the probability of returning to the all‑zeros state $|0\rangle^{\otimes n}$.  
2. Assemble the kernel matrix $K_{ij} = \kappa(x_i,x_j)$.  
3. Solve the classical support‑vector‑machine (SVM) dual problem  
\[
\alpha^\star = \arg\max_{\alpha}\;\mathbf{1}^\top\alpha - \frac{1}{2}\alpha^\top (YKY)\alpha,
\]  
where $Y$ is the label diagonal.  
4. Predict for test point $x$ via  
\[
f(x)=\operatorname{sgn}\Big(\sum_i \alpha_i y_i \kappa(x_i,x) + b\Big).
\]  

*Reference*: Havlíček et al., *“Supervised learning with quantum‑enhanced feature spaces”* [4].

#### 3.1 Expressivity vs. Trainability  

| Metric | Classical | Quantum |
|--------|-----------|---------|
| Feature dimension | $d_{\text{class}}$ (explicit) | $2^n$ (implicit) |
| Kernel matrix rank | $\le d_{\text{class}}$ | $\le 2^n$ |
| Sampling cost | $O(N^2 d_{\text{class}})$ | $O(N^2 n)$ (shots per entry) |
| Sensitivity to noise | Low (deterministic) | High (shot noise, decoherence) |

---

## 4. HPC‑Enabled Hybrid Quantum Workflows  

Running VQAs or quantum kernel estimation at scale demands **tight integration with HPC resource managers**. The typical architecture is:

```
[SLURM Scheduler] → [Dispatcher (Python/Joblib)] → [QPU Service (IBM Cloud, Rigetti, etc.)] → [Result Collector] → [Classical Optimiser (CPU/GPU node)]
```

### 4.1 SLURM Job Script (Hybrid Example)  

```bash
#!/bin/bash
#SBATCH --job-name=vqe_h2
#SBATCH --partition=compute
#SBATCH --nodes=1               # One CPU node for optimisation
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=02:00:00
#SBATCH --output=vqe_%j.out

module load python/3.10 qiskit/0.45   # Load required modules

# Activate virtualenv
source ~/envs/qml/bin/activate

# Run the optimisation loop (Python script)
python run_vqe_h2.py --maxiter 500 --shots 8192
```

The Python driver (`run_vqe_h2.py`) handles **asynchronous QPU calls** via the `qiskit.providers` interface, uses **checkpointing** after every 50 iterations, and stores intermediate parameters in `$SCRATCH`.

### 4.2 Distributed Parameter Optimisation  

For large‑scale problems (e.g., $N_{\text{params}}\sim10^4$), one can distribute gradient evaluations across multiple compute nodes:

```python
from joblib import Parallel, delayed
def eval_cost(theta_chunk):
    # Submit batch of circuit evaluations via QPU API (async)
    results = qpu.submit_batch(theta_chunk)
    return np.mean(results)

grad_estimate = Parallel(n_jobs=32)(
    delayed(eval_cost)(theta[i:i+batch]) for i in range(0, len(theta), batch)
)
```

This pattern yields **linear speed‑up** up to the QPU API rate limit, which is typically the bottleneck.  

*Reference*: Endo et al., *“Hybrid quantum‑classical computing: A survey”* [6].

---

## 5. Benchmarking & Performance Metrics  

| Metric | Definition | Typical Target (NISQ) |
|--------|------------|----------------------|
| **Circuit depth** $d$ | Number of sequential layers (including SWAPs) | $d \le 100$ (hardware‑dependent) |
| **Number of shots** $S$ | Samples per expectation value | $S = 8192$–$65536$ |
| **Wall‑clock time** $T$ | Total optimisation time (CPU + QPU latency) | $T \le 2\,$h for VQE on $H_2$ |
| **Fidelity** $F$ | $\langle\psi_{\text{ideal}}|\rho_{\text{exp}}|\psi_{\text{ideal}}\rangle$ | $F \ge 0.90$ (post‑error mitigation) |
| **Quantum‑to‑classical speed‑up** $\xi$ | Ratio of classical runtime / quantum‑enhanced runtime (including QPU wait) | $\xi\approx1.2$–$2$ for synthetic QKE on 4‑qubit circuits |

**Error mitigation** (zero‑noise extrapolation, Clifford data regression) should be applied when $p_{\text{gate}} > 10^{-3}$, as shown in recent IBM experiments [8].

---

## 6. Practical Lab Session (Week 13)  

| Step | Task | Expected Outcome |
|------|------|-------------------|
| **6.1** | Write a **parameter‑shift gradient** function for a 3‑qubit VQC in Qiskit. | Verified gradient with finite‑difference test (error $<10^{-4}$). |
| **6.2** | Implement a **quantum kernel estimator** for the *iris* dataset (binary class). Use angle encoding with 4 qubits. | Kernel matrix $K$ with condition number $<10$; SVM test accuracy $\approx 0.92$ on classical baseline. |
| **6.3** | Deploy the VQC training loop on a **SLURM‑managed HPC node** using the script from §4.1. | Log file shows 500 optimisation steps, total wall‑time ≈ 1.8 h. |
| **6.4** | Apply **zero‑noise extrapolation** by scaling gate durations (backend `AerSimulator` with noise model). | Fidelity improvement from $0.84\to0.91$ for the H₂ ground‑state energy estimate. |

All lab notebooks are stored under `~/workspace/qml_lab/` and will be submitted via the course's GitHub classroom.

---

## 7. Critical Discussion: When Does QML Actually Help?  

1. **Data Access Model** – Quantum kernels require *quantum RAM* (QRAM) or efficient state‑preparation; without it, classical preprocessing dominates.  
2. **Noise Sensitivity** – Shot noise and gate errors inflate variance of kernel entries, often negating any theoretical advantage.  
3. **Problem Structure** – QML shines for **high‑dimensional linear algebra** (e.g. solving sparse linear systems via HHL) and **non‑convex landscapes** where quantum interference can explore globally.  

Hence, a **rigorous benchmarking suite** (including classical baselines) is mandatory before claiming advantage.

---

## 8. References  

1. Biamonte, J. et al., “Quantum Machine Learning,” *Nature* **549**, 195‑202 (2017). DOI:10.1038/nature23474. URL: https://doi.org/10.1038/nature23474  
2. Harrow, A. W., Hassidim, A., & Lloyd, S., “Quantum Algorithm for Linear Systems of Equations,” *Phys. Rev. Lett.* **103**, 150502 (2009). URL: https://arxiv.org/abs/0811.3171  
3. Peruzzo, A. et al., “A Variational Eigenvalue Solver on a Photonic Quantum Processor,” *Nat. Commun.* **5**, 4213 (2014). URL: https://doi.org/10.1038/ncomms5213  
4. Havlíček, V. et al., “Supervised Learning with Quantum‑Enhanced Feature Spaces,” *Nature* **567**, 209‑212 (2019). URL: https://doi.org/10.1038/s41586-019-0980-2  
5. Stokes, J. et al., “Quantum Natural Gradient,” *arXiv:2003.13045* (2020). URL: https://arxiv.org/abs/2003.13045  
6. Endo, S. et al., “Hybrid Quantum‑Classical Computing for Accelerated Quantum Simulations,” *PRX Quantum* **2**, 030200 (2021). URL: https://doi.org/10.1103/PRXQuantum.2.030200  
7. Mitarai, K. et al., “Quantum Circuit Learning,” *Phys. Rev. A* **98**, 032309 (2018). URL: https://arxiv.org/abs/1803.00773  
8. Kandala, A. et al., “Error Mitigation Extends the Computational Reach of a Noisy Quantum Processor,” *Nature* **567**, 491‑495 (2019). URL: https://doi.org/10.1038/s41586-019-1045-x  

---

### End of Transcript  

*Prepared for the *Quantum Computing for Scientists* graduate course, Module 5 (Quantum Machine Learning & HPC Integration).*