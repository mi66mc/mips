# MIP-10: Delegated Signing and Key Revocation

Status: `draft`

## Kind Allocation

This MIP will own two event kinds: `delegation` and `revocation`. Their kind
numbers and final wire schemas are not allocated yet; see
[KIND-REGISTRY.md](KIND-REGISTRY.md). This MIP uses the optional
`header.delegation` field reserved in [MIP-01](MIP-01.md).

## Abstract

This MIP defines an opt-in key-delegation and revocation architecture so
high-risk users can keep an offline master key while signing daily events with
revocable device keys, without changing the eight-field MIP-01 envelope.

## Motivation

In single-key mode (MIP-01, MIP-04), seizing or compromising a user's phone
exposes the only signing key: an attacker can withdraw all existing
publications or publish forged revisions permanently, with no recovery path.
Separating an offline master key from everyday device keys bounds the damage of
device confiscation and enables recovery under the same logical authorship.

## Specification

### Roles and opt-in scope

MIP-10 is optional. Simple deployments and users continue signing directly with
a single key (`signer` is the author, with no `header.delegation`).

When using MIP-10:

- **Master key (`master`):** long-lived Ed25519 identity anchor kept offline
  (for example on paper, a hardware signer, or an air-gapped device). Used only
  to sign delegation events, revocation events, or emergency overrides.
- **Device key (`device`):** everyday Ed25519 key stored on a phone or laptop.
  Signs application events (such as MIP-04 publications) under a delegation.

### Delegation grant

The `master` key publishes a signed `delegation` event naming:

- `delegate`: 64-character lowercase hexadecimal Ed25519 public key of `device`.
- `allowed_kinds`: non-empty array of event kinds the delegate may sign (for
  example `[1]`). A delegation MUST NOT authorize signing further `delegation`
  or `revocation` events (no transitive delegation chains).
- `can_withdraw`: optional boolean (default `true`). When set to `false`, the
  delegate MAY sign `status: "published"` MIP-04 revisions but is NOT
  authorized to sign `status: "withdrawn"` revisions under `master`—preventing
  a confiscated phone from even temporarily withdrawing archived publications.
- `not_before` and `not_after`: optional non-negative safe-integer Unix
  timestamps expressing advisory validity bounds.

The delegation event's MIP-02 `id` is its `delegation_id`.

### Delegated events

A delegated device signs an ordinary MIP-01 event with `signer = device` and
includes `"delegation": "<delegation_id>"` inside `header`.

A MIP-10-aware verifier attributes that event to `master` only when all of the
following hold:

1. The event passes MIP-01 and MIP-02 verification under `signer = device`.
2. A valid `delegation` event with `id == header.delegation` is known and
   verified under `signer = master`.
3. `delegation.header.delegate == event.signer`.
4. `event.kind` is included in `delegation.header.allowed_kinds`, and for MIP-04
   `status: "withdrawn"` events, `delegation.header.can_withdraw` is not
   `false`.
5. No valid `revocation` event signed by `master` revokes `delegation_id` or
   `device`.

For MIP-04 publications, MIP-10-aware clients and relays resolve logical
publication identity to `(master, kind, header.publication)` and apply the
following **revocation-safe precedence** (preventing a confiscated device from
locking a publication by publishing `revision: 9007199254740991`):

1. Any valid revision signed by `master` or a **non-revoked** delegate ALWAYS
   takes precedence over any revision signed by a **revoked** delegate,
   regardless of revision number.
2. Among valid non-revoked revisions (from `master` and active delegates),
   apply standard MIP-04 preference (greatest `revision`, then greatest
   hexadecimal `id`).

MIP-10-aware relays MUST record the winning revision's `signer` and
`delegation_id` alongside its high-water state so that receiving a `revocation`
immediately excludes revoked delegates from `view: current` and allows `master`
or a newly delegated `device-2` to supersede or restore any publication—even if
the compromised device published `MAX_SAFE_INTEGER`.

### Revocation and recovery after confiscation

If a device is lost, compromised, or confiscated:

1. The user retrieves the offline `master` key and publishes a signed
   `revocation` event referencing:
   - `revoked_delegation`: revokes only that specific `delegation_id`; and/or
   - `revoked_delegate`: permanently revokes that `device` public key under
     `master` (any subsequent `delegation` granting authority to that same
     compromised `device` key MUST be ignored).
2. MIP-10-aware relays and clients stop attributing events from the revoked
   device/delegation to `master`, exclude its revisions from current preference
   selection, and recompute preferred revisions from remaining non-revoked
   editions.
3. The user issues a fresh `delegation` for `device-2` (or signs directly with
   `master`) and publishes a clean valid revision (higher than any non-revoked
   revision) for any publication that needs restoration or updates—never blocked
   by extreme revision numbers forged by the revoked device.

### Discovering delegated events and out-of-order arrival

Because MIP-03 `signers` filters match top-level `event.signer` (which is
`device`, not `master`), querying `signers: [master]` alone will not return
events signed by delegated devices.

A MIP-10-aware client following `master` therefore resolves authorship in two
steps that work **even on relays without MIP-10 support**:

1. Query/sync `signers: [master]` for `delegation` and `revocation` events to
   determine the set of active (non-revoked) `delegate` keys.
2. Query/sync `signers: [master, device-1, device-2, ...]` for application
   kinds (such as kind `1`) and resolve logical publication authorship locally.

Because Murm events can arrive in any order:

- **Delegated event arrives before `delegation`:** a verifier MUST NOT
  attribute the event to `master` until the referenced `delegation` event is
  obtained and verified. Nodes may store the event under `signer = device` per
  local policy and re-attribute it once `delegation` arrives.
- **`revocation` arrives before (or after eviction of) `delegation`:** nodes
  MUST persist the revocation record regardless of whether the referenced
  `delegation` is currently stored, so a later arrival of that `delegation`
  cannot reactivate a revoked grant or key.

### Cryptographic limits (no global clock)

Murm has no global trusted timestamp authority and `created_at` is untrusted.
A `revocation` event therefore **cannot cryptographically prove** whether an
event signed by a stolen `device` key was created one minute before or one
minute after confiscation.

Accordingly, revocation terminates ongoing delegated authority and enables
clean recovery via `master` or a fresh delegate, rather than pretending to
establish a globally trusted retroactive cutoff timestamp. Clients that already
cached prior editions retain them locally, and `master` can explicitly
republish or restore any affected work at a higher revision.

## Canonical Examples

These are illustrative unsigned fragments; kind numbers are not allocated yet.

A delegation fragment (signed by `master`):

```json
{
  "header": {
    "delegate": "<64-hex-device-pubkey>",
    "allowed_kinds": [1],
    "can_withdraw": false
  },
  "content": null
}
```

A delegated publication header fragment (signed by `device`):

```json
{
  "header": {
    "delegation": "<64-hex-delegation-event-id>",
    "publication": "artigo-123",
    "revision": 2,
    "status": "published"
  },
  "content": "Updated report."
}
```

A revocation fragment (signed by `master`):

```json
{
  "header": {
    "revoked_delegation": "<64-hex-delegation-event-id>",
    "revoked_delegate": "<64-hex-device-pubkey>"
  },
  "content": null
}
```

## Validation

Before accepting this MIP, implementations must demonstrate:

- Verification of delegation scope (`delegate` match, `allowed_kinds`,
  `can_withdraw: false` enforcement, rejection of transitive delegation).
- Logical publication resolution under `(master, kind, publication)` across
  `device-1`, `device-2`, and `master`.
- Immediate cessation of authority for a revoked device once the revocation
  event is received, including recovery even when the revoked device forged
  `revision: 9007199254740991` (`MAX_SAFE_INTEGER`).
- Safe degradation on relays/clients without MIP-10 support (no unintended
  authority granted over `master`'s direct publications).

## Relay Indexing

Relays supporting MIP-10 will need indexed lookups for `delegation` and
`revocation` events by `signer` (`master`) and `delegate`, and must retain
known revocations with anti-rollback care analogous to MIP-04 publication
high-water state. Exact filter paths will be fixed when the kinds are
allocated.

## Compatibility

Non-MIP-10 implementations remain compatible with MIP-01 and MIP-02: they
verify `signer = device` directly and ignore `header.delegation`, which fails
safe because a device key never gains implicit authority over `master`'s own
publications on an unaware node.

## Security Considerations

Compromising the offline `master` key itself still compromises the entire
identity; keep `master` off everyday network-connected devices.

A dishonest relay can omit a `revocation` event and keep serving revoked
delegated revisions to fresh clients. Clients SHOULD fetch `master`'s
delegation/revocation state from multiple independent relays or outbox hints
(MIP-06). Because `created_at` is untrusted, do not treat `not_before` or
`not_after` as hard cryptographic proofs of signing time.

## Open Decisions

Allocate kind numbers for `delegation` and `revocation`, finalize wire fields
and relay query/current-view interaction when resolving `(master, kind,
publication)`, define bounded revocation-retention policies (avoiding unbounded
state DoS as in MIP-03/MIP-04), and specify client UX for offline master
signing.
