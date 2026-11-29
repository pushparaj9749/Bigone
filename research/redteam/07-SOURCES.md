# Sources: Papers, Patents, RFCs, Repositories

**Purpose:** Evidence for the red-team verdicts. Every "abandon" and "existing" classification is supported by the sources below.

---

## PCDS Killers (Patents + Products + PCC Failure)

- **US12277109B1 — Self-validating digital records** — Patents "self-validating digital records" with "cryptographic proofs (e.g., zero knowledge)." https://patents.google.com/patent/US12277109
- **EP0772530B1 — Unalterable self-verifying articles (1994)** — Self-verifying data with checksums. https://patents.google.com/patent/EP0772530B1/en
- **US7051206B1 — Self-authentication of value documents** — Signed self-authenticating data. https://patents.google.com/patent/US7051206
- **US6170744B1 — Self-authenticating negotiable documents** — Hash-chained self-authenticating data. https://patents.google.com/patent/US6170744B1/en
- **US20230308272A1 — TPM-based data integrity** — TPM-signed checksums. https://patents.google.com/patent/US20230308272A1/en
- **XCiL** — Self-verifying files with Merkle proofs. https://www.xamineme.com/
- **Proof-Carrying Code failure analysis** — "Proofs 1000 times larger than code... impractical." https://users.encs.concordia.ca/~abdelw/papers/Elsevier-ProofCarryingCode.pdf
- **PCC (Necula, 1998)** — Original PCC paper; producer burden, TCB size. https://www.cs.cmu.edu/~rwh/students/necula.pdf
- **Oracle-Based PCC** — Proof size reduction to 12% of code (still overhead). https://people.eecs.berkeley.edu/~necula/Papers/oracle_popl01.pdf

## TMA Killers (Production DBs + Optane Failure)

- **XTDB v2** — Production bitemporal SQL. https://www.xtdb.com/blog/launching-xtdb-v2
- **Temporal Database overview** — SQL:2011 in SQL Server, MariaDB, Db2, Oracle, PostgreSQL 18. https://loglune.com/blog/temporal-database
- **US8713073B2 — Temporal data management** — Bitemporal canonical schemas. https://patents.google.com/patent/US8713073B2/en
- **SQLite Time Machine** — Time-travel debugging for databases. https://www.sitepoint.com/zero-dependency-sqlite-time-machine/
- **Optane discontinued (2022)** — Intel killed Optane; economics never closed. https://www.computer.org/csdl/magazine/co/2023/03/10058786/1Ldkg0GaQog
- **Persistent Memory deep dive** — Why PMEM failed; CXL comeback. https://systemdesignprimer.substack.com/p/persistent-memory-the-hardware-that

## BCI Killers (Runtime Contracts)

- **UsedContract (GitHub)** — Runtime-derived API contracts. https://github.com/nomadATdev/usedcontract
- **Agent Behavioral Contracts (ABC)** — ContractSpec + AgentAssert. https://arxiv.org/pdf/2602.22302
- **OpenAPI Drift Detection** — CI contract enforcement. https://github.com/Bruno2K/team-scrapbook/issues/40
- **Legacy API Contract Testing** — Behavioral contract testing guide. https://gsconsultingllc.com/insights/legacy-api-contract-testing-automation

## CIP Killers (App-Layer Causal Consistency)

- **Causal Consistency in Distributed Databases** — MongoDB, CockroachDB, Cosmos DB, Spanner. https://www.onenoughtone.com/learning-path/system-design-hld/learning/ordering-and-causality/3
- **Consistency Models Explained** — Spanner, CockroachDB, DynamoDB, MongoDB. https://iotdigitaltwinplm.com/consistency-models-explained-linearizability-vs-serializability-vs-sequential-causal-and-eventual-co/
- **PostgreSQL vs YugabyteDB vs CockroachDB** — HLC for causal ordering. https://iotdigitaltwinplm.com/postgresql-vs-yugabytedb-vs-cockroachdb-distributed-sql/
- **Checking Causal Consistency** — CausalC-Checker for CockroachDB. https://www.arxiv.org/pdf/2011.09753v3
- **BGPsec deployment failure** — "Barely deployed." https://quantumsequrity.com/blog/bgpsec-pqc

## NKS Killers (WikiNegata + OWL)

- **Negative Knowledge for Wikidata (WikiNegata)** — 681M negative statements. https://wikiworkshop.org/2021/papers/Wiki_Workshop_2021_paper_3.pdf
- **Completeness, Recall, and Negation (Survey)** — Explicit negations in KBs. https://arxiv.org/pdf/2305.05403
- **Enriching KBs with Negative Statements** — Peer-based inference. https://www.mpi-inf.mpg.de/fileadmin/inf/d5/research/negation_in_KBs/AKBC_NEGATION.pdf
- **Open World Assumption** — Unknown is not false; explicit negation methods. https://reliablecontext.com/articles/unknown-vs-false-open-world-systems
- **Negation in KBMS (1986)** — "Impractical due to huge amount." https://link.springer.com/chapter/10.1007/978-1-4612-4980-1_15

## Challenger Prior Art

- **Curry-Howard correspondence** — Programs are proofs (1958). https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence
- **Uncertain\<T\> (Bornholt, 2013)** — First-order type for uncertain data. https://www.microsoft.com/en-us/research/wp-content/uploads/2013/04/submit-tr.pdf
- **Uncertainty Programming (SciML)** — Pushforward uncertainties through programs. https://book.sciml.ai/notes/19-Uncertainty_Programming-Generalized_Uncertainty_Quantification/
- **BGPsec (RFC 8205)** — Proof-based routing for BGP. https://www.rfc-editor.org/info/rfc8205/
- **Tycoon (2004)** — Market-based resource allocation. https://arxiv.org/abs/cs/0404013
- **US20060122927A1 — Proportional share auctions** — Market scheduling patent. https://patents.google.com/patent/US20060122927
- **Category Theory for Programmers** — Functors, monads in Haskell. https://ai.dmi.unibas.ch/research/reading_group/milewski-2023-01-30.pdf
- **Kolmogorov Complexity** — K(x) uncomputable. https://arxiv.org/pdf/0809.2754
- **Stored Procedures** — Executable data (1980s). https://www.ibexpert.net/ibe/index.php?n=doc.storedprocedure
- **Stigmergy** — Coordination without consensus (1959). https://inferensys.com/glossary/multi-agent-system-orchestration/agent-swarm-intelligence/stigmergy
- **Stigmergy for Agents (2026)** — Pressure fields outperform message-passing. https://ravitcore.com/blog/living-agent-swarms-are-driving-the-autonomous-business-of-the-future

---

## Methodology Note

Prior-art searches used:
- Google Patents (self-validating, self-verifying, temporal, auction patents)
- arXiv (PCC, causal broadcast, ABC, Tycoon, Kolmogorov)
- GitHub (UsedContract, XCiL, ProofPack)
- RFCs (BGPsec 8205, BGP requirements 7353)
- Production documentation (XTDB, SQL:2011, CockroachDB, MongoDB)
- Failure analyses (PCC proof size, Optane discontinuation, BGPsec deployment)

**Classification rule:** If a patent, product, or production system covers the core capability, the concept is *Existing* or *Abandoned*, regardless of name novelty. If a failed predecessor (PCC, Optane, BGPsec) demonstrates impracticality, that is evidence against the concept.

**Honesty principle:** Absence of prior art was never claimed as novelty without searching patents, products, and failures. Every "novel" classification (C9 only) cites the closest theoretical prior art (epistemic logic) and explains why no computational system exists.
