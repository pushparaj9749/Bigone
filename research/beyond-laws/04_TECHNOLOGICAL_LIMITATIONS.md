# Technological limitations and their scope

| Problem | Classification | Scope and possible response |
|---|---|---|
| Energy per operation | Physical bound plus engineering | Landauer applies to specified erasure, not all operations; real overhead and speed matter [S1–S2]. |
| Distributed agreement | Mathematical, model-dependent | FLP concerns deterministic consensus in an asynchronous model with even one possible crash; randomization or timing assumptions change guarantees. |
| Noisy communication | Mathematical/physical for a given channel | Shannon bounds depend on the channel; coding, retransmission and added resources change the operating point. |
| Prediction of chaotic systems | Mathematical/physical in specific regimes | Finite precision and positive Lyapunov exponents limit trajectory horizons; statistical prediction can remain useful. |
| General program verification | Mathematical | General semantic properties can be undecidable; restricted languages and proof systems still verify many useful systems. |
| Scaling | Mathematical plus engineering | Complexity lower bounds apply only when proven for an explicit model. P versus NP remains open. |
| Information loss | Physical and mathematical | Recovery is impossible without sufficient retained information; noise and erasure are distinct. |
| Complex-system modelling | Engineering and mathematical | Limited data, model error and computational cost hinder prediction; emergence is not generally impossible to derive. |
| Uncertainty representation | Engineering and research | Probability, Bayesian models, epistemic logic and imprecise probabilities are existing frameworks; unknown model misspecification remains difficult. |
| Irreversible processing | Physical | Entropy balance for system plus environment constrains processes; open systems can export entropy. |

None of these labels asserts a universal impossibility beyond the relevant assumptions. A new category could be valuable without exceeding Turing computability.
