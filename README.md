# RandomDB

<img src="assets/randomdb-logo.webp" alt="RandomDB logo" width="240">

**Beyond Predictable Storage.**

**An AI Agents-First database exploring randomized storage, distributed reconstruction and next-generation data privacy.**

*Built for authorized intelligence. Designed to resist unauthorized reconstruction.*

## Vision

What if obtaining a complete copy of a storage node were not enough to recover the records stored by a database?

RandomDB is a research-first database project exploring whether randomized physical placement, fragmentation and independently controlled reconstruction can reduce the consequences of storage compromise. The long-term goal is machine-oriented, policy-controlled access to sensitive state without requiring every storage operator or agent to see complete records.

The original research question is whether storage layout itself can provide a useful security property beyond conventional encryption. Random placement alone is not encryption and does not guarantee confidentiality.

**Status: design and research only.** No database engine, security proof or benchmark exists yet. Do not store real secrets in experimental implementations.

## Proposed architecture

```mermaid
flowchart TD
    A[Authorized agent] --> P[Policy and operation gateway]
    P --> C[Controlled reconstruction or computation]
    C --> S1[Storage domain A]
    C --> S2[Storage domain B]
    C --> S3[Storage domain C]
    C --> M[Protected metadata and authority]
    C --> R[Minimal authorized result]
    R --> A
```

This is a candidate design, not an implemented service. The reconstruction component and authority are explicit trust boundaries.

## Research tracks

| Track | Purpose |
|---|---|
| Randomized placement | Measure what plain shuffling and fragmentation actually hide. |
| Distributed reconstruction | Test whether independent domains improve confidentiality under partial compromise. |
| Dynamic layout | Evaluate relocation, metadata leakage and operational costs. |
| Agent-native access | Return approved predicates or derived values rather than unrestricted records. |

An attacker with all reconstruction inputs and the public decoding algorithm can decode the data. A person with an agent's credentials can act as that agent. Agent-first refers to machine identities and restricted interfaces, not an absolute prohibition on human access.

## Potential applications

Agent memory, autonomous ERP workflows and distributed sensitive storage. For example, an authorized agent could check payment eligibility without receiving complete customer records. These applications are hypotheses pending validation.

## Project documents

- [ROADMAP.md](ROADMAP.md) — milestones and decision gates.
- [RESEARCH.md](RESEARCH.md) — mathematical limits, prior art and experiments.
- [THREAT_MODEL.md](THREAT_MODEL.md) — adversaries, assets and trust boundaries.
- [ARCHITECTURE.md](ARCHITECTURE.md) — candidate architecture and interfaces.

## Engineering principles

Public algorithms, explicit assumptions, reproducible experiments, honest negative results and independent review. Established cryptographic constructions will be comparison controls. If a candidate requires secret randomness, describe it as cryptographic even if it does not use a block cipher. Prefer a Rust reference engine only after the mathematical and experimental foundations justify it.

Public repository visibility does not by itself grant a software license. Licensing is to be decided by the project owner.
