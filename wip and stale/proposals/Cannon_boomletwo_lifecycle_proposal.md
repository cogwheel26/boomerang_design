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
remains open in this standalone lifecycle. The
[WT failover profile](wt_failover/boomlet_rollover.md) has its own activation
procedure and derives current recovery state from a synchronous replica.

## Proposed lifecycle

Boomletwo moves through `EMPTY`, `BACKUP_INACTIVE`, `ACTIVATING`, and
`BOOMLET_READY`. It performs the Boomlet role in `BOOMLET_READY`.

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
   The user supplies the inputs for Iso to reconstruct `normal_privkey_0`.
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
6. Iso relays the query packet unchanged to ST across the air gap. ST verifies
   the inner signature using the enrolled Boomlet public key. It uses the
   Boomletwo key from that signed message to authenticate the query, checks the
   setup ID and key pair, and keeps the verified inner message with the query.
7. ST displays the setup, replacement operation and stored consent counter
   under ADR 0010, then
   requests confirmation and presents the fresh duress challenge under SPEC
   Section 16.2.
8. The user confirms the replacement on ST and answers the challenge. A refusal
   stays local to ST. Boomletwo remains `ACTIVATING` and resumption returns the
   same saved query.
9. ST signs the activation nonce, digest of the exact query packet, user
   confirmation and five original challenge indices. It encrypts the signed
   response for Boomletwo, saves the exact envelope and sends it to Iso.
10. Iso relays the response envelope unchanged to Boomletwo.
11. Boomletwo verifies the envelope and ST signature, confirmation, nonce,
    query digest and indices against its saved attempt. It combines the
    mismatch result with its saved `under_duress` flag using OR.
    While still attached to Iso, it signs the exact saved inner message with
    its own identity key and atomically commits `BOOMLET_READY`, consumption of
    the ST response, the exact replacement certificate, the resulting
    `under_duress` flag and a pending ordinary placeholder delivery gate.
    It returns the committed status and certificate to Iso. Both valid answer
    results follow the same flow and set the same gate. Restart and exact
    retries recover the saved result and preserve the flag and gate.
12. Iso relays the certificate to ST. ST matches its inner signed message to
    the query it approved, verifies the outer signature with Boomletwo's key,
    and commits that key as its paired Boomlet key with the certificate.
13. ST prompts the user to connect Boomletwo to Niso.
14. The user follows the prompt and requests certificate delivery on Niso.
15. Niso requests the saved certificate from Boomletwo.
16. Boomletwo returns the saved certificate and a WT-encrypted delivery
    envelope. It signs a `PaddedMessage` containing the certificate digest and
    the SAR-encrypted certificate before encrypting it for WT.
17. Niso relays the whole packet to WT. WT verifies the certificate and opens
    the envelope with the certified replacement key. It checks the signed
    digest before installing the key and forwarding the certificate or SAR
    padding.
18. WT sends its signed installation receipt to Niso.
19. Niso prevalidates the receipt and relays it unchanged to Boomletwo. Boomletwo
    verifies the expected signer, setup ID and digest of the saved certificate
    before recording installation for that signer.
20. WT sends the verified certificate to each other peer.
21. Each peer returns its saved result for an exact retained certificate
    before applying new-certificate checks. It verifies both domains,
    signatures, setup binding and key fields. The inner signer must equal the
    peer's currently accepted key. The outer signer must equal the replacement's
    Boomletwo key. The recipient rejects a second replacement for the slot and
    a target key equal by x-coordinate to the source or another peer's original
    or accepted key in its authenticated setup records.
    It signs an installation receipt over the setup ID and SHA-256 digest of
    the complete canonical certificate. It atomically stores the receipt,
    accepted identity and exact certificate before returning the receipt to
    WT or processing a subsequent action. It accepts new protocol actions
    for that peer only under Boomletwo's key.
22. WT checks each peer's receipt and relays it unchanged to Niso.
23. Niso prevalidates and relays the receipt to Boomletwo, which verifies it
    as in step 19 using the other peer's accepted key.

WT forwards the padding, setup ID and replacement key to the setup-bound SAR
in step 24. SAR opens and verifies the certificate and returns its signed receipt
encrypted for Boomletwo through WT and Niso in steps 25–27.

Iso holds activation working state in volatile memory while powered on.
Boomletwo discards an unapproved request when the Iso connection closes or
Boomletwo resets. To recover before normal-key authorization, the user starts
on a new connection and Iso signs a new request. After normal-key authorization,
the user can resume from Boomletwo's durable `ACTIVATING` state and retrieve the
exact saved ST query packet. After activation commits, Boomletwo reports
completion.

Boomletwo verifies the normal-key authorization and ST response locally. The
ST query packet carries `signed_replacement` and an envelope authenticated with
the `boomletwo_activation_st_query` context. The certificate wraps that same
`signed_replacement` in the `key_acceptance` signature used by recipients.
The inactive source-key restriction in SPEC Section 16.7
gains only the specific replacement signature defined here; host-supplied
arbitrary source-key operations remain forbidden.

Boomletwo uses its own identity key in the Boomlet role. Rotation and cleanup
follow the rules for a peer without an inactive backup once earlier obligations
are settled. Recipients use the installed key for new actions and channels.
Recovery retains the original approvals that bind `approved_withdrawal_id` and
verifies historical evidence in its recorded context. SAR retains the rescue
registration and replay records. [SPEC identity replacement](../../spec/SPEC.md#185-boomletwo)

Boomletwo requests a fresh duress response through ST as part of activation.
The response records a new duress signal. Earlier rescue duties retain their
delivery requirements. Resuming a withdrawal requires authenticated phase
evidence, recovery of outstanding duties and signing state, and fresh signing
sessions for an eligible restart.

### Withdrawal continuation and duress delivery

Once Boomletwo has authenticated current withdrawal state and recovered its
earlier rescue duties, deliver the activation signal through the ordinary channel.

1. Boomletwo verifies historical signatures under the recorded identities and
   checks WT authority and setup binding. It installs authenticated recovery
   state while preserving its replacement identity, activation record and
   pending delivery gate. It combines the stored and recovered duress flags
   and the activation-check mismatch using OR. It retains consent and replay
   restrictions, exact earlier duties and the conservative digging floor.
   Historical exchanges restore state without earning new counter progress.
   Boomletwo saves a fresh next-sequence ping signed under its replacement
   identity, including a newly encrypted ordinary withdrawal placeholder
   generated from `under_duress`. It binds the delivery gate to that exact
   placeholder and `approved_withdrawal_id` before sending the ping, including
   when the recovered state is already reached or has an all-reached collection.
2. WT forwards the placeholder under the replacement identity to the setup-bound
   SAR using the ordinary withdrawal context and replay rules in SPEC Section 15.7.
3. SAR processes the placeholder under the replacement identity and returns the
   exact receipt to WT using the ordinary replay rules and fixed acknowledgment
   behavior.
4. WT relays the receipt to Boomletwo. Receipt-only delivery can complete
   independently of another full pong round.
5. Boomletwo verifies the SAR signature and exact saved placeholder before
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

The backup designation is fixed for the setup. A different backup requires a
fresh setup. An ambiguous import retains the target reservation.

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
and signing gates. Preserve at least the authenticated remaining delay. Save
any recovery draw before use. Do not credit old traffic, redraw on retry, reuse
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

Only the designated backup may activate for its setup. Delayed imports,
issued receipts and restored state must preserve that designation. An
unresolved import occupies its slot. A different backup is authorized in a
fresh setup.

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
revisions, assumptions, explored bounds, and remaining limits. Model durable
device state, in-flight evidence, stale snapshots and adversarial delivery.
Test hardware rollback and storage assumptions separately.

| Case | Exercise and required result | Requirements |
| --- | --- | --- |
| BW-T01 | Lose the original Boomlet after setup. Activate offline with Iso and the paired ST. Verify `BOOMLET_READY` and ST's installed key, then follow ST's prompt to connect to Niso and deliver the certificate. Verify normal withdrawal and rotation under the replacement identity. | 01, 02, 09, 10, 12 |
| BW-T02 | Send unsigned starts, replay an Iso signature after a connection reset, replay an ST answer for another nonce, or substitute setup or key fields. Reject unauthorized transitions. Unsigned starts produce only a volatile challenge. | 02, 03, 12, 14 |
| BW-T03 | Interrupt each import, activation and recipient-installation write or reply. Before accepted normal-key authorization, establish a new connection and obtain a fresh nonce. After acceptance, recover the saved query or committed result. Block ambiguous outcomes. | 01, 04, 09, 16 |
| BW-T04 | Lose `BackupDone`, retry, conflict imports, and race targets; keep one reservation and successor. | 03, 04, 11 |
| BW-T05 | Hide later duress, WT, consent, or signing state behind a valid old snapshot; recover duties or block. | 05, 07, 15 |
| BW-T06 | Restore a recipient's predecessor mapping or replay a certificate after replacement; retain the committed accepted key and exact result. | 01, 09, 11, 14 |
| BW-T07 | Try historical-pong credit, redraws, nonce reuse, transaction substitution, and fragment loss; preserve gates. | 05, 06, 15 |
| BW-T08 | Try stale consent and target substitution; inspect records for secret disclosure. | 07, 08, 12, 14 |
| BW-T09 | Compare safe and duress activation and continuation under retries and failures; preserve sticky duress, require the first fresh ordinary placeholder's exact SAR receipt even after reached, and retain identical acknowledgment observations. | 02, 05, 06, 08, 13 |
| BW-T10 | Exceed input, retry, storage, and counter bounds; preserve authority and required evidence, and measure costs. | 04, 13 |
| BW-T11 | Withhold an installation receipt or supply a mismatched one through Niso, then attempt cancellation. Boomletwo leaves that recipient unconfirmed and retains the committed activation. | 04, 09, 16 |
| BW-T12 | Attempt to authorize a different backup in the same setup, then migrate with an old signed spend concealed. Keep backup authorization setup-bound and account for the old signed spend. | 11, 14, 15 |

An unmet requirement blocks adoption or requires an explicit revision of the
security claim.

## Decisions and integration

- Produce signed and encrypted activation vectors. Specify recovery package
  bounds and validate protected lifecycle writes and exact retry outputs.
- Specify ST authentication and review, recipient installation, channel changes
  and distribution of the saved certificate in SPEC. Retain the authenticated
  original Boomlet key and setup ID on ST and associate that binding with the
  SAR rescue registration during setup finalization.
- Define interrupted-withdrawal recovery, earlier-duty recovery and signing
  disposition, including the first ordinary placeholder delivery gate.
- Define cancellation before certificate commitment.

Adoption requires updates to SPEC Sections 7, 9–10, 12–13, 15–18, and 21–22;
wire schemas and vectors; setup and withdrawal contracts and source diagrams;
DESIGN and GLOSSARY; DG-04/DG-39 entries; and an ADR for authority and
compatibility decisions. Validation of the activation procedure and recipient
installation remains pending.

## Integration checklist

### Adoption decisions

- [ ] Verify the single accepted identity requirement against staggered
  certificate delivery and a returning original. Each recipient changes its
  accepted identity at installation. The original can still sign locally with
  Iso if it already holds the required evidence. [SPEC §18.5](../../spec/SPEC.md#185-boomletwo)
- [ ] Define which existing setups are eligible. Specify how they obtain the
  authenticated ST and SAR setup bindings if those bindings are missing, how
  mixed protocol versions behave, and when users need a fresh setup.
- [ ] Decide when an attempt may be cancelled after Iso authorization and before
  certificate commitment and what happens if the paired ST later needs replacement.
  Make the confirmation on ST reflect the agreed cancellation boundary.

### Setup and wire definitions

- [ ] Specify activation as an ancillary procedure for a completed setup. Add a
  reference from the backup procedure and put the four lifecycle states, saved
  outputs and recipient identity records in the SPEC state definitions.
  [SPEC state](../../spec/SPEC.md#7-state)
- [ ] Integrate the target-bound backup import and signed skip paths. Reserve
  one target before export. Atomically save `BACKUP_INACTIVE`, the imported
  state and the exact `BackupDone`. Retain the reservation on ambiguous import.
  Align the final setup gate with both outcomes. [SPEC §13.10](../../spec/SPEC.md#1310-boomletwo-backup)
- [ ] Give the paired ST the authenticated setup ID and original Boomlet key.
  Bind the same pair to the SAR rescue registration during finalization.
- [ ] Register the activation schemas and operation names. Specify canonical
  field order, widths, limits, signing domains, signer encodings, directional
  ST envelopes, and the exact byte inputs to query and certificate digests.
  Confirm proposed schema ID `60` is free in the selected protocol profile.
  Distinguish the `key_replacement` signature in the ST query from its
  `boomletwo_activation_st_query` envelope context and the certificate's
  `key_acceptance` signature. [SPEC cryptographic profile](../../spec/SPEC.md#9-cryptographic-profile)
- [ ] Derive limits for every message and envelope before transport framing.
  Check variable text bounds, nesting and receive limits before allocation.
  `ReplacementContent` encodes to 115 bytes and its `signed_replacement`
  wrapper to 269 bytes. The full query, response envelope, certificate and
  signed installation receipt are 1,096, 328, 422 and 232 bytes respectively.
  [SPEC canonical encoding and limits](../../spec/SPEC.md#8-canonical-data-model)

### Device and recipient integration

- [ ] Start when the user requests activation on Iso and supplies the inputs
  for normal-key reconstruction. Keep Iso's working state volatile, including
  the reconstructed key. Sign the setup ID, both identity keys and the
  connection-bound nonce using the normal key's even-Y signer encoding.
- [ ] Keep unsigned starts volatile. Return the same request on an exact
  retry within the connection and discard it on disconnect or reset. Verify the
  current request and signature before reserving durable storage or using the
  imported identity key. Commit `ACTIVATING` and the exact ST query together.
- [ ] Have ST authenticate the query against its setup binding, display the
  setup, replacement and consent counter, and obtain explicit confirmation and
  a fresh duress response. Preserve the exact display state and encrypted
  response on retries. [ADR 0010](../../adr/0010-consent-counter-display.md)
- [ ] Specify refusal and retry in `ACTIVATING`. ST keeps refusal local and
  Boomletwo retains the attempt. Resumption returns the same saved query.
  A valid ST response for that attempt is required to commit `BOOMLET_READY`.
- [ ] Verify the paired ST response, nonce, exact query digest, confirmation
  and five distinct original challenge indices. Atomically commit `BOOMLET_READY`,
  response consumption, the two-signature certificate, sticky duress and the
  pending ordinary placeholder gate. Use the same observable flow for valid
  safe and duress responses.
- [ ] Recover the saved query or committed result from Boomletwo after a power
  loss. Have Iso relay the committed certificate to ST. Have ST install the
  paired key before prompting the user to connect Boomletwo to Niso.
- [ ] Have the other peers, active WT and setup-bound SAR verify the
  certificate against their setup records. Commit the replacement key, exact
  certificate and signed receipt before acknowledging or accepting new actions
  under that key. Return the saved receipt on exact retry. Reject conflicting
  successors and target keys whose x-coordinate matches the source key or
  another peer's original or accepted key. Use the accepted key for future
  channels. Preserve historical verification keys, SAR registration and replay
  records. Have WT authenticate and unpack the delivery envelope, distribute
  the certificate to the other peers, and route the SAR padding using the
  setup binding. Relay peer and encrypted SAR receipts through WT to Niso for
  prevalidation and forwarding to Boomletwo.
  Have Boomletwo verify the expected signer, setup ID and full certificate
  digest before recording installation for that recipient.
- [ ] Update the consent rotation and paired reset rules for an activated
  replacement. Specify whether and how the existing rotation path without a
  backup applies. Limit activation's exception for the imported source key to
  the inner `key_replacement` signature for the accepted request.
  [SPEC consent rotation](../../spec/SPEC.md#167-consent-rotation)

### Withdrawal continuation

- [ ] Define recovery of current withdrawal state, the signed `TxCommit` and
  required phase evidence. Check WT authority and reconcile
  later consent, duress, rescue and signing records. Stall dependent actions
  when the required state or emitted outputs remain uncertain.
- [ ] Preserve earlier duties, consent and replay restrictions, the digging
  floor, and the disposition of valid fragments. Grant zero counter progress
  for historical exchanges. Require fresh signing nonces for an eligible restart.
- [ ] Bind the delivery gate to the first fresh ordinary placeholder signed
  under the replacement key. Require the exact setup-bound SAR receipt before
  further withdrawal progress, signing, fragment export or cleanup, including
  after reaching. Allow the steps needed to emit and acknowledge that placeholder
  while the gate is pending, including a permitted new withdrawal's ordinary
  commitment when there is no interrupted withdrawal to recover. Allow
  receipt-only delivery independently of another pong round.
- [ ] Align the withdrawal recovery procedures, diagrams and models with the
  offline commitment boundary. Boomletwo commits `BOOMLET_READY` with the gate pending
  before Niso distributes the certificate. The first ordinary placeholder
  carries activation duress to SAR. Preserve earlier duties and their receipts
  independently of this new gate.
- [ ] Verify concurrent activation at distinct peer positions and recovery with
  partial certificate delivery. Check receipt isolation, reuse of valid peer
  contributions, stalls caused by missing contributions and the applicable
  normal-key fallback milestone. [SPEC §11](../../spec/SPEC.md#11-descriptor)

### Verification and repository updates

- [ ] Publish conformance vectors for the activation messages, including
  signed and encrypted examples and exact retry outputs. Cover malformed sizes,
  wrong signers, domains or directions, substitutions, refusal and replay across
  Iso connections. [SPEC conformance requirements](../../spec/SPEC.md#21-conformance-requirements)
- [ ] Run `BW-T01` through `BW-T12` against the corresponding `BW-SR` requirements.
  Record the revisions, assumptions and bounds. Include power cuts around each
  durable write and reply, rollback, delayed or reordered delivery, a returning
  source, and equivalent safe and duress observations. Measure storage and
  retry costs on the target devices.
- [ ] Record the consequences of public certificate delivery, delayed SAR
  notification, relay withholding, stale consent after an interrupted rotation
  and loss of the paired ST. Verify ST displays the counter for the saved consent
  state and that recovery preserves newer recorded obligations.
- [ ] Reproduce any relied-on model results from the adoption revision with
  recorded dependencies and bounds. Identify results that require local files
  unavailable from a clean checkout.
- [ ] Update SPEC §§7–10, 12–13 and 15–22, the setup and withdrawal contracts and
  affected annotated source diagrams, DESIGN and GLOSSARY. Place the adopted
  activation diagram with the ancillary procedures, check its steps and message
  labels against the wire definitions, and verify links and anchors. Regenerate
  and check deterministic diagram and README outputs after editing base sources.
- [ ] Update the ADR index and record adoption after the normative changes land.
  Record proposed updates to DG-04, DG-39, AR-28, AR-71, AR-80, T-SE-02 and FM-31
  in the security model update note. Preserve partial resolutions and their
  fixing commits. Keep outstanding signing and recovery gaps open.
