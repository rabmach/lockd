# 07: Installer, uninstaller, and `install.sh --selftest`

**What to build:** `install.sh` offers (default yes) to install the latest **managed age**, adds an idempotent user crontab marker block running `lockd --check-age` twice weekly (Monday and Thursday 09:00 local, with desktop display context), runs the plaintext legacy-key check, and ends with a clear summary (bound upstream age version, backend, next check schedule, log location) plus one desktop notification. Re-running preserves config, identity, and user cron lines without silent overwrites. `uninstall.sh` removes only lockd's cron marker block and leaves managed age and logs intact. Add `install.sh --selftest`, mirroring lockd's selftest conventions, exercising the installer/uninstaller headlessly in a temp HOME with stubbed network/cron/notifications.

**Blocked by:** 03 — On-demand update check (`lockd --check-age`); 04 — Apply update (`lockd --update-age`); 06 — Legacy-key notices

**Status:** ready-for-agent

- [ ] installer offers and installs latest managed age by default, idempotently, using user-level paths only
- [ ] installer adds exactly one lockd cron marker block on re-run, preserving all existing crontab lines
- [ ] installer reports plaintext legacy keys with what/why/imperative guidance
- [ ] installer ends with summary and one notify-send (via stubs in tests)
- [ ] uninstaller removes only lockd's cron marker block; managed age and logs remain
- [ ] `install.sh --selftest` covers managed-age install, cron add/idempotence, legacy notice, summary, notification call, and uninstall cleanup in isolated temp HOME with stubs
