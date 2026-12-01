# Boomletwo lifecycle proposal

| Item | Value |
| --- | --- |
| Status | Selected activation draft. SPEC adoption and full lifecycle validation are pending. |
| Phase 1 priority | 3 |
| Baseline | Current working-tree [`SPEC.md`](../../spec/SPEC.md), Sections 7.1, 13.10, and 18.5 |
| Related gaps | DG-04, DG-30, DG-39; AR-27, AR-28, AR-80; FM-31 |

## Scope and security boundary

Boomletwo imports a normal-key-authorized, target-bound copy of long-lived
setup state and returns `BackupDone`. The copy includes Boomlet's identity
private key and MuSig2 share, but no withdrawal mystery or live signing session.
Boomletwo also retains its own identity private key.

When the original Boomlet is unavailable, the user connects the designated
Boomletwo to Iso and requests activation. Iso signs a fresh normal-key
authorization, and Boomletwo verifies the user's intent and checks duress
through the paired ST. After Boomletwo commits activation, the user connects it
to Niso to distribute the saved replacement certificate. Each recipient records
Boomletwo's key as the accepted identity for that peer's future protocol actions.

The attacker may control Niso and transport, hide newer state and emitted
outputs, replay receipts, substitute targets, and interrupt writes or messages.
Activation relies on trusted device code, protected storage, isolated Iso and
the paired ST. Recovery of an interrupted withdrawal and earlier rescue duties
uses the [checkpoint proposal](wt_failover/boomlet_rollover.md) and remains
separate from the activation duress check.

## Proposed lifecycle

Use `EMPTY`, `BACKUP_INACTIVE`, `ACTIVATING`, and `ACTIVE` as candidate
Boomletwo states, separate from withdrawal phases. Each recipient retains a
durable accepted identity for each setup peer and the certificate that changed it.

### Import

Keep each device's management identity separate from the copied logical peer
identity. Bind the encrypted transfer to the setup, source, designated target,
and attempt, with normal-key authorization and trusted-device review. Reserve
the target before export. Boomletwo enters `BACKUP_INACTIVE` in the same commit
that saves the imported state and original `BackupDone` receipt. Exact retries
return that receipt. An ambiguous import keeps the backup slot occupied until
resolved.

### Key replacement certificate

Boomletwo creates both signatures in the replacement certificate. It signs the
setup ID and the two identity public keys with the imported Boomlet identity key
to create `signed_replacement`, the inner signed message. After verifying
Iso's normal-key authorization and the ST response, Boomletwo signs the complete
saved inner message with its own identity key to finish the certificate.

```text
BoomletIdentityReplacement {  // schema 60, version 1
  boomlet_pubkey: bytes33,
  backup_boomlet_pubkey: bytes33
}

replacement := BoomletIdentityReplacement {
  boomlet_pubkey: imported_boomlet_identity_pubkey,
  backup_boomlet_pubkey: own_identity_pubkey
}
signed_replacement := sign_message(
  imported_boomlet_identity_private_key,
  "Boomerang/boomletwo/key_replacement",
  (setup_instance_id, replacement)
)
replacement_certificate := sign_message(
  own_identity_private_key,
  "Boomerang/boomletwo/key_acceptance",
  signed_replacement
)
```

Both signatures use the selected protocol version through `sign_message`.
Boomletwo takes the setup ID and both identity keys from protected state.

### Activation

Iso authorizes one activation attempt by signing the setup ID, the two identity
public keys and the fresh nonce supplied by Boomletwo.

```text
activation_request_signed_by_normal_0 := sign_message(
  normal_privkey_0,
  "Boomerang/boomletwo/activation_authorization",
  (setup_instance_id, replacement, nonce)
)
```

In this sequence, `normal_privkey_0` is the even-Y BIP340 scalar of the
reconstructed normal key. Boomletwo verifies the signature against
`0x02 || normal_pubkey_0`, the compressed encoding of its stored x-only key.

1. The user connects the designated Boomletwo to Iso and requests activation.
   The user supplies the network, mnemonic, passphrase, account and key index
   for normal-key reconstruction. Iso reconstructs `normal_privkey_0`.
2. Iso sends only the activation command to Boomletwo.
3. Boomletwo checks that it is `BACKUP_INACTIVE`. It returns a signing request
   containing the setup ID, both identity public keys and a fresh `bytes32`
   `nonce`. It holds one outstanding request in volatile memory
   for the current Iso connection.
   The device stays `BACKUP_INACTIVE` until it verifies the reply from Iso.
4. Iso signs the request with `normal_privkey_0` and sends
   `activation_request_signed_by_normal_0` to Boomletwo.
5. Boomletwo verifies the signature against its stored `normal_pubkey_0` and
   matches the setup, key pair and nonce against the outstanding request for the
   current Iso connection. It reserves durable recovery storage and creates
   `signed_replacement` using its imported Boomlet identity key. It builds
   the ST query packet from that inner signed message and a CBC-CMAC envelope
   for the paired ST containing the request, stored consent counter and fresh
   duress challenge. It atomically enters `ACTIVATING` and saves the request,
   accepted signature, inner signed message and exact ST query packet before
   returning the packet to Iso.
6. Iso relays the query packet unchanged to ST across the air gap.
7. ST verifies the inner signature using the enrolled Boomlet public key. It
   uses the Boomletwo public key in that signed message to authenticate the
   query and checks that the setup ID and key pair match. It displays the setup,
   replacement operation and stored consent counter under ADR 0010, then
   requests confirmation and presents the fresh duress challenge under SPEC
   Section 16.2.
8. The user confirms the replacement on ST and answers the challenge.
9. ST signs the activation nonce, digest of the exact query packet, user
   confirmation and five original challenge indices. It encrypts the signed
   response for Boomletwo, saves the exact envelope and sends it to Iso.
10. Iso relays the response envelope unchanged to Boomletwo.
11. Boomletwo verifies the envelope and ST signature, confirmation, nonce,
    query digest and indices against its saved attempt. It combines the
    mismatch result with its saved `under_duress` flag using OR.
    While still attached to Iso, it signs the exact saved inner message with
    its own identity key and atomically commits `ACTIVE`, consumption of the ST
    response, the exact replacement certificate, the resulting `under_duress`
    flag and a pending ordinary placeholder delivery gate. It reports completion
    to Iso. Both valid answer results follow the same flow and set the same
    gate. Restart and exact retries recover the saved result and preserve the
    flag and gate.
12. The user moves Boomletwo from Iso to Niso and requests certificate delivery.
13. Niso requests the saved certificate from Boomletwo.
14. Boomletwo returns the exact saved replacement certificate.
15. Niso distributes the certificate to the other peers and the paired ST, WT
    and SAR.
16. Each recipient returns its saved result for an exact retained certificate
    before applying new-certificate checks. It verifies both domains,
    signatures, setup binding and key fields. The inner signer must equal the
    peer's currently accepted key. The outer signer must equal the replacement's
    Boomletwo key. The recipient rejects a second replacement for the slot and
    a target key equal by x-coordinate to the source or another peer's original
    or accepted key in its authenticated setup records.
    It signs an installation receipt over the setup ID and SHA-256 digest of
    the complete canonical certificate. It atomically stores the receipt,
    accepted identity and exact certificate before returning the receipt to
    Niso or processing a subsequent action. It accepts new protocol actions
    for that peer only under Boomletwo's key.

Iso holds activation working state in volatile memory while powered on.
Boomletwo discards an unapproved request when the Iso connection closes or
Boomletwo resets. To recover before normal-key authorization, the user starts
on a new connection and Iso signs a new request. After normal-key authorization,
the user can resume from Boomletwo's durable `ACTIVATING` state and retrieve the
exact saved ST query packet. After activation commits, Boomletwo reports
completion.

Boomletwo verifies the normal-key authorization and ST response locally. The
certificate carries the two nested identity signatures used by recipients.
An activation query authenticates under a separate operation from the final
certificate. The inactive source-key restriction in SPEC Section 16.7
gains only the specific replacement signature defined here; host-supplied
arbitrary source-key operations remain forbidden.

Keep original setup records and historical signatures as evidence. Resolve the
accepted identity through the local peer mapping when authorizing new actions,
and derive subsequent channels from the replacement identity. Recipients verify
historical evidence under its recorded key and context. The setup ID, descriptor,
peer position and MuSig2 share remain fixed. SAR retains existing rescue account
identifiers and replay records across the identity update.

Certificate delivery may leave recipients waiting for the same saved
certificate. Their accepted identities survive restart. After installation, each
recipient rejects new protocol actions under the old identity. A Boomlet that
already holds the required withdrawal evidence can still sign locally with Iso
using the same MuSig2 share. Existing Bitcoin signatures retain their validity.

Boomletwo requests a fresh duress response through ST as part of activation.
The response records a new duress signal. Earlier rescue duties retain their
delivery requirements. Resuming a withdrawal requires authenticated phase
evidence, recovery of outstanding duties and signing state, and fresh signing
sessions where the checkpoint procedure permits a restart.

### Withdrawal continuation and duress delivery

1. WT sends Boomletwo the original Boomlet's signed `TxCommit` with its signed
   placeholder wrapper and the latest signed ping exchange among all five
   peers. WT includes the original Boomlet's own signed ping, its detached
   encrypted checkpoint and the transaction, approval and phase evidence needed
   to verify their common `approved_withdrawal_id`.
2. Boomletwo verifies historical signatures under the recorded identities and
   checks WT authority and setup binding. It installs authenticated recovery
   state while preserving its replacement identity, activation record and
   pending delivery gate. It combines the stored and checkpoint duress flags
   and the activation-check mismatch using OR. It retains consent and replay
   restrictions, exact earlier duties and the conservative digging floor.
   Historical exchanges restore state without earning new counter progress.
   Boomletwo saves a fresh next-sequence ping signed under its replacement
   identity, including a newly encrypted ordinary withdrawal placeholder
   generated from `under_duress`. It binds the delivery gate to that exact
   placeholder and `approved_withdrawal_id` before sending the ping, including
   when the recovered state is already reached or has an all-reached collection.
3. WT forwards the placeholder under the replacement identity to the setup-bound
   SAR using the ordinary withdrawal context and replay rules in SPEC Section 15.7.
4. SAR processes the placeholder under the replacement identity and returns the
   exact receipt to WT using the ordinary replay rules and fixed acknowledgment
   behavior.
5. WT relays the receipt to Boomletwo. Receipt-only delivery can complete
   independently of another full pong round.
6. Boomletwo verifies the SAR signature and exact saved placeholder before
   discharging this gate. Until then, block further withdrawal progress,
   signing, fragment export and cleanup. An earlier receipt or reached
   collection cannot discharge it. Safe and duress cases follow the same path.

The receipt discharges only this delivery gate. Keep `under_duress` sticky until
ordinary withdrawal cleanup, and preserve every earlier unresolved duty. If no
usable withdrawal context is available, retain the flag and gate until recovery
supplies it or a permitted new withdrawal sends its ordinary commitment
placeholder. Notification to SAR waits for that first ordinary placeholder;
activation and certificate delivery may finish before notification.

### Simultaneous Boomlet loss

Each affected user with their designated Boomletwo, Iso, normal key and paired
ST can activate independently. Each certificate updates one peer
position, and recipients can install certificates for distinct positions
independently. Each replacement must recover its required withdrawal evidence
and obtain the exact SAR receipt for its fresh placeholder before continuing the
withdrawal.

The primary branch requires all five peer contributions. If a contribution is
still needed from an unavailable peer, the withdrawal stalls until its Boomlet
returns or its Boomletwo can continue. Surviving valid contributions remain
usable. Normal-key fallback becomes available at the first milestone
whose threshold the surviving normal keys satisfy, even if several Boomlets
are lost.

### Backup replacement

The procedure covers the one designated setup backup. Replenishing or replacing
that backup needs a separate eligibility and authorization procedure. Retain an
ambiguous import's reservation and all issued certificates until that procedure
or a fresh setup resolves the target's eligibility.

## Security requirements

These conditions apply to any selected mechanism. All are proposed and pending
validation.

### BW-SR-01 Accepted peer identity

Each recipient stores one accepted identity key per peer and setup. After
committing the replacement certificate, it accepts future state-advancing
protocol actions for that peer only under Boomletwo's key. Restart and replay
cannot restore the predecessor mapping.

### BW-SR-02 Inactive backup confinement

Import and `BackupDone` establish an inactive backup. Activation requires a
fresh normal-key authorization from Iso, trusted ST confirmation with an
independent duress check, and a durable target decision. Persist duress and the
pending ordinary delivery gate before certificate output. Only the complete
replacement certificate changes a recipient's accepted identity.

### BW-SR-03 Bound lifecycle decisions

Authenticate the operation, profile, setup and both keys. The outer signature
covers the complete inner signed message. Bind the normal-key authorization and
ST query to the saved activation attempt and the delivery gate to the first
ordinary placeholder. Reject wrong context, target substitution, conflicting
replacements and delayed input for another activation.

### BW-SR-04 Atomic import and exact recovery

Reserve the target before export and commit inactive import with its
original receipt. Exact retries recover that result without another grant;
lost replies, partial writes, and ambiguous state cannot free the slot or make
a second target eligible.

### BW-SR-05 Current state and obligations

For withdrawal recovery, carry forward replay floors, consent restrictions,
withdrawal identity, commitments, pending SAR duties, signing records and
applicable WT decisions. A valid old checkpoint cannot prove later duties
absent. Recover hidden later state or block withdrawal resumption; later consent
cannot clear pending rescue delivery.

### BW-SR-06 Withdrawal and signing safety

Preserve transaction review, unanimous approval, SAR acknowledgment, digging,
and signing gates. Preserve the checkpoint proposal's conservative delay floor
and one saved recovery draw. Do not credit old traffic, redraw on retry, reuse
a MuSig2 nonce, erase emitted fragments or restart uncertain signing as unused.
Resume an interrupted withdrawal only after its required state and evidence
have been recovered.

### BW-SR-07 Consent continuity

Preserve consent state and pending obligations under
[SPEC Section 16.7](../../spec/SPEC.md#167-consent-rotation).
A stale backup cannot restore an invalidated answer; required private enrollment
and trusted ST confirmation precede withdrawal. The consent set alone cannot
authorize lifecycle changes, and prompts or receipts cannot reveal or test it.
Any accepted exposure needs an explicit reduced claim.

### BW-SR-08 Confidentiality and duress observability

Transfer private material only in authenticated, target-bound encrypted
envelopes; keep keys, nonces, mysteries, consent answers, and rescue plaintext
out of public records and diagnostics. Preserve SPEC Sections 16.4–16.6 on
placeholder delivery, exact acknowledgment, deadlines, retries, and observable
errors. Lifecycle handling cannot disclose classification or cancel committed
rescue; visible maintenance activity is outside that protocol guarantee.

### BW-SR-09 Durable identity replacement

Commit Boomletwo's activation and exact certificate before output. Recipients
commit the accepted key and certificate together before acknowledgment or new
actions. Exact retries recover the recorded result without reinstalling private
state or clearing replay records.

### BW-SR-10 Activation dependencies

Offline activation requires Boomletwo, Iso with the normal key, and the paired
ST. Certificate delivery requires the user to move Boomletwo to Niso.
Withdrawal continuation additionally requires WT recovery evidence and the
setup-bound SAR's exact receipt for the first fresh ordinary placeholder.
Missing prerequisites stall the relevant saved operation. Activation and
recipient installation use durable local state and exact recovery outputs.

### BW-SR-11 Backup replacement

At most one inactive backup may remain eligible. Exclude the old target before
replacement, including delayed imports, issued receipts, and restored state.
An unresolved import occupies its slot. Replenishment binds the new source,
target, and predecessor; otherwise block or specify setup migration.

### BW-SR-12 Reviewable authorization

Setup normal-key authorization binds the designated backup. The user requests
activation on Iso and reviews the exact setup and key pair on the trusted ST.
Boomletwo requires the fresh normal-key signature and authenticated ST answer
before committing the certificate. Specify cancellation and resumption after
credential loss. User interaction preserves withdrawal and rescue duties.

### BW-SR-13 Resource and storage bounds

Set byte, nesting, proof, retry, and persistent-storage limits; reserve journal
and receipt capacity before irreversible steps. Invalid input, exact retries,
capacity exhaustion, interrupted writes, and counter overflow cannot change
authority or evict required evidence. Exact retries cannot consume new attempts
or cause unbounded writes. Measure endurance and availability limits.

### BW-SR-14 Device identity and compatibility

Keep physical management identity distinct from the copied peer key and bind
it through import; a copied-key signature alone cannot identify a device.
Reject unsupported profiles. Counters need protected state, not only wire fields.

### BW-SR-15 Emitted outputs and migration

Account for signatures, fragments, commitments, and receipts emitted before
activation, including concealed outputs. If migrating, bind review to the new
descriptor and define spending authority, confirmation, competing-spend,
reorganization, and later-deposit rules. Track funds still reachable through
the old setup.

### BW-SR-16 Cancellation and completion

Define durable outcomes and safe cancellation at every interruption point.
Closing the connection invalidates an unapproved request. Cancellation of an
admitted attempt must invalidate its nonce before a different attempt can begin.
Retain accepted duress and outstanding SAR delivery when an attempt is
interrupted. A committed certificate remains retrievable and is never cancelled
by a lost acknowledgment. Name the services, storage, delivery and user actions
needed for completion and demonstrate availability under those assumptions.

## Required validation evidence

All cases are pending. Results must pin protocol and implementation or model
revisions, assumptions, explored bounds, and remaining limits. WT checkpoint
experiments do not validate this lifecycle. Model durable device state,
in-flight evidence, stale snapshots, and adversarial delivery; test hardware
rollback and storage assumptions separately.

| Case | Exercise and required result | Requirements |
| --- | --- | --- |
| BW-T01 | Activate offline with Iso authorization and the paired ST, then move Boomletwo to Niso. Deliver the exact saved certificate and verify each recipient accepts future actions only under the replacement key. | 01, 02, 09, 10, 12 |
| BW-T02 | Send unsigned starts, replay an Iso signature after closing its connection or resetting Boomletwo, replay an ST answer for another nonce, and substitute setup or key fields. Reject unauthorized transitions. Unsigned starts produce only a volatile challenge. | 02, 03, 12, 14 |
| BW-T03 | Interrupt each import, activation and recipient-installation write or reply. Before accepted normal-key authorization, establish a new connection and obtain a fresh nonce. After acceptance, recover the saved query or committed result. Block ambiguous outcomes. | 01, 04, 09, 16 |
| BW-T04 | Lose `BackupDone`, retry, conflict imports, and race targets; keep one reservation and successor. | 03, 04, 11 |
| BW-T05 | Hide later duress, WT, consent, or signing state behind a valid old snapshot; recover duties or block. | 05, 07, 15 |
| BW-T06 | Restore a recipient's predecessor mapping or replay a certificate after replacement; retain the committed accepted key and exact result. | 01, 09, 11, 14 |
| BW-T07 | Try historical-pong credit, redraws, nonce reuse, transaction substitution, and fragment loss; preserve gates. | 05, 06, 15 |
| BW-T08 | Try stale consent and target substitution; inspect records for secret disclosure. | 07, 08, 12, 14 |
| BW-T09 | Compare safe and duress activation and continuation under retries and failures; preserve sticky duress, require the first fresh ordinary placeholder's exact SAR receipt even after reached, and retain identical acknowledgment observations. | 02, 05, 06, 08, 13 |
| BW-T10 | Exceed input, retry, storage, and counter bounds; preserve authority and required evidence, and measure costs. | 04, 13 |
| BW-T11 | Withhold receipt or acknowledgment and attempt cancellation; preserve authority and conditional completion. | 04, 09, 16 |
| BW-T12 | Replenish and conceal an old signed spend during migration; enforce eligibility and old-setup exposure. | 11, 14, 15 |

The bounded activation model in the checkpoint proposal covers abstract duress,
ordinary placeholder discharge and recipient-installation ordering. The
validation cases above additionally require exact wire, device, import and
withdrawal-recovery evidence.

An unmet requirement blocks adoption or requires an explicit revision of the
security claim.

## Decisions and integration

- Produce signed and encrypted activation vectors. Specify recovery package
  bounds and validate protected lifecycle writes and exact retry outputs.
- Specify ST authentication and review, recipient installation, channel changes
  and distribution of the saved certificate in SPEC. Retain the authenticated
  original Boomlet key and setup ID on ST and associate that binding with the
  SAR rescue registration during setup finalization.
- Finish interrupted-withdrawal recovery, earlier-duty recovery and signing
  disposition with the checkpoint proposal, including the first ordinary
  placeholder delivery gate.
- Define backup replenishment and cancellation before certificate commitment.

Adoption requires updates to SPEC Sections 7, 9–10, 12–13, 15–18, and 21–22;
wire schemas and vectors; setup and withdrawal contracts and source diagrams;
DESIGN and GLOSSARY; DG-04/DG-39 entries; and an ADR for authority and
compatibility decisions. Validation of the activation procedure and recipient
installation remains pending.
