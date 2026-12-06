# Boomletwo activation message definitions

The activation extension uses the setup's `PROTOCOL_VERSION` and the canonical
types, BIP340 signatures, directional channel keys and CBC-CMAC envelopes in
SPEC Sections 8–10. Encode each message as the exact value listed for its
transition. Match the expected type before semantic use and reject trailing
bytes, unknown fields or domains, and malformed keys. Apply SPEC Section 18
failure classes. [SPEC canonical data model](../../../spec/SPEC.md#8-canonical-data-model)

## Content types

`BoomletIdentityReplacement` is proposed schema ID `60`, version `1`. Its
required fields have ascending IDs starting at `1`. All other named payloads
below are ordered tuples. Tuple field names identify positions in this document.

```text
BoomletIdentityReplacement {
  boomlet_pubkey: bytes33,
  backup_boomlet_pubkey: bytes33
}

ReplacementContent = (
  setup_instance_id: bytes32,
  replacement: BoomletIdentityReplacement
)
ActivationRequest = (
  setup_instance_id: bytes32,
  replacement: BoomletIdentityReplacement,
  nonce: bytes32
)
ActivationStQuery = (
  request: ActivationRequest,
  consent_counter: u64,
  duress_check_space: DuressCheckSpace
)
ActivationStQueryPacket = (
  signed_replacement: SignedMessage<ReplacementContent>,
  encrypted_query: CbcCmacEnvelope<ActivationStQuery>
)
ActivationStResponse = (
  nonce: bytes32,
  query_digest: bytes32,
  confirmed: bool,
  duress_signal_index: DuressSignalIndex
)
ReplacementCertificate = SignedMessage<SignedMessage<ReplacementContent>>
ActivationInstallReceipt = (
  setup_instance_id: bytes32,
  certificate_digest: bytes32
)
```

`DuressCheckSpace.space` contains a permutation of `1..193` as `u16` values.
`DuressSignalIndex.indices` contains exactly five distinct one-based indices
into that permutation, in display column order. `duress_display_columns`
contains exactly five collections of 193 `u16` vocabulary codes. Each column
is a permutation of the same space. ST renders the codes using the SPEC
vocabulary and retains the mapping from each display position to its original
challenge index. `user_selection` contains exactly five `u16` values, one
one-based position per display column. ST accepts `confirmed = true` and five
distinct resolved indices before answering. [SPEC duress challenge](../../../spec/SPEC.md#162-challenge)

## Message table

Parenthesized fields form one ordered tuple, including single-field tuples.
`magic` fields are canonical `text` fixed to the literals shown. User input and
display entries express local UI values. On fresh activation the user supplies
the normal-key reconstruction inputs to Iso in step 1. `network` is one of
`mainnet`, `testnet`, `signet` or `regtest`. The `mnemonic` is the BIP39 phrase.
The `passphrase` is empty when the setup key uses an empty passphrase. Both
`account` and `key_index` must be less than `2^31` and default to zero. Iso
uses the key inputs locally under SPEC Section 9.7.1. Iso sends only `magic`
in step 2. After an interruption before authorization is accepted, the user
starts again with the same inputs. [SPEC normal-key derivation](../../../spec/SPEC.md#971-normal-key-derivation)

Sizes count the canonical payload, including type tags, lengths, counts and
struct headers. The transport applies its own framing to these bytes. Local
UI entries count their canonical data models. Check the allowed payload length
at the receive boundary, then decode exactly the type for the transition.
[SPEC canonical encoding](../../../spec/SPEC.md#82-canonical-encoding)

| Step | Message | Sender → Receiver | Exact payload | Canonical bytes |
| --- | --- | --- | --- | ---: |
| 1 | `ActivationIsoInput1` | User → Iso | Start `(magic: "boomletwo_activation_start", network: text, mnemonic: text, passphrase: text, account: u32, key_index: u32)` or resume `(magic: "boomletwo_activation_resume")` | `59 + N + M + P` start, 35 resume |
| 2 | `ActivationIsoBoomletwoMessage1` | Iso → Boomletwo | `(magic: "boomletwo_activation_start" or "boomletwo_activation_resume")` | 34 start, 35 resume |
| 3 | `ActivationBoomletwoIsoMessage1` | Boomletwo → Iso | `ActivationRequest` | 148 |
| 4 | `ActivationIsoBoomletwoMessage2` | Iso → Boomletwo | `SignedMessage<ActivationRequest>` under `Boomerang/boomletwo/activation_authorization` | 311 |
| 5 | `ActivationBoomletwoIsoMessage2` | Boomletwo → Iso | `ActivationStQueryPacket` | 1,096 |
| 6 | `ActivationIsoStMessage1` | Iso → ST | `ActivationStQueryPacket` relayed unchanged | 1,096 |
| 7 | `ActivationStOutput1` | ST → User | `(magic: "boomletwo_activation_review", setup_instance_id: bytes32, replacement: BoomletIdentityReplacement, consent_counter: u64, duress_display_columns: Collection<Collection<u16>>)` | 3,081 |
| 8 | `ActivationStInput1` | User → ST | `(confirmed: bool, user_selection: Collection<u16>)` bound locally to the displayed query. On refusal `confirmed = false` and the collection is empty. | 24 confirmation, 9 refusal |
| 9 | `ActivationStIsoMessage1` | ST → Iso | `CbcCmacEnvelope<SignedMessage<ActivationStResponse>>` | 328 |
| 10 | `ActivationIsoBoomletwoMessage3` | Iso → Boomletwo | `ActivationStIsoMessage1` relayed unchanged | 328 |
| 11 | `ActivationBoomletwoIsoMessage3` | Boomletwo → Iso | `(magic: "boomletwo_activation_committed", setup_instance_id: bytes32, nonce: bytes32)` | 104 |
| 12 | `ActivationNisoInput1` | User → Niso | `(magic: "boomletwo_request_replacement_certificate")` | 49 |
| 13 | `ActivationNisoBoomletwoMessage1` | Niso → Boomletwo | `ActivationNisoInput1` relayed unchanged | 49 |
| 14 | `ActivationBoomletwoNisoMessage1` | Boomletwo → Niso | `ReplacementCertificate` | 422 |
| 15 | `ActivationNisoRecipientMessage1` | Niso → Each recipient | `ReplacementCertificate` relayed unchanged | 422 |
| 16 | `ActivationRecipientNisoMessage1` | Each recipient → Niso | `SignedMessage<ActivationInstallReceipt>` under `Boomerang/boomletwo/key_installation_receipt` | 232 |

`N`, `M` and `P` are the UTF-8 byte lengths of `network`, `mnemonic` and
`passphrase` in step 1.

Start in `BACKUP_INACTIVE` returns the volatile `ActivationBoomletwoIsoMessage1`
(148 bytes). Start or resume in `ACTIVATING` returns the saved
`ActivationBoomletwoIsoMessage2` (1,096 bytes). In `BOOMLET_READY`, either command
returns `ActivationBoomletwoIsoMessage3` (104 bytes).

Recipients are the other peers, the paired ST, the active WT and the setup-bound
SAR. Each installs the certificate independently and signs its own receipt with
its recognized identity key. Each peer uses its current accepted key. Niso
checks a receipt against the intended recipient's recognized key, setup ID and
certificate digest when tracking delivery. Recipients enforce installation
before accepting new protocol actions under the replacement identity.

Peers and WT initialize their identity slots from the authenticated setup peer
records. ST initializes its paired slot from the enrolled Boomlet key and
authenticated setup review. At each authenticated SAR finalization, SAR retains
the setup ID, the original Boomlet public key used for the channel and its
associated rescue registration. This binding initializes that account's
accepted identity. Each installed replacement keeps the same slot and account.

## Signing and encryption

Boomletwo gets its setup ID, imported Boomlet identity key and own identity key
from protected state. Its stored normal public key is the 32-byte x-only key
from backup import. To use the base `SignedMessage` wrapper with its `bytes33`
signer field, the normal-key signature uses the even-Y SEC1 encoding
`0x02 || normal_pubkey_0`. Iso uses the corresponding even-Y scalar as
`normal_privkey_0` for this signature. For an odd-Y point, use the secp256k1
group order minus the derived scalar. Boomletwo verifies against the even-Y
encoding of its stored `normal_pubkey_0`. [SPEC key encodings](../../../spec/SPEC.md#84-key-encoding)

| Signed value | Signing key | Domain | Content | Canonical bytes |
| --- | --- | --- | --- | ---: |
| `signed_replacement` | Imported Boomlet identity key on Boomletwo | `Boomerang/boomletwo/key_replacement` | `ReplacementContent` | 269 |
| `activation_request_signed_by_normal_0` | Normal key on Iso | `Boomerang/boomletwo/activation_authorization` | Exact outstanding `ActivationRequest` | 311 |
| `activation_st_response_signed_by_st` | Paired ST identity key | `Boomerang/boomletwo/activation_st_response` | `ActivationStResponse` | 260 |
| `replacement_certificate` | Boomletwo's own identity key | `Boomerang/boomletwo/key_acceptance` | Complete saved `signed_replacement` | 422 |
| `activation_install_receipt_signed_by_recipient` | Recipient identity key | `Boomerang/boomletwo/key_installation_receipt` | `ActivationInstallReceipt` | 232 |

`query_digest` is `sha256(canonical_encode(activation_st_query_packet))`, with
both fields of the exact `ActivationStQueryPacket` in order. `certificate_digest`
is `sha256(canonical_encode(replacement_certificate))`, including both signatures.

| Envelope | Directional `channel_keys` roles | MAC context | Plaintext | Plaintext bytes | Ciphertext bytes | Canonical envelope bytes |
| --- | --- | --- | --- | ---: | ---: | ---: |
| `encrypted_query` | `boomletwo` → `st` | `canonical_encode("boomletwo_activation_st_query")` | `ActivationStQuery` | 753 | 768 | 824 |
| `activation_st_response_envelope` | `st` → `boomletwo` | `canonical_encode("boomletwo_activation_st_response")` | `SignedMessage<ActivationStResponse>` | 260 | 272 | 328 |

Plaintext size is the canonical encoding size. PKCS#7 padding gives a
ciphertext size of `16 × (floor(plaintext_size / 16) + 1)`. The canonical
envelope adds 56 bytes for the struct header, field IDs, version, IV,
ciphertext tag and length, and CMAC tag.

The channel uses Boomletwo's own identity key and the enrolled ST key. ST first
verifies `signed_replacement` under the enrolled original Boomlet public key
for the setup, then uses the signed Boomletwo key as the peer key. It authenticates
the envelope before decrypting. It checks that the decrypted request's setup ID
and replacement pair equal the signed fields. Both directions use fresh IVs for
new messages and return the same saved envelope on exact retry. Iso relays the
packets by value. [SPEC channel and envelope rules](../../../spec/SPEC.md#94-ecdh-and-key-derivation)

Boomletwo verifies Iso's signature against the outstanding request on the
current connection before it reserves durable storage and uses the imported
Boomlet key to sign the inner message. Entering `ACTIVATING` atomically saves
the request, inner signed message, accepted normal-key signature and exact ST
query packet. Boomletwo accepts the paired ST signature, a true
confirmation, the saved nonce, the digest of the exact saved query packet and a
valid five-index response before committing `BOOMLET_READY`. It resolves the
indices against the saved permutation and updates `under_duress` using OR. ST refusal stays
local to ST. Boomletwo remains `ACTIVATING` and returns the exact saved query on
resumption. Both valid consent outcomes use the same messages, lengths and
status values.

## Durable state and retries

- A start in `BACKUP_INACTIVE` creates one fresh nonce and holds the signing
  request in volatile memory for the current connection. A repeated start on
  that connection returns the same request. Closing the connection or resetting
  Boomletwo discards the request. Begin a new start to get a new nonce. Resume
  before normal-key acceptance returns `INVALID_STATE`.
- Start, resume or exact retry of the accepted step 4 input in `ACTIVATING`
  returns the saved ST query packet. A different input leaves the saved attempt
  pending. Start or resume in `BOOMLET_READY` returns the committed local status.
  Iso maintains volatile working state while powered on.
- Final activation commits `BOOMLET_READY`, exact ST response consumption,
  certificate, duress flag, pending ordinary placeholder gate and successful
  local status before returning that status.
  Exact retries return the saved next output.
  Niso's certificate read returns the saved public certificate in `BOOMLET_READY`.
- ST keeps one outstanding display state for its enrolled setup and the exact
  query digest. It retains the display maps for an outstanding query and the
  exact response envelope once produced. Exact retries return the saved
  display or response. ST admits a new query while the peer's replacement slot
  is unused and no conflicting input is outstanding. A conflicting query leaves
  the saved display state pending.
- Each recipient selects the slot from its authenticated setup binding to the
  original Boomlet key. It returns the retained receipt for the exact saved
  certificate before testing a new predecessor. A new certificate requires the
  currently accepted key to match the original key and the position's replacement
  slot to be unused. Both signatures, their respective domains, the setup ID and
  both key fields must verify. The source and target keys must differ by BIP340
  x-coordinate. A recipient rejects a target matching the original or accepted
  x-coordinate of any other peer position in its authenticated setup records.
  The accepted key, exact certificate and exact signed receipt commit together.
- Failed validation preserves the saved stage and accepted identity. Apply the
  setup's bounds before allocation. Validate exact payload types and collection
  sizes during decoding. Reserve recovery records before irreversible writes.
  Transport framing follows the setup's selected profile.
