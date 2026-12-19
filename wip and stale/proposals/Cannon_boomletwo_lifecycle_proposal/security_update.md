# Boomletwo activation security update

This note describes the proposed activation controls and the evidence needed
to validate them. The activation procedure remains open in SPEC.
[SPEC recovery requirements](../../../spec/SPEC.md#185-boomletwo)

## User initiation and authorization

- The user connects the designated Boomletwo to Iso when the original Boomlet
  is unavailable. Boomletwo holds the nonce-bound request in volatile memory
  for that connection. Iso signs the request with the normal key. Boomletwo
  verifies the signature against its stored normal public key and matches the
  setup ID, key pair and nonce to the outstanding request.
- After verifying the normal-key signature, Boomletwo
  reserves durable storage, creates the inner signed message using the imported
  Boomlet identity key, and commits the authorized attempt and exact ST query.
  Iso relays the query packet to ST.
  ST verifies the inner signature using the enrolled Boomlet public key and
  authenticates the query using the Boomletwo key named in the signed message.
  ST shows the setup, replacement and stored consent counter, obtains explicit
  user confirmation, and collects a fresh duress response.
  [ADR 0010](../../../adr/0010-consent-counter-display.md)
- Boomletwo verifies both the directional envelope and paired ST signature. The
  signed response carries the explicit confirmation, activation nonce, exact
  query-packet digest and five original challenge indices. Boomletwo combines any
  mismatch with stored duress. It signs the exact saved inner message using its
  own identity key, then atomically commits response consumption,
  `BOOMLET_READY`, the certificate and the pending delivery gate while offline.
  Both valid response results follow the same externally observable flow.

Iso holds working state in volatile memory while powered on. Before normal-key
acceptance, closing the connection or resetting Boomletwo clears the request.
A new connection uses a new nonce, so a signature from the abandoned exchange
cannot authorize it. After acceptance, Boomletwo retains the exact query packet
for resumption. The paired ST still has to confirm that attempt.

## Identity replacement and withdrawal continuation

Iso relays the committed certificate to ST. ST matches it to the query it
approved and verifies the replacement signature. It installs the new paired
Boomlet key before prompting the user to move Boomletwo to Niso. Niso relays
the delivery packet to WT.

The peers, WT and SAR verify both signatures, the setup binding and the
predecessor and replacement keys. Each durably installs the accepted key and exact
certificate for that peer position with a signed receipt over the setup ID and
certificate digest before acknowledging or accepting new actions under the
replacement identity. Exact retries return that receipt.
An updated recipient rejects new actions under the old identity and verifies
historical evidence under its recorded context.

WT authenticates the delivery packet, distributes the certificate to the other
peers, and forwards the padding to the setup-bound SAR. Peer receipts and the
SAR-encrypted receipt return through WT and Niso. Boomletwo verifies each
receipt against the expected recipient and saved certificate before recording
installation.

A source that already holds the required withdrawal evidence can still sign
locally with Iso. A surviving valid fragment remains usable for its committed
transaction under ordinary aggregation rules. Recovery must account for
uncertain signing output before restarting a session.
[SPEC signing and aggregation](../../../spec/SPEC.md#1513-musig2-signing)

A fresh activation response records a new duress signal. Earlier duties still
require their own delivery evidence or recovery. An interrupted withdrawal needs
authenticated phase evidence and the exact SAR receipt for the replacement's
fresh ordinary placeholder, even after reaching. Missing evidence stalls
dependent actions while Boomletwo retains the activation record and pending
duties.

## Simultaneous loss

Each affected user can activate their own peer position with Iso, the normal key
and the paired ST. Recipients can apply valid certificates for distinct
positions independently. A receipt clears only the gate for its exact
placeholder. The primary branch requires five valid peer contributions. A
missing contribution stalls completion. The first eligible fallback milestone
depends on the surviving normal keys.
[SPEC spending policy](../../../spec/SPEC.md#11-descriptor)

## Verification cases

These cases are pending.

| Scenario | Required result |
| --- | --- |
| The source disappears. Try activation with only the normal-key approval or only an ST response. | Boomletwo stays inactive or pending. Activation requires both approvals for the saved attempt. |
| Send repeated unsigned starts, including across connection drops and resets. | Boomletwo stays inactive, returns the same volatile request on the current connection, and generates a new nonce on the next connection. No durable reservation or imported-key signing occurs. |
| Refuse the replacement on ST and resume on Iso. | ST sends no activation response. Boomletwo remains `ACTIVATING` and returns the exact saved query. |
| Replay an Iso signature from a closed, unapproved connection or an ST answer for another attempt, or substitute the setup, key pair or nonce. | Boomletwo rejects the input without changing accepted authority. |
| Swap the ST envelope direction or operation, change the query digest, or use a wrong signer's receipt for a different certificate. | Envelope, response or receipt verification fails at its expected actor without accepting the substituted object. |
| Trace SAR certificate delivery from Niso's view. | Niso sees WT as the network endpoint. The SAR signer appears only inside the encrypted receipt that Boomletwo verifies. |
| Pair a valid certificate with another delivery envelope or replace the SAR padding. | WT rejects the mismatch before installing the key or forwarding the certificate or padding. |
| Shut down Iso before authorization, after authorization, or before it delivers the committed certificate to ST. | Resume gets a fresh request, the saved query, or the committed certificate according to Boomletwo's saved stage. ST prompts the move to Niso after installing the key. |
| Complete activation offline, power-cycle Boomletwo, then connect it to Niso. | Boomletwo returns the exact committed certificate. Niso can retry distribution without a new offline ceremony. |
| Restart or lose a reply around activation commit or recipient installation. | Exact retries recover the committed certificate or acknowledgment. No successor key or response is consumed twice. |
| Installation reaches only some recipients and the source returns. | Updated recipients reject new source-key actions. Other recipients require certificate installation before accepting new replacement-key actions. |
| Compare safe and duress responses. Withhold later history or substitute an old receipt. | Keep activation traffic equivalent, retain duress and earlier duties, and stall dependent progress until the exact fresh receipt and required evidence are available. |
| Activate two distinct positions, reorder certificates and swap their receipts. | Each position installs independently. Each exact receipt discharges only its own gate. A missing required contribution stalls the primary withdrawal. |

## Pending security model updates

| Location in `security_models/` | Proposed update |
| --- | --- |
| `README.md` activation semantics and R-18 | Cite SPEC §18.5 for one accepted identity per recipient and peer position. Keep activation and interrupted import retries open. Preserve the stale-consent risk after an interrupted rotation. |
| `README.md` production verification and `audit_mappings.md` recovery guidance | Check first-target retention, exact retries, lost `BackupDone`, stale consent and identity installation. |
| `README.md` DG-04 | Preserve the issue definition. Keep activation and interrupted import open. Cite SPEC §§13.10, 17 and 18.5 for fixed backup designation, signed skip and accepted identity. |
| `architecture.md` setup binding | Use `boomlet_ready` for the final checkpoint shared by backup import and signed skip. |
| `assumption_register.md` AR-28 | Retire the assumption while retaining its ID, description, sources and consequences. SPEC §18.5 limits accepted identity per recipient. The original device may still sign offline with sufficient withdrawal evidence. |
| `audit_mappings.md` T-BACK-01 and T-SE-02 | Cite SPEC §18.5 for activation and identity replacement. Preserve the target-bound export and secure-element protection assumptions. Import and consent rotation confer only their own authority. |
| `forced_determinism.md` device loss | Recovery depends on an eligible backup and a specified activation procedure. Backup failure or loss still leaves fallback. |
