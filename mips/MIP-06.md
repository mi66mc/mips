# MIP-06: Relay Discovery and Event Exchange

Status: `draft`

## Kind Allocation

This MIP allocates two event kinds in [KIND-REGISTRY.md](KIND-REGISTRY.md):

- Kind `4`: `relay_announcement` (public signed multi-transport relay
  announcement served by `GET /relays`).
- Kind `5`: `relay_list` (signed user outbox/inbox relay hints).

## Abstract

Relays discover contacts, copy accepted events automatically, recover after
outages, and optionally assist exact-ID retrieval. All work is local-policy
controlled, bounded, and independently verified.

## Motivation

A stored event should not depend on one server indefinitely. At the same time,
ordinary queries must not trigger an uncontrolled network-wide search or require
the user to direct every replication attempt.

## Specification

### Relay identity, multi-transport endpoints, and announcements

A relay has a signing identity distinct from its network addresses. A public
announcement is an ordinary signed event describing its reachable addresses
and validity. One relay may announce multiple addresses under the same key.

Relay contacts support multiple transport types without changing MIP-01 events
or MIP-03 request semantics:

| Transport | Addressing model | Typical role |
| --- | --- | --- |
| `https` | Standard HTTPS origin (`https://host[:port][/prefix]`) | Public clearnet relay or gateway. |
| `onion` | Tor v3 56-character Ed25519 `.onion` address (`http://<id>.onion[:port][/prefix]`) | Anonymous core relay (hides host IP and needs no public DNS/TLS). |
| `stealth-https` | HTTPS origin with an operator-chosen secret capability path prefix (`/<bridge-secret>/...`) | Private anti-active-probing entry bridge. |
| `ohttp` | Gateway URL plus relay OHTTP key configuration (RFC 9458) | IP-separated HTTP access without full Tor latency. |

`GET /relays` returns `200 OK` (`Content-Type: application/json`,
`Cache-Control: no-store`) with the container:

```json
{
  "relays": [ /* signed kind: 4 relay_announcement events */ ]
}
```

Relays with `features.relay_announcements: true` MUST return only active
(`status: "published"`), non-expired (`expires_at > now`) winning `kind: 4`
events, and MUST NEVER include unsigned addresses or `private_bridge` secrets.

#### Kind `4`: Signed Relay Announcement (`relay_announcement`)

Logical identity: `(signer, 4, "")`, signed by the relay's ML-DSA-65 identity
key (with 64-hex fingerprint `relay_signer`). Revision preference, withdrawal,
and `view: current` follow MIP-04.

```ts
type RelayTransport = {
  type: "https" | "onion"
  url: string
}

type RelayAnnouncementHeader = {
  revision: number
  status: "published" | "withdrawn"
  expires_at: number
  transports?: RelayTransport[]
}

type RelayAnnouncementContent = {
  name?: string
  description?: string
  profiles?: string[]
  accepted_kinds?: number[]
} | null
```

Validation rules for `kind: 4`:

- `revision`: positive safe integer (`>= 1`).
- `status`: `"published"` or `"withdrawn"`.
- `expires_at`: non-negative safe integer Unix timestamp. When `status` is
  `"published"`, relays MUST NOT serve the announcement in `GET /relays` once
  `now >= expires_at`.
- `transports`: required array of 1–10 entries when `status` is `"published"`
  (optional/empty when `"withdrawn"`). Each entry has `type` (`"https"` or
  `"onion"`) and `url` (1–512 chars, no credentials/userinfo, no query or
  fragment, and MUST NOT target private RFC 1918, link-local, multicast, or
  unspecified IP literals):
  - `https`: `https://` origin (or loopback `http://127.0.0.1` only in local
    testing; public announcements MUST use `https://`).
  - `onion`: `http://<56-char-v3-onion>.onion[:port][/prefix]`.
  - `stealth-https` MUST NEVER appear in `kind: 4` public announcements.
- `kind: 4` announcements MUST be signed directly by the relay identity key and
  MUST NOT carry `header.delegation`.
- `content`: optional bounded JSON object when `"published"`, or `null` when
  `"withdrawn"`.

A signature authenticates the announcement's key, not the operator's honesty,
availability, ownership independence, or possession of particular content.
Relays exposing `GET /relays` SHOULD also expose `relay_signer` in `GET /info`
so clients can verify that a contacted endpoint declares the same ML-DSA-65
identity fingerprint. For `onion` endpoints, a Tor v3 `.onion` address is itself
an Ed25519 public key, enabling future cross-signing between the relay's
ML-DSA-65 identity and the Tor onion service key without relying on public
Certificate Authorities.

### Core relays vs private stealth bridges

Any public relay list (`GET /relays`) can be enumerated and blocked quickly by
a state censor. Deployments facing network censorship SHOULD separate **core
relays** from **private bridges**:

- **`.onion`-only core relays:** host storage and relay-to-relay sync
  exclusively behind a Tor v3 `.onion` service (no clearnet domain, no open
  inbound clearnet port, hidden operator IP/location).
- **Disposable private bridges (`private_bridge`):** run on separate external
  domains, CDNs, or volunteer hosts using `stealth-https` capability paths and
  forward requests over Tor to a `.onion` core relay—or run independent relays
  that synchronize with `.onion` peers via `POST /events/sync` over Tor.

If a censor blocks or seizes a bridge's domain or host, the `.onion` core relay
remains reachable and unlocated, and a new disposable domain can be pointed at
it in minutes.

**Operator-anonymity rule:** exposing a public clearnet domain and a `.onion`
service on the **same server** under the same publicly announced relay key
links the `.onion` address to the server's clearnet IP (and enables traffic
correlation). Operators requiring location anonymity MUST keep core relays
`.onion`-only and place clearnet bridges on separate hosts. Furthermore, a
**`.onion`-only core relay MUST route 100% of outbound peer traffic**
(propagation, peer sync, and lookup) through Tor and MUST NEVER initiate direct
clearnet TCP or DNS connections—otherwise any peer advertising a clearnet URL
immediately learns the core relay's real IP address.

Private contacts and `private_bridge` credentials imported manually (via QR
code, file, or direct invite) MUST NEVER be broadcast in `GET /relays` or
public announcements.

### Bootstrap and discovery

Clients and relays can start with saved contacts, replaceable default contacts,
or a contact imported from a link, file, or QR code. No central directory,
approval service, or distributed hash table is required.

A contact is a starting point for a connection, not a tunnel through a blocked
network. Multiple independent contact sources reduce dependence on one source;
many keys do not prove many independent operators.

Discovering a relay is not discovering an event. Announcements MUST NOT be
treated as proof of stored content.

### Author and inbox relay discovery

Blind peer-to-peer propagation alone does not guarantee that a reader's relay
will receive a given author's articles or a recipient's MIP-07 setup material.
Without knowing which relays a signer uses, clients face a discovery gap when
relays are partitioned or drop events under queue/storage pressure.

To bridge this without introducing a global DHT or central directory, this MIP
reserves architectural space for two complementary mechanisms:

1. **Signed user relay lists (`kind: 5`, `relay_list`):** a revisioned event
   with logical identity `(logical_author, 5, "")` (supporting MIP-04 `view:
   current` and MIP-10 delegation):
   - `header`: `revision` (positive safe integer `>= 1`), `status`
     (`"published"` | `"withdrawn"`).
   - `content`: `null` when `"withdrawn"`; when `"published"`, a JSON object
     `{"relays": [{"url": string, "transport": "https" | "onion", "role": "both" | "read" | "write"}]}`
     with 0–50 entries (no credential-bearing URLs). Clients MUST warn users
     never to put `stealth-https` secret bridge paths into public `kind: 5`
     lists.
2. **Relay hints in shared references:** contact links, publication links, and
   QR codes SHOULD carry optional untrusted relay URL hints alongside the
   64-hex `signer` fingerprint so a fresh client has an immediate starting
   point before verifying signed relay lists.

Relay lists and hints are advisory starting points, not availability proofs.
Clients still verify every fetched event independently against its `signer`.

### Default propagation

After a new event is accepted and stored, the relay confirms local storage
under MIP-03 and schedules bounded attempts to copy it to selected known peers.
No user forwarding flag, destination list, or delivery report is required.

The relay submits the original signed event using `POST /events`. It MUST NOT
change its ID, signer, timestamps, header, content, or signature. Serialization
may differ only as permitted by the canonical event model.

Each peer verifies the event and independently applies its own policy.
A relay chooses peers, fan-out, and budgets locally. Zero eligible peers or an
exhausted queue does not create a replica guarantee or undo acknowledged storage.
A relay that promises propagation should announce any policy restrictions.

Propagation is automatic best effort, not mandatory universal broadcast:
operators can limit kinds, destinations, capacity, or propagation availability.
This distinction must be visible in the final capability/policy announcement.

### Bounded retries and duplicate suppression

- An event already stored does not create another propagation round.
- Retry intervals increase and attempts eventually stop.
- Work is bounded **per event across all destinations**, including replacements
  for failed peers; a per-peer cap alone is not sufficient.
- Queues have finite size and lifetime. Failed work cannot accumulate forever.
- Exhausting attempts does not undo local storage.
- A relay may retain seen-ID memory after content eviction to suppress near-term
  recirculation. Seen-only state MUST NOT cause a false `already_stored` reply.
- Reaccepting an evicted event is a new local admission, but a still-active
  suppression record may prevent another outbound propagation wave.

The peer-selection algorithm, budgets, backoff values, and memory lifetime are
local policy. No particular count, such as three peers, is a protocol constant.
After all suppression memory disappears, old events may circulate again;
there is no eternal loop-elimination guarantee.

### Recovery using sync

A relay may automatically follow selected peers using MIP-03 sync. Keep a cursor
for each origin and filter set. Origin responses contain only local events and
do not trigger a lookup cascade.

After an outage:

1. Resume from the saved cursor and retrieve bounded batches.
2. Verify each event and apply local admission policy.
3. Persist accepted events and complete processing before advancing the cursor.
4. Replay an interrupted batch safely through ID deduplication.
5. On `cursor_expired`, rescan available retained history and deduplicate.

Freshly accepted imports enter normal bounded propagation. Duplicates do not
reopen propagation jobs. A receiver may decline data that the source accepts.

Peer choice, filter scope, polling frequency, concurrency, and traffic budgets
are local policy. This background activity is independent of user searches.

### Offline `.murm` bundles (delay-tolerant exchange)

Because MIP-01 events are self-contained and independently verifiable, events
MAY be exchanged completely offline (via Wi-Fi Direct, Bluetooth, USB drives,
animated QR codes, or files) using the **`.murm` bundle format**:

- File extension: `.murm`; media type: `application/x-murm-bundle+ndjson`.
- Encoding: UTF-8 (without BOM) newline-delimited JSON, with **one complete
  signed MIP-01 event JSON object per non-empty line** (no unescaped newlines
  inside an event line). Canonical writers emit LF (`\n`); importers SHOULD
  also accept CRLF (`\r\n`) from cross-platform file transfers.
- Importers MUST stream line-by-line with strict bounds on maximum line bytes
  (e.g. `event_bytes`), total bundle bytes, and line count so a malicious
  single-line multi-gigabyte file cannot exhaust memory.
- Receivers MUST strictly parse (MIP-01), verify the ID and signature (MIP-02),
  and deduplicate by verified `id` for every line independently. Invalid or
  corrupted lines MUST be rejected and reported without accepting them and
  without preventing valid independent events in the same bundle from being
  verified.
- Any carrier who later regains connectivity MAY submit verified events from a
  bundle to any relay via ordinary `POST /events` (which does not require the
  submitter to be the signer). Authors exporting bundles during blackouts
  SHOULD consider pre-mining modest `header.pow` (e.g. 12–16 bits) when CPU
  allows; for 0-bit events, carriers can still satisfy a relay's `422
  pow_required` via MIP-03's `Murm-Pow` submission challenge without needing
  the author's private key.

### Set reconciliation direction

Cursor-based `POST /events/sync` requires rescanning retained history when
cursors expire after long outages or censorship blackouts, and does not apply
to peer-to-peer offline exchanges. Future revisions of this MIP reserve space
for an optional **range-based set reconciliation** extension (such as
Negentropy-style hash fingerprints over `(created_at, id)` ranges) so two
relays or devices can identify missing event IDs in minimal bandwidth without
server-bound cursors.

### Explicit assisted lookup

`GET /events/{id}?lookup=true` is optional. It requires both an explicit caller
request and a relay policy that enables it. MIP-03 defines local exact retrieval
as the default.

An enabled relay checks locally, then asks a bounded set of known peers by exact
ID. Those requests MUST use local-only retrieval without `lookup=true`.
A contacted peer MUST NOT be instructed to continue the search recursively.

Lookup does not accept general search filters and is not part of query or sync.
A disabled lookup request fails explicitly instead of silently being ignored.

Limits cover total peers, concurrency, retries, bytes, and time. Verify the ID
and signature of a result before returning it. A returned copy is not itself
a promise that the assisting relay has retained it. If it chooses to store the
copy, local admission and propagation rules apply separately.

No result means only that no usable copy was obtained within the consulted
scope. The final HTTP format must distinguish incomplete attempts from a
completed bounded search without claiming global nonexistence.

## Canonical Examples

### Offline reading

Bruno posts an event to A. A stores it, acknowledges, and tries B and C.
B accepts; C refuses. Ana can later read from B and verify the original signer.
A never promised that C accepted or that Ana read it.

### Outage recovery

C has a cursor for B, goes offline, and returns. Sync includes an older event
that entered B during the outage because admission order, not author time,
controls the stream. A repeated batch creates no second event or new duplicate
propagation wave.

### One-hop lookup

Ana explicitly asks A for a missing ID with lookup enabled. A tries local-only
GETs at B and C. If B has a valid copy, A can return it. Neither B nor C asks D
as a consequence of this lookup. Ordinary history searches at A remain local.

### Manual contact

A friend shares a QR code with a relay contact. Importing it adds a candidate
connection. The app still verifies the signed announcement, its validity, and
the endpoint binding under the future announcement profile.

## Validation

Before acceptance, demonstrate:

- Announcement authenticity, expiration, address binding, and update ordering.
- Separation of public announcements from `private_bridge` and manually
  imported contacts (no leakage of bridge secrets into `GET /relays`).
- `.murm` NDJSON bundle import/export with per-line cryptographic verification
  and isolation of corrupted lines.
- Duplicate suppression including reformatting and post-eviction reacceptance.
- Finite work under total peer failure and changing destination lists.
- Recovery after restart, expired cursors, replay, and local policy rejection.
- Local-only peer requests in lookup and no search or sync cascades.
- No local-storage or delivery success fabricated from propagation outcomes.

## Relay Indexing

Event deduplication uses MIP-02 IDs. Admission cursors, peer queues, seen-ID
records, and local retention state are not part of signed events.

Eligible `header_filters` capabilities (paths relative to `header`):

| Kind | Path | Operators | Purpose |
| ---: | --- | --- | --- |
| `4` | `/revision` | `eq` | Specific announcement revision. |
| `4` | `/status` | `eq` | Published or withdrawn announcement. |
| `5` | `/revision` | `eq` | Specific user relay-list revision. |
| `5` | `/status` | `eq` | Published or withdrawn relay list. |

Endpoint discovery is not a required global content index.

## Compatibility

This adds network behavior around the common event and MIP-03 operations,
without a new event envelope, mandatory direct client-to-client connections, or
protocol login. Lookup remains optional; capabilities cannot be inferred from
a relay's mere presence in another relay's contact list.

## Security Considerations

Peers and imported addresses are untrusted. Automatic connections (propagation,
peer sync, and lookup) MUST NOT follow HTTP `3xx` redirects (preventing both
SSRF into private networks and `.onion`-to-clearnet deanonymization redirects),
and must defend against unsafe schemes, credential-bearing URLs, and DNS
rebinding into private address ranges. Exact permitted-address rules must be
fixed before accepting the announcement profile.

A contact source can supply many relays under one controller and isolate a
client's view. Key counts are not independence proofs. Discovery, propagation,
and lookup can disclose network relationships and requested event IDs.

Replication does not guarantee permanence. An operator can censor its own
storage and responses. Network diversity only helps when a reachable copy
actually exists.

Unfiltered flooding propagation amplifies spam across the network: one large
event accepted by a single relay can fan out to many peers and exhaust queues
or storage. Relays SHOULD combine per-peer outbound bandwidth/event budgets with
policy-filtered propagation (for example, restricting propagated kinds, sizes,
or peer sets) rather than blindly forwarding every accepted event everywhere.

## Open Decisions

Finalize cryptographic endpoint-to-key cross-signing (for `https` and `onion`
transports with distinct MIP-02 domain separation), `GET /relays` pagination
for very large directories, optional range-based set reconciliation for
post-blackout and offline sync, SHA-256 content-addressed binary/media blob
exchange, and lookup incomplete/not-found responses.
