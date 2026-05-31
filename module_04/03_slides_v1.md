---  
marp: true  
paginate: true  
theme: default  
class: lead  

# Module 4 – Error‑Correction, Fault‑Tolerance, & Quantum‑Machine‑Learning  
*Foundations of Quantum Computing*  

---  

## Why Protect Quantum Information?  

- **Classical bits** → copy, majority‑vote, refresh – no cost.  
- **Qubits** → **no‑cloning** (Wootters & Zurek, 1982).  
- **Errors**: discrete flips vs. **continuous rotations** on the Bloch sphere.  
- **Measurement** collapses the state → back‑action.  

<img src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Quantum_no-cloning_theorem.png" style="float:right; width:35%; margin-left:1em;" alt="No‑cloning illustration">

*Historical note (1995‑96)* – Shor’s fault‑tolerant paper + Steane’s [[7,1,3]] CSS code showed that a handful of physical qubits can protect a logical qubit against any single‑qubit error.

---  

## The Quantum Error‑Correction Paradigm  

1. **Encoding** – map \(|\psi\rangle_L = \alpha|0_L\rangle+\beta|1_L\rangle\) into an **entangled subspace** of \(n\) physical qubits.  
2. **Stabilizer generators** \(\{S_i\}\subset\mathcal{P}_n\) define the codespace (+1 eigenspace).  
3. **Syndrome measurement** – measure each \(S_i\) **without** collapsing logical info → syndrome \(\mathbf{s}\in\{0,1\}^m\).  
4. **Recovery** – classical lookup \(\mathbf{s}\rightarrow R(\mathbf{s})\in\{I,X,Y,Z\}^n\); apply \(R\).  
5. **Fault‑tolerance** – gates must not propagate >1 error per block (e.g. transversal gates).  

> **Knill–Laflamme condition**  
> \[
> \langle i_L|E_a^\dagger E_b|j_L\rangle
> = C_{ab}\,\delta_{ij},\quad\forall\,E_{a,b}\in\mathcal{E}
> \]  

---  

## Canonical Codes (quick reference)  

| Code | Physical qubits \(n\) | Logical qubits \(k\) | Distance \(d\) | Highlight |
|------|----------------------|----------------------|----------------|-----------|
| 3‑qubit **bit‑flip** | 3 | 1 | 1 | Corrects a single \(X\). |
| 3‑qubit **phase‑flip** | 3 | 1 | 1 | Corrects a single \(Z\). |
| **Shor** \([[9,1,3]]\) | 9 | 1 | 3 | Concatenated bit‑ & phase‑flip. |
| **Steane** \([[7,1,3]]\) | 7 | 1 | 3 | CSS from Hamming \([7,4,3]\); transversal Clifford. |
| Surface / Toric \([[d^2,1,d]]\) | \(\approx d^2\) | 1 | \(d\) | Nearest‑neighbour stabilizers, ~1 % threshold. |
| Golay \([[23,1,7]]\) | 23 | 1 | 7 | Historic low‑rate code. |

---  

## 3‑Qubit Bit‑Flip Code (recap)  

- **Encoding**: \(|0\rangle\!\to\!|000\rangle,\;|1\rangle\!\to\!|111\rangle\)  
- **Stabilizers**: \(S_1=Z_1Z_2,\;S_2=Z_2Z_3\)  

| Syndrome \((s_1,s_2)\) | Error | Recovery |
|------------------------|-------|----------|
| (0,0) | none | \(I\) |
| (1,0) | \(X_1\) | \(X_1\) |
| (0,1) | \(X_3\) | \(X_3\) |
| (1,1) | \(X_2\) | \(X_2\) |

Failure probability \(P_{\text{fail}}\approx 3p^2\) → **quadratic suppression**.

---  

## Steane \([[7,1,3]]\) Stabilizers  

\[
\begin{aligned}
S_1 &= X X X X I I I,\quad &S_4 &= Z Z Z Z I I I,\\
S_2 &= X X I I X X I,\quad &S_5 &= Z Z I I Z Z I,\\
S_3 &= X I X I X I X,\quad &S_6 &= Z I Z I Z I Z.
\end{aligned}
\]  

- Defines a 2‑dimensional codespace (one logical qubit).  
- **All Clifford gates are transversal** (e.g., logical Hadamard = \(H^{\otimes 7}\)).  

---  

## Fault‑Tolerant Quantum Computation  

| Concept | How it works |
|---------|--------------|
| **Transversal gate** | Same single‑qubit gate on each block → errors never spread inside a block. |
| **Magic‑state distillation** | Purify noisy \(|T\rangle\) ancilla → teleport logical \(T\) gate. |
| **Syndrome extraction** | Ancilla \(|+\rangle\), controlled‑Pauli, measure ancilla → syndrome without logical collapse. |
| **Fault‑tolerant measurement** | Measure each physical qubit, then majority‑vote (or use cat‑states). |
| **Concatenated codes** | Encode each physical qubit of a code with another code recursively. |

> **Threshold theorem** (Aharonov & Ben‑Or, 1997)  
> If physical error rate \(p < p_{\text{th}}\) (≈ \(10^{-2}\) for surface, \(10^{-4}\) for concatenated Steane), arbitrarily long FT computation is possible.  

Logical error after \(L\) concatenation levels:  

\[
p_{\text{logical}} \approx \left(\frac{p}{p_{\text{th}}}\right)^{2^{L}} .
\]  

---  

## Quantum Machine Learning (NISQ Frontier)  

| Paradigm | Core idea | Example |
|----------|-----------|---------|
| **Variational Quantum Algorithms** | Parameterized circuit + classical optimizer | VQE, QAOA |
| **Quantum Kernels** | Overlap \(|\langle\phi(x)|\phi(x')\rangle|^2\) as kernel | Havlíček *et al.*, 2019 |
| **Quantum Neural Networks** | Stacked PQCs with measurement‑based activations | Schuld *et al.*, 2021 |
| **Hybrid Classical‑Quantum** | Classical pre‑/post‑processing + quantum subroutine | QCNN for phase‑recognition |

### Barren‑Plateau Phenomenon  

For deep random PQCs, gradient variance scales as  

\[
\operatorname{Var}\big[\partial_{\theta_i}C(\boldsymbol{\theta})\big] \in \mathcal{O}\!\big(2^{-n}\big),
\]  

making optimization intractable unless the ansatz is **local**, **layer‑wise**, or **problem‑aware**.

---  

## Pseudocode: Generic Stabilizer QEC Cycle  

```python
def qec_cycle(state, stabilizers, ancilla):
    """
    1️⃣ Prepare ancilla |0>^m (already zeroed)
    2️⃣ For each stabilizer S_i:
         – Decompose into X/Z Paulis.
         – Apply controlled‑Pauli from data → ancilla[i].
    3️⃣ Measure ancilla → syndrome s (list of 0/1).
    4️⃣ Lookup recovery R(s) from a pre‑computed table.
    5️⃣ Apply R to data qubits.
    """
    for i, S in enumerate(stabilizers):
        for qubit, pauli in S:               # S = [(q, 'X'), …]
            if pauli == 'X':
                CNOT(data[qubit], ancilla[i])
            elif pauli == 'Z':
                CZ(data[qubit], ancilla[i])
    syndrome = [measure(a) for a in ancilla]   # mid‑circuit Z‑measure
    recovery = lookup_table[tuple(syndrome)]
    for q, op in recovery:
        if   op == 'X': X(q)
        elif op == 'Z': Z(q)
        elif op == 'Y': Y(q)
    return state
```

---  

## Pseudocode: Variational Quantum Eigensolver (VQE)  

```python
def VQE(H, ansatz, optimizer, shots=8192):
    """
    H = [(coeff, pauli_string), …]   # Hamiltonian decomposition
    ansatz(theta) → quantum circuit preparing |ψ(θ)>
    optimizer – classical routine (COBYLA, Adam …)
    """
    def cost(theta):
        psi = ansatz(theta)
        E = 0.0
        for coeff, pauli in H:
            exp = measure_expectation(psi, pauli, shots)
            E += coeff * exp
        return E

    theta_opt = optimizer(cost, theta0=random_initial())
    return theta_opt, cost(theta_opt)
```

---  

## Quantum Kernel via SWAP‑Test  

```python
def quantum_kernel(x, x_prime, feature_map, shots=4096):
    phi_x  = feature_map(x)      # |φ(x)>
    phi_xp = feature_map(x_prime)
    anc = |0⟩
    H(anc)
    controlled_swap(anc, phi_x, phi_xp)   # multi‑qubit CSWAP
    H(anc)
    p0 = measure(anc, shots) / shots      # prob. ancilla = 0
    return 2 * p0 - 1                      # = |⟨φ(x)|φ(x')⟩|²
```

---  

## Resource Estimates: Fault‑Tolerant Shor (RSA‑2048)  

| Quantity | Approx. value | Source |
|----------|----------------|--------|
| Logical qubits (modular exp.) | ~ 4 000 | Gidney & Ekerå 2021 |
| Physical qubits (surface, \(p_{\text{th}}≈10^{-2}\)) | 2 × 10⁷ | idem |
| T‑gate count | \(≈10^{11}\) | idem |
| Total runtime (1 µs logical gate) | ≈ 8 h | idem |

*Take‑away*: Fully fault‑tolerant algorithms demand **millions** of physical qubits; NISQ‑level VQAs remain the only practical route today.

---  

## Connecting the Dots  

1. **QEC** provides the *reliable substrate* for logical qubits.  
2. **Fault‑tolerance** is the *software engineering discipline* that keeps errors from cascading.  
3. **QML** lives in the *NISQ regime*—we often **mitigate** rather than fully correct errors (zero‑noise extrapolation, readout mitigation). Understanding QEC informs where a VQA’s output can be trusted.  

---  

## Suggested Homework  

1. **Bit‑flip code** – implement on Qiskit simulator; plot logical error vs. physical error \(p\).  
2. **Surface‑code distance‑3** – simulate syndrome extraction; verify unique syndromes for single‑qubit Pauli errors.  
3. **VQC for binary Iris classification** – train with/without readout error mitigation; compare accuracy curves.  

---  

## References  

1. P. W. Shor, *Fault‑tolerant quantum computation*, **Proc. RSA** 1996. https://doi.org/10.1103/PhysRevA.52.2494  
2. A. Steane, *Error correcting codes in quantum theory*, **Phys. Rev. Lett.** 1996. https://doi.org/10.1103/PhysRevLett.77.793  
3. M. A. Nielsen & I. L. Chuang, *Quantum Computation and Quantum Information* (10th ed., 2023). https://doi.org/10.1017/CBO9780511976667  
4. J. Preskill, *Quantum Computing in the NISQ era and beyond* (Caltech notes). https://theory.berkeley.edu/~preskill/ph219/  
5. S. Bravyi & A. Kitaev, *Universal quantum computation with ideal Clifford gates and noisy ancillas*, **Phys. Rev. A** 2005. https://doi.org/10.1103/PhysRevA.71.022316  
6. D. McClean *et al.*, *Barren plateaus in quantum neural network training landscapes*, **Nat. Commun.** 2021. https://doi.org/10.1038/s41467-021-22202-0  
7. V. Havlíček *et al.*, *Supervised learning with quantum‑enhanced feature spaces*, **Nature** 2019. https://doi.org/10.1038/s41586-019-0980-2  
8. S. Gidney & M. Ekerå, *How to factor 2048‑bit RSA with 20 million physical qubits*, **Quantum** 2021. https://doi.org/10.22331/q-2021-04-14-588  
9. Wikipedia: *Quantum error correction* – overview & stabilizer formalism. https://en.wikipedia.org/wiki/Quantum_error_correction  
10. Wikipedia: *Steane code* – CSS construction & stabilizers. https://en.wikipedia.org/wiki/Steane_code