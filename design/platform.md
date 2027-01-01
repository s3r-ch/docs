# s3r.ch platform design

Status: draft (first platform document).

Related code and specs: [s3r-ch/s3r.ch](https://github.com/s3r-ch/s3r.ch), [s3r-ch/SociACL](https://github.com/s3r-ch/SociACL), [hyperme-sh/spanopticon](https://github.com/hyperme-sh/spanopticon), [network genesis and peering](https://github.com/hyperme-sh/docs/blob/main/design/network-genesis-and-peering.md) (HM-044).

## Purpose

s3r.ch is a social and sharing surface where most people make and play games and AR/VR experiences, and where the same stack can grow into a development platform and a store for software, mods, data, and hosted play—without bolting on a separate commerce or federation stack for each feature. **Spanopticon** remains the primary, full-featured network (Postgres, HTTPS origins, Plane control APIs, Hypermesh leases). s3r.ch must also admit **Bluesky** (ATProto), **Nostr**, **gittr**, **ActivityPub**, and other social graphs, and help peer projects reach the same capabilities by sharing connections rather than re‑inventing identity, ACL, listings, and peering.

Everything below is built from **four primitives**. Games, tips, software sales, cross-network posts, and compute hosting are uses of those primitives, not separate product silos.

## Four primitives

### 1. Identity

One **persistent subject** anchors a person or org across devices and linked credentials—the same idea as today: a Keycloak issuer/tenant/subject (when Spanopticon or another OIDC door is used) plus a **SEA principal** (stable account identity with a rotatable signing key; see [s3r.ch identity](https://github.com/s3r-ch/s3r.ch/blob/master/docs/identity.md) and SociACL account keys in [encrypted discovery](https://github.com/s3r-ch/SociACL/blob/master/docs/encrypted-discovery.md)).

Additional identifiers **link** to that subject; they do not replace it:

| Linked kind | Role |
| --- | --- |
| Ethereum (SIWE, ERC-1271 smart wallets) | Wallet login and on-chain settlement identity |
| Solana, Cosmos | Additional wallet rails |
| Nostr keys | Event signing and bridge identity |
| Bluesky DIDs | ATProto handle resolution |
| Git signing keys | Commits and gittr identity |

A new federated network adds a new **linked-key kind** and verification rules; the subject id stays stable when links are added or removed. Wallet and OIDC paths already bind SEA through signed-link exchange; extensions follow the same pattern.

### 2. Content object

A **content object** is a signed, content-addressed item with an **owner** (the subject) and an **ACL** enforced by SociACL **`CHECK(action, object, accessor)`** (and related grants such as delegate read/write/execute). Types are labels on the same shape: social post, game build, mod, 3D model, dataset, snapshot of a running world, chat thread, room, etc.

- **Identifier:** content hash (and optional human labels); revisions are explicit (see encrypted item paths in [s3r.ch encrypted discovery](https://github.com/s3r-ch/s3r.ch/blob/master/docs/encrypted-discovery.md)).
- **Authorization:** grants and predicates on the SociACL graph; a wrapped encryption key or inbox entry is **not** a grant—CHECK remains the gate for anything with effects.
- **Storage:** where bytes live is chosen by a **storage adapter** (Spanopticon object storage, GunDB meshes, IPFS, Arweave, local IndexedDB). The object record names the adapter and locator; it does not embed vendor-specific semantics.

Public plaintext items remain supported; private items use the encrypted discovery model (blinded grants, inbox lanes, epoch rotation) aligned with SociACL `sociacl-encdisc`.

### 3. Offer

One **listing model** covers sales, free distribution, tips, donations, subscriptions, paid upgrades, dataset access, and **compute marketplace** time (hosting a game server, AI codegen worker, media generation, test/dev sandboxes).

Each **offer** references exactly one **content object**. A multi-item sale uses one object whose body lists other object ids (a bundle is an object, not a second offer shape). The offer specifies:

- **Price:** `0` = free; open-ended amount = tip or donation; recurring terms = subscription.
- **License terms:** reference to a license object or embedded terms hash.
- **Payment rail and ledger of record:** exactly **one** rail and **one** ledger per listing (e.g. Ethereum L2 USDC via a named processor contract, or fiat via Stripe with an off-chain entitlement record). Mixed or ambiguous rails on the same listing are invalid.
- **Platform fee:** when the creator shares revenue with the platform, the fee is a **stated field on the offer** (amount or basis points) so the buyer sees the split before paying.

**Payment → ACL grant:** a successful payment (or confirmed tip) mints or extends a SociACL grant on the purchased object (or delegate scope). Smart contracts handle **settlement only** (move value wallet-to-wallet or processor-to-creator); they do not run application logic. The app records the grant; CHECK enforces access.

### 4. Graph

The **graph** holds social and network structure: follows, connections, blocks, circles/groups (via SociACL predicates such as `same-group`, `named-circle`), and **network peering** between Hypermesh networks.

Network identity and mutual peering follow **signed genesis**, delegated operational keys, and canonical `peer-request` / `peer-accept` / `peer-revoke` records ([HM-044](https://github.com/hyperme-sh/docs/blob/main/design/network-genesis-and-peering.md)). `NetworkId = net:<sha256(canonical_genesis_json)>`. Human labels (`hyperme.sh`, `s3r.ch`) are signed claims, not the root of trust.

**Bridges** (Bluesky, Nostr, ActivityPub, gittr, etc.) map foreign posts and follow edges onto **content objects** and **graph edges**. Bridges are adapters: they translate into the four primitives and never define parallel ownership or ACL models. Inbound pull and explicit outbound actions in s3r.ch today (e.g. Nostr/ActivityPub ingest and outbound) are early instances; the target state is symmetric read/write through the same object and graph types.

Unknown-sender introductions use [public first-contact ciphertext transport](https://github.com/s3r-ch/s3r.ch/blob/master/docs/first-contact.md) (orthogonal to graph edges).

## Composition

| Use case | Primitives involved |
| --- | --- |
| Social feed post | Content object + graph (followers see via CHECK + discovery inbox) |
| Game build or mod | Content object + offer (free or paid) + graph (creator follow) |
| Tip or donation | Offer (open price) → payment → grant |
| Steam-like purchase | Offer + payment rail + ACL grant on build/object |
| Hosted multiplayer / live debug | Compute marketplace workload + content objects (rules, models, builds) + contact lanes (WebRTC/Gun as today) |
| AI-generated live game | Hosted workload + streaming content objects + same contact lanes; generation services are products on offers and compute, not new core types |

A live AI-assisted session is: a **hosted workload** on the existing compute marketplace, **content objects** for generated models and rule packs, and **real-time lanes** for play and debugging while models update. Media generation, programming assistants, and automated test harnesses are **products** built on offers and compute slots.

Other networks can implement the same four primitives behind an open protocol and SDK, federating via HM-044 peering. Spanopticon is the reference implementation, not a mandatory sole host.

## Payments and chains

**First chain:** one **Ethereum L2** (SIWE and wallet-linked identity already exist; settlement contracts deploy there first).

**Later:** Cosmos and Solana as additional linked wallets and optional settlement rails, each with a single ledger per offer.

Custody: s3r.ch and Spanopticon **do not** hold user funds. Fiat flows use existing licensed processors; on-chain settlement is **wallet-to-wallet** (or processor-mediated with no platform float). Any platform fee from the offer splits in the same settlement transaction.

## Federated bridge order

**First bridge:** **Nostr** (key-based identity aligns with linked keys and signed objects; outbound/inbound patterns exist in s3r.ch).

**Next:** Bluesky (ATProto), ActivityPub, gittr—each bridge owns translation tables from foreign ids to content objects and graph edges, without changing core schemas.

## Legal and compliance (plain)

Selling software, facilitating tips, and moving cryptocurrency for others implicates **money transmission**, **tax reporting**, and **content liability** (UGC, malware in executables, regional restrictions). This design assumes:

- Fiat checkout and payouts go through **existing regulated processors**; the platform does not operate as an unlicensed money transmitter.
- On-chain payments are **non-custodial**; the platform never pools user balances.
- Creators remain responsible for their listings; the platform provides reporting tools and terms of use, not a guarantee of legality of every item.
- Geographic and age rules follow processor and app-store requirements where checkout runs.

Specific entity structure, KYC scope, and DMCA/agent policies are **open questions** for counsel and product policy.

## Open questions

- Default license objects for game builds vs mods vs datasets.
- Which L2 and processor contract set for v1 offers.
- Nostr bridge: kind mapping, relay set, and how NIP-05 (or equivalent) links to subjects.
- Compute marketplace SKU shape when sold beside a game offer (single checkout vs two offers).
- Capability vocabulary on first HM-044 peering partners (catalog read vs lease handoff)—aligned with Hypermesh docs.
- Recurring subscriptions on-chain: wallet-to-wallet has no natural pull payment; renewal may need a licensed processor, a streaming or allowance contract, or explicit user action each period.

## Non-goals (this document)

- Feature-level UI or API specs for s3r.ch (see repo `docs/`).
- Replacing SociACL verbs or Spanopticon tenancy models.
- Defining bridge implementations beyond adapter boundaries.