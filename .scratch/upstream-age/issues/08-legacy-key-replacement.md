# 08: Legacy-key replacement and explicit re-encryption

**What to build:** turn the legacy-key warning from a bare imperative into a calm, complete path. The notice must say nothing is wrong, existing files still work, and nothing changes automatically. Add `lockd --replace-legacy-key` to verify effective age ≥ 1.4, create and verify a new post-quantum identity, keep the old encrypted identity as a backup and decrypt-only fallback, and switch future encryptions to the new key. Add `lockd --reencrypt [files...]` to explicitly migrate `.age` files: decrypt with current/archived identities, re-encrypt to the new key, verify with the new key alone, then atomically replace; any failure leaves the original untouched. No filesystem-wide scan.

**Blocked by:** 06 — Legacy-key notices

**Status:** done

- [x] notice is calm and actionable: nothing is wrong, files still work, no automatic changes; names `lockd --replace-legacy-key` and `lockd --reencrypt`
- [x] `lockd --replace-legacy-key` requires effective age ≥ 1.4, refuses safely on older age, creates and verifies a new identity, keeps the old encrypted key archived as decrypt-only fallback, and keeps a user backup
- [x] existing files encrypted to the old key still decrypt through the archived fallback with the same passphrase
- [x] future encryptions use the new identity
- [x] `lockd --reencrypt` accepts explicit `.age` paths (or file picker), verifies before atomic replacement, leaves failures untouched, and never scans the filesystem
- [x] `lockd --selftest` covers calm/actionable notices, age-guard refusal, replacement, backup/fallback, old-file decrypt, new-key encryption, reencrypt success/failure and no residue

## Comments

- 2026-12-17: opened after end-user feedback: v1.1 legacy notice gave the imperative but no in-product way to perform it, leaving a regular user unsure how to proceed. Implementing test-first at the `lockd --selftest` CLI seam.
- 2026-12-17: implemented in `lockd` (working tree, uncommitted). Notices now lead with "nothing is wrong and nothing was changed", explain legacy/post-quantum calmly, and name `lockd --replace-legacy-key` + `lockd --reencrypt`. Added `--replace-legacy-key`: refuses below effective age 1.4 with update guidance, unlocks existing encrypted identity (or discovers a single legacy plaintext standard-spot key), creates/verifies a new identity, archives old encrypted key under `~/.config/lockd/legacy-identities/` as decrypt-only fallback, backs up old key to Desktop when possible, and switches future locks to the new key with the same passphrase. `unlock_identity` now unlocks archived identities with that passphrase and passes all `-i` identities to decryption, so old files still open automatically; external plaintext keys are referenced in place, never copied. Added `--reencrypt` (explicit paths or picker, no scan): decrypt with current/archived identities, encrypt to current key, verify with current key alone, preserve mode, atomically replace; failures leave original untouched and temp plaintext is shredded. Selftest covers calm/actionable notice + commands, 1.2.1 refusal guard, encrypted legacy replacement + Desktop backup + archive, old-key fallback decrypt, new-key encryption, reencrypt success/new-key-only verification/failure safety/no `.lockd-re.*` residue, and plaintext standard-spot replacement/reference fallback. Both `lockd --selftest` and `install.sh --selftest` pass. README and HOW-IT-WAS-BUILT updated.
- 2026-12-17: one-command flow polish after field feedback: `--replace-legacy-key` now updates managed age itself when effective age is below 1.4 and continues straight into replacement; if update fails (offline etc), it reports clearly and changes nothing. Selftest covers offline failure safety and auto-update→replace in one invocation. `~/bin/lockd` updated with this flow.
- 2026-12-17: failure notifications now include why + proposed remedy (and active-age reassurance) for update failures and check failures; selftest asserts both. `~/bin/lockd` updated again.
