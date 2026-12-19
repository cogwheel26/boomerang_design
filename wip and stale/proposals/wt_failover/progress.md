# WT failover proposal record

The selected profile is `boomerang-wt-2`. It uses synchronous private replication to
the designated backup, permanent trusted source fencing, durable replacement
identity installation, exact mystery preservation and ordinary SAR receipt gates.
WT switches use a deterministic common round and preserve prepared evidence.
SPEC adoption and device deployment remain separate work.

## Proposal selection

| Decision | Reason |
| --- | --- |
| Scope a switch by setup, predecessor head and round | Peers that review different candidates or receive different intent collections can recover in the same round. Five NONE reports permit ABORT without candidate cooperation. A complete prepared proof carries its exact value forward. |
| Recover the protected terminal replica | An authentic ping checkpoint establishes past state. The same checkpoint can precede different rescue duties, consent changes or votes. A conservative recovery draw can protect remaining delay but cannot recover those later records. The replica preserves the original mystery and counter and fences further source updates. |
| Retain ordinary recipient-specific pongs | The replica retains the source's own state and exact outputs. A self-inclusive pong and detached checkpoint would change the withdrawal wire format without establishing currentness. |
| Commit activation offline before distribution | The user reviews the exact replica tail and answers the independent duress challenge through ST. Boomletwo commits the certificate and ordinary SAR delivery gate before the user connects it to Niso. |

The selected backup mode requires both devices for source transitions and
reserves 573,584 bytes per device before immutable keys, working memory and
physical write overhead. A peer that signs a backup skip uses local durable
writes. The checkpoint draft allowed a disconnected backup during source work,
with unresolved current-state recovery.

## Deliverables

| Deliverable | Files |
| --- | --- |
| Lifecycle, import, activation and one-time backup eligibility | [Setup import](boomlet_rollover.md#setup-import), [activation and installation](boomlet_rollover.md#activation-and-installation) |
| WT authority, recovery and phase continuation | [WT proposal](README.md), diagrams 01 through 08 |
| Current-state recovery and preserved security duties | [Replication and recovery](boomlet_rollover.md), [sequence](09_boomlet_rollover_diagram.puml) |
| Exact private image, contexts, bounds and outputs | [Replica contract](replica_contract.md) |
| WT records and canonical examples | [Wire contract](wire_contract.md), [catalog](wire_catalog.json), [fixtures](canonical_vectors.json) |
| Safety argument and executable checks | [Recovery argument](boomlet_rollover_model.md), [model](security_model.md), [verification](security_verification.md) |
| Findings, adoption integration and limits | [Issues](security_issues.md), [requirements](security_requirements.md), [resources](resource_limits.md) |

## Completed design decisions

- [x] One designated normal-key-authorized import; durable reservation and original receipts.
- [x] Exact state and output barrier before every accepted source transition.
- [x] Current-tail ST review, independent duress response, permanent fencing and saved certificate.
- [x] Durable recipient identity installation, logical peer counting and historical-key evidence paths.
- [x] Original mystery, progress, consent, pending input, WT votes, signing disposition and fragments preserved.
- [x] Exact terminal-duty discharge and fresh ordinary activation receipt, including reached and IDLE cases.
- [x] Common WT round, split-proposal cancellation, prepared-proof recovery and monotonic round advancement.
- [x] Schemas, domains, frame padding, cell inventory, storage and endurance admission selected.
- [x] One activation per setup; replenishment through fresh setup and rollover with old-output exposure retained.
- [x] Run bounded checks, malformed fixtures and negative controls.

## Evidence and deployment boundary

The executed checks cover decision safety, split proposals, import reservation,
replica ordering, source fencing, activation gates, canonical examples, malformed
inputs and byte arithmetic. Fourteen deliberately weakened variants produce
counterexamples. Exact counts and limits are in the verification report.

The base chain-observation defect remains explicit; agreement by colluding
observers cannot establish real block progress. Device firmware, cryptographic
interoperability, physical rollback resistance, storage wear and timing equality
still require independent deployment evidence. No production approval is claimed.

## Evidence fingerprints

SHA-256 values pin the reviewed bytes. The bundle hashes sorted repository-relative
paths, a zero byte, file contents and another zero byte for each proposal file
except progress.md.

| Artifact | SHA-256 |
| --- | --- |
| Reference SPEC | `4f5653d65634de4c8a17a382218a5b9d98ad16254b139d6e37b326f2a65dd6a8` |
| Executed Python block | `4b55567771ac280b1132593274eeda5125f903a3963723381ebc82eaef508e28` |
| Wire catalog | `96c5dcff48bc456d024ff725f4ec4afa6713bf03882348b80627bda5ec700f01` |
| Canonical fixtures | `33dc193e9a0dbc973e3471d642f3527b80a96bb4f84f7bd1a0754fb1d9dd8688` |
| Proposal bundle excluding progress.md | `7651b9b2945231028de8bc0517671416e3dce6d159246daf86f3bebc7a2e2483` |
