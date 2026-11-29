# Fundamental sciences: scoped independent survey

This is a conceptual map, not an exhaustive review. References and limitations are in [sources](09_SOURCES_AND_REFERENCES.md.md). Equations describe models under stated conditions, not universal claims about nature.

## Physics
- **Thermodynamics and information physics:** logically irreversible erasure can have a minimum average heat cost of kBT ln 2 per unbiased bit for a specified isothermal cycle; non-equilibrium and correlated memory cases require more care. Experiments support the principle. Reversible computation does not make real computers automatically dissipation-free [S1–S2].
- **Statistical mechanics and complex physical systems:** coarse-graining, phase transitions, and renormalization explain universality for specific models; non-equilibrium systems need additional assumptions. Self-organized criticality is a model, not an explanation of every power law [S3].
- **Quantum mechanics and condensed matter:** entanglement, interference and topological phases are experimentally studied; fault tolerance depends on a noise model, decoding, and hardware. No-signalling prohibits using entanglement alone to send messages.
- **Electromagnetism and waves:** Maxwell equations describe classical fields; nonlinear media support localized structures. Soliton behavior depends on the governing equation and perturbations [S7].
- **Relativity and astronomy:** relativistic causality constrains signalling; holographic dualities connect specific gravitational and field-theoretic models. General applicability to our universe and ordinary storage is not established [S8].
- **Nonlinear dynamics and fluid dynamics:** bifurcation and chaos can constrain forecasting given finite precision. Three-dimensional Navier–Stokes global smoothness for arbitrary smooth initial data is open; this does not prevent useful finite-time modelling.

## Mathematics
- **Topology and geometry:** invariants and geometric structures encode different relationships; topological data analysis and error-correcting codes already exploit them. Topology alone does not guarantee error protection.
- **Information theory:** source and channel coding give quantitative bounds under specified source/channel models; they are not limited to memoryless channels. Algorithmic information includes uncomputable quantities.
- **Graph theory, dynamical systems, nonlinear mathematics:** graph algorithms describe interactions; nonlinear equations describe feedback and pattern formation. Complexity depends on a precisely defined problem and computational model; NP-completeness alone does not prove P ≠ NP.
- **Number theory:** arithmetic supports cryptography; general Diophantine solvability is undecidable, while many special cases are tractable.
- **Category theory and higher structures:** compositional languages can express algebraic and computational relationships; choosing a formalism does not by itself establish a computational or physical advantage. Whether a particular structure is useful is an open, problem-specific question.

## Biology
- **Communication and distributed systems:** cells communicate through chemical, electrical and mechanical signals. Density-dependent quorum sensing is an established family of mechanisms with digital and nanonetwork analogues [S5].
- **Information and molecular recognition:** chemical selectivity, proofreading, copying and repair interact; fidelity depends on system, conditions and stage. Kinetic proofreading trades resources and speed against discrimination under particular models [S4].
- **Evolution and self-organization:** heritable variation and selection produce adaptation without guaranteeing an optimum; interacting cells form patterns and collective behaviors. Models approximate different aspects, not all causal pathways.
- **Memory and error correction:** immune, epigenetic and neural memory use distinct mechanisms; molecular repair and redundancy have different failure modes.

## Chemistry and materials
- **Assembly and catalysis:** molecular binding drives assembly; catalysts change reaction rates, not equilibrium constants in an unchanged closed reaction system. Kinetic traps and errors matter.
- **Reaction networks and molecular computation:** chemical kinetics and strand displacement can implement logic; universality results depend on exact model assumptions and do not imply efficient physical implementations [S6].
- **Emergent materials:** collective interactions generate phase and transport properties; emergent behavior can sometimes be derived or simulated, although this may be computationally difficult.

## Other disciplines
- **Neuroscience:** predictive coding is an influential model, not settled proof that all brains minimize a particular objective. **Geophysics:** turbulence and faults are modelled statistically; precise earthquake prediction remains difficult. **Ecology:** resilience depends on disturbance and definitions, and regime-shift prediction is uncertain. Together these fields motivate questions about robustness and adaptation rather than a theorem about novel computing.
