# Carry legacy keys forward, notify instead of auto-migrating

age 1.4 warns that files encrypted with **legacy keys** could become retroactively decryptable sooner than expected, and defaults new keys to **post-quantum keys**. lockd keeps **legacy keys** and their files working, never re-encrypts or replaces anything automatically, and instead informs the user — what, why, and the imperative to re-key and re-encrypt — at install, at update-offer/`--check-age` time, and once when an encrypted identity is first unlocked. The notice is given once per key, not on every run.

## Considered Options

- **Auto-re-encrypt on upgrade**: rejected — data first; lockd never rewrites user files without consent.
- **Force key rotation**: rejected — breaks access to existing ciphertext and surprises users.
- **Silent carry-forward**: rejected — users must know why post-quantum keys matter in order to make an informed decision.
