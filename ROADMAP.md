# RandomDB roadmap

**Research before implementation. Evidence before security claims.**

All steps are planned. The goal is measurable security or operational value in randomized storage and distributed reconstruction, not an unsupported replacement for cryptography.

| Phase | Steps | Status |
|---|---|---|
| 0 — Foundations | R01–R03 | Next |
| 1 — Experimental storage | R04–R06 | Planned |
| 2 — Security validation | R07–R09 | Gated |
| 3 — Agent-native access | R10–R12 | Gated |
| 4 — Database engineering | R13–R15 | Gated |
| 5 — Release | R16–R17 | Gated |

## Phase 0 — Foundations

| Step | Deliverable | Acceptance check |
|---|---|---|
| R01 | Formal threat model | Specify secret, adversary view, leakage, trust assumptions, correctness and availability. Distinguish single-domain, all-storage and runtime compromise. |
| R02 | Prior art and impossibility analysis | Compare permutations, fragmentation, secret sharing, ORAM and encryption. Explain the public-decoder limit. Demonstrate at least one failure of naive placement. |
| R03 | Reproducible harness | Generate synthetic records with known distributions, define adversary knowledge and publish seeded tests, metrics and acceptance thresholds before measurement. |

**Gate G0:** Do not build a production-style engine until a meaningful target property and falsifiable hypotheses have been specified.

## Phase 1 — Experimental storage

| Step | Deliverable | Acceptance check |
|---|---|---|
| R04 | Plain, shuffled and fragmented reference layouts | Round-trip every test record; quantify direct content leakage, association leakage, metadata and recovery cost. |
| R05 | Independent reconstruction domains | Implement a research-only candidate using separate domains. Compare with established threshold sharing and authenticated encryption controls; document all retained secret state. |
| R06 | Dynamic random placement | Test multiple snapshots, relocations and interrupted moves. Quantify write amplification, observable access patterns, map leakage and recovery cost. |

**Gate G1:** Reject layouts that fail their claimed security definition. Publish negative results.

## Phase 2 — Security validation

| Step | Deliverable | Acceptance check |
|---|---|---|
| R07 | RandomBench v1 | Compare candidates and controls using identical data, compromise assumptions and durability targets. Publish raw measurements and uncertainty. |
| R08 | Integrity and lifecycle analysis | Analyze tampering, replay, rollback, corruption, backups, logs, deletion, key/share rotation and failure-domain independence. |
| R09 | Independent security review | Obtain external review of formal assumptions, proofs where applicable, implementation and attack experiments. Record unresolved findings. |

**Gate G2:** Advance only if a candidate provides a defensible property under a useful threat model and a measurable benefit over an appropriate baseline, or a compelling combination of protection and operational cost. Empirical attack failure is not proof.

## Phase 3 — Agent-native access

| Step | Deliverable | Acceptance check |
|---|---|---|
| R10 | Workload identity and policy gateway | Deny unauthorized and cross-tenant operations, bind each request to a workload and purpose, and keep audit records free of raw sensitive payloads. |
| R11 | Minimal-result API | Support a fixed set of typed predicates and approved derived results. Test repeated-query leakage, quotas, revocation and denial behavior. |
| R12 | ERP agent pilot | Use synthetic records to evaluate an eligibility or payment-limit workflow. Compare raw-data exposure, correctness, latency and policy complexity against a conventional restricted API. |

**Gate G3:** Demonstrate application advantage; lack of a human-readable console is not a security property.

## Phase 4 — Database engineering

| Step | Deliverable | Acceptance check |
|---|---|---|
| R13 | Rust reference engine | Implement only the validated design. Specify versioned formats, concurrency, integrity, atomic commits and recovery. Verify against an independent model. |
| R14 | Capacity and recovery | Measure throughput, p50/p95/p99 latency, CPU, peak memory, storage/network amplification and recovery time. Test process crashes, domain loss and restore. |
| R15 | Python/Node.js and optional MCP clients | Expose restricted operations with explicit errors, authentication and encrypted transport. Test isolation, input validation and compatibility. |

## Phase 5 — Release

| Step | Deliverable | Acceptance check |
|---|---|---|
| R16 | Independent assessment and release candidate | Resolve release-blocking findings, publish known limitations, dependency policy, operational guidance and backup/restore procedure. |
| R17 | Public versioned release | Rehearse installation and recovery on a clean environment. Make only claims supported by the published model and evidence. |

## RandomBench targets

Test 10,000, 100,000 and 1 million synthetic records with structured, low-entropy and high-entropy fields. Include one-time and repeated snapshots and partial-domain compromise. Scale only when justified by initial results.

Record direct field exposure, reconstruction success, record-linkage accuracy, membership inference, metadata and access leakage, storage overhead, throughput, latency, CPU and recovery cost. Compare ordinary storage, shuffled layouts, authenticated encrypted storage and threshold-sharing controls under matched assumptions. Evaluate ORAM separately when access-pattern hiding is a stated goal.

Freeze numerical performance and acceptable leakage thresholds in R03 before timing. A security claim requires a formal argument for the defined property; measured attacks can falsify but cannot establish it on their own.

## Next action

R01 — refine [THREAT_MODEL.md](THREAT_MODEL.md) into a precise experiment-specific specification, then follow [RESEARCH.md](RESEARCH.md).
