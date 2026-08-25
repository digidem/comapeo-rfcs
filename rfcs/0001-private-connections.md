# RFC 0001: Private Connections

- **Status:** Draft

- **Scope:** the `@comapeo/core` connection layer, on every transport (LAN TCP and Hyperswarm/DHT)

- **Affected repos:** `comapeo-schema`, `mapeo-crypto`, `comapeo-core`, `comapeo-mobile`, `comapeo-desktop` (no `hypercore` change required — §11)

- **Tracking issues:** none yet — filled in after acceptance, one per affected repo

- **Related:** [RFC 0002 (local peer discovery)](0002-p2p-discovery.md) · [RFC 0004 (internet sync)](0004-internet-sync.md) · [RFC 0003 (per-project device identity, exploratory)](0003-per-project-device-identity.md) · [RFC 0006 (public identifiers and key hygiene)](0006-public-identifiers.md) · [rollout plan](../rollout.md)

## 1. Summary

CoMapeo connections today reveal three stable identifiers to anyone who connects: the device's permanent identity key (which also identifies the device in data exports), its human-readable name, and a stable hash of every project it carries. This RFC makes connections anonymous by default: the handshake uses ephemeral Noise keys, and identity is then proven inside the encrypted channel with a per-project connection keypair validated against synced records. Creator-core replication channels are identified by a per-connection value derived from the project key and the connection's handshake hash, so membership is proven by the channel pairing itself and no stable project identifier ever crosses the wire. During invites, the identity key is only shared from invitee to invitor on invite acceptance. The same approach carries over to internet sync (RFC 0004), and the migration path is negotiated per project, so new devices can sync with old devices without leaking their identity to an attacker.

## 2. Motivation

### 2.1 What leaks today

A local sync connection currently works like this: the app discovers a peer via DNS-SD over mDNS (RFC 0002 covers new discovery mechanisms) and core opens a Noise connection with `@hyperswarm/secret-stream` (default XX pattern) using the **identity keypair** as the Noise static key. XX exchanges both static keys, so any device that completes the handshake learns the peer's permanent identity key, member or not. Each side then eagerly sends a `DeviceInfo` message containing its device name. Finally, replication multiplexes all of the device's projects over the connection, and every project eagerly replicates its creator core to every connected peer on a protomux channel identified by the creator core's **discovery key** (a permanent hash of the project key) announced to any connected device whether or not they are members of the same project.

| What                          | To whom                                                            | Consequence                                                                                  |
| ----------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Identity public key           | Anyone who connects (local); anyone who can dial (future internet) | Correlation with exports; tracking a named device over time and place                        |
| Device name ("Maria's phone") | Any connected device (including strangers)                         | Direct personal identification                                                               |
| Project key hashes / count    | Any connected device (including strangers)                         | Mapping which devices share which projects, and recognising those projects across encounters |

The identity key is the biggest privacy threat: it is stable, meaningful, and present in exports, so anyone holding an export can correlate a named person's device with observed network activity. It's more of a threat for internet connections, but in some contexts revealing it on a local network is also a risk (e.g. public WiFi networks).

### 2.2 Goals

- Don't expose the identity key on the wire or in any transport, except when necessary inside an encrypted channel during invite acceptance (§8) and, during the migration window, to verified legacy co-members (§10.2).
- A stranger who connects (or is connected to) learns no stable identifier and no name.
- Membership proof discloses no identity: a leaked project key (§6.3) only reveals per-project pseudonyms, joinable neither to exports nor other projects (§6.2).
- The projects a device carries is disclosed only to proven co-members.
- Avoid multiple connections (keep single multiplexed connection).
- Migration is negotiated and per-project (no strict cut-off).
- Avoid distinguishing protocol patterns that would allow CoMapeo connections to be identified on the internet, separately from other Hypercore-stack traffic.

### 2.3 Non-goals

- **Discovery.** How peers find each other — mDNS, BLE, rotating hints, network-match detection — is RFC 0002.
- **Internet rendezvous and sync orchestration.** DHT topics, rotation, swarm lifecycle, and mobile policy are RFC 0004; this RFC defines the connection protocol those connections run (§9).
- **Changing the data or attribution model.** The identity key's role in authorship and authorisation is unchanged; only its presence on the wire changes. (Removing it from project data too is explored separately in RFC 0003, on which this RFC does not depend.)
- **Hiding identity from record-readers.** Anyone holding `encryptionKeys.auth` — every member, and every ex-member (§12.1) — can resolve a per-project pseudonym to its identity key via the synced device registration records.
- **Correlating a device across projects via records or exports.** A possible solution is RFC 0003.
- **Traffic-analysis resistance.** Timing/volume obfuscation and indistinguishability-from-random are out of scope (§17).

## 3. Background: the current stack

- `@comapeo/core`'s `LocalDiscovery` (`src/discovery/local-discovery.js`) handles connections (despite its name, it does not handle discovery). It is a TCP listen server plus `connectPeer({ address, port })`, wrapping each socket in a Noise stream keyed with the identity keypair and de-duplicating connections.
- One Protomux instance per Noise stream carries a `mapeo/rpc` control channel (`DeviceInfo`, invites) and `hypercore/alpha` replication channels.
- Every `hypercore/alpha` channel open uses a keyed hash of the core key over the connection's Noise `handshakeHash` to prove possession of the core key to each pair. The channel _id_ that requests the pairing, however, is the core's permanent discovery key. This RFC relies on this capability check to prove project membership, and closes the permanent identifier leak from the discovery key.
- `KeyManager` (`@mapeo/crypto`) derives all keypairs deterministically from a 16-byte root key (`crypto_pwhash` stretches the root key, keyed BLAKE2b derives named keys). Per-project keys therefore need no new secrets to back up. A small new public accessor is needed for a new keypair purpose.
- Every member of a project holds the **project key** and the **`encryptionKeys`** (`auth`, `data`, `blob`, `blobIndex`, `config`), received at invite time. Both are member secrets: exports contain no keys and no project identifiers, and everything shared beyond the membership is a deliberate one-way derivative of the project key (`projectPublicId`, invite IDs, discovery keys). The internal `projectId` is the raw hex of the key and must stay internal — any surface that displays or logs it is leaking the key itself ([RFC 0006](0006-public-identifiers.md) removes this identifier usage entirely).
- `coreOwnership` records are the existing precedent for self-authored, verifiable, synced records — the pattern the device registration record (§6.2) follows.
- The invite machinery identifies peers by `peerId`, which is the connection's `remotePublicKey` — the identity key. A peer's identity is therefore established at connection time, before any invite is sent or accepted; the migration design depends on this (§10.3).

## 4. Terminology and notation

| Term                       | Meaning                                                                                                                                                                                                                                                                                 |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| root key                   | 16-byte device secret; every keypair below derives deterministically from it                                                                                                                                                                                                            |
| identity keypair           | Root-derived. Its public key is the deviceId in project records and exports. Never used on a wire except §8's invite acceptance (joiner → invitor only)                                                                                                                                 |
| `connKey_P`                | Per-project connection keypair, derived with context `("conn", projectInviteId)`. The device's stable credential for project P — used only inside encrypted channels to co-members                                                                                                      |
| `S_P`                      | Project broadcast secret: `KDF(projectKey, "broadcast")`. Parent of the discovery hints (RFC 0002), the DHT topic, and the hotspot credential key                                                                                                                                       |
| `chanId_P`                 | Per-connection replication channel id for P's creator core: `H(hh, "comapeo/core-id" ‖ projectKey)` (§7.3). Computable only by holders of the project key; unique to one connection                                                                                                     |
| session key                | Random ephemeral Noise static keypair; the wire static key on every transport, registered nowhere. Per device on the LAN (one per session, shared across all projects; also the pre-auth dedup identity, §7.6), per project on the DHT (fresh each session, capped at the epoch — §6.4) |
| `hh`                       | The Noise `handshakeHash` of a connection — the channel binding all in-channel proofs and channel ids are keyed by                                                                                                                                                                      |
| device registration record | New self-authored synced record: `{ connectionPublicKey, protocolVersion }`, written only by the device it describes (§6.2)                                                                                                                                                             |
| member / stranger          | Holds / does not hold project P's secrets and a current role in P                                                                                                                                                                                                                       |
| ex-member                  | Held P's secrets (they cannot be taken back), no longer has a valid role/membership record (§12.1)                                                                                                                                                                                      |
| legacy / new device        | Runs the current identity-key protocol / runs this RFC's protocol                                                                                                                                                                                                                       |

## 5. Overview (guide-level)

**Two co-members meet.** Discovery (RFC 0002) hands each an address. One dials; a stock secret-stream XX handshake runs with ephemeral static keys on both sides establishing an encrypted channel with a unique binding `hh`. Each side opens a Protomux control channel, `comapeo/auth`, sends `hello { protocolVersion, features }` and opens a replication channel for each of its projects' creator cores under a per-connection id `chanId_P`, padded with dummy opens to a fixed width. For shared projects the ids match, the channels pair, and hypercore's capability check (keyed by `hh`) proves to each side that the other holds the project key; those projects' auth namespaces begin syncing at once. For each paired project the responder then sends its `connKey_P` and a signature over `hh`; the dialer verifies both against the project's synced device registration records, applies roles, answers with its own, and the remaining namespaces open. Auth sync starts within the first round trip; data sync one exchange later.

**A stranger connects.** Same handshake, same `hello`. What it sees is a fixed-width set of opaque channel opens with random 32-byte ids and capabilities it cannot match or verify, real ones indistinguishable from dummies. Protomux rejects every one; the stranger's own opens are rejected the same way. It matches nothing and learns nothing, not even how many projects exist. The connection is closed after a short idle window.

**An invite.** The invitor opens the invite screen for a project; the joiner opens the separate "join project" screen — in either order. The invitor's device declares invite mode on its connections; on seeing that declaration, the joiner's device sends its device name. The invitor picks a device by name, optionally confirming a short `hh`-derived code shown on both devices (the two people are standing together). The invitor sends their name in the invite, but does not need to send their identity key. On accept, the joiner's identity key crosses to the invitor — who needs it to write the role record — and the project keys cross in return; the joiner derives `connKey_P` and writes its device registration record; every later connection authenticates as above. The joiner learns the invitor's identity key from synced records after joining (§8).

**A legacy co-member.** A new device finds it via the legacy discovery identifier and dials _outbound only_ (new devices use a separate new discovery identifier, and never broadcast the legacy discovery identifier), first with a throwaway key to verify (against its member records) that the peer really is a co-member, then with its real identity key to sync over the old protocol. Legacy devices cannot discover or dial new devices at all. Once every member of a project has updated, the project drops this fallback permanently.

## 6. Key model

### 6.1 Identity keypair — unchanged role in data

Public key = deviceId in reports and exports; used for authorship and authorisation as today. Only ever transmitted over the wire, from joiner to invitor, during invite acceptance (§8).

### 6.2 Per-project connection keypair and the device registration record

`connKey_P` is the device's stable per-project cryptographic identity on connections: it signs the in-channel device proof on every transport (§7.3; RFC 0004 §8). It is never a wire static key and is never announced on the DHT — it appears only inside already-encrypted channels, to peers who have proven they hold the project key and does not appear in any export. The derivation context is the one-way `projectInviteId` rather than the project key: equivalent for this RFC (the key's security comes from the root key, and the context only needs to be unique and stable per project), but it lets RFC 0003's invite flow derive the key from the invite itself, before acceptance completes — RFC 0003 §7 analyses the trade-off.

Using a derived key instead of the identity key slightly reduces the impact of a leaked project key: it stops a project key holder from harvesting identity keys from a project. Introducing it now also allows us to go ahead with RFC 0003 if we accept it, and it shouldn't add much additional implementation overhead.

`connKey_P` is registered in a new **device registration record** (to be added to `@comapeo/schema`), following the `coreOwnership` pattern (written only by the device it describes, verifiable via core ownership), holding at least `{ connectionPublicKey, protocolVersion }`. The record must be persisted and synced so other members can use it to (a) verify the in-channel device proof and map a connection to a member record so roles can be enforced; and (b) verify the same proof on DHT connections; (c) deduplicate connections to the same device. A verifier that has never seen the device receives the record through the stage-1 auth sync of §7.3.

`protocolVersion` signals how much of the new protocol the device speaks, and syncing it allows members to know when they can drop the migration fallbacks (§10.4). It is not folded into `coreOwnership` because `coreOwnership` is write-once (the first block of the auth core) so it cannot carry a field that could change on future app upgrades.

### 6.3 Project broadcast secret and derived values

All derived values that are **broadcast** — sent or announced outside an established channel — come from `S_P` (§4), a one-way derivative of the **project key**. Using `S_P` as an intermediate secret (rather than deriving each hint directly from the project key) allows a future **group rekey** (§12.1, §17) to "hide" the project from ex-members who still hold the project key (the only way to "rekey" the project key is fork and re-invite, so a broadcast rekey is cheaper).

`S_P` is the root of: the rotating discovery hints (RFC 0002 §7); the DHT topic `KDF(S_P, "dht-topic", epoch)` (RFC 0004 §7); the hotspot credential key `K_cred` (RFC 0005 §8).

The per-connection channel id (§7.3) derives directly from the project key under its own context, not via `S_P`. It is not a broadcast value and routing it through `S_P` would break under a future rekey: the channel id must stay computable by exactly the key-holders, forever.

### 6.4 Ephemeral session keypairs

Randomly generated ephemeral keypairs are used as the Noise static key for every connection. The key's scope (per project vs per device) differs between LAN and (future) DHT:

**LAN — one key per device, per session.** The LAN multiplexes all of a device's projects over one Noise connection per peer pair (§2.2). It also serves as the pre-authentication dedup identity (§7.6), which requires one stable key across a device's simultaneous connections. Rotated on **network change**, not per connection: a network switch resets the device's IP and carrying the same key across the switch would let a peer present on both networks link the device across them.

**DHT — one key per project, per session, capped at the epoch.** Each project's DHT presence uses a fresh key as both the announced key and the IK static key (RFC 0004 §8). It must be per project because the announced key is published into the DHT's public topic directory, readable by a crawler that never connects: reusing one key across two topics would let that crawler link "one device is in P1 and P2" with no IP involved. It rotates at the epoch boundary: an announce key held across the boundary would bridge the two epochs for a topic observer, undoing rotation (RFC 0004 §18.2).

## 7. Connection protocol

### 7.1 One handshake, anonymous by default

Every LAN connection uses a stock `secret-stream` XX with the ephemeral session keypair as the static key. It serves only to establish an encrypted channel with a unique channel binding (`hh`, exposed by secret-stream as `handshakeHash`). All authentication happens inside the channel (§7.3). Why not bind authentication into the handshake itself: §14.1.

### 7.2 Connection states

A connection starts **anonymous** and is **promoted per project** by in-channel authentication:

- **Anonymous**: fresh contact, stranger, or invite candidate. Yields nothing unless a human acts (§8). Deduplicated by the peer's session key (§7.6).
- **Authenticated**: authentication (§7.3) has succeeded for one or more shared projects. All proven projects replicate over this one connection, each core still gated by the peer's role. Deduplicated by the peer's connection key (§7.6).

Every connection's first flight must open the control channel and carry `hello` (§7.4). Creator-core replication opens (§7.3) happen in parallel, but a peer that sends any other traffic before `hello` is out of spec and is disconnected.

### 7.3 Membership and device authentication

Project membership is proven by the existing Hypercore capability exchange on the project creator core replication channel. Hypercore uses the core discovery key (stable) as the channel id, but on new-protocol connections the creator core's channel id is instead derived per connection:

```
chanId_P = H(hh, "comapeo/core-id" ‖ projectKey)
```

(keyed BLAKE2b, mirroring hypercore's own capability construction). Both endpoints compute the same value (`hh` is shared). The full exchange:

```
I ⇄ R : (first flight, alongside hello)
        hypercore/alpha open for each project P:
          id = chanId_P
          capability = cap(direction, projectKey, hh)     [stock hypercore]
        + dummy opens (random id, random capability),
          padding each side's open count to a fixed width (e.g. 8)
R → I : device_auth (on comapeo/auth) { for each paired P, referenced by chanId_P:
          connPub_R_P, sig(connPriv_R_P, hh ‖ "r-dev") }
I → R : device_auth (on comapeo/auth) { for each verified P:
          connPub_I_P, sig(connPriv_I_P, hh ‖ "i-dev") }
```

- **Stage 1 is the pairing itself.** A matched id plus mutually verified capabilities means both endpoints hold `projectKey`. Ids and capabilities are keyed by `hh`, so they cannot be replayed, and a MITM who terminates crypto on two legs with two different `hh` values, and holds no secret can neither forge nor forward them.
- **Stage 2, `device_auth` on the auth channel, pins _which_ member this is**: the signature over `hh` proves possession of the connection private key, and the public key is looked up in the project's device registration records (§6.2). This is what excludes ex-members (who still pass stage 1, §12.1), enables per-peer role enforcement, and provides the dedup identity.
- The responder sends `device_auth` only for paired projects (e.g. only to a proven project key holder); the dialer reveals its own connection key only after verifying the responder's record and role. A secret-holding ex-member dialing in can learn a responder's connection key — analysed in §12.1.
- Discovery may tell the dialer which project a nearby peer matched (RFC 0002), but the flow does not depend on it: every project's open is in the first flight regardless. There is no separate "private matching" mechanism.

**Two-stage gating preserves transitive membership discovery.** Today, replicating the auth namespace is gated only by possession of the project key and the auth encryption key, and that is what lets membership propagate through members themselves: A invites C; when C later meets B (who has not seen A since), B learns C's membership _from C_, because the role and ownership records are signed and B can verify them. A naive reading of the device check would break this — B cannot hold C's records before ever syncing with anyone who has them. So the gates work in two stages:

1. A **paired creator-core channel** admits the peer to the **auth namespace only**: the creator core syncs on the paired channel, and the project's remaining auth-namespace cores attach under their ordinary discovery keys to a proven secret-holder (no change from today, but explicit and channel-bound).
2. The **device check** (the peer's signed `device_auth` verified against its device registration record alongside a verifiable role record) then opens the remaining namespaces according to the peer's role.

When B meets C: C's creator-core channel pairs, auth cores sync, B verifies the records covering C, the device check passes, data sync proceeds. As with current code, any secret-holder (project key and auth namespace encryption key), including an ex-member, can sync the auth namespace and thereby observe membership and role changes (§12.1).

### 7.4 Layering: the `comapeo/auth` channel

Rather than a cascading protocol that gates other connections behind the auth, a control channel, `comapeo/auth`, opened on connection on the existing Protomux instance, carries the `hello` and `device_auth` message. Other channels open concurrently as their gates pass:

- **Creator core replication channels open on connection.** All project members are guaranteed to have the creator core, and deriving the channel `id` from `hh` and `project key` ensures the open doesn't leak anything. Neither side waits for the peer's `hello` before sending its opens, and the id form is not negotiated: derived-id opens are sent unconditionally, and to a peer that predates them they go unmatched, indistinguishable from dummies (§10.4's passive fallback keeps such peers syncing).

- **The invite/name flow (§8) is its own channel**, available on any connection regardless of authentication state, with device name sent on user interaction.

- **Non-creator core auth replication channels are gated by a paired project** (proving both peers hold the project key), because opening one announces a core's identifier (a leaked permanent identifier). They can't be gated by membership records because they contain the membership records.

- **`device_auth` runs once per paired project.** The `I`/`R` roles in §7.3 are set by who dialed: the dialer is the initiator, so it is always the responder (listener) that reveals its connection key first. When two devices dial each other simultaneously, each connection assigns the roles oppositely; dedup (§7.6) collapses the pair to avoid the conflict.

- **All other cores are gated by membership checks** which depend on `device_auth` proving identity.

`hello { protocolVersion, features }` is the channel's mandatory first message and the negotiation surface. `features` follows the same pattern as the existing `DeviceInfo.RPCFeatures` (`ack`, `map_share`), relocated here because `DeviceInfo` is not sent until later (§8). `features` is a `repeated` enum, append-only values, never renumbered; unknown values are skipped (proto3 preserves them); the set is fixed at `hello` for the connection's lifetime. A **capability** flag indicates "I understand message X" and gates sending: only send X to a peer that advertised it. A **behaviour declaration** flag indicates "I will do Y" so the peer knows what to expect. There are no negative flags; absence indicates "no". Two-sided protocols require the intersection. Message IDs on `comapeo/auth` are append-only and never reused; because Protomux ignores unknown message indices, an unknown mesage sent because of a bug evaluating features will be ignored rather than cause an error. `protocolVersion` marks only the mandatory baseline message set and is expected to stay at 1; with close-on-mismatch it provides no interop — its job is **legible failure**: both sides read the other's version before the close, so each knows which device is the old one and can show an "update this device" prompt (§14.6 for a discarded alternative). `hello.features` supersedes `DeviceInfo.features` wherever the channel pairs (the `DeviceInfo` field stays populated for legacy peers until legacy retirement).

New devices may detect legacy devices by observing rejection or timeout of the  `comapeo/auth` channel open (on a legacy device, protomux will silently ignore an unknown channel opening). This allows `comapeo/auth` and the `hello` message to ship before other changes in this RFC, and before the discovery changes which enable legacy detection via discovery identifier (new devices will browse but never advertise the legacy discovery identifier).

**Sync-metadata extensions stay on the creator core.** Three existing hypercore core-extensions ride the creator core's replication channel today — `mapeo/project` (the auth-namespace writer core keys), `mapeo/have` (per-core bitfields, so peers know what to request), and `mapeo/download-intent` (which blob variants a peer wants). Unlike `device_auth`, they do _not_ move to `comapeo/auth`: they are sync metadata, coupled to hypercore's per-core state and replication-peer lifecycle (`creatorCore.peers`, per-core `peer-add`) and using the creator core's channel ensures only project-key holders receive the messages. Moving them to `comapeo/auth`, which every connection opens, would require per-project re-tagging of a per-connection multiplexed channel. What does need to change is the **send policy** for exetnsion messages: `creatorCore` `peer-add` fires at stage 1, and the current code eagerly sends haves for _every_ namespace to every paired peer, which would broadcast data/blob holdings to any project-key holder, including an ex-member, before the device check. So the sends become stage- and namespace-aware, matching the replication gating above: `mapeo/project` and auth-namespace `mapeo/have` at stage 1; data/blob haves and `mapeo/download-intent` withheld until the stage-2 device check passes, per role.

### 7.5 Connection resource policy

Total **LAN** connections should be limited to a reasonable number e.g. 128, within the file descriptor constraints (1024 per process on Android) but sufficient for a realistic real-life scenario (often limited by the maximum wifi clients supported by a consumer router). Anonymous connections should be dropped first, oldest first, then idle authenticated connections, oldest first. Anonymous connections are important to keep open on the LAN so that devices are visible for invites.

Total **WAN** (DHT) connections should be limited to avoid deliberate floods, and anonymous connections should be closed after a timeout (e.g. 30s) since there is no case for an anonymouse WAN connection pending an invite.

Outbound dial should be limited (e.g. 10 dials/min with per-address backoff) to avoid forged discovery advertisements forcing clients to flood other devices with connections (RFC 0002 §12).

### 7.6 Deduplication

Dedup operates at three layers, each keyed by what is knowable at that point:

1. **Discovery candidates — by dial address** (RFC 0002 §12): a peer found over BLE and mDNS collapses to one dial candidate before any connection exists.
2. **Simultaneous connections — by session key, not by address.** When A and B dial each other at the same time, the remote session key, available after handshake, will be identical on both connections. The LAN session key must be stable for the session, rotating only on network change (§6.4), rather than per connection, for this to work. The keep/drop rule is the existing connection-swap logic from `local-discovery.js` with the session key substituted for the identity key: a deterministic comparison (e.g. the side with the lexicographically larger key keeps its outgoing connection) means both ends independently drop the _same_ duplicate, and no duplicate is dropped until the survivor has completed `hello`.
3. **Cross-transport peers — by connection key, at the replication layer.** A device reachable over both LAN and DHT cannot be correlated earlier, by design: its LAN session key and per-project DHT announce keys are independent, and even its channel ids differ per connection, so the duplicate is discovered only when the §7.3 device proof yields the same `connKey_P` on both connections. Each (peer, project) then replicates over exactly one stream, preferring LAN. The redundant authenticated connection is kept as a **standby** rather than closed — closing it just triggers a Hyperswarm redial (the peer remains announced, and its next ephemeral key is unrecognisable until re-authenticated), whereas a standby is the ready-made failover when the LAN connection drops.

## 8. Device names and invites

Neither the device name nor the identity key should ever be sent eagerly on any connection; both are disclosed only by deliberate human action. `device_info` (deviceType, deviceName) should only be sent to connected devices on user interaction (e.g. when the user opens a "join screen") to avoid leaking this information to any connected device. (Considered and rejected: only sending device info to devices that have declared themselves in "invite mode" - it doesn't seem to gain much).

**Filtering the invite list.** Today the app hides already-member devices by comparing the connection's Noise key against the member list, which breaks when wire keys become ephemeral. Instead we need to use the paired creator core channels (§7.3) to identify which connected peers are members of project P. Three details: the UI must wait for the exchange to settle (a fresh connection is briefly "unknown", not "invitable" — the completion signal is every first-flight open having paired or been rejected); a peer whose channel for P pairs but which fails the device check is an ex-member or a not-yet-synced member and should be surfaced distinctly rather than as a plain invite candidate (§12.1); and a peer authenticated for some _other_ shared project is a known device whose name is already in that project's synced records, so the list can show a real name immediately.

Identity-key disclosure is one-directional — invitee to invitor — and happens only on invite acceptance. Before acceptance, the invitor needs only enough to pick the right device: the invitee's name (exchanged above) and, when names collide or extra confidence is wanted, an optional short verification code derived from `hh` that both devices display and the users compare out-of-band. No identity key is involved in this step. When the invitee accepts, its identity public key crosses to the invitor inside the channel — this is what the invitor needs to write the role record — and the project key + encryption keys cross in return; the joiner derives its `connKey_P` and publishes its device registration record. The invitor's identity key is never sent in the invite flow at all: the joiner learns it, like every other member's, from the synced device and role records once it joins. From then on, every connection for that project authenticates via §7.3.

Because the channel uses ephemeral keys, the invite exchange is unauthenticated, so a MITM is theoretically possible on it. Two mitigations: acceptance is human-gated inside the channel, and an optional short verification code derived from `hh` can be shown on both devices for the users to compare. Authenticated connections are not exposed — channel ids, capabilities, and device proofs are all keyed by `hh`.

## 9. Internet connections

The connection protocol is transport-neutral. On the internet the outer encrypted channel is HyperDHT's built-in IK handshake — performed inside the DHT's connection/holepunch RPC, with secret-stream handed the completed handshake — instead of a TCP XX handshake. Both sides use ephemeral static keys (§6.4), and the IK handshake yields a `handshakeHash` just as XX does, so everything above the channel is identical: `comapeo/auth` and `hello` (§7.4), per-connection channel ids and `device_auth` (§7.3), the resource policy (§7.5), and dedup (§7.6). Two internet cases exist:

- **Point-to-point invites** — dialing a derived, non-identity swarm key carried in an invite URL, no rendezvous involved. An implementation of invites over the internet is in progress in `comapeo-core`; it must adopt this RFC's channel and gating before it is released, so that the internet path ships with no legacy protocol to migrate (§10.6).
- **Ongoing sync between co-members** — member-only DHT topics, rotation, swarm lifecycle, and sync orchestration — is [RFC 0004](0004-internet-sync.md).

## 10. Compatibility and migration (version skew)

Existing devices understand only the identity-key XX handshake. The upgrade must neither break sync with them nor leak a new device's identity to an attacker impersonating an old device.

### 10.1 Asymmetric discovery: new devices are invisible to legacy

New devices advertise on a new discovery identifier and speak only the new protocol on their listening port; they browse both identifiers — the new one to find new devices, the legacy one to find legacy devices — but never advertise the legacy identifier. Consequently a legacy device cannot see or initiate to a new device: every new↔legacy connection is initiated by the new device (see RFC 0002 for the discovery identifier mechanics).

The asymmetry is a security property, not a discovery detail. As a legacy responder, a new device would have to send a static key before learning anything about the initiator — it could not run the probe below without leaking. Reaching legacy peers only outbound keeps the new device in control of when, and to whom, it reveals anything. As a result, a new device's inbound port speaks exactly one protocol, so there is no legacy-vs-new dispatch problem on inbound connections; a peer whose first flight does not open the control channel with `hello` (§7.2) is out of spec and is disconnected.

### 10.2 The ephemeral probe: reveal identity only to a verified co-member

Legacy authentication recognises only the identity key, so to sync with a legacy co-member a new device must eventually present it. The risk is presenting it to an attacker posing as a legacy device. The probe: (1) connect outbound with an ephemeral static key (a legacy XX handshake) — learning the peer's identity key while revealing only a throwaway one; (2) check that key against the member records of our projects: member of a shared project → reconnect presenting the real identity key and sync over the legacy protocol; not a member → disconnect, nothing stable revealed.

Safe against impersonation because XX proves possession of the static private key: an attacker can present any identity public key but cannot pass the membership check without a member's private key, so the new device never reconnects with its real key. Revealing identity to a verified co-member is acceptable because co-members already hold each other's identity keys in the synced membership records. Cost: one extra handshake per new↔legacy connection, confined to the migration window.

### 10.3 Invites across the version boundary

On a legacy connection, the invite machinery identifies the peer by the connection's Noise static key — the identity key, exchanged when the connection is established, before any invite is sent (§3). The legacy protocol has no step where identity is withheld and then revealed on acceptance, so an ephemeral-key channel cannot carry a legacy invite: the ephemeral key would be recorded as the member's identity, authorising a throwaway key.

So a private invite requires both devices to be new, and a new device surfaces the boundary rather than silently leaking: inviting a legacy peer shows a blocking status — _"This device must be updated before it can be invited"_ — and the reverse direction is already prevented by §10.1 (a legacy device cannot see a new device to invite it). During the migration window, forming a _new_ membership across the boundary is blocked with a clear prompt, while _existing_ shared-project sync keeps working via the probe. Invites are rare, deliberate, human-driven events where a one-time "update this device first" is acceptable; ongoing background sync, which must not break, is what the probe preserves.

### 10.4 Per-project version floor

A device needs to maintain legacy compatibility until all devices in the projects that they are members of have updated their app. The device registration record (§6.2) serves as a synced record indicating that a project member has updated. Once all members are updated, all devices in the project can stop connecting to any device advertising on the legacy discovery ID. The  project can surface status ("2 of 5 devices need updating for full privacy").

### 10.5 `remotePublicKey` consumers

Any code that assumes the connection's remote static key is the identity key must change: long-term peer identity comes from the project database via the device-record mapping (§7.3), because the wire key is now ephemeral on every transport. Known consumers: peer identity in `local-peers`, the invite machinery's `peerId`, sync-layer role checks, and the invite-list filter (§8).

### 10.6 The internet path has no legacy

Nothing internet-facing has shipped, so the internet path has no migration window: the in-progress invite-over-internet work must adopt this RFC's channel and gating before it is released (shipped wire formats are fleet commitments), and RFC 0004 builds on the same foundation. The migration machinery in §10.1–10.4 is LAN-only.

## 11. Cross-repo impact

- **`comapeo-schema`**: the new device registration record type (§6.2), following the `coreOwnership` pattern.
- **`mapeo-crypto`**: a public `KeyManager` accessor for the new connection-keypair derivation purpose (§3); the private derivation machinery already exists.
- **`hypercore`** — no change required. The replicator consumes the channel id via exactly four public Protomux methods, all called with a `{ protocol, id }` argument (`pair`, `unpair`, `opened`, `createChannel`; Protomux's fifth id-bearing method, `getLastChannel`, is a local lookup hypercore does not call). `comapeo-core` therefore hands the creator core's `replicate()` a thin wrapper around the connection's Protomux instance that rewrites the id in those four methods and forwards everything else (`Protomux.isProtomux` is a plain property check, which a forwarding wrapper passes; one wrapper is kept per creator core per connection so hypercore's attach/dedup bookkeeping, which is keyed by muxer instance, stays coherent). The wrapper must fail closed: any `hypercore/alpha` id it does not recognise is an error, not a pass-through, so a future hypercore adding an id-bearing call becomes a loud failure instead of a silent leak (§16).
- **`comapeo-core`**: everything else — the project-secret KDF tree (§6.3), the `comapeo/auth` channel and `hello` negotiation (§7.4), ephemeral-key connections (§7.1), the `chanId_P` derivation and per-connection resolver, dummy-open padding, the `device_auth` exchange and two-stage gating (§7.3), lazy names and the invite/join-mode flow (§8), the migration probe (§10.2), the resource policy (§7.5), dedup (§7.6), the stage- and namespace-aware send policy for the creator-core sync extensions — `mapeo/project`, `mapeo/have`, `mapeo/download-intent` — so data/blob metadata is withheld until the stage-2 device check (§7.4), and the audit of `remotePublicKey` consumers (§10.5).
- **`comapeo-mobile` / `comapeo-desktop`**: UX only: the invite list must wait for the channel exchange to settle (§8), inviting a legacy device shows a blocking "update this device" status (§10.3), and projects can surface version-floor progress (§10.4).

Dependency order: the schema and crypto changes precede the core work that consumes them; the `comapeo/auth` channel precedes every other protocol change (it is interop-safe over the current handshake via Protomux rejection, and it gives later stages a negotiation surface and legible failure instead of a wire migration); app releases follow the core release they depend on. The [rollout plan](../rollout.md) owns the sequencing.

## 12. Security considerations

- **Passive local observer:** sees ephemeral-key handshakes and (per RFC 0002) rotating discovery hints. No stable identifier, no linkage to exported device IDs.
- **Active local attacker who connects or accepts a connection:** gets an anonymous channel. It sees `hello` and a fixed-width set of opaque channel opens whose ids and capabilities it can neither match nor verify — real and dummy alike; with no shared project everything settles rejected and the connection is closed (§7.5). No name, no identifier, no project set, no project count.
- **Internet adversaries** (DHT crawlers, on-path topic observers, bootstrap operators): analysed in RFC 0004 §14. The connection-layer guarantees they run into — ephemeral wire keys, per-connection channel ids, in-channel authentication — are §6.4 and §7.3 here.
- **Attacker impersonating a legacy device during migration:** cannot pass the probe's membership check (§10.2); harvests only a throwaway key.
- **Adversary holding a CoMapeo export:** has identity public keys but not the project key — exports contain no keys and no project identifiers (§3). Identity keys never appear on any wire, and everything broadcast or announced derives one-way from the project key via `S_P` (§6.3), so an export holder can compute none of it. Presence tracking via exports is closed. This is the primary threat this RFC addresses. Its first line of defence is the project key never leaking through an identifier surface (logs, crash reports, exports) — [RFC 0006](0006-public-identifiers.md)'s job — and its backstop is §6.2: even a leaked project key resolves connections only to per-project pseudonyms, never to the identity keys exports contain. One correlation stays open: two exports from _different_ projects share the identity-key deviceId and can be linked to each other. That is a data-model property, unchanged here (§2.2; explored in RFC 0003).
- **Compromised current member:** already holds the project's keys and data; the connection layer grants nothing beyond existing access.

### 12.1 Ex-members

An ex-member differs from a stranger in one crucial way: removal cannot take back the project secrets. They keep the project key, `S_P`, and everything derived from them, plus the member records as of their removal. There is no practical way to rotate the project key or encryption keys across a partially-offline mesh, so this design accepts ex-member tracking as a residual risk and is explicit about its shape.

What an ex-member can still do: compute the discovery hints forever (RFC 0002 §15 — recognise "a member of P is nearby", but not which member); compute the DHT topic forever (rotation does not help — they derive every future epoch's topic) and observe announcers — which members are online and from what IP — though, because announced keys are ephemeral (RFC 0004 §8), they see addresses and counts, not stable device identities; pair the creator-core channel (they keep the project key, so they can compute `chanId_P` and pass the capability check), so a responding member's `device_auth` reveals its `connKey_P` to them before the device check rejects them, and stage 1 admits them to auth-namespace sync — so they can keep observing membership and role changes (including identity keys of members who joined after their removal — and, holding `encryptionKeys.auth`, they read the device registration records too, resolving every member's `connKey_P` to its identity key: per-project proof keys hide nothing from a reader of the records, §6.2), exactly as today, where auth replication is gated on the project keys they also keep.

What an ex-member cannot do: pass the device check — so no connection is ever promoted for them beyond the auth namespace — read or write any project data, or link any of the above to exported device identities.

Mitigations, in order of pragmatism: (1) **accept and document** — removal revokes data access, not unobservability, and the UI should not imply otherwise; (2) **fork the project to truly evict** — a fork mints fresh keys and a fresh secret, members re-join via new invites, and the ex-member's knowledge goes stale; it is the only complete remedy, and product support for "fork and re-invite" is the practical eviction story; (3) **future work — group rekeying** (§17): an admin-published rekey record carrying a fresh discovery/topic salt sealed to each remaining member would cheaply refresh the derived values without touching data encryption; convergence across offline members needs care, deliberately not in this RFC.

## 13. Drawbacks

- **The channel-id wrapper intercepts an undocumented calling convention.** No fork of hypercore is needed (§11), but the seam is _which_ Protomux methods hypercore's replicator calls with an id — internal behaviour, not API. A hypercore upgrade could add an id-bearing call the wrapper does not cover; the fail-closed rule and a leak-canary test (§16) turn that into a loud failure, but it is a coupling that must be re-checked on every hypercore bump.
- **Data namespaces wait one exchange.** Auth-namespace sync starts as soon as a creator-core channel pairs — within the first round trip — but the remaining namespaces wait for `device_auth`, comparable to today's eager `DeviceInfo` exchange, now on the critical path to data sync.
- **Dummy channel opens are protocol noise**: a fixed number of opens per connection exist only to be rejected. Cheap, but they must be maintained as the replication wire format evolves (a dummy must stay indistinguishable from a real open).
- **Every connection starts anonymous**, so unauthenticated connections are a (bounded, §7.5) resource-holding surface that did not exist when strangers could be identified and dropped at handshake time.
- **The ex-member residual** (§12.1) is real and permanent absent rekeying; the design documents it rather than solving it.
- **Migration-window frictions**: legacy members sync with new members only when the new member dials (§10.1), cross-version invites are blocked (§10.3), and until a project's floor is met its creator cores still answer stable-key opens (§10.4).
- **Two protocol eras coexist in the codebase** until legacy retirement: the probe path, `DeviceInfo.features` population, and the legacy invite machinery all live alongside the new stack.
- **Responder connection-key exposure to secret holders** (§7.3's reveal ordering) cannot be fully closed without breaking the symmetric no-stable-identifier goal for dialers.

## 14. Rationale and alternatives

1. **PSK-bound Noise handshake (`XXpsk0`) — considered at length, dropped.** Binding membership into the handshake gives connection-level stranger rejection and a marker-free wire image. It was rejected because: the installed `noise-handshake` (3.0.2) has no PSK patterns, and secret-stream commits its Noise state at construction with no retry seam, so the responder's trial decryption requires either a fork or driving the handshake by hand; HyperDHT's IK handshake is hardcoded inside its 2-message DHT RPC, so the PSK design could never be "one code path on every transport" anyway; the PSK coupled the connection layer to the discovery epoch (clock-skew handling in the handshake); and on the LAN the marker-hiding benefit is void, since discovery beacons already announce "a CoMapeo device is here". The channel-id mechanism (§7.3) achieves the same properties with stock crypto and no fork of any layer.
2. **Explicit membership-proof exchange on the control channel — considered, rejected as redundant.** The obvious in-channel design: the dialer sends a padded list of per-project HMACs over `hh` as `comapeo/auth`'s second message; the responder answers with the proofs it can match plus its device keys; replication channels open per verified project. It has the same privacy and binding properties as §7.3 — opaque, padded, channel-bound. Rejected because it re-implements, value for value, the capability verification hypercore already performs on every replication channel open (a keyed hash of the core key over `hh`, direction-separated, checked by both sides), while adding a serial proof exchange ahead of replication, a second derived proof key, and its own padding and settlement signalling. Its remaining advantages — a single settle message, count hiding without dummy opens, and no dependence on hypercore's Protomux calling convention (§13) — are real but small: Protomux's per-channel rejection already gives a definitive per-project signal, dummy opens are cheap, and the wrapper coupling is fail-closed and testable. Trading a parallel proof protocol for a thin id-rewriting shim at the Protomux boundary is the better bargain.
3. **Cleartext project selector before message 1 — rejected.** An O(1) responder lookup is not worth a standing "this is CoMapeo, project = ⟨hash⟩" fingerprint readable by any passive observer.
4. **Bloom filter for private project matching — rejected.** With 2–3 projects, opaque per-connection channel ids are simpler, have no false positives, and are equally safe inside the encrypted channel. A bloom filter in a _broadcast_ was always rejected: a stable multi-bit fingerprint of the project set.
5. **One connection per shared project on the LAN — rejected.** Multiplies handshakes and cipher state on budget hardware and fights the replication stack, which multiplexes all cores over one stream, for at best situational throughput isolation.
6. **Channel-name versioning (`comapeo/auth/2`) — rejected in favour of `hello`.** With close-on-mismatch, neither scheme provides cross-version interop (that always needs bilingual code); `hello`'s advantages are legible failure in both directions (each side learns which device is old — a pairing rejection tells the older peer only that its channel went unmatched), a single negotiation surface (features must exist anyway), and a wire-compatible path to range negotiation (`maxVersion` field) if ever needed. A new channel name remains the escape hatch for a total redesign, as hypercore does with `hypercore/alpha`.
7. **Invite-time membership certificates instead of stage-1 auth sync — rejected.** Certificates cannot prove non-revocation: an ex-member's old bundle stays formally valid, and the freshest revocation record is exactly what sync provides. The append-only auth cores are the better revocation story, at the cost §12.1 documents.
8. **Stable announced key on the DHT (`connKey_P`) — rejected**: readable by the DHT nodes storing the topic and by on-path observers, i.e. long-term device tracking (RFC 0004 §8, §16).

## 15. Prior art

- **Noise protocol identity-hiding patterns.** The XX and IK patterns' identity-hiding trade-offs (who learns whose static key, when) shape both the problem (§2.1: XX reveals the responder's static to any initiator) and the migration probe (§10.2, which exploits XX's proof-of-possession). The channel-binding construction (keying application-layer proofs and identifiers by the handshake hash) is the Noise-recommended way to bind application-layer authentication to a session.
- **WireGuard.** Its design goal that an unauthenticated probe elicits _no response at all_ is the model for "strangers get nothing": here, a stranger's connection completes (TCP cannot be silent) but yields no identifier, no name, and no protocol information beyond the channel's existence.
- **PrivateDrop (Heinrich et al., USENIX Security 2021).** Showed AirDrop's BLE identity-hash exchange is reversible by brute force — the cautionary tale behind deriving all broadcast hints from a high-entropy member secret (`S_P`) rather than from identities, and behind the reveal-ordering discipline in §7.3.
- **Hypercore ecosystem conventions.** The replication capability (a handshake-bound proof of core-key possession) is the foundation §7.3 builds on, used exactly as shipped; Protomux's channel rejection serves both the stranger path (§7.3) and the legacy probe (§7.4); `hypercore/alpha`-style protocol naming is the versioning escape hatch (§14.6). The one departure — a per-connection channel id — changes framing only, never crypto.

## 16. Unresolved questions

1. **device registration record shape and validation:** exact schema; enforcement that only the owning device writes it; publication during invite acceptance; confirm a monotonic `protocolVersion` suffices for the floor check (§10.4 relies on capabilities landing in rollout order — feature-granular flags would only be needed if that ordering ever breaks).
2. **Project-secret KDF tree:** fix the derivation of `S_P` and children and the `chanId_P` namespace constant; confirm nothing in any export path can derive them. The audit of `projectId` leakage (host app, crash reporting, logs) is [RFC 0006](0006-public-identifiers.md)'s scope, on which §6.3's derivation choice now depends.
3. **Version-floor trigger:** automatic vs admin-confirmed; how a re-added legacy device reopens the fallbacks; how "N of M updated" is surfaced.
4. **Resource-policy numbers** (§7.5): the ceiling value against fd and memory limits on target hardware; the eviction ranking details; idle/settle timer values; confirm first-flight opens and dummy-open churn are negligible on budget devices.
5. **Dedup residuals** (§7.6): standby keepalive cost vs failover value; grace timers for the simultaneous-dial swap; whether `hello` should carry the listen port as a secondary pre-auth correlator.
6. **Dummy-open width:** fixed 8 vs bucketed growth for devices with more projects (a >8-project device would leak a coarse count bucket); confirming dummies stay bit-indistinguishable from real opens as the replication wire format evolves.
7. **Channel-id wrapper hardening:** the exact fail-closed behaviour (throw vs disconnect) on an unrecognised id; a leak-canary test asserting that no channel open on a wrapped connection ever carries a static discovery key; whether to propose a first-class channel-id option upstream (per-`replicate()` id vs a derivation hook), which would delete the coupling entirely.
8. **Creator-core extension gating** (§7.4): confirm `mapeo/project`, `mapeo/have`, and `mapeo/download-intent` messages ride the rewritten `chanId_P` channel and are forwarded intact by the wrapper; fix where the stage-2 gate hooks so data/blob haves and download-intent are withheld until the device check (a debounced `#sendHaves` currently fires on `creatorCore` `peer-add`, i.e. stage 1, for all namespaces); extend the leak-canary to cover extension messages, not just channel opens.

## 17. Future possibilities

- **Per-project device identity (RFC 0003):** using `connKey_P` as the deviceId inside each project would close the export-side cross-project correlation this RFC leaves open and remove the identity key's last transmission. Exploratory; has its own migration and product questions.
- **Group rekeying:** the §12.1 rekey record — a fresh discovery/topic salt sealed to remaining members — as a cheaper-than-forking response to member removal.
- **Blind seeders:** a device or service handed the project key and the auth encryption key, but no data keys — it can replicate and store data ciphertext, and because `S_P` derives from the project key (§6.3) it can compute the discovery hints and DHT topic to find peers. The auth key is not optional: without it the seeder cannot read device and role records, so it could not tell members from ex-members and would serve data ciphertext to removed devices who still hold the decryption keys (§12.1). The privacy cost follows: a seeder necessarily sees the project's membership and roles — under this RFC's identity-era records, including identity keys. Making it useful beyond the auth namespace needs a seeder role or record so §7.3's stage-2 gate can admit it deliberately; that design is future work.
- **Full flow indistinguishability:** Elligator-encoded keys and traffic shaping, if the internet path ever needs to hide the Hypercore stack itself rather than hide within it.
