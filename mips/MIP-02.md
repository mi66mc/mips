# MIP-02: Event IDs and Signatures

Status: `draft`

## Kind Allocation

This MIP allocates no event kind.

## Abstract

Murm hashes a canonical six-field JSON object with SHA-256 and signs a
domain-separated digest (`"murm-event-v1\0" || raw_id`) with Ed25519. Every
receiver can verify an event without trusting its transport or storage provider.

## Motivation

Independent implementations must calculate the same ID. Fields unknown to one
implementation must remain authenticated rather than disappear during parsing.

## Specification

### Unsigned object

Build an object containing exactly these properties and their event values:

```json
{
  "version": 1,
  "signer": "d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a",
  "created_at": 1710000000,
  "kind": 1,
  "header": {
    "publication": "hello-murm",
    "revision": 1,
    "status": "published"
  },
  "content": "Hello Murm."
}
```

The payload is an **object, not an ordered array**. Exclude `id` and `signature`.
Reject unknown top-level properties under MIP-01 before constructing it.
Include all nested header and content values without dropping unknown fields.

### Hashing

Canonicalization MUST follow
[RFC 8785 JCS](https://www.rfc-editor.org/rfc/rfc8785.html), with MIP-01 input
restrictions. Because MIP-01 restricts all JSON numbers to exact safe integers,
canonicalization only requires RFC 8785 UTF-16 code-unit property ordering,
UTF-8 string serialization, and base-10 integer formatting—never floating-point
number formatting. Ordinary object insertion order is not a substitute.

```text
unsigned = { version, signer, created_at, kind, header, content }
canonical_bytes = UTF8(JCS(unsigned))
raw_id = SHA256(canonical_bytes)
id = lowercase_hex(raw_id)
```

### Signing

Use pure Ed25519 as defined in
[RFC 8032](https://www.rfc-editor.org/rfc/rfc8032.html), not Ed25519ph.
Signatures MUST include the fixed 14-byte ASCII domain-separation prefix
`"murm-event-v1"` followed by a single NUL byte (`0x00`):

```text
domain = UTF8("murm-event-v1\0")   // 14 bytes: 6d75726d2d6576656e742d763100
signing_input = domain || raw_id   // 46 bytes
signature_bytes = Ed25519_sign(private_signing_key, signing_input)
signature = lowercase_hex(signature_bytes)
```

The signature input is the **46-byte domain-separated digest**, not the bare
32-byte digest, not its 64-character hex representation, and not a second
serialization of the event with `id` added.

The signer key is 32 bytes and the signature is 64 bytes. Reject malformed
encodings and non-canonical `S` scalars (`S >= L`, where `L` is the Ed25519
group order). Verification follows standard RFC 8032 (or ZIP-215) decoding
supported by mainstream libraries (OpenSSL, Go `crypto/ed25519`, WebCrypto,
`libsodium`, and `ed25519-dalek`). Implementations MUST NOT require non-standard
prime-order-subgroup rejection for `A` or `R` points: because `signature` is
excluded from `id`, signature malleability cannot change an event's identity or
split storage deduplication.

### Optional Proof-of-Work

When a relay's admission policy requests Proof-of-Work (MIP-03), difficulty is
measured as `leading_zero_bits(raw_id)`: the number of consecutive `0` bits
starting from the most significant bit of `raw_id[0]` through `raw_id[31]`
(range `0..256`). For example, a digest beginning with bytes `0x00, 0x0f` has
12 leading zero bits (`00000000 00001111`), and `0x00, 0x00, 0x7f` has 17.

To satisfy a required difficulty `N > 0` via **event-bound PoW**:

1. `header.pow` MUST be a valid closed object with `nonce` (`1–64` ASCII
   characters matching `[A-Za-z0-9._~-]{1,64}`) and integer `target_bits`
   (`1 <= target_bits <= 256`) such that `target_bits >= N` (preventing
   accidental zero bits from being mistaken for committed work).
2. `leading_zero_bits(raw_id) >= N`.

Malformed `header.pow` fails structural validation even when `N == 0`; only
enforcing a non-zero difficulty `N` is local relay policy (layer 4).

To allow **third-party submitters** (such as offline `.murm` bundle carriers
and propagating peer relays that do not hold the signer's private key) to
satisfy a relay's PoW requirement without altering the signed event, relays
MAY also accept **submission-bound PoW** (MIP-03 `Murm-Pow` header):

```text
submission_input = UTF8("murm-pow-v1\0")
                || UTF8(challenge) || 0x00
                || raw_id          || 0x00
                || UTF8(nonce)
submission_hash  = SHA256(submission_input)
```

Here `challenge` is a relay-issued ASCII token (`16–128` characters matching
`[A-Za-z0-9._~-]+`), `raw_id` is the 32-byte event digest, and `nonce` is a
submitter-chosen ASCII token (`1–64` characters matching `[A-Za-z0-9._~-]+`).
Because `0x00` cannot appear in `challenge` or `nonce`, field boundaries are
unambiguous. Submission PoW satisfies `N` when
`leading_zero_bits(submission_hash) >= N` and the challenge is unexpired and
valid for that relay.

Because `header.pow` is inside `header`, changing its `nonce` changes `raw_id`
without modifying the eight-field envelope or signing rules. Proof-of-Work is
strictly a local admission policy (layer 4): an event without PoW or with fewer
bits than a particular relay requires remains cryptographically valid
everywhere.

## Canonical Examples

The MIP-01 example has this exact canonical unsigned JSON, with no trailing
newline in the hashed bytes:

```json
{"content":"Hello Murm.","created_at":1710000000,"header":{"publication":"hello-murm","revision":1,"status":"published"},"kind":1,"signer":"d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a","version":1}
```

ID:

```text
945708370d265a3825922c890b2ac7f09fb0d5a68fa5e12e9b768ec0e3790791
```

Domain-separated signing input (46 bytes, hex):

```text
6d75726d2d6576656e742d763100945708370d265a3825922c890b2ac7f09fb0d5a68fa5e12e9b768ec0e3790791
```

Public RFC 8032 example seed, **never suitable for a real identity**:

```text
9d61b19deffd5a60ba844af492ec2cc44449c5697b326919703bac031cae7f60
```

Signature:

```text
d30f034ebad9ab92134afa4949a64620c16544c220deaf0cfdb76797629b8c87570834b45f8602cec2bf5e7629a4953489ae1177dcfb9d86b1d6c0f2181cf200
```

Formatting whitespace and object member order do not change the ID. Changing
a string, an array's order, or any signed metadata generally changes the ID.
Semantically equivalent JSON serializations need not have identical wire bytes.

### Submission Proof-of-Work example

Using the event `raw_id` above (`94570837...`), `challenge = "example-challenge-01"`,
and `nonce = "7082"` (sent as `Murm-Pow: example-challenge-01:7082`):

Submission input (70 bytes, hex):

```text
6d75726d2d706f772d7631006578616d706c652d6368616c6c656e67652d303100945708370d265a3825922c890b2ac7f09fb0d5a68fa5e12e9b768ec0e37907910037303832
```

Submission SHA-256 hash (`leading_zero_bits = 17`, since `0x00, 0x00, 0x5e`
begins with `00000000 00000000 0`):

```text
00005e940d48d31a69ea545f9b5d7d014405b279d8501255b090c56135836a87
```

## Validation

1. Validate MIP-01 input and field constraints.
2. Construct and canonicalize the six-field object.
3. Hash its UTF-8 bytes.
4. Compare the result with the declared ID.
5. Decode and validate the signer key and signature (rejecting `S >= L`).
6. Construct `UTF8("murm-event-v1\0") || raw_id` from the recomputed digest and
   verify the Ed25519 signature against it.
7. Separately validate the kind and local policy.

A declared ID is never trusted as the signature input without recomputing it.
ID mismatch and signature failure are distinguishable validation failures.
There is no extra direct-author equality check or universal device certificate.

## Relay Indexing

This MIP adds no filter paths. MIP-03 uses the verified event ID for deduplication
and exact retrieval.

## Compatibility

The previous draft hashed an array with extra author-related fields. Its IDs
and signatures are not compatible with this object-based payload. Removing
fields from an old event does not migrate its signature.

The canonicalization, hash algorithm, signature algorithm, and signature input
are core-version rules, not options selected independently by each relay.

## Security Considerations

Real signing secrets require a cryptographically secure random generator and
protected local storage. Use maintained cryptographic implementations; this MIP
is not an instruction to implement curve arithmetic.

The `"murm-event-v1\0"` domain separator prevents signatures over Murm events
from being replayed or confused with signatures produced by the same key in
other contexts (such as external signers in MIP-08, endpoint-authentication
challenges in MIP-06, or messaging prekeys in MIP-07). Any future signing
context in Murm MUST define its own distinct domain separator.

Signing the 32-byte SHA-256 digest rather than the full canonical event bytes is
a deliberate trade-off: it allows compact hardware and external signers to sign
large events without streaming the entire payload, at the cost of depending on
SHA-256 collision resistance rather than Ed25519's built-in SHA-512 message
hashing. If SHA-256 collision resistance is ever broken, a new core envelope
version is required.

Do not normalize Unicode or discard nested fields. Canonicalization failure
must fail closed. A valid signature is not proof that a relay served the newest
event, all events, or any promised replica.

## Open Decisions

Before accepting this draft, verify canonicalization and signature rejection
cases (including duplicate keys, floats, lone surrogates, non-canonical `S`,
and domain-separation mismatch) across independent implementations in multiple
languages. Private message key agreement is specified separately by MIP-07.
Backup encryption belongs to applications; MIP-08 provides guidance rather than
a required format.
