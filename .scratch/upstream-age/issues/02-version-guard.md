# 02: Version guard for post-quantum operations and key generation

**What to build:** When the effective age is older than an operation's crypto requirement, lockd refuses with a plain-English, actionable message naming the requirement, the cause, and the repair path instead of letting old age emit raw errors or silently generating a **legacy key**. Using a **post-quantum key** identity or decrypting a file with a post-quantum recipient requires effective age ≥ 1.3; generating a new key requires effective age ≥ 1.4. Passphrase-encrypted flows remain allowed on older effective age.

**Blocked by:** 01 — Effective age resolution, fallback, and update log

**Status:** ready-for-agent

- [x] using a post-quantum identity or decrypting a post-quantum file on effective age < 1.3 fails with an actionable message pointing at updating/repairing age
- [x] generating a new key on effective age < 1.4 fails with an actionable message rather than silently creating a legacy key
- [x] passphrase encrypt/decrypt continues to work on an older fallback age
- [x] no automatic rollback occurs to a managed version too old for files made with the newer version
- [x] extended `lockd --selftest` covers the guards and allowed passphrase path with old-version fixture binaries

## Comments

- 2026-12-17: implemented in `lockd` (working tree, uncommitted). Added `age_require`, PQ file/identity detection, and guards in key generation, encrypt, and decrypt; `--selftest` now covers old-age refusals, passphrase compatibility, temp-identity cleanup on refusal, and no sibling managed-version switch. Passes.
