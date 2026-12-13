# Murm Event Kind Registry

Kinds are assigned by their defining MIPs, not by numeric ranges. A reservation
does not imply accepted semantics or mandatory support by every relay.

## Active draft reservation

| Kind | Name | Defining MIP | Status | Model |
| ---: | --- | --- | --- | --- |
| `1` | `publication` | [MIP-04](MIP-04.md) | `draft` | Immutable complete revisions grouped into a publication |

The rewrite keeps `1` for publications to preserve the existing draft ownership,
not wire compatibility. The event envelope, revision header, and hash input
changed. Old publication events cannot be silently reinterpreted or converted.

## Historical reservations

| Kind | Earlier draft name | Disposition |
| ---: | --- | --- |
| `0` | `profile` | Reserved from the former MIP-04; no current redesigned schema. |
| `2` | `comment` | Reserved from the former MIP-04; no current redesigned schema. |
| `3` | `reaction` | Reserved from the former MIP-04; no current redesigned schema. |

Their previous definitions remain in repository history. These numbers are
not reassigned to unrelated meanings and are not required by the candidate
core profile. Reintroducing their behavior requires a reviewed MIP.

## Areas without allocated numbers

| Area | Owning draft | Remaining prerequisite |
| --- | --- | --- |
| Public signed relay announcements | [MIP-06](MIP-06.md) | Multi-transport wire fields, identity/address binding, validity, updates. |
| Signed user relay lists (outbox/inbox hints) | [MIP-06](MIP-06.md) | Wire fields, update ordering, privacy boundaries. |
| Private-message initialization, per-device subkeys, and receiving info | [MIP-07](MIP-07.md) | Cryptographic profile, device-subkey binding, and announcement formats. |
| Encrypted messages | [MIP-07](MIP-07.md) | Full packet format, multi-device fan-out, and session rules. |
| Delegated signing grants (`delegation`) | [MIP-10](MIP-10.md) | Wire fields, scope bounds, and relay resolution rules. |
| Delegated key revocations (`revocation`) | [MIP-10](MIP-10.md) | Wire fields, bounded retention policy, and recovery rules. |

An unassigned or unsupported number has no semantics a receiver may infer.
A structurally and cryptographically valid event of such a kind may still be
stored opaquely under local policy, but that is not semantic validation.

Core changes and kind evolution follow [MIP-00](MIP-00.md). Opt-in delegated
signing and key revocation are tracked in [MIP-10](MIP-10.md) without modifying
the core MIP-01 envelope.
