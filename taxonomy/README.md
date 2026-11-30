# Taxonomy — governance provider vocabulary

The **governance taxonomy** is the versioned, immutable, content-addressed vocabulary the
platform accepts from the `governance` provider. Until a version is published here and pinned
in `conxius-platform`'s `provider-taxonomy.lock.json`, every governance manifest fails closed
(by design).

## A version declares (minimum contents)

| Field | Meaning |
| --- | --- |
| `schemaVersion` | `conxian.governance-taxonomy.v1` |
| `provider` | `{ id: "governance", repository: "Conxian/governance-provider" }` |
| `taxonomyVersion` | `MAJOR.MINOR` (see revision rule) |
| `taxonomyDigest` | `sha256:<64hex>` of the canonical payload (content-address) |
| `sourceCommit` | the git commit this version was cut from |
| `visibility` | `public` (required for production-support) or `private` (capped at `known`) |
| `capabilities` | capability ids + `operationClasses` (`observe` / `write` only — never `settle`) |
| `evidenceDimensions` | the five evidence dimensions |
| `anchorFamilies` | `stacks-burn` (≥1 conf, routine) and `bitcoin-l1` (≥6 conf, binding) |
| `signatureAlgorithms` | `ed25519`, `secp256k1` (BIP-340 Schnorr scheduled) |
| `revisionRule` | additive → minor; breaking → major |
| `published` | `true` only when pinned by the platform |

## Revision rule

- **Additive** changes (new capability, new evidence dimension, new algorithm) → **minor** bump.
- **Breaking** changes (removed/renamed capability, changed anchor family, changed operation
  class) → **major** bump; the old version stays accepted for a **90-day** deprecation window.
- Versions are **immutable** — a published `taxonomyDigest` is never edited in place.

## Publishing

1. Cut a version in this repository (a JSON under `taxonomy/`).
2. Compute the canonical `taxonomyDigest`.
3. The platform pins `{ taxonomyVersion, taxonomyDigest, sourceCommit }` in
   `provider-taxonomy.lock.json` — only then does it accept the version.
4. The **producer publishes; the consumer pins.** This repository never edits the platform lock
   and the platform never defines the vocabulary.

## Current state

No version is published yet. Publishing is blocked on
[`conxius-platform#1167`](https://github.com/Conxian/conxius-platform/issues/1167), which must
name the founding franchise before a binding (production-supported) taxonomy is legitimate.
