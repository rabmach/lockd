# 01: Effective age resolution, fallback, and update log

**What to build:** lockd resolves the **effective age** from its user-level **managed age** (versioned directories under `~/.local/share/lockd/age/<version>/bin/`, selected by a `current` symlink) and **system age** on `PATH`: the higher version wins, managed wins ties. If the managed copy is missing, not executable, fails its version check, or lacks `age-keygen`, lockd falls back to system age and logs why. All lockd age invocations use the effective age. Establish the update log under `~/.local/state/lockd/update.log` with timestamped entries, rotation above 1 MB into compressed timestamped archives, and retention of the newest 10 archives.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [x] lockd selects the higher-versioned of managed age and system age; managed wins on equal versions
- [x] broken managed age falls back to system age and records the reason in the update log
- [x] encrypt/decrypt, inspect, key generation, and selftest paths all use the effective age rather than whichever `age` happens to be first on `PATH`
- [x] update log appends timestamped actions, rotates past 1 MB to a gzipped archive, and prunes beyond 10 archives
- [x] extended `lockd --selftest` covers resolution, fallback, and log rotation using isolated temp dirs and fixture binaries

## Comments

- 2026-12-17: implemented in `lockd` (working tree, uncommitted). Added `log_msg`/`log_rotate`, `age_resolve`, and a diagnostic `--print-age` (origin, version, path) alongside `--print-backend`; all `age`/`age-keygen`/`age-inspect` call sites now use the resolved binaries. Extended `lockd --selftest` with isolated `HOME`/`TMPDIR` and fixture age wrappers; passes.
