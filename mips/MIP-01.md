# MIP-01: Event Format

Status: `draft`

## Kind Allocation

This MIP defines the envelope and allocates no kind.

## Abstract

A Murm event is an immutable, independently verifiable JSON object. The common
envelope is small; each kind's MIP defines its public metadata and content.

## Motivation

Articles, encrypted messages, relay announcements, and future applications
share integrity and transport rules without sharing an application schema.
There is no protocol login or identity server.

## Specification

### Envelope

```ts
type JsonValue =
  | null
  | boolean
  | number
  | string
  | JsonValue[]
  | { [key: string]: JsonValue }

type Event = {
  version: 1
  id: string
  signer: string
  created_at: number
  kind: number
  header: { [key: string]: JsonValue }
  content: JsonValue
  signature: string
}
```

All eight properties are required. Extra top-level properties MUST be rejected,
not ignored. There are no universal fields for attachments, recipients,
logical authors, devices, delegations, or forwarding instructions.

| Field | Meaning |
| --- | --- |
| `version` | Core envelope version; not a publication revision. |
| `id` | Lowercase hexadecimal SHA-256 digest: exactly 64 characters. |
| `signer` | Ed25519 public signing key, encoded as 64 lowercase hexadecimal characters. |
| `created_at` | Non-negative safe integer, Unix seconds declared by the signer. |
| `kind` | Non-negative safe integer; its MIP assigns meaning. |
| `header` | Public JSON object; nested objects and arrays are allowed. |
| `content` | Any JSON value permitted by the defining MIP, not necessarily text. |
| `signature` | 64-byte Ed25519 signature, encoded as 128 lowercase hexadecimal characters. |

Lowercase hexadecimal encodings and safe-integer bounds are concrete choices of
this rewritten draft. They do not finalize the separate private-message format.

A protocol identity is exactly the public signing key in `signer`.
It does not prove a human identity. Storage, custody, export, recovery, and
device use of the private key belong to the user or a higher-level application,
including external signing applications. Changing keys creates another
protocol identity; this envelope provides no automatic transfer or recovery.

### JSON input

JSON is UTF-8. Implementations MUST reject duplicate object member names at any
depth, floating-point (non-integer) numbers, non-finite numbers, invalid Unicode,
and lone surrogates. Strings MUST NOT be Unicode-normalized during validation or
signing.

Every JSON number at any depth in a version 1 event MUST have an exact
mathematical integer value within the IEEE 754 safe-integer range
`-9007199254740991` to `9007199254740991` (`-(2^53 - 1)` to `2^53 - 1`).
Numbers whose exact value is non-integer (such as `1.5` or `1e-1`) or outside
that range (such as `1e20`) MUST be rejected; parsers MUST check exact
integrality and bounds before any lossy floating-point rounding.
Integer-valued literals written with decimal or exponent notation (such as
`1.0` or `1e2`) are permitted when their exact value is within range and
canonicalize to base-10 integer form (`1`, `100`) under
[JCS](https://www.rfc-editor.org/rfc/rfc8785.html). Kinds and timestamps
additionally require non-negative integers. Exact decimal values (such as
prices or coordinates) and integers outside the safe-integer range MUST be
encoded as strings when their defining MIP permits them. Negative zero (`-0`)
has no distinct meaning and canonicalizes to `0` under JCS.

Banning floating-point numbers removes cross-language IEEE 754 formatting
divergence from JCS canonicalization while keeping wire compatibility with
standard JSON parsers for integer values.

These checks apply recursively, including to unknown fields. Standard parsers
such as JavaScript `JSON.parse()`, Go `encoding/json`, Python `json.loads()`,
and `serde_json::Value` silently overwrite duplicate object keys (and some
accept lone surrogates) and therefore are not sufficient without a strict
pre-validation or streaming JSON parser.

### Kind-defined behavior

The defining MIP specifies:

- Required, optional, and unknown-field behavior inside `header` and `content`.
- Semantic validation, relationships, and limits.
- Public header paths eligible for filtering.
- Any logical grouping, revision preference, or current-view behavior.

Unknown or unsupported kinds MAY be stored opaquely according to relay policy,
after envelope, ID, and signature verification. A relay MUST NOT describe such
storage as semantic validation or silently infer semantics from kind numbers.

### Optional reserved header conventions

Without adding universal top-level envelope fields, version 1 reserves two
optional conventions inside `header` so kind MIPs do not repurpose them for
unrelated meanings:

- `header.pow`: optional Proof-of-Work metadata for permissionless relay
  anti-spam (defined in MIP-02 and MIP-03):

  ```ts
  type EventPow = {
    nonce: string       // 1-64 ASCII chars matching [A-Za-z0-9._~-]{1,64}
    target_bits: number // integer in 1..256 declaring intended difficulty
  }
  ```

  Events omit `header.pow` when no PoW is needed. When `header.pow` is present,
  it MUST be a valid closed object (no extra members); malformed `header.pow`
  MUST be rejected (`422 invalid_event`) regardless of whether the relay
  currently requires PoW. Only the difficulty threshold is local policy.
- `header.delegation`: optional 64-character lowercase hexadecimal event ID
  reserved by MIP-10 for delegated signing. Implementations that do not support
  MIP-10 treat `header.delegation` as opaque and verify `signer` directly
  without granting authority over any other key.

### Immutability and local state

All of `header` and `content` participate in the hash. Removing an unknown
field before hashing or forwarding is invalid.

Changing signed data creates another ID. Formatting differences in JSON are not
different events when the canonical signed value is unchanged.

Retention deadlines, admission order, synchronization cursors, propagation
attempts, and delivery state are relay-local information, not signed fields.
Repeated valid submissions with the same ID do not create additional events.

### Limits and time

Relays publish their size and resource limits through MIP-03. There is no
universal 2 MiB limit inherited from the earlier draft. Enforce finite decoded
byte and nesting limits before expensive validation; local refusal is distinct
from an event's cryptographic validity.

`created_at` is not trusted evidence of creation time, arrival order, or whether
an event preceded a key compromise. Future-clock admission policy is local and
must not be mistaken for a global timestamp rule.

## Canonical Examples

This complete event uses the public example key from MIP-02. Its article body
is a plain paragraph in the CommonMark-based publication format defined in
MIP-04.

```json
{
  "version": 1,
  "id": "945708370d265a3825922c890b2ac7f09fb0d5a68fa5e12e9b768ec0e3790791",
  "signer": "d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a",
  "created_at": 1710000000,
  "kind": 1,
  "header": {
    "publication": "hello-murm",
    "revision": 1,
    "status": "published"
  },
  "content": "Hello Murm.",
  "signature": "d30f034ebad9ab92134afa4949a64620c16544c220deaf0cfdb76797629b8c87570834b45f8602cec2bf5e7629a4953489ae1177dcfb9d86b1d6c0f2181cf200"
}
```

## Validation

1. Bound wire size, decompression, and parse depth.
2. Parse one object using the JSON input rules.
3. Check the eight fields, types, version, and encodings.
4. Recompute the ID and verify the signature under MIP-02.
5. Validate known kinds under their MIP; otherwise apply opaque-kind policy.
6. Apply local acceptance policy before reporting storage.

Unknown versions MUST cause an explicit unsupported-version failure, not an
attempt to process the object as version 1. MIP-03 tracks the remaining error
wire-format decisions.

## Relay Indexing

Core operations address IDs and filter by `kind`, `signer`, and `created_at`.
MIP-03 defines their request syntax. Kind MIPs define header filters.

There is no universal `author` filter and no core filtering of `content`.
A future author/device relationship needs explicit semantics, not a hidden
alias for `signer`.

## Compatibility

This envelope replaces the previous draft's extra `author` and `authorization`
fields and its different hash input. Old signed events MUST NOT be rewritten
and passed off as valid events in the new format.

## Security Considerations

A valid signature proves integrity and control of a key. It does not prove
truth, human identity, non-spam behavior, complete search results, or retention.
Clients and relays MUST independently verify received events.

Application content and external URLs remain untrusted. Use local secret
storage and established cryptographic libraries. Public metadata is visible
even when the body contains ciphertext.

## Open Decisions

MIP-03 defines the experimental resource-limit and timestamp-policy vocabulary.
Before acceptance, verify strict JSON parsing and integer/surrogate rejection
edge cases across independent implementations. Key management and device use
belong to higher layers, not a required identity-lifecycle service in the
envelope; see MIP-07 and MIP-08 for device-subkey and recovery boundaries.
