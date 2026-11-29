# Phase 2: Destroy the Concepts

**Role:** Hostile technical reviewer. No protection for previous ideas. Brutal honesty.

For each concept, seven questions are answered. Evidence is cited. Speculation is labeled.

---

## PCDS (Proof-Carrying Data Streams)

### 1. Why might this invention be unnecessary?

Because self-validating data already exists. US12277109B1 patents "self-validating digital records" with "cryptographic proofs (e.g., zero knowledge)." XCiL ships self-verifying files. C2PA ships provenance chains. KERI ships proof signatures. The problem PCDS claims to solve (data cannot verify itself) is already solved for files, documents, and media. PCDS's remaining gap (streaming data planes) is a niche that PCC's history shows is impractical to fill.

### 2. What existing technology already achieves its objective?

- **US12277109B1:** Self-validating records with cryptographic proofs including zero-knowledge.
- **XCiL:** Offline self-verifying files with Merkle proofs, signatures, chain of custody.
- **C2PA:** Cryptographic provenance chains for media (Adobe, Microsoft, cameras).
- **KERI/CESR:** Proof signatures on self-addressing data.
- **TPM-based integrity (US20230308272A1):** TPM-signed checksums for data verification.

PCDS's objective (self-verifying data) is achieved by all five. PCDS adds nothing except the word "streaming."

### 3. What fundamental assumptions might be incorrect?

**Assumption: Proofs can be generated at data-plane line rate.** PCC disproved this: proofs were 1000× the code size. PCDS proofs at packet rate face the same scaling problem. Merkle proofs are O(log n) hashes per packet — feasible for batches, not for individual packets at 100 Gbps.

**Assumption: Producers will generate proofs.** PCC disproved this: "producers need to be PCC-aware" was the adoption barrier. PCDS requires every data producer to generate cryptographic proofs. This is a massive burden that producers will not accept for marginal benefit (TLS already authenticates the channel).

**Assumption: Receivers want data-level verification.** TLS authenticates the channel. Certificates authenticate identity. Receivers already trust the channel + identity. Data-level proofs are redundant for most use cases. The marginal benefit over TLS is small; the cost is large.

### 4. What technical obstacles could make it impractical?

- **Proof size:** PCC lesson — proofs are large. PCDS envelopes add overhead to every packet.
- **Proof generation cost:** SNARK proving is expensive (seconds). Data-plane generation is impossible.
- **Key management:** Without a CA, key distribution is unsolved. With a CA, PCDS is just TLS with extra steps.
- **TCB size:** PCC's verifier was 15,000–26,000 LOC. PCDS's verifier faces the same trust problem.
- **Property definition:** What properties to prove? Integrity is easy (hashes). Meaningful properties (correctness, authorization) require SNARKs (expensive) or trust roots (centralized).

### 5. What would prevent real-world adoption?

- **Producer burden:** Every producer must generate proofs. This is a tax on data creation.
- **No mandate:** Unlike TLS (mandated by browsers), PCDS has no forcing function.
- **Redundancy with TLS:** TLS already provides channel authentication. PCDS is redundant for most cases.
- **Patent landscape:** US12277109B1 and related patents create freedom-to-operate issues.
- **PCC precedent:** PCC had strong theory and failed. PCDS repeats PCC's architecture.

### 6. What is the strongest argument AGAINST investing years into it?

**PCC already tried this and failed.** Proof-Carrying Code had the same architecture (proofs attached to artifacts, verified by receiver), the same theory (formal proofs under standard assumptions), and the same promise (trustless verification). It failed because proofs were too large, producers wouldn't generate them, and the TCB was too big to trust. PCDS inherits all three failure modes. The 15-year gap between PCD theory (2010) and now is not an opportunity — it is evidence that the idea is impractical. Smart people looked at PCD and decided not to build it. PCDS asks you to be smarter than 15 years of researchers who passed.

### 7. What evidence would prove the concept is not worth pursuing?

**Already exists:** US12277109B1 patents the core concept. XCiL and C2PA ship it. PCC failed for proof-size reasons. The evidence is in. PCDS is not worth pursuing.

### Verdict: **ABANDON.** Patented, shipped, and proven impractical by PCC's failure.

---

## TMA (Temporal Memory Architecture)

### 1. Why might this invention be unnecessary?

Because temporal data is a solved problem at the database layer. XTDB v2 is production bitemporal SQL. SQL:2011 temporal tables ship in four major databases. Datomic, Dolt, and TerminusDB provide time-travel queries. Applications that need history use a temporal database. They do not need an OS-level memory primitive. TMA solves a problem that databases already solved, at a layer (OS memory) where the problem does not exist.

### 2. What existing technology already achieves its objective?

- **XTDB v2:** Bitemporal SQL with automatic system/valid time tracking. Production, open source.
- **SQL Server 2016+:** System-versioned temporal tables.
- **MariaDB 10.3.4+:** WITH SYSTEM VERSIONING.
- **Db2 10:** Time travel query.
- **Oracle:** Workspace Manager.
- **Datomic:** Immutable log with temporal queries.

TMA's objective (time-addressable data) is achieved by all of these. The OS-level twist is unnecessary.

### 3. What fundamental assumptions might be incorrect?

**Assumption: Applications need OS-level temporal memory.** False. Applications need temporal *data*, which databases provide. OS-level temporal memory is a solution to a problem applications do not have. The memory model (atemporal) is not a limitation for applications; it is a feature (simplicity, performance). Adding time to memory makes memory slower and more complex for no application benefit.

**Assumption: Persistent memory hardware will make TMA efficient.** False. Intel discontinued Optane in 2022. The hardware failed economically. TMA has no hardware foundation.

**Assumption: Storage overhead is manageable.** Structural sharing helps, but versioning every write still costs space and time. Databases accept this cost because history is valuable. OS memory does not — memory is for speed, not history.

### 4. What technical obstacles could make it impractical?

- **Storage overhead:** Versioning every memory write doubles (or more) memory usage.
- **Performance:** Temporal memory is slower than plain memory. Every read/write pays a versioning tax.
- **Garbage collection:** Deciding when to discard old versions is unsolved (depends on application semantics).
- **Concurrency:** Multiple processes writing to the same (address, time) requires conflict resolution.
- **No hardware:** Optane is dead. CXL is promising but unproven for temporal memory.

### 5. What would prevent real-world adoption?

- **Databases already solve it:** No application will switch from XTDB/SQL:2011 to OS-level temporal memory.
- **Performance cost:** Temporal memory is slower. No one accepts slower memory for a feature they get from databases.
- **OS adoption barrier:** Changing the memory model requires OS changes. OS vendors will not do it for a feature databases provide.
- **Optane failure:** The hardware that would make it efficient does not exist.

### 6. What is the strongest argument AGAINST investing years into it?

**Databases won.** Temporal data is a database feature. XTDB, SQL Server, MariaDB, Db2, and Oracle all ship it. The market has decided: temporal data belongs in databases, not in OS memory. TMA asks you to build an OS primitive for a problem that production databases already solve. You would spend years building something that XTDB already does, at a layer where it is slower and less useful. The Optane failure confirms it: the hardware ecosystem rejected persistent memory. TMA has no hardware, no demand, and no advantage over databases.

### 7. What evidence would prove the concept is not worth pursuing?

**Already exists:** XTDB v2 is production. SQL:2011 is standardized and shipped. Optane is discontinued. The evidence is in. TMA is not worth pursuing.

### Verdict: **ABANDON.** Databases solved temporal data. OS-level temporal memory is unnecessary and has no hardware foundation.

---

## BCI (Behavioral Contract Internet)

### 1. Why might this invention be unnecessary?

Because runtime API contracts already exist. UsedContract detects semantic breaking changes from consumer behavior. ABC enforces behavioral contracts for AI agents. Pact verifies consumer-driven contracts. OpenAPI drift detection enforces structural contracts in CI. The problem BCI claims to solve (APIs lack behavioral guarantees) is already addressed by these tools. BCI's "verifier network" is not a technology — it is a deployment model for existing technology.

### 2. What existing technology already achieves its objective?

- **UsedContract:** Runtime-derived API contracts from consumer behavior. Detects semantic breaks.
- **ABC (2026):** Behavioral contracts with ContractSpec DSL + AgentAssert runtime.
- **Pact:** Consumer-driven contract testing. Widely deployed.
- **OpenAPI drift detection:** CI enforcement of API contracts.
- **Glacier/IcePick:** Executable contracts + model-checking for APIs.

BCI's objective (checkable API behavior) is achieved by all five.

### 3. What fundamental assumptions might be incorrect?

**Assumption: API providers will publish behavioral contracts.** False. Providers publish schemas (OpenAPI) reluctantly. Behavioral contracts (preconditions, invariants, resource bounds) are harder to write and expose more liability. Providers will not publish them.

**Assumption: Contracts can be inferred accurately.** Daikon infers invariants, but inferred contracts are often spurious (true by coincidence, not by design). Spurious contracts are worse than none — they give false confidence.

**Assumption: A verifier network will emerge.** Who runs verifiers? Who pays? Why? The verifier network is a business model problem, not a technology. No one has solved it because there is no business case.

**Assumption: Runtime checking is affordable.** Checking contracts on every API call adds latency. For high-throughput APIs, this is unacceptable. Sampling helps but reduces coverage.

### 4. What technical obstacles could make it impractical?

- **Authoring burden:** Writing behavioral contracts is harder than writing schemas. Providers won't do it.
- **Inference accuracy:** Inferred contracts are spurious. Manual contracts are expensive.
- **Runtime overhead:** Checking every call is slow. Sampling is incomplete.
- **Trust in verifiers:** Who verifies the verifiers? Centralized verifiers are trusted; decentralized verifiers are Sybil-vulnerable.
- **Contract evolution:** Contracts change as APIs change. Versioning is unsolved.

### 5. What would prevent real-world adoption?

- **Provider reluctance:** Providers won't publish behavioral contracts (liability, effort).
- **No mandate:** Unlike TLS (browser-mandated), BCI has no forcing function.
- **Existing tools suffice:** UsedContract, Pact, and drift detection meet most needs.
- **Verifier network chicken-and-egg:** No verifiers without APIs; no APIs without verifiers.

### 6. What is the strongest argument AGAINST investing years into it?

**The technology exists; the business model doesn't.** UsedContract and ABC prove runtime contracts work. Pact proves contract testing is valuable. But no verifier network exists because no one will pay for it. BCI is not a technology invention — it is a platform business (verifier network) that requires providers to publish contracts (they won't) and verifiers to run checks (no one will pay). You would spend years building technology that already exists, to support a business model that has no customers.

### 7. What evidence would prove the concept is not worth pursuing?

**Already exists:** UsedContract and ABC ship the technology. No verifier network has emerged. The evidence is in. BCI is not worth pursuing.

### Verdict: **ABANDON.** Technology exists. Business model doesn't. Not a technology invention.

---

## CIP (Causal Internet Protocol)

### 1. Why might this invention be unnecessary?

Because causal consistency is provided at the application layer by production databases. MongoDB, CockroachDB, Cosmos DB, Spanner, and YugabyteDB all provide causal consistency. Application developers use these databases and get causal ordering without a network protocol. CIP solves a problem that databases already solved.

### 2. What existing technology already achieves its objective?

- **MongoDB:** Causal Consistency (since 3.6).
- **CockroachDB:** Serializable via HLC (achieves causal).
- **Cosmos DB:** Session consistency (default).
- **Spanner:** External consistency via TrueTime.
- **YugabyteDB:** Serializable via HLC.

CIP's objective (causal ordering) is achieved by all five. A network protocol is unnecessary.

### 3. What fundamental assumptions might be incorrect?

**Assumption: Causal ordering belongs in the network layer.** False. Causal ordering is a database consistency model. It belongs in databases, not in network protocols. The network layer is for packet delivery; the database layer is for consistency. CIP confuses layers.

**Assumption: A network protocol can be deployed.** False. IPv6 took 25+ years. BGPsec (2017) is "barely deployed." Protocol replacement requires both endpoints to upgrade. CIP faces impossible deployment barriers.

**Assumption: Applications need network-level causality.** False. Applications need database-level causality, which they get from databases. No application asks for causal ordering from the network.

### 4. What technical obstacles could make it impractical?

- **Deployment:** Requires both endpoints to speak CIP. Network effects make this impossible.
- **Overhead:** Vector clocks add bytes to every packet. At scale, this is significant.
- **Scalability:** Causality tracking in large/dynamic systems is hard (PC-broadcast helps but doesn't solve deployment).
- **Layer confusion:** Causal consistency is a database concern, not a network concern.

### 5. What would prevent real-world adoption?

- **Databases already provide it:** No application needs CIP when databases provide causal consistency.
- **Deployment barrier:** Protocol replacement is impossible (IPv6, BGPsec lessons).
- **No mandate:** No standards body will mandate CIP.
- **QUIC lesson:** Successful protocols are overlays (QUIC over UDP), not replacements. CIP as an overlay is just middleware — which exists.

### 6. What is the strongest argument AGAINST investing years into it?

**The application layer won.** CockroachDB, MongoDB, Spanner, and Cosmos DB provide causal consistency where it matters: in databases. Developers do not ask for causal ordering from the network; they ask for it from their database. CIP asks you to build a network protocol for a problem that production databases already solve. You would spend years building a protocol that cannot be deployed (IPv6 lesson) to solve a problem that databases already solved. The market has decided: causal consistency is a database feature.

### 7. What evidence would prove the concept is not worth pursuing?

**Already exists:** Six production databases provide causal consistency. BGPsec is barely deployed. IPv6 took 25 years. The evidence is in. CIP is not worth pursuing.

### Verdict: **ABANDON.** Application layer solved it. Network deployment is impossible.

---

## NKS (Negative Knowledge Store)

### 1. Why might this invention be unnecessary?

Because explicit negative knowledge already exists. WikiNegata stores 681M negative statements. OWL has negative property assertions. Peer-based inference generates negatives. The problem NKS claims to solve (databases cannot represent negative knowledge) is already addressed. NKS's "proof" angle is new but impractical.

### 2. What existing technology already achieves its objective?

- **WikiNegata:** 681M negative statements for Wikidata. Production system.
- **OWL:** Negative property assertions (W3C standard).
- **Peer-based inference:** Statistical generation of likely-correct negatives.
- **DBpedia:** Negated predicates (carrierNeverAvailable, etc.).

NKS's objective (represent negative knowledge) is achieved by all four.

### 3. What fundamental assumptions might be incorrect?

**Assumption: Negative knowledge needs cryptographic proofs.** False. WikiNegata's statistical negatives (likely-correct) are more useful than cryptographic proofs (which require completeness). Proving "X does not have Y" requires proving all Y-instances were checked — a universal quantification over an open domain. This is rarely provable.

**Assumption: The space of negatives is manageable.** The 1986 paper said it is "impractical due to the potentially huge amount." WikiNegata addressed this by storing only *salient* negatives (681M, not all possible). NKS with proofs would face the same explosion, plus proof costs.

**Assumption: Completeness can be proven.** Proving a list is complete requires trusting the list creator. Cryptographic proofs cannot prove completeness without a trusted source. NKS's proof angle collapses to "trust the attester" — which is just signatures, not proofs.

### 4. What technical obstacles could make it impractical?

- **Combinatorial explosion:** The space of possible negatives is near-infinite.
- **Completeness proofs:** Proving negatives requires proving completeness (hard/impossible).
- **Proof costs:** Cryptographic proofs for every negative are expensive.
- **Semantics:** Negatives are context-dependent and time-dependent. "X was not a member in 2020" ≠ "X was never a member."
- **Integration:** Negative knowledge must integrate with positive knowledge (contradictions, updates).

### 5. What would prevent real-world adoption?

- **WikiNegata suffices:** Statistical negatives meet most needs. Proofs are overkill.
- **Completeness barrier:** No one can prove completeness for open domains.
- **Cost:** Proofs for every negative are expensive.
- **No demand:** Applications use statistical negatives (WikiNegata) or ignore negatives (CWA).

### 6. What is the strongest argument AGAINST investing years into it?

**WikiNegata already solved it (practically).** 681M negative statements, peer-based inference, production system. The statistical approach works. NKS's proof approach requires completeness proofs that are fundamentally hard. You would spend years building cryptographic proofs for a problem that statistical inference already solves. The 1986 paper identified the explosion problem; WikiNegata solved it by storing only salient negatives. NKS adds proofs to a solved problem, making it harder, not better.

### 7. What evidence would prove the concept is not worth pursuing?

**Already exists:** WikiNegata (681M negatives), OWL negative assertions, peer inference. The evidence is in. NKS is not worth pursuing as a technology.

### Verdict: **ABANDON.** Negative knowledge exists. Proofs are impractical. Research curiosity only.

---

## Summary: Destroyed Concepts

| Concept | Verdict | Primary killer |
|---|---|---|
| PCDS | ABANDON | Patents + products + PCC failure |
| TMA | ABANDON | XTDB + SQL:2011 + Optane failure |
| BCI | ABANDON | UsedContract + ABC + no business model |
| CIP | ABANDON | App-layer databases + deployment impossibility |
| NKS | ABANDON | WikiNegata + completeness impossibility |

**0 of 5 survive.** The previous report's top 5 were existing technologies with new names. This red team corrects the record.

See `03-MISSING-BREAKTHROUGH.md` for where real gaps might be, and `04-CHALLENGER-HYPOTHESES.md` for 10 new candidates (9 of which also fail).
