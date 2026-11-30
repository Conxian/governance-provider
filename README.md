# Conxian Governance Provider

The community-owned publisher of the **governance taxonomy** for the Conxian platform, and
the home of the protocol's **constitution** and founding records.

This repository is a **placeholder** created to resolve the platform's fail-closed taxonomy
lock (`conxius-platform` → `platform/provider-taxonomy.lock.json`), which previously named the
platform itself as the governance provider's publisher. It will be the source of truth for the
community governance handoff tracked in
[`conxius-platform#1167`](https://github.com/Conxian/conxius-platform/issues/1167).

## Status

| Item | State |
| --- | --- |
| Publisher identity | `governance` — this repository (placeholder) |
| Taxonomy version | none published yet — publishing is blocked on `#1167` (founding franchise) |
| Constitution | single-house draft — see [`constitution.md`](constitution.md) |
| Founding franchise | **deferred** to `#1167` (who the founding members are is a human decision) |

## What this repository owns

1. **Taxonomy** — the versioned, immutable, content-addressed vocabulary the platform accepts
   from the `governance` provider. A version declares capability ids + operation classes,
   evidence dimensions, anchor families + confirmation depth, signature algorithms, revision
   rule, and visibility. See [`taxonomy/`](taxonomy/).
2. **Constitution** — the written governance rules, published *before* any binding vote (ENS
   precedent). Single-house, proof-of-contribution, no token.
3. **Founding records** — contribution units (`claims`) and operator recognition (`operators`),
   the Gitcoin-Passport-style "stamps" for the franchise (deferred to `#1167`).

## Publishing model

**Producer publishes, consumer pins.** This repository publishes immutable versions; the
platform (`conxius-platform`) only *accepts* a version by pinning its exact `taxonomyDigest`
(`sha256:<64hex>`) and `sourceCommit`. No version is accepted while `acceptedTaxonomyVersions`
is empty in the platform lock.

## Not owned here

- The platform's contract or schemas (`conxius-platform`).
- Company business records (`conxian-business`).
- Any custody, keys, or proposal execution — proposal execution and asset control remain
  provider-owned, never platform-owned.
