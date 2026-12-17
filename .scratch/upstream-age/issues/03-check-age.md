# 03: On-demand update check (`lockd --check-age`)

**What to build:** `lockd --check-age` queries the latest **upstream age** release, compares it with the **effective age**, and reports managed/system/effective versions plus the latest upstream version. If a newer release exists, it says so (and prints the update command in non-GUI use). Every check logs start and result to the update log. A failed check (offline or upstream unreachable) logs the failure and sends a calm libnotify message; normal encrypt/decrypt runs never touch the network.

**Blocked by:** 01 — Effective age resolution, fallback, and update log

**Status:** ready-for-agent

- [x] `lockd --check-age` reports managed, system, effective, and latest upstream versions with exit status reflecting whether an update is available
- [x] no-update and update-available cases are both readable in terminal output
- [x] check actions and results are written to the update log
- [x] failed checks log the failure and trigger a libnotify notification (via stubbed `notify-send` in tests)
- [x] normal lockd encrypt/decrypt runs perform no network access
- [x] extended `lockd --selftest` covers up-to-date, newer-available, and network-failure cases with stubbed `curl` and `notify-send`

## Comments

- 2026-12-17: implemented in `lockd` (working tree, uncommitted). `--check-age` queries `FiloSottile/age` latest release, rejects prereleases/invalid tags, reports managed/system/effective/latest, logs start/result/failure, and notifies on failure. Exit codes: 0 up to date, 10 update available, 1 failed. Selftest stubs `curl`/`notify-send` and proves normal encrypt/decrypt makes no network call. Passes.
