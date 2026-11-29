# Mission 03: Search for New Computational Primitives

**Phase 3: Search for new computational primitives.**

For each candidate: derive it, challenge it, do not assume it is possible.

---

## Primitive 1: Bilateral Communication

### Definition
Atomic two-way update: A and B simultaneously exchange state such that neither can observe an intermediate state where only one has updated.

Formally: A bilateral communication primitive is a function `bilateral(A, B) → (A', B')` such that:
- A' depends on B's state before the communication
- B' depends on A's state before the communication
- The update is atomic (no intermediate observable state)
- Both A' and B' are computed simultaneously

### Derivation
Shannon's channel model (1948) assumes FITO (forward-in-time-only) communication: sender → channel → receiver. This is a design choice, not a physical law. The 2026 FITO critique shows that distributed computing impossibilities (FLP, CAP) depend on this assumption.

If bilateral communication existed, FLP would be dissolved: two processes could atomically swap states, achieving consensus without the bivalence argument.

### Challenge
1. **Physical realizability:** No physical mechanism for atomic two-way update is known. Quantum entanglement provides correlations but not communication (no-signaling theorem).
2. **Relativity:** Atomic two-way update would require simultaneity, which is frame-dependent (special relativity).
3. **Computability:** Bilateral communication is not Turing-computable. It would be a hypercomputation primitive.
4. **Prior art:** No literature on bilateral communication primitives. This is unexplored.

### Verdict
**Novel but unfeasible.** Bilateral communication would be a genuine new primitive, but it appears to violate physical laws (relativity, no-signaling). It is mathematically definable but physically unrealizable.

**Classification:** Novel research hypothesis (feasibility: very low)

---

## Primitive 2: Ignorance as Value Type

### Definition
A type `Ignorance` that represents the state of not knowing, distinct from `Unknown` (which represents a value that exists but is not known).

Formally: `Ignorance` is a type with:
- `I(φ)` : ignorance of proposition φ (content-theoretic ignorance)
- `I(φ) → I(φ ∧ ψ)` if φ and ψ are unrelated (severe ignorance)
- `I(φ)` is not definable as `¬Kφ ∧ ¬K¬φ` (lack of knowledge)

### Derivation
Epistemic logic defines ignorance as lack of knowledge: `Iφ := ¬Kφ ∧ ¬K¬φ`. This cannot express content-theoretic ignorance (ignorance of the meaning of φ). Van der Hoek-Lomuscio (2006) introduced primitive ignorance operator, but it is still defined in terms of knowledge. Severe ignorance was formalized using Bochvar three-valued logic.

No computational model exists where ignorance is a first-class value.

### Challenge
1. **Computability:** If ignorance is a value, can it be computed? What operations are defined on ignorance values?
2. **Semantics:** What does it mean to compute with ignorance? How does ignorance propagate through computation?
3. **Prior art:** Epistemic logic (Kripke, Hintikka), ignorance logic (van der Hoek-Lomuscio), severe ignorance (Bochvar logic). Theory exists, computation does not.
4. **Turing-equivalence:** Any ignorance computation can be simulated by Turing machine with explicit representation of ignorance states. Not a new computability class.

### Verdict
**Novel theory, no computation.** Ignorance as a value type is theoretically interesting but has no computational model. It does not expand computability.

**Classification:** Novel research hypothesis (feasibility: low)

---

## Primitive 3: Paraconsistent Computation

### Definition
Computation in a paraconsistent logic where contradictions do not explode (ex falso quodlibet fails).

Formally: A paraconsistent Turing machine is a Turing machine where the transition function is defined in a paraconsistent logic (e.g., LFI1*). Contradictory states do not lead to triviality.

### Derivation
Classical logic explodes on contradiction: from φ ∧ ¬φ, anything follows. Paraconsistent logic rejects explosion. Paraconsistent Turing machines can simulate quantum algorithms (Deutsch, Deutsch-Jozsa) and, with entanglement connective, achieve exponential speedup for NP-complete problems.

### Challenge
1. **Turing-equivalence:** Paraconsistent Turing machines are Turing-equivalent. They do not expand computability.
2. **Prior art:** Paraconsistent logic (da Costa 1974), paraconsistent Turing machines (Agudelo et al.). Established field.
3. **Practicality:** No implementation exists. Research stage only.
4. **Quantum simulation:** Simulating quantum algorithms classically is not a speedup — it is a simulation.

### Verdict
**Existing technology.** Paraconsistent computation is a known research area. It does not expand computability.

**Classification:** Existing technology

---

## Primitive 4: Topological Computation

### Definition
Classical computation using topological invariants (knot polynomials, braid invariants) as primitives, with fault tolerance from topology.

Formally: A topological computer is a system where:
- Information is encoded in topological structures (knots, braids, links)
- Operations are topological deformations (braiding, twisting)
- Errors are local deformations that do not change topological invariants
- Readout is via topological invariants (Jones polynomial, Alexander polynomial)

### Derivation
Topological quantum computation uses anyon braiding for fault-tolerant quantum gates. No classical analogue exists. Topological invariants are computable (Jones polynomial is BQP-complete). Knots and braids are robust against local perturbations.

### Challenge
1. **Physical realizability:** Classical topological computation would require physical knots/braids that can be manipulated. DNA origami? Molecular knots? Not practical.
2. **Computability:** Topological invariants are Turing-computable. No new computability class.
3. **Prior art:** Topological quantum computation (Kitaev 1997). Classical topological computation is unexplored.
4. **Practicality:** No implementation exists. Theoretical only.

### Verdict
**Novel but unfeasible.** Classical topological computation would be a new paradigm, but physical realization is impractical. It does not expand computability.

**Classification:** Novel research hypothesis (feasibility: very low)

---

## Primitive 5: Dynamical Computation

### Definition
Computation using the dynamics of physical systems (chaos, attractors, bifurcations) as the computational substrate.

Formally: A dynamical computer is a system where:
- Input is injected into a dynamical system (e.g., chaotic oscillator)
- The system's evolution computes (e.g., reservoir computing)
- Output is read from the system's state

### Derivation
Reservoir computing (Jaeger 2001) uses random recurrent networks for temporal tasks. Physical reservoir computing uses memristors, spin waves, active matter. Edge-of-chaos regime maximizes computational capacity.

### Challenge
1. **Turing-equivalence:** Dynamical systems are Turing-equivalent (they simulate Turing machines). No new computability.
2. **Prior art:** Reservoir computing (Jaeger, Maass), physical reservoir computing (Tanaka et al.), edge-of-chaos (Langton). Established field.
3. **Practicality:** Physical reservoirs exist (memristive oscillators, spin-wave devices). Software simulation is common.
4. **Advantage:** Energy efficiency, not new computability.

### Verdict
**Existing technology.** Dynamical computation is reservoir computing. It does not expand computability.

**Classification:** Existing technology

---

## Primitive 6: Counterfactual Computation

### Definition
Computation that evaluates what would have happened under alternative conditions, without executing the alternatives.

Formally: A counterfactual computer is a system where:
- Programs are executed with hypothetical inputs
- Counterfactual branches are evaluated without side effects
- Results are compared to actual execution

### Derivation
Counterfactual reasoning is fundamental to science (what if we had done X?). Current computers execute one path. Counterfactual computation would execute all paths hypothetically.

### Challenge
1. **Turing-equivalence:** Counterfactual computation can be simulated by executing all branches (exponential cost). No new computability.
2. **Prior art:** Counterfactual simulation (niche), possible-worlds semantics (Kripke), counterfactual logic (Lewis). Established concepts.
3. **Practicality:** No general counterfactual computer exists. Domain-specific simulators exist.
4. **Cost:** Exponential in number of branches.

### Verdict
**Existing technology.** Counterfactual computation is simulation. It does not expand computability.

**Classification:** Existing technology

---

## Primitive 7: Game-Theoretic Computation

### Definition
Computation where the primitive operation is solving a game (finding Nash equilibrium, minimax, etc.).

Formally: A game-theoretic computer is a system where:
- Programs are games (players, strategies, payoffs)
- Execution is equilibrium computation
- Output is equilibrium strategy

### Derivation
Game theory is fundamental to economics, biology, and AI. Nash equilibrium is PSPACE-complete to compute. No computer uses equilibrium computation as a primitive.

### Challenge
1. **Turing-equivalence:** Game solving is Turing-computable (PSPACE). No new computability.
2. **Prior art:** Game theory (von Neumann, Nash), algorithmic game theory (Nisan et al.). Established field.
3. **Practicality:** Equilibrium computation is hard (PPAD-complete). Not practical as primitive.
4. **Novelty:** Using games as computational primitive is unusual but not unprecedented (e.g., in economics).

### Verdict
**New combination.** Game-theoretic computation combines game theory with computation, but does not expand computability.

**Classification:** New combination

---

## Primitive 8: Information-Theoretic Verification

### Definition
Verification using Kolmogorov complexity as the measure of correctness.

Formally: A program P is verified if K(P) ≤ K(specification) + O(1), where K is Kolmogorov complexity.

### Derivation
Kolmogorov complexity measures intrinsic complexity. A verified program should be no more complex than its specification. This would be a universal verification criterion.

### Challenge
1. **Uncomputability:** K(x) is uncomputable. Verification is impossible.
2. **Approximation:** Upper bounds on K(x) exist but are not exact. Cannot verify.
3. **Prior art:** Algorithmic information theory (Chaitin, Solomonoff). Established theory.
4. **Practicality:** Impossible (uncomputable).

### Verdict
**Uncomputable.** Information-theoretic verification is mathematically impossible.

**Classification:** Uncomputable

---

## Primitive 9: Temporal Logic Computation

### Definition
Computation where time is a primitive, not just a parameter.

Formally: A temporal computer is a system where:
- Programs are temporal logic formulas
- Execution is model checking
- Output is temporal property satisfaction

### Derivation
Temporal logic (LTL, CTL) is used for verification. No computer uses temporal logic as its native language.

### Challenge
1. **Turing-equivalence:** Temporal logic model checking is Turing-computable (PSPACE). No new computability.
2. **Prior art:** Temporal logic (Pnueli 1977), model checking (Clarke, Emerson). Established field.
3. **Practicality:** Model checking is used in hardware verification. Not a general computer.
4. **Novelty:** Using temporal logic as computational primitive is unusual.

### Verdict
**Existing technology.** Temporal logic computation is model checking. It does not expand computability.

**Classification:** Existing technology

---

## Primitive 10: Probabilistic Computation with Guarantees

### Definition
Computation that produces probabilistic outputs with formal guarantees (e.g., PAC learning, differential privacy).

Formally: A probabilistic computer is a system where:
- Programs are probabilistic (randomized algorithms)
- Execution produces distribution over outputs
- Guarantees are formal (PAC, DP)

### Derivation
Randomized algorithms (Miller-Rabin, quicksort) are standard. Probabilistic programming (Church, Anglican) is established. PAC learning (Valiant) provides guarantees.

### Challenge
1. **Turing-equivalence:** Probabilistic Turing machines are Turing-equivalent (BPP ⊆ PSPACE). No new computability.
2. **Prior art:** Randomized algorithms (Motwani-Raghavan), probabilistic programming (Goodman), PAC learning (Valiant). Established field.
3. **Practicality:** Probabilistic programming exists (PyMC, Stan). Guarantees are theoretical.
4. **Novelty:** None. This is standard.

### Verdict
**Existing technology.** Probabilistic computation is standard. It does not expand computability.

**Classification:** Existing technology

---

## Summary

| Primitive | Classification | Survivor? |
|---|---|---|
| Bilateral communication | Novel hypothesis | No (unfeasible) |
| Ignorance as value type | Novel hypothesis | No (no computation) |
| Paraconsistent computation | Existing | No |
| Topological computation | Novel hypothesis | No (unfeasible) |
| Dynamical computation | Existing | No |
| Counterfactual computation | Existing | No |
| Game-theoretic computation | New combination | No |
| Information-theoretic verification | Uncomputable | No |
| Temporal logic computation | Existing | No |
| Probabilistic computation | Existing | No |

**Survivors: 0 of 10.**

**Key insight:** Every proposed primitive is either (1) existing, (2) uncomputable, or (3) physically unrealizable. No primitive expands computability beyond Turing.

**The Church-Turing thesis holds.** New computational primitives must work within Turing computability, not transcend it. Within Turing computability, all primitives are equivalent (they simulate each other). The only differences are efficiency, not capability.
