# MIP-03: Relay HTTP Interface

Status: `draft`

## Kind Allocation

This MIP allocates no event kind.

## Abstract

The HTTP interface publishes, retrieves, queries, and synchronizes signed events
without protocol accounts. Local storage, replication, and assisted lookup are
different operations with different guarantees.

## Motivation

Clients should be portable between relays. A relay may restrict its resources
but must not silently change filters, invent delivery guarantees, or make local
absence look like proof of global absence.

## Specification

### Operations and representation

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/events` | Submit one complete signed event. |
| `GET` | `/events/{id}` | Fetch one locally available event. |
| `POST` | `/events/query` | Filter local events. |
| `POST` | `/events/sync` | Follow the relay's local admission stream. |
| `GET` | `/info` | Discover capabilities, limits, and policies. |
| `GET` | `/relays` | Obtain public signed relay announcements under MIP-06. |
| `GET` | `/events/{id}?lookup=true` | Explicit, optional, bounded assisted lookup. |

There is no login, registration, session, API token, `PUT` update, or `forward`
operation. The body of `POST /events` is the event itself, not a batch wrapper.

Request bodies and successful JSON responses use UTF-8 and
`Content-Type: application/json`. JSON input follows MIP-01. Implementations
MUST reject unsupported `Content-Encoding` values and enforce streaming
decompressed-byte limits (cutting off decompression at `request_bytes` rather
than buffering unbounded compressed input) alongside parse depth and response
size limits.

Query, synchronization, filter, and condition request objects are closed:
unknown members are rejected. Response metadata is extensible; clients may
ignore unknown response metadata, but MUST preserve and verify complete events.

Query and synchronization use `POST` with JSON bodies for universal
compatibility across browsers, reverse proxies, CDNs, and HTTP libraries.
Optional low-latency push transports (such as Server-Sent Events or WebSockets)
may be specified later as separate transport extensions without changing these
polling semantics.

### Transport binding, stealth paths, `.onion`, and OHTTP

The HTTP operations above are transport-agnostic:

- **HTTPS:** standard transport for public clearnet relays and bridges.
- **Tor v3 `.onion`:** plain HTTP inside a Tor v3 onion circuit is valid
  because Tor v3 natively provides end-to-end encryption and Ed25519 service
  authentication without public DNS or TLS certificates.
- **Stealth / bridge capability paths:** a relay or private bridge hardened
  against active probing (MIP-06, MIP-09) MAY mount all endpoints under a
  secret operator-chosen path prefix (for example `/<bridge-secret>/events` and
  `/<bridge-secret>/info`). `<bridge-secret>` MUST contain at least 128 bits
  of random entropy (e.g. 22+ URL-safe base64url or 32+ hex characters) and
  MUST be carried in the path prefix rather than query parameters. **Any**
  request missing the exact capability prefix (regardless of path or HTTP
  method, including `/`, `/info`, `/events`, `/events/query`, `/events/sync`,
  or `/relays`) MUST be handled exclusively by the decoy site or front proxy
  and MUST NEVER return `application/problem+json` or `urn:murm:problem:*`.
  On `201 Created`, clients resolve `Location` relative to their configured
  relay base URL (preserving any stealth prefix). A bridge secret hides the
  service from network probes; it is not a user account or identity token.
- **Oblivious HTTP (OHTTP, RFC 9458):** clients and relays MAY carry any MIP-03
  request and response inside OHTTP (`message/ohttp-req` / `message/ohttp-res`)
  through a neutral gateway so the gateway observes the client IP while the
  relay observes only the Murm request.

Browser-facing relays need appropriate CORS configuration for the methods and
headers they offer. Additional standard HTTP methods do not alter Murm semantics.

### Capabilities and policy

`GET /info` returns `200` with the following required fields. This is a complete
example for the `publications-test-v1` experimental profile from MIP-05.
The numbers are configurable relay policy, not universal protocol constants.

```json
{
  "protocol": "murm",
  "versions": [1],
  "profiles": ["publications-test-v1"],
  "accepted_kinds": [1],
  "validated_kinds": [1],
  "accept_unknown_kinds": false,
  "features": {
    "sync": true,
    "current_kinds": [1],
    "relay_announcements": false,
    "lookup": false
  },
  "limits": {
    "event_bytes": 1048576,
    "request_bytes": 1048576,
    "json_depth": 32,
    "query_bytes": 65536,
    "query_results": 100,
    "response_bytes": 4194304,
    "filters": 10,
    "header_conditions": 20,
    "filter_values": 100,
    "cursor_bytes": 4096,
    "query_cursor_seconds": 1800,
    "sync_cursor_seconds": 604800,
    "publication_states": 100000,
    "publication_tombstone_seconds": 2592000,
    "future_skew_seconds": 1800
  },
  "kind_policies": {
    "default": {
      "event_bytes": 1048576,
      "retention_seconds": 604800,
      "max_retention_seconds": 2592000
    },
    "overrides": [
      {
        "kind": 1,
        "event_bytes": 1048576,
        "retention_seconds": 2592000,
        "max_retention_seconds": 7776000
      }
    ]
  },
  "rate_limits": [
    {"operation": "publish", "scope": "ip", "requests": 60, "window_seconds": 60},
    {"operation": "query", "scope": "ip", "requests": 120, "window_seconds": 60},
    {"operation": "sync", "scope": "ip", "requests": 60, "window_seconds": 60},
    {"operation": "sync", "scope": "global", "requests": 600, "window_seconds": 60}
  ],
  "pow": {
    "default_min_bits": 0,
    "max_required_bits": 24
  },
  "policies": {
    "early_removal": ["policy", "legal"],
    "description": "Public articles; local storage and bounded peer propagation."
  },
  "propagation": {
    "enabled": true,
    "max_peers": 2,
    "max_attempts": 6,
    "max_age_seconds": 3600,
    "queue_events": 1000,
    "seen_seconds": 86400
  },
  "header_filters": [
    {"kind": 1, "path": "/publication", "ops": ["eq"]},
    {"kind": 1, "path": "/revision", "ops": ["eq"]},
    {"kind": 1, "path": "/status", "ops": ["eq"]},
    {"kind": 1, "path": "/topics", "ops": ["contains"]},
    {"kind": 1, "path": "/language", "ops": ["eq"]}
  ]
}
```

`protocol` is `murm`; `versions` lists supported envelope versions.
`profiles` lists implemented experimental or accepted profiles, not a security
certification. Arrays of kinds contain unique non-negative safe integers.
`accepted_kinds` lists kinds allowed by admission policy. `validated_kinds`
is its subset for which full public kind validation is implemented.
An accepted kind outside that subset is opaque. `accept_unknown_kinds` controls
admission of kinds absent from `accepted_kinds`; it does not assign semantics.

`sync` advertises support for `POST /events/sync`. `current_kinds` is the
subset of `validated_kinds` that supports current-view selection and
pagination. `relay_announcements` controls `GET /relays` under MIP-06.
`delegation` (optional boolean, default `false`) advertises MIP-10 delegated
authorship and revocation-safe `view: current` resolution. `relay_signer`
(optional 64-char lowercase hex string at top level of `GET /info`) exposes the
relay's ML-DSA-65 `signer` fingerprint for matching signed `kind: 4` announcements.
`lookup` controls explicit exact-ID assisted lookup; its additional budgets and
incomplete-search responses are outside the initial test profile.

All limits above are positive safe integers, except `future_skew_seconds` and
`publication_tombstone_seconds` which may be zero. `json_depth` counts the
outermost JSON object/array as depth 1; scalars add no container level.
`event_bytes` bounds the decoded UTF-8 event as received. `request_bytes`
bounds decoded bodies; query and sync requests also obey `query_bytes`.
`response_bytes` bounds successful JSON bodies after serialization.
A relay's configuration MUST ensure `response_bytes` strictly exceeds the
maximum accepted `event_bytes` plus response envelope and cursor overhead
(`cursor_bytes` and JSON wrapper) so that every accepted event fits in at least
a one-event query or sync response.

`filters` bounds filter objects; `header_conditions` bounds conditions in
each filter; `filter_values` bounds each kinds/signers array.
`query_results` bounds `limit` for both query and sync.
`cursor_bytes` bounds cursor UTF-8 length. `query_cursor_seconds` and
`sync_cursor_seconds` bound validity from issuance, not from `created_at`.
`publication_states` bounds durable MIP-04 publication high-water records.
`publication_tombstone_seconds` is the minimum duration after the last locally
servable revision of a publication expires during which its orphan high-water
record (with no revisions of that publication remaining servable locally) is
retained before garbage collection.
Under `publication_states` budget pressure, a relay SHOULD reclaim orphan
tombstone records (oldest first) before rejecting new publications; only when
all slots hold active publications (whose winning revision is still servable)
or protected tombstones (where at least one lower revision remains locally
servable) must it reject a new publication with `limit_exceeded`.
`future_skew_seconds` is the maximum accepted future timestamp offset against
the relay's clock; a refusal is policy, not a signature failure.

`kind_policies.default` applies to all admitted kinds. Each unique override
has a required `kind` and replaces only its supplied policy fields. The effective
event size is the smaller of global `limits.event_bytes` and the kind limit.
The retention fields are non-negative safe integers or `null` and have the
meaning below. A finite maximum cannot be smaller than a finite default.
These values apply equally to raw and current views and to all ingress paths.

`policies.early_removal` contains unique values from `policy` and `legal`.
It declares exceptions to minimum retention, captured at admission.
Storage pressure is not an early-removal exception: refuse new storage instead.
`description` is human-readable text, not a substitute for structured policy.
Changing policy must not silently shorten existing commitments; a listed
exception can remove or stop serving an event early. Report `policy_rejected`
when refusing service for policy; do not claim the signature is invalid.

### Rate limits and propagation policy

Each rate rule has `operation` (`publish`, `fetch`, `query`, `sync`, `info`,
or `relays`), `scope` (`ip` or `global`), and positive safe integers `requests`
and `window_seconds`. Rules use fixed UTC-aligned windows:
`floor(unix_seconds / window_seconds)`. All matching rules apply.
Failed attempts count as requests too. `fetch` includes lookup calls.
Operators SHOULD pair any `global` quota with a stricter per-`ip` quota so a
single caller cannot starve all other clients and peer relays.

An omitted operation has no fixed advertised request quota; aggregate overload
controls still apply. `ip` means the connection's source IP, not an arbitrary
caller-supplied forwarding header. A deployment may use a trusted reverse
proxy to establish that IP. IP limits do not identify people or introduce login.
Because clients using Tor, VPNs, OHTTP gateways, or shared bridges share
source IPs—and on a Tor `.onion` listener **100% of connections arrive from
`127.0.0.1`**, while behind an OHTTP gateway **100% arrive from the gateway's
IP**—low `scope: "ip"` buckets collapse into a single global kill-switch that
one attacker can exhaust for every user. Listeners serving `.onion` or OHTTP
traffic MUST NOT treat `127.0.0.1` or the gateway IP as a per-user bucket;
instead, combine **Tor Onion Service PoW (Tor Proposal 327)** at the rendezvous
layer (protecting `query`, `sync`, and connection floods before HTTP), strict
per-request query complexity limits, and optional PoW on `POST /events`.

`pow` advertises optional Proof-of-Work policy under MIP-02: `default_min_bits`
is an integer in `0..64` (`0` means no PoW required under normal load), and
`max_required_bits` (`>= default_min_bits`, `0..64`) bounds the difficulty the
relay may dynamically request under spam load or on shared anonymous exits.
When an incoming `POST /events` event does not meet the current difficulty,
return `422 pow_required` with `"required_bits"`, and optionally a short-lived
relay-bound `"challenge"` (16–128 ASCII chars `[A-Za-z0-9._~-]+`) and
`"challenge_expires_at"` (Unix seconds). Relays SHOULD construct `challenge` as
a **stateless HMAC-authenticated token** (binding `expires_at`, `required_bits`,
and a random salt under an in-memory rotating secret) so issuing `422
pow_required` allocates zero per-challenge server state and cannot be abused
for RAM exhaustion.

The submitter can satisfy PoW either by mining a newly signed event with
`header.pow` (portable across relays) **or** by retrying the exact same signed
event with the HTTP header `Murm-Pow: <challenge>:<nonce>` verified under
MIP-02's `murm-pow-v1` submission hash (enabling third-party `.murm` carriers
and propagating peer relays to pay PoW without the signer's private key).
Submission PoW MUST satisfy at least the higher of the challenge's bound
difficulty and the relay's current requirement. A syntactically malformed
`Murm-Pow` header returns `400 invalid_request`; an expired, forged, or
insufficient-difficulty `Murm-Pow` returns `422 pow_required` with a fresh
`challenge`.

Return `429 rate_limited` with `Retry-After` in seconds until the blocking
window resets. If multiple rules block, use the longest applicable delay.
Temporary resource overload outside these quotas uses `503`.
Clients wait before retrying.

`propagation` fields above are required when it is enabled.
They bound peers, total send attempts across peers, job lifetime, queued jobs,
and seen-ID memory. Values are non-negative safe integers; zero can disable
outbound work while retaining the declared feature. A full queue means no new
job is scheduled; it does not undo local storage. Retryable peer failures are
connection errors, `408`, `429`, and `5xx` responses, within the same finite
budget. Honor `Retry-After` and use increasing delays. A successful `201` or `200 already_stored` completes that destination. On
`422 pow_required` with a `challenge`, a peer relay MAY solve submission PoW
(`Murm-Pow`) within its local CPU budget and retry once, or skip that peer if
the required difficulty exceeds local budget. Other `4xx` refusals are not
retried unchanged. Different peers' clocks and policies need not agree.

Announced policies are declarations, not proofs of honesty or unconditional
acceptance. Unknown response metadata remains extensible. Unknown request
members and unsupported filters still fail explicitly.

### Publication and retention

`POST /events` accepts one full event, verifies it, and applies local policy.
It does not require the connection's caller to be the signer.

For a new event accepted and stored:

```http
HTTP/1.1 201 Created
Location: /events/347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed23
Content-Type: application/json
```

```json
{
  "id": "347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed23",
  "status": "stored",
  "retain_until": 1800000000
}
```

For a valid duplicate still stored, return `200`:

```json
{
  "id": "347b26530c6c4e776f0f33c9dee99f9e06690125dd6fb829964c5304cb94ed23",
  "status": "already_stored",
  "retain_until": 1800000000
}
```

`retain_until` is the relay's declared retention deadline in Unix seconds.
`null` means no minimum retention promise, not forever. A dishonest or failed
relay can violate its promise; an acknowledgement is not a cryptographic proof
of future storage.

Duplicate submission does not automatically renew retention, add another
admission, or restart propagation. Reformatting equivalent JSON is not a new
event. Even a duplicate submission must pass envelope, ID, and signature
validation (MIP-01 and MIP-02). Once verified, if the event ID is already
stored and locally servable (not past `max_retention_seconds`), return
`200 already_stored` with its existing `retain_until` without re-evaluating
mutable admission policies (such as `future_skew_seconds` or subsequent policy
tightenings). An event that has passed `max_retention_seconds` is no longer
servable and MUST NOT return `200 already_stored`, even if background disk
cleanup has not yet removed its bytes.

A seen-ID record without the content is not `already_stored`. If the relay
accepts and stores a previously evicted event again, it is a new local admission.

The acknowledgement confirms local storage only. It does not confirm replicas,
recipient delivery, or reading. Insufficient storage must cause refusal before
acknowledgement. Propagation exhaustion does not reverse a local storage success.
Automatic propagation and duplicate suppression follow MIP-06.


#### Retention lifecycle

Record the local admission time `a` durably when a new event is committed.
Effective `retention_seconds` gives the minimum promised duration. Return
`retain_until = a + retention_seconds`; `null` means no minimum promise.
Zero permits immediate expiration. Negative durations and timestamp overflow
are invalid configuration, not values to publish in `/info`.

`max_retention_seconds` is the upper bound for serving this admission locally;
`null` means no fixed upper bound, not an infinite minimum promise.
After the minimum deadline the relay may delete the content, or keep serving
it until the finite maximum. At that maximum it stops serving the content.
This does not promise deletion from third-party copies, user backups, or
anti-rollback metadata. Querying a retained edition remains possible even
after its publication has been withdrawn.

Both limits are fixed for that admission. There is no retention-request header,
signed TTL field, or renewal endpoint in this profile. A duplicate returns
the existing deadline without extending it. A new edition has its own admission
and deadline. After eviction, reaccepting an event starts a new admission;
the maximum is not a global lifetime for the signed event.

Persist content, admission sequence, and applicable publication preference
state atomically before `201`. Ordinary process restart must preserve acknowledged
events and commitments; host or disk loss cannot be prevented by this protocol.
The declared `early_removal` exceptions can override serving obligations.
Exhaustion of replication attempts cannot override them.

### Exact retrieval and assisted lookup

`GET /events/{id}` returns the full signed event with `200` when locally
available. Malformed IDs fail explicitly; a valid ID unavailable here returns
`404`. The client MUST independently verify the event.

The default request performs no network search. `lookup=true` explicitly asks
for MIP-06 bounded lookup if enabled. Disabled lookup returns an explicit error,
not a silent local-only answer. Queries and sync never acquire lookup behavior.

Exact copies may be cached and verified locally. Because an event addressed by
`GET /events/{id}` is immutable, relays MAY emit `ETag: "<id>"` and
`Cache-Control` (up to `immutable` bounded by `retain_until`) on `200`
responses to reduce load on `.onion` origins behind bridges or caches.
Dynamic responses (`GET /info`, `POST /events/query`, `POST /events/sync`) and
stealth-bridge responses SHOULD emit `Cache-Control: no-store`. Neither an old
cached copy nor a successful fetch proves present relay retention or the
current state of a publication.

### Query shape

```ts
type HeaderCondition = {
  path: string
  op: "eq" | "contains"
  value: JsonValue
}

type Filter = {
  kinds?: number[]
  signers?: string[]
  since?: number
  until?: number
  header?: HeaderCondition[]
}

type EventQuery = {
  filters: Filter[]
  limit: number
  cursor?: string | null
  view?: "current"
}
```

Concrete query defaults in this rewrite:

- `filters` is a non-empty array; `[{}]` explicitly requests all locally
  queryable events, subject to policy. An empty `filters` array is invalid.
- If present, `kinds` and `signers` are non-empty arrays of valid values.
- `since` and `until` are non-negative safe-integer timestamps; when both are
  present, `since` must be less than `until`.
- `header`, if present, is a non-empty array of conditions.
- `limit` is a required positive safe integer within the advertised result limit.
- `cursor` is omitted or `null` for the first page.
- `view` is omitted for raw events; the only defined explicit value is `current`.

All conditions inside one filter are ANDed. Filter objects are ORed.
Values within `kinds` or `signers` are alternatives. Matching several filters
does not duplicate an event in the result.

`since` is inclusive and `until` is exclusive, using the author's declared
`created_at`. They are not admission-time filters.

### Header filtering

`path` uses [RFC 6901 JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901.html),
relative to `header`. `/topics` addresses `header.topics`, not a top-level field
and not `header.header.topics`.

- `eq` is exact typed JSON equality without string/number coercion.
- Structured equality compares JCS representations.
- `contains` is exact membership of an array, not substring or full-text search.
- Missing fields do not match, including `eq` with `null`.
- A present `null` can equal `null`.
- An incompatible field type does not match; an unsupported requested
  path/operator combination rejects the whole request.

A filter using header conditions must explicitly restrict `kinds` to kinds
for which every requested path/operator is advertised. This avoids ambiguous
cross-kind interpretation. Unsupported conditions MUST NOT be ignored, dropped
from an OR branch, or replaced by an unbounded scan.

The core interface does not search `content`, including encrypted plaintext.
It defines no arbitrary sorting or additional legacy operators.

### Ordering and raw pagination

This rewritten draft chooses `created_at` descending, then hexadecimal ID
descending, for raw and current query results. This resolves the previously
open generic-query tie direction; it is not proof of chronological creation.

A successful query returns:

```ts
type QueryResponse = {
  events: Event[]
  next_cursor: string | null
}
```

`next_cursor: null` means the traversal has ended. A non-null cursor is opaque,
bound to that relay and the canonical request with `cursor` and `limit` omitted
(that is, `filters` and `view`). Changing `limit` between pages is permitted;
reuse with different filters or a different `view` is invalid.

Raw queries use live keyset continuation: return matching events strictly after
the previous sort boundary. New arrivals before that boundary are missed by
this traversal; later ones can appear. Removed events disappear. Results do
not form a fixed snapshot, and IDs already passed do not repeat.

Query cursors expire at issuance plus the advertised query TTL, which is not
extended by reusing that cursor. Each next cursor has its own issuance time.
Persist cursor verification state across ordinary restart. A changed filter or
view, forged token, or marker from a different relay returns `invalid_cursor`.
Pagination does not replace the admission-based synchronization operation.

### Current view

`view: current` is optional per kind and must be advertised. Every filter must
explicitly list supported kinds in this mode. A requested unsupported kind
rejects the query rather than falling back to raw results.

For each supported logical publication, first choose the preferred valid
revision using its MIP, then apply the result filters. No filter, including
status, topic, revision, or date, may eliminate a newer revision before this
selection and thereby resurrect an older matching one.

A withdrawn preferred revision is returned unless the filters exclude it.
A published-only filter excludes that publication; it does not return an older
published revision. Raw queries and exact retrieval remain available.

Current-view pagination uses the same live keyset continuation over the relay's
materialized current-revisions view, ordered by `created_at` descending and
hexadecimal `id` descending. No server-side ID snapshot is allocated per
request, so broad queries with a small `limit` scale regardless of total
publication count. New revisions arriving before the previous boundary belong
to a new traversal (use `POST /events/sync` for continuous following). If a
preferred event is superseded or no longer servable, omit it and never
substitute a lower revision. Cursors MUST advance cleanly and never repeat
already-returned event IDs; because `created_at` is author-declared and need
not increase with `revision`, a concurrent newer revision with a backdated
`created_at` may appear on a later page under its newer event ID, and clients
may deduplicate by logical publication using MIP-04 preference rules.

MIP-04's retention/anti-rollback requirement also applies before selection.
A relay MUST NOT forget a known higher revision while any lower revision of
that publication remains stored locally, and must never promote a lower
retained revision to current.

This is a local projection, not a claim to know the global newest revision.

### Synchronization

`POST /events/sync` accepts:

```ts
type SyncRequest = {
  filters: Filter[]
  cursor: string | null
  limit: number
}

type SyncResponse = {
  events: Event[]
  cursor: string
  has_more: boolean
}
```

Filters have the same meaning and validation as ordinary query filters.
`view` is not a sync option. `cursor: null` starts from the matching retained
history available in the relay's local admission stream.

The stream is ordered by local admission, not `created_at`. It therefore includes
old events that arrive late. The order and cursor are local metadata outside
the event signature.

- `has_more: true` means continue immediately from the returned cursor.
- `has_more: false` means caught up at that instant; keep the returned cursor
  for later polling.
- A repeated submission while stored is not a new admission.
- An evicted event accepted again is a new admission; consumers deduplicate IDs.
- A marker is scoped to the relay and filters. A batch limit may change between
  sync requests without changing the subscription.
- An expired or invalidated history marker returns `cursor_expired`. Restart
  from retained history and deduplicate; do not jump silently to the present.
- The marker can advance over non-matching or no-longer-retained records.
  Empty batches may therefore still advance it.

Clients validate and process the batch, persist accepted events, and only then
save the returned marker. After interruption they may safely replay a batch.

Persist admission ordering and sync cursor verification state across ordinary
restarts. A reset or history truncation that makes a marker unusable returns
`cursor_expired`. Expiration is issuance plus the advertised sync TTL.
A malformed, forged, or different-filter/relay token returns `invalid_cursor`,
not a marker for another subscription.

If any received event fails envelope, ID, or signature validation, reject that
response as an untrusted batch and do not save its cursor. After bounded
retries the receiver can stop that source and use another; it must not silently
skip cryptographically invalid input and claim a complete sync.
For cryptographically valid events refused by local policy or unsupported kind,
the receiver may record the decision and advance after processing the batch.
Apply implemented kind validation before storing a valid event or updating
publication preference state. A correctly signed event that fails known-kind
validation must never update that state. If the source advertises that kind as
validated, treat the response as an untrusted batch and do not save its cursor.
If the source only stores the kind opaquely, the receiver may record its local
semantic rejection and advance after processing the batch.
Temporary persistence failures must not advance the cursor; replay the batch.
The sender returns either a complete response within its limits or an HTTP
error, not a partial response with an ambiguous completion marker.

Response byte limits may produce fewer events than `limit`. Because
`response_bytes` strictly exceeds the maximum servable `event_bytes` plus
response overhead, every servable event fits in at least a one-event batch.
Do not skip an otherwise servable matching event merely because the current
page is full; continue from before that event on the next page. Query and sync
continuation must advance even across expired records and must never loop on an
empty page. If an operator lowers `response_bytes` below an already-stored
servable event, the relay MUST either reject the configuration at startup or
return `503 temporarily_unavailable` when that event is encountered—never loop
indefinitely or silently drop it.

To follow publications, subscribe using stable identity/type information, not
only a mutable topic or published-only status. Otherwise withdrawals and edits
that stop matching can be missed. MIP-06 uses the same sync for relay recovery.

### Failure classes and abuse controls

Distinguish invalid data, unsupported capability, local policy refusal, and
temporary overload. A valid event refused by one relay may be accepted elsewhere.

Use `429` for excessive requests, with `Retry-After` when an estimate exists,
as in [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html#section-4).
Errors use [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)
Problem Details, `Content-Type: application/problem+json`, and these required
members: `type`, `title`, `status`, and `code`. `detail` is optional human text;
`pointer` is an optional JSON Pointer into the request. Clients branch on
`code`, never on translated prose. HTTP status and body `status` must agree.
The problem type is `urn:murm:problem:<code>`.

| Code | HTTP status | Meaning |
| --- | ---: | --- |
| `invalid_json` | 400 | Invalid JSON, duplicate members, or invalid Unicode. |
| `invalid_request` | 400 | Missing/unknown member, wrong request shape or value. |
| `invalid_event` | 422 | Envelope or implemented kind constraints fail. |
| `invalid_id` | 422 | An event's declared hash does not match its signed data. |
| `invalid_signature` | 422 | Signature verification fails. |
| `unsupported_version` | 422 | Envelope version not implemented. |
| `unsupported_kind` | 422 | Kind not accepted, including opaque-kind policy. |
| `unsupported_filter` | 422 | Header path or operator not advertised. |
| `unsupported_feature` | 422 | Explicit current view, lookup, or discovery not supported. |
| `invalid_cursor` | 400 | Malformed, forged, wrong relay, or wrong filter/view. |
| `cursor_expired` | 410 | Expired marker or lost required admission history. |
| `limit_exceeded` | 422 | Query count/depth/limit or active publication-state budget exceeded. |
| `content_too_large` | 413 | Body or event exceeds advertised decoded byte limit. |
| `unsupported_media_type` | 415 | Request body media type is absent or unsupported. |
| `not_found` | 404 | Valid exact ID is unavailable locally. |
| `pow_required` | 422 | Event does not meet the relay's current PoW `required_bits`. |
| `policy_rejected` | 403 | Local policy refuses otherwise valid data or access. |
| `rate_limited` | 429 | Advertised request window exhausted. |
| `temporarily_unavailable` | 503 | Storage, capacity, or other transient failure. |

Malformed path IDs use `invalid_request`. Hash and signature failures are
distinct; calculate the hash before verifying the signature. Byte/overload
controls may reject before parsing. Otherwise validate media type, JSON,
request shape/version, envelope, ID, and signature; for `POST /events`, if the
verified ID is already stored and locally servable (not past
`max_retention_seconds`) return `200 already_stored`, otherwise validate
implemented kind and then local policy (including any active PoW threshold).
A `422 pow_required` Problem Details body MUST include an integer
`required_bits` member (`1..64`) stating the difficulty required, and SHOULD
include `challenge` and `challenge_expires_at` so third-party submitters can
satisfy PoW via the `Murm-Pow` HTTP header without re-signing the event. For
multiple request defects use the first encountered in that order. Unknown
routes and unsupported HTTP methods use normal HTTP semantics.

```json
{
  "type": "urn:murm:problem:unsupported_filter",
  "title": "Unsupported filter",
  "status": 422,
  "code": "unsupported_filter",
  "detail": "The requested header path is not indexed.",
  "pointer": "/filters/0/header/0/path"
}
```

For `429` use the reset delay above. `503` SHOULD include `Retry-After` when
the relay can estimate recovery. No error proves global event absence.
If the HTTP stack rejects a request before Murm handles it, clients may receive
a generic HTTP error and must not assume a Problem Details body exists.

Do not impose mandatory login, CAPTCHA, or payment in this core. Optional
Proof-of-Work (`pow_required`) MAY be used as a permissionless, IP-independent
anti-spam control under load or on anonymous exits. Combine per-origin controls
with aggregate storage, CPU, request, bandwidth, queue, and query-complexity
budgets. Keys are cheap to create; IPs can represent many people. Neither is a
reliable one-person quota.

## Canonical Examples

### Articles by one signer, topic, and language

The kind is the current draft publication reservation. The header fields require
support advertised by the relay.

```json
{
  "filters": [{
    "kinds": [1],
    "signers": ["f0c4a8bd7a2ce8bd826bc0a0e511ef7f1587728a5309ca38b9c902a87ed89709"],
    "since": 1710000000,
    "until": 1720000000,
    "header": [
      {"path": "/topics", "op": "contains", "value": "tecnologia"},
      {"path": "/language", "op": "eq", "value": "pt-BR"}
    ]
  }],
  "limit": 20
}
```

### Raw revision history

```json
{
  "filters": [{
    "kinds": [1],
    "signers": ["f0c4a8bd7a2ce8bd826bc0a0e511ef7f1587728a5309ca38b9c902a87ed89709"],
    "header": [{"path": "/publication", "op": "eq", "value": "artigo-123"}]
  }],
  "limit": 20
}
```

Adding `view: current` requests the preferred revision only. Adding a `/revision`
equality condition without a view searches that historical revision number;
concurrent events may share that number. An exact ID identifies one edition.

### Empty query result

```json
{"events": [], "next_cursor": null}
```

### Start a sync that includes withdrawals

```json
{
  "filters": [{
    "kinds": [1],
    "signers": ["f0c4a8bd7a2ce8bd826bc0a0e511ef7f1587728a5309ca38b9c902a87ed89709"]
  }],
  "cursor": null,
  "limit": 100
}
```

Illustrative caught-up response; the cursor string is a placeholder:

```json
{"events": [], "cursor": "<relay-and-filter-bound-marker>", "has_more": false}
```

## Validation

Before accepting this MIP, implementations must demonstrate:

- New storage versus valid duplicate, including equivalent JSON formatting.
- Refusal before acknowledging unavailable storage.
- AND/OR, typed equality, missing versus null, and inclusive/exclusive time bounds.
- Explicit rejection of unsupported filters, kinds in current view, and lookup.
- Local-only reads without explicit lookup.
- Current selection before filtering, conflicts, withdrawal, retention loss,
  and orphan tombstone reclamation without resurrecting retained older editions.
- Cursor binding (with `limit` free to vary), expiry, empty batches, and
  concurrent arrivals.
- Late old events visible to sync despite being missed by raw pagination.
- `response_bytes` overhead invariant with no infinite-loop poison pills.
- Malformed `header.pow` rejection (`422 invalid_event`), `422 pow_required`
  with stateless `Murm-Pow` challenge verification, and malformed `Murm-Pow`
  rejection (`400 invalid_request`).
- Stealth-bridge active-probe isolation (no `urn:murm:problem:*` leakage on
  any unprefixed path or method).

## Relay Indexing

Indexing strategy is local. Externally visible semantics must match these
filters, the kind MIP, and advertised capabilities. No database collation may
introduce implicit case folding or other equality changes.

## Compatibility

This replaces the previous `where/all/sort` query language, batch publication,
and `page.next` responses. Supporting that earlier draft requires an explicit
separate compatibility interface, not silently accepting ambiguous objects.

The optional current view and lookup are independently advertised. No accepted
minimum profile exists until the open decisions in MIP-05 are resolved.

## Security Considerations

Returned events and announcements are untrusted until verified. Cursors must
not expose SQL, internal topology, or secrets. Error messages must not expose
private policy records, stack traces, or key material.

Searches reveal interests to the contacted relay; lookup reveals a requested ID
to additional peers. Signed events provide no completeness proof. Resource
limits mitigate work amplification but cannot guarantee survival of a network
link saturated by an attacker.

## Open Decisions

The initial publication-test contract above is concrete. Complete the optional
lookup budget/result format and signed relay-discovery schema with MIP-06.
Validate these experimental choices against restart, eviction, overload, and
concurrent updates before accepting a general-purpose compatibility profile.
