# MIP-02: Event IDs and Post-Quantum Signatures (ML-DSA-65)

Status: `draft`

## Kind Allocation

This MIP allocates no event kind.

## Abstract

Murm binds each 1,952-byte **ML-DSA-65** ([NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final))
public key to a compact 64-character hexadecimal `signer` fingerprint, hashes a
canonical six-field JSON object with SHA-256, and signs a 46-byte
domain-separated digest (`"murm-event-v1\0" || raw_id`) with pure ML-DSA-65.
Every receiver can verify an event independently without trusting its transport
or storage provider, with post-quantum signature security by default.

## Motivation

Independent implementations must calculate the same identity fingerprint and
event ID. Fields unknown to one implementation must remain authenticated rather
than disappear during parsing. Standardizing on NIST FIPS 204 ML-DSA-65 in
version 1 provides long-lived post-quantum authorship integrity without dual-key
migration overhead later.

## Specification

### Signer identity derivation

A signer's identity key is a NIST FIPS 204 **ML-DSA-65** key pair (NIST
Security Category 3), derived from a 32-byte cryptographically random seed `ξ`
via FIPS 204 `ML-DSA.KeyGen_internal(ξ)`:

- Raw public key (`raw_public_key`): exactly **1,952 bytes**.
- Wire `public_key`: canonical unpadded base64url (RFC 4648 §5, alphabet
  `[A-Za-z0-9_-]`, no `=` padding, trailing unused bits MUST be `0`),
  producing exactly **2,603 characters**.
- Wire `signer`: 64 lowercase hexadecimal characters derived with a fixed
  15-byte ASCII domain-separation prefix `"murm-signer-v1"` followed by a
  single NUL byte (`0x00`):

```text
signer_domain = UTF8("murm-signer-v1\0")         // 15 bytes: 6d75726d2d7369676e65722d763100
signer_raw    = SHA256(signer_domain || raw_public_key) // SHA-256 over 1,967 bytes
signer        = lowercase_hex(signer_raw)        // 64 lowercase hex chars
```

Because `signer` is a SHA-256 commitment to `raw_public_key`, including `signer`
in the unsigned object commits `id` to the exact ML-DSA-65 public key without
re-hashing 2,603 characters on every event-bound Proof-of-Work iteration.

### Unsigned object

Build an object containing exactly these six properties and their event values:

```json
{
  "version": 1,
  "signer": "f0c4a8bd7a2ce8bd826bc0a0e511ef7f1587728a5309ca38b9c902a87ed89709",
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

The payload is an **object, not an ordered array**. Exclude `id`, `public_key`,
and `signature`. Reject unknown top-level properties under MIP-01 before
constructing it. Include all nested header and content values without dropping
unknown fields.

### Hashing

Canonicalization MUST follow
[RFC 8785 JCS](https://www.rfc-editor.org/rfc/rfc8785.html), with MIP-01 input
restrictions. Because MIP-01 restricts all JSON numbers to exact safe integers,
canonicalization only requires RFC 8785 UTF-16 code-unit property ordering,
UTF-8 string serialization, and base-10 integer formatting—never floating-point
number formatting. Ordinary object insertion order is not a substitute.

```text
unsigned        = { version, signer, created_at, kind, header, content }
canonical_bytes = UTF8(JCS(unsigned))
raw_id          = SHA256(canonical_bytes)
id              = lowercase_hex(raw_id)
```

### Signing (NIST FIPS 204 ML-DSA-65)

Use pure **ML-DSA-65** as defined in
[NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) (NOT HashML-DSA /
pre-hash mode), with an **empty FIPS 204 context string** (`ctx = ""`, 0 bytes)
so every standard FIPS 204 library produces identical verification behavior.
Signatures MUST include the fixed 14-byte ASCII domain-separation prefix
`"murm-event-v1"` followed by a single NUL byte (`0x00`):

```text
domain          = UTF8("murm-event-v1\0")   // 14 bytes: 6d75726d2d6576656e742d763100
signing_input   = domain || raw_id          // 46 bytes
signature_bytes = ML_DSA_65_Sign(sk, signing_input, ctx="") // 3,309 bytes
signature       = base64url_nopad(signature_bytes)          // 4,412 chars
```

The message passed to `ML-DSA.Sign` / `ML-DSA.Verify` is the **46-byte
domain-separated digest**, not the bare 32-byte digest, not its 64-character
hex representation, and not a second serialization of the event with `id` or
`public_key` added.

Per FIPS 204:

- Signers SHOULD use **hedged (randomized)** signing in production (protecting
  against fault-injection and side-channel attacks) and MAY use deterministic
  signing (`rnd = 0^32`) for reproducible test vectors. Because `signature` is
  excluded from `id`, randomized signing never alters an event's `id` or
  storage deduplication.
- `public_key` MUST decode via strict canonical unpadded base64url to exactly
  **1,952 bytes**, and `signature` MUST decode via strict canonical unpadded
  base64url to exactly **3,309 bytes**. Non-canonical base64url encodings (such
  as `=` padding, whitespace, standard `+`/`/` alphabet, or non-zero unused
  trailing bits) MUST be rejected.
- Verifiers MUST check `SHA256("murm-signer-v1\0" || raw_public_key) == signer`
  using constant-time comparison before calling `ML-DSA-65.Verify`.

### Optional Proof-of-Work

When a relay's admission policy requests Proof-of-Work (MIP-03), difficulty is
measured as `leading_zero_bits(raw_id)`: the number of consecutive `0` bits
starting from the most significant bit of `raw_id[0]` through `raw_id[31]`
(range `0..256`). For example, a digest beginning with bytes `0x00, 0x0f` has
12 leading zero bits (`00000000 00001111`), and `0x00, 0x00, 0x84` has 16.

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
without modifying the nine-field envelope or signing rules. Proof-of-Work is
strictly a local admission policy (layer 4): an event without PoW or with fewer
bits than a particular relay requires remains cryptographically valid
everywhere.

## Canonical Examples

### ML-DSA-65 event test vector (NIST FIPS 204, deterministic mode)

Public 32-byte example seed `ξ`, **never suitable for a real identity**:

```text
9d61b19deffd5a60ba844af492ec2cc44449c5697b326919703bac031cae7f60
```

Derived FIPS 204 ML-DSA-65 `public_key` (`1,952` bytes / `2,603` base64url chars):

```text
prefix (48 chars): KEFSipXlzaNdmbyNeXd0tXeyVMoGgN5aB7D9t1hptaalufbg
suffix (48 chars): 7R_2YzDVkVUXoJ8SUrYTO0XcBZn4vve8bIgNseYHar5h32yI
```

Derived `signer` (`SHA256("murm-signer-v1\0" || raw_public_key)`):

```text
f0c4a8bd7a2ce8bd826bc0a0e511ef7f1587728a5309ca38b9c902a87ed89709
```

Exact canonical unsigned JSON (no trailing newline in the hashed bytes):

```json
{"content":"Hello Murm.","created_at":1710000000,"header":{"publication":"hello-murm","revision":1,"status":"published"},"kind":1,"signer":"f0c4a8bd7a2ce8bd826bc0a0e511ef7f1587728a5309ca38b9c902a87ed89709","version":1}
```

Event `id`:

```text
347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed23
```

Domain-separated `signing_input` (46 bytes, hex):

```text
6d75726d2d6576656e742d763100347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed23
```

Deterministic FIPS 204 ML-DSA-65 `signature` (`ctx = ""`, `rnd = 0^32`, `3,309`
bytes / `4,412` base64url chars):

```text
prefix (48 chars): 76uuPhNQNO8IOLPoq8nrKzI3PXLRuY6-hQUjMcJjtNOJD2l4
suffix (48 chars): HVFwkq7R1gAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACBAWFxkg
SHA256(raw_sig):   fcc084259f6083d8052367cfd772190205fab9546b64f2b6318808c50995beb2
```

Formatting whitespace and object member order do not change the ID. Changing
a string, an array's order, or any signed metadata generally changes the ID.
Semantically equivalent JSON serializations need not have identical wire bytes.

### Submission Proof-of-Work example

Using the event `raw_id` above (`347b2653...`), `challenge = "example-challenge-01"`,
and `nonce = "443931"` (sent as `Murm-Pow: example-challenge-01:443931`):

Submission input (72 bytes, hex):

```text
6d75726d2d706f772d7631006578616d706c652d6368616c6c656e67652d303100347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed2300343433393331
```

Submission SHA-256 hash (`leading_zero_bits = 16`, since `0x00, 0x00, 0x84`
begins with `00000000 00000000 1`):

```text
0000844a2744a9ab591974695acde7b657efe41be94deaa3de30fb00fc148f30
```

## Validation

1. Validate MIP-01 input and nine-field constraints.
2. Strictly decode `public_key` (1,952 bytes) and `signature` (3,309 bytes)
   from canonical unpadded base64url.
3. Recompute `SHA256("murm-signer-v1\0" || raw_public_key)` and verify equality
   with `signer` in constant time; mismatch MUST fail with `invalid_signature`
   (or `invalid_event`).
4. Construct and canonicalize the six-field `unsigned` object, hash its UTF-8
   bytes with SHA-256, and compare with declared `id` in constant time.
5. Construct `UTF8("murm-event-v1\0") || raw_id` from the recomputed digest and
   verify `ML-DSA-65.Verify(raw_public_key, signing_input, ctx="", raw_signature)`.
6. Separately validate the kind and local policy.

A declared ID is never trusted as the signature input without recomputing it.
ID mismatch and signature failure are distinguishable validation failures.
There is no extra direct-author equality check or universal device certificate.

## Relay Indexing

This MIP adds no filter paths. MIP-03 uses the verified event ID for deduplication
and exact retrieval, and indexes the compact 64-hex `signer` fingerprint.

## Compatibility

This draft replaces the earlier Ed25519 eight-field draft with FIPS 204
ML-DSA-65 and the nine-field envelope (`signer` fingerprint + `public_key`).
Old Ed25519 events MUST NOT be accepted or silently converted.

The canonicalization, hash algorithm, signature algorithm, and signature input
are core-version rules, not options selected independently by each relay.

## Security Considerations

Real signing secrets require a cryptographically secure random generator and
protected local storage. Use maintained FIPS 204 implementations (such as
Cloudflare CIRCL `mldsa65`, Rust `ml-dsa`/`fips204`, OpenSSL 3.5+ ML-DSA-65, or
`@noble/post-quantum/ml-dsa`); this MIP is not an instruction to implement
lattice arithmetic by hand.

The `"murm-signer-v1\0"` and `"murm-event-v1\0"` domain separators prevent
identity fingerprints and event signatures from being replayed or confused with
other contexts (such as external signers in MIP-08, endpoint-authentication
challenges in MIP-06, or messaging prekeys in MIP-07). Any future signing
context in Murm MUST define its own distinct domain separator.

Signing the 32-byte SHA-256 digest rather than the full canonical event bytes
allows hardware/external signers to sign large events without streaming the
entire payload, while relying on SHA-256 collision resistance (128-bit
post-quantum security under Grover/BHT bounds). If SHA-256 collision resistance
is ever broken, a new core envelope version is required.

Do not normalize Unicode or discard nested fields. Canonicalization failure
must fail closed. A valid signature is not proof that a relay served the newest
event, all events, or any promised replica.

## Open Decisions

Before accepting this draft, verify strict JSON parsing, canonical unpadded
base64url rejection, `signer`/`public_key` binding mismatch, and FIPS 204
ML-DSA-65 test vector interop across independent implementations in multiple
languages (Go, Rust, TypeScript/JS). Private message key agreement is specified
separately by MIP-07 (targeting hybrid `X25519 + ML-KEM-768`).
