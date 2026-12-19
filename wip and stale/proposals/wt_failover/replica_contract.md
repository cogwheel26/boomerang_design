# Private replica contract

`WT_FAILOVER_V2` uses the SPEC canonical encoder, signature construction,
directional ECDH KDF and CBC-CMAC envelopes. The [wire catalog](wire_catalog.json) allocates the records below and the
WtPeerSignature record 58 for explicit certificate signer keys. Version, immutable pair and setup select handlers
before parsing. Neither a caller-selected domain nor a generic state-import
entry point is permitted.

## Records and contexts

| ID | Record | Fields in ascending order |
| --- | --- | --- |
| 45 | `BwImportAuthorization` | `setup_id: bytes32`, `source_key: bytes33`, `target_key: bytes33`, `attempt_id: bytes32`, `policy_digest: bytes32` |
| 46 | `BwImportReceipt` | `setup_id: bytes32`, `target_key: bytes33`, `authorization_digest: bytes32`, `import_digest: bytes32` |
| 47 | `BwCell` | `kind: u8`, `payload: bytes` |
| 48 | `BwOutput` | `kind: u8`, `scope_id: bytes32`, `recipient_key: bytes33`, `packet: bytes` |
| 49 | `BwUpdate` | `setup_id: bytes32`, `sequence: u64`, `previous_digest: bytes32`, `snapshot: bytes`, `outputs: list<BwOutput>`, `maintenance_request: bytes` |
| 50 | `BwAck` | `setup_id: bytes32`, `sequence: u64`, `update_digest: bytes32`, `maintenance_reply: bytes` |
| 51 | `BwReplacement` | `setup_id: bytes32`, `source_key: bytes33`, `target_key: bytes33`, `terminal_sequence: u64`, `terminal_digest: bytes32`, `activation_id: bytes32`, `authorization_digest: bytes32` |
| 52 | `BwActivationQuery` | `authorization: SignedMessage<BwReplacement>`, `nonce: bytes32`, `consent_counter: u64`, `space: DuressCheckSpace`, `supersedes: WtOptionalId` |
| 53 | `BwActivationAnswer` | `query_digest: bytes32`, `approved: bool`, `indices: DuressSignalIndex` |
| 54 | `BwInstalled` | `setup_id: bytes32`, `peer_index: u8`, `certificate_digest: bytes32` |
| 55 | `BwHistoricalDuty` | `setup_id: bytes32`, `activation_id: bytes32`, `approved_id: bytes32`, `source_key: bytes33`, `padded_object: bytes`, `gate_evidence: bytes` |
| 56 | `BwFrame` | `payload: bytes`, `padding: bytes` |
| 57 | `BwInstallBundle` | `certificate: SignedMessage<SignedMessage<BwReplacement>>`, `authorization: SignedMessage<BwImportAuthorization>`, `import_receipt: SignedMessage<BwImportReceipt>` |

These records have schema version 1 and required field IDs starting at 1.
A named byte payload holds exactly one canonical value of its context-selected
type, consumes its complete boundary, and contains no suffix or embedded frame.
Empty bytes denote absence only where explicitly permitted. Private optional
IDs and heights use the WT optional records and their zero absent forms.

`policy_digest` hashes the canonical immutable setup parameters, original peer
position, source key, target key, fixed SAR and enrolled ST key under
`Boomerang/boomletwo/policy`. Source and target recompute policy_digest from their protected setup state. Other
recipients verify its signed normal-key authorization and source-to-target
certificate without receiving another peer's private SAR or ST policy.
The setup ID commits the ordered WT roster through
the version-selected parameters. The authorization digest is tagged
`Boomerang/boomletwo/import_authorization` over the complete signed authorization.
`import_digest` hashes the exact encrypted import envelope under
`Boomerang/boomletwo/import_envelope`. These digest operations use the README H
construction and selected version. The zero-sequence tail is
`H("Boomerang/boomletwo/genesis", authorization_digest, import_digest)`.
The initial image contains no import-envelope hash or replica-tail hash. Its
authorization digest is known before encryption; immutable_state_digest hashes
the canonical BoomletBackupState under Boomerang/boomletwo/immutable_state.
The lifecycle journal stores the later envelope digest and genesis tail,
permanent fence and activation ID, one exact encrypted query frame, accepted
signed canonical answer and incoming-envelope digest, certificate, separate
activation-duress flag, activation gate, exact saved installation result and receiver copy-attempt
count for the expected successor. Import and replica receipts use the separate receipt slot. Query supersession
replaces its old frame atomically and retains the old query digest. Active
placeholder bytes stay in the image, with only their gate digest in this journal.
Physical endurance counters remain local to
each device and cannot be restored from another device's image.
This ordering excludes a recursive import hash. A subsequent tail is `H("Boomerang/boomletwo/update", signed_update)` over the
complete signed `BwUpdate`, independent of its transport encryption.

| Signature domain suffix after `Boomerang/boomletwo/` | Content and signer |
| --- | --- |
| `import_authorization` | `BwImportAuthorization`, setup normal key |
| `import_receipt` | `BwImportReceipt`, target management key |
| `replica_update` | `BwUpdate`, source management key |
| `replica_ack` | `BwAck`, target management key |
| `key_replacement` | `BwReplacement`, imported source key |
| `activation_query` | `BwActivationQuery`, target management key |
| `activation_answer` | `BwActivationAnswer`, enrolled ST key |
| `key_acceptance` | Complete inner `SignedMessage<BwReplacement>`, target key |
| `installed` | `BwInstalled`, recipient key |
| `historical_duty` | `BwHistoricalDuty`, active target key |

A normal-key signature uses the even-Y compressed point for the stored x-only
normal public key. Other signatures retain the SPEC compressed identity field
and BIP340 verification rules. Signature preimages include the selected version.

Registered operations are `bw_import`, `bw_import_receipt`, `bw_replica_update`,
`bw_replica_ack`, `bw_activation_query`, `bw_activation_answer`, `bw_install`,
`bw_installed`, `bw_historical_duty` and `bw_historical_receipt`. Their encryption
contexts are exactly `(message_type, setup_id, source_key, target_key)`; identity,
role, direction and version are additionally bound by the SPEC channel KDF.
Replication uses source role boomlet and target role boomletwo. Before activation,
ST operations use target role boomletwo and ST role st; after activation the target
uses active role boomlet. Historical source decryption retains source role boomlet.
ST operations use target and ST channel keys after verification of the nested
source authorization. Import uses the SPEC one-time bootstrap keys. Install
bundles are public signed evidence and can also be carried in an encrypted
current channel. Historical receipts use the active target-to-SAR channel
outside the saved original source-channel acknowledgment.

Every update, import or historical-duty request is one `BwFrame` whose canonical plaintext is exactly
163,840 bytes. Other private lifecycle operations use exactly 4,096 bytes. Historical-duty
requests use the large frame because their gate evidence can include a full
16,384-byte resume package.
`padding` consists solely of zero bytes and has the unique length that attains
that total. The field overhead is 21 bytes, so
`len(padding) = frame_size - 21 - len(payload)`.
`payload` is the exact signed context-selected value. For import it is the
canonical tuple of the signed authorization, SPEC BoomletBackupState and
initial snapshot as generic bytes. The snapshot uses the complete 18-cell layout
below, has no active withdrawal and preserves existing setup and WT history.
Source enters IMPORT_PENDING before export and accepts no other security change
until the import receipt is recovered.
The bootstrap source signature or MAC binds both. `BackupDone` remains an
additional saved SPEC response, bound to its exact import by `BwImportReceipt`.

Authentication covers the complete SPEC envelope and operation context before
CBC decryption or padding inspection. The authenticated bytes must be retained
or copied to protected storage and decrypted from that same immutable buffer.
A second host stream is never substituted. Invalid length, signature, CMAC,
padding, role, sequence or schema produces the operation's uniform failure.

## Private image

`BwUpdate.snapshot` is the canonical `list<BwCell>` with exactly 18 entries in
kind order 0 through 17. Each payload is the exact canonical tuple below; names
are field annotations, not wire text. Absent operation cells contain the same
fixed tuple with false flags, zero scalars and fixed bytes, and empty variable
bytes or lists. Mandatory fixed lists retain their exact counts and zero entries
when inactive. No null, field omission or recursive snapshot is permitted.

`Object<T>` below is a generic `bytes` field containing the complete canonical T;
empty is allowed only for an absent stage. `Ref` is `(kind: u8, digest: bytes32)`.
Its kind selects an existing resume-artifact type. External evidence is checked
against the digest and its own original context before use. It is an availability
dependency, never an authority or absence proof.

| Kind | Exact payload tuple | Maximum payload bytes |
| --- | --- | --- |
| 0 | `(setup_id: bytes32, policy: bytes32, source: bytes33, target: bytes33, authorization_digest: bytes32, immutable_state_digest: bytes32)` | 512 |
| 1 | `(setup_phase: u8, checkpoint: bytes32, backup_status: u8, evidence: list<WtResumeEntry>)` | 16,384 |
| 2 | `(peers: list<tuple<bytes33, bytes33, bytes, bytes>>)`; five original keys, accepted keys, retained replacement certificates and exact installation receipts in setup order | 8,192 |
| 3 | `(phase: u8, withdrawal: WtOptionalId, approved: WtOptionalId, initialized: bool, cleanup_stage: u8)` | 512 |
| 4 | `(transaction: WtOptionalId, approval_set: WtOptionalId, reviewed: bool, evidence_refs: list<Ref>)` | 1,024 |
| 5 | `(counter: u64, consent_set: list<u16>, under_duress: bool, delivery_pending: bool)`; five ascending distinct countries in 1..193 | 1,024 |
| 6 | `(present: bool, phase: u8, nonce: bytes32, permutation: list<u16>, query: bytes, frozen_answer: bytes, consumed: bool)`; a present permutation has exactly 193 distinct values in 1..193 | 4,096 |
| 7 | `(present: bool, rotation_id: bytes32, stage: u8, outcome: u8, approval: bytes, current_query: bytes, answer_digest: bytes32, request: bytes, receipt: bytes, reset: bytes, reset_ack: bytes, resumption: WtObligation, retry_count: u8, status_count: u8, status_nonce: bytes32, status_reply: bytes, final_st_reply: bytes)` | 8,192 |
| 8 | `(mystery: WtOptionalId, counter: u64, next_ping: u64, reached: bool, last_seen: u32, accepted_pong: bool, pong_height: u32, inherited_floor: WtOptionalHeight, saved_draw: WtOptionalId, pending_challenge: bool)` | 512 |
| 9 | `(peer_sequences: list<tuple<bool, u64>>, reached_peers: list<bool>)`; both lists exactly five in setup order | 512 |
| 10 | `(duty: WtObligation, source_key: bytes33, padded_object: bytes, exact_receipt: bytes, gate_refs: list<Ref>)` | 4,096 |
| 11 | `(active_index: u8, active_head: bytes32, pending: bool, scope: WtScope, promised: u64, manifest: bytes, own_intent: bytes, highest_prepared: bytes, report: bytes, own_prepare: bytes, own_commit: bytes, final_certificate: bytes, prerequisite_digest: bytes32, initial_readiness_digest: bytes32, switch_round: u64)` | 16,384 |
| 12 | `(intents: list<tuple<bytes32, bytes32, bytes32, u8, u64, u64>>)`; at most 64 intent digest, first switch ID, predecessor, disposition, consumed ballot and write allowance entries | 8,192 |
| 13 | `(disposition: u8, session_id: WtOptionalId, input_index: u32, transcript_digest: bytes32, public_nonce: bytes, fragment_ref: WtOptionalId, consumed_sessions: list<bytes32>)` | 1,024 |
| 14 | `(replies: list<tuple<u8, bytes32, bytes>>)`; at most eight registered operation, request digest and exact reply entries | 4,096 |
| 15 | `(closed_withdrawals: list<bytes32>, retired_sessions: list<bytes32>)` | 4,096 |
| 16 | `(archives: list<tuple<bool, bytes32, bytes32, bool, bytes, bytes32, bytes32, bytes32, u8>>)`; exactly four present flag, withdrawal ID, approved ID, initialized flag, exact fragment, transaction digest, tx ID, final-receipt digest and disposition entries | 33,792 |
| 17 | `(counts: list<u64>)`; exactly 16 counters in the order specified below | 256 |

The 18 payload ceilings total 112,896 bytes. Canonical list and cell overhead
adds 329 bytes, fitting the 114,688-byte image ceiling. Each archive fragment is at most 8,192 bytes including wrappers. Active fragments are stored in their
reserved archive slot before export; the signing cell references those bytes.
Neither the initial import nor an update copies the DRBG seed or state.
A snapshot stores no live secret nonce. Before first DIGGING entry, mystery is
absent and counter and reached are zero. Once initialized, its mystery and
initialized flag cannot be reset by replacement. An activation carrier may
consume sequence zero before ordinary initialization; initialization preserves
the next unused sequence and grants no counter credit. Optional mystery and saved-draw IDs are
32-byte unsigned big-endian secret integers with a zero absent value. The profile
bounds each numeric value by u64 and its ordinary SPEC range. These private
fields never appear in a public WT manifest.

A withdrawal admits at most 16 signing sessions including every input and
abandoned attempt. This bound is checked before transaction review and before
each retry admission; the signing cell retains at most 16 consumed session IDs.
More inputs require a different profile and fresh setup.

The kind-17 counters are admitted withdrawals, admitted switch intents, admitted
decision instances, source update reservations, source update writes remaining,
verification allowance remaining, control writes remaining, ballot admissions,
rotation retries, rotation status requests, ordinary retries, signing sessions,
archive slots consumed, trusted allowance admissions, final-install reserve and
cleanup reserve. Their ordinary per-operation records remain authoritative;
duplicated counters must agree. Reserves can only be spent on their named completion.

Kind 1 setup phases are 0 EMPTY, 1 INSTALLED, 2 ST_ENROLLED, 3 PARAMS_REVIEWED,
4 PARAMETERS_AGREED, 5 WT_READY, 6 SAR_READY and 7 BOOMLET_READY. Backup status is
0 undecided, 1 signed skip, 2 import pending, 3 paired and 4 consumed. A sequence-zero
activation recovers its saved import receipt and completes local setup with the
consumed slot; it cannot request another backup. Kinds 3 and 11 use wire-contract
phase and decision enums. Cleanup stage is
0 none, 1 final receipt pending, 2 reset pending, 3 complete. Rotation stage is
0 absent, 1 new-set input, 2 waiting receipt, 3 complete; outcome is 0 pending,
1 completed, 2 cancelled. Signing disposition is 0 unused, 1 live nonce,
2 aborted, 3 fragment retained, 4 completed retained. Archive disposition uses
0 absent, 1 admitted, 2 fragment retained, 3 completed, 4 closed without signing.
Other scalars retain the base meaning and bounds. Inactive field normalization
is validated before installing an image.

The complete highest prepared certificate, exact current report, own votes and
readiness commitment stay in kind 11. A digest alone is insufficient. Its bytes
are parsed using the specific WT record and domain. Rotation bytes likewise
select the exact SPEC Section 16.7 stage payload. Kind 13 transcript_digest commits the canonical public BIP327 session inputs,
excluding secret nonce material. A live or completed nonce is the exact 66-byte
BIP327 public nonce; unused state has empty bytes. Full public signing evidence
is checked against that digest and the transaction binding before use.
Kind 14 operation numbers are
0 ordinary ST query, 1 ordinary ST answer acknowledgment, 2 WT switch review,
3 consent completion, 4 consent status, 5 consent cancellation, 6 signing
submission and 7 setup checkpoint response. For operation 6, the reply bytes encode one Ref
to the exact immutable archive fragment rather than duplicating it. Resume
resolves that reference to the original fragment bytes. Other reply entries
contain their exact context-selected response. Duplicate request keys fail.
Kind 15 keeps at most four closed IDs and 64 retired signing sessions. Withdrawn
intent tombstones remain in kind 12. No count or tombstone can be lost by changing
representations. Capacity is checked before
admitting a session or intent that needs another entry.

## Outputs and maintenance

`outputs` has at most eight entries and at most 32,768 aggregate canonical bytes.
Each `packet` is at most 16,384 bytes including its ordinary envelope. Output kinds are 0 setup checkpoint,
1 ST query, 2 ST completion or status, 3 WT intent, 4 WT PREPARE, 5 WT COMMIT,
6 WT RECOVER, 7 WT decision evidence, 8 withdrawal approval, 9 padded commitment,
10 padded ping, 11 signing public nonce, 12 immutable signing fragment and
13 ordinary authenticated receipt. The kind selects exactly its existing wire
type, direction and domain. `scope_id` and recipient must match that operation.
A local host result uses the source public key as recipient and is released
only after the same barrier. No opaque packet grants a caller-chosen signature.

The successor image contains every obligation and replay effect of those outputs.
A placeholder is constructed before its signed padded wrapper and before the
snapshot. No ping embeds its snapshot, so there is no recursive signature or hash.
The output batch and source state are one immutable update even if transport
releases only part of the batch. Recovery assumes that every member escaped.

`maintenance_request` is empty, or exactly one saved SPEC signed encrypted
`consent_set` or `reset` packet selected by kind 7's stage. Backup verifies the
original authorization, pair, counter and final-receipt conditions and applies
its paired effect in the same atomic transaction as the image and BwAck.
`maintenance_reply` is the corresponding ordinary exact encrypted receipt or
empty. Each is at most 2,048 bytes. Recovery preserves that receipt independently of whether source saw it.
A pending source reset may leave its image counter one behind the already
committed backup maintenance counter. The exact saved receipt reconciles this
difference once before activation review. Inherited reset never clears the
separate activation-duress flag or its fresh delivery gate. Source stage completion requires another journal update.

`BwActivationAnswer.query_digest` hashes the complete signed query under
`Boomerang/boomletwo/query`. Approval requires exactly five distinct in-range
indices; refusal requires five zero indices and consumes no consent response.
A first query has absent supersedes. A successor query explicitly names the
retained old signed-query digest and durably invalidates that query before output.
It is permitted only after an authenticated refusal or changed source tail.
BEGIN while the current query and tail remain valid returns the exact saved frame.
ST may release a frozen activation answer only for an authenticated successor
that names its exact old query, or a matching installed certificate. This rule
is confined to activation and cannot discard ordinary pending duress input.
Late answers to a superseded query cannot fence.
Replacement terminal sequence and digest must equal the protected current tail
at the fence transaction. `BwInstalled.certificate_digest` hashes the complete
nested certificate under `Boomerang/boomletwo/certificate`. An install bundle
must match the setup normal key, exact authorized pair and import receipt.
All its attachments are bounded and nonrecursive.

`BwHistoricalDuty` contains one exact canonical signed padded commit or ping,
including its exact SAR envelope, and a bounded resume package proving its
original gates. Only the active successor can submit it; the fixed SAR checks
the installed predecessor relation and ordinary commitment gates. Its reply is
exactly the saved source-channel SAR acknowledgment in a target-channel frame.
No historical handler dispatches its contents as a current WT message.

## Resource admission

The signed update payload is at most 155,648 bytes; the image, output and
maintenance ceilings are all enforced together before staging. Frames include
canonical padding and CBC's ordinary full-block padding. Their exact maximum
canonical envelope sizes are 163,912 bytes for updates, imports and historical-duty requests and 4,168
bytes for other private lifecycle operations. Host chunks are at most 1,024 bytes.
Bounded streaming validates total length before the first chunk and authenticates
the retained ciphertext before decrypting into an inactive protected image slot.

Each paired device reserves two 114,688-byte image slots, two 163,912-byte frame
slots, an 8,192-byte receipt slot and an 8,192-byte lifecycle journal, totaling
573,584 bytes in addition to immutable keys, working memory and physical
anti-tearing overhead. The WT journal, fragment archives and replay ledger are
inside the image; they are not counted again. An implementation that lacks this
capacity rejects backup mode at setup. It cannot omit fields to fit hardware.

The setup permits at most 1,048,576 admitted source updates. The source and backup reserve measured physical endurance at setup and debit
each admitted update from that remaining allowance, reserving recovery and
cleanup before ordinary work. The numeric ceiling grants no physical endurance
or promise that every device can complete that many updates. A staged update reserves at most ten local transactions per device, including
eight debited copy attempts and two state or recovery writes. Physical admission
accounts for all frame and image writes within those transactions; WT logical
control-transaction limits are separate. Retries use the original
frame at most eight automatic times and never consume another sequence or write
allowance. Explicit trusted resumption may retry the same frame without changing its
contents or replenishing a receiver's copy budget; transport abuse cannot mint
update reservations. Counters never wrap.
An exhausted setup admits no new transition but preserves previously reserved
receipt recovery, duty delivery, certificate installation and cleanup. For each expected successor, the receiver admits at most eight full-frame copy
attempts, debited before copying or persistent allocation. Invalid attempts count.
A new successful authenticated successor creates the next window. Exhaustion
blocks further source updates for this setup and preserves its last complete
image and exact receipt. Separately reserved activation remains available.
Transport receipt, host commands and reboot cannot replenish an exhausted window.
Continuing under a replacement still needs the ordinary trusted ST activation.
Physical write accounting includes failed copies. Cached exact-frame digests
and the local RESUME command return only the saved encrypted receipt, without
a new large copy, decryption or write. This command cannot select another update.
Actual wear, timing, memory and full safe-versus-duress traces require device measurements.
