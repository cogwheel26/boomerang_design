# Cannon Secure Terminal replacement security update

## Pairing and channel context

SPEC §13.3 trusts Iso to relay the identity keys during setup. Replacement
uses the same trust assumption while User connects the intended devices to
offline Iso and scans the new ST's QR. The normal key authenticates every
Iso → Boomlet message. The signed statement binds the new ST key to
Boomlet's identity key and a monotonic counter. After installation, Boomlet
signs a report binding the installed ST key and its stored `normal_pubkey`.
Iso checks the signer against the Boomlet key from the start reply and relays
the report unchanged. ST verifies the signature and its own key before
recording the signer's public key and `normal_pubkey`. ST uses that normal
public key to verify a Boomletwo activation authorization. The initial
Boomlet identity depends on trusted Iso and attachment of the intended device.

SPEC §9.4 derives ST channel keys from static identity keys. A compromised
Niso can retain envelopes relayed during withdrawal and rotation
(architecture.md F-QR-2). Someone who extracts the former ST key can decrypt
that traffic and learn the consent set. User should rotate the set through
the new ST after pairing.

## Threat assessment

| Threat | Binding or control | What remains |
| --- | --- | --- |
| T1. Replay or pre-signed statement | Boomlet verifies the normal-key signature, its own identity key, and the monotonic counter. An equal counter is accepted only for the installed ST key. | An undelivered signed statement remains usable under the counter rule until superseded. A replayed signed start reveals only public values. |
| T2. A look-alike Boomlet pairs with the new ST and solicits the consent set in a later prompt. | Iso checks the report's signer against the attached Boomlet's key. ST verifies the signature over the installed ST key and normal public key. | Device substitution or a compromised Iso can cause ST to accept a report from the wrong Boomlet. |
| T3. A thief with Boomlet and the normal key pairs their own ST, then rotates the consent set. | Re-pairing carries forward consent state. Rotation checks the current set under SPEC §16.7. A mismatch sets sticky duress, which survives rotation and goes out with the next ordinary withdrawal placeholder. | A thief who observed the current set (AR-35) can give a matching response at the next check. |
| T4. A coercer forces re-pairing to a malicious ST. | Later operations still collect their ordinary duress responses. | A forced swap can complete. The malicious ST can capture choices during later prompts and let the attacker infer duress from inconsistent answers (AR-35 and attack tree D1). |
| T5. Stolen former ST key plus Niso logs of past envelopes | Consent rotation retires the set used in previously recorded answers. | The set remains exposed until the user rotates. |
| T6. Former ST used after replacement | Boomlet rejects new messages under the former ST key once it commits the replacement. | See T5 for retained traffic. |
| T7. Boomletwo pairing | Inactive Boomletwo holds no ST key. It receives the current key in a normal-key-signed activation message. The activation message uses its own domain and a fresh Boomletwo nonce, so a replacement statement, which names the source Boomlet key Boomletwo also holds, cannot be replayed into activation. | Activation trusts the Iso relay for the ST key, as replacement does. |
| T8. Stored duress leaks through re-pairing. | Replacement preserves the stored flag and uses the same messages, lengths and results for either value. The next ordinary placeholder carries pending duress (SPEC §16.5). | The pairing maintenance itself remains visible. |
| T9. Interrupted write or lost reply | One durable write installs the pairing and counter. An equal-counter retry for the installed key returns a report without a write and preserves newer queries. | Durable key state relies on rollback resistance (AR-38). |
| T10. ST lost together with Boomlet, with Boomletwo designated | Activation obtains the current ST public key in its own normal-key-signed message. | Activation still needs to define how a new ST obtains the source Boomlet identity public key it needs to verify `signed_replacement`. |
| T11. Wrong ST key installed after a spare or attacker-held QR is scanned in step 2 | ST checks that the signed report names its own key. On mismatch it records no pairing and displays failure. | Boomlet stays paired to the scanned key until the rerun. |

## Consent and authorization

ADR 0009 authorizes consent rotation through ST. A holder of the
normal key with access to Boomlet can now pair their own ST and reach that
operation. Record that authority and T3 as a residual risk under attack tree
F1.

Replacement preserves the consent set, `consent_counter`, recorded duress
and pending delivery duties. Boomlet ends unfinished new-set input while
preserving the already accepted approval as history. A committed rotation
keeps its exact saved packet for delivery. Retiring unfinished input preserves
any earlier completed rotation's reset record.

Consent rotation, withdrawal and proposed activation each collect their own
duress response. A user coerced during the swap can signal through the
protocol at a subsequent check.

## Pending security model updates

The procedure is defined in [SPEC §18.7](../../../spec/SPEC.md#187-st-replacement).

| Location | Proposed update |
| --- | --- |
| SPEC §5.3 | Extend trusted Iso use and physical device selection to offline ST replacement. |
| Assumption register | Update AR-37 and AR-47 for the trusted relay and residual risks in T2–T4 and T7. |
| Security models | Update DG-10 and T-DOS-04 once replacement is specified. Record the normal-key authority under F1. |
