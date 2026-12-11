# Cannon Secure Terminal replacement procedure

| Item | Value |
| --- | --- |
| Status | Proposed. SPEC adoption and validation are pending. |
| Draft | Dec 10, 2026 · @Erik |
| Baseline | `cogwheel26/boomerang_design` @ `boomletwo-activation` (0f6cd90) |

The user runs ST replacement offline on Iso. Iso authorizes re-pairing with the normal key, and the new ST authenticates Boomlet and presents a duress check before Boomlet commits the new ST key. If a designated Boomletwo exists, it uses the same signed authorization to synchronize in the same Iso session or later through Niso. The change applies to one peer and requires no distribution to other peers, WT or SAR.

## Dependencies

| Where the binding lives | What it holds | Source | Effect of losing the ST |
| --- | --- | --- | --- |
| ST | `st_identity_privkey`, enrolled `boomlet_identity_pubkey`, the 193-entry vocabulary | ST README and setup diagram `SetupIsoStMessage1` | The user loses the device. Capture may allow key extraction (AR-32). |
| ST (activation draft) | `setup_instance_id`, original Boomlet key, the peer's replacement slot and any installed certificate | Boomletwo wire contract, "Recipients" | A new ST must rebuild this, or it cannot verify `signed_replacement` |
| Boomlet | `st_identity_public_key`, outstanding ST nonces, any `rotation_state` holding a recorded ST approval | SPEC §7.1, §16.7 | Tx review, duress checks, setup review and rotation all stall |
| Boomletwo | `st_identity_public_key` copied in `BoomletBackupState` | SPEC §10 (schema 23) | Activation needs the paired ST, so the backup cannot be activated |
| Consent rotation | Signed ST approval is the only authority (no normal key) | ADR 0009 | The peer cannot replace an observed consent set |

## Preconditions

Boomlet is in `BOOMLET_READY` and IDLE, with no `approved_withdrawal_id`. If a `rotation_state` exists, it has either no recorded ST approval (the volatile query is discarded, as §16.7 already requires on pairing changes) or a recorded approval whose remaining duties are kept. Before setup completes, a lost ST means the setup attempt is abandoned and restarted (SPEC §12). If the ST is lost during `DIGGING`, the withdrawal stalls at its next duress check. The safe default is explicit abandonment, then re-pairing in IDLE.

## Durable state

Boomlet initializes `st_epoch: u32` to 0 at setup. Boomletwo receives the epoch in the backup. The ST pairing record holds `setup_instance_id`, the original Boomlet key, the currently accepted key, any installed replacement certificate and `st_epoch`.

## Authorization request

```text
StReplacementRequest {            // returned by Boomlet, volatile, one per Iso connection
  setup_instance_id: bytes32,
  boomlet_identity_pubkey: bytes33,    // currently accepted identity for this peer
  boomletwo_identity_pubkey: bytes33?, // designated backup, if any
  old_st_identity_pubkey: bytes33,
  new_st_identity_pubkey: bytes33,     // supplied by Iso from the new ST's QR
  st_epoch: u32,                       // current + 1
  boomlet_nonce: bytes32
}

st_replacement_authorization := sign_message(
  normal_privkey,                      // even-Y scalar, as in the activation contract
  "Boomerang/st/replacement_authorization",
  StReplacementRequest
)
```

## Replacement steps

[ST replacement sequence diagram](../../wip/proposals/st_replacement/st_replacement_diagram.puml)

1. **New ST initializes.** It generates `st_identity_privkey` and outputs `st_new_pubkey` and a fresh `st_nonce` by QR. Until it holds a pairing record, it accepts only the pairing offer.
2. **User starts on Iso.** The user enters `network`, `mnemonic`, `passphrase` and `milestone_block_collection`. Iso sends `ST_REPLACE_START(st_new_pubkey)` to Boomlet.
3. **Boomlet returns the request.** It returns `StReplacementRequest` with a fresh `boomlet_nonce`, plus `boomerang_params` and any installed replacement certificate. The request is held in volatile memory for this connection only. A repeated start returns the same request, and a new connection gets a new nonce.
4. **Iso verifies and signs.** Iso reconstructs the descriptor from `boomerang_params.peer_ids` and the milestones. It checks that its `normal_pubkey` and the Boomlet key each appear once, at the same peer position, and shows the user the descriptor's address or setup fingerprint. The user compares it with the funded address or the setup card. Only after a match does Iso sign `st_replacement_authorization`.
5. **Boomlet admits the replacement attempt.** Boomlet checks the signature against its stored `normal_pubkey` and checks exact equality with its outstanding request. It then atomically enters `ST_REBINDING` and saves the request, the signature and a `StPairingOffer`. While in `ST_REBINDING`, Boomlet suspends all operations that use the old ST key. The offer carries three fields.

   - `signed_offer := sign_message(boomlet_identity_privkey, "Boomerang/st/pairing_offer", (setup_instance_id, st_new_pubkey, st_nonce, st_epoch, boomlet_nonce))`
   - an encrypted `MessageWithNonce{DuressCheckSpace, duress_check_nonce}` on the new `boomlet`→`st` channel, context `canonical_encode("st_replacement_challenge", setup_instance_id)`
   - the ordered setup seed fields and any replacement certificate.
6. **Iso relays the offer to the new ST.**
7. **New ST authenticates Boomlet and shows the review.** The ST rebuilds `BoomerangParamsSeed` and recomputes `setup_instance_id` under SPEC §13.6. It finds the Boomlet key from the seed or from a valid replacement certificate whose inner signer is the seed's key. The ST verifies `signed_offer` under that key against its own `st_nonce` and `st_new_pubkey`. It then shows the setup fingerprint, the peer position, "Replace Secure Terminal" and the duress challenge. The display omits the consent counter as in ordinary queries under ADR 0010.
8. **User confirms and answers.** The user checks the fingerprint, confirms replacement and answers the challenge. Boomlet keeps the existing consent set.
9. **ST signs and saves the pairing record.** The ST signs `StPairingResponse{boomlet_nonce, digest(offer), confirmed, indices}` with its new key and encrypts it on the `st`→`boomlet` channel. It commits the pairing record before output. This signature also serves as proof that the ST holds its key.
10. **Boomlet commits the replacement.** Boomlet verifies the response against the saved attempt and resolves the indices. It ORs any mismatch into `under_duress`. Then, atomically, it sets `st_identity_public_key := st_new_pubkey` and `st_epoch += 1`, clears outstanding ST nonces and channel caches, saves the `StRebinding` record (authorization + `signed_offer` + ST response), and sets `backup_st_sync_pending` if a backup exists. Both answer outcomes return the same completion status, with the same lengths and timing class.
11. **Boomletwo syncs.** In the same Iso session or later via Niso, Boomlet sends the `StRebinding` record. Boomletwo is inactive and holds `normal_pubkey`, the copied Boomlet key and its own `st_epoch`. It verifies the normal-key signature, then checks that `boomletwo_identity_pubkey` is itself, that `old_st_identity_pubkey` equals its stored key and that `st_epoch` is its value + 1. It then verifies the Boomlet offer and the ST response, which proves possession of the new ST key. It commits the new key and epoch, and returns a signed `StRebindingAck`. Boomlet verifies the ack and clears `backup_st_sync_pending`.
12. **Follow-up.** Boomlet refuses `BEGIN_ROTATION()` while `backup_st_sync_pending` is set. It surfaces the flag on every Niso status. The user should then rotate the consent set through the new ST, whether the old ST was destroyed, lost or captured. Any `under_duress` set in step 10 goes out with the next ordinary withdrawal placeholder, as for IDLE rotation.

## Retries and cancellation

Before Boomlet accepts the normal-key signature, nothing is durable, and a closed connection voids the nonce. After acceptance, a start or resume returns the exact saved offer. After commit, it returns the completion status. ST refusal stays local to the ST, and Boomlet stays in `ST_REBINDING`. Cancelling an admitted attempt requires another normal-key signature over `(boomlet_nonce, "cancel")`. Cancellation keeps any duress recorded so far.

## Simultaneous loss of Boomlet and ST

The proposed recovery path uses the designated inactive Boomletwo in place of Boomlet for steps 2–10, then activates Boomletwo with the new ST. The activation prerequisites for this path are open.

## Open decisions and integration details

- Should the user compare the funded address, a fingerprint recorded at setup, or both in step 4? A setup card requires the ST to show the fingerprint during setup.
- Should consent rotation require another normal-key authorization for a period after re-pairing?
- Should re-pairing be allowed during `DIGGING` with the same pause semantics as rotation, or only in IDLE as proposed?
- Define how Iso passes the new ST's `st_nonce` to Boomlet so Boomlet can sign the pairing offer.
- Define the activation prerequisites for an inactive Boomletwo when the source Boomlet and ST are both unavailable. Account for a pending ST synchronization record that Boomletwo has yet to receive.

## Integration changes

| Area | Change |
| --- | --- |
| SPEC §7.1, §10 | `st_epoch` in Boomlet state and `BoomletBackupState`. New schemas `StReplacementRequest`, `StPairingOffer`, `StPairingResponse`, `StRebinding`, `StRebindingAck` |
| SPEC §9.3, §9.6, §9.8 | Domains `Boomerang/st/replacement_authorization`, `.../pairing_offer`, `.../pairing_response`, `.../rebinding_ack`. Envelope contexts `st_replacement_challenge` / `st_replacement_response` with `setup_instance_id` |
| SPEC §12 | `ST_REBINDING` as a side state of `BOOMLET_READY` |
| SPEC §16.7 | Rotation is blocked while `backup_st_sync_pending` is set. Pairing change keeps the recorded approval and its duties. |
| SPEC §18 | New §18.6 "ST replacement" with the retry and cancellation rules, and a recommendation to rotate the consent set afterwards |
| Boomletwo activation | Allow re-pairing on an inactive Boomletwo. The ST pairing record carries over any installed certificate. |
| ST README | Pairing-record storage, `st_nonce`, blank-device mode that accepts only a pairing offer |
| ADR | One ADR for normal-key ST authority, its trade-off and the rotation recommendation |

## Validation cases

| Case | Exercise | Required result |
| --- | --- | --- |
| ST-T01 | Re-pair with the real Boomlet; check tx review, duress check and rotation on the new ST | All work. The old ST gets `AUTHENTICATION_FAILED`. |
| ST-T02 | Present a look-alike Boomlet with copied public `boomerang_params` | The ST rejects `signed_offer`. Iso's descriptor check fails if the params are altered. |
| ST-T03 | Replay an authorization from a closed connection, with the wrong `old_st` or epoch | Rejected. No durable change. |
| ST-T04 | Compare safe and wrong answers | Same messages, lengths and status. Wrong answer gives sticky `under_duress`, delivered on the next withdrawal. |
| ST-T05 | Skip the Boomletwo sync, then attempt rotation and activation | Rotation blocked. Activation fails closed until synced, and the pending flag is visible. |
| ST-T06 | Lose Boomlet and ST, re-pair the inactive Boomletwo, then activate | Activation succeeds with the new ST, and both duress checks are recorded |
| ST-T07 | Interrupt every write and reply | Exact saved outputs. No epoch is consumed twice. |
| ST-T08 | Re-pair with a `rotation_state` holding a recorded approval | Duties, gates and `under_duress` kept |
| ST-T09 | Re-pair, sync Boomletwo, then rotate the consent set through the new ST | Rotation completes on both devices. The previous set is no longer the safe answer. |

## Rejected alternatives

| Rejected option | Reason |
| --- | --- |
| B. Backup ST paired at setup | Adds a second live ST key and does not cover losing both STs |
| C. Consent-set authorization | Rejected in ADR 0009. It also turns the duress answer into a pass/fail oracle. |
| D. Peer quorum endorsement | Needs other peers to be live for a local fix and leaks maintenance metadata |
| E. Boomletwo as approver | A copy of the same peer's state, so it is not an independent factor |
| F. Fresh setup + fund rollover | Not used as the replacement procedure |
| G. Delayed effect | Boomlet has no trustworthy clock in IDLE |
