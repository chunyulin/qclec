# Module 1 – Foundations of Computation

## 🔬 Foundations of Computation
### *After Feynman Lectures on Computation (1985–1986)*

---

### 1.1 What Is Computation?

> *"What kind of computer are we going to use to simulate physics?"*
> — Richard P. Feynman, 1981

- **Computation** = physical process: information must be encoded in physical states
- Any physical system that can store, manipulate, and read out information can compute
- Classical computing is based on **bits**: deterministic 0 or 1
- The laws of physics ultimately determine the limits of what can be computed

---

### 1.2 Reversibility & Thermodynamics

**Landauer's Principle** (1961)
- Erasing 1 bit of information dissipates at least \(k_B T \ln 2\) of energy
- Irreversible computation → mandatory heat generation

**Bennett's Reversible Computing** (1973)
- Any computation can be made thermodynamically reversible
- No energy cost for reversible logical operations

**Key insight:** Quantum mechanics is inherently reversible (unitarity) → opens path to energy‑efficient computation

---

### 1.3 Limits of Classical Computation

| Concept | Classical | Implication |
|---------|-----------|-------------|
| **Church–Turing Thesis** | Any computable function can be computed by a Turing machine | Defines what is computable |
| **Complexity classes** | P, NP, NP‑hard | Some problems are intractably hard |
| **Simulating physics** | Exponential cost for quantum systems | Classical computers hit a wall |

**Feynman's provocation (1982):** A classical computer simulating \(n\) quantum particles needs \(2^n\) states. *Nature computes quantum‑mechanically — so why not us?*

---

### 1.4 Information Is Physical

```
Classical bit: |0⟩ or |1⟩ — a light switch
Classical register: n bits → 2ⁿ possible states (one at a time)
Quantum register: n qubits → superposition of all 2ⁿ states simultaneously
```

> *"Information is not a disembodied abstract entity; it is always tied to a physical representation."*
> — Rolf Landauer

---