# Spec: Bind lockd to upstream age with update checks

Status: ready-for-agent
Feature: upstream-age

## Problem Statement

lockd encrypts through whatever `age` the distribution provides, and that copy can lag far behind upstream. On Debian trixie, system `age` is 1.2.1 while upstream is 1.4.0 — a release that makes **post-quantum keys** the default and states that files encrypted with **legacy keys** may become retroactively decryptable. Users therefore cannot decrypt files or identities that use post-quantum keys, can unknowingly generate new **legacy keys**, and receive no notice that a security-relevant upstream release exists.

Simply swapping in an upstream copy is not enough: if that copy breaks and lockd silently falls back to an older **system age**, post-quantum operations fail with raw, confusing errors, or new keys are silently generated as legacy keys. Users need lockd to stay bound to **upstream age** safely, tell them what changed and why it matters, and let them decide when to update.

## Solution

lockd manages its own user-level **managed age** from upstream, uses the higher-versioned of **managed age** and **system age** as the **effective age**, and guards operations that need newer crypto instead of silently downgrading. It checks upstream twice a week in the background and on demand (`lockd --check-age`), shows a clear **update offer** dialog (what, why, and the choice to update now, snooze, or view details), and applies updates only after checksum verification and a sanity roundtrip, keeping recent versions for rollback. Existing **legacy keys** and files keep working; lockd informs the user — once, clearly, with an imperative where needed — when a legacy key should be replaced and its files re-encrypted. Installing lockd wires all of this up and tells the user what was installed and when the next check runs.

## User Stories

1. As a lockd user, I want lockd to use an upstream-published `age` that it manages at user level, so that I am not stuck on a stale distribution package.
2. As a lockd user, I want lockd to choose the higher version between its managed age and system age, so that a newer system copy is never ignored and an older managed copy never overrides a newer one.
3. As a lockd user, I want managed age to win when both copies are the same version, so that the backend choice is predictable.
4. As a lockd user, I want lockd to fall back to system age when managed age is missing, not executable, fails its version check, or lacks required companion binaries, so that encryption still works if upstream is broken.
5. As a lockd user, I want the chosen backend and version logged, so that I can tell which age actually ran.
6. As a lockd user, I want lockd to refuse operations that need newer crypto than the effective age provides — using or decrypting with a post-quantum key requires age ≥ 1.3, generating a new key requires age ≥ 1.4 — with a plain-English message and a repair command, so that I never get raw age errors or silently create legacy keys.
7. As a lockd user, I want passphrase-encrypted (`age -p`) flows to keep working on an older fallback age, so that offline and basic encryption still work.
8. As a lockd user, I want normal encrypt/decrypt runs never to touch the network, so that encryption stays fast, offline, and predictable.
9. As a lockd user, I want a twice-weekly (Monday and Thursday 09:00 local) update check, so that upstream releases are noticed quickly.
10. As a lockd user, I want an on-demand `lockd --check-age` that reports effective backend/version and latest upstream version, and offers the update when one exists, so that I can check whenever I want.
11. As a lockd user, I want `lockd --update-age` to fetch and install the latest upstream age immediately, so that I can update explicitly from the command line.
12. As a lockd user, I want an update offer dialog that states the installed version, latest version, release title, and a short "why it matters" excerpt from the upstream release notes, so that I can make an informed decision.
13. As a lockd user, I want the update offer to offer Update now, Not now, and Details, where Details opens the upstream release page, so that I can inspect before acting.
14. As a lockd user, I want "Not now" to snooze that specific release, so that I am not nagged every check for a version I already declined; a newer release may prompt again.
15. As a lockd user, I want a failed check (offline, upstream unreachable) to log the failure and notify me calmly through libnotify ("I couldn't check age updates — are you online?"), so that I know the check did not silently vanish without ambushing me with a modal dialog.
16. As a lockd user, I want update downloads verified against the SHA-256 digest GitHub reports for the release asset before anything is extracted or activated.
17. As a lockd user, I want a downloaded release sanity-checked (reported version matches the release tag, plus an encrypt/decrypt roundtrip) before it becomes the active managed age, so that a bad download or broken binary cannot replace a working one.
18. As a lockd user, I want updates applied atomically by switching a single active pointer, with the previous two managed versions kept for rollback, so that a failed or bad release never breaks my setup.
19. As a lockd user, I want update activation guarded by a lock so that cron and manual runs cannot collide.
20. As a lockd user, I want lockd to never use sudo and never touch the system `/usr/bin/age`, so that my distro installation stays intact.
21. As a lockd user, I want managed age to be a clean upstream extraction containing only `age`, `age-keygen`, `age-inspect`, and the upstream license, so that lockd stays lightweight.
22. As a lockd user, I want every update-related action (check start/result, dialog shown/answer, download, verification, activation, fallback, failure) logged to `~/.local/state/lockd/update.log`, so that I can diagnose what happened.
23. As a lockd user, I want logs capped at 1 MB, compressed into timestamped gzip archives under an archive subdirectory, keeping the last 10 archives, so that logging never grows without bound.
24. As a lockd user, I want the installer to offer (default yes) to fetch and install the latest managed age, so that a fresh install is bound to upstream like a proper application.
25. As a lockd user, I want the installer to add the twice-weekly cron entries (idempotently, preserving my existing crontab), so that background checks start automatically.
26. As a lockd user, I want the installer to run the legacy-key check and finish with a clear terminal summary plus one desktop notification stating the bound age version and next check time.
27. As a lockd user, I want re-running the installer to change nothing unexpectedly and never overwrite my config, identity, or cron entries silently, so that installs and upgrades are safe and idempotent.
28. As a lockd user with an existing plaintext age key at a known key location, I want the installer to detect a **legacy key** and tell me what it is, why it matters, and the imperative to replace it and re-encrypt files, so that I can act on it.
29. As a lockd user with a passphrase-locked lockd identity, I want lockd to detect a legacy key the first time I unlock it on a normal run and notify me once (remembered in state), so that the installer does not ask for my passphrase and I am not nagged forever.
30. As a lockd user, I want the legacy-key notice also shown when an update offer or `--check-age` reports age 1.4.0+ alongside offered update, so that the security reason for updating is tied to my own keys.
31. As a lockd user, I want lockd to carry existing legacy keys and their files forward — decrypting still works, nothing is re-encrypted or replaced automatically, and no filesystem-wide scan for `.age` files happens — so that my data and access are never surprised.
32. As a lockd user, I want uninstalling to remove lockd's cron entries while leaving managed age and logs intact, so that I keep my decryptor and history unless I delete them myself.
33. As a user on an unsupported OS/architecture, I want lockd to say managed age is not available for my platform and keep using system age, so that failure is clear and non-destructive.

## Implementation Decisions

- **Backend resolution**: managed age lives under `~/.local/share/lockd/age/<version>/bin/` (binaries `age`, `age-keygen`, `age-inspect`) plus `LICENSE`; a `current` symlink selects the active managed version. Effective age = higher semver of managed age and system age on `PATH`, managed wins ties. Managed age counts as broken when missing/not executable, `age --version` fails, or `age-keygen` is missing; then system age is used and the switch is logged.
- **Version guard**: before invoking age, lockd checks whether the operation needs newer crypto. Using a post-quantum identity or decrypting a file with a post-quantum recipient requires effective age ≥ 1.3; generating a new key requires effective age ≥ 1.4. On shortfall, refuse with an actionable message naming the requirement, the reason (managed age broken/unavailable or too old), and the repair path (`lockd --update-age` / `lockd --check-age`). Passphrase `age -p` flows stay allowed on older effective age. Rollback keeps the previous two managed versions but is never automatic to a version too old for files created with the newer one.
- **Upstream source and verification**: query GitHub's latest release endpoint for `FiloSottile/age`; ignore prereleases; compare semantic versions. Select the release asset for OS/architecture (detect from `uname`; map to upstream assets for Linux amd64/arm64/arm, and Darwin/FreeBSD where lockd runs; if no asset exists, report unsupported and use system age). Download the release asset tarball and verify its SHA-256 against the release API's `digest` field; fail closed on mismatch or missing digest. Extract to a new versioned directory, require the three binaries, sanity-check `age --version` matches the tag and run an encrypt/decrypt roundtrip with a fresh test key before atomically switching `current`; retain previous two version directories. Use a lockfile so concurrent checks/updates cannot race.
- **CLI surface**: new flags `lockd --check-age` (synchronous check, report effective/system/managed versions and latest upstream; in GUI show the update offer if newer, in non-GUI print version line and update command) and `lockd --update-age` (fetch and install latest now, print what happened). Normal lockd runs perform no network activity.
- **Update offer**: rendered through lockd's existing dialog backend chain (yad → zenity → kdialog → tty); content: effective version/version origin, latest upstream version, release title, short excerpt from release notes, buttons Update now / Not now / Details; Details opens the release page. "Not now" records a snooze for that release version in state; a newer version re-offers; manual `--check-age` still reports the snoozed version. Failed checks log and send libnotify notification instead of a modal dialog.
- **Scheduling**: twice-weekly user crontab entries (Monday and Thursday 09:00 local, with desktop display environment as needed) calling `lockd --check-age`, delimited by a lockd marker block; installer adds idempotently, preserving existing entries; uninstaller removes only lockd's block.
- **Logging/state**: log file `~/.local/state/lockd/update.log`; every update-related action appended with timestamps. When size exceeds 1 MB, rotate to `~/.local/state/lockd/archive/update-<timestamp>.log.gz`, start a fresh log, prune to the newest 10 archives. Snooze and once-only legacy-key notice state live in lockd's state/config area.
- **Legacy-key notice**: at install and update-offer/`--check-age` time, inspect known plaintext key files (configured identity if plaintext plus standard age/sops/rage key spots) by the PQ secret-key prefix; for passphrase-encrypted lockd identity, inspect the decrypted key type the first time it is unlocked in a normal run and record the notice as shown so it fires once per key. Notice explains what a legacy key is, why post-quantum matters, and the imperative to re-key/re-encrypt; no automatic migration, no home-directory `.age` scan. Existing keys remain usable.
- **Installer/uninstaller**: installer offers (default yes) managed age install, offers/installs cron entries, runs plaintext legacy-key check, prints summary listing bound upstream age version, backend, next check schedule, logs location, and fires one `notify-send`; idempotent re-runs preserve user config/identity/cron. Uninstaller removes lockd cron block only, leaving managed age and logs intact.
- **Domain terms and decisions**: use `GLOSSARY.md` vocabulary (upstream age, managed age, system age, effective age, update check, update offer, snooze, legacy key, post-quantum key). Follow ADR-0001 (user-level upstream age with system fallback and version guard) and ADR-0002 (carry legacy keys forward, notify instead of auto-migrating).

## Testing Decisions

- Test at the two CLI seams only, through external behaviour — exit codes, stdout/stderr, files created in temp `HOME`/`TMPDIR`/state directories, crontab changes captured by a stub, and dialog/notification calls captured by stubs. Never test internal helper functions directly.
- **`lockd --selftest`** (extended): isolate `HOME`/`TMPDIR`; stub `curl`, `crontab`, `yad`/`zenity`, `notify-send`, and provide fixture age binaries reporting chosen versions on `PATH` / in managed version dirs. Cover: managed/system/effective selection including later-system-wins and managed-tie; broken-managed fallback; version guard for PQ identity/file (≥1.3) and key generation (≥1.4) with actionable message; passphrase flow on older fallback; `--check-age` and `--update-age` against a fake release API with checksum match and mismatch; sanity-check failure keeps active version; atomic switch and last-two retention; cron marker idempotence in installer-added entries; update offer dialog choices (Update now / Not now / Details) and snooze per version; failed check libnotify; log append, 1 MB rotation to gzip archive and 10-archive pruning; plaintext legacy-key detection and once-only encrypted-identity notice; normal runs make no network calls.
- **`install.sh --selftest`** (new): temp `HOME` with stubs captures installer behaviour — managed age install, cron block add and idempotent re-run keeping one block, plaintext legacy-key notice, summary content, desktop notification call, and uninstaller removing only the cron block while leaving managed age/logs. Mirrors lockd selftest conventions: stubs on `PATH`, `LOCKD_*`-style overrides for test paths, no network/desktop side effects.
- Prior art: existing `lockd --selftest` already uses `HOME=$tmp`, `TMPDIR=$tmp`, `PATH` stub directories, `LOCKD_DIALOG=tty`, `--print-backend`, `--ctx-script`, `--inspect`, `--pass`, `-d`, and verifies file trees, zero-residue cleanup, and roundtrips.

## Out of Scope

- Automatic re-keying or re-encryption of existing legacy-key files; lockd only notifies.
- Verifying upstream release `.proof` transparency files (requires extra tooling; SHA-256 digest verification is used).
- Installing or supporting upstream plugin binaries beyond `age`, `age-keygen`, `age-inspect`.
- Scanning user filesystems for `.age` files.
- lockd self-updating from its own repository.
- Replacing or modifying distribution-managed `/usr/bin/age`.
- Package-manager integrations beyond user-level binary/cron setup.

## Further Notes

- Current environment facts that motivated this: Debian trixie `age` 1.2.1 on `PATH`, upstream `age` v1.4.0 (2026-12-01, "post-quantum by default"); passphrase files verified interoperable between 1.2.1 and 1.4.0; PQ identities/files fail on 1.2.1; legacy keys decrypt on 1.4.0 with warnings.
- Domain docs already added: `GLOSSARY.md`, `docs/adr/0001-upstream-age-with-system-fallback.md`, `docs/adr/0002-carry-legacy-keys-forward.md`.
- House rules apply: no agent commits/pushes, `.bak-opencode` backups before editing existing files, zero new dependencies (curl/sha256sum/standard shell tools only), logs/state under `~/.local/state`, no credentials.
