# Red-team verification

No proposal survives as a demonstrated new category. Eight questions are answered for every candidate; physical realizability refers to the stated model rather than a hypothetical device. Evidence and classifications appear in [prior art](06_PRIOR_ART_INVESTIGATION.md.md).

## H1. Brownian computation

1. **Mechanism works?** thermal fluctuations and reversible transitions is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** stochastic transition models can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** Bennett reversible computing [S2].
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** Bennett reversible computing [S2]; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** physical engineering unproven. Software: software can simulate trajectories; no energy benefit follows.
8. **Falsifier?** compare measured total dissipation and error against conventional computing at matched throughput.

**Verdict:** no demonstrated new category. Main uncertainty: account for reset, error and timing overhead.

## H2. Distributed discrimination under correlated faults

1. **Mechanism works?** kinetic proofreading [S4] is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** conditional probabilities and stochastic transition networks can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** repetition, error-correcting codes, retransmission.
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** repetition, error-correcting codes, retransmission; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** abstract model feasible; advantage unproven. Software: model independent and correlated faults without deploying a protocol.
8. **Falsifier?** compare error versus total messages and work against repetition, coding and retransmission; failure to beat the matched baseline falsifies advantage.

**Verdict:** no demonstrated new category. Main uncertainty: independence, common-cause errors and costs.

## H3. Criticality-based load balancing

1. **Mechanism works?** sandpile threshold dynamics is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** threshold automata can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** self-organized criticality load-balancing research.
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** self-organized criticality load-balancing research; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** algorithmically feasible. Software: finite simulations feasible.
8. **Falsifier?** compare matched-load queueing policies and tail latency.

**Verdict:** no demonstrated new category. Main uncertainty: workload sensitivity and long-tail latency.

## H4. Reaction–diffusion information processing

1. **Mechanism works?** chemical pattern formation is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** coupled reaction–diffusion equations can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** reaction–diffusion processing.
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** reaction–diffusion processing; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** feasible as a model. Software: numerical simulations feasible.
8. **Falsifier?** compare with diffusion filters at matched compute.

**Verdict:** no demonstrated new category. Main uncertainty: parameter dependence and cost.

## H5. Quorum-sensing coordination

1. **Mechanism works?** microbial signal thresholds is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** production–decay and threshold dynamics can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** Wiedermann 2011 and synchronization research [S5].
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** Wiedermann 2011 and synchronization research [S5]; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** feasible as a model. Software: simulate finite agent models.
8. **Falsifier?** compare coordination under delay and loss against gossip and threshold baselines.

**Verdict:** no demonstrated new category. Main uncertainty: fault tolerance, latency and indistinguishability.

## H6. Stigmergic coordination

1. **Mechanism works?** environment-mediated animal communication is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** deposition–evaporation recurrence can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** ant colony optimization.
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** ant colony optimization; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** feasible. Software: existing algorithms can reproduce.
8. **Falsifier?** compare optimization quality and cost against existing ACO.

**Verdict:** no demonstrated new category. Main uncertainty: stagnation and adversarial traces.

## H7. Classical topological fault protection

1. **Mechanism works?** topological invariants is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** graphs, homology and coding theory can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** classical topological codes and TDA.
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** classical topological codes and TDA; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** model feasible; advantage unproven. Software: finite mathematical models are simulable.
8. **Falsifier?** compare logical failure versus overhead against classical error-correcting codes.

**Verdict:** no demonstrated new category. Main uncertainty: whether protection survives realistic faults and decoding costs.

## H8. Predictive coding

1. **Mechanism works?** proposed neural prediction-error processing is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** variational objective can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** Rao–Ballard and later predictive coding.
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** Rao–Ballard and later predictive coding; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** feasible. Software: existing software implements models.
8. **Falsifier?** compare inference with standard Bayesian baselines.

**Verdict:** no demonstrated new category. Main uncertainty: biological generality and model mismatch.

## H9. Chemical reaction network computation

1. **Mechanism works?** reaction kinetics is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** mass-action or stochastic CRN can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** DNA reaction circuits [S6].
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** DNA reaction circuits [S6]; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** software model feasible; physical scale limited. Software: simulate finite networks.
8. **Falsifier?** compare resource and error scaling with standard algorithms.

**Verdict:** no demonstrated new category. Main uncertainty: noise, crosstalk and idealization.

## H10. Soliton logic

1. **Mechanism works?** nonlinear wave collisions is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** nonlinear Schrödinger and Manakov equations can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** published theoretical soliton logic [S7].
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** published theoretical soliton logic [S7]; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** simulation feasible, physical device unproven. Software: finite numerical simulations.
8. **Falsifier?** compare end-to-end energy, error and latency to existing logic.

**Verdict:** no demonstrated new category. Main uncertainty: loss, cascadability, timing and readout.

## H11. Holographic encoding

1. **Mechanism works?** holographic duality is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** AdS/CFT models can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** holographic duality and quantum error-correction analogies [S8].
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** holographic duality and quantum error-correction analogies [S8]; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** no usable storage mechanism established. Software: toy models can be simulated.
8. **Falsifier?** demonstrate lossless encoding beating information-theoretic baselines under explicit constraints; failure rejects claim.

**Verdict:** no demonstrated new category. Main uncertainty: domain of duality, finite resources and decoding.

## H12. Hypercycle-inspired adaptive networks

1. **Mechanism works?** autocatalytic population dynamics is a genuine research principle; the proposed capability is not established by analogy.
2. **Mathematics valid?** coupled nonlinear rate equations can describe a specified model, but no proof of a comparative advantage is provided.
3. **Physical laws?** No violation asserted; software simulation does not supply physical performance.
4. **Equivalent work?** hypercycle theory and digital evolution.
5. **Measurable advantage?** Not demonstrated; define a matched resource and fault model.
6. **Existing reproduction?** hypercycle theory and digital evolution; existing baselines can reproduce at least the abstract behavior, subject to model scope.
7. **Realizable?** model feasible; beneficial architecture unproven. Software: bounded population models can be simulated.
8. **Falsifier?** compare bounded systems against standard replicator and adaptive network models.

**Verdict:** no demonstrated new category. Main uncertainty: parasites, stability and resource exhaustion.
