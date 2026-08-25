# RFC NNNN: Title

- **Status:** Draft
- **Scope:** which layers or subsystems this touches (e.g. the `@comapeo/core` connection layer; the mobile app's discovery module)
- **Affected repos:** the repos that change (e.g. `comapeo-core`, `comapeo-core-react-native`, `comapeo-mobile`)
- **Tracking issues:** none yet — filled in after acceptance, one per affected repo
- **Related:** links to related RFCs, rollout plans, and issues — or "none"

## 1. Summary

One paragraph. What changes, and what the world looks like after. A reader should be able to stop here and know whether the RFC concerns them.

## 2. Motivation

Why are we doing this? What problem does it solve, and who has the problem? What happens if we do nothing? Where possible, ground this in a concrete case: A partner workflow; a bug; a limitation we've hit. Optionally break down into the problem, goals, and non-goals sub-sections.

## 3. Background

The current state of the relevant code, protocols, and data. Name the actual modules and packages involved.

## 4. Terminology and notation

Define every term of art and symbol used below, in a table if there are more than a few. Every later section should be readable with only this section as a glossary.

## 5. Overview (guide-level)

Explain the design as you would to a colleague who will _use_ it rather than implement it: the shape of the change, a walkthrough of the main scenarios, what is different in practice. No wire formats or byte layouts here.

## 6. Design (reference-level)

The precise design, in as many numbered sections as it needs — replace this heading with real ones (key model, wire format, state machine, schema changes, …). Concrete enough that two people implementing independently would interoperate. Include failure and edge cases, not just the happy path.

For protocol or wire-format changes, be explicit about the exact bytes, fields, and encoding (and their order); how versioning and negotiation work and how old and new peers interoperate; and failure and downgrade behaviour.

## 7. Compatibility and migration

How this coexists with what is already shipped. Version skew between peers, negotiation or feature detection, what happens for devices that never update, and how (if ever) the old path is retired. If the change has no compatibility surface, say so explicitly and why.

## 8. Cross-repo impact

For each affected repo, sketch what changes there and in what order. Note dependencies between repos — for example, a core change that must ship and release before the react-native binding or the app can adopt it — and flag anything that requires a coordinated release.

## 9. Security considerations

Threat model: what an attacker can see, do, or learn — before and after. Cover both what the design defends against and what it deliberately does not. For anything touching keys, identity, discovery, sync, storage, or the wire, this section is not optional; for everything else, state briefly why it doesn't apply.

## 10. Drawbacks

The honest costs: complexity, performance, battery, migration burden, foreclosed options.

## 11. Rationale and alternatives

Why this design and not the others. For each serious alternative: what it was, why it lost.

## 12. Prior art

How other projects solve this problem, and what we took or rejected from them.

## 13. Unresolved questions

What must be settled before acceptance, what can be settled during implementation, and what is explicitly deferred to future RFCs.

## 14. Future possibilities

Natural extensions and follow-on work this design enables but does not include. Keep speculative; nothing here is a commitment.
