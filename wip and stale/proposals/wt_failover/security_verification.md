# Security verification

`WT_FAILOVER_V2` has a selected protocol, exact extension registry, private replica
contract and bounded executable checks. It is a complete proposal, with deployment
assurance still required. The accepted SPEC and its threat model receive no security
credit from these proposal controls before adoption.

## Findings and disposition

IDs and original finding scopes are retained. Specified controls below refer to
this uncommitted proposal; they are not claims of a verified fixing commit in SPEC.

| ID | Severity | Finding | Disposition |
| --- | --- | --- | --- |
| SV-01 | High | Authenticating one host ciphertext stream and decrypting a later stream admits unauthenticated bytes to CBC and parsing | Specified by retained-ciphertext authentication and same-buffer decryption in the replica contract; firmware fault injection remains deployment evidence |
| SV-02 | Medium | Cached signature validation does not bound repeated copying and decoding | Specified image, payload, frame, retry, storage and update limits; exact duplicate receipts; full byte arithmetic checked; hardware cost evidence required |
| SV-03 | High | Colluding Niso, WT and four peers can report increasing fictitious block heights | Inherited open protocol gap for a real-chain delay claim; this profile preserves valid progress units and makes no stronger observer assumption |
| SV-04 | Medium | Honest peers can lock different five-intent combinations and prevent completion | Specified common round scope independent of intent content; five NONE reports can cancel split initial proposals; 180 split-proposal matrix cases checked |
| SV-05 | Medium | Checkpoint format, self-inclusive pong dispatch and activation safeguards are not implementation-ready | Selected synchronous replica replaces checkpoint recovery; ordinary four-other-peer pongs retained; schemas 45–58, contexts, padding, rejection rules and activation guards specified |
| SV-06 | Critical | A replacement path can preserve key exclusivity while weakening backup availability, private policy or coercion resistance | Exact protected history, permanent source fencing, unchanged mystery, independent ST duress check and ordinary receipt gates specified; synchronous backup availability and larger storage are explicit costs |
| SV-07 | Medium | A replacement WT presents an unseen pre-freeze peer ping as fresh post-activation evidence | Receiver sequence floors and current-head checks in README 8.2; 48 finite freshness cases checked |

## Safety argument

One fixed logical peer remains honest throughout setup, withdrawal and replacement.
Four other peers, Niso and WT may collude and conceal signatures or receipts.
Protected firmware, atomic non-rollbackable storage, authentic ST and Iso, the
fixed SAR's processing rules, and cryptographic unforgeability retain their base
roles. Availability is stated separately below.

### One decision and one accepted source history

Every final WT certificate needs the honest peer's COMMIT, even when concealed.
Before that COMMIT escapes, the honest device retains the complete five-PREPARE
proof and, when backed, records it in Boomletwo. Every later recovery collection
contains that logical peer's immutable report with its highest complete proof.
Selecting the highest justified value preserves any possibly final value. A
first conflicting prepared certificate would require the honest peer's justified
PREPARE for that conflict. Promises and one vote per ballot prohibit it.

The scope is fixed by setup, predecessor head and protected round, independent of
candidate or intent content. Split initial proposals can therefore recover in
the same instance. When no full proof was retained, NONE reports allow ABORT;
a hidden prepared proof cannot obtain a new lower-ballot COMMIT after a promise.
When a proof was retained, recovery carries its exact value. ABORT advances the
round once; ACTIVATE installs a new head and round zero. Replays cannot undo either.

The backup commits a complete successor and receipt before the source can accept
its input or release its output. The activation fence is serialized at that same
backup. Every possibly emitted source effect is therefore in the terminal image,
including a hidden vote, partial signature, consent change or rescue duty. The
source can later release its acknowledged batch, but cannot receive another
update acknowledgment. The target continues from the same terminal history.
Collections count immutable peer positions rather than the number of keys.

### Rescue, consent and signing

An exact earlier source-key duty survives replacement. Successor-authorized
historical delivery processes that exact envelope under the recorded source
channel and fixed SAR without granting live predecessor authority. It precedes
the target's fresh ordinary placeholder. The exact new SAR receipt gates further
withdrawal progress, signing, fragment export and cleanup even after reached.
A safe later answer cannot cancel committed rescue. Pending ST answers and
paired maintenance receipts are preserved; a missing answer blocks its dependent
operation. In IDLE, duress and an unbound gate wait for a permitted commitment.

Initialized mystery, counter, reached state, spacing floors and replay bounds
remain unchanged. Before first DIGGING entry, the fresh activation carrier earns
no progress; ordinary initialization later retains its emitted sequence floor. A ping count is not counter progress. Secret MuSig2 nonces are never
replicated; unfinished signing uses fresh nonces and session IDs in the target's
namespace. Completed fragments stay immutable in a reserved archive slot until
permanent setup retirement. No WT storage receipt permits fragment erasure.

Fixed-size encrypted private frames, equal work and write schedules, ordinary SAR
deadlines and exact retry responses specify the duress observability contract.
They do not establish physical side-channel equality without device evidence.

## Executed evidence

The complete source is in [security_model.md](security_model.md). It depends on
the local JSON catalog and fixtures, rather than another experimental checker.
Run its fenced Python block from the repository root. Results below were obtained
from the source and artifact digests recorded in [progress](progress.md).

| Check | Result | Bounds and meaning |
| --- | --- | --- |
| WT decision safety | 195 states, 389 transitions | Three ballots, two ACTIVATE digests and ABORT, one honest logical peer and four adversarial cosigners; hidden certificates allowed |
| Common-round recovery | 305 cases, including 180 split-proposal cases | Five initial proposal choices and retained-proof delivery subsets; split first proposals can ABORT |
| Import reservation | 9 states, 17 transitions | Two separately authorized targets, one reservation, export, import and lost reply recovery |
| Replica and source fencing | 72 states, 235 transitions | Three updates, one staged successor, lost replies, source commit, delayed output, fence and restart |
| Activation receipt and identity ordering | 240 states, 640 transitions | Stored and fresh duress, reached state, context availability, terminal duty and independent WT and SAR installation |
| Canonical records and preimages | 9 fixtures, 2,440 malformed cases | Record IDs, field order, complete truncation sweep, suffixes, version and domain separation; nested signature bytes are encoding fixtures |
| Frame and storage ceilings | Exact size arithmetic passes | Cell payload ceilings, canonical overhead, fixed frames, CBC envelope lengths and 573,584-byte pair-device reservation |
| Peer freshness | 48 cases | Head mismatch and pre-freeze sequence rejection |
| Counterexamples for rejected policies | Reproduced | Raw redraw finishes immediately in 80 of 100 draws at counter 80; one stale observation fits four different later histories |

Fourteen negative controls produce traces for omitted prepared evidence, late old
COMMIT, freed ambiguous import, early source output, post-fence update, replica
rollback, cleared duress, acknowledgment before mapping storage, overwritten old
duty, historical receipt substitution, skipped receipt, reached-state bypass and
certificate-driven regression and inherited reset clearing fresh activation duress. Passing means each defect was detected.

These are finite authenticated state-machine checks and schema examples. They do
not execute a firmware implementation, prove the complete image serializer,
verify cryptographic signatures or CBC-CMAC interoperability, exhaust unbounded
histories, measure write endurance or establish real-chain progress. The safety
argument composes replica-history preservation with the decision model; there is
no claim of exhaustive exploration of the complete Bitcoin and device product.

## Availability and deployment boundary

Source operation needs the designated backup when chosen. Activation needs intact
backup state, the enrolled ST and trusted user approval. Ordinary continuation
needs all five peers, useful WT service, fixed SARs, signing cooperation, required
public artifacts and safe chain observation. Honest eventual cooperation and
admitted resources permit recovery from lost acknowledgments, hidden messages
that are eventually delivered, and candidate loss after preparation. Malicious
withholding, resource exhaustion and simultaneous pair loss can force fallback.

For SV-03, keep real block height at 100 while colluding observers claim 101,
102 and 103 in otherwise valid messages. Local spacing comparisons and genuine
SAR receipts cannot establish that Bitcoin advanced. Authenticated chain observation
and reorganization handling need a separate accepted protocol change before any
real-time coercion-delay claim is made. Observer agreement is not that control.

Deployment requires independent review of the full codec and signature domains,
signed and encrypted cross-implementation vectors, firmware enforcement of every
output barrier, power-loss tests at all writes, rollback-resistant counters,
nonce fault tests, complete safe and duress timing traces, storage and endurance
measurements, and operational recovery before fallback timelocks mature. These
are assurance tasks for the specified mechanism; no missing measurement is
reported as an unresolved control in the accepted SPEC threat model.
