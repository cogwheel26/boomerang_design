# Boomletwo activation security update

This note describes the proposed activation controls and the evidence needed
to validate them. SPEC Section 18.5 leaves Boomletwo activation and revocation
open. [SPEC recovery requirements](../../../spec/SPEC.md#185-boomletwo)

## User initiation and authorization

- The user connects the designated Boomletwo to Iso when the original Boomlet
  is unavailable. Boomletwo holds the nonce-bound request in volatile memory
  for that connection. Iso signs the request with the normal key. Boomletwo
  verifies the signature against its stored normal public key and matches the
  setup ID, key pair and nonce to the outstanding request.
- After that verification, Boomletwo reserves durable storage, creates the
  inner signed message using the imported Boomlet identity key, and commits
  the authorized attempt and exact ST query. Iso relays the query packet to ST.
  ST verifies the inner signature using the enrolled Boomlet public key and
  authenticates the query using the Boomletwo key named in the signed message.
  ST shows the setup, replacement and stored consent counter, obtains explicit
  user confirmation, and collects a fresh duress response.
  [ADR 0010](../../../adr/0010-consent-counter-display.md)
- Boomletwo verifies both the directional envelope and paired ST signature. The
  signed response carries the explicit confirmation, activation nonce, exact
  query-packet digest and five original challenge indices. Boomletwo combines any
  mismatch with stored duress. It signs the exact saved inner message using its
  own identity key, then atomically commits response consumption, activation,
  the certificate and the pending delivery gate while offline. Both valid
  response results follow the same externally observable flow.

Iso holds working state in volatile memory while powered on. Before normal-key
acceptance, closing the connection or resetting Boomletwo clears the request.
A new connection uses a new nonce, so a signature from the abandoned exchange
cannot authorize it. After acceptance, Boomletwo retains the exact query packet
for resumption. The paired ST still has to confirm that attempt.

## Identity replacement and withdrawal continuation

The user moves the activated Boomletwo to Niso for delivery of the exact saved
certificate. Boomletwo verifies the Iso signature and the ST response locally.
Niso distributes the public certificate carrying the two identity signatures.

Recipients verify both signatures, the setup binding and the predecessor and
replacement keys. Each recipient durably installs the accepted key and exact
certificate for that peer position with a signed receipt over the setup ID and
certificate digest before acknowledging or accepting new actions under the
replacement identity. Exact retries return that receipt.
An updated recipient rejects new actions under the old identity and verifies
historical evidence under its recorded context.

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
| Replay an Iso signature from a closed, unapproved connection or an ST answer for another attempt, or substitute the setup, key pair or nonce. | Boomletwo rejects the input without changing accepted authority. |
| Swap the ST envelope direction or operation, change the query digest, or use a wrong signer's receipt for a different certificate. | Envelope, response or receipt verification fails at its expected actor without accepting the substituted object. |
| Shut down Iso or interrupt its power before and after Boomletwo accepts the normal-key signature. | Before acceptance, the next connection gets a fresh signing request. After acceptance, explicit resume returns the saved ST query packet or completion after activation commits. |
| Complete activation offline, power-cycle Boomletwo, then connect it to Niso. | Boomletwo returns the exact committed certificate. Niso can retry distribution without a new offline ceremony. |
| Restart or lose a reply around activation commit or recipient installation. | Exact retries recover the committed certificate or acknowledgment. No successor key or response is consumed twice. |
| Installation reaches only some recipients and the source returns. | Updated recipients reject new source-key actions. Other recipients require certificate installation before accepting new replacement-key actions. |
| Compare safe and duress responses. Withhold later history or substitute an old receipt. | Keep activation traffic equivalent, retain duress and earlier duties, and stall dependent progress until the exact fresh receipt and required evidence are available. |
| Activate two distinct positions, reorder certificates and swap their receipts. | Each position installs independently. Each exact receipt discharges only its own gate. A missing required contribution stalls the primary withdrawal. |
