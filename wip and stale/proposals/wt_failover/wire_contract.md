# WT failover wire contract

`WT_FAILOVER_V2` is a proposed complete profile with `PROTOCOL_VERSION` encoded
as the ASCII text `boomerang-wt-2`. The [base catalog](../../wire_catalog.json)
describes the single-WT profile. Its generic signature and envelope wrappers alone are
insufficient to enable this profile. Version selection precedes key derivation
and setup hashing and persists in the protected setup state. There is no
in-place negotiation or fallback to a different version after setup.

Canonical tags, field IDs, fixed-byte types, ordered lists, record headers,
BIP340 signatures, CBC-CMAC envelopes, and directional key derivation follow
SPEC Sections 8 and 9. Fields below have ascending IDs starting at 1, are all
required, and use record version 1. A contextual `value` always resolves to the
one listed type. Reject unknown fields, domains, enum values, version changes,
wrong ordering, counts, duplicate identities, noncanonical absent values, and
trailing bytes. Apply [resource_limits.md](resource_limits.md) before allocating
or verifying. Domain and profile version remain inputs to `sign_message`.

## Control records

The supplemental [wire catalog](wire_catalog.json) records the following exact
field order and types as an extension to the base structural catalog.
[Canonical control examples](canonical_vectors.json) record representative
encodings and signature preimages.

| ID | Record | Fields in order |
| --- | --- | --- |
| 31 | `WtScope` | `setup_instance_id: bytes32`, `previous_head: bytes32`, `switch_id: bytes32` |
| 32 | `WtOptionalId` | `present: bool`, `id: bytes32` |
| 33 | `WtObligation` | `present: bool`, `approved_id: bytes32`, `iv: bytes16`, `envelope_digest: bytes32`, `padded_digest: bytes32`, `gate_digest: bytes32` |
| 34 | `WtManifest` | `setup_id: bytes32`, `previous_head: bytes32`, `previous_index: u8`, `candidate_index: u8`, `phase: u8`, `scope_kind: u8`, `scope_id: bytes32`, `withdrawal_id: WtOptionalId`, `approved_id: WtOptionalId`, `initialized: bool`, `accepted_pong: bool`, `pong_height: u32`, `inherited_floor: WtOptionalHeight`, `ping_digest: WtOptionalId`, `ping_sequence: u64`, `reached: bool`, `resume_digest: bytes32`, `obligation: WtObligation`, `closed_ids: list<bytes32>`, `switch_round: u64` |
| 35 | `WtOptionalHeight` | `present: bool`, `height: u32` |
| 36 | `WtReady` | `scope: WtScope`, `candidate_index: u8`, `mode: u8`, `closed_withdrawal: WtOptionalId`, `closed_approved: WtOptionalId`, `obligation_digest: bytes32`, `intent_digest: bytes32` |
| 37 | `WtVote` | `scope: WtScope`, `ballot: u64`, `value_kind: u8`, `value_digest: bytes32` |
| 38 | `WtPrepared` | `vote: WtVote`, `signatures: list<WtPeerSignature>` |
| 39 | `WtRecover` | `scope: WtScope`, `target_ballot: u64`, `has_prepared: bool`, `prepared_ballot: u64`, `prepared_kind: u8`, `prepared_digest: bytes32` |
| 40 | `WtFragmentReceipt` | `setup_id: bytes32`, `approved_id: bytes32`, `origin_peer: u8`, `fragment_digest: bytes32` |
| 41 | `WtCompletionReceipt` | `setup_id: bytes32`, `approved_id: bytes32`, `tx_id: bytes32`, `transaction_digest: bytes32`, `fragment_digests: list<bytes32>` |
| 42 | `WtPublicArchive` | `setup_id: bytes32`, `params: BoomerangParams`, `checkpoint: bytes32`, `public_evidence: bytes` |
| 43 | `WtResumeEntry` | `artifact_kind: u8`, `payload: bytes` |
| 44 | `WtHeadContent` | `active_wt_head: bytes32`, `content: value` |
| 58 | `WtPeerSignature` | `signer_key: bytes33`, `signature: bytes64` |

All absent variants have `present=false` and every remaining byte or scalar
zero. A present ID must be nonzero. `WtObligation.present=false` means the
signer's frozen journal establishes `NO_PLACEHOLDER`; unknown state is rejected
before encoding. An acknowledged prior envelope is included as evidence in the
resume package where its phase needs it. `closed_ids` has at most four distinct
withdrawal IDs, ordered by bytes. `fragment_digests` has exactly five entries in
setup peer order. `WtPrepared.signatures` has exactly five WtPeerSignature records in setup peer order. All identity indices are zero-based and checked against the
stored setup. A present `ping_digest` and `ping_sequence` identify the last
ping that Boomlet signed for the manifest's approved withdrawal before freezing.
If no such ping was signed, the digest is absent and sequence zero. Before
DIGGING, accepted-pong and reached flags are false, pong height is zero and
the inherited floor is absent. A pre-DIGGING activation or final-cleanup ping
has a present ping digest and its actual sequence. The first such ping uses
sequence zero. A later ping for the same approved withdrawal uses the next
unused sequence. The phase determines whether initialized, identifiers, and
retained evidence are mandatory.

| Enum | Values |
| --- | --- |
| Phase | 0 setup, 1 idle, 2 reviewing, 3 approved, 4 committed, 5 digging, 6 reached, 7 signing, 8 fragment retained, 9 completed retained |
| Scope kind | 0 setup, 1 withdrawal, 2 approved withdrawal |
| Recovery mode | 0 service only, 1 close pre-DIGGING withdrawal, 2 preserve withdrawal |
| Decision value kind | 0 ACTIVATE, 1 ABORT |

`WtManifest` uses roster indices to refer to exact setup-bound identities. ST
receives the roster and reconstructs both identities before display. Its review
signs `MessageWithNonce<bytes32>` containing the hash of the canonical manifest.
The Boomlet intent signs the identical nonce-bound content under its own domain.
A five-intent collection consists of exactly five such signed messages and five
manifests in peer order. `wt_switch_id` hashes setup, predecessor head and the protected switch round as
defined in README Section 4.3. The candidate readiness hashes the exact signed
intent collection and manifests through `intent_digest`. Each
manifest's public package must match its resume commitment.

`WtReady` is the canonical readiness content in README Section 5.3: candidate
identity is obtained from its index and `closure_scope` is the pair of optional
closed IDs. The ready commitment hashes this record. Activation hashes the
scope and ready commitment. Cancellation hashes the scope. Every Boomlet derives its initially reviewed activation value and the common
cancellation value locally. Recovery carries the exact highest prepared value.
Different intent content shares one round scope and may propose a different
activation digest, subject to one vote per ballot. A candidate
signature is mandatory evidence but its signature bytes cannot vary these values.

`WtPrepared` stores one common vote and five WtPeerSignature records, each verified over that same canonical WtVote under
the PREPARE domain. Each record explicitly identifies the signing key for its
immutable peer slot. A live individual vote requires the accepted current key;
a certificate or retained historical proof may use the original source or its
installed successor. Verify that key relation and the replacement evidence before
checking the signature. A slot appears once even when both keys have signed the
same value. The honest peer checks its own stored vote and retained prerequisites.
This avoids five repetitions of identical signed content. Its commitment hashes
the common vote; it never hashes signature encodings. A final certificate uses
the same common vote and exactly five signatures under COMMIT, with five intents,
manifest commitments, and candidate-signed readiness attached for ACTIVATE.
Stored local commitments can satisfy already verified attachments. ABORT has
no candidate-readiness dependency. A recovery collection has exactly five
`SignedMessage<WtRecover>` objects and up to five distinct prepared sidecars,
matched by common vote content. NONE zeros its prepared ballot, kind and digest.
A present prepared sidecar has ballot strictly below target and the same scope.
`prepared_digest` equals the sidecar vote's `value_digest`; scope, prepared
ballot and prepared kind reconstruct the complete reported vote. There is no
recursive certificate or history field.

The exact collection types are:

- intent collection: `tuple<list<SignedMessage<MessageWithNonce<bytes32>>>, list<WtManifest>>`, both lists exactly five in peer order;
- recovery collection: `tuple<list<SignedMessage<WtRecover>>, list<WtPrepared>>`, five reports and at most five distinct matched sidecars;
- final ABORT: `WtPrepared` verified under the COMMIT domain, without an intent collection;
- final ACTIVATE: `tuple<WtPrepared, list<SignedMessage<MessageWithNonce<bytes32>>>, list<WtManifest>, WtReady, SignedMessage<bytes32>>`, with exactly five intents and manifests, COMMIT signatures, and the candidate's signed ready commitment.

Cached local evidence can avoid repeat validation; transmitted objects still
use these exact types. A prepared object in a final-decision context must have
valid COMMIT signatures. PREPARE signatures cannot satisfy that context.

Signature domains are `Boomerang/wt/switch_review`, `switch_intent`,
`candidate_ready`, `decision_prepare`, `decision_commit`, `decision_recover`,
`pending_intent_cancel_review`, `fragment_receipt`, and `completion_receipt`,
with the `Boomerang/wt/` prefix applied to each suffix. Content types respectively
are `MessageWithNonce<bytes32>`, `MessageWithNonce<bytes32>`, `bytes32` (the ready
commitment), `WtVote`, `WtVote`, `WtRecover`, `MessageWithNonce<bytes32>` (the
locally stored intent digest), `WtHeadContent<WtFragmentReceipt>`, and
`WtHeadContent<WtCompletionReceipt>`. There is no SAR probe signature domain.

## WT authority and transport

Every WT-signed state transition uses `SignedMessage<WtHeadContent<T>>`. The
receiver first selects the exact domain and `T` below, then verifies the stored
active index, head, scope, signature, and local state. A bare `T`, an old head
from the same returning WT key, or a candidate signature in this path is invalid.
There is no generic "unwrap and accept" handler.

| WT operation | Exact `T` inside `WtHeadContent` |
| --- | --- |
| SAR finalization forwarding statement | `WtSarSetupResponse` |
| Transaction approval | `WtTxApproval` |
| Acknowledgment of initiator or non-initiator commit | `SignedMessage<TxCommit>` |
| pong | `Pong` |
| Reached collection | Exactly five `SignedMessage<Ping>` objects in setup order |
| Fragment receipt | `WtFragmentReceipt` |
| Completion or broadcast receipt | `WtCompletionReceipt` |

The setup response uses `Boomerang/setup/wt_sar_response`. Withdrawal objects
use their corresponding ordinary withdrawal domains; reached
collections use `Boomerang/withdrawal/reached_collection`. WT fragment and
completion domains are listed above. Receipt-only `wt_placeholder_response`
and candidate `placeholder_response` carry
`tuple<bytes32,CbcCmacEnvelope<SignedMessage<CbcCmacEnvelope<bytes32>>>>`: the
approved ID and SAR-encrypted signed exact placeholder. Verify the SAR signature
and local gate without a WT signature, pong or phase advance.
A pong or reached delivery pairs the signed
WT object with the recipient's SAR acknowledgment inside the recipient's
head-authenticated transport. The signed ping or commit and the exact inner SAR
envelope together determine which obligation may be discharged. Bare broadcast
status has no state-changing meaning.

The following are the only outer context variants; each also includes the base
profile's direction, sender, recipient and protocol version through its channel
key and envelope authentication. `message_type` is an exact ASCII registered
operation from the dispatch table, never a caller-provided arbitrary label.

| Path | Canonical context tuple |
| --- | --- |
| Active WT | `(message_type, ceremony_scope_id, active_wt_head)` |
| Candidate | `("wt_candidate_registration", message_type, setup_id, switch_id, candidate_index)` |
| Independent peer switch control | `("wt_peer_control", message_type, setup_id, previous_head, local_or_common_attempt_id)` |
| ST switch review | `("wt_switch_review", setup_id, previous_head, review_nonce)` |
| Inner SAR placeholder and acknowledgment | Existing approved-withdrawal context, bound to the same Boomlet and fixed SAR |

Registered active types are `wt_sar_response`, `wt_tx_approval`, `wt_approval_collection`,
`wt_tx_commit_ack`, `wt_commit_collection`, `wt_pong`, `wt_reached_collection`,
`wt_fragment_submission`, `wt_fragment_receipt`, `wt_completion_receipt`, and
`wt_placeholder_response`.
Candidate types are `registration_request`, `registration_response`,
`payment_request`, `payment_response`, `sar_setup_request`, `sar_setup_response`,
`resume_package`, `placeholder_request`,
`placeholder_response`, and `candidate_ready`. Peer types are `intent`,
`prepare`, `commit`, `recover`, `prepared_certificate`, `decision_certificate`,
and `public_evidence`. Before a common attempt exists, `intent` uses the signed
local intent digest as its attempt ID; subsequent operations use `switch_id`.
Candidate registration cannot deliver a pong, live approval, or commit response.
Candidate `sar_setup_request` transports the existing end-to-end SAR setup
request. Candidate `sar_setup_response` transports the existing SAR-encrypted
`SignedMessage<SarSetupResponse>` directly. Boomlet verifies the inner SAR
signature, setup and rescue-data binding and stores the receipt as preparation
evidence. It needs no WT head-bound forwarding statement before activation.
After activation that same receipt satisfies the SAR-ready local prerequisite.

Ordinary registration and payment receipts are immutable setup facts bound to
their service and invoice. They do not gain state-advancing authority by being
presented over candidate transport. Setup checkpoint signatures remain peer
statements over completed setup evidence. Their WT-specific local prerequisites
use the current selected service. Peer-authored approvals, commits, pings, and
fragments remain WT-neutral; current use requires their origin's authenticated
submission or exact membership in a frozen committed package.

A historical predecessor WT approval or initiator acknowledgment may be parsed
only by the `COMMIT_SET` or frozen SAR-duty evidence handler. Both verify the
head recorded when that gate was accepted and exact committed bytes. Only
`COMMIT_SET` advances a phase, with the limited age exceptions in README
Section 7.4; receipt-only routing follows SPEC Section 15.7. Neither handler
dispatches the embedded object to an ordinary live-message handler. Setup facts
and complete signed Bitcoin transactions are also evidence, with their own
validation paths, never sources of WT authority.

Base schemas 22 and 23 retain their setup backup payloads. In this version,
BwImportAuthorization replaces schema 21 as the accepted normal-key request.
The legacy request is never admitted to a V2 import handler.
`BoomletBackupState` is admitted only by the authorized one-time setup import
into the designated inactive Boomletwo. `BackupDone` retains its base payload and signature context. The version-selected
`BoomerangParamsSeed` schema 16 field 2 and `BoomerangParams` schema 17 field 3
contain the reviewed ordered list of one to five WtId records, without another
wrapper or change to field IDs. The setup hash includes the seed and selected
profile through SPEC Section 13.5. Empty, reordered and duplicate-key rosters fail.
BwImportAuthorization and BwImportReceipt additionally bind the designated pair
and exact encrypted import as defined in the replica contract.
WT service changes never invoke a backup import or reactivate that handler.

`WtPublicArchive` is optional public evidence storage. It is not a private
backup, a replacement for `BackupDone`, or an authority-bearing receipt.
Its public bytes retain the 16,384-byte bound.

## Resume packages and conformance

Each package is a canonical `list<WtResumeEntry>` with at most 32 entries. Kinds are 0 setup agreement, 1 checkpoint,
2 service receipt, 3 reviewed transaction, 4 approval set, 5 predecessor WT
approval, 6 approval-set attestations, 7 padded commit, 8 initiator acknowledgment,
9 padded ping, 10 SAR acknowledgment, 11 reached collection, 12 signed fragment,
13 complete transaction, 14 completion receipt, 15 signing disposition, and
16 pre-DIGGING closure certificate, and 17 BwInstallBundle for a replaced peer.
Kind 17 occurs at most once per setup peer and is verified before new-key evidence
that depends on it; it never contains a resume package. Kind 16 uses the exact final ACTIVATE type
above, occurs at most once, and requires the matching closure scope and five
uninitialized snapshots. Sort by kind and then origin peer; reject duplicates
for the same kind and origin. Origin is derived from the validated artifact,
never an untrusted extra signer.
Multi-signer artifacts require their protocol-defined signer sets; a local
artifact has one origin. Phase requirements in README Sections 4, 5, 7 and 9
are mandatory. A kind can never contain another package. Transaction and fragment
byte payloads are parsed against the ordinary descriptor and signing profile.

Exploratory checks covered schema composition, fixed counts and domains,
resource bounds, representative canonical hash inputs, and dispatch guards
using authenticated abstractions. Independent
implementations must additionally agree on complete signed and encrypted wire
vectors, malformed-field rejection, every setup and withdrawal phase, exact
receipt replay, and power-loss boundaries. The proposed profile is unavailable
for deployment until those conformance and device requirements are satisfied.

## Private replication and activation

The [replica contract](replica_contract.md) defines schemas 45 through 57, exact
signature contents, private frame padding, contexts, image cells, output kinds,
maintenance integration and byte ceilings. They are part of this same selected
profile. A private frame cannot enter an ordinary WT, SAR or setup handler.
A pre-DIGGING activation ping is receipt-only. It binds the approved ID and uses
the next unused sequence, with zero only when no earlier ping exists. It cannot
advance a pong, close a withdrawal or initialize a mystery. The first permitted
ordinary commitment can instead carry the gate when no local commit exists.
Subsequent initialization retains the sequence floor and all ordinary gates.

An imported source key is confined to the prescribed replacement signature and
historical decryption and verification. It grants no arbitrary signing endpoint.

Activation binds the protected terminal replica tail. Its install bundle carries
the nested source and target signatures, original normal-key authorization and
import receipt. Recipients commit the mapping and exact result before response.
Certificate collections count logical setup positions, never both physical keys.
Old votes and placeholders use the recorded key and exact historical handler.
A full replacement certificate is at most 1,024 bytes; the install bundle at most
2,048 bytes. No certificate chain or second replacement is admitted for one peer in a setup.
Reject source and target keys with the same BIP340 x-coordinate, duplicate
x-coordinates within the peer or WT roster, and a target matching another accepted
peer key. Compressed-point parity cannot create another signing identity.

Ordinary Ping and Pong schemas are unchanged, with exactly four other pings in a
recipient's pong. Private replication adds no public ping checkpoint. The target
retains original mystery and progress. Its fresh ordinary placeholder and exact
SAR acknowledgment gate further withdrawal progress after activation, including
a reached state. The source-key terminal duty is discharged separately through
BwHistoricalDuty under successor authorization. Without a usable approved context,
the target retains the activation gate until a permitted new commitment.

Strict schema parsing, version and domain separation, authenticated same-buffer
decryption, trusted admission, bounded streaming and exact duplicate responses
apply to every private operation. Independent firmware and interoperable signed
and encrypted vectors remain deployment evidence, rather than an alternative
profile or permission to omit a required field.
