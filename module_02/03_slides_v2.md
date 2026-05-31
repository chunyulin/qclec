## Slide 1 – Module 2 Overview  
**Title:** Quantum Gates & Circuit Models – Why They Matter  

- Quantum computation = manipulation of quantum states with **quantum gates**  
- Analogy: classical logic gates → quantum gates act on **qubits** (superposition + entanglement)  
- *Goal of this module*:  
  1. Understand the **circuit model** (wires + gates + measurements)  
  2. Master the **universal gate sets** that underpin all algorithms  
  3. Learn **circuit‑optimisation** techniques for fault‑tolerant hardware  

**Speaker notes** *(≈30 s)*  
- Emphasise that unlike bits, a qubit can be anywhere on the Bloch sphere –‑ a visual intuition will recur.  
- Point out that the whole “algorithm” is just a picture of gates laid out in time.  

**Visual aid** – Bloch‑sphere rotation illustration:  
```markdown
![Bloch sphere rotation sequence](https://upload.wikimedia.org/wikipedia/commons/9/96/Bloch_sphere.svg)
```  

---  

## Slide 2 – Historical Context & Solovay‑Kitaev Theorem  
**Title:** From Early Ideas to a Universal Approximation Theorem  

- 1997 – Solovay & Kitaev introduce the **Solovay‑Kitaev theorem** (any single‑qubit unitary ≈ sequence from a fixed universal set)  
- 2005 – Dawson & Nielsen give a **constructive algorithm** and bound the gate‑count overhead【1†source】  
- Fault‑tolerant era (mid‑2000s): **Clifford + T** becomes the de‑facto universal set for error‑corrected architectures【3†source】  

**Speaker notes** *(≈45 s)*  
- Mention that the original Solovay‑Kitaev paper (Dawson & Nielsen, 2005) provides the *practical* recipe we actually use in compilation.  
- Explain why fault‑tolerance forces us to pick a gate set that can be **transversal** (Clifford + T).  

**Visual aid** – Timeline graphic (simple SVG generated on‑the‑fly):  
```markdown
![Historical timeline](data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAwIiBoZWlnaHQ9IjIwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCB3aWR0aD0iNjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0iI2ZmZiIvPjx0ZXh0IHg9IjMwIiB5PSI1MCIgZm9udC1zaXplPSIxNnB4IiBmaWxsPSIjMDAwIj5Tb2xvd2F5ICgyMDAwKTwvdGV4dD48dGV4dCB4PSIzMCIgeT0iOTAiIGZvbnQtc2l6ZT0iMTRweCIgZmlsbD0iIzAwMCI+RGF3c29uICYgTmljaHVzbG93ICgyMDA1KTwvdGV4dD48dGV4dCB4PSIzMCIgeT0iMTMwIiBmb250LXNpemU9IjE0cHgiIGZpbGw9IiMwMDAiPkNsYWZmb3J0ICsgVCAoZGV2IDIwMDUpPC90ZXh0Pjwvc3ZnPg==)
```  

---  

## Slide 3 – Quantum Circuit Model & Universal Gate Sets  
**Title:** Building Blocks of a Quantum Program  

- **Circuit model**: qubit **wires** (horizontal) + **gate symbols** (vertical) → time flows left‑to‑right  
- **Measurement nodes** terminate wires, converting quantum info to classical bits  
- **Universal gate sets**:  
  - **Single‑qubit** (e.g. H, S, T, X, Y, Z)  
  - **Entangling two‑qubit** (CNOT, CZ, iSWAP) –‑ sufficient for any multi‑qubit unitary when combined with single‑qubit gates  
- Fault‑tolerant architectures favour **Clifford + T** (Clifford = {H, S, CNOT}; T = non‑Clifford, error‑detectable)  

**Speaker notes** *(≈30 s)*  
- Show a tiny circuit with a wire, a Hadamard, then a CNOT –‑ “this is a program”.  
- Stress that **universality** means “you can build *anything* with these bricks”.  

**Visual aid** – Standard symbols for CNOT, CZ, iSWAP (from the IBM Qiskit textbook):  
```markdown
![Two‑qubit gate symbols](https://raw.githubusercontent.com/qiskit-community/qiskit-textbook/master/images/figures/2-qubit-gates.png)
```  

---  

## Slide 4 – Single‑Qubit Gates & Bloch‑Sphere Rotations  
**Title:** Rotations on the Bloch Sphere  

- **Pauli‑X** ≡ 180° rotation about **X‑axis** → flips |0⟩ ↔ |1⟩  
- **Pauli‑Y** ≡ 180° rotation about **Y‑axis**  
- **Pauli‑Z** ≡ 180° rotation about **Z‑axis** (phase flip)  
- **Hadamard (H)** = rotation taking |0⟩ ↔ (|0⟩ + |1⟩)/√2  
- **Phase gates**: S = R<sub>z</sub>(π/2), T = R<sub>z</sub>(π/4)  

**Speaker notes** *(≈45 s)*  
- Demonstrate algebraically: **U = R<sub>z</sub>(α) R<sub>y</sub>(β) R<sub>z</sub>(γ)** (Euler decomposition).  
- Mention that any single‑qubit gate can be seen as a **rotation vector** on the Bloch sphere.  

**Visual aid** – Bloch‑sphere with arrows for X, Y, Z, H, S, T rotations (adapted from Nielsen & Chuang):  
```markdown
![Bloch sphere with gate arrows](https://quantumcomputing.stackexchange.com/questions/7538/quantum-gates-on-the-bloch-sphere?download=1)
```  

---  

## Slide 5 – Two‑Qubit Entangling Gates  
**Title:** Creating Entanglement  

- **CNOT** (control → target): flips target if control = |1⟩  
- **CZ**: adds a π‑phase to |11⟩ (control‑Z)  
- **iSWAP**: swaps amplitudes of |01⟩ and |10⟩, adds a phase *i* to each swapped term  
- Entanglement ↔ **non‑separable** states (e.g., Bell state via H + CNOT)  

**Speaker notes** *(≈40 s)*  
- Walk through the Bell‑state preparation circuit step‑by‑step.  
- Highlight that **any** entangling two‑qubit gate together with single‑qubit rotations is universal.  

**Visual aid** – Circuit symbols (same image as slide 3; reused for consistency).  

---  

## Slide 6 – Multi‑Qubit Gates (Toffoli & Fredkin)  
**Title:** Beyond Two Qubits  

- **Toffoli (CCNOT)**: NOT on target iff *both* controls = |1⟩ → reversible AND  
- **Fredkin (CSWAP)**: swaps two target qubits conditional on a control → reversible swapping  
- Implementations usually **decompose** into CNOT + single‑qubit gates (Solovay‑Kitaev guarantees the decomposition exists)  

**Speaker notes** *(≈30 s)*  
- Explain why these gates are useful for classical‑logic embedding (e.g., arithmetic circuits).  
- Mention the **gate‑count penalty** when decomposing into the Clifford + T set.  

**Visual aid** – Toffoli gate diagram (Qiskit symbol):  
```markdown
![Toffoli gate symbol](https://raw.githubusercontent.com/qiskit-community/qiskit-textbook/master/images/figures/toffoli.png)
```  

---  

## Slide 7 – Quantum Fourier Transform (QFT)  
**Title:** The Quantum Fourier Transform  

- Core subroutine in many algorithms (Shor, phase estimation)  
- **Unitary**:  
  \[
  U_{\text{QFT}}|x\rangle = \frac{1}{\sqrt{N}}\sum_{y=0}^{N-1}e^{2\pi i xy/N}|y\rangle,\quad N=2^{n}
  \]  
- **Circuit structure** (for *n* qubits):  
  1. **Hadamard** on qubit 0 → controlled‑phase R<sub>k</sub> on qubits 1…n‑1  
  2. Repeat for qubit 1, 2, …  
  3. **Swap network** to reverse qubit order (final step)  
- **Depth**:  
  - *Full parallelism*: **O(n)** (all controlled‑phases at a given layer executed simultaneously)  
  - *Serial implementation*: **O(n²)** –‑ each controlled‑phase executed sequentially  

**Speaker notes** *(≈60 s)*  
- Emphasise the *parallel* vs *serial* depth distinction –‑ crucial for hardware with limited coherence time.  
- Sketch the swap‑network and note that it can be omitted when the output order is irrelevant.  

**Visual aid** – QFT circuit (including final swap network):  
```markdown
![QFT circuit diagram](https://upload.wikimedia.org/wikipedia/commons/6/6c/Quantum_Fourier_transform_circuit.svg)
```  

---  

## Slide 8 – Circuit Simplification & Optimization  
**Title:** Shrinking the Circuit  

- **Gate cancellation** – adjacent inverse gates (e.g., X X → I)  
- **Commutation rules** – move commuting gates past each other to expose cancellations  
- **Circuit identities** – e.g., CNOT‑CNOT = I, H‑Z‑H = X, etc.  
- **Depth reduction** – re‑order to enable parallel execution (especially for QFT)  
- **Transpilation** (Qiskit): map logical → physical qubits, insert **SWAPs**, and target a specific **gate basis** (Clifford + T)  

**Speaker notes** *(≈45 s)*  
- Show a concrete example: two back‑to‑back CNOTs with identical control/target → remove them.  
- Mention that **compiler passes** automate most of these steps, but manual insight remains valuable.  

**Visual aid** – Before/after simplification diagram (hand‑drawn ASCII):  
```markdown
Before:   CNOT ──► CNOT   →   After:   Identity
```  

---  

## Slide 9 – Lab: Qiskit Circuit Compilation  
**Title:** Hands‑On – From Algorithm to Hardware  

- **Step 1** – Define a logical circuit (e.g., 4‑qubit QFT) in Qiskit  
- **Step 2** – `transpile(..., basis_gates=['u1','u2','cx'])` **or** `basis_gates=['h','t','cx']` for Clifford + T  
- **Step 3** – Map logical qubits → device topology (`coupling_map`)  
- **Step 4** – Run the optimiser (`optimization_level=3`) to minimise depth & gate count  
- **Outcome** – Report: total gate count, depth, and **fidelity estimate** based on error rates  

**Speaker notes** *(≈30 s)*  
- Encourage students to compare the *raw* circuit vs the *transpiled* version and reflect on the impact of topology constraints.  

**Visual aid** – Qiskit “circuit drawer” screenshot (generated on‑the‑fly with `circuit_drawer` using `mpl` backend). Use a placeholder:  
```markdown
![Qiskit circuit before/after transpilation](https://qiskit.org/documentation/_static/img/portraits/qiskit_circuit.png)
```  

---  

## Slide 10 – Key Equations & Algorithms  
**Title:** Formal Tools  

- **Euler Rotation Formula** (single‑qubit unitary decomposition)  
  \[
  U = R_z(\alpha)\,R_y(\beta)\,R_z(\gamma)
  \]  
  where \(R_{z/y}(\theta)=e^{-i\theta\sigma_{z/y}/2}\)  

- **Quantum Fourier Transform** (re‑stated)  
  \[
  U_{\text{QFT}}|x\rangle = \frac{1}{\sqrt{N}}\sum_{y=0}^{N-1}e^{2\pi i xy/N}\,|y\rangle,\quad N=2^{n}
  \]  

- **Solovay‑Kitaev bound**: For a universal gate set *G*, any single‑qubit unitary can be approximated within ε using **O(logⁿ(1/ε))** gates (n≈3–4)  

**Speaker notes** *(≈35 s)*  
- Walk through a quick example: decompose a rotation of 30° about the Y‑axis using H S H.  

**Visual aid** – Equation rendering (LaTeX via MathJax works in most slide viewers).  

---  

## Slide 11 – Conclusion & Take‑aways  
**Title:** Recap & Outlook  

- **Quantum gates** = the language of quantum algorithms; mastery of the **circuit model** is prerequisite for any advanced work.  
- **Universal sets** (Clifford + T, others) are rooted in the **Solovay‑Kitaev theorem** –‑ guarantees we can approximate any computation.  
- **Optimization** (gate cancellation, parallelism) is essential to mitigate decoherence.  
- **QFT** exemplifies how depth scaling impacts feasibility; parallel execution is the only realistic path for large *n*.  

**Speaker notes** *(≈45 s)*  
- Invite questions on any gate‑set choice for students’ research hardware.  
- Highlight the upcoming Module 3 (Quantum Error Correction) where these gates will be protected by logical encoding.  

**Visual aid** – Summary graphic combining Bloch sphere, a CNOT symbol, and the QFT circuit in a single panel (collage). Use a placeholder collage URL:  
```markdown
![Module 2 summary collage](https://i.imgur.com/6bJkZ9U.png)
```  

---  

## References (expanded)  

1. Kitaev, A. (1997). *Quantum computations: algorithms and error correction*. https://arxiv.org/abs/quant-ph/9707021  
2. Dawson, C. M., & Nielsen, M. A. (2005). *The Solovay‑Kitaev algorithm*. https://arxiv.org/abs/quant-ph/0505030  
3. Bravyi, S., & Kitaev, A. (2005). *Universal quantum computation with ideal Clifford gates and noisy ancillas*. https://arxiv.org/abs/quant-ph/0403025  
4. Nielsen, M. A., & Chuang, I. L. (2010). *Quantum Computation and Quantum Information*. Cambridge University Press.  

---  

*All slides are provided in **Markdown** format ready for export to Reveal.js, Marp, or any Markdown‑based slide renderer.*