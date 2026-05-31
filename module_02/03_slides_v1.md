**Slide 1 – Introduction to Quantum Gates & Circuit Models**  
**Title**  
- Quantum computing manipulates qubits via quantum gates.  
- Gates are combined into quantum circuits.  
- Mastery of gates + circuit models = ability to design quantum algorithms.  

**Speaker notes**  
Introduce the central role of gates and circuits. Emphasize that, unlike classical bits, qubits can exist in superposition and become entangled, so gate operations are fundamentally linear‑unitary transformations. This slide sets the stage for the deeper material that follows.  

**Visual/diagram suggestion**  
A simple block diagram: “Qubit wires → Gate symbols → Output wires”, with an arrow labeling “Quantum circuit”.  

---  

**Slide 2 – Historical Context: The Quantum Circuit Model**  
**Title**  
- Proposed by David Deutsch, 1989.  
- Represents computation as a network of quantum wires (qubits) and gate nodes.  
- Forms the backbone of modern quantum algorithm design.  

**Speaker notes**  
Briefly recount Deutsch’s seminal paper and how the circuit model parallels classical Boolean circuits but with unitary gates. Highlight that the model abstracts away physical implementation details, allowing algorithmic reasoning.  

**Visual/diagram suggestion**  
A timeline graphic showing “1989 – Deutsch” → “Quantum circuit model” → “Current quantum SDKs”.  

---  

**Slide 3 – Universal Gate Sets**  
**Title**  
- A set is *universal* if any unitary can be approximated arbitrarily well.  
- Solovay‑Kitaev theorem: polylogarithmic overhead for approximating any unitary.  
- Common universal sets:  
  - {H, T, CNOT} (Clifford + T)  
  - {RX(π/2), RY(π/2), CZ}  

**Speaker notes**  
Explain why universality matters: it guarantees that a finite toolbox suffices for any algorithm. Sketch the Solovay‑Kitaev bound (≈O(log⁴ (1/ε))) and why it underpins fault‑tolerant compilation.  

**Visual/diagram suggestion**  
A Venn diagram: “All unitaries” ⇐ “Sequences of gates from a universal set”.  

---  

**Slide 4 – Single‑Qubit Decomposition (Euler Angles)**  
**Title**  
- Any single‑qubit unitary U can be written as `U = Rz(α) Ry(β) Rz(γ)` (ZYZ decomposition).  
- Rotations Rz, Ry are elementary gates implementable on all hardware.  
- Parameters (α, β, γ) are the Euler angles of the Bloch sphere rotation.  

**Speaker notes**  
Derive the ZYZ form briefly, noting that it follows from SU(2) parametrization. Emphasize that most SDKs expose a `U3(θ, φ, λ)` gate which is equivalent.  

**Visual/diagram suggestion**  
Bloch sphere with successive rotations: first around *z* (α), then *y* (β), then *z* (γ).  

---  

**Slide 5 – Multi‑Qubit Gates & Entanglement**  
**Title**  
- **CNOT**: flips target if control = |1⟩. Matrix representation shown.  
- **CZ**: applies Z on target conditioned on control = |1⟩.  
- **iSWAP**: swaps |01⟩ ↔ |10⟩ with a phase *i*.  
- These gates generate entanglement—essential for quantum speed‑up.  

**Speaker notes**  
Present the truth tables and matrix forms. Highlight that CNOT + single‑qubit rotations already generate any two‑qubit unitary (universality). Mention hardware‑specific native two‑qubit gates (e.g., iSWAP on superconducting platforms).  

**Visual/diagram suggestion**  
Circuit snippets:  
`---●---`    `---X---` (CNOT)  
`---●---`    `---Z---` (CZ)  
`---iSWAP---` (iSWAP).  

---  

**Slide 6 – Quantum Fourier Transform (QFT)**  
**Title**  
- Core subroutine in many quantum algorithms (e.g., Shor’s).  
- Implements the unitary  
  \[
  U_{\text{QFT}} = \frac{1}{\sqrt{2^{n}}}\sum_{x,y=0}^{2^{n}-1} e^{2\pi i xy/2^{n}}|y\rangle\langle x|
  \]  
- Constructed from Hadamard gates + controlled phase rotations.  
- Depth = O(n), gate count = O(n²).  

**Speaker notes**  
Walk through the recursive construction: apply H to the first qubit, then controlled‑Rₖ rotations, and repeat on the remaining qubits. Stress the importance of the final bit‑reversal step.  

**Visual/diagram suggestion**  
Standard QFT circuit for 3 qubits showing H, controlled‑Rₖ gates, and swap network.  

---  

**Slide 7 – Circuit Simplification & Optimization**  
**Title**  
- Goal: reduce gate count & depth → lower error accumulation.  
- **Gate cancellation**: adjacent inverse gates annihilate.  
- **Commutation rules**: move commuting gates to expose cancellations.  
- **Template matching**: replace sub‑circuits with more efficient equivalents.  

**Speaker notes**  
Explain how most SDK transpilers (e.g., Qiskit) implement these passes automatically. Show a short example where two CNOTs on the same pair cancel.  

**Visual/diagram suggestion**  
Before/after circuit panels: “Unoptimized” → “Optimized” with highlighted cancelled gates.  

---  

**Slide 8 – Lab: Qiskit Circuit Compilation**  
**Title**  
- **Transpilation**: map logical gates → hardware‑native basis.  
- **Basis‑gate mapping**: e.g., {U3, CX} → {RZ, SX, CX}.  
- **Depth optimization**: use `optimization_level=3`.  
- Hands‑on: compile a small QFT circuit, examine gate count & depth.  

**Speaker notes**  
Guide students through the Qiskit workflow: `QuantumCircuit → transpile → draw`. Emphasize interpreting the `basis_gates` and `coupling_map` outputs.  

**Visual/diagram suggestion**  
Screenshot of a Qiskit `circuit.draw('mpl')` image for a 3‑qubit QFT before and after transpilation.  

---  

**Slide 9 – Key Equations & Algorithms (Reference Sheet)**  
**Title**  
- **Euler‑Angle Decomposition**: `U = Rz(α) Ry(β) Rz(γ)`.  
- **CNOT Matrix**: `|0⟩⟨0|⊗I + |1⟩⟨1|⊗X`.  
- **QFT Unitary** (re‑state).  

**Speaker notes**  
Provide a compact cheat‑sheet for students to copy into their notes. Mention where each formula appears in later assignments.  

**Visual/diagram suggestion**  
A boxed list of the three equations with symbols highlighted.  

---  

**Slide 10 – References & Further Reading**  
**Title**  
- Deutsch, D. (1989). *Quantum computational networks*. **Proc. R. Soc. A**, 425, 73‑90.  
- Kitaev, A. Y. (1997). *Quantum computations: algorithms and error correction*. **Russian Math. Surveys**, 52, 1191‑1249.  
- Nielsen & Chuang (2010). *Quantum Computation and Quantum Information* (2nd ed.). Cambridge.  
- Additional resources: Qiskit textbook, IBM Quantum documentation.  

**Speaker notes**  
Encourage students to read the original papers for historical insight and the textbook for deeper theoretical grounding. Offer to share a curated bibliography via the course portal.  

**Visual/diagram suggestion**  
A simple bibliography layout with DOI QR codes for each citation.