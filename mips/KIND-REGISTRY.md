# Murm Event Kind Registry

Kinds are assigned by their defining MIPs, not by numeric ranges. A reservation
does not imply accepted semantics or mandatory support by every relay.

## Active draft allocations

| Kind | Name | Defining MIP | Status | Model |
| ---: | --- | --- | --- | --- |
| `0` | `profile` | [MIP-11](MIP-11.md) | `draft` | Replaceable author profile metadata (`view: current`) |
| `1` | `publication` | [MIP-04](MIP-04.md) | `draft` | Immutable complete revisions grouped into a publication (`view: current`) |
| `2` | `comment` | [MIP-11](MIP-11.md) | `draft` | Revisioned, withdrawable threaded replies (`view: current`) |
| `4` | `relay_announcement` | [MIP-06](MIP-06.md) | `draft` | Signed public multi-transport relay announcement (`GET /relays`, `view: current`) |
| `5` | `relay_list` | [MIP-06](MIP-06.md) | `draft` | Signed user outbox/inbox relay hints (`view: current`) |
| `6` | `delegation` | [MIP-10](MIP-10.md) | `draft` | Master-signed device key delegation grant |
| `7` | `revocation` | [MIP-10](MIP-10.md) | `draft` | Master-signed delegation and/or device key revocation |

The rewrite keeps `0`, `1`, and `2` aligned with their earlier draft concepts
while replacing their wire schemas with the MIP-01 nine-field post-quantum
envelope (FIPS 204 ML-DSA-65) and MIP-04 complete-revision semantics. Old
pre-redesign events cannot be silently reinterpreted or converted.

## Historical reservations

| Kind | Earlier draft name | Disposition |
| ---: | --- | --- |
| `3` | `reaction` | Reserved from the former MIP-04; no current redesigned schema. |

Its previous definition remains in repository history. Kind `3` is not
reassigned to an unrelated meaning and requires a reviewed MIP before
reintroduction.

## Areas without allocated numbers

| Area | Owning draft | Remaining prerequisite |
| --- | --- | --- |
| Private-message initialization, per-device subkeys, and receiving info | [MIP-07](MIP-07.md) | Cryptographic profile, device-subkey binding, and announcement formats. |
| Encrypted messages | [MIP-07](MIP-07.md) | Full packet format, multi-device fan-out, and session rules. |

An unassigned or unsupported number has no semantics a receiver may infer.
A structurally and cryptographically valid event of such a kind may still be
stored opaquely under local policy, but that is not semantic validation.

Core changes and kind evolution follow [MIP-00](MIP-00.md). Opt-in delegated
signing (`kind: 6`) and key revocation (`kind: 7`) are specified in
[MIP-10](MIP-10.md) without modifying the core MIP-01 envelope.
