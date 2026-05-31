## Slide‑by‑Slide Plan – *Foundations of Quantum Information*  

---  

### Slide 1 – Title & Module Overview  
**Title**  
- *Module 1 – Foundations of Quantum Information*  

**Bullet Content**  
- Why quantum information matters → new computational paradigm  
- Interdisciplinary roots: quantum mechanics + CS + information theory  
- Road‑map for this module  

**Speaker Notes**  
- Emphasise the “paradigm shift” narrative; give a one‑sentence teaser for each upcoming topic.  
- Mention that today’s lecture builds the language needed for later algorithms (e.g. teleportation, Shor).  

**Visual/Diagram Suggestion**  
- Simple schematic showing three overlapping circles (QM, CS, Info Theory) converging to “Quantum Information”.  

---  

### Slide 2 – Historical Context  
**Title**  
- *From Feynman’s Idea to Bell’s Theorem*  

**Bullet Content**  
- 1982: Feynman → quantum simulation advantage (cite [¹])  
- 1985: Deutsch → universal quantum computer (cite [²])  
- 1964: EPR paradox & Bell’s theorem → entanglement as resource (cite [³])  

**Speaker Notes**  
- Brief anecdote: Feynman’s 1982 talk at MIT.  
- Highlight the logical progression: simulation → universality → non‑local correlations.  

**Visual/Diagram Suggestion**  
- Timeline graphic with three milestones and thumbnail icons (computer, circuit, entangled pair).  

---  

### Slide 3 – Postulate 1: Quantum State  
**Title**  
- *State Space – Vectors in Hilbert Space*  

**Bullet Content**  
- Any isolated system ↦ a normalized vector \(|\psi\rangle\) in a complex Hilbert space  
- Single‑qubit example: \(|\psi\rangle = \alpha|0\rangle + \beta|1\rangle\)  
- Normalization: \(|\alpha|^{2}+|\beta|^{2}=1\)  

**Speaker Notes**  
- Stress that “state” is *knowledge* about the system, not a hidden variable.  
- Mention Dirac notation convention (ket, bra).  

**Visual/Diagram Suggestion**  
- Bloch‑sphere silhouette with a point labeled \(|\psi\rangle\) and the vector decomposition.  

---  

### Slide 4 – Postulate 2: Unitary Evolution  
**Title**  
- *Dynamics – Unitary Operators*  

**Bullet Content**  
- Closed system evolves via a unitary \(U\) : \(|\psi'\rangle = U|\psi\rangle\)  
- Property: \(U^{\dagger}U = I\) (preserves inner product)  
- Example: Hadamard gate \(H\) acting on \(|0\rangle\)  

**Speaker Notes**  
- Explain physically: evolution = Schrödinger equation → unitary map.  
- Show how gates in a circuit are just specific unitaries.  

**Visual/Diagram Suggestion**  
- Circuit diagram: single wire, Hadamard gate, input \(|0\rangle\), output labeled \(|+\rangle\).  

---  

### Slide 5 – Qubit & Dirac Notation Recap  
**Title**  
- *The Qubit: Superposition & Notation*  

**Bullet Content**  
- Qubit ↔ 2‑dimensional Hilbert space  
- Superposition: arbitrary linear combo of \(|0\rangle,|1\rangle\)  
- Dirac notation compactly encodes states & operators  

**Speaker Notes**  
- Reinforce that \(\alpha,\beta\) are complex amplitudes, not probabilities.  
- Quick reminder of bra–ket inner product \(\langle\phi|\psi\rangle\).  

**Visual/Diagram Suggestion**  
- Bloch sphere with axes labeled \(x, y, z\) and an arrow indicating a generic \(|\psi\rangle\).  

---  

### Slide 6 – Bloch‑Sphere Coordinates  
**Title**  
- *From Amplitudes to Geometry*  

**Bullet Content**  
- Any pure qubit: \(|\psi\rangle = \cos(\theta/2) |0\rangle + e^{i\phi}\sin(\theta/2) |1\rangle\)  
- Coordinates:  
  - \(x = 2\operatorname{Re}(\alpha^{*}\beta)\)  
  - \(y = 2\operatorname{Im}(\alpha^{*}\beta)\)  
  - \(z = |\alpha|^{2} - |\beta|^{2}\)  
- \((x,y,z)\) lies on unit sphere  

**Speaker Notes**  
- Derive quickly from the amplitude parameterisation.  
- Mention usefulness: visual intuition for single‑qubit gates as rotations.  

**Visual/Diagram Suggestion**  
- Full Bloch sphere with a point labeled \((\theta,\phi)\) and an inset showing the mapping from \(\alpha,\beta\) to \((x,y,z)\).  

---  

### Slide 7 – Tensor Products & Composite Systems  
**Title**  
- *Multiple Qubits – Tensor Product Spaces*  

**Bullet Content**  
- Two‑qubit space: \(\mathbb{C}^{2}\otimes\mathbb{C}^{2} = \mathbb{C}^{4}\)  
- Basis: \(|00\rangle,|01\rangle,|10\rangle,|11\rangle\)  
- General state: \(\sum_{i,j}c_{ij}|i\rangle\otimes|j\rangle\)  

**Speaker Notes**  
- Clarify “⊗” as a way to combine independent Hilbert spaces.  
- Stress exponential growth of dimension with qubit count.  

**Visual/Diagram Suggestion**  
- Grid of four basis vectors with arrows pointing to a generic coefficient matrix \([c_{ij}]\).  

---  

### Slide 8 – Entanglement & Bell States  
**Title**  
- *Maximally Entangled Two‑Qubit States*  

**Bullet Content**  
- Entanglement = non‑separable state  
- Bell states (examples):  
  - \(|\Phi^{+}\rangle = \frac{1}{\sqrt{2}}(|00\rangle+|11\rangle)\)  
  - \(|\Psi^{-}\rangle = \frac{1}{\sqrt{2}}(|01\rangle-|10\rangle)\)  
- Operational significance: teleportation, superdense coding  

**Speaker Notes**  
- Explain “cannot be written as product of individual qubit states”.  
- Briefly mention experimental verification (Bell‑inequality violations).  

**Visual/Diagram Suggestion**  
- Two‑qubit circuit generating \(|\Phi^{+}\rangle\): Hadamard on qubit 0, CNOT control 0 → target 1, with output state label.  

---  

### Slide 9 – Density Matrices – Mixed States  
**Title**  
- *Statistical Ensembles and the Density Operator*  

**Bullet Content**  
- Pure state \(|\psi\rangle\) → \(\rho = |\psi\rangle\langle\psi|\)  
- Mixed state: \(\displaystyle \rho = \sum_{i} p_{i}\,|\psi_{i}\rangle\langle\psi_{i}|\)  
- Properties: \(\rho \ge 0,\; \operatorname{Tr}(\rho)=1\)  

**Speaker Notes**  
- Emphasise that density matrices encode both quantum and classical uncertainty.  
- Show simple example: 50 % \(|0\rangle\), 50 % \(|1\rangle\).  

**Visual/Diagram Suggestion**  
- Matrix representation of a 2‑level mixed state (e.g., diagonal \(\begin{pmatrix}0.5 & 0 \\ 0 & 0.5\end{pmatrix}\)).  

---  

### Slide 10 – Expectation Values & Observables  
**Title**  
- *Measurements via the Trace Formalism*  

**Bullet Content**  
- Observable \(A\) (Hermitian) → expectation \(\langle A\rangle = \operatorname{Tr}(\rho A)\)  
- For pure \(\rho = |\psi\rangle\langle\psi|\) reduces to \(\langle\psi|A|\psi\rangle\)  

**Speaker Notes**  
- Connect to lab practice: measuring Pauli‑\(Z\) expectation on a qubit.  

**Visual/Diagram Suggestion**  
- Equation highlighted with a small “measurement box” graphic.  

---  

### Slide 11 – Generalized Measurements (POVM)  
**Title**  
- *Beyond Projective Measurements*  

**Bullet Content**  
- POVM elements \(\{E_{m}\}\) with \(E_{m}\ge0\) and \(\sum_{m}E_{m}=I\)  
- Probability of outcome \(m\): \(p(m)=\operatorname{Tr}(\rho E_{m})\)  
- Example: Trine measurement (three equally‑spaced axes in the \(xy\)‑plane)  

**Speaker Notes**  
- Explain why POVMs are needed (e.g., optimal state discrimination).  

**Visual/Diagram Suggestion**  
- Bloch‑sphere slice showing three vectors spaced \(120^{\circ}\) apart representing trine POVM axes.  

---  

### Slide 12 – Decoherence & Kraus Operators  
**Title**  
- *Modeling Open‑System Evolution*  

**Bullet Content**  
- Open system dynamics: \(\displaystyle \rho' = \sum_{k}E_{k}\,\rho\,E_{k}^{\dagger}\)  
- Completeness: \(\sum_{k}E_{k}^{\dagger}E_{k}=I\)  
- Example: Amplitude‑damping channel with Kraus operators \(K_{0},K_{1}\)  

**Speaker Notes**  
- Relate to physical picture: loss of energy to environment.  
- Mention that Kraus representation is equivalent to system‑plus‑environment unitary tracing out the bath.  

**Visual/Diagram Suggestion**  
- Circuit‐style diagram: system qubit interacting with an ancilla (environment) then discarding ancilla.  

---  

### Slide 13 – Lab Demo: State Tomography (Qiskit)  
**Title**  
- *Reconstructing \(\rho\) on a Real Device*  

**Bullet Content**  
- Prepare Bell state \(|\Phi^{+}\rangle\) with H + CNOT  
- Run Qiskit `StateTomography` experiment (shots = 4096)  
- Compute fidelity vs. ideal density matrix  

**Speaker Notes**  
- Walk through the Python snippet line‑by‑line, highlighting `StateTomography` class.  
- Explain fidelity as a figure of merit (1 = perfect reconstruction).  

**Visual/Diagram Suggestion**  
- Screenshot of the Qiskit notebook output (fidelity value) – can be added later in the actual deck.  

---  

### Slide 14 – Summary & Outlook  
**Title**  
- *Key Take‑aways*  

**Bullet Content**  
- Quantum state = vector; evolution = unitary; measurement = trace rule  
- Entanglement ↔ non‑separable tensor products (Bell states)  
- Mixed states & decoherence captured by density matrices & Kraus maps  
- Tools: Bloch sphere, POVMs, tomography → bridge theory ↔ experiment  

**Speaker Notes**  
- Reinforce how each concept will be reused in later modules (quantum algorithms, error correction).  

**Visual/Diagram Suggestion**  
- Composite image merging Bloch sphere, Bell state circuit, and a density‑matrix diagram.  

---  

### Slide 15 – References  
**Title**  
- *Core Literature*  

**Bullet Content**  
- Feynman (1982) – *Simulating physics with computers*  
- Deutsch (1985) – *Quantum theory, the Church‑Turing principle…*  
- Bell (1964) – *On the Einstein‑Podolsky‑Rosen paradox*  
- Nielsen & Chuang – *Quantum Computation and Quantum Information* (10th Anniv.)  
- Preskill (2024) – Lecture notes, Caltech  

**Speaker Notes**  
- Encourage students to read the original papers for historical context.  

**Visual/Diagram Suggestion**  
- Small QR‑code linking to the arXiv versions of the key references.  

---  

*End of slide plan.*