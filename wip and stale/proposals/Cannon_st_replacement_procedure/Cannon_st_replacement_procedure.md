# Cannon Secure Terminal replacement procedure

| Item | Value |
| --- | --- |
| Status | Adopted in [SPEC §18.7](../../../spec/SPEC.md#187-st-replacement). Implementation validation is pending. |
| Draft | Dec 10, 2026 · @Erik |
| Baseline | `cogwheel26/boomerang_design` @ `boomletwo-activation` (0f6cd90) |

User starts ST replacement on offline Iso. Iso authorizes the change with
the normal key and relays the new ST key and Boomlet's signed installation
report.

## Preconditions

User connects the active Boomlet to Iso and has a new ST available. Boomlet
must be in `BOOMLET_READY` and `IDLE`, with no `approved_withdrawal_id`. If
ST is lost during `DIGGING`, User must complete withdrawal abandonment and
return to `IDLE` before re-pairing. User leaves Boomletwo disconnected. An
inactive backup holds no ST key.

Setup and replacement use the trusted Iso key relay from SPEC §13.3. ST keeps
its own identity private key, the active Boomlet's identity public key, and
`normal_pubkey` as its pairing state.

## Replacement steps

[ST replacement sequence diagram](../../../diagrams/ancillary/st_replacement_diagram.puml)

1. User starts replacement on Iso and enters the setup's recovery inputs.
   Iso reconstructs `normal_privkey_0` under SPEC §9.7.1, keeps it for the
   session, and prompts User to present the new ST's key.
2. User selects the key display on the new ST. The new ST generates its
   identity key and durably stores the private key before displaying
   `st_new_pubkey`. Iso scans `st_new_pubkey`.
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

   On acceptance, Boomlet signs and returns the installation report with the
   installed ST key and its stored x-only `normal_pubkey`.
5. Iso checks that the report's signer matches the Boomlet identity key from
   message 6 and relays the report unchanged to ST. ST verifies the Boomlet
   signature, validates the report and key encodings, and checks that
   `st_new_pubkey` matches its own identity key. ST durably records
   `boomlet_identity_pubkey` from the signer and `normal_pubkey` from the signed
   content before displaying paired. If a check fails, ST records no pairing,
   displays failed, and stays new.

   After failure, User selects the key display on the same ST and Iso
   resumes at the scan with the normal key it still holds. The new
   statement uses the next counter.
6. User should rotate the consent set through the new ST under SPEC §16.7.

## Message definitions

The numbered messages match the sequence diagram. Parenthesized fields form
an ordered canonical tuple, including single-field tuples. Signed messages
are sent as signed objects. Each `magic` field is ASCII `text` fixed to the
literal shown. Identity public keys are canonical compressed secp256k1 points.
Iso and ST exchange messages by QR. User inputs and displays are local to the
named device.

The normal key authenticates every Iso → Boomlet message. Boomlet signs the
installation report with its identity key. ST relies on the trusted Iso relay
from SPEC §13.3 to identify the intended Boomlet.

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

StReplacementInstalled = (
  magic: "st_replacement_installed",
  st_new_pubkey: bytes33,
  normal_pubkey: bytes32
)

st_replacement_installed_signed_by_boomlet := sign_message(
  boomlet_identity_privkey, "Boomerang/st/replacement_installed", st_replacement_installed)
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
| 8 | `StReplacementBoomletIsoMessage2` | Boomlet → Iso | `SignedMessage<StReplacementInstalled>` signed by Boomlet |
| 9 | `StReplacementIsoStMessage1` | Iso → ST | `SignedMessage<StReplacementInstalled>` from step 8, relayed unchanged |
| 10 | `StReplacementStOutput1` | ST → User | `(magic: "st_replacement_st_paired")` or `(magic: "st_replacement_st_failed")` |

## Cancellation

User cancels by discarding the signed statement on Iso before sending
message 7. A signed but undelivered copy remains usable under the counter
rule until Boomlet accepts a higher counter. The installation write is the
commitment point under SPEC §18.6.

## Retries and interrupted rotation

If the report is lost after commit, Iso retries the same signed statement.
At the installed counter and ST key, Boomlet returns a report with the same
content without a write and preserves newer queries.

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
| SPEC §7 | Add the protected Boomlet field `st_pairing_counter: u32`, initialized to `0`. A new ST records one pairing: the Boomlet identity key and `normal_pubkey` from Boomlet's signed installation report. |
| SPEC §§9.3 and 10 | Add `Boomerang/st/replacement_start`, `Boomerang/st/replacement_statement`, `Boomerang/st/replacement_installed`, their tuples and type IDs. |
| SPEC §13.10 | Remove `st_identity_public_key` from `BoomletBackupState`. |
| SPEC §16.7 | Boomletwo no longer verifies the ST approval signature in the backup packet. |
| SPEC §18 | Add the replacement procedure. |
| Boomletwo activation | Deliver the ST key under `Boomerang/boomletwo/activation_st_key` with a fresh Boomletwo nonce. An activated Boomletwo replaces its ST through this procedure with its own identity key. |

## Validation cases

| Case | Exercise | Required result |
| --- | --- | --- |
| ST-T01 | Pair the new ST, restart it, then run transaction review and an ordinary duress check. | ST retains the report's signer identity key and `normal_pubkey`. Both operations work. Boomlet rejects new messages authenticated under the former ST key. |
| ST-T02 | Modify `normal_pubkey` in a signed report, or send Iso a report signed by a Boomlet other than the one named in message 6. | ST rejects the modified report. Iso rejects the unexpected signer. |
| ST-T03 | Present an unsigned or wrongly signed start or statement, a statement naming another Boomlet, a lower counter, an equal counter with a different ST key, or a malformed key. | Boomlet rejects each input without changing state. |
| ST-T04 | Replace ST with each stored value of `under_duress`. | The flag carries forward. Both values use the same messages and lengths. |
| ST-T05 | Replay an older statement after a later replacement. | Boomlet rejects the older counter. |
| ST-T06 | Lose the report after commit and retry at the same counter for the installed key. | Boomlet returns a report with the same content without a write and preserves newer queries. |
| ST-T07 | Replace ST while a rotation awaits new-set input. | Boomlet retires the input, preserves its approval and recorded duress, and leaves `consent_counter` unchanged. |
| ST-T08 | Replace ST while a committed rotation awaits Boomletwo's receipt. | Replacement succeeds. Boomletwo later accepts the exact saved packet under Boomlet's signature. |
| ST-T09 | Rotate through the new ST with Boomletwo present. | The rotation completes on both devices. |
| ST-T10 | Scan a spare ST's key and then relay the report to the intended ST. | The intended ST displays failure and records no pairing. Rerunning with the intended ST and a higher counter succeeds. |
| ST-T11 | Present an earlier replacement statement naming the source Boomlet to Boomletwo while inactive, during activation, and after activation. | Rejected in every case. Inactive Boomletwo fails the readiness check. Activation accepts only its own domain and nonce. An activated Boomletwo requires its own identity key in the statement. |

## Rejected alternatives

| Rejected option | Reason |
| --- | --- |
| B. Backup ST paired at setup | Adds a second live ST key and does not cover losing both STs |
| C. Consent-set authorization | Rejected in ADR 0009. It also turns the duress answer into a pass/fail oracle. |
| D. Peer quorum endorsement | Needs other peers to be live for a local fix and leaks maintenance metadata |
| E. Inactive backup as approver | A copy of the same peer's state, so it is not an independent factor |
| F. Fresh setup + fund rollover | Not used as the replacement procedure |
| G. Delayed effect | Boomlet has no trustworthy clock in IDLE |
