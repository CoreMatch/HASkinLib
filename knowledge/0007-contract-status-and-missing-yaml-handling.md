# 0007 — Contract status and missing-YAML handling

## Status

Accepted

## Context

MC-Contract is the source of truth for externally visible behavior
(`/home/lnb/Desktop/HA/MC-Contract/docs/api/README.md`: "OpenAPI is the
source for paths and response structures"). HASkinLib's external contract
is
`/home/lnb/Desktop/HA/MC-Contract/docs/api/openapi/haskinlib-business.yaml`
in MC-Contract.

## Decision

1. **Contract status:** `haskinlib-business.yaml` exists in MC-Contract and
   was *rebuilt from the current implementation*; this repo's README links
   to it.
2. **Handling while a contract file is missing** (policy for the future):
   - The implementation reference is the code plus the in-repo doc
     `docs/skinlib-api.md`, which is maintained alongside the code.
     MC-Contract archives hold the legacy docs.
   - Missing-contract gaps are fixed **in MC-Contract** (add/rebuild the
     OpenAPI file there). This knowledge base never invents external
     behavior to fill the gap, and the README/doc links are pointed at the
     contract only once the file exists.
   - When code and contract disagree, the contract wins for external
     behavior; the code is the thing that changes (or the contract is
     updated through MC-Contract's process if the code is intentional).

## Consequences

- The contract was generated from the implementation, so it describes
  current behavior by construction; future drift is detected by
  MC-Contract's check scripts, not by anything in this repo.
- `docs/skinlib-api.md` remains a *reference* (kept in sync with code), not
  the external contract; treat mismatches with MC-Contract as bugs in this
  doc.
- `GET /profile/textures` resolved (author decision 2026-11-12): the
  endpoint belongs in the contract. It is registered in
  `haskinlib-business.yaml` (1.1.0) with its real `data` envelope
  (`{uid, items[]}`) and `type` query parameter, and is covered by the
  bidirectional route-drift check plus the `TextureRecord` field-level
  comparison (`controllers/profile_controller.go::profileTextureItem`).
  The former "shelved" marker in `docs/skinlib-api.md` is removed.

## Evidence

- README contract link + "rebuilt from the current implementation" note:
  `README.md:L8-L10 @ 9db59b9`; the slimmed README keeps one contract link at
  `README.md:L24-L24 fp=00862746`.
- "OpenAPI is the source for paths and response structures": repo
  MC-Contract, `/home/lnb/Desktop/HA/MC-Contract/docs/api/README.md`
  (Unified Constraints section).
- In-repo synced reference doc: `docs/skinlib-api.md` (endpoint list at
  `docs/skinlib-api.md:L3-L10 fp=ddcbadfe ~ 当前版本已开放以下接口：`); legacy docs archived under MC-Contract
  `/home/lnb/Desktop/HA/hrpauth/HASkinLib/knowledge/archive` (referenced
  from `README.md:L14-L14 @ 9db59b9` (dropped by the `00ed033` README rewrite).
