# Cannon Secure Terminal replacement procedure

| Item | Value |
| --- | --- |
| Status | Proposed. SPEC adoption and validation are pending. |
| Draft | Dec 10, 2026 · @Erik |
| Baseline | `cogwheel26/boomerang_design` @ `boomletwo-activation` (0f6cd90) |

The user starts ST replacement on offline Iso. Iso authorizes the change
with the existing normal key and relays the active Boomlet's identity public
key to the new ST. If the setup has a designated inactive Boomletwo, the user
authorizes the same ST key on that device in a separate exchange.

## Preconditions

User connects the active Boomlet to Iso and has a blank ST available. Boomlet
must be in `BOOMLET_READY` and `IDLE`, with no `approved_withdrawal_id`. If
ST is lost during `DIGGING`, the user must complete withdrawal abandonment
and return to `IDLE` before re-pairing. A backup accepts replacement in
`BACKUP_INACTIVE`.

Setup and replacement use the trusted Iso key relay from SPEC §13.3. New ST
keeps its own identity private key and the active Boomlet's identity public
key as its pairing state.

## Replacement steps

[ST replacement sequence diagram](st_replacement_diagram.puml)

1. The user starts replacement on Iso and enters the setup's normal-key
   recovery inputs. Iso reconstructs the normal private key using SPEC §9.7.1
   and prompts the user to present the new ST's key QR.
2. The user selects the replacement key display on the new ST. An unpaired
   ST generates an identity key if it has none and durably stores the
   private key before displaying `st_new_pubkey` by QR. While unpaired,
   ST displays the same key on each selection. A paired ST never displays
   a replacement key. Iso scans the key QR, then requests a challenge
   from Boomlet.
3. Boomlet supplies its `setup_instance_id` and a fresh nonce for the current
   Iso connection. Iso signs the setup ID, the new ST public key and the nonce.
4. Boomlet verifies the normal-key signature, its setup ID and its outstanding
   nonce, validates the new ST public key, and rechecks that it is ready and idle.
   It consumes the nonce and atomically replaces the paired ST key. It clears
   outstanding ST nonces, volatile queries and channel caches. It preserves
   the consent set, counter, `under_duress` and recorded delivery duties.
   After commit, Boomlet returns its identity public key and a confirmation
   envelope encrypted for the new ST key.
5. Iso relays both fields to ST unchanged. ST validates the Boomlet key
   encoding and derives the Boomlet-to-ST channel keys using its own
   private key. ST decrypts the envelope with context
   `canonical_encode("st_replacement_confirmation")` and requires
   `magic: "st_replacement_installed"`. Only after those checks pass
   does an unpaired ST durably record the Boomlet key and display
   paired. A paired ST accepts a valid repeat of its own pairing and
   shows the same confirmation. It rejects a different Boomlet key.
   On failure, ST records nothing and displays failure.
6. Iso waits for the user to choose connected, no Boomletwo, or ST pairing
   failed. After a failure, the user opens a fresh Iso connection and
   restarts at step 1 with the intended ST. Boomlet installs the intended
   key in place of the mistaken key.
   Choosing no Boomletwo ends the Iso session. After seeing ST's pairing
   confirmation, the user attaches the designated backup if one exists
   and selects connected on Iso. Only that choice starts the backup
   exchange. Iso requests a challenge from Boomletwo, which supplies its
   own setup ID and nonce. Iso checks that the setup ID matches the one
   received from Boomlet, then signs a new authorization for the same
   `st_new_pubkey`. Boomletwo verifies the
   authorization against its own stored normal key, setup ID and connection
   nonce, validates the ST key, and rechecks its inactive role. It consumes
   the nonce and atomically replaces the paired ST key. It clears any
   outstanding ST nonces, volatile queries and channel caches and preserves
   its consent and delivery state. Boomletwo returns its own identity public
   key to Iso, which displays the backup pairing confirmation to the user.
   Boomletwo installs the key the user has already seen confirmed on ST.
7. The user should rotate the consent set through the new ST after pairing
   the applicable devices. Rotation begins with its ordinary current-set
   challenge under SPEC §16.7.

## Message definitions

The numbered messages match the sequence diagram. Parenthesized fields form
an ordered canonical tuple, including single-field tuples. A
`SignedMessage<StReplacementAuthorization>` is sent as the signed object.
Each `magic` field is ASCII `text` fixed to the literal shown. Identity
public keys are canonical compressed secp256k1 points. Iso and ST exchange
messages by QR. User inputs and displays are local to the named device.

`network` is `mainnet`, `testnet`, `signet` or `regtest`. `account` and
`key_index` are `u32` values below 2³¹ and default to zero. `mnemonic` is
the setup's BIP39 phrase. `passphrase` follows the setup key derivation and
can be empty.

The normal-key signature uses the even-Y scalar and encodes its signer as
`0x02 || normal_pubkey_0`, where `normal_pubkey_0` is the stored x-only
public key. The target verifies the exact shape, signer, domain and active
`PROTOCOL_VERSION` under SPEC §§8 and 9.3.

```text
StReplacementAuthorization = (
  setup_instance_id: bytes32,
  st_new_pubkey: bytes33,
  st_replacement_nonce: bytes32
)

st_replacement_authorization_signed_by_normal_0 := sign_message(
  normal_privkey_0,
  "Boomerang/st/replacement_authorization",
  st_replacement_authorization
)

st_replacement_confirmation := cbc_cmac_encrypt(
  channel_keys(boomlet_identity_privkey, "boomlet", st_new_pubkey, "st",
               boomlet_identity_pubkey, st_new_pubkey),
  canonical_encode("st_replacement_confirmation"),
  (magic: "st_replacement_installed")
)
```

| Step | Message | Sender → receiver | Exact payload |
| --- | --- | --- | --- |
| 1 | `StReplacementIsoInput1` | User → Iso | `(magic: "st_replacement_start", network: text, account: u32, key_index: u32, mnemonic: text, passphrase: text)` |
| 2 | `StReplacementIsoOutput1` | Iso → User | `(magic: "st_replacement_present_st_key")` |
| 3 | `StReplacementStInput1` | User → ST | `(magic: "st_replacement_display_st_key")` |
| 4 | `StReplacementStIsoMessage1` | ST → Iso | `(st_new_pubkey: bytes33)` |
| 5 | `StReplacementIsoBoomletMessage1` | Iso → Boomlet | `(magic: "st_replacement_start")` |
| 6 | `StReplacementBoomletIsoMessage1` | Boomlet → Iso | `(setup_instance_id: bytes32, st_replacement_nonce: bytes32)` |
| 7 | `StReplacementIsoBoomletMessage2` | Iso → Boomlet | `SignedMessage<StReplacementAuthorization>` signed by the normal key over the `st_replacement_nonce` in step 6 |
| 8 | `StReplacementBoomletIsoMessage2` | Boomlet → Iso | `(boomlet_identity_pubkey: bytes33, st_replacement_confirmation: CbcCmacEnvelope)` |
| 9 | `StReplacementIsoStMessage1` | Iso → ST | The tuple from step 8, relayed unchanged |
| 10 | `StReplacementStOutput1` | ST → User | `(magic: "st_replacement_st_paired")` or `(magic: "st_replacement_st_failed")` |
| 11 | `StReplacementIsoInput2` | User → Iso | `(magic: "st_replacement_boomletwo_connected")`, `(magic: "st_replacement_no_boomletwo")`, or `(magic: "st_replacement_st_failed")` |
| 12 | `StReplacementIsoBoomletwoMessage1` | Iso → Boomletwo | `(magic: "st_replacement_start")` |
| 13 | `StReplacementBoomletwoIsoMessage1` | Boomletwo → Iso | `(setup_instance_id: bytes32, st_replacement_nonce: bytes32)` |
| 14 | `StReplacementIsoBoomletwoMessage2` | Iso → Boomletwo | `SignedMessage<StReplacementAuthorization>` signed by the normal key over the `st_replacement_nonce` in step 13 |
| 15 | `StReplacementBoomletwoIsoMessage2` | Boomletwo → Iso | `(boomletwo_identity_pubkey: bytes33)`, using the backup's own identity |
| 16 | `StReplacementIsoOutput2` | Iso → User | `(magic: "st_replacement_boomletwo_paired")` |

## Cancellation

Under proposed SPEC §18.6, the user can cancel either exchange by closing its Iso
connection before the target installs the new ST key. The target discards
the pending nonce and keeps its current pairing. Cancelling the backup
exchange leaves Boomlet's new pairing in place.

## Retries and interrupted rotation

Each target holds one volatile challenge per Iso connection and returns it
on repeated starts before acceptance. The target serializes authorization
with its state transitions. It accepts one authorization per connection
and consumes the nonce on acceptance. An exact retry on the same connection
returns the same reply. A disconnect or reset discards the challenge and
any cached reply. After a reconnect, Iso obtains a fresh nonce and signs
again for the same ST key. For a fresh authorization of the installed key,
Boomlet returns its public key and a newly encrypted confirmation with a
fresh IV and the same content. Boomletwo returns its public key. Both
devices preserve the key and newer queries on this path.

If Boomlet has recorded a rotation approval and still awaits new-set input,
the replacement write retires that input and its old queries and releases
the pause. Boomlet keeps the approval as history and preserves the consent
set, counter and recorded duress, so a new rotation can start with a fresh
request.

If Boomlet has committed a consent-set update and awaits its backup
receipt, finish delivery from the exact saved packet before replacing the
source's key with a different key. The saved approval and device packet
supply the authorization for that recovery. While Boomletwo is unavailable,
a different ST key cannot be installed.

If the user skips the backup update, the next rotation can reach
`waiting_receipt` before Boomletwo rejects the new ST's approval under
its stale pairing. Run the backup exchange for the currently paired ST
and retry the exact saved consent-set packet under SPEC §16.7. If the Iso
session ended, recovery requires the previously scanned ST public key.
Use it to repeat the source exchange for the setup ID, then run the backup
exchange.

## Simultaneous loss of Boomlet and ST

An inactive Boomletwo can verify a fresh normal-key authorization and
replace its paired ST key locally. Recovery when the active Boomlet is
also lost still needs a way to establish the expected source Boomlet
identity on the new ST for activation. This procedure covers pairing the
backup during an active Boomlet ceremony.

## Integration changes

| Area | Proposed change |
| --- | --- |
| SPEC §9.3 and §10 | Add the `Boomerang/st/replacement_authorization` domain and ordered authorization tuple. |
| SPEC §16.7 | Define retirement of recorded but uncommitted rotation input on successful replacement and retain the exact recovery path for committed packets. |
| SPEC §18 | Specify the IDLE swap, the separate inactive-backup exchange, retries and the rotation recommendation. |
| ST procedure | Use the setup key relay for a new ST. |
| Boomletwo activation | Activation, when specified, defines what it needs from ST and how a replaced ST obtains it. |

## Validation cases

| Case | Exercise | Required result |
| --- | --- | --- |
| ST-T01 | Re-pair with the active Boomlet, then run transaction review and an ordinary duress check through the new ST. | The new ST works. Boomlet rejects new messages authenticated under the former ST key. |
| ST-T02 | Substitute a look-alike device or alter the public key received through the trusted relay. | ST records the key supplied by Iso only with a valid confirmation envelope. Identifying the intended device depends on trusted attachment and key relay. |
| ST-T03 | Replay an authorization on another connection or on the other device, change the setup ID or ST key, or supply a wrong signature or malformed key. | The target rejects the input without a lasting state change. |
| ST-T04 | Replace ST with each stored value of `under_duress`. | Both cases use the same messages and lengths. The consent set, counter and stored flag carry forward. A pending duress signal goes out with the next ordinary withdrawal placeholder. |
| ST-T05 | Skip pairing Boomletwo and start consent rotation. Then pair it and retry the saved packet. | Boomlet may reach `waiting_receipt`. The stale backup rejects the approval. After re-pairing, the exact retry completes with one counter advance per device. |
| ST-T06 | Lose the source Boomlet and ST, then authorize a key change on the inactive Boomletwo. | The inactive key update requires the normal key and a fresh backup nonce. Activation still requires the source identity enrollment and its own duress check. |
| ST-T07 | Interrupt before commit or lose either device's key reply after commit. Repeat on the same or a new connection. | A failed write leaves the previous pairing intact. Exact live retries return the same reply. A reconnect requires fresh authorization. Boomlet encrypts a new confirmation with a fresh IV. Authorizing the installed key preserves newer queries. |
| ST-T08 | Replace ST in IDLE while a rotation awaits new-set input. Separately, attempt replacement while a committed packet awaits its backup receipt. | Retire unfinished input and preserve its approval and recorded duress without advancing the counter. Finish a committed packet through exact delivery before a different key can be installed. Both paths work without a response from the old ST. With Boomletwo unavailable, a different key stays blocked. |
| ST-T09 | Pair both devices, then rotate the consent set through the new ST. | Rotation checks the current set and completes on both devices with the new set. |
| ST-T10 | Cancel each exchange before key installation, then retry its signed authorization on a new connection. | The target keeps its current pairing and rejects the old nonce. Cancelling the backup exchange preserves Boomlet's new pairing. |
| ST-T11 | Scan another blank ST's key, then relay Boomlet's reply to the intended ST. | The intended ST shows failure and records nothing. Rerunning with its key succeeds and replaces the mistaken key on Boomlet. |
| ST-T12 | Present a paired ST for replacement, or relay a different Boomlet key to it. | The ST displays no replacement key and rejects the different key. A repeat of its own pairing shows the same confirmation. |

## Rejected alternatives

| Rejected option | Reason |
| --- | --- |
| B. Backup ST paired at setup | Adds a second live ST key and does not cover losing both STs |
| C. Consent-set authorization | Rejected in ADR 0009. It also turns the duress answer into a pass/fail oracle. |
| D. Peer quorum endorsement | Needs other peers to be live for a local fix and leaks maintenance metadata |
| E. Boomletwo as approver | A copy of the same peer's state, so it is not an independent factor |
| F. Fresh setup + fund rollover | Not used as the replacement procedure |
| G. Delayed effect | Boomlet has no trustworthy clock in IDLE |
