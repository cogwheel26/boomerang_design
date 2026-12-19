# Boomletwo replication and recovery

The designated backup is a synchronous replica of the honest logical peer.
This profile extends [SPEC](../../../spec/SPEC.md) and [WT failover](README.md).
The [replica contract](replica_contract.md) defines the lifecycle records,
private image, output inventory and transport bounds.

## Selected recovery policy

A backed source needs its designated Boomletwo for every accepted security
transition. The backup may remain disconnected only while that source performs
no transitions. ST participates in user interactions and retains its outstanding
query and frozen answer; it has no per-pong recording duty. Peers that chose a
signed backup skip retain ordinary WT failover without this dependency.

An authentic old snapshot cannot establish the absence of later duress, a consent
change, a WT COMMIT or a signing fragment. Four colluding peers and a malicious
WT can present the same old packet in each history. Requiring them to claim
completeness cannot distinguish the histories. The protected replica supplies
this missing witness before the source accepts any transition or exposes output.
Missing protected replica state blocks activation and primary-path recovery.

An initialized withdrawal retains its original mystery exactly, with its actual
counter and reached state. No recovery mystery is generated. For an unreached state the remaining
valid progress is `mystery - counter`, unchanged by replacement. Historical pongs,
ping counts, WT changes and offline time add no progress. A raw independent draw
against restored counter credit can finish immediately and is forbidden.

## Setup import

At `SAR_READY`, the user chooses the signed SPEC backup skip or authorizes one
designated Boomletwo through Iso. Iso verifies the SPEC Section 13.10 descriptor
and SAR evidence and signs `BwImportAuthorization` with the setup normal key.
The authorization binds the setup, source, target, import attempt and immutable
policy. The source verifies it and reserves the target before handing the exact
encrypted import to Iso for transfer. The reservation stays occupied if delivery
or a write is unresolved.

Boomletwo verifies the import, commits the initial replica and becomes
`STANDBY` in one transaction with the exact `BwImportReceipt` and
`BackupDone`. Iso relays both results to the source. The source verifies the
target's signature and matches the receipt to its saved authorization and
encrypted import before recording the pair. An exact retry returns the saved
results. The final setup checkpoint and subsequent source outputs cross the
replica barrier before release.

## Serialized source updates

`replica_sequence` is a protected u64, initially zero. Its initial digest commits
the target-bound import and policy. Each `BwUpdate` binds setup, next sequence,
previous update digest, complete successor image, exact output batch and any
paired maintenance request. Its signed canonical digest links the journal.
Signatures and all private data are inside the encrypted fixed-size frame.

1. Source validates a protocol input against its committed state and reserves
   storage, write allowance and reply capacity. It durably stages one complete
   successor with its random draws and exact outgoing bytes. Staged bytes are
   confined to the encrypted source-to-backup update. Input is not reported as
   accepted and no dependent action runs yet.
2. Source sends the saved update. Backup authenticates the exact retained frame
   before decrypting, validates its canonical shape, pair, setup, sequence,
   predecessor, source role, monotonic invariants and capacity. It atomically
   installs the successor image, new tail and exact `BwAck` before output.
3. Source verifies the acknowledgment's signer, setup, sequence and update digest.
   It atomically installs the staged state and records the exact acknowledgment
   before exposing the saved outputs or reporting acceptance.
4. A retry of the current accepted update returns its saved acknowledgment.
   Conflicting bytes at the same sequence and gaps fail. Older updates outside
   the retained duplicate slot fail without modifying state. Timeout preserves
   the staged update; neither side rolls it back or tries different contents.

The backup can be ahead of the source by one accepted update when a reply is lost.
That successor is authoritative. Source retry adopts it. Replacement adopts it
whether or not any of its output batch reached a recipient. Source reboot recovers
the staged batch and retries; it cannot regenerate random values or new ciphertext.
A received acknowledgment cannot authorize a different batch or another sequence.

The source makes no mutable-state export to Niso, Iso, WT or another backup. Only
the setup-authorized backup decrypts the private image. Mutable replication copies
neither identity keys again nor a live MuSig2 secret nonce.

## Durable inventory

Every accepted change to the inventory in the replica contract crosses the barrier.
This includes local commands whose results change later protocol decisions. Budget
admission is durably debited before work, including failed cryptographic checks.
An implementation may reserve a whole bounded allowance in one mirrored write;
reboot forfeits its unused volatile part. Duplicates return cached bytes without
new draws, signatures, credits or writes.

Source and backup reserve a recovery transaction before admitting each update.
Ambiguous storage locks the device. A successful acknowledgment implies that
power-loss recovery retains the image, output bytes and original receipt. A
source without `PAIRED` evidence cannot fall back to the signed-skip branch.

A source emits at most the recorded batch per update. Before releasing a public
MuSig2 nonce it records the session ID, public nonce, transaction binding and
`LIVE_NONCE` disposition. Before releasing a partial signature it records exact
fragment bytes and `FRAGMENT_RETAINED`. BIP327 secret nonces stay on that source.
An abandoned session is tombstoned before a fresh nonce is exposed. During final
signing, Iso relays encrypted pair frames while remaining offline. The user can
attach both devices to Iso or transfer sealed packets across the air gap. Iso
receives no plaintext replica or secret device nonce. The backup acknowledgment
barrier remains mandatory for public nonce and signed-fragment release.

## Activation and installation

1. The user connects the designated Boomletwo to Iso and requests activation.
   Boomletwo prepares the proposal for its current protected tail. It saves
   `BwActivationQuery`, which includes the imported source key's signature on
   `BwReplacement`, and returns the authenticated query for Iso to relay to ST.
2. ST verifies the nested source authorization against the setup and authenticates
   the target's query. It displays the setup, both key fingerprints, permanent
   replacement and the effective consent counter, then prompts the user for
   approval and a fresh duress response. ST saves the exact authenticated
   `BwActivationAnswer` and returns it through Iso. An exact retry returns the
   saved answer. A refusal leaves the backup in `STANDBY`. The successor
   query rules in the replica contract govern a fresh review.
3. Boomletwo verifies the paired ST signature, exact query digest, approval and
   indices. It checks that the reviewed sequence and digest still match its
   protected tail. If the tail changed, it requires fresh ST review. On success,
   it atomically fences the source, consumes the answer and backup slot, and
   saves the terminal journal, sticky activation duress from the mismatch,
   pending ordinary delivery gate and exact `BwInstallBundle`. It signs the
   complete source-signed replacement with its own key. This commits activation
   offline.
4. Iso returns the saved install bundle to ST. ST checks it against the
   approved query and commits the key and exact `BwInstalled` receipt before
   prompting the user to move Boomletwo to Niso. The user requests distribution
   on Niso, which obtains the saved bundle and forwards it to the other peers,
   the current WT and the fixed SAR. A candidate WT receives it during
   preparation when it needs the replacement key. Each recipient verifies the
   normal-key import authorization, matching import receipt and both replacement
   signatures for the exact pair. It atomically commits the mapping, bundle and
   `BwInstalled` before accepting new actions under the target key. Iso and
   Niso relay the exact receipts to Boomletwo, which verifies the recipient's
   signature, setup, peer position and saved certificate digest. Exact retries
   return the original receipt without regressing the mapping.

## Fencing and currentness

The backup serializes its activation write against update acceptance. Trusted ST
approval binds the current sequence and digest. A racing accepted update invalidates
that review and requires a fresh query. A successful activation write freezes one
terminal source image and refuses every subsequent new source update permanently.
An exact retained update can still return its original reply, whose output batch
is already included in that image.

An unresponsive original is not assumed destroyed. It can release an acknowledged
terminal batch after fencing, but it cannot create a new authorized transition.
The replacement starts after that same terminal state and preserves all emitted
or possibly emitted records. This serialization protects WT voting even if four
other peers conceal a final certificate. Physical keys never count as additional
logical peers in a certificate.

Recipient key installation is independent and idempotent. A new target-key action
requires the saved replacement certificate. An old-key action can enter only the
terminal-output evidence handler under successor authorization, except an exact
cached retry already admitted by that recipient. Ordinary phase and replay rules
still apply. No receiver accepts an old output merely because its signature is valid.

## Recovery by phase

| Terminal phase | Required continuation |
| --- | --- |
| Incomplete setup | Install the same completed checkpoint chain and exact pending receipts; finish local prerequisites without re-import |
| IDLE or transaction review | Retain duress, consent, tombstones and budgets; resolve pending ST input; create no mystery |
| Approved or committed before DIGGING | Deliver the exact outstanding obligation and fresh activation carrier; enter DIGGING once under full ordinary gates, or complete authorized closure |
| DIGGING or reached | Preserve mystery, counter, reached state, accepted-pong height, inherited floor, next sequence and peer freshness bounds; discharge old duty and fresh activation gate before progress |
| Live signing session | Retain session tombstone and public transcript; no secret nonce recovery; obtain current reached evidence and restart the unfinished local session with fresh nonces |
| Fragment retained | Retransmit exactly that fragment after activation gates; never create another signing pass for its completed input |
| Completed retained | Retain exact fragment and closed IDs; activation duress remains for the next ordinary withdrawal rather than reopening the closed one |
| Frozen WT decision | Retain exact round, reviewed intent, promise, own votes, highest complete prepared proof, reports and final decision; recover the same instance |

When public transaction or gate evidence is held externally, verify its bytes
against retained digests. A missing holder can deny service; it cannot change
authority or justify resetting the replica. The original WT need not cooperate.
The active roster WT comes from the retained head and decision evidence, and a
new service still requires the ordinary five-peer decision.

A local signing session ID commits setup, approved ID, transaction and input,
physical management key, replica sequence or active lifecycle sequence, and a
fresh 32-byte nonce. Source and target therefore have distinct session namespaces.
Each completed input keeps its exact partial signature; an unfinished input uses
a fresh session. Transaction review and local Iso verification remain mandatory.

## Rescue and activation gates

First process the terminal outstanding duty, if any. Its exact source-key
placeholder remains encrypted for the original channel. The target sends
`BwHistoricalDuty` signed with its active key to the fixed SAR, including the
installed certificate, source-key padded object and original gate evidence.
SAR verifies the current target, source predecessor, setup, approved ID, original
padded signature and gates. It decrypts the exact original envelope using retained
source channel keys and applies ordinary replay and rescue processing. It returns
the original source-channel receipt as bytes inside the target channel. Target
uses its imported key solely to decrypt and verify that historical acknowledgment.
This handler grants no live source-key operation and no progress credit.

A terminal duty accepted by SAR but hidden from source or backup is retried
identically. SAR returns its original result. An already mirrored receipt needs
no second delivery. The local one-duty rule prevents a newer safe placeholder
from replacing an unresolved duress placeholder.

Then produce the first fresh ordinary placeholder from sticky duress under the
target identity. Persist the exact ping or commit and its activation gate before
output. Require its exact SAR receipt before progress, signing, fragment export
or cleanup, even if all peers had reached. A previous receipt, an installed
certificate or a reached collection cannot discharge this gate. Safe and duress
cases follow the same route, length, work, writes, deadline and retry schedule.

Before DIGGING, an already committed withdrawal uses an ordinary receipt-only
activation ping. Its sequence is zero only if no ping was signed earlier. This
carrier discharges activation delivery without progress or unilateral closure.
An approved withdrawal with no local commit uses its first ordinary commitment
as the carrier. An active DIGGING withdrawal uses its next unused ping sequence.
Ordinary initialization after the receipt retains that sequence floor and creates
the first mystery exactly once if none ever existed. It still requires the full
commit set, exact local SAR receipt and phase gates. If another peer initialized
DIGGING, continuation follows README 7.4 rather than pre-DIGGING closure. An IDLE or closed
withdrawal has no usable delivery context; retain the unbound gate and flag until
a permitted fresh commitment. Its review and approval may run, but no DIGGING
entry precedes that commitment's exact SAR receipt. Notification therefore waits
for the first ordinary placeholder when activation occurs in IDLE.

WT intent recovery, higher-ballot reports, saved vote dissemination and exact
frozen-duty routing are allowed while this activation gate is pending. They can
establish a service route or resolve the retained head without discarding duties.
They cannot bypass their own frozen-duty prerequisites or release signing output.
This exception avoids making notification depend on an unreachable old WT.

## Consent and pending ST input

ST retains one exact query, display maps and frozen answer until authenticated
completion, cancellation under the relevant operation, or acknowledged handoff.
An ordinary duress query gains this same durable retry behavior in this profile.
The target recovers source queries using imported channel keys as historical
input only. If ST lost an emitted frozen answer, the dependent operation stalls;
a fresh answer cannot prove the older one absent. An activation query uses its
own slot so it cannot evict an ordinary pending response. An authenticated
successor activation query names the exact superseded activation query and
irrevocably invalidates it before output. ST may then retire that old activation
answer; the exception does not apply to ordinary duress or rotation input.

Consent-set and reset changes retain SPEC Section 16.7 authorization and semantics.
The exact saved paired request travels inside `BwUpdate.maintenance_request`.
Backup verifies that request and applies its paired effect atomically with the
source successor, producing the ordinary exact paired receipt inside `BwAck`.
Source records that reply and its next stage through another barrier before
reporting completion to ST. No second transport round applies the same set or
increments the backup counter again. Snapshot, maintenance state and receipt
are one recoverable backup transaction.

The source snapshot may be at `waiting_receipt` while the backup has already
saved the matching receipt. Activation recovers that receipt locally and finishes the recorded outcome once.
Before its activation query, the backup derives the effective consent counter
and source duress state from this paired outcome. An already saved reset receipt
advances the source component once even if source never received it. This derived
view is bound to the terminal image and receipt, without changing its source tail.
The new activation mismatch is a separate sticky flag. Applying inherited reset
or cleanup can clear the earlier source flag only. The effective active flag
is their OR, and the activation flag can clear only through ordinary cleanup
after its own fresh ordinary SAR receipt. Cleanup may clear sticky duress only after exact final
SAR delivery and any inherited paired reset. After activation the backup slot is
consumed; future rotations and cleanup follow the unpaired SPEC branch.

## Availability and retirement

Primary-path completion requires protected journal storage, the source and backup
during source work, and ST for activation. Continued withdrawal additionally needs
all five peers, a usable roster WT, fixed SARs, valid signing evidence and safe
chain observations. Lost acknowledgments and candidate loss are recoverable under
fair delivery and the reserved budgets. Exhausted finite resources and withheld signatures can still stall. No timeout discards those locks.

The profile allows one backup activation per setup. A later backup or altered
roster needs a fresh setup and authorized rollover. Every retained fragment stays
available until trusted permanent retirement. Retirement does not revoke Bitcoin
signatures or make the old descriptor safe for later deposits. Reorganization,
confirmation uncertainty and the base observation gap retain their ordinary
failure behavior and must not be described as solved by replication.
