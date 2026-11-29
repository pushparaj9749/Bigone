# Phase 4: 10 New Challenger Hypotheses

**Requirements:** No generic AI. No SaaS. No simple combinations disguised as inventions. No hardware-dependent core. Prefer fundamentally new capabilities. Distinguish speculation from established science.

**Result:** 9 of 10 are existing technologies. 1 is a novel hypothesis (C9). 1 is uncomputable (C6). This is the honest outcome of verification.

---

## C1. Computation as Proof (CAP)

**What it is:** Programs *are* proofs. Execution is proof checking. The primary artifact is the proof; computation is secondary. A program that runs is a proof that was verified.

**Scientific foundation:** Curry-Howard correspondence (1958): propositions are types, proofs are programs. Proof normalization is program evaluation.

**Prior art:** **Existing.** Curry-Howard (1958). Coq, Lean, Agda are proof assistants built on this correspondence. Every proof assistant is a CAP system. The correspondence is 70 years old and fully implemented.

**Novelty:** None. This is a 70-year-old isomorphism with production implementations.

**Feasibility:** High (already built). **Risk:** None (it exists). **Prototype:** Already exists (Coq, Lean).

**Verdict:** Existing technology. Not a challenger.

---

## C2. Uncertainty-Native Computing (UNC)

**What it is:** Every value carries its uncertainty distribution. Computation propagates uncertainty formally. The type system enforces uncertainty-aware programming.

**Scientific foundation:** Probabilistic programming; interval arithmetic; Bayesian inference; Uncertain\<T\> type.

**Prior art:** **Existing.** Uncertain\<T\> (Bornholt, 2013) is a first-order type for uncertain data with Bayesian network propagation. Probabilistic programming languages (Church, Infer.NET, BUGS) propagate uncertainty. Measurements.jl propagates uncertainty through programs. Uncertainty Datatypes (Python) implements uncertain primitives.

**Novelty:** None. Uncertainty propagation is a mature field with production libraries.

**Feasibility:** High (already built). **Risk:** Low. **Prototype:** Already exists (Uncertain\<T\>, Measurements.jl).

**Verdict:** Existing technology. Not a challenger.

---

## C3. Proof-Based Routing (PBR)

**What it is:** Network routing decisions based on cryptographic proofs of path validity, not just topology advertisements. Each route carries a proof that every AS on the path authorized it.

**Scientific foundation:** Cryptographic path validation; RPKI; digital signatures on routing updates.

**Prior art:** **Existing.** BGPsec (RFC 8205, 2017) is proof-based routing for BGP. Each AS signs BGP UPDATE messages; receivers verify signatures. BGPsec is standardized but "barely deployed" (complexity, coordination costs). RPKI ROA validation (origin only) is widely deployed; BGPsec (full path) is not.

**Novelty:** None. BGPsec is PBR. The deployment failure (barely deployed) is evidence that PBR is impractical.

**Feasibility:** Low (deployment failure). **Risk:** High (BGPsec precedent). **Prototype:** Already exists (BGPsec implementations).

**Verdict:** Existing technology. Not a challenger. Deployment failure is the lesson.

---

## C4. Software as Market (SAM)

**What it is:** Software components trade resources (CPU, memory, bandwidth) via internal markets. Scheduling is auction-based. Applications bid for resources; the OS auctioneer allocates to highest bidders.

**Scientific foundation:** Mechanism design; auction theory; market-based resource allocation.

**Prior art:** **Existing.** Tycoon (Lai et al., 2004) is a distributed market-based resource allocation system with Auction Share scheduling. Patent US20060122927A1 covers "allocating resources using proportional share auctions." Tycoon was implemented and evaluated (low latency, high fairness).

**Novelty:** None. Tycoon (2004) and its patent cover SAM.

**Feasibility:** Medium (Tycoon prototype exists). **Risk:** Medium (market manipulation, starvation). **Prototype:** Already exists (Tycoon).

**Verdict:** Existing technology. Not a challenger.

---

## C5. Category-Theoretic Software (CTS)

**What it is:** Software architecture derived from category theory. Components are functors; transformations are natural transformations; composition is categorical. The design discipline is category theory, not object-orientation or functional programming.

**Scientific foundation:** Category theory; functors; monads; natural transformations; Curry-Howard-Lambek correspondence.

**Prior art:** **Existing.** Haskell's functors, applicatives, and monads are category-theoretic. Idris proves functors are functors. "Category Theory for Programmers" (Milewski) documents the correspondence. Functional programming *is* category-theoretic software.

**Novelty:** None. Haskell has done this for 30 years.

**Feasibility:** High (Haskell exists). **Risk:** Low. **Prototype:** Already exists (Haskell).

**Verdict:** Existing technology (programming paradigm). Not a challenger.

---

## C6. Information-Theoretic Correctness (ITC)

**What it is:** Correctness measured in bits of information (Kolmogorov complexity), not boolean true/false. A program is "correct" if its output has low Kolmogorov complexity relative to its specification. Simplicity *is* correctness (Occam's razor formalized).

**Scientific foundation:** Algorithmic Information Theory; Kolmogorov complexity K(x); Minimum Description Length (MDL); Solomonoff induction.

**Prior art:** **Uncomputable.** K(x) (shortest program for x) is uncomputable. No algorithm can compute K(x) for arbitrary x. Approximations exist (compression, MDL) but they are heuristics, not correctness measures. ITC as a formal correctness criterion is theoretically elegant but practically impossible.

**Novelty:** High (no one uses K(x) for correctness). **Feasibility:** Zero (uncomputable). **Risk:** Certain failure (cannot compute). **Prototype:** Impossible (uncomputable).

**Verdict:** Uncomputable. Not a challenger. Theoretical curiosity only.

---

## C7. Data as Process (DAP)

**What it is:** Data is not static values but executable processes. A data object *does* things — it computes, reacts, evolves. The distinction between data and code dissolves.

**Scientific foundation:** Active databases; stored procedures; queryable executables; self-modifying data.

**Prior art:** **Existing.** Stored procedures (SQL, 1980s) are executable data. Active databases (triggers, rules) are data that acts. Queryable executables (self-httpd, 2026) are programs that are databases. The data/code distinction has been blurred for 40 years.

**Novelty:** None. Stored procedures and active databases predate DAP by decades.

**Feasibility:** High (already built). **Risk:** Low. **Prototype:** Already exists (stored procedures).

**Verdict:** Existing technology. Not a challenger.

---

## C8. Consensus Without Agreement (CWA)

**What it is:** Distributed systems that achieve coordination without consensus protocols. Agents coordinate via stigmergy (environment-mediated signals) rather than Paxos/Raft. Order emerges from local rules, not agreement.

**Scientific foundation:** Stigmergy (Grassé, 1959); swarm intelligence; CRDTs; emergent coordination.

**Prior art:** **Existing.** Stigmergy is a 65-year-old concept (termite nests, ant pheromones). Swarm intelligence applies it to multi-agent systems. CRDTs achieve coordination without consensus (conflict-free replication). Walker et al. (2026) showed stigmergic coordination outperforms message-passing by 10× for LLM agents.

**Novelty:** None. Stigmergy (1959) and CRDTs (2011) cover CWA.

**Feasibility:** Medium (stigmergy works for agents; systems primitive is underexplored). **Risk:** Medium (observability, consistency at scale). **Prototype:** Exists for agents; not for systems.

**Verdict:** Existing technology (stigmergy). Not a challenger. Systems-primitive angle is underexplored but not novel.

---

## C9. Ignorance Calculus (IGC) — STRONGEST CHALLENGER

**What it is:** A formal system for representing and reasoning about *ignorance* — not negative knowledge (falsehoods), not uncertainty (probabilities), but ignorance itself: what is unknown, unknowable, not-yet-known, or known-to-be-unknown. Ignorance is a first-class value with degrees, types, and sources.

**Scientific foundation:** Epistemic logic (modal logic of knowledge/belief); Hintikka's epistemic logic; Fagin et al. "Reasoning About Knowledge"; default logic; open-world assumption.

**Prior art:** **Novel hypothesis.** Epistemic logic exists theoretically (modal logic, 1960s–1980s). But no *computational* ignorance calculus exists — no database, no programming language, no system that represents ignorance as a first-class value with formal reasoning rules. WikiNegata represents negative facts (falsehoods), not ignorance (unknowns). Uncertain\<T\> represents uncertainty (probabilities), not ignorance (absence of knowledge). IGC represents ignorance itself.

**How IGC differs from NKS and UNC:**
- **NKS:** Stores proven *falsehoods* ("X is NOT Y"). IGC stores *ignorance* ("we do not know whether X is Y, and here is why").
- **UNC:** Stores *uncertainty* ("X is Y with probability 0.7"). IGC stores *ignorance* ("we have no basis to assign a probability to X is Y").
- **Epistemic logic:** Represents knowledge/belief modally ("agent A knows P"). IGC represents ignorance computationally ("system S is ignorant of P, of type T, from source S").

**Novelty:** High. No computational system represents ignorance as a first-class value. Epistemic logic is theoretical; IGC would be computational.

**Feasibility:** Low. Epistemic logic is hard to compute (modal reasoning is expensive). Formalizing ignorance types (unknown vs. unknowable vs. not-yet-known) is philosophically contested. Building a system is a research project.

**Risk:** High. Might produce only theory. Might be uncomputable (like K(x)). Might be philosophically incoherent (ignorance is not a value; it is absence of value).

**Prototype:** A formal calculus (not code) defining ignorance types, ignorance operators, and reasoning rules. Then a minimal system storing ignorance assertions and querying them.

**Verdict:** **Novel research hypothesis.** The only genuinely novel challenger. But feasibility is low and it is a research problem, not a technology bet.

---

## C10. Computation as Negotiation (CAN)

**What it is:** Programs do not compute answers; they negotiate them with other programs via game-theoretic protocols. The "output" of a computation is an equilibrium of a game, not a function evaluation. Correctness is Nash equilibrium, not specification satisfaction.

**Scientific foundation:** Game theory; mechanism design; multi-agent systems; negotiation protocols.

**Prior art:** **New combination.** Game theory (von Neumann, 1944) and multi-agent negotiation (1980s–2000s) exist. But "computation as negotiation" as a *programming paradigm* (not just multi-agent systems) does not exist. Mechanism design for software components is underexplored.

**Novelty:** Medium. The combination (game theory + programming paradigm) is new, but both components exist.

**Feasibility:** Low. Defining games for general computation is hard. Finding equilibria is computationally hard (PPAD-complete). Programming with equilibria (not functions) is a paradigm shift with no precedent.

**Risk:** High. Might be impractical (equilibrium computation is hard). Might be incoherent (what does it mean to "negotiate" a database query?).

**Prototype:** A minimal system where two programs negotiate a shared value via a game protocol, reaching equilibrium. Demonstrate that equilibrium is the "computation result."

**Verdict:** New combination. Speculative. Not a strong challenger.

---

## Summary: Challengers

| # | Challenger | Classification | Novelty |
|---|---|---|---|
| C1 | Computation as Proof | Existing (Curry-Howard) | None |
| C2 | Uncertainty-Native | Existing (Uncertain\<T\>) | None |
| C3 | Proof-Based Routing | Existing (BGPsec) | None |
| C4 | Software as Market | Existing (Tycoon) | None |
| C5 | Category-Theoretic | Existing (Haskell) | None |
| C6 | Info-Theoretic Correctness | Uncomputable (K(x)) | High (but impossible) |
| C7 | Data as Process | Existing (stored procedures) | None |
| C8 | Consensus Without Agreement | Existing (stigmergy) | None |
| C9 | Ignorance Calculus | **Novel hypothesis** | **High** |
| C10 | Computation as Negotiation | New combination | Medium |

**9 of 10 are existing or uncomputable. 1 is novel (C9).** The challenger generation process confirms Mission 01's lesson: brainstorming combinations of existing primitives does not produce new categories. Only C9 (ignorance representation) targets a genuine gap.

See `05-INDEPENDENT-SCORING.md` for weighted scoring of all 15.
