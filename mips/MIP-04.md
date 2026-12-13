# MIP-04: Publications and Revisions

Status: `draft`

## Kind Allocation

This rewritten draft retains kind `1` as the `publication` reservation.
Its new semantics are not compatible with the earlier draft.

The earlier profile, comment, and reaction reservations remain recorded in
[KIND-REGISTRY.md](KIND-REGISTRY.md) but are not defined or required by this
redesign. They need separate reviewed specifications before reintroduction.

## Abstract

Short posts and long articles are publications with a stable identity and
immutable complete revisions. Withdrawal changes the preferred editorial state,
not the existence or cryptographic validity of historical copies.

## Motivation

An author should be able to revise, cite, withdraw, and restore an article
without depending on mutable records controlled by one application or relay.

## Specification

### Stable publication and complete revisions

The common publication header uses:

```ts
type PublicationReference = {
  id: string
  title: string
  authors?: string[]
  published?: string
  url?: string
  note?: string
}

type PublicationHeader = {
  publication: string
  revision: number
  status: "published" | "withdrawn"
  title?: string
  summary?: string
  topics?: string[]
  language?: string
  references?: PublicationReference[]
}
```

`publication` is a stable identifier of 1–128 ASCII characters matching
`[A-Za-z0-9][A-Za-z0-9._~-]{0,127}`, chosen by the author. Comparison is
case-sensitive. Reusing it means revising the same work, not creating another.
It need not equal the title, and a title change must not change this identity.

`title` and `summary` are optional strings of at most 200 and 1000 Unicode
scalar values respectively. `topics` is an optional array of 0–20 unique
strings, each with 1–64 Unicode scalar values. `language` is an optional
non-empty string of at most 64 Unicode scalar values; apps SHOULD use a BCP 47
language tag, but relay validation only checks its string bounds.

`references` is an optional array of 0–200 bibliographic entries, each with a
unique `id` (1–64 ASCII characters matching
`[A-Za-z0-9][A-Za-z0-9._:-]{0,63}`) and required `title` (1–300 Unicode scalar
values), plus optional `authors` (0–50 strings of 1–128 scalar values),
`published` (1–64 scalar values), `url` (1–2048 scalar values), and `note`
(1–500 scalar values). Unknown optional members inside a `PublicationReference`
object (such as `doi`, `isbn`, or `publisher`) are allowed and remain signed;
receivers preserve them and ignore fields they do not understand. Compare all
metadata exactly without normalization.

`header` is the single source of truth for structured publication metadata.
Do not duplicate metadata in an embedded YAML frontmatter block inside
`content`. Unknown header members are allowed as optional metadata and remain
signed. Receivers preserve them but do not infer unsupported behavior. An
extension that changes revision preference, authorization, or other security
semantics requires a separately specified compatible mechanism or a new kind
under MIP-00.

For the direct-signing model in this draft, the logical identity is:

```text
(signer, kind, header.publication)
```

The conceptual author is the signer here. This draft does not define a
separate logical author or device-author relationship. A different signer
cannot revise or withdraw this author's publication by copying its identifier.

`revision` is a positive safe integer. Start at `1`; an editing client uses the
greatest known revision plus one. At the maximum representable value it must
report exhaustion rather than wrap around. Not knowing an existing higher
revision can cause a conflict; it does not establish an exclusive next number.

`status` is explicitly required in this rewritten draft. A published revision
contains the full article snapshot. A withdrawn revision has `content: null`.
There is no inherited `previous` field or predecessor-chain validation.
Receiving revision 5 without revisions 1–4 does not prevent validating its
complete signed snapshot.

### Published content

When `status` is `published`, `content` MUST be a JSON string containing the
complete article in [CommonMark](https://spec.commonmark.org/0.31.2/) with a
small, portable set of extensions:

- GFM tables and footnotes for structured prose.
- Optional delimited math (`$...$` inline and `$$...$$` display).
- Optional inline citations (`[@id]` or `[@id, locator]`) referencing entries
  declared in `header.references`.

Use the original Markdown source as the signed value; do not replace it with
rendered HTML or reformat the source before verifying the event. Do not rely on
YAML frontmatter blocks inside `content` for metadata or bibliographies: all
structured metadata and citation definitions travel in `header`, avoiding
duplicated metadata and YAML parser attack surface.

Rendering citations MUST NOT depend on fetching an external bibliography.
Bibliographic `url` values may be displayed as untrusted links after scheme
validation (e.g. `https:` or `http:` only). Reference completeness between
inline `[@id]` tokens and `header.references` is an authoring/rendering check;
relay event validation checks the body type and bounded `header` structure
without parsing Markdown.

The MIP defines the interchange format, not the editor, renderer, or any
external tool dependency. Clients that do not implement optional math or
citation formatting SHOULD degrade gracefully by displaying the readable source
text. Relays validate the signed string and bounded metadata; they do not
render articles.

Because external image and media URLs leak reader IPs to third-party hosts
(MIP-09), self-contained media and evidentiary attachments (such as photos or
documents) are intended to use future SHA-256 content-addressed blob references
transportable over relays, `.onion` links, and `.murm` bundles rather than
untrusted external image hosts.

### Preferred revision and conflicts

Among valid events for the same publication:

1. Prefer the greatest revision number.
2. On a tie, prefer the greatest hexadecimal event ID.

Both conflicting revisions remain events. The tie-breaker is deterministic,
not chronological proof, a merge, or a way to determine the author's intent.
Clients that know a conflict SHOULD show it to the author. The author can
publish a consolidated complete revision with a higher number.

No predecessor retrieval or other-relay lookup is necessary to compare complete
known revisions. Equal known valid sets produce the same preference, but
different relays may know different sets or hide newer events.

### Withdrawal and restoration

A higher `withdrawn` revision stops the publication being presented as active
once that revision is preferred. It need not repeat the old article text.

A still higher `published` revision can restore the work with its complete
content. A withdrawal is therefore reversible. It is not a global deletion
command and does not invalidate historical event signatures.

Relays may retain and serve withdrawn or older revisions. Raw queries and
exact-ID fetches may find them; the user can ask for any retained revision.
A revision-number search may find several conflicting events, whereas an ID
identifies one exact signed event.

### Current view and retention

MIP-03 `view: current` selects the preferred revision before applying result
filters. A preferred withdrawal is returned unless excluded by a filter.
Filtering for published content must not fall back to an earlier revision.
The same applies to removed topics and changed metadata.

Evicting the preferred event MUST NOT silently promote a known older revision
to current. A relay needs enough verified preference state to suppress that
fallback, or must report that the current view cannot be provided. It must not
fabricate a replacement event from local metadata.

Persist a high-water record for each known publication: greatest validated
`(revision, id)` and its published/withdrawn status. This is local metadata
derived from a verified event; it is never a fabricated signed event.
Keep it across ordinary restarts for as long as any lower revision of that
publication remains stored locally, and for at least the advertised
`publication_tombstone_seconds` after the winning revision expires.

If the winner is no longer servable, omit the publication from current results
without substituting a lower revision. Raw history and exact retrieval may
still serve retained older editions. A higher valid revision can become current.

To prevent permanent state-exhaustion denial of service under open admission,
high-water records are classified into three states and are **not** required to
live forever:

- **Active publication:** the winning revision is still stored and locally
  servable; its high-water record MUST NOT be evicted while it remains servable.
- **Protected tombstone:** the winning revision is no longer servable, but at
  least one lower revision of `(signer, kind, publication)` remains stored
  locally; its high-water record MUST NOT be evicted while any lower revision
  remains servable.
- **Orphan tombstone:** no revision of `(signer, kind, publication)` (neither
  the winning revision nor any lower revision) remains locally servable.

Garbage-collection and budget rules:

- Once a record becomes an **orphan tombstone** and
  `publication_tombstone_seconds` has elapsed since the last servable revision
  expired, the relay MAY garbage-collect it.
- Under `publication_states` budget pressure, the relay SHOULD evict **orphan
  tombstones** (oldest first) before rejecting new publications.
- A relay whose local policy discards older revisions once a higher revision is
  accepted reduces protected-tombstone retention pressure accordingly.
- Only when the `publication_states` budget is filled by **active publications
  and protected tombstones** MUST the relay reject a new publication with
  `limit_exceeded` (or disable `current_kinds`) rather than dropping an active
  publication or resurrecting an older retained edition.

Once both all revisions and the tombstone for a publication have expired and
been evicted, the relay retains no memory of that publication and cannot prevent
a later standalone resubmission of an older revision. Global eternal
anti-rollback is impossible under finite storage and permissionless admission.
An explicit store reset invalidates all cursors and cached current-view
knowledge of that instance.

Clients with known higher revisions keep the same anti-rollback rule locally.
A fresh client cannot prove a relay has not omitted a newer event.
Current view is local knowledge, never a global latest-version proof.

### Links and subscriptions

Stable references name the signer, kind, and publication identifier. Citations
to a particular edition use its event ID. The URI spelling remains open.

Subscriptions should include edits and withdrawals using stable publication
identity, rather than only mutable status or topic filters.

## Canonical Examples

The complete signed example is in [MIP-01](MIP-01.md); the following are
unsigned fragments, not wire-ready events.

A published revision:

```json
{
  "header": {
    "publication": "artigo-123",
    "revision": 4,
    "status": "published",
    "title": "Network blocking overview",
    "topics": ["tecnologia"],
    "language": "pt-BR",
    "references": [
      {
        "id": "rfc9505",
        "title": "A Survey of Worldwide Censorship Techniques",
        "published": "2024",
        "url": "https://www.rfc-editor.org/rfc/rfc9505.html",
        "note": "RFC 9505"
      }
    ]
  },
  "content": "## Network blocking\n\nDNS interference and IP blocking target different parts of a connection [@rfc9505, sec. 5]."
}
```

A withdrawal:

```json
{
  "header": {
    "publication": "artigo-123",
    "revision": 5,
    "status": "withdrawn"
  },
  "content": null
}
```

A restoration uses revision `6`, `status: published`, and the full article.
All three are submitted through the same `POST /events` operation.

If revisions 4 and 5 are known, a raw history query can return both. A current
query returns 5. A current query restricted to `status = published` returns
neither, not revision 4.

## Validation

Verify MIP-01 and MIP-02 first. Validate the publication identity, positive
revision, explicit status, and content type: a string for `published` or
`null` for `withdrawn`. Relays do not need to render the article or fetch its
sources to validate an event. Do not require missing previous editions or
trust `created_at` to break conflicts.

Before accepting this MIP, verify the content and metadata constraints with
cases for concurrent revisions, unknown predecessors, other-signer withdrawal,
restoration, filtering before/after preference, and eviction of the winner.

## Relay Indexing

Paths are relative to `header`:

| Path | Operators | Purpose |
| --- | --- | --- |
| `/publication` | `eq` | Stable work identifier. |
| `/revision` | `eq` | A requested edition number, possibly with conflicts. |
| `/status` | `eq` | Published or withdrawn. |
| `/topics` | `contains` | Exact topic membership. |
| `/language` | `eq` | Exact stored language value. |

These are eligible capabilities, not mandatory indexes on every relay.
Combine them with a signer and kind filter to scope a publication.
Titles and article text are not implicitly searchable.

## Compatibility

This replaces the earlier `document/previous` chain, lowest-ID tie-break,
bundled social-kind profile, and earlier Pandoc/YAML-frontmatter draft.
Published content now uses CommonMark with explicit extensions and structured
`header.references`. Migration requires newly signed events; an old event's
identity cannot survive a change to its signed structure.

## Security Considerations

A high revision is an author's declared preference, not a network consensus
result. Malicious authors can publish extreme revision values; other signers
cannot take over that publication by doing so.

In direct single-key mode (without [MIP-10](MIP-10.md)), compromising the
signing key allows an attacker to publish forged revisions or withdraw all of
that key's existing publications. High-risk authors facing device confiscation
can use opt-in offline master keys and revocable device keys under MIP-10.

Render content as untrusted input. Clients MUST NOT render raw HTML from the
source as active HTML, execute scripts or filters, evaluate arbitrary TeX
macros or file-inclusion directives in math blocks, or parse untrusted YAML
frontmatter. Validate `header.references[].url` schemes (e.g. allow only
`https:` and `http:`) before turning them into clickable links. External media
can reveal reader information. Withdrawal cannot revoke copies, screenshots,
caches, backups, or someone else's independently signed republication.

## Open Decisions

Finalize the exact inline citation syntax/fallback rules, math subset limits,
and stable publication link URI spelling. The relay prototype validates signed
metadata (including bounded `header.references`) and string/null bodies without
rendering articles. Moving authorship between different keys is not an implicit
operation in version 1.
