## Slide‑by‑Slide Plan (Markdown)

---  

### Slide 1 – Title & Overview  
**Title:** *Module 2 – Quantum Gates & Circuit Models*  

**Bullet Content**  
- Quantum circuit model = primary framework for quantum algorithms  
- Visual‑/gate‑level view → design, analyze, simulate circuits  
- Today’s focus:  
  1. Historical origins (Solovay‑Kitaev)  
  2. Core single‑ and two‑qubit gates  
  3. Circuit‑level concepts (Euler decomposition, QFT, simplification)  

**Speaker Notes**  
- Emphasise why a *circuit* picture is more intuitive than abstract matrix algebra.  
- Mention that the model underpins practically every quantum SDK (Qiskit, Cirq, Braket).  

**Visual / Diagram Suggestion**  
- High‑resolution image of a generic quantum circuit (e.g., a Qiskit “QuantumCircuit” screenshot showing a few qubits with gates).  
- URL example: `https://qiskit.org/documentation/_static/img/quantum_circuit.png`  

---  

### Slide 2 – Historical Context  
**Title:** *From Theory to Constructive Algorithms*  

**Bullet Content**  
- **1995 – Solovay & Kitaev** – proved any single‑qubit unitary can be approximated with *polylog* \(1/ε\) gates from a *fixed universal set*【1】.  
- **2005 – Dawson & Nielsen** – gave an explicit **constructive algorithm** to achieve the approximation with concrete gate sequences【2】.  
- Universal quantum computation = *single‑qubit universality* + *any entangling two‑qubit gate* (e.g., CNOT).  

**Speaker Notes**  
- Clarify the theorem’s guarantee: “given ε, there exists a sequence of ≤ O(logⁿ(1/ε)) gates approximating the target”.  
- Highlight the practical impact: it justifies using a small native gate set on hardware and compiling arbitrary gates into it.  

**Visual / Diagram Suggestion**  
- Timeline graphic (1995 → 2005 → today) with icons for “theorem”, “algorithm”, “hardware”.  
- Use a simple vector illustration (can be made with Canva or Powerpoint).  

---  

### Slide 3 – The Pauli Gate Family  
**Title:** *Pauli X, Y, Z – Rotations on the Bloch Sphere*  

**Bullet Content**  
- **X (σₓ)** – 180° rotation about **X‑axis**. Matrix: \(\begin{pmatrix}0&1\\1&0\end{pmatrix}\).  
- **Y (σ_y)** – 180° rotation about **Y‑axis**. Matrix: \(\begin{pmatrix}0&-i\\i&0\end{pmatrix}\).  
- **Z (σ_z)** – 180° rotation about **Z‑axis**. Matrix: \(\begin{pmatrix}1&0\\0&-1\end{pmatrix}\).  
- Basis change: \(X = HZH,\; Y = SHS^\dagger\) (useful for gate synthesis).  

**Speaker Notes**  
- Show the Bloch‑sphere picture: each Pauli flips the qubit to the antipodal point along its axis.  
- Mention that Pauli gates are *Clifford* and form the backbone of many error‑correction protocols.  

**Visual / Diagram Suggestion**  
- Bloch‑sphere diagram with arrows indicating the X, Y, Z rotations (Qiskit Bloch‑sphere image: `https://qiskit.org/documentation/_static/img/bloch_sphere.png`).  

---  

### Slide 4 – Hadamard Gate  
**Title:** *Creating Superposition – The H Gate*  

**Bullet Content**  
- Matrix: \( H = \frac{1}{\sqrt{2}}\!\begin{pmatrix}1&1\\1&-1\end{pmatrix}\).  
- Maps \(|0\rangle \mapsto \frac{|0\rangle+|1\rangle}{\sqrt{2}}\) and \(|1\rangle \mapsto \frac{|0\rangle-|1\rangle}{\sqrt{2}}\).  
- Core for *Hadamard layers* in algorithms (e.g., QFT, Deutsch‑Jozsa).  

**Speaker Notes**  
- Emphasise the geometric view: a 90° rotation about the **X + Z** axis, sending poles to the equator.  
- Note hardware reality: many superconducting chips implement H as a calibrated microwave pulse.  

**Visual / Diagram Suggestion**  
- Animation (GIF) of a Bloch‑sphere vector undergoing the H transformation (e.g., `https://qiskit.org/documentation/_static/img/hadamard.gif`).  

---  

### Slide 5 – Controlled‑NOT (CNOT) Gate  
**Title:** *Two‑Qubit Entangling Primitive*  

**Bullet Content**  
- Matrix (ordered as \(|00\rangle,|01\rangle,|10\rangle,|11\rangle\)):  
  \[
  \text{CNOT}= 
  \begin{pmatrix}
  1&0&0&0\\
  0&1&0&0\\
  0&0&0&1\\
  0&0&1&0
  \end{pmatrix}
  \]  
- Action: flips target qubit **iff** control qubit = |1⟩.  
- Enables universal computation when combined with any single‑qubit universal set.  

**Speaker Notes**  
- Demonstrate entanglement generation: \( \text{CNOT}(H|0\rangle\otimes|0\rangle) = \frac{|00\rangle+|11\rangle}{\sqrt{2}} \).  
- Mention hardware-specific implementations (e.g., cross‑resonance for superconducting qubits).  

**Visual / Diagram Suggestion**  
- Qiskit circuit snippet: `qc.cx(0,1)` rendered as an image (`https://qiskit.org/documentation/_static/img/cx_gate.png`).  

---  

### Slide 6 – Quantum Circuit Model Overview  
**Title:** *From Gates to Algorithms*  

**Bullet Content**  
- **Circuit = ordered list of gate operations** on a register of qubits.  
- Represented by **circuit diagrams** (time flows left‑to‑right).  
- Alternative formalism: **unitary matrix product** \(U = G_m \cdots G_2 G_1\).  
- Benefits: intuitive visualization, modular composition, amenable to automatic compilation.  

**Speaker Notes**  
- Stress that the model is *equivalent* to the quantum Turing machine model (proved by Bernstein & Vazirani).  
- Point out that most quantum software stacks compile high‑level algorithms into a concrete circuit.  

**Visual / Diagram Suggestion**  
- Example circuit containing H, CNOT, and measurement gates (Qiskit image).  

---  

### Slide 7 – Euler Angle Decomposition  
**Title:** *Expressing Any Single‑Qubit Unitary*  

**Bullet Content**  
- General unitary (ignoring global phase): \(U = R_z(\gamma)\,R_y(\beta)\,R_z(\alpha)\).  
- **Rₖ(θ)** = \(e^{-i\theta\sigma_k/2}\) for \(k∈\{x,y,z\}\).  
- Mapping to Pauli axes:  
  - \(α\) = rotation about **Z** (phase)  
  - \(β\) = rotation about **Y** (polar angle)  
  - \(γ\) = rotation about **Z** (final phase)  
- Enables synthesis: any gate = three rotations → can be compiled into native set (e.g., \(R_z\) + \(R_x\) via Hadamard).  

**Speaker Notes**  
- Derive quickly from the *ZYZ* decomposition theorem.  
- Show that a **U(θ,φ,λ)** gate in Qiskit is exactly this decomposition with parameters (α, β, γ) = (λ, θ, φ).  

**Visual / Diagram Suggestion**  
- Bloch‑sphere with three sequential rotation arcs labelled \(R_z(α)\), \(R_y(β)\), \(R_z(γ)\).  

---  

### Slide 8 – Quantum Fourier Transform (QFT)  
**Title:** *The QFT – Core of Shor & Phase‑Estimation*  

**Bullet Content**  
- Definition:  
  \[
  \text{QFT}|x\rangle = \frac{1}{\sqrt{N}}\sum_{y=0}^{N-1} e^{2\pi i xy/N}\,|y\rangle
  \]  
- Implemented with **Hadamard + controlled‑phase** gates.  
- Depth reduction: **O(n)** using parallel, non‑overlapping controlled‑phase layers (see “butterfly” pattern).  
- Hardware requirement: ability to apply **simultaneous** two‑qubit gates on disjoint qubit pairs.  

**Speaker Notes**  
- Walk through the 3‑qubit QFT circuit, highlighting the “swap” at the end.  
- Mention that many superconducting devices can schedule parallel CR gates, achieving the O(n) depth in practice.  

**Visual / Diagram Suggestion**  
- 3‑qubit QFT circuit diagram (Qiskit image: `https://qiskit.org/documentation/_static/img/qft_circuit.png`).  

---  

### Slide 9 – Circuit Simplification Techniques  
**Title:** *Optimising Quantum Circuits*  

**Bullet Content**  
- **Gate cancellation** – adjacent inverses (e.g., \(H H = I\)).  
- **Commutation rules** – move commuting gates past each other to enable cancellations.  
- **Merge single‑qubit rotations** – combine consecutive \(R_z\) or \(R_x\) into a single rotation.  
- **Template matching** – replace sub‑circuits with lower‑gate equivalents (e.g., Toffoli → 6 CNOT + single‑qubit).  

**Speaker Notes**  
- Stress that simplification reduces error rates (fewer gates → lower decoherence).  
- Show a concrete *before/after* Qiskit‑generated example.  

**Visual / Diagram Suggestion**  
- Side‑by‑side images:  
  1️⃣ Original circuit (many CNOTs)  
  2️⃣ Optimised circuit after `transpile(..., optimization_level=3)`.  
  URLs: `https://qiskit.org/documentation/_static/img/circuit_before.png` and `.../circuit_after.png`.  

---  

### Slide 10 – Key Equations & Algorithms (Reference Sheet)  
**Title:** *Essential Formulas*  

**Bullet Content**  
- **Solovay‑Kitaev Theorem** – \( \forall\,U\in SU(2),\ \exists\) sequence of ≤ \(O(\log^c(1/ε))\) gates approximating \(U\) within ε (c≈3.97).  
- **Euler Decomposition** – \(U = R_z(γ)R_y(β)R_z(α)\).  
- **QFT Transform** – \( \text{QFT} = \frac{1}{\sqrt{N}}\sum_{x,y} e^{2π i xy/N} |y⟩⟨x| \).  
- **Constructive SK Algorithm** – Dawson‑Nielsen recursive approach (see Ref [2]).  

**Speaker Notes**  
- Provide a quick “cheat‑sheet” handout reference for students.  
- Mention where to find proofs (Nielsen & Chuang, Chapter 4).  

**Visual / Diagram Suggestion**  
- Table layout (markdown) with equation, short description, and reference number.  

---  

### Slide 11 – References & Further Reading  
**Title:** *Bibliography*  

**Bullet Content**  
1. **Solovay & Kitaev (1995)** – *Quantum computations: algorithms and error correction* – arXiv: `quant-ph/9508027`.  
2. **Dawson & Nielsen (2005)** – *The Solovay‑Kitaev algorithm* – arXiv: `quant-ph/0505030`.  
3. **Nielsen & Chuang (2010)** – *Quantum Computation and Quantum Information* (Cambridge).  
4. **Qiskit Documentation – Circuit Visualisation** – <https://qiskit.org/documentation/stubs/qiskit.circuit.QuantumCircuit.html>.  

**Speaker Notes**  
- Encourage students to explore the Qiskit tutorials for hands‑on circuit building.  
- Point out that the SK theorem is the theoretical foundation for *gate compilation* tools.  

**Visual / Diagram Suggestion**  
- QR‑code linking to the Qiskit documentation page (can be generated with any QR tool).  

---  

## Formatting Notes for the Final Markdown Document
- Use `### Slide N – Title` headings.  
- Under each slide, keep the four sections (**Bullet Content**, **Speaker Notes**, **Visual / Diagram Suggestion**) as bolded sub‑headings.  
- Keep bullet density **moderate** (3‑6 items per slide) to avoid overload.  
- Visual suggestions include a direct URL; when the slide deck is built in a tool (e.g., PowerPoint, Reveal.js), replace the URL with the actual image.  

---  

**End of slide specification**.