# RandomDB research agenda

## Research question

Can randomized physical organization and independent reconstruction authorities provide useful compromise containment, with an acceptable operational cost and an agent-oriented interface?

The strong hypothesis — confidentiality from random placement alone without secret state or inaccessible information — is not assumed to be possible.

## Formal starting point

Let M be a logical dataset, R the random choices, S the persisted representation, and A any reconstruction information or external authority state. Let Decode be a public algorithm.

Correctness requires Decode(S, A) = M for supported inputs, except for explicitly specified failure probability.

If an attacker obtains all inputs required by Decode and can execute it, authorized decoding is available to the attacker too. The fact that a representation looks random does not change this.

For an adversary view V, a candidate may seek information-theoretic confidentiality (V is independent of M conditioned on explicitly allowed leakage L(M)), or computational confidentiality (no efficient adversary can distinguish views of two allowed datasets with equal leakage, except with negligible advantage under stated assumptions). Declare the guarantee per candidate. Neither follows from a large permutation count.

## Why simple permutations are insufficient

A permutation preserves the multiset of stored elements. If those elements are plaintext values, their frequencies and content remain visible. Fragmentation may remove direct ordering yet preserve recognizable structure and partial information. A public or stolen reconstruction map restores the intended layout.

A hidden map is secret state, not a free security property. An inaccessible storage domain is a trust assumption. Randomness that conceals content through secret masks or shares is cryptographic in nature. Measure layout-only designs as negative controls.

## Prior art and controls

| Area | Relevance |
|---|---|
| Threshold secret sharing | Separates reconstructable information across shares; confidentiality depends on threshold and randomness assumptions. |
| Oblivious RAM | Addresses leakage through observed access patterns, not just stored bytes. |
| Authenticated encryption | Mature confidentiality and integrity baseline with separately controlled keys. |
| Zero trust / workload identity | Per-request authorization rather than trusting network location or agent labels. |
| Privacy-preserving computation | May allow narrowly defined results without revealing inputs to a requesting agent; evaluate separately from storage layout. |

Starting references:

- Adi Shamir, [How to Share a Secret (1979)](https://doi.org/10.1145/359168.359176).
- Stefanov et al., [Path ORAM: An Extremely Simple Oblivious RAM Protocol](https://arxiv.org/abs/1202.5150).
- NIST, [SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final).

No novelty claim is made. A fuller literature review must examine related systems and patents before claiming a new security construction.

## Candidate experiments

| ID | Candidate | Hypothesis |
|---|---|---|
| E0 | Plain record storage | Establish visible content and associations. |
| E1 | Random record placement | Ordering may be obscured; plaintext content remains exposed. |
| E2 | Random fragment placement | Some associations may become harder to infer; content leakage remains a concern. |
| E3 | Independent reconstruction domains | Partial compromise may reveal less if missing information is genuinely unavailable. |
| E4 | Dynamic relocation | May change observable linkage across snapshots; relocation alone does not establish access privacy. |
| C1 | Authenticated encryption | Mature baseline under explicit key separation and nonce-management assumptions. |
| C2 | Established threshold sharing | Reference for confidentiality against fewer than the reconstruction threshold. |

Start with synthetic data only. Keep public test seeds separate from production-grade randomness: reproducible layout experiments are not a source of secret entropy.

## RandomBench methodology

Use matched datasets, public schemas, realistic side information and enumerated attacker views. Include single snapshots, successive snapshots, metadata and correlated values. Compare content disclosure and record association separately.

Publish candidate specifications, independent correctness oracle, parameters, raw results, uncertainty and resource costs. Record what happens when reconstruction metadata is compromised. Match trust and durability assumptions across systems; label differences that cannot be matched.

Test exact recovery of authorized outputs, leakage of fields and membership, association accuracy, access-pattern distinguishability where applicable, and data loss or corruption under failures. Establish leakage bounds and performance targets before evaluating candidates. No failed attack proves security.

## Success and falsification

A promising result must identify a precisely stated property, a credible deployment threat model and a measurable benefit against established controls. Benefits could involve smaller exposed trust domains, lower operational cost, or less sensitive information entering agent context.

If layout-only candidates fail, publish the result. If known cryptographic primitives are required, use reviewed implementations and identify the contribution as database architecture or agent policy rather than new cryptography. If no meaningful advantage remains, stop or narrow the project.

See [THREAT_MODEL.md](THREAT_MODEL.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [ROADMAP.md](ROADMAP.md).
