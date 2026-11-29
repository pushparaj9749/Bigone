# Most important finding: biological analogies do not transfer their guarantees automatically

The significant finding of this investigation is a **methodological constraint, not a newly discovered law or invention**: before claiming an advantage from nature, specify the model, physical resources, failure assumptions and matched baseline. A natural mechanism can inspire a valid research question without implying that its quantitative behavior carries over to software.

## Kinetic proofreading illustrates the gap

Hopfield's kinetic proofreading describes driven reaction networks that can discriminate substrates more accurately than a corresponding equilibrium scheme. In a particular idealized energetic-discrimination regime, a minimum error ratio can approach the square of the equilibrium value. This is **not** a universal rule that every extra stage squares the previous error, nor a guarantee of linear energy cost. Speed, leakage, reaction rates and dissipation all matter. See [Hopfield](https://garcialab.berkeley.edu/courses/papers/Hopfield1974.pdf) and [trade-off analysis](https://arxiv.org/html/1504.02494).

Consider an illustrative digital channel: transmitting a bit twice through independent symmetric bit-flip channels with probability p and accepting only matching copies gives undetected error probability **p² per attempt**, and conditional error among accepted attempts **p² / ((1-p)²+p²)**. This assumes independent flips and an error-free comparison. Correlated failures invalidate the p² conclusion; retries, bandwidth, comparison and latency must be counted. Repetition, detection and retransmission are established techniques, so this is not evidence of a new distributed protocol. A majority vote of three independent copies also has error 3p²−2p³, disproving the assertion that replication yields only linear improvement.

## What would change the conclusion?

A precise protocol and fault model would need to yield a demonstrably better accuracy–latency–resource frontier than repetition, conventional codes and retransmission, including correlated errors and all overhead. Such a comparison is a research plan, not evidence that the result exists. Prior-art coverage, including patents and software, remains incomplete.

This insight does **not** imply nature cannot inspire a new category, nor that a category must exceed Turing computability. It is a guardrail against mistaking a suggestive analogy for a verified capability.
