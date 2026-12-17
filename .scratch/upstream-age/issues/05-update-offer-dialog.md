# 05: Update offer dialog and snooze

**What to build:** When `lockd --check-age` finds a newer **upstream age** and a desktop dialog backend is available, it shows the **update offer** with effective version, latest version, release title, a short "why it matters" excerpt from the release notes, and choices Update now / Not now / Details. Update now runs the update flow and reports the result; Details opens the upstream release page; Not now records a **snooze** for that specific release. A snoozed release is not re-offered on scheduled checks, but a newer release prompts again and manual `--check-age` still reports it. Non-GUI runs print versions and the update command.

**Blocked by:** 03 — On-demand update check (`lockd --check-age`); 04 — Apply update (`lockd --update-age`)

**Status:** ready-for-agent

- [x] update offer shows the required version/title/why details and the three choices through lockd's dialog backend
- [x] Update now invokes the apply flow and reports success/failure
- [x] Details opens the release page without changing anything
- [x] Not now stores a snooze for that release version; later checks do not re-offer it; a newer version does re-offer
- [x] manual `--check-age` still reports a snoozed release
- [x] non-GUI mode prints the update information and command instead of a dialog
- [x] extended `lockd --selftest` covers all dialog choices and snooze behaviour with stubbed dialogs and state dirs

## Comments

- 2026-12-17: implemented in `lockd` (working tree, uncommitted). `--check-age` now extracts top-level release title, release-page URL, and a cleaned 200-char excerpt from the release body, renders an update offer through a new `dlg_offer` backend path (yad/zenity/kdialog/tty) with effective/latest versions, title, excerpt, and Update now / Not now / Details choices. Update now releases the check lock then runs `--update-age` and propagates its result; Details opens the release page via `xdg-open`; Not now writes the release version to `~/.local/state/lockd/snooze`. Scheduled checks (`LOCKD_SCHEDULED=1`, for ticket 07's cron) suppress the offer only when the snooze matches the latest release; newer releases prompt again, and manual `--check-age` still reports/offers. Non-GUI/tty prints the version report and `run: lockd --update-age`. Selftest covers all choices, snooze suppression/manual/newer behavior, non-GUI fallback, and Update now success/failure with stubbed zenity/xdg-open/curl. Passes.
