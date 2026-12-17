# 07: Installer, uninstaller, and `install.sh --selftest`

**What to build:** `install.sh` offers (default yes) to install the latest **managed age**, adds an idempotent user crontab marker block running `lockd --check-age` twice weekly (Monday and Thursday 09:00 local, with desktop display context), runs the plaintext legacy-key check, and ends with a clear summary (bound upstream age version, backend, next check schedule, log location) plus one desktop notification. Re-running preserves config, identity, and user cron lines without silent overwrites. `uninstall.sh` removes only lockd's cron marker block and leaves managed age and logs intact. Add `install.sh --selftest`, mirroring lockd's selftest conventions, exercising the installer/uninstaller headlessly in a temp HOME with stubbed network/cron/notifications.

**Blocked by:** 03 — On-demand update check (`lockd --check-age`); 04 — Apply update (`lockd --update-age`); 06 — Legacy-key notices

**Status:** ready-for-agent

- [x] installer offers and installs latest managed age by default, idempotently, using user-level paths only
- [x] installer adds exactly one lockd cron marker block on re-run, preserving all existing crontab lines
- [x] installer reports plaintext legacy keys with what/why/imperative guidance
- [x] installer ends with summary and one notify-send (via stubs in tests)
- [x] uninstaller removes only lockd's cron marker block; managed age and logs remain
- [x] `install.sh --selftest` covers managed-age install, cron add/idempotence, legacy notice, summary, notification call, and uninstall cleanup in isolated temp HOME with stubs

## Comments

- 2026-12-17: implemented in `install.sh` + `uninstall.sh` (working tree, uncommitted). Installer now offers managed-age install/update (default yes; interactive prompt or non-tty default; `LOCKD_INSTALL_MANAGED_AGE=no` opts out), runs `lockd --check-legacy-keys`, installs one marker-delimited user crontab block (Monday + Thursday 09:00 local, `LOCKD_SCHEDULED=1`, display/Wayland/XDG/DBus context), and ends with bound/managed age version, backend, next-check schedule, update log path, plus one `notify-send` call. Re-runs preserve config/identity and leave user cron lines plus the block unchanged (no duplicate age downloads/versions). Uninstaller strips only the marker block and keeps managed age and logs, reporting that they remain. Added `install.sh --selftest` running headlessly in an isolated HOME/TMPDIR with stubbed curl/crontab/notify-send/uname; proves managed-age install, legacy-key notice without secret leakage, cron preservation/single block/idempotence, summary + single notification, and uninstaller cron removal while managed age/logs survive. Passes.
