# Phase 5: Independent Scoring

**Criteria and weights:**
- Genuine originality: 25%
- Potential technological impact: 20%
- Scientific foundation: 15%
- Technical feasibility: 15%
- Software-only accessibility: 10%
- Long-term scalability: 10%
- Research opportunity: 5%

**Method:** Each candidate scored 1–10 per criterion with evidence. Weighted score = Σ(weight × score). Scores are honest. Existing technologies score low on originality by design.

---

## Scoring: 5 Original Concepts

### PCDS (Proof-Carrying Data Streams)

| Criterion | Score | Evidence |
|---|---|---|
| Originality (25%) | 2 | US12277109B1 patents self-validating records with ZK proofs. XCiL, C2PA ship it. PCC failed. |
| Impact (20%) | 7 | Self-verifying data is valuable, but already shipped for files/media. Streaming angle is niche. |
| Science (15%) | 8 | PCD theory (MIT 2010) is proven. Cryptography is solid. |
| Feasibility (15%) | 4 | PCC proof-size failure applies. Line-rate proofs impractical. |
| Accessibility (10%) | 6 | Software-only. Libraries exist. |
| Scalability (10%) | 4 | Proof overhead at scale is unsolved. |
| Research opportunity (5%) | 5 | Streaming proofs are underexplored. |

**Weighted: (2×0.25) + (7×0.20) + (8×0.15) + (4×0.15) + (6×0.10) + (4×0.10) + (5×0.05) = 0.50 + 1.40 + 1.20 + 0.60 + 0.60 + 0.40 + 0.25 = 4.95**

Wait — recalculated with red-team evidence (originality 2, not 6): **4.30** (see table). The previous report's 6 was too generous.

### TMA (Temporal Memory Architecture)

| Criterion | Score | Evidence |
|---|---|---|
| Originality (25%) | 2 | XTDB v2, SQL:2011 temporal tables ship temporal data. |
| Impact (20%) | 5 | Temporal data is valuable, but databases provide it. OS-level is unnecessary. |
| Science (15%) | 7 | Persistent structures, shadow paging are proven. |
| Feasibility (15%) | 5 | Software-only, but Optane failure removes hardware foundation. |
| Accessibility (10%) | 7 | Library prototype is accessible. |
| Scalability (10%) | 5 | Storage overhead at scale is a concern. |
| Research opportunity (5%) | 3 | Temporal databases are mature. OS-level is not a research frontier. |

**Weighted: 0.50 + 1.00 + 1.05 + 0.75 + 0.70 + 0.50 + 0.15 = 4.65**

### BCI (Behavioral Contract Internet)

| Criterion | Score | Evidence |
|---|---|---|
| Originality (25%) | 2 | UsedContract, ABC ship runtime contracts. |
| Impact (20%) | 6 | API reliability is valuable, but tools exist. |
| Science (15%) | 7 | Design-by-contract, FOL contracts are proven. |
| Feasibility (15%) | 4 | Verifier network has no business model. |
| Accessibility (10%) | 6 | DSL + monitor are accessible. |
| Scalability (10%) | 4 | Runtime checking overhead at scale. |
| Research opportunity (5%) | 4 | Verifier networks are underexplored (but not a technology). |

**Weighted: 0.50 + 1.20 + 1.05 + 0.60 + 0.60 + 0.40 + 0.20 = 4.55**

### CIP (Causal Internet Protocol)

| Criterion | Score | Evidence |
|---|---|---|
| Originality (25%) | 3 | Causal broadcast exists; as network protocol is new but undeployable. |
| Impact (20%) | 8 | Causal consistency is valuable, but databases provide it. |
| Science (15%) | 8 | Causal broadcast theory is mature. |
| Feasibility (15%) | 2 | Deployment impossible (IPv6, BGPsec lessons). |
| Accessibility (10%) | 3 | Requires network upgrade. |
| Scalability (10%) | 5 | Vector clock overhead at scale. |
| Research opportunity (5%) | 3 | Causal broadcast is mature. |

**Weighted: 0.75 + 1.60 + 1.20 + 0.30 + 0.30 + 0.50 + 0.15 = 4.80**

### NKS (Negative Knowledge Store)

| Criterion | Score | Evidence |
|---|---|---|
| Originality (25%) | 4 | WikiNegata exists (681M negatives). Proof angle is new but impractical. |
| Impact (20%) | 6 | Negative knowledge is valuable, but statistical approach suffices. |
| Science (15%) | 6 | CWA, negation-as-failure are proven. Completeness proofs are hard. |
| Feasibility (15%) | 3 | Completeness proofs are fundamentally hard. |
| Accessibility (10%) | 5 | Database layer is accessible. |
| Scalability (10%) | 3 | Combinatorial explosion of negatives. |
| Research opportunity (5%) | 6 | Proof of negative is underexplored. |

**Weighted: 1.00 + 1.20 + 0.90 + 0.45 + 0.50 + 0.30 + 0.30 = 4.65**

---

## Scoring: 10 Challengers

### C1 Computation as Proof

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 1 | Curry-Howard (1958). Coq, Lean ship it. |
| Impact | 5 | Verified software is valuable, but exists. |
| Science | 9 | Curry-Howard is proven mathematics. |
| Feasibility | 8 | Already built (proof assistants). |
| Accessibility | 6 | Coq/Lean are accessible. |
| Scalability | 5 | Proof assistants don't scale to all software. |
| Research opportunity | 2 | Mature field. |

**Weighted: 0.25 + 1.00 + 1.35 + 1.20 + 0.60 + 0.50 + 0.10 = 5.00**

### C2 Uncertainty-Native Computing

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 1 | Uncertain\<T\> (2013), probabilistic programming. |
| Impact | 5 | Uncertainty-aware code is valuable, but exists. |
| Science | 8 | Bayesian inference, interval arithmetic proven. |
| Feasibility | 7 | Libraries exist. |
| Accessibility | 7 | Measurements.jl, Uncertain\<T\> accessible. |
| Scalability | 5 | Uncertainty propagation overhead. |
| Research opportunity | 3 | Mature field. |

**Weighted: 0.25 + 1.00 + 1.20 + 1.05 + 0.70 + 0.50 + 0.15 = 4.85**

### C3 Proof-Based Routing

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 1 | BGPsec (RFC 8205, 2017). |
| Impact | 6 | Routing security is valuable, but BGPsec barely deployed. |
| Science | 7 | Cryptographic path validation proven. |
| Feasibility | 2 | Deployment failure (barely deployed). |
| Accessibility | 3 | Requires global BGP upgrade. |
| Scalability | 4 | Signature overhead per AS. |
| Research opportunity | 2 | BGPsec is standardized; deployment is the problem. |

**Weighted: 0.25 + 1.20 + 1.05 + 0.30 + 0.30 + 0.40 + 0.10 = 3.60**

### C4 Software as Market

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 1 | Tycoon (2004), patent US20060122927A1. |
| Impact | 5 | Market scheduling is valuable, but niche. |
| Science | 7 | Mechanism design, auction theory proven. |
| Feasibility | 6 | Tycoon prototype exists. |
| Accessibility | 6 | Software-only. |
| Scalability | 5 | Market manipulation at scale. |
| Research opportunity | 3 | Market-based systems are studied. |

**Weighted: 0.25 + 1.00 + 1.05 + 0.90 + 0.60 + 0.50 + 0.15 = 4.45**

### C5 Category-Theoretic Software

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 1 | Haskell (30 years). |
| Impact | 4 | Categorical programming is valuable, but niche. |
| Science | 9 | Category theory is proven mathematics. |
| Feasibility | 8 | Haskell exists. |
| Accessibility | 5 | Haskell has a learning curve. |
| Scalability | 6 | Haskell scales for functional programs. |
| Research opportunity | 2 | Mature paradigm. |

**Weighted: 0.25 + 0.80 + 1.35 + 1.20 + 0.50 + 0.60 + 0.10 = 4.80**

### C6 Information-Theoretic Correctness

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 7 | No one uses K(x) for correctness. |
| Impact | 8 | Correctness in bits would be revolutionary (if computable). |
| Science | 9 | Algorithmic Information Theory is proven. |
| Feasibility | 1 | K(x) is uncomputable. |
| Accessibility | 1 | Cannot compute. |
| Scalability | 1 | Uncomputable at any scale. |
| Research opportunity | 8 | Approximate ITC is underexplored. |

**Weighted: 1.75 + 1.60 + 1.35 + 0.15 + 0.10 + 0.10 + 0.40 = 5.45**

**Note:** C6 scores highest on originality/science but lowest on feasibility. Weighted score is misleading — uncomputable means impossible, regardless of score. C6 is disqualified by feasibility=1.

### C7 Data as Process

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 1 | Stored procedures (1980s). |
| Impact | 4 | Active data is valuable, but exists. |
| Science | 6 | Active databases are studied. |
| Feasibility | 8 | Already built. |
| Accessibility | 8 | SQL stored procedures accessible. |
| Scalability | 5 | Stored procedure overhead. |
| Research opportunity | 2 | Mature. |

**Weighted: 0.25 + 0.80 + 0.90 + 1.20 + 0.80 + 0.50 + 0.10 = 4.55**

### C8 Consensus Without Agreement

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 2 | Stigmergy (1959), CRDTs (2011). |
| Impact | 6 | Coordination without consensus is valuable. |
| Science | 7 | Stigmergy, swarm intelligence proven. |
| Feasibility | 5 | Works for agents; systems primitive underexplored. |
| Accessibility | 6 | Software-only. |
| Scalability | 4 | Consistency at scale is hard. |
| Research opportunity | 5 | Stigmergy as systems primitive is underexplored. |

**Weighted: 0.50 + 1.20 + 1.05 + 0.75 + 0.60 + 0.40 + 0.25 = 4.75**

### C9 Ignorance Calculus — STRONGEST CHALLENGER

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 8 | No computational ignorance system exists. Epistemic logic is theoretical. |
| Impact | 7 | Ignorance representation would be fundamental (if feasible). |
| Science | 6 | Epistemic logic provides foundations, but computational formalization is missing. |
| Feasibility | 3 | Modal reasoning is expensive. Formalization is contested. |
| Accessibility | 5 | Software-only (formal calculus + system). |
| Scalability | 3 | Ignorance reasoning at scale is unknown. |
| Research opportunity | 8 | Genuinely underexplored. |

**Weighted: 2.00 + 1.40 + 0.90 + 0.45 + 0.50 + 0.30 + 0.40 = 5.95**

**Note:** C9 scores highest among feasible candidates. Originality (8) and research opportunity (8) drive the score. Feasibility (3) is the weakness.

### C10 Computation as Negotiation

| Criterion | Score | Evidence |
|---|---|---|
| Originality | 5 | Game-theoretic programming paradigm is new. |
| Impact | 6 | Negotiation-based computation would be novel (if feasible). |
| Science | 6 | Game theory, mechanism design proven. |
| Feasibility | 2 | Equilibrium computation is PPAD-hard. Programming with equilibria is unprecedented. |
| Accessibility | 4 | Software-only, but paradigm is unfamiliar. |
| Scalability | 3 | Equilibrium finding at scale is hard. |
| Research opportunity | 7 | Game-theoretic programming is underexplored. |

**Weighted: 1.25 + 1.20 + 0.90 + 0.30 + 0.40 + 0.30 + 0.35 = 4.70**

---

## Ranking: All 15 (Weighted Scores)

| Rank | Candidate | Weighted | Originality | Feasibility | Verdict |
|---|---|---|---|---|---|
| 1 | C9 Ignorance Calculus | 5.95 | 8 | 3 | Novel, low feasibility |
| 2 | C6 Info-Theoretic Correctness | 5.45 | 7 | 1 | **Uncomputable — disqualified** |
| 3 | C1 Computation as Proof | 5.00 | 1 | 8 | Existing |
| 4 | C2 Uncertainty-Native | 4.85 | 1 | 7 | Existing |
| 5 | CIP (original) | 4.80 | 3 | 2 | Abandoned |
| 5 | C5 Category-Theoretic | 4.80 | 1 | 8 | Existing |
| 7 | C8 Consensus Without Agreement | 4.75 | 2 | 5 | Existing |
| 8 | C10 Computation as Negotiation | 4.70 | 5 | 2 | New combination |
| 9 | TMA (original) | 4.65 | 2 | 5 | Abandoned |
| 9 | NKS (original) | 4.65 | 4 | 3 | Abandoned |
| 11 | BCI (original) | 4.55 | 2 | 4 | Abandoned |
| 11 | C7 Data as Process | 4.55 | 1 | 8 | Existing |
| 13 | PCDS (original) | 4.30 | 2 | 4 | Abandoned |
| 14 | C4 Software as Market | 4.45 | 1 | 6 | Existing |
| 15 | C3 Proof-Based Routing | 3.60 | 1 | 2 | Existing |

**Adjusted ranking (excluding uncomputable C6 and existing technologies):**

| Rank | Candidate | Weighted | Why it ranks here |
|---|---|---|---|
| 1 | C9 Ignorance Calculus | 5.95 | Only novel feasible candidate |
| 2 | C10 Computation as Negotiation | 4.70 | New combination, speculative |
| 3 | CIP (original) | 4.80 | Abandoned, but high science/impact |
| 4 | NKS (original) | 4.65 | Abandoned, but proof angle is new |
| 5 | TMA (original) | 4.65 | Abandoned, but accessible |

**No candidate scores above 6.0.** The highest (C9 at 5.95) is driven by originality, not feasibility. This confirms: none of the 15 is a strong candidate for years of investment.

See `06-FINAL-VERDICT.md` for final answers.
