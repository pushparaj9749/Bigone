# Phase 1: Prior-Art Investigation

**Method:** Independent verification. The previous report's conclusions were ignored. Each concept was searched against academic papers, patents, open-source repositories, commercial implementations, abandoned projects, and standards. The question for each: *Is this genuinely new, or a renamed existing idea?*

---

## PCDS (Proof-Carrying Data Streams)

### Patents (Killer Evidence)

**US12277109B1 — "Self-validating digital records" (2023, active)**
> "A 'self-validating digital record' is a digital document or piece of data that contains built-in mechanisms for ensuring its authenticity, integrity, and validity without relying on external verification sources... Validation characteristics may also include digital forms such as tokens, cryptographic proofs (e.g., zero knowledge)..."

This patent covers PCDS's core concept: data that verifies itself with cryptographic proofs, including zero-knowledge proofs. The patent explicitly mentions "cryptographic proofs (e.g., zero knowledge)" as validation characteristics. PCDS's "proof-carrying" is patented.

**EP0772530B1 — "Unalterable self-verifying articles" (1994)**
Self-verifying data with checksums, encoded on articles. Predates PCDS by 16 years. Covers self-verifying data with integrity checks.

**US7051206B1 — "Self-authentication of value documents" (2006)**
Signed data stored on documents for self-authentication. Covers signed self-verifying data.

**US6170744B1 — "Self-authenticating negotiable documents" (2001)**
Hash-chained self-authenticating documents. Covers hash-chain history binding (PCDS's `history_hash`).

**US20230308272A1 — "TPM-based data integrity" (2019)**
Data sent with TPM-signed checksums for receiver verification. Covers signed data integrity.

### Commercial Products

**XCiL** — Self-verifying file envelopes with chain of custody, offline verification, Merkle proofs, identity attestation. Ships PCDS's Phase 1 (integrity + chain) as a product.

**C2PA** — Content provenance with cryptographic hash chains, adopted by Adobe, Microsoft, camera manufacturers. Ships provenance chains (PCDS's history binding) at scale.

**KERI/CESR** — Proof signatures on self-addressing data. Ships proof-carrying data for identity.

**ProofPack** — Verifiable data exchange with Merkle proofs and selective disclosure. Ships proof-carrying documents.

### Abandoned/Failed Predecessor: Proof-Carrying Code (PCC)

PCC (Necula, 1997) is PCDS's direct ancestor. It failed for reasons that apply equally to PCDS:

- **Proof size:** "Proofs of even small programs can be considerably large... 1000 times larger than the associated code, which renders the use of PCC impractical for all but the tiniest examples." PCDS inherits this: proofs at data-plane line rate are impractical.
- **TCB size:** PCC's trusted computing base (15,000–26,000 LOC) was too large to trust. PCDS's verifier + proof system faces the same problem.
- **Producer burden:** "The code producer must be involved... wide deployment requires producers to be PCC-aware." PCDS requires producers to generate proofs — the same adoption barrier.
- **Special-J leak:** Necula's PCC implementation had a critical leak in its type axioms. Proof systems are hard to get right.

PCC was abandoned (never widely deployed) despite strong theory. PCDS repeats PCC's architecture (proofs attached to artifacts, verified by receiver) with the same failure modes. The theory-to-deployment gap that killed PCC will kill PCDS.

### Verdict: **Renamed existing idea.** Self-validating/self-verifying data is patented (US12277109B1 et al.) and shipped (XCiL, C2PA, KERI). The "data-plane streaming" twist is the only difference, and PCC's history shows it is impractical.

---

## TMA (Temporal Memory Architecture)

### Production Systems (Killer Evidence)

**XTDB v2 (2025)** — Production-ready, open-source, bitemporal SQL database. Tracks both system time and valid time automatically. All tables are bitemporal. "Every application should be built on a database that stores history." Ships TMA's core capability (time-addressable data) as a database.

**SQL:2011 Temporal Tables** — Standardized temporal tables shipping in:
- Microsoft SQL Server 2016+ (system-versioned tables)
- MariaDB 10.3.4+ (WITH SYSTEM VERSIONING)
- IBM Db2 10 ("Time travel query")
- Oracle Database (Workspace Manager)
- PostgreSQL 18 (temporal constraints, 2025)

Temporal data is a mainstream database feature, not a research concept.

**Datomic** — Immutable append-only log with temporal queries. Production system.

**Dolt, TerminusDB** — Version-controlled databases with time-travel queries. Production systems.

**US8713073B2 — "Management of temporal data" (patent)**
Canonical schemas for bitemporal tables. Covers temporal data management.

### Failed Hardware: Intel Optane (2022)

TMA's OS-level angle assumed persistent memory hardware. Intel discontinued Optane in 2022 after spending ~$10B. Reasons:
- DRAM kept getting cheaper/denser; NVMe flash kept getting faster/cheaper. The middle tier's economics never closed.
- "The software ecosystem needed to exploit App Direct persistence never became broad enough."
- OSes never provided the kernel support (third memory tier) that Optane required.

TMA requires OS-level temporal memory. The hardware that would make it efficient (persistent memory) failed economically. The software ecosystem never materialized. TMA is an OS abstraction with no hardware foundation and no demand (databases already solve temporal data).

### Verdict: **Renamed existing idea.** Temporal data is a production database feature (XTDB, SQL:2011). The OS-level twist has no demand and no hardware. Databases solved the problem; TMA is unnecessary.

---

## BCI (Behavioral Contract Internet)

### Existing Systems (Killer Evidence)

**UsedContract (GitHub)** — "Runtime-derived API compatibility contracts that detect semantic breaking changes from real consumer behavior." Observes consumers, learns behavioral dependencies, verifies candidate responses. Ships BCI's runtime behavioral verification.

**Agent Behavioral Contracts (ABC, 2026)** — Formal framework with ContractSpec DSL + AgentAssert runtime. Preconditions, invariants, governance, recovery. Ships BCI's contract language + runtime monitor.

**Pact** — Consumer-driven contract testing. Widely deployed. Ships API contract verification (design-time).

**OpenAPI Drift Detection** — CI checks that fail when runtime API diverges from contract. Ships contract enforcement (structural).

**Glacier + IcePick** — First-order logic contracts + TLA+ model-checking for APIs. Ships executable behavioral contracts (design-time).

### The "Verifier Network" Is Not a Technology

BCI's only novel element is a "distributed verifier network." This is a business model (who runs verifiers? who pays? why?) not a technological capability. The technology (contracts + runtime checking) exists. The network is deployment, not invention.

### Verdict: **Renamed existing idea.** Runtime API contracts exist (UsedContract, ABC). The verifier network is not a technology. BCI is API testing + monitoring with a new name.

---

## CIP (Causal Internet Protocol)

### Application-Layer Causal Consistency (Killer Evidence)

Causal consistency is provided at the application layer by production databases:

| System | Causal consistency mechanism |
|---|---|
| MongoDB | Causal Consistency (logical session IDs + cluster time, since 3.6) |
| CockroachDB | Serializable (achieves causal) via Hybrid Logical Clocks |
| Cosmos DB | Session consistency (default) via session tokens |
| Spanner | External consistency via TrueTime |
| Cassandra | LWT + manual design |
| YugabyteDB | Serializable via HLC |

The problem CIP solves (causal ordering) is already solved where it matters: in databases. Application developers do not need a network protocol; they use a database that provides causal consistency.

### Protocol Deployment Is Impossible

**IPv6 lesson:** Replacing a network protocol requires both endpoints to upgrade. IPv6 took 25+ years and is still not universal. CIP faces the same barrier with none of IPv6's mandate.

**BGPsec lesson:** BGPsec (RFC 8205, 2017) adds cryptographic path validation to BGP. It is "barely deployed." Major operators use simpler RPKI ROA validation instead. Protocol-level security features fail to deploy because of complexity and coordination costs. CIP (a full transport replacement) faces worse deployment barriers than BGPsec (an extension).

**QUIC lesson:** QUIC succeeded because it runs over UDP (no network upgrade needed) and is implemented in user space (no kernel upgrade). CIP would need similar deployability. But QUIC's success proves the point: deployable protocols are overlays, not replacements. CIP as an overlay is just causal broadcast middleware — which already exists.

### Verdict: **Unnecessary.** Application layer solved causal consistency. Network-protocol deployment is impossible. CIP is a solution in search of a problem that databases already solved.

---

## NKS (Negative Knowledge Store)

### Existing Negative Knowledge Systems (Killer Evidence)

**WikiNegata (2021)** — 681 million negative statements for Wikidata. Peer-based inference generates relevant, likely-correct negatives. 64GB database. Ships explicit negative knowledge at web scale.

**OWL Negative Property Assertions** — W3C standard for explicit negative statements. Ships negative knowledge in the semantic web.

**Peer-Based Inference** — Statistical method for deriving negatives from similar entities. Published, implemented, deployed for Wikidata.

**1986 Paper** — "Negation in Knowledge Base Management Systems" identified the problem 40 years ago. The "impractical due to huge amount" concern was addressed by selective materialization (WikiNegata stores salient negatives, not all possible negatives).

### The "Proof" Angle

NKS's claimed novelty is "cryptographic proofs of negative facts." But proving a negative requires proving completeness — that a list is exhaustive, that a search was complete, that no counterexample exists. This is fundamentally hard:

- Proving "X is not in set S" requires proving S is complete. Completeness is rarely provable.
- Proving "X does not have property Y" requires proving all Y-instances were checked. This is a universal quantification over an open domain.
- Cryptographic proofs of non-membership exist (RSA accumulators, Bloom filter proofs) but they prove non-membership in a *specific set*, not non-existence of a property.

The proof angle is new but impractical. WikiNegata's statistical approach (likely-correct negatives) is more practical than cryptographic proofs of negatives.

### Verdict: **Renamed existing idea.** Explicit negative knowledge exists (WikiNegata, OWL). The proof angle is new but impractical (requires completeness proofs). NKS is a research curiosity, not a technology.

---

## Summary: Prior-Art Investigation

| Concept | Prior art found | Novelty remaining |
|---|---|---|
| PCDS | Patents (5), products (4), failed ancestor (PCC) | Data-plane streaming (impractical) |
| TMA | Production DBs (6+), patent, failed hardware (Optane) | OS-level memory (no demand) |
| BCI | Runtime contracts (2), design-time contracts (3) | Verifier network (not a technology) |
| CIP | App-layer causal consistency (6 systems) | Network protocol (undeployable) |
| NKS | Negative KBs (WikiNegata, OWL), peer inference | Cryptographic proofs (impractical) |

**All five concepts are renamed existing ideas.** The previous report's "new combination" classifications were too generous. The combinations are trivial (e.g., "hash chains + signatures = PCDS" — already patented and shipped). The novelty remaining in each case is either impractical (PCDS streaming, NKS proofs), undeployable (CIP), unnecessary (TMA, BCI), or not a technology (BCI verifier network).

See `02-DESTROY-THE-CONCEPTS.md` for the hostile review.
