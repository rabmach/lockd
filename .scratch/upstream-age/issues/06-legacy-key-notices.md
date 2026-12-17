# 06: Legacy-key notices

**What to build:** lockd keeps existing **legacy keys** and their files working, never re-encrypts or replaces anything automatically, and never scans the filesystem for `.age` files. It notifies the user with what the key is, why post-quantum matters, and the imperative to replace/re-encrypt: when `--check-age`/the update offer involves upstream age 1.4.0+, and once when a passphrase-locked lockd identity is first unlocked and found to be a legacy key (remembered in state so it fires once per key). Provide a reusable plaintext-key inspection helper for the installer (configured identity if plaintext plus standard age/sops/rage key locations, checking for the post-quantum secret-key prefix).

**Blocked by:** 03 — On-demand update check (`lockd --check-age`)

**Status:** ready-for-agent

- [ ] existing legacy keys and files still decrypt; nothing is auto-re-encrypted or replaced
- [ ] `--check-age`/update-offer context surfaces the legacy-key explanation when age 1.4.0+ is relevant
- [ ] first unlock of an encrypted legacy lockd identity shows the notice once and records it; subsequent runs stay quiet
- [ ] plaintext key inspection helper detects legacy vs post-quantum keys without printing secret material
- [ ] no filesystem-wide `.age` scan occurs
- [ ] extended `lockd --selftest` covers plaintext legacy/PQ detection, once-only encrypted notice, and quiet subsequent runs
