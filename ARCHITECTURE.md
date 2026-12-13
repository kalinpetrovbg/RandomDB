# RandomDB candidate architecture

**Design proposal, not implementation.** Multiple storage candidates will be compared before choosing a production architecture.

## Layers

```mermaid
flowchart TD
    W[Machine workload] --> G[Identity and policy gateway]
    G --> O[Typed operation executor]
    O --> R[Reconstruction and computation boundary]
    R --> D1[Storage domain A]
    R --> D2[Storage domain B]
    R --> D3[Storage domain C]
    R --> M[Metadata and authority boundary]
    O --> A[Minimal audit events]
```

| Component | Responsibility |
|---|---|
| Identity and policy gateway | Authenticate workloads and authorize specific tenant-scoped operations. |
| Operation executor | Validate typed inputs, enforce result budgets and return approved outputs. |
| Reconstruction boundary | Obtain authorized inputs; reconstruct only when required. Trusted execution is an assumption, not a guarantee. |
| Layout manager | Allocate physical locations, track versions, relocate candidate fragments and coordinate commits. |
| Storage domains | Persist candidate fragments or shares under independently enforced access boundaries. |
| Metadata and authority | Protect reconstruction information, version state and policy. Document what compromise reveals. |
| Audit and recovery | Record non-sensitive operation metadata, verify commit consistency and support authorized restoration. |

## Candidate logical model

An opaque record ID identifies a tenant-scoped, typed value and version. The logical schema is independent of physical placement. Candidate fragments or shares are associated with a committed version by protected metadata.

Exact representation, fragment size, padding, threshold, map placement and integrity mechanism remain research variables. The initial prototype must compare plain and randomized layouts with established security controls rather than invent a new cipher.

## Operation flow

For a write, authenticate the workload, authorize the record and validate its type. Construct the selected experimental representation, persist it under the candidate's placement policy, and publish its committed version only when required persistence and integrity conditions hold. Define cleanup and recovery for interrupted writes.

For a read-like operation, authorize the exact operation, tenant and input. Obtain the committed version and required reconstruction inputs under the declared trust model. Execute the approved computation and return only the permitted result. Avoid persistent plaintext caches or logs. Transient memory exposure remains a separate risk.

For relocation, preserve a valid committed version until the replacement satisfies the commit protocol. Test snapshots taken before, during and after relocation. Never assume rearranging old plaintext removes disclosure.

## Proposed machine interface

This pseudocode illustrates a target interface, not a working Python library.

```python
result = db.evaluate(
    operation="invoice_eligibility",
    record_id="invoice-123",
    purpose="payment_validation",
)
# Example authorized response: {"eligible": True}
```

The operation is defined and authorized by policy, not arbitrary code supplied by an agent. Record retrieval and administrative recovery, if supported, require separately governed permissions. Repeated predicate queries can reveal secrets; constrain parameters, outputs, query volume and composition.

## Durability and recovery

Design versioned records, atomic publication and explicit acknowledgement rules. Define how to recover from missing domains, failed writes, inconsistent metadata and stale backups. A committed version must never mix fragments from incompatible versions. Integrity verification, rollback handling and availability require separate mechanisms and tests.

Backup and recovery must preserve independent trust boundaries. A single recovery bundle containing every secret input would invalidate a single-bundle confidentiality assumption.

## Implementation direction

Prefer Rust for a reference engine after the research gates. Candidate modules: logical records, layout, domain adapters, metadata, transaction/recovery, policy gateway and RandomBench. Start with a local synthetic-data harness. Separate processes and independent credentials are necessary for meaningful domain-compromise tests; multiple files on one disk are not independent trust domains.

Python and Node.js clients and an optional MCP interface follow the validated restricted API. Use reviewed cryptographic dependencies where needed; conventional authenticated transport and workload authentication are not excluded by the storage research question.

## Open decisions

Storage-only security definition, independent-domain model, metadata leakage, integrity primitive, query scope, recovery threshold, performance target and licensing are not finalized. Do not lock in a file format or public security guarantee before the research gates.

See [RESEARCH.md](RESEARCH.md), [THREAT_MODEL.md](THREAT_MODEL.md) and [ROADMAP.md](ROADMAP.md).
