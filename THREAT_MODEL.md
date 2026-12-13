# RandomDB threat model

**Status: proposed research specification.** No protection described here has been implemented or verified.

## Assets and trust boundaries

Sensitive record contents, record relationships, tenant identity, schema and cardinality, access patterns, reconstruction metadata, credentials, policy state, backups, journals and audit events. Availability and integrity are distinct from confidentiality.

Storage domains are independently administered only when the deployment actually enforces independence. Co-locating all shares and reconstruction metadata under one administrator is not independent protection. The gateway, reconstruction authority, identity provider and agent runtime have distinct compromise consequences.

The algorithm, file formats and protocol specifications are public. Security must not depend on keeping the implementation secret.

## Adversary scenarios

| ID | Adversary view or capability | Target / limitation |
|---|---|---|
| T1 | Offline copy of one storage domain, public code and schema | Primary confidentiality research target; specify allowed leakage. |
| T2 | Copies of multiple domains below a chosen threshold | Evaluate only for designs with a formal threshold property. |
| T3 | All storage domains and all reconstruction inputs | No general confidentiality promise; public decoding can recover data. |
| T4 | Repeated snapshots, observable reads/writes or timing | Separate access and linkage privacy target; layout randomization alone is insufficient. |
| T5 | Compromised authenticated agent | Limit scope and result exposure; authorized results can still be exfiltrated. |
| T6 | Malicious storage mutation, deletion or replay | Detect integrity failures or fail closed; availability may still be lost. |
| T7 | Compromised gateway or reconstruction runtime | Plaintext or derived results may be exposed; no initial guarantee. |
| T8 | Compromised backup, journal, metadata or audit system | Include in leakage analysis; never assume these are harmless. |

Attacker knowledge includes public algorithms, record schemas, value distributions, prior records and available snapshots.

## Security objectives

- **Confidentiality:** define the adversary's observable view and allowed leakage, including size, counts, timing and identifiers. State whether the goal is information-theoretic or computational.
- **Integrity:** detect unauthorized modification, substitution and replay before affected data is used. A malicious node may deny service; detection does not imply repair.
- **Authorization:** workload identity, tenant isolation, explicit allowed operations and revocation. Never trust a client merely because it claims to be an AI agent.
- **Minimal disclosure:** return only permitted results and account for inference across multiple queries.
- **Recoverability:** define acknowledged-write semantics, tolerated domain failures, restore procedure and recovery authority. Never lower confidentiality silently during recovery.

## Non-goals

No claim of absolute human unreadability, unhackability, protection against full compromise of all required secrets, or semantic truth of data. No guarantee against a malicious authorized recipient copying its permitted result. Physical side channels, live memory exposure and traffic analysis are outside the first static-snapshot experiment unless explicitly brought into scope.

## Data lifecycle

Test staging buffers, caches, temporary files, commit logs, replication, snapshots, backups, compaction, telemetry and deletion. Deleting a reference does not guarantee physical erasure from old media or backups. Document retention and restore assumptions, including how old versions affect the compromise model.

No real personal data, credentials or production secrets may be used in research fixtures.

## Acceptance

For T1 and any supported T2 threshold, define leakage and provide a formal argument appropriate to the construction. Exercise independent correctness and authorized recovery. Test tampering, access denial, cross-tenant isolation, replay and lifecycle behavior for each implemented feature. Publish limitations and negative results. Independent review is required before production security claims.

See [RESEARCH.md](RESEARCH.md) and [ARCHITECTURE.md](ARCHITECTURE.md).
