# Cannon Secure Terminal replacement security update

## Pairing and channel context

- **Setup pairing is trust-on-first-use through a trusted Iso.** In SPEC §13.3, Iso relays both identity keys with no further authentication. There is no ownership anchor yet, so this is acceptable at setup. During replacement an anchor exists (the setup ID and the funded descriptor), and the procedure should use it.
- **Past ST traffic depends on the ST key.** `channel_keys` is ECDH between the two static identity keys (SPEC §9.4). Niso relays ST envelopes during withdrawal and rotation (architecture.md F-QR-2), so a compromised Niso can keep them. If a captured ST key is later extracted, the recorded challenges and responses decrypt, and the consent set can be read from them. This is why the user should rotate the consent set after every ST change.

## Threat assessment

The assessment assumes the attacker controls Niso and transport and that the user trusts Iso during ST replacement. SPEC §5.3 currently places trust in Iso during setup and final signing. Replacement extends that trust to the offline pairing procedure and extends the authority of the normal key.

| Threat | Outcome with the bare proposal (Iso relays keys + normal-key signature) | Outcome with the recommended procedure | What remains |
| --- | --- | --- | --- |
| T1. Replay or pre-signed authorization | Open unless the request carries a nonce and the old key | Boomlet nonce per connection, `old_st` and `st_epoch` bound in the signature | None |
| T2. Substituted Boomlet harvests the consent set. An attacker connects a look-alike device during re-pairing, the new ST pairs with it, and the user answers the "duress check" with the safe set. | **Open.** Iso is stateless and cannot recognize the real Boomlet. | Iso checks the descriptor against the funded address, and the ST checks a Boomlet signature under the key from the recomputed setup ID. A look-alike cannot sign. | Depends on the user actually comparing the fingerprint |
| T3. Thief with mnemonic and Boomlet (no ST) pairs their own ST, then rotates the consent set | Thief pairs, rotates to a set they know, and duress protection is gone | The thief still has to answer the current set through their ST. A wrong answer sets sticky duress, which reaches SAR on the next withdrawal, and rotation keeps it too. The legitimate ST stops working, which alerts the owner. | One duress signal is the only tripwire. A thief who also observed the consent set (AR-35) wins outright. **Reduced claim.** |
| T4. Coercer forces re-pairing to a malicious ST they brought | Open | Same as the bare proposal: the procedure cannot detect coercion. The malicious ST cannot classify answers or forge a safe one. It does capture every selection across prompts, which defeats AR-35 and lets the attacker infer duress from inconsistent answers (attack tree D1). | Reduced claim: the procedure cannot detect a coerced swap |
| T5. Stolen old ST key plus Niso logs of past envelopes | Not addressed | Recommended consent rotation after every ST change: once done, past answers decrypt only to a retired set | Exposure until the user rotates, or indefinitely if they don't |
| T6. Old ST used after replacement | Boomlet drops the old key | Boomlet advances `st_epoch` and rejects the old key on commit. Boomletwo does the same when it receives the synchronization record. Boomlet blocks rotation while it awaits acknowledgment. | Activation must account for a stale ST key on a Boomletwo that has yet to receive the synchronization record. |
| T7. Backup silently unusable | **Open.** Boomletwo keeps the old ST key, so activation fails when it is needed. | Synced with the same authorization, and the pending flag is visible | User has to finish the sync |
| T8. Classification leaks through the procedure | Undefined | Both outcomes take the same path, with the same lengths and status. Duress travels in the next ordinary placeholder (SPEC §16.5). | Visible maintenance activity is outside the guarantee, as for Boomletwo activation (BW-SR-08) |
| T9. Interrupted write or lost reply | Undefined | Volatile until the normal-key signature is accepted, then exact saved outputs, as in the activation draft | Needs device rollback resistance (AR-38) |
| T10. ST lost together with Boomlet, with Boomletwo designated | Deadlock: activation needs the paired ST, and re-pairing needs a Boomlet | Run steps 2–10 on the **inactive** Boomletwo, then activate it with the new ST | Activation's ST check now adds only the duress check and the trusted display |

## Normal-key authority

ADR 0009 gives the paired ST sole authority over consent rotation. The activation draft requires possession of the paired ST alongside the normal key. Re-pairing lets a holder of the normal key substitute a new ST. For activation, the new ST provides a duress check and trusted display. For rotation, the normal key and access to Boomlet let the holder pair an ST that can authorize rotation.

The draft accepts this trade-off because the normal key becomes a 1-of-5 spending key at `milestone_block_5` and re-pairing still requires a duress response through the ST. A wrong answer sets sticky duress. Record consent-rotation authority as possession of the paired ST or possession of the normal key and Boomlet. Record T3 as a residual risk next to attack tree F1.

## Duress handling

The replacement could be made to succeed only on a correct answer. That would make the consent set an authorization factor, which ADR 0009 rejects. A coercer would also learn the classification from success or failure. Both outcomes must complete, and the answer only feeds `under_duress`.

## Pending security model updates

| Location | Proposed update |
| --- | --- |
| SPEC §5.3 | Add "Iso trusted during ST replacement" |
| Assumption register | Close AR-37 for ST and update AR-47. Add Iso-at-replacement trust and the T3/T4 reduced claims. |
| Security models | DG-10 for ST resolved by reference. New tree branch under F1 for the normal-key route. T-DOS-04 updated. |
