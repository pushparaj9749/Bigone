# Sources, References, Patents, and Research Papers

**Purpose:** Evidence for the findings in `01-FULL-RESEARCH-REPORT.md`. Every classification and score is supported by the sources below. URLs are included for verification.

---

## H1. Proof-Carrying Data Streams (PCDS)

- **Proof-Carrying Data (PCD)** — MIT DSpace. Formal definition of PCD: "proofs are attached to every message flowing through the system, and are mutually verified by the system's components." Constructions under standard cryptographic assumptions. https://dspace.mit.edu/handle/1721.1/61151
- **Proof-carrying data: Secure distributed computation with honest-but-curious adversaries** — Tromer et al. (BU). Full PCD paper with protocol compiler. https://cs-people.bu.edu/tromer/papers/pcd-nw.pdf
- **XCiL — Offline Cryptographic Integrity for Any Data** — Self-verifying file envelopes with chain of custody, offline verification. https://www.xamineme.com/
- **CESR Proof Signatures (IETF draft)** — Cryptographic proof attachments on self-addressing data (KERI). https://www.ietf.org/archive/id/draft-pfeairheller-cesr-proof-01.html
- **ProofPack (GitHub)** — Verifiable data exchange format with selective disclosure and blockchain attestation. https://github.com/zipwireapp/ProofPack

## H2. Temporal Memory Architecture (TMA)

- **Operating System Support for Persistent and Recoverable Computations (Grasshopper)** — ACM. Persistent objects as OS abstraction; containers replace address spaces and file systems. https://dl.acm.org/doi/pdf/10.1145/234215.234472
- **Operating System Support for Persistent and Recoverable Computations (St Andrews)** — Grasshopper paper (PDF). https://archive.cs.st-andrews.ac.uk/gh/pub/gh-15.pdf
- **MOD: Minimally Ordered Durable Datastructures** — ASPLOS 2020. Composable persistent data structures with structural sharing. https://pages.cs.wisc.edu/~swift/papers/asplos20-mod.pdf
- **MemOS: A Memory OS for AI System** — arXiv 2507.03724. Memory lifecycle management with "Time Machine" snapshots and rollbacks. https://arxiv.org/html/2507.03724v1
- **XChronos OS as a Temporal-operating Layer** — SSRN. Temporal-semantic operating layer for persistent systems. https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7517899

## H3. Causal Internet Protocol (CIP)

- **Verified Causal Broadcast with Liquid Haskell** — IFL 2022. Machine-checked causal broadcast; foundation for causally-consistent data stores. https://dl.acm.org/doi/pdf/10.1145/3587216.3587222
- **Verified Causal Broadcast with Liquid Haskell (PDF)** — UCSC. https://users.soe.ucsc.edu/~lkuper/papers/cbcast-lh-ifl22.pdf
- **Breaking the Scalability Barrier of Causal Broadcast** — arXiv 1805.05201. PC-broadcast with constant-size overhead for large/dynamic systems. https://arxiv.org/html/1805.05201

## H4. Behavioral Contract Internet (BCI)

- **Agent Behavioral Contracts (ABC)** — arXiv 2602.22302. Formal framework bringing Design-by-Contract to AI agents; ContractSpec DSL + AgentAssert runtime. https://arxiv.org/pdf/2602.22302
- **A Contract-Centered Architecture for Scalable Agentic Runtimes** — arXiv 2608.27086. Request-bound tickets, typed rejection, capability tokens. https://arxiv.org/pdf/2608.27086
- **Systematic API Testing Through Model Checking and Executable Contracts (IcePick/Glacier)** — arXiv 2604.08633. TLA+ model-checking + first-order logic contracts for API behavioral verification. https://arxiv.org/abs/2604.08633

## H5. Self-Verifying Software (SVS)

- **Software that Learns from its Own Failures** — Monperrus. Self-healing via specification mining and code synthesis; ClearView, GenProg. https://arxiv.org/pdf/1502.00821
- **Automatic Runtime Recovery via Error Handler Synthesis (Healer)** — LLM-assisted self-healing for runtime errors. https://www.researchgate.net/publication/307090526_Automatic_runtime_recovery_via_error_handler_synthesis
- **Generic and Automated Runtime Program Repair (GenProg)** — DTIC. Automated repair with dynamic invariant generation. https://apps.dtic.mil/sti/pdfs/ADA568179.pdf
- **Invariant-based Program Repair** — ResearchGate. Formal APR framework based on program invariants. https://www.researchgate.net/publication/379639272_Invariant-based_Program_Repair
- **Dynamic Code Repair** — Inferensys glossary. Runtime modification for self-healing systems. https://inferensys.com/glossary/recursive-error-correction/autonomous-debugging/dynamic-code-repair

## H6. Zero-Trust Computation Market (ZTCM)

- **TrueBit: A scalable verification solution for blockchains** — arXiv 1908.04756. Trustless outsourced computation via verification games. https://ar5iv.labs.arxiv.org/html/1908.04756
- **Blockchain-based Result Verification for Offchain Computations** — arXiv 2110.11090. ZK-proof-based verification of offchain computation. https://arxiv.org/pdf/2110.11090
- **Game-theoretic Analysis of Incentivized Verifiable Computation** — FC 2019. TrueBit/HB system analysis. https://fc19.ifca.ai/wtsc/GameTheoretic.pdf
- **VeriML: Enabling Integrity Assurances for ML** — arXiv 1909.06961. SNARK-based verifiable ML computation. https://arxiv.org/pdf/1909.06961
- **Proof-of-Useful Work Consensus for zk-SNARK Generation** — VUT. Decentralized zk-SNARK proof marketplace. http://excel.fit.vutbr.cz/submissions/2025/095/95.pdf

## H7. Semantic Communication Fabric (SCF)

- **Semantic Communication: Why 6G Will Transmit Meaning, Not Bits** — 5G6G Academy. DeepSC reference framework; 10–100× compression. https://www.5g6gacademy.com/learn/6g-semantic-communications
- **Closing the Semantic-Edge Gap: Tiny Language Models for 6G** — arXiv 2609.03747. DeepSC survey; BLEU > 0.9 at 0 dB SNR. https://arxiv.org/html/2609.03747
- **Semantic Communication for 6G Networks** — arXiv 2603.29293. SA-cGAN semantic adaptation. https://arxiv.org/html/2603.29293
- **Will 6G be Semantic Communications?** — arXiv 2401.01531. Multi-task learning for semantic + reconstruction. https://arxiv.org/pdf/2401.01531

## H8. Decentralized Verifiable Time (DVT)

- **Non-interactive Cryptographic Timestamping based on VDFs** — IACR ePrint 2019/197. UC-framework timestamping with VDFs. https://eprint.iacr.org/2019/197.pdf
- **Exploring Verifiable Continuous Sequencing with Delay Functions** — Ethereum Research. VDFs for decentralized sequencing. https://ethresear.ch/t/exploring-verifiable-continuous-sequencing-with-delay-functions/20362
- **PoVD: Efficient Consensus Protocol based on VDF** — arXiv 2609.21627. Proof-of-Verifiable-Delay consensus. https://arxiv.org/html/2609.21627v1
- **Distributed Timestamp Mechanism Based on VDF** — TechScience. Continuous VDFs for distributed timestamping. https://cdn.techscience.cn/ueditor/files/csse/TSP_CSSE-44-2/TSP_CSSE_30646/TSP_CSSE_30646.pdf

## H9. Programmable Protocol Synthesis (PPS)

- **Derivation of Network Reprogramming Protocol with Z3** — arXiv 1709.06604. SMT-based protocol synthesis from temporal-logic specifications. https://arxiv.org/html/1709.06604.pdf
- **Specification-Based Synthesis of Distributed Self-Stabilizing Protocols** — FORTE 2016. SMT-based synthesis from LTL specs. https://link.springer.com/chapter/10.1007/978-3-319-39570-8_9
- **Automated Synthesis of Distributed Self-Stabilizing Protocols** — arXiv 1509.05664. Self-, ideal-, and monotonic-stabilizing protocol synthesis. https://arxiv.org/html/1509.05664.pdf

## H10. Universal Data Provenance Graph (UDPG)

- **Provenance Data Model: W3C PROV & Graph Structure** — Inferensys glossary. W3C PROV entities/activities/agents; cryptographic hash chains. https://inferensys.com/glossary/algorithmic-trust-and-authority-signals/content-credentialing/provenance-data-model
- **Provenance & Audit Trails (Semantica)** — W3C PROV-O compliant provenance with SHA-256 checksums. https://docs.getsemantica.ai/guides/provenance/
- **What is W3C PROV?** — Inferensys glossary. PROV-DM, constraints, C2PA. https://inferensys.com/glossary/algorithmic-trust-and-authority-signals/data-provenance-verification/w3c-prov
- **Data Provenance at Scale** — Oracles.cloud. W3C PROV + Merkle trees for lineage. https://oracles.cloud/data-provenance-at-scale-architecting-lineage-and-audit-trai
- **Data Provenance vs Lineage vs Chain of Custody** — Lattix. Comparison of provenance, lineage, chain of custody; cryptographic strengthening. https://lattix.io/blog/data-provenance-lineage-chain-of-custody/

## H11. Reversible Computing Emulator (RCE)

- **Reversible Computing Playground (GitHub)** — Python toolkit for reversible logic, Landauer's principle, runtime profiling. https://github.com/Mart-SciecPyt/reversible-computing-playground/blob/main/README.md
- **Reversible Simulation of Irreversible Computation by Pebble Games** — arXiv quant-ph/9703009. Bennett's simulation optimality. https://arxiv.org/html/quant-ph/9703009
- **Can Reversing Computation Reduce Energy Consumption?** — Kenji.blog. Landauer, Bennett uncomputation, Toffoli/Fredkin gates. https://kenji.blog/en/p/reversible-computing-landauer-limit-quantum-gates-thermodynamics/
- **Reversible Computing: An Introduction** — Academia.edu. Landauer (1961), Bennett (1973). https://www.academia.edu/38726502/Reversible_Computing_An_Introduction
- **AI Researchers Explore Reversible Computing** — Hyper.ai. Landauer/Bennett history; MIT prototype chips. https://beta.hyper.ai/en/stories/1d4938f076d736e2833a441e81dea07e

## H12. Certified Robustness as a Service (CRaaS)

- **CROWN: Neural Network Robustness Certification (GitHub)** — Framework for certifying robustness with general activation functions. https://github.com/huanzhang12/CROWN-Robustness-Certification
- **Efficient Neural Network Robustness Certification with General Activation Functions** — NeurIPS 2018. CROWN paper. http://papers.nips.cc/paper/7742-efficient-neural-network-robustness-certification-with-general-activation-functions.pdf
- **verifyNetworkRobustness (MATLAB)** — MathWorks. CROWN, α-CROWN, α,β-CROWN implementation. https://www.mathworks.com/help/deeplearning/ref/verifynetworkrobustness.html

## H13. Deterministic Parallel Execution Fabric (DPEF)

- **Efficient System-Enforced Deterministic Parallelism (Determinator)** — OSDI 2010. Private workspace model; deterministic interprocess communication. https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Aviram.pdf
- **Efficient System-Enforced Deterministic Parallelism (CACM)** — ACM. https://cacm.acm.org/research/efficient-system-enforced-deterministic-parallelism/
- **DORADD: Deterministic Parallel Execution** — ACM 2025. Deterministic parallelism with no performance overhead; 2.5× throughput. https://dl.acm.org/doi/10.1145/3710848.3710872
- **DORADD (PDF)** — https://marioskogias.github.io/docs/doradd.pdf

## H14. Self-Describing Semantic Data (SDSD)

- **Hierarchical Data Formats — What is HDF5?** — NEON Science. HDF5 self-describing format with embedded metadata. https://www.neonscience.org/resources/learning-hub/tutorials/about-hdf5
- **The HDF5 Data Model and File Structure** — HDF Group. Self-describing storage model. https://support.hdfgroup.org/documentation/hdf5/latest/_h5_d_m__u_g.html
- **Hierarchical Data Formats (NCEAS)** — HDF5, netCDF self-describing formats. https://nceas.github.io/oss-lessons/spatial-data-gis-law/5-tues-intro-hierarchical-formats.html
- **Introduction to Hierarchical Data Format (HDF5)** — NEON Science (R). https://www.neonscience.org/resources/learning-hub/tutorials/introduction-hierarchical-data-format-hdf5-using-hdfview-and-r

## H15. Composable Security by Construction (CSBC)

- **Universally Composable Security: A New Paradigm** — Canetti (2001). UC framework; 3,600+ citations. https://www.semanticscholar.org/paper/Universally-composable-security:-a-new-paradigm-for-Canetti/44dc896ec1d1abf65a88a8f076515d26b54c6047
- **Universally Composable Security (ECCC)** — Canetti (2013). Full UC framework paper. https://eccc.weizmann.ac.il/report/2001/016/revision/4/download/
- **Universally Composable Security (JACM 2020)** — Canetti. https://scispace.com/papers/universally-composable-security-2mqnb91uii
- **Universally Composable Protocols with Relaxed Set-up** — Barak, Canetti, Pass (2004). https://www.semanticscholar.org/paper/Universally-composable-protocols-with-relaxed-Barak-Canetti/2865de7ce2f1263bfc3ddeb5cef1b983b0f65f09

## H16. Digital Immune System (DIS)

- **Artificial Immune Systems in Cybersecurity** — ACIG Journal (2023). Negative Selection Algorithm for IDS. https://www.acigjournal.com/Artificial-Immune-Systems-in-Local-and-Network-Cybersecurity-An-Overview-of-Intrusion,184306,0,2.html
- **Artificial Evolutionary Fuzzy LSTM Immune System** — Wiley (2021). AIS for malware detection. https://onlinelibrary.wiley.com/doi/10.1155/2021/3578695
- **Bio-Inspired AI in Cybersecurity** — Artificial Immune Systems. AIS algorithms (clonal selection, negative selection). https://www.artificial-immune-systems.org/bio-inspired-ai-in-transformation-of-cybersecurity-and-healthcare.html
- **Framework for Detecting Hardware Trojans Using AIS** — Springer (2022). AIS for hardware security. https://link.springer.com/chapter/10.1007/978-3-030-78841-4_12

## H17. Counterfactual Simulation Engine (CSE)

- **WhatIf: Interactive Exploration of LLM-Powered Social Simulations** — arXiv 2604.17615. Branching and comparison for policy reasoning. https://arxiv.org/html/2604.17615v1
- **WhatIf (PDF)** — https://arxiv.org/pdf/2604.17615
- **21csim: Monte Carlo Counterfactual Simulator (GitHub)** — DAG-based world simulation with what-if analysis. https://github.com/north-echo/21csim
- **OmniSim: Universal Counterfactual Simulation Engine (GitHub)** — MCTS-based counterfactual search. https://github.com/Deeven-Seru/omnisim
- **Causal DAG Analysis & Counterfactual Replay (GitHub PR)** — Pearl's do-calculus, time-travel replay. https://github.com/sanvidvaidya/enterprise-decision-intelligence-simulator/pull/1

## H18. Negative Knowledge Store (NKS)

- **Negation in Knowledge Base Management Systems** — Springer (1986). "Storage of negative information in knowledge bases is impractical due to the potentially huge amount." https://link.springer.com/chapter/10.1007/978-1-4612-4980-1_15
- **Closed-World Assumption** — Inferensys glossary. CWA vs OWA; negation as failure. https://inferensys.com/glossary/enterprise-knowledge-graphs/ontology-engineering/closed-world-assumption
- **Closed World Assumption (CWA)** — Inferensys glossary. CWA vs OWA comparison. https://inferensys.com/glossary/enterprise-knowledge-graphs/knowledge-graph-completion/closed-world-assumption-cwa
- **A Logic-Based Approach to Data Integration** — arXiv cs/0110032. CWA, Clark completion, negation in databases. https://arxiv.org/pdf/cs/0110032

## H19. Zero-Knowledge Identity Layer (ZKIL)

- **ZK Credentials: The End of Passwords & OAuth** — ChainScore Labs (2025). Polygon ID, zkPass, Worldcoin; 1M+ requests/month. https://www.chainscorelabs.com/en/blog/zero-knowledge-privacy-identity-and-compliance/zk-anonymous-credentials/the-future-of-authentication-no-passwords-no-profiles-just-proofs
- **Best zk Identity Wallets for Self-Sovereign Identity in 2026** — OnchainPassport. Polygon ID (5M+ users), Worldcoin (10M+), zkPass. https://onchainpassport.org/2026/02/12/best-zk-identity-wallets-for-self-sovereign-identity-in-2026
- **ZK-KYC: Proving You Are Verified Without Exposing Identity** — Mitosis University. Polygon ID, Sismo, zkPass. https://university.mitosis.org/zk-kyc-proving-you-are-verified-without-exposing-your-identity/
- **What is a Zero Knowledge Proof? 2026 Guide** — Skrumble. ZKPs for identity, personhood, selective disclosure. https://skrumble.com/learn/what-is-a-zero-knowledge-proof/
- **How Zero-Knowledge Proofs Enhance Privacy in Decentralized Identity** — OnchainPassport (2025). Selective disclosure via ZKPs. http://onchainpassport.org/2025/09/29/how-zero-knowledge-proofs-enhance-privacy-in-decentralized-identity-wallets-4

## H20. Functional Encryption Access Fabric (FEAF)

- **Inner-Product Functional Encryption with Fine-Grained Access Control** — IACR ePrint 2020/577. Pairing-based FE with monotone span programs. https://eprint.iacr.org/2020/577
- **Functional Encryption (Grokipedia)** — Overview of FE, ABE, applications. https://grokipedia.com/page/functional_encryption
- **SACfe: Secure Access Control in Functional Encryption** — IACR ePrint 2024/1031. Unbounded data, hidden attributes. https://eprint.iacr.org/2024/1031
- **Attribute-Based Functional Encryption on Lattices** — ResearchGate. Lattice-based ABE/FE. https://www.researchgate.net/publication/262165913_Attribute-Based_Functional_Encryption_on_Lattices
- **Inner-Product FE (FENTEC)** — https://fentec.eu/content/inner-product-functional-encryption-fine-grained-access-control

## Additional Directions

- **Self-Organizing Data Containers** — MIT CSAIL. Data that reorganizes for optimal access. https://dsail.csail.mit.edu/index.php/self-organizing-data-containers/
- **Foundations of Adaptive Data Structures** — BU. Database cracking, adaptive indexing. https://cs-people.bu.edu/mathan/publications/fnt23-athanassoulis.pdf
- **Self-Organizing Strategies for Column-store** — CWI. Adaptive segmentation and replication. https://openproceedings.org/2008/conf/edbt/IvanovaKN08.pdf
- **GraalVM: Polyglot Virtual Machine** — GraalVM docs. Universal VM for multiple languages. https://www.graalvm.org/22.2/docs/getting-started/
- **LLVM** — Grokipedia. Language-independent intermediate representation. https://grokipedia.com/page/LLVM
- **CrossTL: Universal Programming Language Translator** — ResearchGate (2025). Unified IR (CrossGL) for O(n) translation. https://www.researchgate.net/publication/395125307_CrossTL_A_Universal_Programming_Language_Translator_with_Unified_Intermediate_Representation
- **LOCO: Rethinking Objects for Network Memory** — arXiv 2503.19270. RDMA channel objects. https://arxiv.org/pdf/2503.19270v1
- **TH-DPMS: RDMA-enabled Distributed Persistent Memory** — ACM. Persistent DSM over RDMA. https://dl.acm.org/doi/fullHtml/10.1145/3412852
- **Smart Contract Templates** — arXiv 1608.00771. Ricardian contracts, prose/parameters/code. https://arxiv.org/pdf/1608.00771v2
- **Replication-Aware Placement in Edge-Cloud Continuum** — arXiv 2609.18932. Joint function/data placement. https://arxiv.org/html/2609.18932
- **EdgeFaaS: Function-based Framework for Edge Computing** — arXiv 2607.14489. Data locality for edge placement. https://arxiv.org/pdf/2607.14489
- **Quantum Advantage: Tensor Network Perspective** — arXiv 2603.18825. MPS/PEPS challenging quantum advantage claims. https://arxiv.org/html/2603.18825v2
- **Tensor Networks for Quantum Computing** — arXiv 2503.08626. TN methods for quantum simulation. https://arxiv.org/html/2503.08626v1

---

## Patents and Commercial Products Referenced

No specific patents were found that directly cover the 20 hypotheses as novel inventions. The relevant prior art is primarily academic papers, open-source projects, and standards (W3C PROV, C2PA, HDF5, UC framework). Commercial products referenced (TrueBit, Golem, Polygon ID, zkPass, Worldcoin, CROWN/α-CROWN, Determinator, DORADD, DeepSC, WhatIf, OmniSim) are documented via their papers and project pages above.

**Note on patent search:** A full patent search (USPTO, EPO) was not performed as part of this research. The classifications are based on academic papers, arXiv, open-source projects, and commercial products. A patent search would be required before filing any patent application. This report does not claim patentability.

---

## Research Methodology Note

Each hypothesis was verified by searching for:
1. Academic papers (Google Scholar, arXiv, ACM, IEEE).
2. Open-source projects (GitHub).
3. Commercial products and standards.
4. Research labs and their publications.

**Search terms** included the concept name, core technical terms, and known prior-art names (e.g., "proof-carrying data," "causal broadcast," "CROWN robustness," "Determinator deterministic parallelism").

**Classification rule:** If a working system or well-established research artifact implements the core capability, the concept is classified as *Existing technology*, regardless of whether the specific name is new. If all components exist but the combination does not, it is *New combination*. If no direct prior implementation was found after searching, it is *Novel research hypothesis*. No concept qualified as *Potentially unexplored* after verification — every hypothesis has a prior-art ancestor.

**Honesty principle:** Absence of search results was never treated as proof of novelty. Each classification cites the closest prior art, even when the prior art is partial.
