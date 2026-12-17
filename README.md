# lockd — lazy, kind encryption


Command line: $ lock (whatever), handy right-click in your file manager, or keybind: Ctrl+Alt+E. `age` does the cryptography
(MIT, modern; lockd can manage a verified upstream age at user level, with system age as fallback); lockd does the *everything else* — people don't encrypt because 'complicated'. Nah.

[![lockd command line — click to play](cmdlnlockd_t35.jpg)](https://github.com/user-attachments/assets/43247bdc-fa3a-42a3-826e-e79db5341cc5)

```
lockd                        → pick file(s) → password → done
lockd somedir                → the directory becomes one archive, locked
lockd -d thing.age           → unlock it
lockd --keep                 → encrypt but never wipe the originals
lockd --fast                 → this run: no offers, just lock it
lockd --check-age            → is a newer upstream age available? (0/10/1)
lockd --update-age           → fetch, verify, install managed upstream age
lockd --check-legacy-keys    → inspect known plaintext keys (legacy = 10)
lockd --replace-legacy-key   → make a new post-quantum key; old key kept as fallback
lockd --reencrypt file.age   → move explicit old files to your current key
lockd --selftest             → prove the roundtrip + the plumbing, headless
```

The installer adds these aliases to **.bash_aliases** (guarded, yours win):

- alias lock='lockd'
- alias unlock='lockd -d'
- alias erase='lockd --shred'


## Real-world usage

```
touch rambler1.txt && lockd rambler1.txt
lock *.jpg receipt.pdf
lock taxes/                           # -> taxes.tar.gz.age
unlock rambler1.txt.age
unlock taxes.tar.gz.age --open        # decrypted result opened for you
lock --keep rambler1.txt              # original survives, verification still runs
erase old-notes.txt                   # just shred, no crypto
erase from-iphone/                    # a directory: every file inside
                                      # shredded, tree removed, gone.
lockd --pass letter-for-the-aunt.txt  # one-off: lockd picks the passphrase,
                                      # files it in the receipt book, and
                                      # backs the receipt up on Desktop
                                      # encrypted to your lockd key (when
                                      # one exists); she opens it with any
                                      # age app + words
lockd -d letter-for-the-aunt.txt.age  # later: the receipt book answers
                                      # before anyone typing anything
lockd --inspect mystery.age           # peek: what could open this? no decrypt
```

`erase` asks nothing. Shred is issued to make a thing gone, so it goes —
no confirm, no ceremony — and the whole report arrives in one line,
three seconds on screen: **and just like that...gone**. Invoking shred
is the confirmation.
```


## THE RULE

**The original is wiped by default.**

1. lockd encrypts.
2. lockd decrypts the ciphertext back and byte-compares it against the
   original.
3. Only on a perfect match does it shred the original.
4. If verification fails for *any* reason: the original survives, the bad
   ciphertext is destroyed, and lockd says so loudly.

`--keep` skips the wipe for the faint of heart. No flag ever skips the
verification.

## The first run

No default key? lockd makes one (passphrase-protected, living at
`~/.config/lockd/identity.txt`) and remembers it. From then on, the password
you type unlocks that key. Your public key gets offered to the clipboard and
to a Place of your choosing.

[![lockd right-click — click to play](rclockd.jpg)](https://github.com/user-attachments/assets/dbd00926-2615-418f-ba5d-03d2fdc552f4)

## One-off passphrases and their backup

`lockd --pass` picks an age-grade passphrase, shows it once, and files the
receipt in `~/.config/lockd/oneoffs`. When your default lockd key exists, lockd
also writes a dated `lockd-oneoff-*.age` file on the Desktop containing those
receipt lines, encrypted to your lockd key's public key. Open it with
`lockd -d` and your default key — not the one-off passphrase. If no default
key exists yet, the one-off still succeeds and clearly says the Desktop
backup was skipped until a normal lock creates your key; a missing Desktop or
failed backup write never fails the one-off or changes the receipt book.

## Fast, clean, out of your face

The password window carries a checkbox: **"No other options going forward"**.
Check it once and lockd's offers go away forever — encrypt, verify, wipe,
done. (`lockd --full` brings the offers back for one run.) zenity and
kdialog have no checkbox widget — there the choice is asked **once**, then
the window is one shot: credentials, enter, done.

## Places

The "what now?" offers read your bookmarks — GTK bookmarks (`Places` in
Thunar) and KDE's `user-places.xbel` — copy the locked file to any of them
with one pick, or hand it to your mail client.

## Any desktop, or none

lockd is not married to a desktop. Every window and menu goes through a
backend chain, resolved once per run:

- **dialogs**: `$LOCKD_DIALOG` (override) → `yad` → `zenity` → `kdialog` → plain terminal
- **clipboard**: `wl-copy` → `xclip` → `xsel`
- **mailer**: `$LOCKD_MAILER` (override) → `xdg-email` → `claws-mail`
- **right-click**: Thunar, Nautilus, Caja, Nemo (Scripts menu) and Dolphin (service menu) — the installer drops only what your desktop actually uses
- **menu + double-click**: `.desktop` entries with a bundled icon — freedesktop standard, works everywhere

The terminal fallback is real, not a consolation prize: `lockd` over SSH
asks for the passphrase right on the command line and the whole flow —
key birth included — works with zero GUI installed.

```
LOCKD_DIALOG=tty lockd file.txt      # force terminal mode on a GUI box
LOCKD_DIALOG=zenity lockd file.txt   # force zenity instead of yad
LOCKD_MAILER=mutt lockd file.txt     # hand the offer to a different mailer
```

## Keybind (Ctrl+Alt+E)

The installer sets **Ctrl+Alt+E** on openbox, XFCE (xfconf) and GNOME
(gsettings) — always guarded: if you already use that combo, lockd leaves
it alone. i3/sway users, one line each:

```
# i3 (~/.config/i3/config)
bindsym $mod+Ctrl+e exec --no-startup-id ~/.local/bin/lockd

# sway (~/.config/sway/config)
bindsym $mod+Ctrl+e exec ~/.local/bin/lockd
```

KDE: System Settings → Shortcuts → add Custom Shortcut → command
`~/.local/bin/lockd`, trigger Ctrl+Alt+E.

## age, updates, and legacy keys

lockd prefers a **managed upstream age** under
`~/.local/share/lockd/age/`. The newer of managed and system age is used;
managed wins ties, and a broken managed copy falls back to system age with
the reason logged. Updates never use sudo.

`lockd --check-age` reports managed, system, effective, and latest upstream
versions. Exit codes: `0` up to date, `10` update available, `1` check
failed. From the desktop, a newer release offers **Update now / Not now /
Details**. **Not now** snoozes that release for scheduled checks; a newer
release re-opens the offer. Manual checks still report a snoozed release.
A successful **Update now** sends one confirmation notification. Failed
checks and failed updates log, print, and send a desktop notification with
the reason, a proposed remedy, and active-age reassurance; missing tools
(such as `curl`) point to installing the tool rather than blaming the
network. Active age stays unchanged on failure.

`lockd --update-age` downloads the platform release, verifies the published
SHA-256 checksum, sanity-checks the binaries, then switches `current`
atomically. It keeps the active plus previous two managed versions. Update
actions are logged to `~/.local/state/lockd/update.log`; past 1 MiB the log
rotates to a compressed archive and the newest 10 archives are kept.

Existing legacy keys and their files keep working. age 1.4 made post-quantum
keys the default and warns that legacy-key ciphertext may become
retroactively decryptable sooner than expected. lockd never replaces keys or
re-encrypts files automatically. When a legacy key is noticed, lockd says
plainly that nothing is wrong and existing files still work, then gives the
path forward:

```sh
lockd --replace-legacy-key       # new post-quantum key; old key kept as fallback
lockd --reencrypt old-file.age   # explicit files only; verify, then swap
```

`lockd --replace-legacy-key` requires effective age 1.4+; if the effective age
is older it fetches and installs the verified upstream age first, then carries
on in the same command. It creates and verifies a new post-quantum identity,
keeps the old encrypted key archived as a decrypt-only fallback (plus a
Desktop backup when available), and switches future encryptions to the new
key. If the update fails or is unavailable, nothing is changed. The same
passphrase still opens both, so old files keep decrypting without extra
steps. `lockd --reencrypt` takes explicit `.age` paths (or opens a picker), decrypts with the current/archived
keys, encrypts to the new key, verifies with the new key alone, and only then
replaces the original atomically; any failure leaves the original untouched.
There is no filesystem-wide scan of `.age` files.

`lockd --check-legacy-keys` inspects only the configured identity plus
standard age/sops/rage key locations — no filesystem scan, no secret material
printed — and exits `10` if a legacy plaintext key is found. The explanation
is also surfaced in update checks/offers when upstream 1.4.0+ is relevant and
once when an encrypted legacy identity is first unlocked.

## Installer and scheduled checks

`install.sh` installs the lockd command and desktop integrations, offers to
install or update managed age (default yes), runs the plaintext legacy-key
check, and adds one marker-delimited user crontab block for checks every
**Monday and Thursday at 09:00 local** with desktop display context. Re-running
preserves your config, identity, and existing cron lines. `uninstall.sh`
removes only lockd's cron block and leaves managed age and logs intact.

The installer ends with the bound age version, backend, next check schedule,
and update log location, plus a desktop notification.

```sh
lockd --selftest        # crypto roundtrip + update/legacy plumbing
./install.sh --selftest # installer/uninstaller in an isolated temp HOME
```

## Requirements

`age`, `shred`, `script` — hard requirements, in every distro's repos for
install/bootstrap and fallback. `curl` and `sha256sum` (coreutils) are needed
for update checks/downloads; managed age lives under
`~/.local/share/lockd/age/` and locks/state under `~/.local/state/lockd/`.
After that, lockd can install and prefer a newer checksum-verified managed
upstream age under your home directory.
Everything else is soft and the installer says what it found: a dialog
tool (`yad`/`zenity`/`kdialog`), a clipboard helper (`wl-clipboard`/
`xclip`/`xsel`), `libnotify` for the notifications. Missing the soft
stuff just means lockd skips that offer — or runs in terminal mode.

**Distro maker?** PACKAGING.md in this repo is your whole on-ramp:
system-wide artifacts, `/etc/skel` templates, merge rules that never
clobber user configs, smoke test. Bundle lockd without ever thinking
about it again.

## Phase 2 (parked on purpose)

**Encrypted email-to-self** — lock the file, your mail client attaches
the `.age`, and the mailbox becomes a backup the provider cannot read
(claws-mail leads; mutt from the CLI; evolution/kmail later). Mail
**signing** is a different animal: age keys cannot sign — that's
deliberate in age's design — so signing stays with OpenPGP/gpg in your
mail client, where it already works. Plus: contact-card (vcf) key
sharing. The name: yes, the kernel's NFS `lockd` owns that
string in some contexts — accepted; nothing collides at the binary
level. And in george, lockd is a chip: one line in `buttons.toml`.

## License

MIT. Maintained by **machiner**.
