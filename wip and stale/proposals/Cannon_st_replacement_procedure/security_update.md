# Cannon Secure Terminal replacement security update

## Pairing and channel context

SPEC §13.3 trusts Iso to relay the identity keys during setup. Replacement
uses the same trust assumption while the user connects the intended devices
to offline Iso and scans the new ST's QR. The normal-key signature gives
each device authorization for the new ST key in its own setup and current
connection. Boomlet's confirmation envelope binds its commit to the presented
ST's key, and ST records the pairing only if the envelope verifies.

SPEC §9.4 derives ST channel keys from static identity keys. A compromised
Niso can retain envelopes relayed during withdrawal and rotation
(architecture.md F-QR-2). Someone who extracts the former ST key can decrypt
that traffic and learn the consent set. The user should rotate the set after
pairing the applicable devices.

## Threat assessment

| Threat | Binding or control | What remains |
| --- | --- | --- |
| T1. Replay or pre-signed authorization | Each target verifies its own setup ID and fresh connection nonce under the normal-key signature. Acceptance consumes the nonce. Closing the connection to cancel discards the pending nonce. | Protection depends on fresh randomness and the connection boundary. |
| T2. A look-alike Boomlet pairs with the new ST and solicits the consent set in a later prompt. | The user connects the intended devices and trusts Iso to relay their identity keys, as at setup. | A device substitution or a compromised relay can cause ST to accept the wrong Boomlet key. |
| T3. A thief with Boomlet and the normal key pairs their own ST, then rotates the consent set. | Re-pairing carries forward consent state. Rotation checks the current set under SPEC §16.7. A mismatch sets sticky duress, which survives rotation and goes out with the next ordinary withdrawal placeholder. | A thief who observed the current set (AR-35) can give a matching response at the next check. |
| T4. A coercer forces re-pairing to a malicious ST. | Later operations still collect their ordinary duress responses. | A forced swap can complete. The malicious ST can capture choices during later prompts and let the attacker infer duress from inconsistent answers (AR-35 and attack tree D1). |
| T5. Stolen former ST key plus Niso logs of past envelopes | Consent rotation retires the set used in previously recorded answers. | The set remains exposed until the user rotates. |
| T6. Former ST used after replacement | Each device rejects new messages under the former ST key once that device commits its swap. | An inactive backup that still has the former pairing continues to use it for its own checks. |
| T7. Backup unavailable to the new ST | The user repeats the offline authorization on Boomletwo with its own nonce. | If the backup update is skipped, source rotation can commit its new set and stall in the receipt stage. Pair the backup to the current ST key and retry the exact saved rotation packet. If the backup exchange is skipped and Boomlet is later lost, Iso cannot re-pair the backup through this procedure because its setup-ID check needs Boomlet. Iso therefore requires an explicit backup answer before ending the session. |
| T8. Stored duress leaks through re-pairing. | Replacement preserves the stored flag and uses the same messages, lengths and results for either value. The next ordinary placeholder carries pending duress (SPEC §16.5). | The pairing maintenance itself remains visible. |
| T9. Interrupted write or lost reply | A single durable write installs the new pairing. An exact retry on the live connection returns the same reply. On reconnect, a fresh authorization for the installed key returns the key and, on Boomlet, a confirmation encrypted with a fresh IV. | Durable key state relies on rollback resistance (AR-38). |
| T10. ST lost together with Boomlet, with Boomletwo designated | Inactive Boomletwo can verify a fresh normal-key authorization and update its local ST key. | Combined recovery still needs a way to enroll the expected source Boomlet key in ST before proposed activation. |
| T11. Wrong ST key installed after a spare or attacker-held QR is scanned in step 2 | The presented ST opens Boomlet's confirmation before recording the pairing. A mismatch displays failure and the user reruns replacement with the intended ST. | Boomlet stays paired to the scanned key until the rerun. |
| T12. Re-pairing an already-paired ST | An unpaired ST can display its replacement key and record a Boomlet key. A paired ST accepts only a valid repeat of its own pairing. | Reusing an ST requires a device reset outside this procedure. |
| T13. ST lost while a committed rotation awaits Boomletwo's receipt | Boomlet finishes delivery of the exact saved packet before installing a different ST key. | If Boomletwo is unavailable, replacement stays blocked until backup loss during rotation is specified. |

## Consent and authorization

ADR 0009 gives the paired ST authority over consent rotation. A holder of the
normal key with access to Boomlet can now pair their own ST and reach that
operation. Record that authority and T3 as a residual risk under attack tree
F1. The same normal key can authorize re-pairing on an inactive Boomletwo
before the separate activation procedure.

Replacement preserves the consent set, counter, recorded duress and pending
delivery duties. Boomlet ends unfinished new-set input while preserving
the already accepted approval as history. A committed rotation keeps its
exact saved packet and completes delivery before a different ST key is
installed at the source. Neither path requires a response from the old ST.

Consent rotation, withdrawal and proposed activation each collect their own
duress response. A user coerced during the swap can signal through the
protocol at a subsequent check.

## Pending security model updates

| Location | Proposed update |
| --- | --- |
| SPEC §5.3 | Extend trusted Iso use and physical device selection to offline ST replacement. |
| Assumption register | Update AR-37 and AR-47 for independent per-device replacement and the residual risks in T2–T4, T7 and T13. |
| Security models | Update DG-10 and T-DOS-04 once replacement is specified. Record the normal-key authority under F1. |
