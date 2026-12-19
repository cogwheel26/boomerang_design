# Proposed security-model integration

These controls accompany `WT_FAILOVER_V2` and designated Boomletwo activation.
Adoption requires coordinated SPEC, ADR, source-diagram, contract, glossary and
threat-model changes. This proposal supplies no control to the accepted threat
model before adoption.

AR-82 through AR-89, R-29 through R-32 and T-FAILOVER-01 through T-FAILOVER-08
retain their proposed integration IDs. R-29 covers lost rescue obligations or
recovery artifacts; R-30 conflicting authority or decisions; R-31 stale WT
authority and replay; R-32 resource exhaustion. Existing IDs keep their base scopes.

## Architecture and protocol controls

One certified head grants WT authority. The deterministic setup/head/round scope
is independent of signed intent content. Five PREPARE and five COMMIT votes decide
a reviewed activation or cancellation, with higher promises and retained prepared
proofs for recovery. A candidate route supplies no active WT authority.

A backed source records every accepted transition and exact output in its
designated Boomletwo. Trusted ST activation permanently fences further source
updates, preserves the terminal journal and independently records duress. The
nested source and target signatures authorize one successor for the same peer
position. Recipients durably install it and count the logical peer once.

The replica preserves exact rescue duties, current consent, original mystery,
progress, voting history, fragments and budgets. The historical source duty and
fresh target placeholder each require their own exact SAR receipt. Pending
ordinary ST input is retained separately from activation input. A lost answer
blocks its dependent operation. Unfinished signing uses fresh nonces; fragments
remain until permanent setup retirement.

| ID | Required protocol behavior | Security consequence if omitted | Status in proposal |
| --- | --- | --- | --- |
| AR-82 | Preserve one logical peer's complete journal and output history across permanent source fencing and replacement; save duress and ordinary delivery gate before certificate output | Missing votes or duties permit conflicting decisions or lost rescue | Specified by synchronous replication and lifecycle |
| AR-83 | Discharge the exact frozen placeholder before initial activation PREPARE; require final cleanup and any inherited reset | Closure can erase rescue delivery | Specified by README 5.2 and 7.3 |
| AR-85 | Separate active, candidate and historical dispatch; verify profile, head and expected roster signer | Retired WT messages gain authority | Specified by wire contract |
| AR-86 | Retain the originator's exact signed fragment and reserve journals, archives and endurance before admission | Storage loss or exhaustion destroys the recovery anchor | Specified by README 9 and replica contract |
| AR-88 | Verify complete replacement and designated-target proof; atomically store accepted key, certificate and exact installation result | A stale mapping permits predecessor authority or replay regression | Specified by lifecycle and wire records 51–57 |
| AR-89 | Preserve obligations and decisions after any public checkpoint, exact original mystery and actual progress | Authentic old state hides duress, consent or votes; redraw weakens remaining work | Specified by complete private replica and one serialized terminal tail |

These rows are protocol requirements with retained proposed IDs. Their specified
behavior is not an environmental assumption. Missing device evidence belongs in
the verification plan, without silently replacing a control with trust in Niso.

## Trust and completion assumptions

The same honest logical peer must persist throughout the relevant history. Its
source and backup enforce protected firmware, key confinement, atomic writes and
anti-rollback storage. ST retains authentic display, input and outstanding replies;
Iso retains trusted setup and signing. Cryptographic assumptions and the fixed
SAR processing obligations are unchanged.

| ID | Completion assumption | Consequence if false | Status |
| --- | --- | --- | --- |
| AR-84 | All five peers eventually cooperate on a ballot, required services and artifacts become available, and admitted device resources remain healthy | Recovery or ordinary continuation stalls and may expose fallback | Explicit availability boundary; backed source work additionally requires its fixed backup |
| AR-87 | WT providers, payment arrangements and transport supply useful diversity without unacceptable metadata exposure | Switching can repeat the same service failure or reveal peer relationships | External operational dependency |

No honest-observer assumption is added for Niso, WT or the other four peers.
Their agreeing heights cannot authenticate Bitcoin progress. The inherited chain
observation gap remains SV-03. Replication preserves valid-counter semantics;
it cannot establish a stronger elapsed-chain-delay claim.

The pair's larger storage and synchronous availability requirements are concrete
costs. A device unable to reserve 573,584 bytes plus immutable state and physical
write overhead rejects backup mode during setup. Dropping inventory fields or
bypassing replication is not a compatible deployment option. After activation,
replenishment requires a fresh setup and authorized rollover.

## Audit requirements

| Threat | Attack path | Required control and evidence | Risks |
| --- | --- | --- | --- |
| T-FAILOVER-01 | Lost WT with undelivered commit followed by closure | Exact duty discharge, reviewed closure IDs, final SAR receipt and inherited reset; lost-reply and pre-DIGGING cases | R-22, R-29 |
| T-FAILOVER-02 | Stale backup or recipient mapping omits earlier votes | Complete synchronous history, fencing, durable mapping and exact installation receipt; hidden-vote and replay cases | R-03, R-30 |
| T-FAILOVER-03 | Retired or returning WT replays valid signatures | Head wrapper, expected signer, version and separate historical dispatch; all operation contexts | R-10, R-31 |
| T-FAILOVER-04 | Candidate disappears after COMMIT or final proof is hidden | Retained complete proof, exact immutable reports, higher promise, common round and learnable final certificate | R-13, R-30 |
| T-FAILOVER-05 | Storage receipt erases the only fragment | Mirror before export, retain local exact bytes, verify transaction and cleanup gates before private erasure | R-13, R-29 |
| T-FAILOVER-06 | Host floods decoding, ballots, writes or prompts | Early size checks, trusted allowances, fixed reservations, uniform deadlines and exact duplicate caches; hardware endurance evidence | R-03, R-32 |
| T-FAILOVER-07 | Historical gates admit stale authorization or reset delay | Exact origin package and accepted gates; only listed age exceptions; original mystery, counter and sequence floors | R-10, R-25, R-31 |
| T-FAILOVER-08 | Provider selection exposes metadata or shares failures | Candidate-only evidence disclosure, no private state at WT, independent public evidence holders and provider review | R-16, R-28 |

Use cases BW-T01 through BW-T12 from the [standalone lifecycle](../Cannon_boomletwo_lifecycle_proposal.md#required-validation-evidence)
as audit cases. Exercise authorization, replacement and recovery against this
profile's [import and activation procedure](boomlet_rollover.md#setup-import).
Bounded model results cover protocol abstractions only. Adoption
requires exact cryptographic and firmware conformance, interruption at every
persistent boundary, nonce and key fault tests, safe-versus-duress trace equality,
measured admission and operation before fallback maturity.
