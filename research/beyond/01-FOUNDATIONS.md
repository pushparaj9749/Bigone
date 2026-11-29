# Mission 03: Foundations of Computation

**Phase 1: Investigate the foundations of computation**

For each foundation: what it allows, what it prevents, assumptions, mathematical vs engineering limits, alternatives.

---

## 1. Turing Computability (Church-Turing Thesis)

### What it allows
- Universal computation: any algorithm can be simulated by a Turing machine
- Lambda calculus, cellular automata, register machines, and all other reasonable models compute the same class of functions (partial recursive functions)
- Quantum computers (BQP) compute a subset of Turing-computable functions — they do not expand computability, only efficiency for specific problems

### What it prevents
- Solving the halting problem (undecidable)
- Deciding first-order logic (undecidable)
- Computing Kolmogorov complexity K(x) exactly (uncomputable)
- Any function that is not partial recursive

### Assumptions
- **Finiteness:** Computation uses finite resources (finite tape, finite time, finite states)
- **Effectiveness:** Each step is mechanically executable
- **Determinism:** The machine's behavior is determined by its state and input

### Mathematical vs Engineering limits
- **Mathematical:** The halting problem is *provably* undecidable. This is not an engineering limitation — it is a theorem.
- **Engineering:** Physical implementations are slower, noisier, and more energy-hungry than the abstract model, but these are quantitative, not qualitative.

### Alternatives
- **Hypercomputation:** Models that transcend Turing computability (oracle machines, infinite-time TMs, accelerating TMs, analog computation). All require unphysical resources (infinite precision, infinite time, oracles). No physical implementation exists. The Church-Turing thesis remains unchallenged.
- **Physical Church-Turing thesis:** States that every physically realizable computing device can be simulated by a Turing machine. Supported by 90 years of evidence.

### Verdict
The Church-Turing thesis is the most well-supported hypothesis in computer science. Every reasonable model of computation converges to the same class of computable functions. No counterexample exists.

---

## 2. Lambda Calculus

### What it allows
- Turing-complete computation (untyped lambda calculus)
- Functional programming (Haskell, OCaml, Lisp)
- Curry-Howard correspondence: proofs as programs, propositions as types

### What it prevents
- Typed lambda calculus (simply typed) is *not* Turing-complete — it cannot express all computable functions
- Dependent type theory (Martin-Löf, CIC) is Turing-complete but total (no non-termination)

### Assumptions
- **Pure functions:** No side effects, no mutable state
- **Referential transparency:** Same input always produces same output

### Mathematical vs Engineering limits
- **Mathematical:** Untyped lambda calculus ≡ Turing machines (proven). Simply typed lambda calculus is strictly weaker.
- **Engineering:** Lambda calculus is inefficient for imperative computation (requires CPS transformation or similar).

### Alternatives
- **Combinatory logic:** Equivalent to lambda calculus (Turing-complete)
- **Category theory:** Provides a semantic foundation for lambda calculus (Cartesian closed categories)

### Verdict
Lambda calculus confirms Turing computability from a different angle. It does not expand the boundary of what is computable.

---

## 3. Complexity Theory (P vs NP)

### What it allows
- Classification of problems by resource requirements
- Polynomial-time algorithms for tractable problems
- Approximation algorithms for intractable problems

### What it prevents
- Efficient solution of NP-complete problems (conjectured, not proven)
- Proving P ≠ NP (three barriers: relativization, natural proofs, algebrization)

### Assumptions
- **Polynomial time = tractable:** A pragmatic assumption, not a theorem
- **Deterministic computation:** P is defined for deterministic TMs

### Mathematical vs Engineering limits
- **Mathematical:** P vs NP is *open*. The consensus is P ≠ NP, but no proof exists. The three barriers suggest that new proof techniques are needed.
- **Engineering:** Even if P = NP, the polynomial might have enormous constants, making it impractical.

### Alternatives
- **Quantum complexity (BQP):** BQP ⊆ PP ⊆ PSPACE. Quantum computers can solve some problems faster (factoring, search) but are not believed to solve NP-complete problems efficiently.
- **Approximation:** For many NP-complete problems, good approximations exist (PTAS, APX).

### Verdict
P vs NP is the most important open problem in computer science. It is a *conjecture*, not a proven impossibility. The barriers to proof are themselves informative — they show that standard techniques cannot resolve it.

---

## 4. Information Theory (Shannon)

### What it allows
- Quantification of information (entropy)
- Channel capacity theorems
- Source coding theorems
- Error-correcting codes

### What it prevents
- Transmitting more information than channel capacity
- Compressing below entropy bound
- Perfect communication over noisy channels (without redundancy)

### Assumptions
- **FITO (Forward-In-Time-Only):** Communication is one-way, from sender to receiver, forward in time. This is a *design choice* from Shannon's 1948 model, not a law of nature.
- **Discrete symbols:** Information is encoded in discrete symbols
- **Memoryless channels:** Channel behavior is independent of past

### Mathematical vs Engineering limits
- **Mathematical:** Shannon's theorems are *proven* within the FITO model. The capacity of a channel is a mathematical property.
- **Engineering:** Real channels have noise, interference, and fading. Shannon's theorems give upper bounds, not achievable rates (except asymptotically).

### Alternatives
- **Bilateral communication:** Two-way atomic updates that violate FITO. Not part of Shannon's model. Would require a different information theory.
- **Quantum information:** Entanglement enables correlations that violate classical information bounds (Bell inequalities).

### Verdict
Shannon's information theory is correct *within its model*. The FITO assumption is the key limitation — it is not a physical law. The 2026 FITO critique shows that distributed computing impossibilities (FLP, CAP) depend on this assumption.

---

## 5. Algorithmic Information Theory (Kolmogorov Complexity)

### What it allows
- Measure of the intrinsic complexity of a string
- Incompressibility arguments in complexity theory
- Minimum description length (MDL) principle

### What it prevents
- Computing K(x) exactly (uncomputable)
- Deciding if a string is random (undecidable)
- Optimal compression (requires K(x))

### Assumptions
- **Universal Turing machine:** K(x) is defined relative to a universal TM
- **Prefix-free codes:** K(x) uses prefix-free programs

### Mathematical vs Engineering limits
- **Mathematical:** K(x) is *provably* uncomputable (reduction from halting problem). This is a theorem, not an engineering limitation.
- **Engineering:** Approximations (Lempel-Ziv, context-tree weighting) give upper bounds, not exact values.

### Alternatives
- **Resource-bounded complexity:** Time-bounded K(x) is computable (but expensive)
- **Logical depth:** Measures the computational work to generate a string (Bennett)

### Verdict
Kolmogorov complexity is a powerful theoretical tool but cannot be computed. This is a fundamental limitation, not an engineering problem.

---

## 6. Formal Logic (Gödel Incompleteness)

### What it allows
- Formal proof systems (Peano arithmetic, ZFC)
- Automated theorem proving (resolution, superposition)
- Model checking (finite-state verification)

### What it prevents
- Proving consistency of arithmetic within arithmetic (Gödel's second theorem)
- Deciding all true statements in arithmetic (Gödel's first theorem)
- Complete verification of arbitrary programs (Rice's theorem)

### Assumptions
- **Consistency:** The system does not prove both φ and ¬φ
- **Sufficient strength:** The system can express basic arithmetic

### Mathematical vs Engineering limits
- **Mathematical:** Gödel's theorems are *proven*. No consistent, sufficiently strong formal system can prove its own consistency or decide all truths.
- **Engineering:** Practical verification (model checking, type checking) works for restricted domains (finite-state systems, typed programs).

### Alternatives
- **Paraconsistent logic:** Tolerates contradictions without explosion. Allows inconsistent but non-trivial theories.
- **Intuitionistic logic:** Rejects excluded middle. Constructive mathematics.
- **Three-valued logic:** True, false, unknown. Kleene logic, Bochvar logic.

### Verdict
Gödel's theorems place absolute limits on formal verification. No system can verify itself completely. This is a theorem, not a limitation of current tools.

---

## 7. Type Theory (Dependent Types)

### What it allows
- Propositions as types (Curry-Howard)
- Proofs as programs
- Formal verification (Coq, Lean, Agda)
- Program extraction from proofs

### What it prevents
- Non-terminating programs (totality required)
- Classical logic (intuitionistic by default)
- Impredicative definitions (predicative by default)

### Assumptions
- **Constructivity:** Existence requires construction
- **Totality:** All programs terminate

### Mathematical vs Engineering limits
- **Mathematical:** Dependent type theory is consistent (relative to set theory). It cannot prove classical logic principles without axioms.
- **Engineering:** Proof assistants are slow, verbose, and require expertise. Automation is limited.

### Alternatives
- **Classical type theory:** Add axioms (choice, excluded middle) to recover classical logic
- **Homotopy type theory:** Univalence axiom, higher inductive types. New foundations for mathematics.

### Verdict
Type theory provides the strongest foundation for verified computation. It does not expand computability — it restricts it to total functions. This is a feature, not a bug.

---

## 8. Category Theory (Toposes)

### What it allows
- Unified treatment of mathematical structures
- Internal logic of toposes (intuitionistic)
- Functorial semantics for programming languages

### What it prevents
- Classical logic (topos logic is intuitionistic)
- Set-theoretic paradoxes (no universal set)

### Assumptions
- **Structuralism:** Mathematics is about structures and morphisms, not elements
- **Internal language:** Each topos has its own logic

### Mathematical vs Engineering limits
- **Mathematical:** Category theory is a *language*, not a computational model. It does not define what is computable.
- **Engineering:** Category theory is abstract. Practical applications (functional programming) use only fragments (functors, monads).

### Alternatives
- **Set theory (ZFC):** Traditional foundation. Has paradoxes (Russell's paradox) resolved by axiomatic restrictions.
- **Type theory:** Alternative foundation. Avoids set-theoretic paradoxes.

### Verdict
Category theory is a powerful organizing framework but does not define a new model of computation. It provides semantics, not algorithms.

---

## 9. Quantum Computation (BQP)

### What it allows
- Exponential speedup for factoring (Shor's algorithm)
- Quadratic speedup for search (Grover's algorithm)
- Simulation of quantum systems

### What it prevents
- Solving NP-complete problems efficiently (not believed possible)
- Expanding computability (BQP ⊆ Turing-computable functions)

### Assumptions
- **Unitary evolution:** Quantum computation is reversible
- **Measurement:** Observing a quantum system collapses its state
- **Decoherence:** Quantum systems interact with environment

### Mathematical vs Engineering limits
- **Mathematical:** BQP ⊆ PP ⊆ PSPACE (proven). Quantum computers do not expand the class of computable functions.
- **Engineering:** Quantum error correction is extremely difficult. Current quantum computers have ~1000 qubits with high error rates.

### Alternatives
- **Topological quantum computation:** Anyons, braiding. Fault-tolerant by design. Not yet realized.
- **Adiabatic quantum computation:** Quantum annealing. Limited speedup.

### Verdict
Quantum computation is a *complexity* advance, not a *computability* advance. It does not break the Church-Turing thesis.

---

## 10. Distributed Computation (FLP, CAP)

### What it allows
- Consensus in synchronous systems (Paxos, Raft)
- Eventual consistency (CAP theorem)
- Byzantine fault tolerance (PBFT)

### What it prevents
- Deterministic consensus in asynchronous systems with 1 fault (FLP impossibility)
- Strong consistency + availability + partition tolerance (CAP theorem)
- Perfect agreement in the presence of arbitrary failures (Two Generals)

### Assumptions
- **FITO:** Messages travel forward in time, one-way
- **Asynchrony:** No bounds on message delay (FLP)
- **Crash failures:** Processes can fail silently (FLP)

### Mathematical vs Engineering limits
- **Mathematical:** FLP is *proven* within the FITO model. CAP is *proven* within the FITO model.
- **Engineering:** Real systems use partial synchrony, randomization, or failure detectors to circumvent these impossibilities.

### Alternatives
- **Randomized consensus:** Ben-Or (1983). Terminates with probability 1.
- **Partial synchrony:** Dwork-Lynch-Stockmeyer (1988). Assumes eventual synchrony.
- **Failure detectors:** Chandra-Toueg (1996). Oracle for failure detection.
- **Bilateral communication:** Violates FITO. Would dissolve FLP/CAP.

### Verdict
FLP and CAP are *model-dependent* impossibilities, not physical laws. They assume FITO communication. The 2026 FITO critique shows that these impossibilities are artifacts of the model, not fundamental limits.

---

## 11. Non-Classical Logic (Paraconsistent, Intuitionistic, Quantum)

### What it allows
- **Paraconsistent:** Inconsistent but non-trivial theories. Tolerates contradictions.
- **Intuitionistic:** Constructive proofs. Rejects excluded middle.
- **Quantum logic:** Birkhoff-von Neumann. Non-distributive lattice.

### What it prevents
- **Paraconsistent:** Explosion principle (ex falso quodlibet) fails. Cannot derive anything from contradiction.
- **Intuitionistic:** Classical logic theorems (excluded middle, double negation) not provable.
- **Quantum logic:** Distributive law fails. Cannot reason classically about quantum systems.

### Assumptions
- **Paraconsistent:** Some contradictions are true (dialetheism) or at least tolerable
- **Intuitionistic:** Truth requires construction (Brouwer)
- **Quantum logic:** Propositions correspond to subspaces of Hilbert space

### Mathematical vs Engineering limits
- **Mathematical:** All three logics are consistent and well-studied. Paraconsistent Turing machines can simulate quantum algorithms (Deutsch, Deutsch-Jozsa).
- **Engineering:** Paraconsistent computation is a research topic, not a practical technology. Intuitionistic logic is used in proof assistants. Quantum logic is theoretical.

### Alternatives
- **Classical logic:** Standard. Explodes on contradiction. Complete for first-order logic.
- **Three-valued logic:** True, false, unknown. Kleene, Bochvar, Łukasiewicz.

### Verdict
Non-classical logics expand the *expressive power* of logic but do not expand *computability*. Paraconsistent Turing machines are Turing-equivalent. They simulate quantum algorithms but do not exceed Turing computability.

---

## 12. Physical Limits (Landauer, Bekenstein, Margolus-Levitin)

### What they allow
- **Landauer limit:** kT ln2 ≈ 2.75×10⁻²³ J per bit erased (at 300K). Reversible computation can avoid this.
- **Bekenstein bound:** Maximum information in a region of space: S ≤ 2πkR E / (ħc ln2). Limits information density.
- **Margolus-Levitin theorem:** Maximum rate of quantum state transitions: ν ≤ 2E/πħ. Limits computation speed.

### What they prevent
- **Landauer:** Irreversible computation below kT ln2 per bit erased (thermodynamically impossible)
- **Bekenstein:** Infinite information in finite space (violates holographic principle)
- **Margolus-Levitin:** Infinite computation speed (violates quantum mechanics)

### Assumptions
- **Thermodynamics:** Second law holds
- **Quantum mechanics:** Uncertainty principle holds
- **General relativity:** Speed of light is finite

### Mathematical vs Engineering limits
- **Mathematical:** These are *physical laws*, not mathematical theorems. They are experimentally verified (Landauer limit measured by Bérut et al. 2012).
- **Engineering:** Current computers operate ~10⁶ times above Landauer limit. Reversible computing could approach it but is not practical.

### Alternatives
- **Reversible computation:** Avoids Landauer limit by not erasing information. Bennett (1973).
- **Quantum computation:** Reversible by nature (unitary evolution). Does not violate Landauer.

### Verdict
Physical limits are *real* and *experimentally verified*. They constrain computation but do not prevent Turing computation. They prevent *hypercomputation* (infinite precision, infinite speed).

---

## Summary Table

| Foundation | What it allows | What it prevents | Limit type |
|---|---|---|---|
| Turing computability | Universal computation | Halting problem, K(x) | Mathematical (proven) |
| Lambda calculus | Functional programming | Non-total functions | Mathematical (proven) |
| Complexity theory | Problem classification | P vs NP (conjectured) | Open problem |
| Information theory | Channel capacity | Exceeding capacity | Mathematical (proven, FITO) |
| Kolmogorov complexity | Incompressibility | Computing K(x) | Mathematical (proven) |
| Gödel incompleteness | Formal proof | Self-verification | Mathematical (proven) |
| Type theory | Verified computation | Non-termination | Mathematical (by design) |
| Category theory | Semantic framework | Classical logic | Mathematical (by design) |
| Quantum computation | Speedup for specific problems | NP-complete (conjectured) | Mathematical (proven) |
| Distributed computation | Consensus (sync) | Async consensus (FLP) | Mathematical (proven, FITO) |
| Non-classical logic | Inconsistent theories | Explosion | Mathematical (by design) |
| Physical limits | Energy/speed bounds | Infinite precision/speed | Physical (verified) |

**Key insight:** All "impossibilities" are either (1) proven theorems within a model, or (2) physical laws. None are absolute — they depend on assumptions (FITO, finiteness, effectiveness). The FITO critique shows that distributed computing impossibilities are model-dependent.

**No foundation has been broken.** The Church-Turing thesis holds. Hypercomputation is unphysical. New computational primitives must work *within* these foundations, not transcend them.
