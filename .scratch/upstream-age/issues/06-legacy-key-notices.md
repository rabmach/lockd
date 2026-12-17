# 06: Legacy-key notices

**What to build:** lockd keeps existing **legacy keys** and their files working, never re-encrypts or replaces anything automatically, and never scans the filesystem for `.age` files. It notifies the user with what the key is, why post-quantum matters, and the imperative to replace/re-encrypt: when `--check-age`/the update offer involves upstream age 1.4.0+, and once when a passphrase-locked lockd identity is first unlocked and found to be a legacy key (remembered in state so it fires once per key). Provide a reusable plaintext-key inspection helper for the installer (configured identity if plaintext plus standard age/sops/rage key locations, checking for the post-quantum secret-key prefix).

**Blocked by:** 03 — On-demand update check (`lockd --check-age`)

**Status:** ready-for-agent

- [x] existing legacy keys and files still decrypt; nothing is auto-re-encrypted or replaced
- [x] `--check-age`/update-offer context surfaces the legacy-key explanation when age 1.4.0+ is relevant
- [x] first unlock of an encrypted legacy lockd identity shows the notice once and records it; subsequent runs stay quiet
- [x] plaintext key inspection helper detects legacy vs post-quantum keys without printing secret material
- [x] no filesystem-wide `.age` scan occurs
- [x] extended `lockd --selftest` covers plaintext legacy/PQ detection, once-only encrypted notice, and quiet subsequent runs

## Comments

- 2026-12-17: implemented in `lockd` (working tree, uncommitted). Added `key_file_kind`, known-path plaintext inspector and `--check-legacy-keys` (configured identity + standard age/sops/rage spots only; reports legacy/post-quantum without secret material; exit 10 legacy, 0 none/PQ). Encrypted identities now derive a public-key fingerprint after unlock and record it in `~/.local/state/lockd/legacy-key-noticed`; first unlock prints the what/why/imperative notice to stderr and sends a desktop notification, later unlocks stay quiet. Legacy keys/files are never replaced or auto-re-encrypted. `--check-age` and the update offer include the legacy-key explanation whenever latest upstream is ≥1.4.0. Selftest covers plaintext legacy/PQ detection, no secret leakage/no stray scan, real legacy-key file decryption with unchanged encrypted identity, once-only notice and quiet second run, and 1.4.0 check/offer context. Passes.
