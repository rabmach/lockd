# 04: Apply update (`lockd --update-age`)

**What to build:** `lockd --update-age` fetches the latest **upstream age** release asset matching the platform, verifies its SHA-256 against the digest reported for that asset, extracts only the three binaries plus license into a new versioned **managed age** directory, sanity-checks the reported version matches the release tag and runs a roundtrip, then atomically switches the `current` pointer under a lock. On success it retains the previous two managed versions; on any failure it leaves the active version untouched and reports why. Never uses sudo or touches system age.

**Blocked by:** 03 — On-demand update check (`lockd --check-age`)

**Status:** ready-for-agent

- [x] downloads the correct OS/architecture asset (or reports unsupported and keeps system age)
- [x] SHA-256 mismatch or missing digest fails closed without changing the active version
- [x] extracted directory contains `age`, `age-keygen`, `age-inspect`, and license; missing binaries fail closed
- [x] version-mismatch or roundtrip-failure sanity check prevents activation
- [x] successful update atomically switches `current`, keeps the previous two versions, and logs each step
- [x] concurrent checks/updates are serialized by a lock
- [x] extended `lockd --selftest` covers success, checksum mismatch, bad binary, atomic switch, retention, and lock contention with stubbed downloads and fixture binaries

## Comments

- 2026-12-17: implemented in `lockd` (working tree, uncommitted). Added `--update-age` with shared mkdir/pid lock (stale-pid recovery), release asset selection by OS/arch, nested-JSON asset parsing, SHA-256 digest fail-closed verification, extraction of the three binaries + LICENSE, version-match and fresh-key roundtrip sanity checks, staging-dir atomic activation via `current` symlink, and semver retention of active + previous two. Selftest covers success/retention, checksum mismatch, missing digest, missing binary, version mismatch, roundtrip failure, unsupported platform, and update/check lock contention. Passes.
