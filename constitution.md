# Conxian Protocol Constitution (single-house)

**Status:** Draft — the recorded governance decision for the community handoff
(`conxius-platform#1167`). Published before any binding vote, per the ENS precedent.

## 1. Purpose

The Conxian protocol is owned by its community. Conxian-Labs owns the *infrastructure*
(control plane, routing, signing); the community owns the *protocol*. This constitution is the
written rules the community governs itself by. A DAO without a written constitution is a
multisig with extra steps.

## 2. Structure — single house

There is **one** governance body: the **Contributor House**.

- The platform's observed split — infrastructure *operators* vs protocol *contributors* — is
  **deferred**. If, and only if, membership grows large enough that a second constituency
  cannot be represented by the Contributor House (a split threshold of ~20–30 members), an
  **Operator Council** may be formed as a **veto body**, not a co-equal legislature (the
  Lido/ENS pattern).
- This mirrors the industry trend: the strongest, longest-lived DAOs (Maker, Uniswap, ENS,
  Lido) are single-house with a written constitution and one or two guarded councils. The
  canonical bicameral (Optimism) paused its Citizens' House in January 2026.

## 3. Franchise — proof of contribution, no token

- Membership is earned by **contribution**, not purchased by token weight.
- Contribution is evidenced by `claims` (contribution units) and `operators` (recognition)
  records, the Gitcoin-Passport-style "stamps" against sybil resistance.
- There is **no native governance token**, no airdrop, and no transferable membership value.
  This is the economic *and* legal basis for keeping securities exposure off the protocol.

## 4. Decision authority

- Binding decisions require a written proposal, an anchor (Bitcoin L1, ≥6 confirmations), and
  a verified actor signature.
- The community body votes; it **never** executes custody, keys, or asset control — proposal
  execution and asset control remain provider-owned.

## 5. Founding documents

- The founding documents live **here**, in the community repository, not in
  `conxian-business` (separating the company's records from the protocol's governance).
- The founding franchise (who the founding members are) is **deferred to `#1167`** — it is a
  human decision, not an engineering one.

## 6. Sequence

`constitution → franchise (claims/operators) → treasury transfer → binding votes`, in that
order. Until the treasury transfer happens, the house governs an empty treasury and its votes
are advisory, not binding.
