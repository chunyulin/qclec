**Module 3 – Key Quantum Algorithms**  
*Graduate‑level slide‑by‑slide plan (Markdown)*  

---  

### Slide 1 – Title & Overview  
**Title:** Module 3: Key Quantum Algorithms  

**Bullet content**  
- Quantum algorithms = computational paradigm exploiting superposition & entanglement  
- Focus: Deutsch‑Jozsa, Simon, Grover, Shor  
- How we evaluate them → **query complexity** & **asymptotic speedups**  

**Speaker notes**  
- Emphasize the “paradigm shift” notion – not just faster, but fundamentally different resource model.  
- Mention that we will repeatedly return to the oracle model as a unifying framework.  

**Visual/diagram suggestion**  
- Simple schematic: classical vs. quantum oracle box, with arrows showing “queries” (classical many → quantum single).  

---  

### Slide 2 – Algorithmic Paradigm: Query Complexity  
**Title:** Query‑Complexity Lens  

**Bullet content**  
- Oracle (black‑box) \(f\) supplies answers to queries; cost measured in number of queries.  
- Classical lower bounds vs. quantum upper bounds for the same oracle.  
- Deutsch‑Jozsa & Simon showcase *exponential* query‑complexity advantage.  
- Grover gives a *quadratic* advantage; Shor’s period‑finding gives exponential speed‑up in a different resource model (time).  

**Speaker notes**  
- Define deterministic vs. bounded‑error classical query models briefly.  
- Explain why query complexity isolates the “quantum part” of an algorithm, stripping away implementation details.  

**Visual/diagram suggestion**  
- Table comparing classical vs. quantum query counts for each algorithm (rows = algorithm, columns = queries).  

---  

### Slide 3 – Deutsch‑Jozsa Algorithm  
**Title:** Deutsch‑Jozsa: Constant vs. Balanced  

**Bullet content**  
- **Problem:** Promise that Boolean function \(f:\{0,1\}^n\to\{0,1\}\) is *constant* or *balanced*; decide which.  
- **Classical deterministic:** \(2^{n-1}+1\) queries in worst case.  
- **Quantum:** 1 query to the oracle.  
- **Circuit:**  
  1. Apply \(H^{\otimes n}\) to input register.  
  2. Oracle \(U_f\).  
  3. Apply second \(H^{\otimes n}\).  
  4. Measure all qubits.  
- **Key equation:** \(\displaystyle |\psi_{\text{final}}\rangle = \frac{1}{2^{n}}\sum_{x}(-1)^{f(x)}|x\rangle\).  

**Speaker notes**  
- Walk through the intuition: interference cancels amplitudes for balanced functions, leaving \(|0\rangle^{\otimes n}\) only for constant.  
- Stress that the algorithm is *exact* – no probability of error.  

**Visual/diagram suggestion**  
- Full quantum circuit diagram (input → H → Oracle → H → Measurement) with annotation of the final measurement outcome.  

---  

### Slide 4 – Simon’s Algorithm  
**Title:** Simon’s Algorithm – Hidden‑Mask Problem  

**Bullet content**  
- **Problem:** Find hidden string \(s\) such that \(f(x)=f(y)\) iff \(x\oplus y\in\{0,s\}\).  
- **Classical lower bound:** \(\Omega(2^{n/2})\) queries.  
- **Quantum:** \(O(n)\) oracle queries → exponential speed‑up.  
- **Procedure:**  
  1. Prepare \(\frac{1}{\sqrt{2^{n}}}\sum_x|x\rangle|f(x)\rangle\).  
  2. Measure second register → collapse to superposition \(|x\rangle+|x\oplus s\rangle\).  
  3. Apply \(H^{\otimes n}\) to first register → obtain random \(y\) with \(y\cdot s =0 \ (\text{mod }2)\).  
  4. Collect \(n-1\) independent equations → solve linear system for \(s\).  

**Speaker notes**  
- Highlight the role of *quantum parallelism* (step 1) and *interference* (step 3).  
- Mention that the algorithm is the conceptual predecessor of Shor’s period‑finding.  

**Visual/diagram suggestion**  
- Two‑stage diagram: (a) superposition + oracle, (b) measurement → linear equations visualized as a matrix.  

---  

### Slide 5 – Grover’s Search Algorithm  
**Title:** Grover’s Algorithm – Quadratic Speed‑up  

**Bullet content**  
- **Problem:** Unstructured search in set of size \(N=2^{n}\). Find marked item.  
- **Classical expected queries:** \(\Theta(N)\).  
- **Quantum:** \(\Theta(\sqrt{N})\) oracle calls (optimal).  
- **Core loop (Grover iteration):**  
  1. Oracle \(U_w\): flips phase of marked state \(|w\rangle\).  
  2. Diffusion (inversion about the mean) operator \(D = 2|\!s\!\rangle\langle s\!| - I\).  
- **State after \(k\) iterations:**  
  \[
  |\psi_k\rangle = \cos\!\Big((2k+1)\frac{\theta}{2}\Big)\,|s\rangle + \sin\!\Big((2k+1)\frac{\theta}{2}\Big)\,|w\rangle,
  \]  
  with \(\theta = 2\arcsin(1/\sqrt{N})\).  

**Speaker notes**  
- Derive intuitively: each iteration rotates the state vector toward \(|w\rangle\) by angle \(\theta\).  
- Mention optimal number of iterations ≈ \(\pi/(4\theta)\).  

**Visual/diagram suggestion**  
- Bloch‑sphere style illustration of the rotation of the state vector toward the marked state.  

---  

### Slide 6 – Shor’s Algorithm (Integer Factorization)  
**Title:** Shor’s Algorithm – Period Finding → Factoring  

**Bullet content**  
- **Goal:** Factor composite integer \(N\).  
- **Classical best:** Sub‑exponential (general number field sieve).  
- **Quantum:** Polynomial‑time via period‑finding.  
- **Two phases:**  
  1. **Quantum sub‑routine:** Compute superposition \(\frac{1}{\sqrt{r}}\sum_{j=0}^{r-1}|j\rangle|a^{j}\bmod N\rangle\) and apply QFT to first register → measurement yields \(\tilde{s}=s/r\) (fraction approximating \(s/r\)).  
  2. **Classical post‑processing:** Use continued‑fraction expansion to recover period \(r\); compute \(\gcd(a^{r/2}\pm1,N)\) → non‑trivial factor.  
- **Key QFT equation:**  
  \[
  \text{QFT}_N|x\rangle = \frac{1}{\sqrt N}\sum_{y=0}^{N-1}e^{2\pi i xy/N}|y\rangle.
  \]  

**Speaker notes**  
- Emphasize that QFT is the core quantum advantage; the rest is classical arithmetic.  
- Briefly note success probability considerations (choose random \(a\) coprime to \(N\) → period even, etc.).  

**Visual/diagram suggestion**  
- Circuit block diagram: (a) modular exponentiation oracle, (b) QFT block, (c) measurement → classical continued‑fraction step.  

---  

### Slide 7 – Historical Milestones & References  
**Title:** Timeline & Further Reading  

**Bullet content**  
- 1982 – Feynman proposes quantum simulation.  
- 1985 – Deutsch introduces quantum Turing machine.  
- 1994 – Deutsch‑Jozsa & Shor papers (exponential speed‑ups).  
- 1994 – Simon’s algorithm (first exponential query‑complexity gain).  
- 1996 – Grover’s quadratic search algorithm.  
- Core textbooks & seminal papers (Nielsen & Chuang, Shor 1994, Grover 1996, etc.).  

**Speaker notes**  
- Place each algorithm in its historical context; stress how early results built the foundation for later breakthroughs (e.g., Simon → Shor).  

**Visual/diagram suggestion**  
- Horizontal timeline with icons for each milestone; footnote style list of DOI links.  

---  

### Slide 8 – Conclusions & Outlook  
**Title:** Take‑aways & Future Directions  

**Bullet content**  
- Quantum query‑complexity illustrates *provable* advantages.  
- Deutsch‑Jozsa & Simon are pedagogical “toy” proofs; Grover & Shor are algorithmic workhorses.  
- Open problems: optimal quantum algorithms for NP‑hard search, quantum machine‑learning primitives, fault‑tolerant implementations.  
- Next module: Quantum error correction & fault‑tolerant architectures.  

**Speaker notes**  
- Reinforce that the algorithms studied are not merely curiosities but templates for many modern quantum protocols.  
- Encourage students to dive into the references for rigorous proofs.  

**Visual/diagram suggestion**  
- Flowchart linking today’s algorithms to future topics (error correction → logical qubits → scalable algorithms).  

---  

**Formatting notes for the final deck**  

- Use **MathJax** syntax for all equations (`\( ... \)` for inline, `$$ ... $$` for display).  
- Keep bullet density moderate (3–5 points per slide).  
- Speaker notes can be placed in a separate *Notes* pane in PowerPoint/Keynote or as hidden Markdown blocks (`<!-- Note: ... -->`).  
- Visual suggestions are intended for the slide designer; source diagrams can be generated with Qiskit circuit visualizer or TikZ for equations.