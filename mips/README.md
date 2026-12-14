# Murm Improvement Proposals

These MIPs contain the October 2026 redesign. They replace the previous
experimental draft rather than extending its ten-field event, array hash,
batch API, or predecessor chains.

All proposals remain `draft`. Some define concrete wire behavior; others record
architecture with explicit Open Decisions. No accepted compatibility profile
or complete private-message cryptographic suite is claimed.

## Reading order

1. [MIP-00](MIP-00.md): proposal process and kind ownership.
2. [MIP-01](MIP-01.md) and [MIP-02](MIP-02.md): envelope and verification.
3. [MIP-03](MIP-03.md): publication, local query, sync, and capability boundaries.
4. [MIP-04](MIP-04.md): articles, revision conflicts, withdrawal, and current view.
5. [MIP-06](MIP-06.md): discovery, multi-transport relays, private bridges, `.murm` bundles, propagation, and lookup.
6. [MIP-07](MIP-07.md), [MIP-08](MIP-08.md), and [MIP-10](MIP-10.md): private messages, portability, and opt-in key delegation/revocation.
7. [MIP-09](MIP-09.md): client anonymization tiers, privacy hygiene, and blocking resistance.
8. [MIP-05](MIP-05.md): candidate compatibility profile and readiness gaps.

## Proposal index

| MIP | Title | Status |
| --- | --- | --- |
| [MIP-00](MIP-00.md) | MIP Process | `draft` |
| [MIP-01](MIP-01.md) | Event Format | `draft` |
| [MIP-02](MIP-02.md) | Event IDs and Signatures | `draft` |
| [MIP-03](MIP-03.md) | Relay HTTP Interface | `draft` |
| [MIP-04](MIP-04.md) | Publications and Revisions | `draft` |
| [MIP-05](MIP-05.md) | Compatibility and Trust Boundaries | `draft` |
| [MIP-06](MIP-06.md) | Relay Discovery and Event Exchange | `draft` |
| [MIP-07](MIP-07.md) | Private Messaging | `draft` |
| [MIP-08](MIP-08.md) | Portability and Key Management Guidance | `draft` |
| [MIP-09](MIP-09.md) | Connectivity, Privacy, and Blocking Resistance | `draft` |
| [MIP-10](MIP-10.md) | Delegated Signing and Key Revocation | `draft` |
| [MIP-11](MIP-11.md) | Author Profiles and Comments | `draft` |

The [kind registry](KIND-REGISTRY.md) distinguishes active draft reservations
from historical reservations and unassigned future kinds.

## Structure and review

Each MIP follows MIP-00: status, allocation, abstract, motivation, specification,
canonical examples, validation, relay indexing, compatibility, and security.
Incomplete drafts explicitly state what must be decided before acceptance.

Examples are inline. Fragments and placeholder values are labeled; only
complete cryptographic examples claim reproducible IDs/signatures.
There are no required external schemas, test-vector packages, or generators.

Review the protocol across MIP boundaries: storing a kind does not imply
semantic validation or indexed queries; local acknowledgement is not delivery;
a current view is not raw history; sync order is not author time; ciphertext
storage is not a complete private-message security profile.
