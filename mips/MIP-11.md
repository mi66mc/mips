# MIP-11: Author Profiles and Comments

Status: `draft`

## Kind Allocation

This MIP activates two previously reserved event kinds in
[KIND-REGISTRY.md](KIND-REGISTRY.md):

- Kind `0`: `profile` (replaceable author identity metadata).
- Kind `2`: `comment` (revisioned, withdrawable replies to publications or other
  comments).

Their new schemas use the MIP-01 nine-field post-quantum envelope (ML-DSA-65)
and MIP-04 complete revision semantics. They are not wire-compatible with
pre-redesign drafts.

## Abstract

Authors publish human-readable profile metadata (`kind: 0`) and threaded
comments (`kind: 2`) using the same immutable revision, withdrawal, `view:
current`, and three-state anti-rollback model established by [MIP-04](MIP-04.md).

## Motivation

Raw 64-character `signer` fingerprints are unreadable in user interfaces, and
standalone publications without replies leave readers with no portable
discussion layer. Reusing MIP-04's complete-revision model avoids introducing a
second mutable state machine in relays or clients.

## Specification

### Kind `0`: Author Profile (`profile`)

Each logical author has a single profile slot identified by:

```text
(logical_author, 0, "")
```

In direct-signing mode, `logical_author` is `event.signer`. When
[MIP-10](MIP-10.md) delegation is active, `logical_author` resolves to `master`.

#### Header (`kind: 0`)

```ts
type ProfileHeader = {
  revision: number
  status: "published" | "withdrawn"
}
```

- `revision`: positive safe integer (`>= 1`), incremented by editing clients.
- `status`: required string, either `"published"` or `"withdrawn"`.
- Unknown optional header members are permitted, remain signed, and are ignored
  by receivers that do not understand them.

#### Content (`kind: 0`)

When `status` is `"withdrawn"`, `content` MUST be `null`.

When `status` is `"published"`, `content` MUST be a JSON object:

```ts
type ProfileLink = {
  label: string
  url: string
}

type ProfileContent = {
  name?: string
  display_name?: string
  about?: string
  website?: string
  avatar?: string
  links?: ProfileLink[]
}
```

Validation bounds (measured in Unicode scalar values):

- `name`: optional string, 1–64 scalars (short handle or pen name; not globally
  unique).
- `display_name`: optional string, 1–100 scalars.
- `about`: optional string, 0–1000 scalars.
- `website`: optional string, 1–512 scalars (clients MUST validate scheme as
  `https:` or `http:` before making clickable).
- `avatar`: optional string, 1–512 scalars (intended for future SHA-256
  content-addressed blob URIs; per [MIP-09](MIP-09.md), clients MUST NOT
  automatically fetch untrusted external HTTP/HTTPS avatar URLs).
- `links`: optional array of 0–20 objects, each with required `label` (1–64
  scalars) and required `url` (1–512 scalars).
- Unknown optional members inside `content` are allowed and preserved.

---

### Kind `2`: Comments and Replies (`comment`)

Comments are revisioned, withdrawable replies identified by:

```text
(logical_author, 2, header.comment)
```

#### Header (`kind: 2`)

```ts
type CommentHeader = {
  comment: string
  revision: number
  status: "published" | "withdrawn"
  reply_to: string
  root?: string
  language?: string
}
```

- `comment`: stable identifier of 1–128 ASCII characters matching
  `[A-Za-z0-9][A-Za-z0-9._~-]{0,127}`, chosen by the author (case-sensitive).
  Reusing `comment` revises or withdraws the same comment.
- `revision`: positive safe integer (`>= 1`).
- `status`: required string, `"published"` or `"withdrawn"`.
- `reply_to`: required 64-character lowercase hexadecimal event ID of the parent
  event (a `kind: 1` publication or a parent `kind: 2` comment).
- `root`: optional 64-character lowercase hexadecimal event ID of the top-level
  root event in a thread. Clients replying to a nested comment SHOULD set `root`
  to the top-level publication's event ID so readers can fetch an entire thread
  in a single query.
- `language`: optional string of 1–64 Unicode scalar values (BCP 47 recommended).
- Unknown optional header members are permitted and preserved.

#### Content (`kind: 2`)

- When `status` is `"published"`, `content` MUST be a JSON string containing
  CommonMark text subject to the same untrusted rendering rules as
  [MIP-04](MIP-04.md) (no active HTML, no scripts, no auto-loaded external media).
- When `status` is `"withdrawn"`, `content` MUST be `null`.

### Revision Preference, Current View, and Anti-Rollback

Both `kind: 0` and `kind: 2` follow the exact MIP-04 preference and retention
rules:

1. Among valid non-revoked revisions of the same logical identity, prefer the
   greatest `revision`, breaking ties by greatest lowercase hexadecimal `id`.
2. `view: current` selects the winning revision BEFORE evaluating query filters
   (so filtering `status = "published"` never resurrects an older revision behind
   a winning withdrawal).
3. Relays supporting `kind: 0` or `kind: 2` in `features.current_kinds` MUST
   maintain the same three-state high-water anti-rollback table (Active,
   Protected Tombstone, Orphan Tombstone) with bounded `publication_states`
   reclamation.

## Canonical Examples

These are illustrative unsigned fragments, not wire-ready signed events.

A published profile (`kind: 0`):

```json
{
  "kind": 0,
  "header": {
    "revision": 1,
    "status": "published"
  },
  "content": {
    "name": "ana",
    "display_name": "Ana Silva",
    "about": "Independent researcher writing about network censorship.",
    "links": [
      {"label": "Archive", "url": "https://archive.example/ana"}
    ]
  }
}
```

A published comment (`kind: 2`) replying to a publication:

```json
{
  "kind": 2,
  "header": {
    "comment": "c-01j9x4k2",
    "revision": 1,
    "status": "published",
    "reply_to": "347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed23",
    "root": "347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed23",
    "language": "en"
  },
  "content": "Great summary — the DNS interference section matches what we observed locally."
}
```

Withdrawing that comment uses `revision: 2`, `status: "withdrawn"`, the same
`comment` and `reply_to`, and `"content": null`.

## Validation

Verify MIP-01 and MIP-02 first, then validate:

- For `kind: 0`: positive safe integer `revision`, explicit `status`, and
  bounded object (`published`) or `null` (`withdrawn`) `content`.
- For `kind: 2`: valid `comment` identifier, positive safe integer `revision`,
  explicit `status`, 64-char lowercase hex `reply_to`, optional 64-char lowercase
  hex `root`, optional bounded `language`, and string (`published`) or `null`
  (`withdrawn`) `content`.

Relays do NOT require the referenced `reply_to` or `root` event to exist locally
before admitting a comment (preserving out-of-order and multi-relay operation).

## Relay Indexing

Eligible `header_filters` capabilities (paths relative to `header`):

| Kind | Path | Operators | Purpose |
| ---: | --- | --- | --- |
| `0` | `/revision` | `eq` | Specific profile revision. |
| `0` | `/status` | `eq` | Published or withdrawn profile. |
| `2` | `/comment` | `eq` | Stable comment identifier. |
| `2` | `/revision` | `eq` | Specific comment revision. |
| `2` | `/status` | `eq` | Published or withdrawn comment. |
| `2` | `/reply_to` | `eq` | Direct replies to an event ID. |
| `2` | `/root` | `eq` | All replies belonging to a thread root ID. |
| `2` | `/language` | `eq` | Exact stored language tag. |

## Compatibility

Both kinds operate exclusively inside the MIP-01 nine-field envelope and MIP-03
HTTP endpoints. Relays that do not validate `kind: 0` or `kind: 2` may reject
them with `unsupported_kind` or store them opaquely if `accept_unknown_kinds` is
enabled.

## Security Considerations

- **No unique usernames:** `profile.name` is self-asserted metadata, not a global
  username registry. Multiple signers may claim the same name; clients MUST
  distinguish authors by their verified `signer` fingerprint (or `MIP-10` master
  fingerprint).
- **Zero external IP leaks:** clients MUST NOT auto-load remote `avatar` or
  embedded image URLs from profiles or comments (MIP-09).
- **Comment spam:** open comment threads are high-value spam targets; relays
  SHOULD apply per-kind byte limits, rate limits, and optional PoW (`header.pow`
  or `Murm-Pow`) to `kind: 2`.
- **Untrusted Markdown:** render `kind: 2` CommonMark as untrusted input with no
  active HTML or script execution.

## Open Decisions

Define a standardized content-addressed URI scheme for `profile.avatar` once
SHA-256 blob storage is specified, and evaluate whether `kind: 2` should gain an
optional publication-level `(signer, publication)` thread target in addition to
exact event IDs (`reply_to`/`root`).
