# Research hypotheses — twelve candidates

These are stress-test formulations, not novel inventions. Baselines must use matched resources and workloads. See [red team](07_RED_TEAM_VERIFICATION.md.md).

## H1. Brownian computation

1. **Capability:** potential low dissipation in a physical substrate, not a software energy claim.
2. **Scientific principle:** thermal fluctuations and reversible transitions.
3. **Mechanism:** biased random walk on computation states.
4. **Mathematics:** stochastic transition models.
5. **Related work:** Bennett reversible computing [S2].
6. **Difference claimed:** potential low dissipation in a physical substrate, not a software energy claim.
7. **Reproducibility by existing technology:** Bennett reversible computing [S2]; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** software can simulate trajectories; no energy benefit follows.
9. **Feasibility:** physical engineering unproven.
10. **Uncertainty:** account for reset, error and timing overhead.
11. **Falsifiable test (plan only):** compare measured total dissipation and error against conventional computing at matched throughput.
12. **Impact:** potential energy savings conditional on physical demonstration.

**Classification:** established scientific principle with new application. **Verdict:** no category-level survivor.

## H2. Distributed discrimination under correlated faults

1. **Capability:** a resource-accuracy question, not demonstrated superior error correction.
2. **Scientific principle:** kinetic proofreading [S4].
3. **Mechanism:** selective rejection in a staged verification process.
4. **Mathematics:** conditional probabilities and stochastic transition networks.
5. **Related work:** repetition, error-correcting codes, retransmission.
6. **Difference claimed:** a resource-accuracy question, not demonstrated superior error correction.
7. **Reproducibility by existing technology:** repetition, error-correcting codes, retransmission; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** model independent and correlated faults without deploying a protocol.
9. **Feasibility:** abstract model feasible; advantage unproven.
10. **Uncertainty:** independence, common-cause errors and costs.
11. **Falsifiable test (plan only):** compare error versus total messages and work against repetition, coding and retransmission; failure to beat the matched baseline falsifies advantage.
12. **Impact:** potential reliability benefits if a new trade-off is shown.

**Classification:** speculative scientific hypothesis. **Verdict:** no category-level survivor.

## H3. Criticality-based load balancing

1. **Capability:** no specific new advantage established.
2. **Scientific principle:** sandpile threshold dynamics.
3. **Mechanism:** jobs redistributed when local thresholds are exceeded.
4. **Mathematics:** threshold automata.
5. **Related work:** self-organized criticality load-balancing research.
6. **Difference claimed:** no specific new advantage established.
7. **Reproducibility by existing technology:** self-organized criticality load-balancing research; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** finite simulations feasible.
9. **Feasibility:** algorithmically feasible.
10. **Uncertainty:** workload sensitivity and long-tail latency.
11. **Falsifiable test (plan only):** compare matched-load queueing policies and tail latency.
12. **Impact:** possible operational efficiency, no new category shown.

**Classification:** established technology. **Verdict:** no category-level survivor.

## H4. Reaction–diffusion information processing

1. **Capability:** no distinct capability specified.
2. **Scientific principle:** chemical pattern formation.
3. **Mechanism:** diffusing activator and inhibitor transform an input field.
4. **Mathematics:** coupled reaction–diffusion equations.
5. **Related work:** reaction–diffusion processing.
6. **Difference claimed:** no distinct capability specified.
7. **Reproducibility by existing technology:** reaction–diffusion processing; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** numerical simulations feasible.
9. **Feasibility:** feasible as a model.
10. **Uncertainty:** parameter dependence and cost.
11. **Falsifiable test (plan only):** compare with diffusion filters at matched compute.
12. **Impact:** potential pattern processing only.

**Classification:** established technology. **Verdict:** no category-level survivor.

## H5. Quorum-sensing coordination

1. **Capability:** density-based signals differ from voting but have prior art.
2. **Scientific principle:** microbial signal thresholds.
3. **Mechanism:** agents react when a shared signal crosses a threshold.
4. **Mathematics:** production–decay and threshold dynamics.
5. **Related work:** Wiedermann 2011 and synchronization research [S5].
6. **Difference claimed:** density-based signals differ from voting but have prior art.
7. **Reproducibility by existing technology:** Wiedermann 2011 and synchronization research [S5]; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** simulate finite agent models.
9. **Feasibility:** feasible as a model.
10. **Uncertainty:** fault tolerance, latency and indistinguishability.
11. **Falsifiable test (plan only):** compare coordination under delay and loss against gossip and threshold baselines.
12. **Impact:** possible coordination trade-offs.

**Classification:** established technology. **Verdict:** no category-level survivor.

## H6. Stigmergic coordination

1. **Capability:** no distinct new primitive identified.
2. **Scientific principle:** environment-mediated animal communication.
3. **Mechanism:** agents deposit and respond to shared traces.
4. **Mathematics:** deposition–evaporation recurrence.
5. **Related work:** ant colony optimization.
6. **Difference claimed:** no distinct new primitive identified.
7. **Reproducibility by existing technology:** ant colony optimization; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** existing algorithms can reproduce.
9. **Feasibility:** feasible.
10. **Uncertainty:** stagnation and adversarial traces.
11. **Falsifiable test (plan only):** compare optimization quality and cost against existing ACO.
12. **Impact:** potential optimization benefit in specific tasks.

**Classification:** established technology. **Verdict:** no category-level survivor.

## H7. Classical topological fault protection

1. **Capability:** no explicit new encoder or noise model.
2. **Scientific principle:** topological invariants.
3. **Mechanism:** encode state in invariant and detect perturbations.
4. **Mathematics:** graphs, homology and coding theory.
5. **Related work:** classical topological codes and TDA.
6. **Difference claimed:** no explicit new encoder or noise model.
7. **Reproducibility by existing technology:** classical topological codes and TDA; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** finite mathematical models are simulable.
9. **Feasibility:** model feasible; advantage unproven.
10. **Uncertainty:** whether protection survives realistic faults and decoding costs.
11. **Falsifiable test (plan only):** compare logical failure versus overhead against classical error-correcting codes.
12. **Impact:** possible robustness if an advantage exists.

**Classification:** speculative scientific hypothesis. **Verdict:** no category-level survivor.

## H8. Predictive coding

1. **Capability:** no new capability specified.
2. **Scientific principle:** proposed neural prediction-error processing.
3. **Mechanism:** hierarchical inference updates latent variables.
4. **Mathematics:** variational objective.
5. **Related work:** Rao–Ballard and later predictive coding.
6. **Difference claimed:** no new capability specified.
7. **Reproducibility by existing technology:** Rao–Ballard and later predictive coding; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** existing software implements models.
9. **Feasibility:** feasible.
10. **Uncertainty:** biological generality and model mismatch.
11. **Falsifiable test (plan only):** compare inference with standard Bayesian baselines.
12. **Impact:** possible task-specific inference improvements.

**Classification:** established technology. **Verdict:** no category-level survivor.

## H9. Chemical reaction network computation

1. **Capability:** physical substrate differs, software advantage unshown.
2. **Scientific principle:** reaction kinetics.
3. **Mechanism:** concentrations and reactions encode state.
4. **Mathematics:** mass-action or stochastic CRN.
5. **Related work:** DNA reaction circuits [S6].
6. **Difference claimed:** physical substrate differs, software advantage unshown.
7. **Reproducibility by existing technology:** DNA reaction circuits [S6]; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** simulate finite networks.
9. **Feasibility:** software model feasible; physical scale limited.
10. **Uncertainty:** noise, crosstalk and idealization.
11. **Falsifiable test (plan only):** compare resource and error scaling with standard algorithms.
12. **Impact:** possible in situ molecular processing, hardware-dependent.

**Classification:** established technology. **Verdict:** no category-level survivor.

## H10. Soliton logic

1. **Capability:** no new gate or resource benefit identified.
2. **Scientific principle:** nonlinear wave collisions.
3. **Mechanism:** pulse states interact to implement gates.
4. **Mathematics:** nonlinear Schrödinger and Manakov equations.
5. **Related work:** published theoretical soliton logic [S7].
6. **Difference claimed:** no new gate or resource benefit identified.
7. **Reproducibility by existing technology:** published theoretical soliton logic [S7]; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** finite numerical simulations.
9. **Feasibility:** simulation feasible, physical device unproven.
10. **Uncertainty:** loss, cascadability, timing and readout.
11. **Falsifiable test (plan only):** compare end-to-end energy, error and latency to existing logic.
12. **Impact:** conditional optical processing potential, hardware-dependent.

**Classification:** established technology. **Verdict:** no category-level survivor.

## H11. Holographic encoding

1. **Capability:** no specified mapping for ordinary digital storage.
2. **Scientific principle:** holographic duality.
3. **Mechanism:** hypothetical bulk–boundary information mapping.
4. **Mathematics:** AdS/CFT models.
5. **Related work:** holographic duality and quantum error-correction analogies [S8].
6. **Difference claimed:** no specified mapping for ordinary digital storage.
7. **Reproducibility by existing technology:** holographic duality and quantum error-correction analogies [S8]; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** toy models can be simulated.
9. **Feasibility:** no usable storage mechanism established.
10. **Uncertainty:** domain of duality, finite resources and decoding.
11. **Falsifiable test (plan only):** demonstrate lossless encoding beating information-theoretic baselines under explicit constraints; failure rejects claim.
12. **Impact:** impact unknown; no basis for a storage promise.

**Classification:** speculative scientific hypothesis. **Verdict:** no category-level survivor.

## H12. Hypercycle-inspired adaptive networks

1. **Capability:** no distinct performance claim or mechanism.
2. **Scientific principle:** autocatalytic population dynamics.
3. **Mechanism:** modules modulate one another in a cyclic network.
4. **Mathematics:** coupled nonlinear rate equations.
5. **Related work:** hypercycle theory and digital evolution.
6. **Difference claimed:** no distinct performance claim or mechanism.
7. **Reproducibility by existing technology:** hypercycle theory and digital evolution; a distinct advantage has not been demonstrated.
8. **Software-only accessibility:** bounded population models can be simulated.
9. **Feasibility:** model feasible; beneficial architecture unproven.
10. **Uncertainty:** parasites, stability and resource exhaustion.
11. **Falsifiable test (plan only):** compare bounded systems against standard replicator and adaptive network models.
12. **Impact:** unknown without a demonstrated capability.

**Classification:** existing scientific principle with new application. **Verdict:** no category-level survivor.
