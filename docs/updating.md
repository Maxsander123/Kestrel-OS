# Updating Kestrel OS

Updates replace the whole system image, not single packages. `kestrel-update` receives the new release as a **new ZFS boot environment** next to the running one, carries the machine's state into it, and makes it the next boot as a **trial**: if it does not come up healthy the machine returns to the previous boot environment on its own. The old boot environments stay bootable from ZFSBootMenu, so a bad update never needs a reinstall.

```
rpool/ROOT/kestrel-0.3.7   running, confirmed good
rpool/ROOT/kestrel-0.3.8   staged by `apply`: trial, bootfs points here
rpool/home, rpool/games    shared by all boot environments, never touched
```

(The version numbers are an illustration.)

## Quick version

For images up to 0.3.8, tell the machine where the releases are, once (from 0.3.9-beta the image ships both settings). Put these lines into `/etc/kestrel/update.conf` (as root):

```
source = github:Maxsander123/Kestrel-OS
channel = prerelease
```

Releases are pre-releases while the major version is 0, so `channel = prerelease` is needed. From 0.3.9-beta the image ships this source and the `prerelease` channel as its defaults. Then:

```sh
sudo kestrel-update check
sudo kestrel-update apply        # downloads about 0.5-1 GB, builds the new boot environment
sudo kestrel-update list         # the new one is "trial", flags "next"
sudo systemctl reboot            # reboot soon, see "Carried state"
sudo kestrel-update list         # after the boot: "good", flags "active,next"
```

`apply --reboot` reboots straight into it.

![kestrel-update list](img/update-01-list.png)

## Updating from the portal

From 0.3.9-beta, members of the group `kestrel-admin` can do the same in the portal: **Administration, System update**. No console or SSH is needed.

1. The page shows the **running version** and the **boot environments** (version, created, status `trial` or `good`, flags `active` = running, `next` = starts at the next boot). After a restart into a trial it says which trial boot it is; it confirms itself as `good` when the system has come up healthy.
2. **Check for updates** is `kestrel-update check` (read-only): *up to date*, *version X available*, or the error text. If the channel hides a newer pre-release, the page says so; the channel and the source are settings of the machine (`/etc/kestrel/update.conf`) and cannot be changed from the page.
3. **Install update** stages the newest release (`kestrel-update apply`, never with `--reboot`) as a **background job**. The page shows the state (running, finished, failed) and the end of the output, and updates itself. Only one job runs at a time.
4. When the job has finished, the update is **staged**: a boot environment that boots next. The page then offers **Restart now** and **Cancel staged update**. *Restart now* asks for a confirmation that names the version and says how many sessions end: everyone is disconnected, the machine restarts within seconds and comes back by itself, and it **returns to the old version on its own** if the new one does not come up healthy ([trial boots](#trial-boots-and-rollback)). Restart soon after installing: accounts or settings changed after the install are not in the update ([changes between `apply` and the reboot](#changes-between-apply-and-the-reboot)).

The page does not pick a version, source or channel, force a downgrade, prune, `sync` or roll back to an older version; those stay on the console. Every action is logged in the journal with the administrator's name.

> **What has been checked on a real machine.** On a real server (0.3.9-beta, no GPU) the page was opened by an administrator: it listed the boot environments and the running version, and **Check for updates** ran and answered "Up to date". **Installing, restarting and cancelling through the page have not been used on a real machine yet** (they were tested against simulations only). Watch the first real update on the console (`sudo kestrel-update list`, `journalctl -u kestrel-sessiond -f`).

## Commands

Run as root (`sudo`); `/usr/sbin/kestrel-update` is mode 0750, `root:kestrel-admin`.

| Command | What it does |
|---|---|
| `kestrel-update check` | Look for a newer release in the configured channel. `--exit-code` exits 10 when there is one. |
| `kestrel-update apply` | Download, verify and stage the newest release (`--version V` picks one, `--reboot` reboots into it, `--force` allows a downgrade or a version that failed its trial on this machine). |
| `kestrel-update sync` | Carry state that changed since `apply` into the staged update ([Carried state](#carried-state)). |
| `kestrel-update list` | Boot environments with version, creation time, status and flags (`active` = running, `next` = what boots next). |
| `kestrel-update rollback [BE or VERSION]` | Make another boot environment the next boot; without an argument the previous one, or cancel a staged update. |
| `kestrel-update prune` | Remove boot environments that are no longer needed (`--dry-run`, `--keep N`). |

`--source` and `--channel` override `update.conf` for one run. Every command line that ran and its output are in `/var/log/kestrel-update.log`.

![kestrel-update check](img/update-02-check.png)

![kestrel-update apply](img/update-03-apply.png)

The pictures use a fabricated newer release (the real one with a marker file and a higher version), signed with a throw-away key and served from the test host.

## Configuration

`/usr/lib/kestrel/update.conf` holds the defaults shipped with the image; override them in `/etc/kestrel/update.conf` (carried across updates). One `key = value` per line, `#` comments, unknown keys are ignored with a warning.

| Key | Default | Meaning |
|---|---|---|
| `source` | `github:Maxsander123/Kestrel-OS` from 0.3.9-beta; set it yourself on older images | `github:owner/repo`, an `https://` directory URL, or a local directory (`/srv/updates`, `file:///srv/updates`) |
| `github_api` | `https://api.github.com` | API base for `github:` sources |
| `token_file` | none | File with a GitHub token, needed only for private repositories |
| `channel` | `prerelease` from 0.3.9-beta (`stable` before) | `stable` or `prerelease` |
| `keep` | `3` | Boot environments kept besides the running one |
| `auto_prune` | `true` | Prune after a new boot environment is confirmed good |
| `auto_apply` | `false` | Let the timer stage updates (never reboots) |
| `signature` | `auto` | `auto`, `required` or `off`, see [Verification](#verification) |
| `pubkey` | none | Extra minisign public key file (repeatable) |
| `insecure_http` | `false` | Allow a plain `http://` source with `signature = off` |
| `trial_boots` | `2` | Boots a new boot environment gets to confirm itself |
| `health_timeout` | `300` | Seconds to wait for the system to finish booting |
| `accept_degraded` | `false` | Treat a system with failed units as healthy |
| `health_network` | `false` | Also require a default route |
| `rollback_on_unhealthy` | `true` | Fall back when the health check fails |

### Channels

`stable` ignores pre-releases, `prerelease` considers everything. A release is a pre-release when its version has a suffix (`1.0.0-rc1`, `0.5.0-beta.2`) **or its major version is 0**. So while Kestrel OS is below 1.0 every release is a pre-release and an installed system only sees updates with `channel = prerelease` (the default from 0.3.9-beta; older images need it in `/etc/kestrel/update.conf`); `kestrel-update check` says so when a newer pre-release exists.

### Sources

- **GitHub releases** (`github:owner/repo`): the release's `kestrel-<version>-amd64.zfs.zst`, `SHA256SUMS` and `SHA256SUMS.minisig` assets. The release's own pre-release flag decides the channel; releases without a payload asset (older installer-only releases) are skipped.
- **Directory** (an https URL or a local path, such as a mounted USB stick): a flat directory with `SHA256SUMS`, optionally `SHA256SUMS.minisig`, and the `kestrel-<version>-amd64.zfs.zst` files. `SHA256SUMS` is the index: a version exists when its payload is listed. To host updates yourself, or to update a machine that is offline, download those files from a release, copy them to a web server or a USB stick, and point `source` at it (`sudo kestrel-update apply --source /media/usb` for one run). A local source is read in place.

The update payload (`.zfs.zst`) is never split into parts: a release whose payload would be too large is not published.

## Verification

Nothing is received before it is verified:

1. `SHA256SUMS` is fetched and its **minisign signature** (`SHA256SUMS.minisig`) is checked against the public keys installed on the machine: `/usr/lib/kestrel/update-pubkey.pub` (shipped in the image), `/etc/kestrel/update-pubkey.pub` and any `pubkey =` file. Both minisign signature modes and the signed trusted comment are checked.
2. The payload is downloaded to `/var/cache/kestrel-update` and its SHA-256 must match the signed list.

| `signature` | public key installed | release signed | result |
|---|---|---|---|
| `auto` | yes | valid | proceed |
| `auto` | yes | missing or invalid | **refused** |
| `auto` | no | any | checksum only, with a warning |
| `required` | no | any | refused |
| `off` | any | any | checksum only, with a warning |

A plain `http://` source with `signature = off` is refused unless `insecure_http = true`. Signatures do not protect against being *kept* on an old release (a mirror that stops updating); downgrades are refused unless you pass `--force`.

The public key of the releases has the minisign key id `E23C1F75A94A19AA`. The same file, published as `kestrel-update-pubkey.pub` on every release, verifies a release by hand:

```sh
minisign -Vm SHA256SUMS -p kestrel-update-pubkey.pub
```

Two things to know. **`kestrel-update check` only reads the list**; the signature is enforced by `apply`, so `check` can report a version that `apply` then refuses. And a machine whose image carries the public key refuses every unsigned update. The key shipped in installed images cannot be changed for machines that are already installed; a key rotation would be a signed transition release.

## Carried state

A new boot environment contains the new image, but the machine is not the image: it has accounts, a host name, a pool key. `kestrel-update` carries that state into the new boot environment *before* it can boot, driven by an allowlist.

### The carry list

`/usr/lib/kestrel/update-carry.list` of the **new** image (falling back to the running system's) names the state; administrators add entries in `/etc/kestrel/update-carry.list` (same syntax). One entry per line:

```
copy PATH             always carry; the old file replaces the image's file
copy-modified PATH    carry only what was added or changed relative to the pristine image
```

`PATH` is absolute, may use `* ? [..]`, and a directory means its whole tree. Only `/etc`, `/var`, `/root`, `/srv`, `/opt` and `/usr/local/<..>` may be named, not those roots themselves; the OS image (`/usr`, `/boot`, ...) is never carried. Carrying never deletes anything in the new boot environment. Symlinks are carried as symlinks. Ownership, mode and modification time are preserved (extended attributes and ACLs are not).

The shipped list carries:

| Entries | Why |
|---|---|
| `/etc/machine-id`, `/etc/hostid`, `/etc/hostname`, `/etc/hosts` | identity |
| time zone, locale, keyboard and console files in `/etc` | locale, time zone, keyboard |
| `/etc/kestrel/*`, `/var/lib/kestrel/`, `/var/lib/kestrel-*/` | quotas, update config, **the first-boot marker** (without it the new system would ask for a new administrator), daemon state, the single sign-on configuration and account records, the app registrations in `/etc/kestrel/gaming/apps.d/` |
| `/etc/kestrel/gaming.conf` (only when edited) | carried only when you changed it, so an unedited one comes from the new image |
| `/etc/zfs/rpool.key` | pool key of an encrypted installation |
| systemd state: random seed, clock, timers | systemd state |
| what you or the installer added or changed under `/etc/systemd/`, `/etc/sysctl.d`, `/etc/sudoers.d`, `/etc/security`, `/etc/nftables.conf`, `/etc/fstab`, `/etc/nftables.d`, `/etc/docker`, `/etc/modprobe.d`, `/etc/modules-load.d`, `/etc/udev/rules.d` (carried only when modified) | static network files, enabled units and timers, extra sysctls, sudo rules, firewall drop-ins, Docker settings, module options, udev rules |

Deliberately **not** carried because they live in their own datasets outside every boot environment: the Moonlight pairings and the streaming server's host key, the Docker images, the Steam libraries and the homes (`rpool/wolf`, `rpool/docker`, `rpool/games`, `rpool/home`). Sign-in stacks (PAM), unit files and the NVIDIA driver trees come from the image.

`copy-modified` compares against the pristine image of the running boot environment (its install-time snapshot). If you edited a file *and* the new image changed it, your file wins and the image's version is saved beside it as `<file>.kestrel-new`; the update lists these. Deleting a default file is not carried.

### Accounts are merged, not copied

`/etc/passwd`, `group`, `shadow`, `gshadow`, `subuid` and `subgid` are always merged by name:

- **Human accounts** (uid/gid 0 or 1000..59999) come from the old system unchanged, with their password hashes: the same password works after the update.
- **System accounts** that exist in the new image keep the new image's numbers and entries, because file ownership inside the new image refers to them; group memberships of the old system are added.
- **Accounts only the old system has** are kept unless their id collides with a different account of the new image: a colliding system account is dropped with a warning, a colliding human account aborts the update.

After merging, every old human account must exist with the same uid, primary gid and password hash, or the update is abandoned and the half-prepared boot environment destroyed.

### Pool key and boot image

When the pool key of an encrypted pool, or a different host id, was carried, the boot image of the new boot environment is rebuilt so that it embeds them, and the key is verified to be inside; otherwise the update is abandoned. The pool passphrase is not needed: the pool is already unlocked.

### Changes between `apply` and the reboot

The state is snapshotted when `apply` runs. Accounts or settings changed afterwards are not in the staged boot environment: run `kestrel-update sync` (idempotent) before rebooting, or apply again. Do not leave a staged update waiting for days. After the staged environment has booted, `sync` is refused.

### Rollback carries state back

`kestrel-update rollback` runs the same carry-over in the opposite direction, so users, passwords and settings changed since the update survive going back. A rollback made by the trial mechanism (below) does not carry anything: the previous boot environment is used exactly as it was.

## Trial boots and rollback

The new boot environment is a **trial**.

![The new boot environment is a trial](img/update-04-list-trial.png)

ZFSBootMenu lists both boot environments:

![ZFSBootMenu after the update](img/update-05-zfsbootmenu.png)

The protocol:

1. **`apply`** receives the stream, marks it `staging`, carries state, verifies, and only then marks it `trial` and makes it the next boot. A crash at any point before the last step leaves the machine booting the old environment; leftovers are replaced by the next `apply` and pruned.
2. **ZFSBootMenu boots it** (after its countdown; you can always pick any environment in its menu).
3. An early boot service counts the boots of a trial environment. When it would exceed `trial_boots` (default 2) without confirming itself, typically because it crashes or hangs, it is marked `failed`, the boot default goes back to the previous environment and the machine reboots.
4. A late boot service waits for the system to finish starting (a `degraded` system fails unless `accept_degraded`), then runs the health checks: optionally a default route (`health_network`) and every executable in `/usr/lib/kestrel/health.d/` and `/etc/kestrel/health.d/` (60 s each). All passing: the environment becomes `good`, then pruning runs. Otherwise (default) it is `failed`, the boot default goes back and the machine reboots. Both services print what they decide on the console.

![kestrel-update list after the trial boot](img/update-06-list-good.png)

`rollback` makes the previous boot environment the next boot (or pick any boot environment in ZFSBootMenu, whatever state the system is in):

![kestrel-update rollback](img/update-07-rollback.png)

![kestrel-update list after the rollback](img/update-08-list-rolled-back.png)

What the trial mechanism does **not** cover:

- A failure **before systemd starts** (a kernel panic, an initramfs that drops to a shell). Boots are only counted once the system manager runs, so the machine hangs or loops and the boot default still points to the broken environment. Power-cycle, press a key in the ZFSBootMenu countdown, and pick the previous environment.
- A health check that passes although the system is broken: only systemd's view and the configured checks are tested. Put checks in `health.d` for what matters to you.
- A power cut during `apply`: the machine boots the old environment; a leftover `staging` environment is visible in the ZFSBootMenu list and must not be booted by hand.
- A system that boots slower than `health_timeout` is rolled back.

## Boot environments and pruning

`prune` (also run after every confirmed update when `auto_prune` is on) never removes the running environment, the one the boot default points to, or the fallback of either, and keeps at most `keep` boot environments besides the active one, newest first. `failed`, `discarded`, incomplete and superseded (never booted) environments are removed. A version that failed its trial on this machine is not applied again unless `apply --force`. `rollback <name or version> --force` selects `failed` or `staging` environments.

## Automatic checks

`kestrel-update.timer` runs `kestrel-update check --auto` daily with a random delay. It is **disabled by default**: `sudo systemctl enable --now kestrel-update.timer`. The result lands in `/var/lib/kestrel/update-status.json`. The timer only stages an update when `auto_apply = true`; it never reboots. Read the note about changes between `apply` and the reboot before enabling `auto_apply`.

## Limits

- The boot loader (ZFSBootMenu on the EFI partitions) is not updated by `kestrel-update`; a new one needs a separate step.
- Early-boot failures are not caught automatically.
- ACLs and extended attributes are not carried; carried paths should be owned by root or human accounts. Edits to files the image changes are kept with a `.kestrel-new` note rather than merged.
- `apply` needs room for a second boot environment (about 2-4 GB) and refuses with less than 2 GiB free.
- The rollback target and `previous` are single steps: going back several versions means choosing the environment by name.
- Updates were tested in virtual machines (plain and encrypted mirror, tampered releases, a failing health check, an update that crashes in every boot); not on bare metal.
