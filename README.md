# Murm Protocol MIPs

Murm is a decentralized, local-first protocol for immutable signed events.
Clients publish to relays; relays store, serve, and may propagate events;
other clients retrieve and verify them later.

There is no protocol login, central identity server, or mandatory direct
connection between users. Each MIP defines its kinds and application semantics.

This repository contains **specification drafts, not a relay or client
implementation**. All protocol rules live directly in [the MIPs](mips/README.md)
so there is a single source of truth.

## Trust and limits

- Signatures verify integrity and control of the signing key, not content truth.
- Relays can reject, omit, delete, censor, or stop serving data.
- Local storage confirmation does not prove replication, delivery, or retention.
- Replaceable relays, `.onion` core relays, disposable stealth bridges, and
  offline `.murm` bundles reduce dependence on any single operator or ISP.
- Network anonymization is the client's responsibility (fail-closed Tor, OHTTP,
  stream isolation, no auto-loaded external media); the protocol ensures zero
  account metadata and optional Proof-of-Work for shared anonymous exits.
- Availability still requires a reachable copy, and no transport guarantees
  anonymity against global passive traffic correlation.

No complete private-messaging cryptographic profile or strong anti-blocking
transport is claimed yet. See the [readiness table](mips/MIP-05.md#draft-readiness).

## Event model

```ts
type JsonValue =
  | null | boolean | number | string
  | JsonValue[]
  | { [key: string]: JsonValue }

type Event = {
  version: 1
  id: string
  signer: string
  public_key: string
  created_at: number
  kind: number
  header: { [key: string]: JsonValue }
  content: JsonValue
  signature: string
}
```

Exactly these nine top-level fields are allowed in version 1. `signer` is the
64-character lowercase hex SHA-256 fingerprint of the 1,952-byte FIPS 204
**ML-DSA-65** `public_key` (unpadded base64url). `header` is public, structured
metadata; `content` is a JSON value defined by the kind. JSON numbers at any
depth are restricted to exact safe integers (no floats). No universal
attachment, recipient, device, or delegation field is imposed.

```text
signer        = lowercase_hex(SHA256(UTF8("murm-signer-v1\0") || raw_public_key))
unsigned      = { version, signer, created_at, kind, header, content }
raw_id        = SHA256(UTF8(JCS(unsigned)))
id            = lowercase_hex(raw_id)
signing_input = UTF8("murm-event-v1\0") || raw_id
signature     = base64url_nopad(ML_DSA_65_sign(private_key, signing_input, ctx=""))
```

The hash input is an object, not an array. Pure **ML-DSA-65 (NIST FIPS 204)**
signs the 46-byte domain-separated digest (`"murm-event-v1\0" || raw_id`) with
empty context `ctx = ""`, providing post-quantum authorship integrity by default
while keeping `signer` compact (64 hex chars) for queries, indexes, and QR codes.
[MIP-02](mips/MIP-02.md) contains a complete recomputable FIPS 204 example.

## HTTP interface

| Operation | Method and path |
| --- | --- |
| Publish one event | `POST /events` |
| Retrieve a local event | `GET /events/{id}` |
| Query local events | `POST /events/query` |
| Follow local admissions | `POST /events/sync` |
| Capabilities and policy | `GET /info` |
| Public relay contacts | `GET /relays` |
| Explicit optional exact-ID lookup | `GET /events/{id}?lookup=true` |

A new stored event returns `201` with `stored`. A valid duplicate still stored
returns `200` with `already_stored`. Responses declare `retain_until`; `null`
means no minimum promise. Duplicate submission does not renew retention or
restart propagation.

New accepted events enter bounded default propagation under relay policy.
There is no forwarding flag or user-facing replica-delivery report.

Example query body:

```json
{
  "filters": [{
    "kinds": [1],
    "header": [
      {"path": "/topics", "op": "contains", "value": "tecnologia"}
    ]
  }],
  "limit": 20
}
```

Conditions inside a filter are ANDed; filters are ORed. Header paths are relative
to `header` and must be supported by the relay. Replies contain full `events`
and `next_cursor`. Queries are local; only explicit supported exact-ID lookup
may ask other relays.

Sync follows local admission order, not author time. Its reply has `events`,
`cursor`, and `has_more`. Old events that arrive late can therefore be discovered.

## Publications and messages

Publications use full immutable revisions, identified by
`(signer, kind, publication)` in the current direct-signing draft.
Prefer the greatest revision, then greatest event ID. No predecessor chain is
required.

Published articles carry [CommonMark](mips/MIP-04.md#published-content) with
explicit bounded extensions in `content`, and optional structured bibliographic
entries in `header.references` (no YAML frontmatter).

Withdrawal is another revision with `status: withdrawn` and `content: null`.
It changes current presentation, not the validity or availability of retained
history. `view: current` selects the preferred revision before filtering and
uses live keyset pagination with bounded high-water tombstone retention.

[Private messages](mips/MIP-07.md) are a separate higher-level track using
Double Ratchet with planned per-device subkeys and an optional future push
transport. Sender and recipient keys are visible for delivery; the body and
conversation metadata such as topics and reply references are encrypted. The
session setup and full packet format remain open.

## MIPs

| MIP | Responsibility | Status |
| --- | --- | --- |
| [MIP-00](mips/MIP-00.md) | Process, allocation, and evolution | `draft` |
| [MIP-01](mips/MIP-01.md) | Common event envelope | `draft` |
| [MIP-02](mips/MIP-02.md) | Canonical IDs and signatures | `draft` |
| [MIP-03](mips/MIP-03.md) | HTTP publication, query, sync, capabilities | `draft` |
| [MIP-04](mips/MIP-04.md) | Publications, revisions, and withdrawal | `draft` |
| [MIP-05](mips/MIP-05.md) | Compatibility, trust boundaries, and readiness | `draft` |
| [MIP-06](mips/MIP-06.md) | Relay discovery, propagation, recovery, lookup | `draft` |
| [MIP-07](mips/MIP-07.md) | Private-message architecture and security requirements | `draft` |
| [MIP-08](mips/MIP-08.md) | Application portability and key-management guidance | `draft` |
| [MIP-09](mips/MIP-09.md) | Client anonymization tiers, privacy hygiene, and blocking resistance | `draft` |
| [MIP-10](mips/MIP-10.md) | Opt-in delegated signing and key revocation (anti-confiscation) | `draft` |
| [MIP-11](mips/MIP-11.md) | Author profiles (`kind: 0`) and threaded comments (`kind: 2`) | `draft` |

See [KIND-REGISTRY.md](mips/KIND-REGISTRY.md) for draft and historical reservations.
Kind numbers do not imply behavior by range.

## Remaining work

The MIPs define the hardened draft core, while several higher-level areas remain
explicitly open: inline citation fallback and link URIs, signed relay
announcements and user relay lists, the private-message cryptographic profile
and per-device subkeys, optional push transports, and stronger anti-blocking
transports. Identity in version 1 is the signing key; custody, backup, recovery,
and device management belong to users and applications.

The [experimental publication test profile](mips/MIP-05.md#experimental-publication-test-profile)
specifies the initial relay/CLI implementation: complete `/info` and errors,
per-kind retention, durable cursors, live keyset `view: current` with bounded
tombstone reclamation, and bounded propagation between manually configured
peers. It includes concrete acceptance scenarios.

None of the MIPs is marked accepted or final. Do not treat architectural
agreement as a security review or a production interoperability claim.

## License

The specification text, documentation, and examples in this repository are
licensed under the Apache License, Version 2.0 (`Apache-2.0`). See
[LICENSE](LICENSE) for the full terms. Independent implementations of the Murm
protocol may be distributed under any license (permissive, copyleft, or
proprietary).
