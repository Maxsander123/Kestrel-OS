# Apps and desktops

Next to Steam, Kestrel OS offers optional apps for the Moonlight app list and the browser stream:

| App | What it is |
|---|---|
| **Browser (Brave)** | Brave, full screen in a minimal session, nothing else |
| **Terminal** | a terminal in a minimal session with a workstation's worth of tools; the user is **root inside a container that is cut off from the rest of the machine** |
| **Desktop (XFCE)** | the XFCE desktop with the Kestrel wallpaper and colors |
| **Desktop (KDE Plasma)** | KDE Plasma with Brave, a terminal and a workstation's worth of tools |
| **Workstation (KDE Plasma)** | KDE Plasma on **Debian 13**; the user is **root with sudo in a container of their own**, with the tools that show the machine's hardware |

> **Tested status.** The images and the apps were built and run by hand on a test VM (a desktop was streamed into a browser there). They are **on by default**; the logic that builds and registers them is tested by the automated tests on a stand-in image, but a build of the real images on a freshly installed machine is not part of the automated tests. No desktop has run with a real GPU. The KDE workstation image was built, but **was not started as a streaming session**, so what a user sees in it is not known.

## On by default

The images are in no registry. The system ships what builds them, and `kestrel-apps.service` builds the images **on the machine, in the background**, the first time it has a network: about 8 GB are downloaded for the four apps, plus a few GB for the workstation, and it takes some minutes up to an hour depending on the line. Each app is registered in `/etc/kestrel/gaming/apps.d/<app>.toml` when its image exists, and `kestrel-wolf` is restarted **right then, when nobody is streaming** (the server reads the list only at start, and a restart ends every stream) so that Moonlight and the portal list the new app. **A stream that is running is never ended**: the restart waits until the streams have ended. Until an app is in, the list does not have it (on a fresh machine: Steam only); reload the Apps page or Moonlight's list after each restart. Progress: `journalctl -u kestrel-apps -f`. `sudo kestrel-moonlight apps` does the same by hand.

- **Who may run them** is a matter of [roles](#roles), not of the list.
- **Switch them off:** `OPTIONAL_APPS=no` in `/etc/kestrel/gaming.conf` (restart `kestrel-wolf`): Steam only, and nothing is downloaded for the others.
- **Remove one:** on the portal's admin page ([below](#managing-apps-from-the-portal)), or delete its file in `apps.d` and restart `kestrel-wolf`. It is **not put back**: `/var/lib/kestrel/apps/<app>.registered` remembers that it was registered once, and from then on the file is yours. The portal's *Add* puts it back.
- **A failed build** (no network yet, a mirror that is down) is tried again after ten minutes and at every boot; an app whose image could not be built is not registered.
- **Updates:** the images stay (Docker's dataset is outside the boot environments). When an update ships a changed build recipe, the image is built again at the next boot; the file in `apps.d` is not touched.
- The test VMs of the project skip the service with the system credential `kestrel.apps.off`; for gaming as a whole it is `kestrel.gaming.off`.

## Roles

Users who **only game** and users who **game and work** share one machine. An app can name the role it needs (`roles = ["work"]`), a user has roles, and an app that needs one is only for people who have it, and for administrators (who have every role).

| | |
|---|---|
| **A role** | a lower case name: letters, digits and hyphens, starting with a letter, at most 19 characters (`work`, `gaming`, `lab-2`) |
| **Who has a role** | members of the local group `kestrel-role-<name>`; the group is made when the first user gets the role |
| **The rule** | an app with **no roles is open to everybody**; otherwise the user needs at least one of its roles, or must be an administrator. A Moonlight client that no account owns runs as `nobody` and may only run open apps. |

The shipped apps ask for: the **terminal and Brave** `work`; the **KDE and XFCE desktops** `desktop` (their containers are weaker than the terminal's, so they have a role of their own); the **workstation** `hardware`. Steam, the Input test and the Test pattern are open. `STEAM_ROLES=gaming` in `gaming.conf` can limit Steam. **Nothing changes for a machine that uses no roles.**

Give roles:

```sh
sudo kestrel-role add alice work       # may now run the terminal and the browser
sudo kestrel-role add alice desktop    # ... and the desktops
sudo kestrel-role remove alice work
kestrel-role show alice                # reading needs no root
kestrel-role list                      # every role: its members and the apps that need it
```

or on the portal's admin page (the *Roles* field of a user; it replaces the user's roles). Single sign-on can give roles too (`role_groups`, [accounts and SSO](accounts-and-sso.md#roles-from-the-identity-provider)).

Change what an app needs: edit its `roles = [...]` line in `apps.d`, then `sudo systemctl restart kestrel-wolf` (this ends running sessions).

**What is enforced where.** The portal's app lists show only apps the user may run, and starting a session or a browser stream for another app is refused as "no such app". **Moonlight's list cannot be cut**: the server has one app list for all paired clients, so a user without the role still sees the app and can launch it; the session is then ended within a few seconds (a guard looks every 3 seconds, so for those seconds the container runs). It also ends the session of a user whose role is taken away while it runs. A role name that is not valid in a file stops the service from starting, rather than leaving an app open by mistake. If the table of restricted apps cannot be read, only administrators can run any app until the next start of `kestrel-wolf`.

Not possible: hiding an app in Moonlight; roles by client; roles for anything other than an app (the portal pages, SSH and sudo do not look at roles; `kestrel-admin` is the one switch for administration); restricting an administrator.

**The role `hardware` is the biggest grant of the four.** The workstation gives the user root with `sudo` in a container, and the GPU's device nodes are in it, so such a user can do what the NVIDIA driver allows a root user (for instance change power limits, for every user of the machine). Give it to the few who administer the machine's hardware. The roles were unit-tested against fakes; **not seen against a live streaming server** with a real Moonlight client.

## Managing apps from the portal

Administrators (members of `kestrel-admin`) add and remove the apps of the Moonlight list, the **tiles**, in the section **Moonlight apps (tiles)** of the portal's admin page, without editing files. A tile is one `[[app]]` of a file in `/etc/kestrel/gaming/apps.d`; Steam is built in and has no button.

- **Remove** deletes the file of the tile.
- **Optional apps** that ship with the OS, are not registered now and whose image exists get an **Add** button that puts the registration back.
- **Add a tile** makes a custom tile from a title, a Docker image, a profile (`hardened`: the options of Steam and the desktops; `unprivileged`, `terminal`, `workstation`) and roles (empty: open to everybody). It writes `tile-<slug of the title>.toml` and never overwrites an existing file.

The file changes at once, but the streaming server reads the list only at start, and a restart ends running streams. So: **if no stream runs, the server is restarted at once**; **if a stream runs, nothing is restarted** and the page says the change is applied when the running streams have ended, with a *Restart now (ends the running streams)* button that asks for confirmation. The server is never restarted into a list that would not start; the page says why and tries again every minute. The portal validates titles, images, profiles and roles and the service checks again. Everything is logged. **Not tested:** anything against a live streaming server (that a new tile appears in a real Moonlight client and that its session starts), and that the restart works from the helper's sandbox on a booted machine.

## The terminal

- **In it:** foot terminal in sway (one window fills the screen; Ctrl+Alt+Enter opens another, Alt+F4 closes one), bash with completion, `sudo`, `ip`, `ss`, `ping`, `traceroute`, `dig`, `nc`, `curl`, `wget`, `ssh`, `git`, `rsync`, `tmux`, `vim`, `nano`, `less`, `man`, `htop`, `btop`, `strace`, `gdb`, `gcc`/`make`, Python 3 with pip and venv, `jq`, `zip` and friends.
- **Root inside.** `sudo` needs no password. The user can `apt install`, edit `/etc`, run servers (reachable from nowhere but the terminal itself). Everything outside the home is the container's own layer and is **thrown away when the session ends**; the home is the user's own folder on their games dataset (`/srv/games/<user>/moonlight/Terminal`, counted against their quota) and stays.
- **Closing the first terminal (`exit`) ends the session.** There is no Docker and no Docker socket in the container.
- `ip a` shows the container's network (172.29.8.x), not the machine's; `ps` shows the container's processes only.

### What the isolation is

| Layer | Setting |
|---|---|
| Privilege | not privileged; all capabilities dropped, then only Docker's default set without `MKNOD` and `NET_RAW`. Root has these inside the container and no more: `mount`, `ip link`, `mknod`, `insmod`, writes to `/proc/sys` and `/dev/mem` fail (checked) |
| Syscalls | Docker's default seccomp profile and, where the machine has AppArmor, its default profile: **no** unconfined settings |
| IPC, PID | a private IPC namespace (not the host's, which Steam and the desktops share with the streaming server), the container's own process namespace |
| Network | a Docker bridge `kestrel-term` (172.29.8.0/24) and **only that**: no traffic between its containers, none to the machine's own addresses, to the LAN or to any private range (RFC 1918, 100.64.0.0/10, link-local with the cloud metadata address, multicast), no IPv6. The internet and DNS (`9.9.9.9`, `1.1.1.1`, or `TERMINAL_DNS`) work |
| Files | nothing of the machine: no Docker socket, no `/srv/games`, no other user's folder. Only the user's own app home and the session's own virtual input devices |
| Resources | memory, CPUs and processes limited, a size limit on the container's own layer, an elevated out-of-memory score so the kernel kills it first. Limits are **never unlimited**; the memory and CPU numbers follow the [hardware tier](resource-limits.md) (small: 1 CPU and 1G; otherwise 2 CPUs and 4G). The portal's per-user limits apply on top |

The firewall rules for it are in `/etc/nftables.d/53-kestrel-terminal.nft`; `kestrel-terminal-network.service` creates the bridge before the streaming server starts (if it cannot, the other apps still start and the terminal fails closed). If 172.29.8.0/24 is in use on your network, the unit can take another subnet through a drop-in (`KESTREL_TERM_SUBNET`, `KESTREL_TERM_GATEWAY`), but the shipped subnet constant is part of the software; this is a limitation (see [known limitations](known-limitations.md)).

**What this is:** a hardened container that shares the machine's kernel. It stops what root in a container can do through interfaces the kernel hands a process without capabilities and with Docker's syscall filter, and it keeps the user off the network around it. It is **not VM-grade isolation**: a kernel vulnerability reachable from inside such a container, or a bug in the container runtime, would turn root in the terminal into root on the machine. Keep the system updated, and do not offer this to people you would not give a shell on a shared machine without thinking about that. There is **no user namespace**: uid 0 in the container is uid 0 for the kernel, and its harmlessness rests on the capabilities, the filter, the mounts and the network. A render node of the GPU is added to every app container on the GPU paths, so a user in it could use it. Stronger options (a user namespace, gVisor, a VM per terminal) are not implemented.

**Tested:** the container options by unit tests; the firewall rules against a real nftables in a router container; the images run by hand under exactly the generated options on a developer machine (root's denied operations, `apt install`, limits, seccomp and AppArmor active). **Not verified:** that the terminal and Brave start on the streaming server's real display and appear in a Moonlight or browser stream (only a headless session was used); that a private IPC namespace is enough for the display and audio path (if a stream stays black, that is the first thing to look at); the network unit and rules on a booted image; a real GPU.

## Workstations

**Workstation (KDE Plasma)** is the KDE desktop for the people who administer the machine: **the user is root in it (`sudo` without a password), in a container of their own**, with the tools that show what the machine is made of: `lspci`, `lsusb`, `lscpu`, `lshw`, `lsmod`, `sensors`, `dmidecode`, `nvme`, `inxi`, `hwloc`, `glxinfo`, `vulkaninfo`, `nvtop`, `ethtool`, the network and process tools of the terminal, editors, compilers, git, Python, and `nvidia-smi` from the machine's own driver (only on a machine with an NVIDIA GPU). It asks for the role `hardware`. `apt install` works in the container's own layer (thrown away at the end of the session, while the home stays). It is based on Debian 13 and has no Ubuntu parts, unlike the other apps, which are built on the upstream Games on Whales image.

Root in it is kept harmless for the machine by the terminal's container options (capabilities dropped, Docker's seccomp and AppArmor, a private IPC namespace, internet-only network, no Docker socket, nothing of any other user) with desktop-sized limits that are never unlimited (follow the [hardware tier](resource-limits.md); process and disk limits as in `gaming.conf`). **This is not VM-grade isolation** (shared kernel), and it does not keep the GPU harmless: see the `hardware` role above.

## The user name inside the containers

The upstream app images make an account called `retro` in every container, so a terminal prompt showed `retro` whoever opened it. From 0.3.8-beta the account carries the **name of the Kestrel user** who owns the session (the prompt shows `alice`, `whoami` says `alice`, `~` is `/home/alice`).

- **How:** when the layout of the user's games dataset is made, a small root-owned file `.kestrel-user` is written into the user's app home, and every app container gets a read-only startup script that sets the name before the container's account is created. No image has to be rebuilt.
- **The path:** the home is still mounted at `/home/retro` in every container, and that stays the real place of the files; `/home/<name>` is a link to it.
- **What it is not:** only a name. The uid and gid come from the streaming server and decide what the user may do. A name that is not a plain account name (lower case letters, digits, `_` and `-`, at most 31 characters, starting with a letter or underscore), is reserved (`root`, `retro`, system accounts and groups) or would collide with a real directory is ignored and the container keeps `retro`. An account such as one with upper case letters or a dot keeps `retro`. The script never stops a container.
- **Switch it off:** `SESSION_USERNAME=no` in `/etc/kestrel/gaming.conf`, then restart `kestrel-wolf`.

### The password of the account, for the lock screen

The account in the container used to have **no password** at all, which is why the desktops ship without an automatic lock screen (nobody can type a password on a stream that has just ended, and a screen locked by hand could never be opened again). From 0.3.8-beta the account has the **password of the Kestrel account**, so the lock screen of KDE and XFCE accepts it, and so does anything else in the container that asks for it through PAM. **This is on by default** (`SESSION_PASSWORD=no` switches it off).

- **How:** when a session starts, the hash of the user's password is read and written to a root-owned, mode 0600 file `.kestrel-shadow` in the user's app home; a second startup script puts it into the container account. A changed password is there with the next session. Automatic locking stays off by default: lock by hand (Meta+L, the menu) when you want it.
- **Only a strong password:** the hash is handed over only for a password that follows the [password rule](passwords.md) and was **set on or after the build day of the image** that carries the rule. An older password, an expired one, or one without a date is held back, and the container account stays locked until the user changes it with `passwd`. Single sign-on users and locked accounts have no password on the machine, so they get no file and no lock-screen password.
- **What it costs:** the hash of the user's **own** password goes into the user's **own** app home and container. The session cannot read the file, but root inside a workstation can read the container's account database. With a strong password that is a small exposure, but someone who breaks into the container could try to crack it offline. If you do not want that, set `SESSION_PASSWORD=no`: no hash is written, a hash left by an earlier session is removed, the container account has no password again.
- **Checked:** on a real machine, in the KDE, XFCE and workstation images, with a throw-away password: the right password was accepted by the helper behind PAM that lock screens use and a wrong one was not; the session user could not read the hash file; a locked entry and an odd file left the account locked. **Not checked:** the lock screen itself (KDE's or XFCE's) in a running stream, and logging out of the desktop (the session ends; sign in again at the portal or in Moonlight with the account password, as before). The user-name script was run against all six images of a real machine with two uids; **not checked:** a full session through the streaming server with a Moonlight client or the browser, the prompt of a running desktop or terminal, and that an existing user's Steam home keeps working across the first session after the change.

## The App Center

The desktops and the workstation have an **App Center** (menu entry *App Center*, and an icon on the desktop): a user picks more apps (FreeCAD, KiCad, Blender, Firefox, VS Code, Inkscape and others; at the time of writing the catalog lists 54 entries of a first list and 21 games) and they are **downloaded from the machine's shared store and installed into the user's own home**, so each user has their own and nothing changes in the system. Only apps with an official portable build (an AppImage or a portable archive) are in it, so the containers keep the profile they have; apps whose point is system access (virtual machines, Docker, disk tools, packet capture) and apps without an official portable build are not in it. The terminal and Brave do not have an App Center.

- **The store:** `kestrel-store serve` keeps a shared store in its own ZFS dataset (`rpool/store`, kept by updates). Every file is kept once, named by its SHA-256 and checked before it is served. It fills as a **cache** (the first user who installs an app makes the machine download it; everybody after that gets it from the machine) or as a **mirror** (the machine downloads the whole catalog in the background, tens of GB). Choose at boot with `kestrel.store=cache|mirror|off` on the kernel command line (edit it in the boot menu for one boot; `sudo kestrel-store admin mirror enable|disable` makes it permanent). `off` stops the service; the App Center then says it does not answer.
- **Verification:** each entry is verified by GitHub's digest, a checksum file, a pinned hash, or (for 11 of the first 54 entries) only on first download, which the card says. Archives are unpacked safely, AppImages are unpacked and not run (one exception: AppImages with a DwarFS file system are unpacked by their own runtime, once, as the user, in their container).
- **Roles:** an entry can name roles, and administrators hide entries or change roles. These roles are **a convenience filter, not a boundary**: a user who is root in a workstation container can take another user id there.
- **Administrator commands:** `sudo kestrel-store admin list|hide|show|roles|reset-roles|add|remove|status|evict|mirror ...`. A user's `kestrel-store catalog|install|remove|list|whoami|ui` need no root. The portal's admin page has an *App Center* section with the same controls, and a form for an own entry (an address the machine downloads from and users then run as themselves: the administrator's responsibility).
- Updates are by the user ("Update" appears when the store has another file); an AppImage takes its full unpacked size in the user's home.

**Tested:** the catalog, the store and the service by unit tests and by hand with the real upstreams (52 of the first 54 entries unpacked; the two that did not, KiCad and Pinta, use the DwarFS path that was fixed after the owner's first run, and KiCad was then installed and started on the test VM); the portal section by tests against the real service handler. **Not tested:** nothing ran in a real desktop session through the streaming server (that the window opens, that an installed app starts: libraries an app expects from the host are the usual thing to go wrong), the mirror at scale, GPU use by installed apps, and nobody looked at the portal section in a real browser.
