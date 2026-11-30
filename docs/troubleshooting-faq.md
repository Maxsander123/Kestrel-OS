# Troubleshooting and FAQ

## Ports

**Which ports?** The firewall drops everything inbound except: TCP **443** (portal; **80** redirects to it), Moonlight TCP **47984, 47989, 48010** and UDP **47999, 48100, 48200**, and for browser streaming UDP **50000**. The only other port is the **SSH port** you chose at install time (22 by default; none if you switched SSH off). See [gaming and streaming](gaming-and-streaming.md#ports).

## Streaming

**The browser stream stays on *connecting* and fails after 30 seconds.** The browser cannot reach UDP 50000 at the address the machine announces. Behind NAT or a port forward set `candidate_ips = ["<the address the browser uses>"]` in `/etc/kestrel/browser.toml`, restart with `sudo systemctl restart kestrel-streamd kestrel-sessiond`, and for firewalls that block UDP add a TURN server (`[[ice.servers]]`). `sudo nft list chain inet kestrel input` shows the rules.

**Connected, but the picture is black.** The app has not drawn yet (Steam shows black for a minute on its first start unless its seed is ready) or it crashed: `sudo docker logs kestrel-wolf`, and the container of the session (`sudo docker ps -a`). In Moonlight a black screen that returns to the menu means the same. If a freshly added terminal or Brave stays black, see the note on the private IPC namespace in [apps and desktops](apps-and-desktops.md#the-terminal).

**"Another app is already running in your session."** One app runs once per user at a time, in Moonlight and in the browser together. Stop the running one (*Stop* on the Browser page or the dashboard), then open the other.

**"The streaming service is not ready yet".** The streaming server is starting a session's containers for the first time; press *Start* again after a minute. `journalctl -u kestrel-streamd -u kestrel-sessiond -n 50`.

**No sound in the browser.** Click the page once; browsers keep audio muted until a click.

**Keys do not arrive / the mouse does not move in a game.** Click the video first (the keyboard is only captured then; **Ctrl+Alt+Shift+Q** releases it). Switch to *Mouse: pointer lock* for games.

**No gamepad in the browser.** Browsers expose a pad only after its first button press; Firefox needs the page to have focus. In Moonlight check `ls -l /dev/uinput /dev/uhid` (`root:input 0660`).

**"The browser cannot play H.264".** A browser without H.264 for WebRTC (a Chromium build without proprietary codecs, an old Firefox on Linux). Use Chrome, Edge, Safari or current Firefox. Chrome is the tested one.

**High CPU on the server, stutter.** Without a GPU every stream is encoded on the CPU. Use a lower quality in the browser menu; in Moonlight pick H.264, 720p, 30 fps. See [resource limits](resource-limits.md).

## Pairing

**The pairing page shows an error, or lists no waiting request.** The streaming server downloads its image on the first start with a network (`sudo kestrel-moonlight status`, `journalctl -u kestrel-wolf -f`). Start the pairing in Moonlight first (it shows the PIN), then enter the PIN; a wrong PIN binds nothing, start again.

**Moonlight does not find the machine.** Add it by IP address: mDNS answers are blocked by the firewall on purpose ([how to allow them](gaming-and-streaming.md#ports)).

**Every app ends a few seconds after it starts, from one Moonlight client.** The client is **unbound** (paired outside the portal's flow, for example on the server's own PIN page) and the app needs a role. Unpair it (portal admin page or `sudo kestrel-moonlight unpair <id>`) and pair again through the portal.

**A user cannot sign in to the portal.** The account has no password or is locked (`passwd -S <user>`), it is an SSO account (no password by design; use SSO), its uid is below 1000 or it has no login shell, or there were too many failures (wait ten minutes). `journalctl -u kestrel-portal -u kestrel-sessiond -u kestrel-authd`.

**The page says the session service is not reachable.** `systemctl status kestrel-sessiond`.

## Certificates

**The portal asks me to trust an unknown certificate.** It is self-signed: compare the fingerprint (`sudo kestrel-portal -fingerprint`, [first steps](first-steps.md#open-the-portal)). Give the portal your own certificate to get rid of the warning.

## Installation and boot

**The installer does not boot or the machine does not boot afterwards.** **Secure Boot must be off.** The disks must be at least 16 GB. UEFI and legacy BIOS are both supported. Over a serial line choose the *(serial console)* menu entry. Rescue shell: Alt+F2; log: `/var/log/kestrel-installer.log`.

**The machine stops in `(initramfs)` with `cannot import 'rpool': more than one matching pool`.** Another disk holds a pool that is also called `rpool` (typically an earlier installation; the installer erases only the disks you give it). The current installer refuses to start while such a disk is in the machine and says which. On a machine installed before that: in the `(initramfs)` shell `zpool import` lists both pools with their `id` and disks; import the one on the disks you installed to, under the name `rpool`, and continue:

```sh
zpool import -N -f <id of the new pool> rpool
exit
```

That only gets you past this boot. To remove the cause, erase the old disk (boot the installer, Alt+F2 for a shell: `wipefs -a /dev/sdX2` and `zpool labelclear -f /dev/sdX2` for its partitions, with the right letter, check with `lsblk`), or take it out of the machine.

**The installer does not restart the machine at the end.** It restarts the machine itself; if a firmware does not reset, hold the power button: the pool was exported before that screen.

**A data volume is missing after boot.** Its disks are gone or unreadable: `systemctl status kestrel-volumes`, `journalctl -u kestrel-volumes`. The rest of the system starts anyway.

**I forgot the encryption passphrase.** There is no recovery: the data is gone.

## SSH

**`Connection refused` or a timeout.** The port is the one chosen at install time (`sudo ss -tln` on the console shows what listens; `systemctl status ssh`). Many new connections from one address in a minute are dropped by the firewall on purpose (6 a minute after a burst of 10): wait a minute.

**`Permission denied`.** Only members of `kestrel-admin` may log in over SSH, never root; with password login off a key is needed: put the public key into `/etc/ssh/authorized_keys.d/<user>` (as root) or `~/.ssh/authorized_keys`. `journalctl -u ssh` says why.

**A warning that the host key changed.** The host keys are made once per machine and kept by updates; a reinstall makes new ones (`ssh-keygen -R <address>` on your side).

## Updates

**`kestrel-update check` says there is nothing, but a release exists.** Releases are pre-releases while the major version is 0: set `channel = prerelease` in `/etc/kestrel/update.conf`, and check `source` ([updating](updating.md#quick-version)).

**`apply` refuses a release.** The signature does not verify or the list is unsigned (see the table in [updating](updating.md#verification)), the version is a downgrade (`--force`), it failed its trial on this machine before, or there is less than 2 GiB free. `/var/log/kestrel-update.log` has the details.

**The machine hangs after an update before the login.** Failures before systemd starts are not rolled back automatically: power-cycle, press a key in ZFSBootMenu's countdown and pick the previous boot environment.

## GPU and Steam

**What does a missing GPU mean?** Without an NVIDIA GPU (or with nouveau for Kepler and older cards) the machine renders with Mesa (llvmpipe) and encodes with x264. Everything works that way, but slowly under load. Steam normally runs in gamescope and needs Vulkan on a GPU; on a machine without a render node it runs in sway: on a VM without a GPU it was seen to start, download its client and show its sign-in screen (by hand, slowly). **Games need a GPU**, and Steam has not run on a real GPU in the project's tests: expect to test it yourself. `sudo kestrel-moonlight status` prints the video path and why.

**Steam ends a few seconds after it started, `gamescope failed` in the container log.** The machine has no DRM render node (`ls /dev/dri`); `STEAM_COMPOSITOR=auto` picks sway there. On an NVIDIA machine check that `nvidia-drm` modeset is on (`cat /sys/module/nvidia_drm/parameters/modeset` is `Y`).

**Every app dies a few seconds after it starts and the log shows `CUDA_ERROR_INVALID_VALUE`.** The zero-copy path on this GPU: set `ZERO_COPY=no`, and on a machine with several GPUs `GAMING_GPU` (a datacenter card in compute mode is the usual cause). See [gaming and streaming](gaming-and-streaming.md#the-video-path).

**Video is software although there is a GPU.** `sudo kestrel-moonlight status` prints the reason: no render node, a driver error, no NVENC, or `ENCODER=software`.

## Apps

**Where are Brave, the terminal and the desktops?** They are built in the background on the first start with a network (about 8 GB, up to an hour) and appear in the list when ready; until then Steam is the only app. `journalctl -u kestrel-apps -f`. A user also needs the matching role ([apps and desktops](apps-and-desktops.md#roles)); `OPTIONAL_APPS=no` keeps Steam only.

**Is there a desktop (KDE Plasma)?** Yes, two (KDE Plasma and XFCE) as optional apps, and a KDE workstation; see [apps and desktops](apps-and-desktops.md) for what was tested.

**The container's name is `retro`, not mine.** The name is only used for plain account names (lower case letters, digits, `_`, `-`); see [apps and desktops](apps-and-desktops.md#the-user-name-inside-the-containers) (`SESSION_USERNAME`).

**The lock screen in the desktop does not take my password.** The hash is handed over only for a password set under the [password rule](passwords.md) on or after the image's build day; change it with `passwd`. Single sign-on users have no password to hand over.

## Several users

**Can I use this with several users at once?** Yes: every user pairs their own clients and streams as themselves, in isolation. NVENC on GeForce cards limits the number of simultaneous encodes (driver dependent, 8 at the time of writing), and a machine without a GPU carries about three streams per 4 vCPUs (see [resource limits](resource-limits.md)).

## Turning things off

- The portal: `sudo systemctl disable --now kestrel-portal kestrel-sessiond` (port 443 closes; pairing then works with `kestrel-moonlight pair`).
- The streaming stack: `GAMING_ENABLE=no` in `gaming.conf` and restart `kestrel-wolf`, or `sudo systemctl disable --now kestrel-wolf docker.socket docker containerd`.
- Single sign-on: `systemctl disable --now kestrel-authd`.

Still stuck? [Open an issue](https://github.com/Maxsander123/Kestrel-OS/issues/new/choose) with the version (`sudo kestrel-update list`) and the relevant log lines.
