# Mission 03: Hypotheses

**Phase 5: Develop at most 10 hypotheses.**

Each hypothesis must have 12 required elements:
1. Capability
2. Precise definition
3. Foundation
4. What existing systems cannot do
5. Why existing primitives cannot reproduce it
6. Prior art
7. Consistency
8. Complexity
9. Obstacles
10. Software-only PoC
11. Falsification experiment
12. Impact

Label speculative if not formalizable.

---

## H1: Bilateral Communication Primitive

### 1. Capability
Atomic two-way state update between two processes, dissolving distributed computing impossibilities (FLP, CAP).

### 2. Precise definition
A bilateral communication primitive is a function:
```
bilateral(A, B) → (A', B')
```
where:
- A' = f_A(A, B) (A's new state depends on B's old state)
- B' = f_B(A, B) (B's new state depends on A's old state)
- The update is atomic: no observer can see (A', B) or (A, B')
- Both updates happen simultaneously

### 3. Foundation
Shannon's channel model (1948) assumes FITO (forward-in-time-only) communication. This is a design choice, not a physical law. The 2026 FITO critique shows that FLP and CAP depend on this assumption.

### 4. What existing systems cannot do
Existing systems cannot achieve deterministic consensus in asynchronous systems with failures (FLP). They cannot achieve strong consistency + availability + partition tolerance (CAP). Bilateral communication would dissolve these impossibilities.

### 5. Why existing primitives cannot reproduce it
All existing communication primitives (message passing, shared memory, RPC) are FITO. They cannot provide atomic two-way updates. Simulating bilateral communication with FITO primitives requires consensus, which is impossible (FLP).

### 6. Prior art
None. Bilateral communication is unexplored. The FITO critique (2026) identifies the assumption but does not propose a primitive.

### 7. Consistency
Mathematically consistent (definable). Physically inconsistent (violates relativity, no-signaling).

### 8. Complexity
If bilateral communication existed, consensus would be O(1). FLP would be dissolved. CAP would be dissolved.

### 9. Obstacles
- **Physical realizability:** No mechanism for atomic two-way update
- **Relativity:** Simultaneity is frame-dependent
- **No-signaling:** Quantum entanglement does not allow communication
- **Computability:** Bilateral communication is not Turing-computable (hypercomputation)

### 10. Software-only PoC
Impossible. Bilateral communication requires physical mechanism, not software.

### 11. Falsification experiment
Prove that bilateral communication violates physical laws (relativity, thermodynamics, quantum mechanics). Or demonstrate a physical mechanism for atomic two-way update.

### 12. Impact
If realizable: revolutionary. Distributed computing impossibilities dissolved. Consensus trivial. CAP dissolved.

### Label
**Speculative.** Not formalizable as a physical system. Mathematically definable but physically unrealizable.

---

## H2: Ignorance as Value Type

### 1. Capability
Represent ignorance as a first-class computational value, distinct from unknown values.

### 2. Precise definition
A type `Ignorance` with:
- `I(φ)` : ignorance of proposition φ
- `I(φ) → I(φ ∧ ψ)` if φ and ψ are unrelated (severe ignorance)
- `I(φ)` is not definable as `¬Kφ ∧ ¬K¬φ`

Operations:
- `propagate(I(φ), f) → I(f(φ))` (ignorance propagates through functions)
- `combine(I(φ), I(ψ)) → I(φ ∧ ψ)` (ignorance combines)
- `resolve(I(φ), evidence) → φ ∨ ¬φ` (ignorance resolves with evidence)

### 3. Foundation
Epistemic logic defines ignorance as lack of knowledge. Van der Hoek-Lomuscio (2006) introduced primitive ignorance. Severe ignorance formalized with Bochvar logic. No computational model exists.

### 4. What existing systems cannot do
Existing systems cannot represent "I don't know what I don't know." They can only represent "I don't know X" (where X is known to be unknown). They cannot represent content-theoretic ignorance (ignorance of meaning).

### 5. Why existing primitives cannot reproduce it
Existing type systems have `Unknown` (value exists but unknown) but not `Ignorance` (no value, no meaning). Simulating ignorance with unknown requires enumerating all possibilities, which is impossible for content-theoretic ignorance.

### 6. Prior art
Epistemic logic (Kripke, Hintikka), ignorance logic (van der Hoek-Lomuscio), severe ignorance (Bochvar logic). Theory exists, computation does not.

### 7. Consistency
Mathematically consistent (three-valued logic). Computationally unclear (what operations?).

### 8. Complexity
Unknown. No computational model exists to analyze complexity.

### 9. Obstacles
- **Computability:** What does it mean to compute with ignorance?
- **Semantics:** How does ignorance propagate?
- **Turing-equivalence:** Ignorance computation can be simulated by Turing machine with explicit states.

### 10. Software-only PoC
Possible in principle: implement ignorance type with propagation rules. But semantics unclear.

### 11. Falsification experiment
Prove that ignorance computation is Turing-equivalent (simulable). Or demonstrate a computational task that requires ignorance values and cannot be done with unknown values.

### 12. Impact
If realizable: AI systems could represent their own limitations. Scientific reasoning could model unknown unknowns.

### Label
**Speculative.** Theory exists but no computational model. Not formalizable as a computational primitive.

---

## H3: Paraconsistent Computation

### 1. Capability
Computation in inconsistent but non-trivial theories. Contradictions do not explode.

### 2. Precise definition
A paraconsistent Turing machine is a Turing machine where:
- Transition function is defined in paraconsistent logic (e.g., LFI1*)
- Contradictory states (φ ∧ ¬φ) do not lead to triviality
- Explosion principle (ex falso quodlibet) fails

### 3. Foundation
Paraconsistent logic (da Costa 1974) rejects explosion. Paraconsistent Turing machines can simulate quantum algorithms (Deutsch, Deutsch-Jozsa).

### 4. What existing systems cannot do
Classical systems explode on contradiction. They cannot reason with inconsistent information. Paraconsistent systems can.

### 5. Why existing primitives cannot reproduce it
Classical logic cannot tolerate contradictions. Simulating paraconsistent logic with classical logic requires explosion, which is trivial.

### 6. Prior art
Paraconsistent logic (da Costa), paraconsistent Turing machines (Agudelo et al.). Established field.

### 7. Consistency
Mathematically consistent. Turing-equivalent.

### 8. Complexity
Turing-equivalent. Simulating quantum algorithms is exponential (not speedup).

### 9. Obstacles
- **Turing-equivalence:** No new computability
- **Practicality:** No implementation
- **Quantum simulation:** Simulating quantum algorithms classically is not efficient

### 10. Software-only PoC
Possible: implement paraconsistent Turing machine. But it would be Turing-equivalent.

### 11. Falsification experiment
Prove Turing-equivalence (already known). Demonstrate practical advantage (none known).

### 12. Impact
Low. Paraconsistent computation is a research topic, not a practical technology.

### Label
**Not speculative.** Formalizable and Turing-equivalent. But existing technology.

---

## H4: Topological Computation

### 1. Capability
Classical computation using topological invariants, with fault tolerance from topology.

### 2. Precise definition
A topological computer:
- Encodes information in knots/braids
- Performs operations via braiding/twisting
- Errors are local deformations (do not change invariants)
- Reads out via invariants (Jones polynomial, Alexander polynomial)

### 3. Foundation
Topological quantum computation uses anyon braiding. No classical analogue exists. Topological invariants are computable (Jones polynomial is BQP-complete).

### 4. What existing systems cannot do
Existing systems are not topologically protected. Local errors corrupt computation. Topological computation would be inherently fault-tolerant.

### 5. Why existing primitives cannot reproduce it
Classical primitives (bits, gates) are not topologically protected. Simulating topological protection requires error correction, which is not inherent.

### 6. Prior art
Topological quantum computation (Kitaev 1997). Classical topological computation is unexplored.

### 7. Consistency
Mathematically consistent. Physically impractical (requires manipulable knots).

### 8. Complexity
Jones polynomial computation is BQP-complete. Classical computation is exponential (conjectured).

### 9. Obstacles
- **Physical realizability:** Manipulable knots (DNA origami? molecular knots?)
- **Computability:** Topological invariants are Turing-computable
- **Practicality:** No implementation

### 10. Software-only PoC
Possible: simulate knots/braids in software. But no physical advantage.

### 11. Falsification experiment
Prove that topological computation is Turing-equivalent (it is). Demonstrate physical realization (none exists).

### 12. Impact
If realizable: fault-tolerant classical computation. But physical realization is impractical.

### Label
**Speculative.** Not formalizable as a practical system. Mathematically definable but physically unrealizable.

---

## H5: Dynamical Computation

### 1. Capability
Computation using physical dynamics (chaos, attractors) as substrate.

### 2. Precise definition
A dynamical computer:
- Injects input into dynamical system
- System evolution computes
- Reads output from system state

### 3. Foundation
Reservoir computing (Jaeger 2001). Physical reservoirs (memristors, spin waves). Edge-of-chaos maximizes capacity.

### 4. What existing systems cannot do
Digital systems are energy-inefficient. Dynamical systems can be more efficient for specific tasks (temporal processing).

### 5. Why existing primitives cannot reproduce it
Digital primitives simulate dynamics with high energy cost. Physical dynamics are more efficient.

### 6. Prior art
Reservoir computing, physical reservoir computing, edge-of-chaos. Established field.

### 7. Consistency
Mathematically consistent. Turing-equivalent.

### 8. Complexity
Turing-equivalent. Energy efficiency advantage, not computational advantage.

### 9. Obstacles
- **Turing-equivalence:** No new computability
- **Practicality:** Physical reservoirs are specialized, not general-purpose

### 10. Software-only PoC
Possible: simulate reservoir in software. But no energy advantage.

### 11. Falsification experiment
Prove Turing-equivalence (already known). Demonstrate general-purpose dynamical computer (none exists).

### 12. Impact
Medium. Energy-efficient computation for specific tasks. Not a new paradigm.

### Label
**Not speculative.** Formalizable and Turing-equivalent. But existing technology.

---

## H6: Counterfactual Computation

### 1. Capability
Evaluate what would have happened under alternative conditions, without executing alternatives.

### 2. Precise definition
A counterfactual computer:
- Executes programs with hypothetical inputs
- Evaluates counterfactual branches without side effects
- Compares results to actual execution

### 3. Foundation
Counterfactual reasoning is fundamental to science. Possible-worlds semantics (Kripke). Counterfactual logic (Lewis).

### 4. What existing systems cannot do
Existing systems execute one path. They cannot evaluate alternatives hypothetically.

### 5. Why existing primitives cannot reproduce it
Simulating counterfactuals requires executing all branches (exponential cost). Counterfactual computation would avoid this.

### 6. Prior art
Counterfactual simulation (niche), possible-worlds semantics, counterfactual logic. Established concepts.

### 7. Consistency
Mathematically consistent. Turing-equivalent (exponential simulation).

### 8. Complexity
Exponential in number of branches (if simulated). Unknown if counterfactual computation avoids this.

### 9. Obstacles
- **Turing-equivalence:** Counterfactual computation can be simulated (exponential)
- **Practicality:** No general counterfactual computer
- **Cost:** Exponential branches

### 10. Software-only PoC
Possible: implement counterfactual simulator. But exponential cost.

### 11. Falsification experiment
Prove that counterfactual computation is Turing-equivalent (it is). Demonstrate efficient counterfactual computation (none exists).

### 12. Impact
Low. Counterfactual computation is simulation. Not a new paradigm.

### Label
**Not speculative.** Formalizable and Turing-equivalent. But existing technology.

---

## H7: Game-Theoretic Computation

### 1. Capability
Computation where primitive operation is solving a game (Nash equilibrium).

### 2. Precise definition
A game-theoretic computer:
- Programs are games (players, strategies, payoffs)
- Execution is equilibrium computation
- Output is equilibrium strategy

### 3. Foundation
Game theory is fundamental. Nash equilibrium is PSPACE-complete. No computer uses equilibrium as primitive.

### 4. What existing systems cannot do
Existing systems compute functions. They cannot compute equilibria natively.

### 5. Why existing primitives cannot reproduce it
Simulating game solving with Turing machines is PSPACE. Game-theoretic computer would be native.

### 6. Prior art
Game theory, algorithmic game theory. Established field.

### 7. Consistency
Mathematically consistent. Turing-computable (PSPACE).

### 8. Complexity
PSPACE-complete (Nash equilibrium). PPAD-complete (approximate equilibrium).

### 9. Obstacles
- **Turing-equivalence:** Game solving is Turing-computable
- **Practicality:** Equilibrium computation is hard
- **Novelty:** Using games as primitive is unusual but not unprecedented

### 10. Software-only PoC
Possible: implement game solver. But it would be Turing-equivalent.

### 11. Falsification experiment
Prove Turing-equivalence (already known). Demonstrate practical advantage (none known).

### 12. Impact
Low. Game-theoretic computation is a combination, not a new paradigm.

### Label
**Not speculative.** Formalizable and Turing-equivalent. But new combination.

---

## H8: Information-Theoretic Verification

### 1. Capability
Verification using Kolmogorov complexity.

### 2. Precise definition
Program P is verified if K(P) ≤ K(spec) + O(1).

### 3. Foundation
Kolmogorov complexity measures intrinsic complexity. Verified program should be no more complex than specification.

### 4. What existing systems cannot do
Existing verification checks correctness, not complexity. Information-theoretic verification would check simplicity.

### 5. Why existing primitives cannot reproduce it
K(x) is uncomputable. Cannot be reproduced.

### 6. Prior art
Algorithmic information theory. Established theory.

### 7. Consistency
Mathematically consistent. Uncomputable.

### 8. Complexity
Uncomputable.

### 9. Obstacles
- **Uncomputability:** K(x) cannot be computed
- **Approximation:** Upper bounds are not exact

### 10. Software-only PoC
Impossible (uncomputable).

### 11. Falsification experiment
Already falsified: K(x) is uncomputable (proven).

### 12. Impact
None. Impossible.

### Label
**Not speculative.** Formalizable but uncomputable.

---

## H9: Temporal Logic Computation

### 1. Capability
Computation where time is primitive.

### 2. Precise definition
A temporal computer:
- Programs are temporal logic formulas
- Execution is model checking
- Output is property satisfaction

### 3. Foundation
Temporal logic (LTL, CTL) for verification. No computer uses it natively.

### 4. What existing systems cannot do
Existing systems use time as parameter. Temporal computer would use time as primitive.

### 5. Why existing primitives cannot reproduce it
Simulating temporal logic with Turing machines is PSPACE. Temporal computer would be native.

### 6. Prior art
Temporal logic, model checking. Established field.

### 7. Consistency
Mathematically consistent. Turing-computable (PSPACE).

### 8. Complexity
PSPACE-complete (LTL model checking).

### 9. Obstacles
- **Turing-equivalence:** Temporal logic is Turing-computable
- **Practicality:** Model checking is for verification, not general computation

### 10. Software-only PoC
Possible: implement temporal logic interpreter. But Turing-equivalent.

### 11. Falsification experiment
Prove Turing-equivalence (already known).

### 12. Impact
Low. Temporal logic computation is model checking.

### Label
**Not speculative.** Formalizable and Turing-equivalent. But existing technology.

---

## H10: Probabilistic Computation with Guarantees

### 1. Capability
Computation with formal probabilistic guarantees.

### 2. Precise definition
A probabilistic computer:
- Programs are probabilistic
- Execution produces distribution
- Guarantees are formal (PAC, DP)

### 3. Foundation
Randomized algorithms, probabilistic programming, PAC learning. Established.

### 4. What existing systems cannot do
Existing systems can be probabilistic but lack formal guarantees. Probabilistic computer would provide guarantees.

### 5. Why existing primitives cannot reproduce it
Simulating probabilistic guarantees with deterministic computation is possible but inefficient.

### 6. Prior art
Randomized algorithms, probabilistic programming, PAC learning. Established.

### 7. Consistency
Mathematically consistent. Turing-equivalent (BPP ⊆ PSPACE).

### 8. Complexity
BPP (bounded-error probabilistic polynomial time).

### 9. Obstacles
- **Turing-equivalence:** Probabilistic TM is Turing-equivalent
- **Practicality:** Guarantees are theoretical

### 10. Software-only PoC
Possible: probabilistic programming exists (PyMC, Stan).

### 11. Falsification experiment
Prove Turing-equivalence (already known).

### 12. Impact
Low. Probabilistic computation is standard.

### Label
**Not speculative.** Formalizable and Turing-equivalent. But existing technology.

---

## Summary

| Hypothesis | Classification | Survivor? |
|---|---|---|
| H1 Bilateral communication | Novel (speculative) | No |
| H2 Ignorance as value | Novel (speculative) | No |
| H3 Paraconsistent computation | Existing | No |
| H4 Topological computation | Novel (speculative) | No |
| H5 Dynamical computation | Existing | No |
| H6 Counterfactual computation | Existing | No |
| H7 Game-theoretic computation | New combination | No |
| H8 Information-theoretic verification | Uncomputable | No |
| H9 Temporal logic computation | Existing | No |
| H10 Probabilistic computation | Existing | No |

**Survivors: 0 of 10.**

**Key insight:** Every hypothesis is either existing, uncomputable, or speculative/unfeasible. No hypothesis expands computability beyond Turing.

**The Church-Turing thesis holds.** New computational primitives must work within Turing computability. Within Turing computability, all primitives are equivalent.
