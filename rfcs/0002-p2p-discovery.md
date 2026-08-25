# RFC 0002: Local Peer Discovery

- **Status:** Draft

- **Scope:** the `@comapeo/core-react-native` discovery layer (a new responsibility — see §6) and the host app's discovery UX

- **Affected repos:** `comapeo-core-react-native`, `comapeo-mobile`, `comapeo-core` (minor — see §14)

- **Tracking issues:** none yet — filled in after acceptance, one per affected repo

- **Related:** [RFC 0001 (private connections)](0001-private-connections.md) · [RFC 0004 (internet sync)](0004-internet-sync.md) · [RFC 0005 (hotspot network formation)](0005-hotspot-network-formation.md) · [rollout plan](../rollout.md)

## 1. Summary

CoMapeo's local discovery is mDNS-only, lives in the host app, and fails in ways common in the field: not reaching an ad-hoc hotspot host; multicast-blocking routers; devices on different networks; and phones where Android NSD is broken. This RFC moves all discovery — mDNS and a new Bluetooth Low Energy transport — into `@comapeo/core-react-native`, adds BLE advertising and scanning that work with the screen off (Android) and without any shared network, and upgrades what discovery says: rotating, member-only hints that convey "a co-member with data you don't have is nearby, on this/another WiFi network" without broadcasting anything a bystander can use to track a device or confirm project membership beyond the current day. iOS participates as a scan-only device that introduces itself over GATT. Discovery ends by handing an address to RFC 0001's connection layer.

## 2. Motivation

### 2.1 Problems with today's discovery

- **mDNS is unreliable on target hardware and networks.** Multicast is blocked by some routers and APs; devices on different subnets or different networks can never see each other; and NSD itself is broken on some devices in the deployed fleet (proven on some Redmi models).
- **mDNS requires an existing shared WiFi network** — precisely what field deployments often lack.
- **Discovery says too little.** Finding a peer says nothing about whether connecting is worthwhile; devices connect just to discover there is nothing to sync.
- **Discovery could say too much the wrong audience.** A stable service advertisement is a trackable beacon; any hints must not become a fingerprint (see RFC 0001 §2.1 for the connection-layer half of this problem).
- **Discovery is the app's job today**, so every host app reimplements it and core cannot evolve it.

### 2.2 Goals

- Mobile discovery owned end to end by `@comapeo/core-react-native`; the host app keeps only UX.
- Detailed specifications for mDNS and BLE discovery that the desktop app can implement.
- A second transport (BLE) that works screen-off (Android), across the room, and network-free.
- Sync-state gossip: hints convey "our states differ, worth connecting", readable passively.
- Network-match detection: a peer on a different WiFi network is surfaced as such instead of silently failing to connect.
- No stable fingerprint in any broadcast: all hints rotate on a shared epoch and derive from member-only secrets. "A CoMapeo device is present" is disclosed by design; *which device* and *which project* are not.
- Native code (Kotlin/Swift) stays minimal — radio primitives only; protocol logic, matching, and policy live in the Node/JS layer.

### 2.3 Non-goals

- **WiFi hotspot / network formation.** When devices share no network, creating one (local-only hotspot, leader coordination, credential exchange) is [RFC 0005](0005-hotspot-network-formation.md). This RFC stops at *detecting* that peers are on different networks (§11).
- **iOS-only groups.** BLE discovery between two iOS devices is not possible in this design (iOS does not advertise, §9.3). An AWDL / Network.framework path is out of scope; mDNS still covers iOS↔iOS on a shared network.
- **Internet rendezvous.** Finding co-members over the DHT is RFC 0004; this RFC is local (radio/LAN) discovery only.
- **NFC tap-to-connect.** A complementary transport, out of scope.
- **Connections and authentication.** What happens after an address is found — handshakes, membership proofs, invites — is RFC 0001.

## 3. Background

- The host app (comapeo-mobile) does today's mDNS advertising and browsing (`_comapeo._tcp`, Android NSD / Bonjour) and feeds discovered `{address, port, name}` into `MapeoManager.connectLocalPeer`. The shipped protocol — also implemented, advertise-only, in comapeo-desktop — is specified in [the mDNS discovery reference](../spec/mdns-discovery.md).
- `@comapeo/core`'s `LocalDiscovery` is only the TCP+Noise connection substrate; `startLocalPeerDiscoveryServer()` returns `{ name, port }` for the host to advertise. Neither core nor the RN module contains any mDNS, BLE, or SSID-reading code today.
- On Android the RN module already runs a foreground service (`:ComapeoCore`, `dataSync` type) hosting the Node runtime — the natural home for BLE scanning/advertising. On iOS there is no background execution: Node is suspended when backgrounded, which shapes the iOS design (§9.3).
- The module's Expo config plugin (`app.plugin.js`) is the single injection point for platform permissions and Info.plist/Manifest entries.
- Platform facts that shape the design: a BLE legacy advertisement is 31 bytes; Android can advertise manufacturer data and offers hardware scan filters (matching works with the screen off); iOS can neither advertise manufacturer data nor meaningfully run BLE in the background, but can read manufacturer data in others' advertisements while foregrounded.

## 4. Terminology

| Term                 | Meaning                                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| `S_P`                | The member-only project secret, defined in RFC 0001 §6.3. Every hint below derives from it               |
| epoch                | A floored UTC period (default 24 h) on which all hints rotate; devices agree on it without communicating |
| project hash         | `HMAC(S_P, epoch)` truncated to 2 bytes — "a member of P" for the current epoch only                     |
| state hash           | 4-byte epoch-salted digest of the project's sync state (§7)                                              |
| network token        | `HMAC(SSID/BSSID, epoch)` truncated to 2 bytes — a same-network equality token (§11)                     |
| advertisement / scan | BLE legacy advertising PDU (31 bytes) / BLE scanning, hardware-filtered on Android                       |

## 5. Overview (guide-level)

A phone with CoMapeo running (foregrounded, or backgrounded on Android) broadcasts a small BLE beacon and registers an mDNS service. Both carry the same rotating payload: this epoch's project hash, a hash of the device's sync state, a token identifying (only by equality) which WiFi network it is on, and its address. A nearby co-member's device — screen off, different network, no network — hears the beacon, matches the project hash against its own projects for the previous/current/next epoch, compares the state hash ("do they have something I don't?") and the network token ("can I reach them?"). If reachable and worth it, it dials the address and RFC 0001 takes over; if on a different network, the app can tell the user *"nearby, but on a different WiFi network"* instead of failing silently. A bystander's scanner sees only values that change daily and identify nothing. An iPhone can't broadcast any of this, so it scans instead, and when it sees a CoMapeo beacon it connects to that device over GATT, reads the full payload, and writes its own — introducing itself so either side can dial.

## 6. Architecture and ownership

All discovery moves into `@comapeo/core-react-native`; the host app keeps only UX (surfacing peers, the different-network prompt, invite screens). The split follows the native-thin principle:

- **Native (Kotlin/Swift):** start/stop advertising with a given byte payload; start/stop scanning with a hardware filter, delivering `(payload bytes, RSSI, address)` events; host the GATT service (Android) and perform GATT client operations (iOS); NSD/Bonjour register-and-browse primitives; read the current SSID/BSSID where permitted.
- **Node/JS:** payload encode/decode, epoch and hash computation, match logic, the multi-project rotation schedule, network-match comparison, dial decisions and rate limiting, and feeding `connectLocalPeer({ address, port })` in the core backend.

Permissions are injected via `app.plugin.js`: Android `BLUETOOTH_ADVERTISE` / `BLUETOOTH_SCAN` (`neverForLocation`) / `BLUETOOTH_CONNECT`, plus `NEARBY_WIFI_DEVICES` or location for the network token; iOS `NSBluetoothAlwaysUsageDescription` and Bonjour service entries. On Android the existing `:ComapeoCore` foreground service hosts scanning/advertising (a `connectedDevice` foreground-service type may be needed alongside `dataSync`). On iOS everything is foreground-only (§9.3).

## 7. The discovery payload

Per project, the payload carries — all rotating or non-identifying:

- **Project hash** (2 bytes): `HMAC(S_P, epoch)` truncated. An observer cannot use it as a stable identifier or confirm membership of a known project beyond the current epoch. It derives from the project secret `S_P` — a domain-separated, one-way derivative of the project key, absent from exports (RFC 0001 §6.3; see §17.6 for the raw-key derivation this replaced).
- **State hash** (4 bytes): lets a scanner see "our states differ, worth connecting" from a passive read. Computed as `HMAC(S_P, epoch ‖ digest)` truncated, where `digest` hashes the sorted `(coreId, length)` pairs of the project's document namespaces — `auth`, `config`, `data`, `blobIndex`, deliberately **excluding `blob`**, because blob download policy is device-dependent (previews-only vs full), so fully-synced devices legitimately hold different blob sets and would show a permanent false "differs". Equal hashes ⇒ same document haves; the epoch salt stops the slowly-changing digest becoming a cross-day fingerprint. Recomputed debounced on writes; a change triggers re-advertisement. (Earlier explicit volume fields were dropped as slow-moving fingerprints — §17.5.)
- **Network token** (2 bytes): §11.
- **Flags** (1 byte): invite mode, reserved bits (RFC 0005 §7 allocates the leader and slots-free bits).

There is no stable device identifier anywhere in the payload, and no membership bloom filter in any broadcast (§17.1).

## 8. Epochs and overlap

The epoch is a floored UTC period, so two devices agree on it without communicating — which matters because field devices have unreliable clocks. The period trades unlinkability against how badly clock skew breaks recognition:

| Period | Unlinkability | Skew tolerance (with overlap)            | Verdict                                   |
| ------ | ------------- | ---------------------------------------- | ----------------------------------------- |
| 1 h    | Excellent     | ~1 h — a device off >1 h is invisible    | Self-defeating                            |
| 6–12 h | Good/Moderate | 6–12 h                                   | Viable if tighter unlinkability is wanted |
| 24 h   | Modest        | ~24 h; trivially simple ("today's date") | **Recommended default**                   |

Overlap is necessary — but only on the scanning side, where it is free. A device advertises one epoch's hash but accepts the previous, current, and next epoch when scanning (a few extra cached HMACs). Without this, every epoch boundary and any clock skew silently drops peers — exactly the unreliability this design is meant to fix. Scan-side acceptance leaks nothing and costs no bytes. The connection layer has no epoch dependency (RFC 0001 rejected the epoch-coupled handshake — RFC 0001 §14.1), so a mismatched epoch can only delay discovery, never break a connection. The DHT topic epoch (RFC 0004 §7) reuses this same epoch so there is one concept everywhere.

## 9. Transports

### 9.1 BLE (Android advertises, everyone scans)

The advertisement carries the payload in manufacturer data (§10); Android hardware scan filters match on the company ID + magic bytes, so scanning works with the screen off. A device commonly belongs to 2–3 projects (more than 10 is rare), and the advertisement holds one project's hashes at a time, so a multi-project device rotates through its projects with a weighted round-robin: the foreground project (open on screen, or most recently synced) gets weight *w* (e.g. 3), background projects weight 1, spread by a deficit round-robin:

```
active, active, P2, active, active, P3, active, active, P4, …
```

With no foreground project the weights flatten; `w = 1` is flat rotation. This scales because finding one shared project is enough — the connection then authenticates and replicates every shared project (RFC 0001 §7.3). Expected time to first contact grows with the advertiser's project count and shrinks with the number of shared projects; the weighting keeps "sync the project I'm looking at" near-instant.

### 9.2 mDNS

The same rotating hints ride the service's TXT records. TXT is roomier than a BLE advertisement, so it can carry hashes for several projects at once, the network token, and the version tag — a browser matches and dials directly, and the multi-project rotation of §9.1 is unnecessary here. Advertising several hashes at once makes the *set* a within-day fingerprint of the device's memberships to a LAN observer; whether to advertise one (rotating, like BLE) or many is a per-deployment trade (§19.3). A device that advertises no hints at all still works: peers connect anonymously and match in-channel (RFC 0001 §7.3), at the cost of blind dials.

Coexistence with the legacy `_comapeo._tcp` identifier, and when the module stops advertising it, is §13.

### 9.3 iOS: scan-only, introduce over GATT

iOS cannot advertise manufacturer data at all, cannot meaningfully run BLE in the background, and only needs to work in the foreground. iOS is therefore a silent participant:

- **iOS scans** for the Android manufacturer-data beacon (iOS can read manufacturer data in others' advertisements) and matches hashes exactly as an Android scanner does.
- **Android hosts a GATT service** (fixed 128-bit UUID — required to define a service, but never advertised; advertisements stay manufacturer-data-only). Characteristics: *Discovery payload* (read) — the same fields as the advertisement, with room for all projects' hashes at once (the §9.2 set-fingerprint trade applies to an active prober); *Introduction* (write) — a scanner pushes its own discovery payload plus its IP address and port.
- Having matched a beacon, the iOS device connects, optionally reads the full payload, and writes its introduction. The Android side then knows the iOS peer exists, what state it has, and where to dial — discovery information flows both ways even though only one side advertises. Either side may then initiate the TCP connection.
- Consequences, accepted: Android cannot discover an idle iOS device (the iOS user must have the app foregrounded so it scans and introduces itself), and iOS↔iOS BLE discovery does not exist (mDNS on a shared network still covers it).
- Anyone can read the payload characteristic or write an introduction — the payload is the same information broadcast openly on Android, and introductions are unauthenticated hints that lead only to an anonymous connection (RFC 0001 §7.1); introduction writes are rate-limited per device.

## 10. BLE wire format and byte budget

Legacy advertising PDU, 31 bytes, manufacturer data only — no service UUID (a 128-bit UUID would spend 18 of the 31 bytes; Android hardware filters match the company ID + magic equally well):

```
Advertisement (≤31 bytes)
┌──────────────────────────────────────────┬───────┐
│ AD 1: Flags (BLE spec requirement)       │  3 B  │
│ AD 2: Manufacturer data header (len+type)│  2 B  │
│   Company ID (0xFFFF, unregistered)      │  2 B  │
│   Magic "CM"                             │  2 B  │
│   Version                                │  1 B  │
│   Project hash  HMAC(S_P, epoch)[0..2]   │  2 B  │
│   State hash    HMAC(S_P, epoch‖digest)[0..4] │ 4 B │
│   Flags (invite mode, reserved)          │  1 B  │
│   Network token HMAC(ssid, epoch)[0..2]  │  2 B  │
│   IPv4 address + TCP port                │  6 B  │
├──────────────────────────────────────────┼───────┤
│ Used                                     │ 25 B  │
└──────────────────────────────────────────┴───────┘
6 bytes spare. Scan response (a further 31 B) is reserved for future
fields (credentials deliberately do not ride it — RFC 0005 §15.4–15.5).
```

There is deliberately no short peer ID or other per-device value anywhere in the advertisement or scan response — a stable identifier would contradict the no-stable-identifier rule (§17.6); dedup uses the dial address before authentication and the connection key after (RFC 0001 §7.6). Company ID `0xFFFF` is the unregistered value; the "CM" magic disambiguates, and registering a SIG company ID later is a two-byte change.

## 11. Network-match detection

BLE finds a peer regardless of network, which surfaces a case not possible on mDNS: a co-member in Bluetooth range but on a different WiFi network, or on none. Today those devices cannot sync, and the app gives no signal about why.

- The payload carries the 2-byte epoch-salted network token. It is an equality token, not the network name: same network → same 2 bytes, rotating with the epoch. The SSID is not directly recoverable, though SSIDs are low-entropy, so an observer can confirm a guessed network by computing its token — accepted, because SSIDs are broadcast in the clear at the WiFi layer anyway.
- Same token → connect over TCP as usual (BLE was just the finder). Different token → surface the peer as *"nearby, but on a different WiFi network"* instead of silently failing. What the app does with that signal (join-a-network prompt, hotspot flow) is RFC 0005's territory; this RFC contributes the detection.
- Reading the network identifier is permission-gated (Android `NEARBY_WIFI_DEVICES` on API 33+, location below; iOS `NEHotspotNetwork` entitlement). Where unavailable, the token is omitted and a peer treats network match as unknown — today's behaviour, never worse.

## 12. From discovery to connection

Discovery ends by yielding an address: mDNS resolution provides it, the BLE advertisement carries IPv4 + port directly, and an iOS introduction carries it in the GATT write. Discovered candidates are deduplicated by dial address before any connection exists — a peer found over BLE and mDNS collapses to one candidate, and the connection layer's per-address dial backoff absorbs races (RFC 0001 §7.5–7.6). The address is deliberately the only cross-transport correlator at this layer: BLE MACs are randomised, and adding a session identifier to broadcasts would reintroduce a trackable token. Exposing an address is low-risk — a stranger who dials gets only an anonymous channel that authenticates to nothing and times out. The residual concern is a forged advertisement naming a third party's address so that many devices dial it; the global outbound dial rate limit bounds it. Making the forgery attractive to co-members requires a valid current project hash — held by members and ex-members, but also replayable within the epoch by anyone who has observed a beacon.

## 13. Compatibility and migration

- **Service identifiers.** During the migration window the module advertises the new service identifier (with TXT hints) *alongside* the legacy `_comapeo._tcp` ([mDNS discovery reference](../spec/mdns-discovery.md)), and browses both. It stops advertising the legacy identifier when the device's listener switches to the new handshake — the flip is tied to the handshake change, and its security rationale is RFC 0001 §10.1; the [rollout plan](../rollout.md) sequences it. Browsing the legacy identifier continues until legacy retirement, so a new device can still find and dial legacy co-members (RFC 0001 §10.2).
- **Old app versions** keep running their own in-app mDNS discovery against the legacy identifier and are unaffected until the flip; after it they can no longer discover updated devices, and every legacy↔new contact is initiated by the new device (RFC 0001 §10.1).
- **BLE is purely additive**: legacy devices do not scan for the beacon, so it is invisible to them and changes nothing for them.
- **Payload evolution**: the advertisement carries a version byte (§10) and the TXT records a version tag; hints are advisory, so a device that receives hints it cannot parse (or none at all) falls back to anonymous connect-and-match (RFC 0001 §7.3).

## 14. Cross-repo impact

- **`comapeo-core-react-native`** gains the entire discovery layer: the native advertise/scan/GATT and NSD/Bonjour primitives, the JS protocol logic, and the permission entries in `app.plugin.js` (§6). Nearly all new code lands here.
- **`comapeo-core`**: no structural change — discovery feeds the existing `connectLocalPeer({ address, port })`. The hint derivations consume the project secret `S_P`, whose derivation lands with RFC 0001, and the state hash needs core to expose per-namespace `(coreId, length)` digests.
- **`comapeo-mobile`** deletes its NSD/Bonjour discovery code and keeps only UX: surfacing peers, the different-network prompt (§11), and invite screens. Ships after the RN-module release it depends on.

Order: RFC 0001's `S_P` derivation must exist in core before hint generation can land; the rest is self-contained in the RN module and — because the legacy identifier keeps being advertised until the handshake flip — needs no coordinated release ([rollout plan](../rollout.md)).

## 15. Security considerations

RFC 0001 §12 is the shared threat model; discovery-specific notes:

- **Passive bystander (radio or LAN):** sees that a CoMapeo device is present (accepted by design) and values that rotate every epoch: project hash, state hash, network token. Nothing is derivable from exported data; BLE MAC randomisation covers the radio layer beneath. The one value that outlives an epoch is the advertised IP:port, which is stable for as long as the device stays on one network — it changes with the network, like RFC 0001 §6.4's session key, and is the accepted cost of being dialable.
- **Within-epoch linkage:** during one epoch, the (project hash, state hash) pair does identify "the same project member set" to a repeat observer — bounded by the epoch length, which is the tunable (§8).
- **Ex-members** hold `S_P` forever and can compute every epoch's hashes: they can recognise "a member of project P is nearby" indefinitely, but never *which* member — the broadcast contains no device identifier. See RFC 0001 §12.1 for the full ex-member analysis.
- **Forged advertisements:** §12. **GATT probing:** §9.3's characteristics expose only what Android broadcasts anyway; the multi-project read is the same set-fingerprint trade as multi-hash TXT (§19.3).

## 16. Drawbacks

- **Battery and radio cost:** continuous advertising plus duty-cycled scanning plus a GATT server is new always-on radio work on budget hardware; §19.5 gates the design on measured behaviour.
- **iOS is a second-class participant:** foreground-only, undiscoverable when idle, no iOS↔iOS BLE. Accepted for an Android-dominated fleet, but it is a real asymmetry.
- **The 31-byte budget is unforgiving:** one project per beacon (hence the rotation and its latency for many-project devices), 2-byte hashes with occasional false positives (harmless — the connection simply fails to authenticate), and no room for future fields without the scan response.
- **Epoch rotation is a blunt privacy lever:** within an epoch, hints are linkable; shortening the epoch trades discovery reliability for unlinkability (§8).

## 17. Rationale and alternatives

1. **No bloom filter in broadcasts.** A bloom over the project set is a stable multi-bit fingerprint of exactly what must not leak, and is more identifying than one rotating hash. (In-channel matching made even the encrypted-channel bloom unnecessary — RFC 0001 §14.4.)
2. **Manufacturer data, no service UUID.** A 128-bit UUID costs 18 of 31 bytes and buys nothing on Android (hardware filters match manufacturer data equally well). The cost is iOS discoverability — addressed by the GATT introduction model (§9.3) rather than by spending the bytes.
3. **Rotation vs several hashes per beacon.** BLE cannot fit several project hashes; mDNS TXT can, trading within-day set-fingerprinting for latency (§19.3). The weighted rotation keeps the common case (sync the active project) fast without that trade.
4. **Silent iOS vs foreground UUID advertising.** iOS *could* advertise the GATT service UUID while foregrounded, making it discoverable by Android and other iOS devices. Chosen instead: fully silent iOS with push-introduction — less iOS surface, at the cost of Android never initiating discovery of an iOS peer.
5. **Dropping the volume fields.** Earlier iterations of this design carried explicit sync-volume fields (a sync counter and a raw total-block count), which earned their bytes when there was no "differs" signal; the state hash answers the only question the beacon needs to, and a precise count was itself a slow-moving fingerprint to mitigate.
6. **Earlier identifying fields, dropped.** Earlier iterations also derived the daily project hash from the project *key* (`HMAC(project_key, day)`) and carried a stable 4-byte "short peer ID" in the scan response for deduplication. Both are gone: the hash now derives from `S_P`, the single, rotatable root of the broadcast tree (RFC 0001 §6.3) — still underivable from anything in an export, since the project key appears in none — and no stable device identifier appears anywhere — dedup uses the dial address before authentication and the connection key after (RFC 0001 §7.6).

## 18. Prior art

- **PrivateDrop (Heinrich et al., USENIX Security 2021):** AirDrop's BLE hash-of-identifier beacons proved reversible by brute force; the lesson — broadcast hints must derive from high-entropy secrets, not identities — is why every field here descends from `S_P`.
- **BLE resolvable private addresses:** modern Android/iOS already randomise the advertising MAC; this design layers rotating content on top of a rotating link layer rather than undoing it with a stable payload.
- **DNS-SD/mDNS TXT conventions** for capability hints, and Apple Continuity-fingerprinting research as the cautionary tale for what static advertisement content enables.

## 19. Unresolved questions

1. **State-hash definition:** confirm the namespace set (`auth`, `config`, `data`, `blobIndex`; `blob` excluded) yields "equal ⟺ nothing to sync" in practice, including partial-download edge cases; set the recompute debounce and re-advertise cadence.
2. **GATT service spec:** characteristic UUIDs and formats; introduction payload; rate limiting; behaviour when many scanners connect at once (Android GATT connection limits).
3. **mDNS TXT policy:** one project hash (rotating) vs several at once (within-day set fingerprint): global default or per-deployment toggle.
4. **Network token derivation:** SSID (per-network) vs BSSID (per-AP) equality granularity; exact 2-byte derivation — including whether to key it by `S_P` (e.g. `HMAC(S_P, epoch ‖ ssid)`), which would stop bystanders confirming SSID guesses (§11) at the cost of one token per project instead of one per device; per-platform permission story and clean degradation.
5. **On-device validation:** advertisement packing, hardware scan filters, concurrent advertise+scan+GATT, and battery on representative budget devices (Xiaomi/MIUI, MediaTek) — the gating risk for this layer.

## 20. Future possibilities

- **NFC tap-to-connect** as an additional introduction transport (little support on budget and mid-range devices).
- **Opportunistic WiFi Aware** on capable hardware, as an optimisation - never depended on (hardware support is limited on budget devices).
