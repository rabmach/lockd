# 09: Failure-mode corners

**What to build:** close the remaining predictable failure avenues from the update/legacy-key work. Missing tools (notably `curl`) must produce a reason and the actual remedy, not generic connectivity advice. Key replacement must state clearly when the Desktop backup was not possible while making clear the old key is still safely archived. Successful cron/GUI **Update now** must be visible (one success notification). Re-encryption must preflight disk space and failure paths must leave the original untouched with an actionable remedy. All paths logged/notified where a desktop exists.

**Blocked by:** 04, 08

**Status:** in-progress

- [x] missing `curl` for check/update/replace says install `curl` + retry command (terminal, log, notification)
- [x] replace-key Desktop backup unavailable still reports old key archived safely and succeeds
- [x] successful `--check-age` offer **Update now** sends one success notification (cron/GUI visibility)
- [x] re-encrypt preflights free space; disk-full/staging/write/move failures leave original untouched with remedy
- [x] replace-key temp/keygen failures leave old key active with actionable remedy
- [x] selftest proves all of the above at CLI seams

## Comments

- 2026-12-17: opened after the user asked for systematic failure-mode anticipation ("an ounce of prevention..."). Implementing test-first at the `lockd --selftest` seam.
- 2026-12-17: implemented in `lockd` + `install.sh` (working tree, uncommitted). Missing-curl check/update/replace paths now say install curl (with example) and retain reason/remedy in terminal/log/notification; failed check output also prints remedy. Replace-key Desktop backup failure reports old key safely archived and succeeds. `--update-age` sends one success notification (cron/GUI visibility) while installer suppresses that duplicate via `LOCKD_QUIET_UPDATE_SUCCESS=1` and keeps its single summary notification. Re-encrypt now preflights ~2× free space beside target and every staging/decrypt/encrypt/verify/move failure leaves original untouched with actionable remedy; replace temp/keygen/encrypt/verify/install failures preserve old key with remedies. Selftest proves missing-curl check/update/replace remedies, no-Desktop replacement, disk-full preflight, and Update now success notification. Both selftests pass. `~/bin/lockd` updated.
