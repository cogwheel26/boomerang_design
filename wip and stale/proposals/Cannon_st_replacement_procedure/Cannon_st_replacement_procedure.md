# Cannon Secure Terminal replacement procedure

| Item | Value |
| --- | --- |
| Status | Proposed. SPEC adoption and validation are pending. |
| Draft | Dec 10, 2026 · @Erik |
| Baseline | `cogwheel26/boomerang_design` @ `boomletwo-activation` (0f6cd90) |

User starts ST replacement on offline Iso. Iso authorizes the change with
the normal key and relays the identity keys between the active Boomlet and
the new ST.

## Preconditions

User connects the active Boomlet to Iso and has a blank ST available. Boomlet
must be in `BOOMLET_READY` and `IDLE`, with no `approved_withdrawal_id`. If
ST is lost during `DIGGING`, User must complete withdrawal abandonment and
return to `IDLE` before re-pairing. User leaves Boomletwo disconnected. An
inactive backup holds no ST key.

Setup and replacement use the trusted Iso key relay from SPEC §13.3. ST keeps
its own identity private key and the active Boomlet's identity public key as
its pairing state.

## Replacement steps

[ST replacement sequence diagram](st_replacement_diagram.puml)

1. User starts replacement on Iso and enters the setup's recovery inputs.
   Iso reconstructs `normal_privkey_0` under SPEC §9.7.1, keeps it for the
   session, and prompts User to present the new ST's key.
2. User selects the key display on the new ST. An unpaired ST generates
   an identity key if it has none and durably stores the private key before
   display. Each selection on an unpaired ST displays the same key. A paired
   ST never displays a replacement key. Iso scans `st_new_pubkey`.
3. Iso signs and sends the start. Boomlet verifies the signature against its
   stored normal key and requires `BOOMLET_READY`, `IDLE`, and no
   `approved_withdrawal_id`. It returns `boomlet_identity_pubkey` and
   `st_pairing_counter` without changing state. An inactive Boomletwo rejects
   the signed start and any replacement statement at the `BOOMLET_READY` check.
4. Iso sends a signed statement with the counter from the reply plus one.
   Boomlet verifies the normal-key signature, checks that the statement
   names its own identity key and a canonical ST key, and rechecks readiness,
   `IDLE`, and the absence of `approved_withdrawal_id`. It serializes the
   counter check and write with its state transitions.

   - If the counter is higher, Boomlet installs the ST key and stores the
     counter in one durable write. It clears outstanding ST nonces, volatile
     queries, and channel caches and retires any rotation still awaiting
     new-set input. It preserves the consent set, `consent_counter`,
     `under_duress`, and delivery duties.
   - If the counter equals the stored value and the statement names the
     installed ST key, Boomlet accepts the retry without a write.
   - Boomlet rejects other counter and key combinations.

   On acceptance, Boomlet returns the installed acknowledgment.
5. After receiving `st_replacement_installed` from Boomlet, Iso relays the
   scanned ST key and the Boomlet key from message 6 to ST.
   ST checks the Boomlet key encoding and requires `st_new_pubkey` to equal
   the public key derived from its own identity private key. An unpaired ST
   durably records the Boomlet key and displays paired. A paired ST accepts
   only an exact repeat of its pairing and displays paired again. On failure
   ST records nothing and displays failed.

   After failure, User presents the intended ST and selects its key display
   again. Iso resumes at the scan with the normal key it still holds. The new
   statement uses the next counter and replaces the mistaken key on Boomlet.
6. User should rotate the consent set through the new ST under SPEC §16.7.

## Message definitions

The numbered messages match the sequence diagram. Parenthesized fields form
an ordered canonical tuple, including single-field tuples. Signed messages
are sent as signed objects. Each `magic` field is ASCII `text` fixed to the
literal shown. Identity public keys are canonical compressed secp256k1 points.
Iso and ST exchange messages by QR. User inputs and displays are local to the
named device.

The normal key authenticates every Iso → Boomlet message. Message 9 is
unsigned. A blank ST has no `normal_pubkey` and relies on the trusted Iso
relay from SPEC §13.3, as at setup.

`network` is `mainnet`, `testnet`, `signet` or `regtest`. `account` and
`key_index` are `u32` values below 2³¹ and default to zero. `mnemonic` is
the setup's BIP39 phrase. `passphrase` follows the setup key derivation and
can be empty.

The normal-key signature uses the even-Y scalar and encodes its signer as
`0x02 || normal_pubkey_0`, where `normal_pubkey_0` is the stored x-only
public key. The target verifies the exact shape, signer, domain and active
`PROTOCOL_VERSION` under SPEC §§8 and 9.3.

```text
StReplacementStart = (magic: "st_replacement_start")

st_replacement_start_signed_by_normal_0 := sign_message(
  normal_privkey_0, "Boomerang/st/replacement_start", st_replacement_start)

StReplacementStatement = (
  st_new_pubkey: bytes33,
  boomlet_identity_pubkey: bytes33,
  st_pairing_counter: u32
)

st_replacement_statement_signed_by_normal_0 := sign_message(
  normal_privkey_0, "Boomerang/st/replacement_statement", st_replacement_statement)
```

| Step | Message | Sender → receiver | Exact payload |
| --- | --- | --- | --- |
| 1 | `StReplacementIsoInput1` | User → Iso | `(magic: "st_replacement_start", network: text, account: u32, key_index: u32, mnemonic: text, passphrase: text)` |
| 2 | `StReplacementIsoOutput1` | Iso → User | `(magic: "st_replacement_present_st_key")` |
| 3 | `StReplacementStInput1` | User → ST | `(magic: "st_replacement_display_st_key")` |
| 4 | `StReplacementStIsoMessage1` | ST → Iso | `(st_new_pubkey: bytes33)` |
| 5 | `StReplacementIsoBoomletMessage1` | Iso → Boomlet | `SignedMessage<StReplacementStart>` signed by the normal key |
| 6 | `StReplacementBoomletIsoMessage1` | Boomlet → Iso | `(boomlet_identity_pubkey: bytes33, st_pairing_counter: u32)` |
| 7 | `StReplacementIsoBoomletMessage2` | Iso → Boomlet | `SignedMessage<StReplacementStatement>` signed by the normal key, with the counter from step 6 plus one |
| 8 | `StReplacementBoomletIsoMessage2` | Boomlet → Iso | `(magic: "st_replacement_installed")` |
| 9 | `StReplacementIsoStMessage1` | Iso → ST | `(st_new_pubkey: bytes33, boomlet_identity_pubkey: bytes33)` |
| 10 | `StReplacementStOutput1` | ST → User | `(magic: "st_replacement_st_paired")` or `(magic: "st_replacement_st_failed")` |

## Cancellation

User cancels by discarding the signed statement on Iso before sending
message 7. A signed but undelivered copy remains usable under the counter
rule until Boomlet accepts a higher counter. The installation write is the
commitment point under SPEC §18.6.

## Retries and interrupted rotation

If the acknowledgment is lost after commit, Iso retries the same signed
statement. At the installed counter and ST key, Boomlet returns the same
acknowledgment without a write and preserves newer queries.

If Boomlet has recorded a rotation approval and still awaits new-set input,
the replacement write retires that input and its old queries and releases
the pause. Boomlet keeps the approval as history and preserves the consent
set, `consent_counter`, and recorded duress. A new rotation can start with a
fresh request.

A committed rotation awaiting its backup receipt can finish after
replacement. The backup accepts the exact saved packet under Boomlet's
signature.

## Simultaneous loss of Boomlet and ST

Inactive Boomletwo holds no ST key. Activation obtains the current ST key
in its own normal-key-signed message. If both Boomlet and ST are lost,
activation still needs to define how a new ST obtains the source Boomlet
identity public key it needs to verify `signed_replacement`.

## Integration changes

| Area | Proposed change |
| --- | --- |
| SPEC §§9.3 and 10 | Add `Boomerang/st/replacement_start`, `Boomerang/st/replacement_statement`, and the two ordered tuples. |
| SPEC §18 | Specify the replacement procedure. |
| Boomlet state | Add the persistent `st_pairing_counter: u32` field. Setup initializes it to `0`. |
| SPEC §16.7 step 6 | Boomletwo authenticates the rotation packet under Boomlet's signature only. Boomlet verifies the ST approval. |
| `BoomletBackupState` | Remove `st_identity_public_key`. |
| Boomletwo activation | Boomletwo receives the current ST public key in its own normal-key-signed message under `Boomerang/boomletwo/activation_st_key`, bound to a fresh Boomletwo nonce for the activation connection. It rejects `StReplacementStatement` while inactive or activating. After activation, Boomletwo is the active Boomlet, starts its own `st_pairing_counter` at `0`, and replaces its ST through this procedure. It requires the statement to name its own identity key and rejects statements naming the imported source key. |

## Validation cases

| Case | Exercise | Required result |
| --- | --- | --- |
| ST-T01 | Re-pair, then run transaction review and an ordinary duress check through the new ST. | Both operations work. Boomlet rejects new messages authenticated under the former ST key. |
| ST-T02 | Substitute a look-alike device or alter the Boomlet key received through the trusted relay. | ST can record a substitute Boomlet key when the relayed pair names its own ST key. Identifying the intended Boomlet depends on trusted device attachment and key relay. |
| ST-T03 | Present an unsigned or wrongly signed start or statement, a statement naming another Boomlet, a lower counter, an equal counter with a different ST key, or a malformed key. | Boomlet rejects each input without changing state. |
| ST-T04 | Replace ST with each stored value of `under_duress`. | The flag carries forward. Both values use the same messages and lengths. |
| ST-T05 | Replay an older statement after a later replacement. | Boomlet rejects the older counter. |
| ST-T06 | Lose the acknowledgment after commit and retry at the same counter for the installed key. | Boomlet returns the same acknowledgment without a write and preserves newer queries. |
| ST-T07 | Replace ST while a rotation awaits new-set input. | Boomlet retires the input, preserves its approval and recorded duress, and leaves `consent_counter` unchanged. |
| ST-T08 | Replace ST while a committed rotation awaits Boomletwo's receipt. | Replacement succeeds. Boomletwo later accepts the exact saved packet under Boomlet's signature. |
| ST-T09 | Rotate through the new ST with Boomletwo present. | The rotation completes on both devices. |
| ST-T10 | Scan a spare ST's key and then relay the pair to the intended ST. | The intended ST displays failure and records nothing. Rerunning with its key and a higher counter succeeds. |
| ST-T11 | Present a paired ST, or relay a different key pair to it. | It displays no replacement key and rejects a different pair. An exact repeat displays paired. |
| ST-T12 | Present an earlier replacement statement naming the source Boomlet to Boomletwo while inactive, during activation, and after activation. | Rejected in every case. Inactive Boomletwo fails the readiness check. Activation accepts only its own domain and nonce. An activated Boomletwo requires its own identity key in the statement. |

## Rejected alternatives

| Rejected option | Reason |
| --- | --- |
| B. Backup ST paired at setup | Adds a second live ST key and does not cover losing both STs |
| C. Consent-set authorization | Rejected in ADR 0009. It also turns the duress answer into a pass/fail oracle. |
| D. Peer quorum endorsement | Needs other peers to be live for a local fix and leaks maintenance metadata |
| E. Inactive backup as approver | A copy of the same peer's state, so it is not an independent factor |
| F. Fresh setup + fund rollover | Not used as the replacement procedure |
| G. Delayed effect | Boomlet has no trustworthy clock in IDLE |
