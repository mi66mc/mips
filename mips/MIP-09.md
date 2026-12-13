# MIP-09: Connectivity, Privacy, and Blocking Resistance

Status: `draft`

## Kind Allocation

This MIP allocates no event kind. Signed relay contacts belong to MIP-06.

## Abstract

Clients choose their own anonymity and anti-blocking posture across four
transport tiers—standard HTTPS/OHTTP, stealth bridges on disposable domains
forwarding to `.onion` relays, direct Tor `.onion`, and offline `.murm`
bundles—with explicit fail-closed privacy rules and clear separation of client,
protocol, and relay responsibilities.

## Motivation

Decentralized data is still inaccessible when a client depends on one blocked
address, one bootstrap service, or a malicious application. Network availability,
content replication, identity portability, and IP privacy are related but
different problems.

## Specification

### Responsibility split: client vs protocol vs relay

Network anonymization is primarily the **client's responsibility**, because
only the client knows the user's threat model and can enforce fail-closed
routing before packets leave the device. No relay can retroactively anonymize a
client that already connected directly from its real IP.

Resilience against state censorship requires all three layers to cooperate:

- **Protocol (`MIP-01`–`MIP-04`):** requires no login, session, or account
  metadata; keeps signed events self-verifiable and transport-independent; and
  allows third parties to submit signed events (`POST /events`).
- **Relays and bridges (`MIP-03`, `MIP-06`):** expose `.onion`, OHTTP, or
  stealth capability-path entry points; separate `.onion`-only core relays from
  disposable clearnet bridges; and support optional Proof-of-Work (`pow_required`)
  so anonymous users sharing exit IPs are not locked out by IP quotas.
- **Client (`MIP-09`):** selects the connection tier, enforces fail-closed
  proxy/Tor routing, prevents application-level leaks (DNS, external media,
  circuit correlation), and manages offline queues and `.murm` bundles.

### Client connection profiles

Clients SHOULD support composable connection tiers using proven transport
ecosystems rather than inventing custom cryptography or anonymous routing:

| Tier | Transport path | Protects against |
| --- | --- | --- |
| 1. Standard | Direct `https` or **OHTTP (RFC 9458)** via neutral gateway | Casual eavesdropping; OHTTP separates client IP (gateway) from event (relay). |
| 2. Anti-blocking | **Stealth bridge** (`stealth-https` on disposable domain/CDN) forwarding over Tor to `.onion` core relay, or Tor Pluggable Transports (**Snowflake**, **obfs4**) | DNS/IP blocking, relay-list enumeration, and active probing (`GET /info` fingerprinting). |
| 3. Strict anonymous | **Embedded Tor (`Arti`) or mandatory SOCKS5** directly to `.onion` relays (fail-closed) | Relay/host IP correlation, exit-node blocking, and DNS seizure (no public domain needed). |
| 4. Total blackout | **Offline / DTN** via `.murm` bundles (MIP-06) over Wi-Fi Direct, Bluetooth, USB, or animated QR | Complete national internet shutdowns; any carrier reaching a relay can submit the signed events. |

Clients connect outward to relays. They do not need to accept inbound
connections, expose an application port, host content for strangers, or be
online at the same time as the recipient. A relay is a service, whether hosted
on a server or a personal computer (a `.onion` relay works even behind NAT
without opening inbound router ports). Running a client does not automatically
make it a relay.

### Default failover behavior

Clients should implement this initial resilience behavior by default:

1. Cache verified relay contacts; do not require a single bootstrap server
   on every startup.
2. Try alternative announced addresses for a known relay within finite budgets.
3. Be able to use other configured relays when one is unavailable.
4. Retry publication using the same signed event, not a rewritten event.
5. Allow new contacts to be imported manually by link, file, or QR code.
6. When no path works, preserve local data and queued sends without reporting
   remote storage success.

A connection failure is not proof of censorship. Timeouts and retries must
be bounded and use backoff; failover must not create unlimited fan-out.

For reading, a reachable relay needs a copy or an explicitly requested and
supported lookup path. An alternative address is not a guarantee that content
exists there.

### Real diversity

Multiple domains on one blocked IP do not avoid that IP block. Many relay keys
can belong to one operator. Address, provider, jurisdiction, and contact-source
diversity must be evaluated rather than inferred from simple counts.

A user's inability to contact A does not imply B cannot contact A from a
different network. Propagation can exploit that difference when a path exists,
but cannot guarantee it.

### IP privacy, proxies, and client leak prevention

A directly contacted clearnet relay sees the connecting IP. Users who require
IP privacy select OHTTP, a VPN/proxy, or Strict Anonymous Tor mode; the core
protocol never forces direct connections.

When a client operates in a proxy or Strict Anonymous Tor mode, it MUST fail
closed for all relevant traffic: relay requests, contact discovery, alternate
addresses, any future push-transport connections, and associated network
lookups (including DNS). It MUST NOT silently fall back to a direct connection
when the proxy or Tor circuit fails.

In addition to network routing, privacy-hardened clients SHOULD enforce:

- **Circuit / stream isolation:** do not mix distinct signing identities on the
  same Tor circuit, and avoid combining identifying self-queries (e.g. querying
  one's own `signer`) and event publication on the same circuit.
- **No automatic external media fetches:** never auto-load remote images,
  fonts, or linked media referenced in MIP-04 articles without explicit user
  consent, as external hosts observe the reader's IP directly. Prefer future
  SHA-256 content-addressed media attachments (MIP-04, MIP-06) when available.
- **Bridge-secret hygiene:** never log, export in telemetry, or rebroadcast
  `stealth-https` capability paths or `private_bridge` credentials.
- **Optional timestamp coarsening and submission jitter:** high-risk clients
  MAY round `created_at` (for example, to 10-minute boundaries) and add bounded
  random delay jitter before submitting events so passive observers cannot
  easily correlate exact payload sizes and timestamps across network edges.

VPN, proxy, OHTTP, or Tor use changes trust and connectivity, not signed-event
validity. None guarantees absolute anonymity against every adversary.

### Relay and bridge operator hygiene (anti-seizure)

Even honest volunteer relays and bridges can have their servers seized or
subpoenaed. Operators running censorship-resilient infrastructure SHOULD
minimize forensically recoverable metadata:

- **No persistent IP or query logs:** do not write client source IPs, HTTP
  access logs, query filter payloads, or `stealth-https` capability secrets to
  disk.
- **In-memory abuse state:** keep IP rate-limit buckets, PoW challenge secrets,
  and propagation seen-ID caches strictly in RAM.
- **Stateless ephemeral bridges:** run disposable `stealth-https` entry bridges
  without persistent storage (RAM-only config/process) so seizing a bridge host
  yields no user IP history and no `.onion` core relay IP or location.
- **Strict outbound Tor routing for `.onion`-only cores:** route 100% of
  outbound propagation, peer sync, and lookup connections through Tor, never
  make direct clearnet TCP/DNS connections, never follow HTTP `3xx` redirects,
  and add bounded random propagation delay jitter when forwarding from `.onion`
  to clearnet peers to reduce payload-size timing correlation.
- **Tor rendezvous PoW:** enable Tor Onion Service PoW defenses (Tor Proposal
  327) on `.onion` relays rather than relying on `scope: "ip"` HTTP limits.

### Remaining threats and limits

The [RFC 9505 censorship survey](https://www.rfc-editor.org/rfc/rfc9505.html)
distinguishes blocking by names or destinations from traffic classification,
active probing, and network shutdowns. Composing `.onion` core relays,
disposable stealth bridges, Snowflake/obfs4 pluggable transports, OHTTP,
optional PoW, and offline `.murm` bundles addresses each of these layers—but
hard threats remain:

- **Global passive traffic analysis:** end-to-end timing correlation by an
  adversary observing both the user's network and the relay's network can still
  deanonymize low-latency traffic.
- **Endpoint compromise and device seizure:** network anonymity does not
  protect a compromised or confiscated device; see MIP-10 for offline master
  keys and revocable device-signing keys.
- **Out-of-band distribution:** obtaining client binaries and initial
  `private_bridge` contacts during severe censorship requires resilient
  human/out-of-band distribution (reproducible signed builds, mirrors, QR
  codes, encrypted messenger bots, or email autoresponders).

### Application and server censorship

A relay owner can refuse to serve content. Other retained reachable copies can
reduce that operator's control over availability. Another compatible app and
MIP-08 recovery can reduce dependence on an application owner.

Neither is automatic: users need usable contacts, data copies, and recovery
material. A hostile app can steal secrets or refuse export. Cryptographic
verification does not make every implementation trustworthy.

## Canonical Examples

### A is blocked, B is reachable

Bruno cannot contact A but can contact B. He submits the original signed article
to B. B may be able to propagate it to A through its own network.
Bruno's UI only confirms B's acknowledged local storage.

### No route exists (blackout fallback)

All configured bridges and Tor paths fail during an internet shutdown. The app
keeps the signed event queued locally, exports it in a `.murm` bundle (MIP-06),
and transfers it locally to another device. When that carrier later reaches a
working bridge or `.onion` relay, `POST /events` succeeds with the original
author's signature intact.

### Proxy or Tor failure (fail-closed)

The user selects Strict Anonymous Tor or a proxy, and that path becomes
unavailable. The client reports the connection problem or stays offline (with
`.murm` export still available). It MUST NOT quietly expose the user's direct
IP by retrying over clearnet HTTPS.

## Validation

Before claiming these client behaviors, test cached-contact startup, bounded
address and relay failover, identical-ID publication retries, `422 pow_required`
handling over shared anonymous exits, `.murm` offline export/import, and
offline queue state.

Check for proxy/Tor bypass in relay traffic, DNS resolution, imported contacts,
redirects, and external media, plus active-probe resistance on stealth bridges
(unprefixed `GET /info` must not fingerprint the bridge). Separate measured
failures from assumptions about censorship.

Stronger blocking-resistance claims need tests against a concrete adversary
model (DNS tampering, IP blocking, SNI/DPI filtering, and active probing); a
successful ordinary HTTPS connection is not such evidence.

## Relay Indexing

No event indexes are added. Local connectivity state is not signed event data.
Relay identities and addresses follow MIP-06.

## Compatibility

These behaviors do not alter event IDs, require client hosting, or impose an
external anonymity service. Future transports must preserve event verification
and specify their negotiation without silently downgrading privacy settings.

## Security Considerations

Transport encryption does not hide every network destination or public event
relationship. Failover can disclose requests to additional operators.
Cached contacts can become stale or malicious; verify their identity and
validity under the eventual MIP-06 profile.

When all paths are blocked or all copies are gone, the protocol cannot promise
remote access. “Censorship resistant” must be stated with these limitations,
not as “impossible to censor.”

## Open Decisions

Standardize interoperable contact/invite URI formats carrying multi-transport
entries (`onion`, `stealth-https`, `ohttp`, and Pluggable Transport bridges),
evaluate embedded Tor (`Arti`) and OHTTP client profiles under realistic DPI
and active-probing adversaries, and measure PoW latency vs spam resistance on
mobile devices.
