# 10: Encrypted Desktop backup of one-off passphrase receipts

**What to build:** when `lockd --pass` generates a one-off passphrase and files it in the local receipt book, also create one dated `.age` receipt backup on the Desktop encrypted to the user's default lockd public key. The public key is non-secret and remembered in config at key birth/unlock/replacement so `--pass` never needs to unlock the private key or prompt for the user's passphrase. If no default key/public key exists yet, the one-off lock still succeeds and clearly says the Desktop backup was skipped until a normal lock creates the key. A failed Desktop write/encryption never fails the one-off lock; the receipt book remains authoritative. The backup file must contain only receipt lines (origin path + passphrase) and be decryptable with the default key via standard age/lockd tools.

**Blocked by:** 01 (key lifecycle), 08 (replacement public key)

**Status:** in-progress

- [x] default public key remembered in config at birth, unlock, and replacement
- [x] `lockd --pass` writes one dated Desktop `lockd-oneoff-*.age` encrypted to that public key
- [x] backup never contains plaintext passphrase; decrypts to the receipt lines with the default key
- [x] no default key yet: one-off still succeeds, receipt book intact, clear skip message, no Desktop file
- [x] backup failure never fails the one-off lock or wipes data
- [x] selftest proves encrypted backup content, no plaintext leak, decryptability, and no-key ordering case

## Comments

- 2026-12-17: opened from user idea: one-off passphrases are shown via notify-send and filed locally, but should also be backed up on Desktop encrypted under the user's key. Implementing test-first; ordering dependency is the default key's public key.
- 2026-12-17: implemented in `lockd` (working tree, uncommitted). Added non-secret `public_key` in config, remembered at key birth, identity unlock, and key replacement; `lockd --pass` now writes one dated `lockd-oneoff-YYYY-MM-DD-HHMMSS.age` on Desktop containing the new receipt lines, encrypted to that public key (`age -r`), 600, unique suffix on collision. No plaintext passphrase/path in ciphertext; decrypts with the default private key. No public key yet: one-off succeeds, receipt book intact, clear "Desktop receipt backup skipped" message, no Desktop file. No Desktop/unwritable/failed encryption: one-off still succeeds and says skipped; temp receipt file is shredded. Selftest proves public key remembered during normal run, backup decrypts to path+passphrase, no plaintext leak, no-key ordering, and no-Desktop failure tolerance. Both selftests pass. `~/bin/lockd` updated.
