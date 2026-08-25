# RFC 0003: Per-Project Device Identity

- **Status:** Draft (exploratory — needs a product decision before design work proceeds)

- **Scope:** the deviceId used inside project records, attribution, and exports

- **Affected repos:** to be determined — at minimum `comapeo-schema`, `comapeo-core`, `comapeo-cloud`, and export/report tooling

- **Tracking issues:** none yet — filled in after acceptance, one per affected repo

- **Related:** [RFC 0001 (private connections)](0001-private-connections.md) — this RFC extends its key model and depends on its terminology

## 1. Summary

RFC 0001 keeps the identity key off every wire, but the deviceId inside project data — role records, coreOwnership, attribution, member lists, and therefore **exports** — is still the identity public key, and it is the same value in every project. This RFC explores using the per-project connection key (`connKey_P`, RFC 0001 §6.2) as the deviceId within each project instead. This would close the possibility of devices being correlated between two projects and drop the need for the identity key being shared during invites. There is no way to migrate existing projects: this can only apply to new projects and forks. Also, the existing matching identity between projects could be a feature in some cases.

## 2. Motivation

### 2.1 Traceable identity not closed by RFC 0001

An adversary holding exports from two projects can correlate them today: the exported deviceId is globally stable, so "this named person's device is in both project A and project B" isn't hidden by the wire-level changes in RFC 0001. Per-project deviceIds make exports from different projects uncorrelatable by construction — extending RFC 0001's principle ("the same physical device is uncorrelatable between projects") from the wire to the data itself.

Secondary gains: the identity key need never cross any channel — RFC 0001 §8's one remaining exception (identity transmitted at invite acceptance) disappears, since the joiner's derived `connKey_P` *is* its membership identity; the ex-member residual shrinks (RFC 0001 §12.1 — stage-1 auth sync would expose per-project keys, not identity keys, so post-removal joiners' identities and cross-project membership stay hidden from ex-members and from seized devices); and the device record largely dissolves — it exists to map identity-deviceId ↔ connection key, and that mapping vanishes when they are the same value (only `protocolVersion` still needs a home). The dissolution is contingent on unifying the proof key and the deviceId, a choice with a real cost (§6, §7).

### 2.2 Goals

- Exports from different projects share no device identifier.
- The identity keypair is never transmitted, on any channel, for any purpose.
- No change to what a deviceId *does* inside one project (roles, ownership, attribution, names).

### 2.3 Non-goals

- Migrating existing projects in place (§5 explains why not).
- Changing RFC 0001's connection protocol — it works identically under either identity scheme.

## 3. Background: what deviceId does today

Within a project, `deviceId` (identity pubkey hex) is: the docId of role records; the target of coreOwnership mappings (writer core → device, signed with the identity key); the key for deviceInfo/name records; the peer identity for role enforcement; and the device identifier surfaced in reports and exports. It is identical across all of a device's projects. Both the identity keypair and `connKey_P` derive from the same root key, so their stability properties are identical: a reinstall loses both; rejoining the same project deterministically re-derives the same `connKey_P` (a re-invited ex-member reconnects to their history, as today).

## 4. Design sketch

- Within a project of the new era, `deviceId = connKey_P` (hex). Role docs, coreOwnership, deviceInfo, attribution, and exports all use it. CoreOwnership proofs are signed with the connection keypair (a root-derived ed25519 signing keypair — same machinery as today).
- Each project carries an **era marker** (set at creation, immutable): identity-era or connection-key-era. All deviceId consumers branch on it.
- **No extra invite round trip.** `connKey_P` derives from the root key with context `("conn", projectInviteId)` (RFC 0001 §4) — a one-way, per-project-stable value the joiner already holds from the `Invite` message, before acceptance. The joiner derives `connKey_P` on accept and sends it with the acceptance; the invitor writes the role record and answers with `ProjectJoinDetails`. No orphan state beyond the crash-recovery handling any invite flow needs (§7 for the derivation-context trade-off).
- The RFC 0001 §7.3 device proof authenticates the project identity directly — the proof key *is* the deviceId, no record lookup indirection.
- The identity keypair remains for: legacy interop (RFC 0001 §10.2's probe), identity-era projects, and any future account-level features. In a fleet of only connection-key-era projects it is no longer needed.

## 5. Migration: new projects and forks only

Role, coreOwnership, and attribution records are signed, append-only documents keyed by identity-deviceId — history cannot be rewritten. An in-place alias ("`connKey_P` is the same device as identity X", dual-signed) was considered and rejected: it keeps the identity key in the project DB and in exports of old data, forfeiting the main gain for that project while adding dual-ID complexity everywhere.

The workable shape: **new projects and forks adopt the connection-key era; existing projects keep the identity era until forked.** This dovetails with RFC 0001 §12.1's fork-to-evict story — forking is already the complete-eviction mechanism, and it becomes the identity-migration channel too. The cost is that two ID schemes coexist in the codebase indefinitely.

## 6. Drawbacks

- **Unifying the proof key and the deviceId spends RFC 0001's leak containment.** Under RFC 0001, a party holding a leaked project key but no encryption keys harvests only unresolvable pseudonyms from `device_auth` (RFC 0001 §6.2). When the proof key _is_ the exported deviceId, the value disclosed to every stage-1 peer is the identifier printed in exports: a leaked project key for P plus an export of P — and exports are designed to circulate — joins connection observations (who was online, when, from what IP) to export attribution within that project. The cross-project pivot stays closed (each project's key differs), but an ex-member likewise harvests export-joinable identifiers of post-removal joiners live from connections. §7's separate-proof-key variant avoids this at the cost of keeping the device record.
- **Wanted correlation is lost along with unwanted.** A coordinator managing several projects can no longer see that one device is in two of them; support loses "which device is this" across projects; any export tooling relying on stable device IDs across projects breaks. Telemetry needs an app-level identifier decoupled from project protocol.
- **Permanent era split:** every deviceId consumer carries both branches; test surface doubles for identity-sensitive paths.
- **Ecosystem audit:** server peers (comapeo-cloud) get per-project IDs; every `docId !== this.#deviceId` check becomes per-project; downstream report/ICCA workflows must be surveyed for stable-ID assumptions.

## 7. Rationale and alternatives

- **In-place migration via alias records — rejected** (§5).
- **Derivation context: `projectInviteId`, not the project key or `projectPublicId`.** The context only needs to be one-way, unique, and stable per project — `connKey_P`'s security comes from the root key. `projectInviteId` is all three and is already in the pre-acceptance `Invite` message, which is what removes the invite round trip (§4); `projectPublicId` would work but is not in the invite today and would disclose a stable project identifier to candidates who decline. The accepted residual of a non-secret context: a party holding a device's root key *and* the `projectInviteId` (derivable by any project-key holder; also held by anyone ever sent an invite) *and* the project's records can re-derive `connKey_P` and confirm that device's membership and authorship — including involuntarily, from a seized device. This proves only true facts to an audience that already holds the project's records, grants no data access, no sync, and no ability to alter append-only history (membership is bounded by role records at fixed log positions), so it is accepted. Exports carry no project identifiers, so an export alone — even with a seized root key — does not enable the test.
- **Separate proof key and deviceId — the open variant.** Keep `connKey_P` as the connection proof key (as in RFC 0001), mint a second per-project keypair as the deviceId in records and exports, and keep the device record as the mapping between them, readable only under `encryptionKeys.auth`. This preserves RFC 0001's leak containment (§6): a project-key-only holder still resolves nothing, because the export identifier never appears in `device_auth`. Cost: the device record survives and each project carries two derived keypairs. Whether the simplification of unifying them is worth the containment is this RFC's main open trade (§8).
- **Identity key as the connection proof key, per-project deviceId in records only — rejected as dominated.** The proof key is disclosed to every stage-1 peer and must be resolvable to a member record by every verifier, so it lands in every project's synced auth namespace either way; making it the identity key reinstates a globally stable identifier in every record set and on every connection — re-opening the ex-member, seized-device, and cross-project correlations and violating both §2.2 goals — while saving nothing: the per-project deviceId must be a signing keypair regardless (it signs coreOwnership proofs), so the key count and the mapping record are unchanged.
- **Do nothing:** RFC 0001 alone still leaves export-level cross-project correlation. Acceptable if product decides coordinator-visible sameness matters more; that is precisely the open decision (§8).
- **App-level pseudonymous IDs in exports only** (keep identity-deviceId internally, translate at export time): closes the export channel without touching records or invites, but the translation table becomes a new secret to manage, exports lose verifiable linkage to synced data, and internal DBs on seized devices still correlate projects. A weaker but much cheaper variant worth weighing.

## 8. Unresolved questions

1. **Product:** is coordinator-visible cross-project sameness a feature to preserve or exactly the correlation to eliminate? Does export decorrelation justify a permanent era split?
2. Era marker representation and its interaction with RFC 0001's version floor; whether creation of new-era projects should itself be gated on a fleet capability.
3. Invite message changes: carrying `connKey_P` in the acceptance, crash recovery between acceptance and the role-record write, and interaction with invites over the internet.
4. Server/cloud support: per-project server identities, operational tooling.
5. Whether the export-translation variant (§7) is a better cost/benefit point.
6. **One key or two:** whether the proof key and the deviceId should be unified (§4) or separate (§7) — i.e. whether dissolving the device record is worth the within-project export join under a leaked project key (§6).
