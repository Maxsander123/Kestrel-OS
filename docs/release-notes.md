# Release notes

> **Read this first.** Only the entry for 0.3.8-beta is detailed. The earlier entries are **summarised from the documentation and may be incomplete or attribute a feature to the wrong release**; they are not a complete changelog. Each release on the [Releases page](https://github.com/Maxsander123/Kestrel-OS/releases) carries its own notes and checksums.

## 0.3.9-beta

### Update button in the portal

Administrators (group `kestrel-admin`) can update the machine from the portal's **Administration** page, **System update**: check for updates, install the newest release as a new boot environment in the background, restart into it after an explicit confirmation, or cancel a staged update. It is the same `kestrel-update` as on the console, with the same trial boot and automatic fall back. See [updating from the portal](updating.md#updating-from-the-portal). **Checked on a real server:** the page lists the boot environments and **Check for updates** works. Installing, restarting and cancelling through the page were tested against simulations only and have not been used on a real machine yet.

### Updates come from this repository

The default update source is now `github:Maxsander123/Kestrel-OS` with the `prerelease` channel (every release below 1.0 is a pre-release, so with `stable` an installed system would never have seen an update). Machines on 0.3.8 or older keep their old setting: write `source = github:Maxsander123/Kestrel-OS` and `channel = prerelease` into `/etc/kestrel/update.conf` once. The `Documentation=` lines of the services point to this documentation.

## 0.3.8-beta

Four changes, all aimed at running on small machines and at the lock screen of the desktops.

### Resource limits that follow the hardware (autotune)

A limit that the administrator did not write is no longer "unlimited": it is decided by a **hardware tier** (`small`, `medium`, `large`, `gpu`) detected from the CPUs, the RAM and whether a GPU with NVENC is present. The tier sets the CPU and memory limits of app containers, the terminal and the workstation, the browser stream limits (size, fps, bitrate), the ZFS cache size and a compressed zram swap on small machines. A 4 vCPU / 8 GiB machine without a GPU now gets 2 CPUs and 3G for apps, browser streams of at most 1280x720 at 30 fps, a 1 GiB ZFS cache and a 2 GiB zram swap, and is meant for one desktop user or up to three browser users. **A value you write always wins** (an explicit `0` stays unlimited). New: `/etc/kestrel/autotune.conf`, the command `kestrel-autotune --print`, the `KESTREL_AUTOTUNE_*` variables to simulate other hardware, and the tier shown by `sudo kestrel-moonlight status`. The numbers were tried with simulated hardware, not measured on every tier. See [resource limits](resource-limits.md).

### The session user's name inside containers

Instead of `retro`, the account in app containers carries the name of the Kestrel user who owns the session (the prompt shows `alice`, `whoami` says `alice`). Only a name: uid, gid and rights are unchanged. Names that are not plain account names keep `retro`. Switch off with `SESSION_USERNAME=no` in `/etc/kestrel/gaming.conf`. See [apps and desktops](apps-and-desktops.md#the-user-name-inside-the-containers).

### The Kestrel account's password for the lock screen of the desktops

The container account now has the password of the Kestrel account, so the lock screen of KDE and XFCE (and anything else in the container that asks through PAM) takes it. **On by default**; switch off with `SESSION_PASSWORD=no` in `gaming.conf`. Automatic locking stays off by default. The cost: the hash of the user's own password is placed in the user's own container (root in a workstation can read it). See [apps and desktops](apps-and-desktops.md#the-password-of-the-account-for-the-lock-screen). Not tested: the lock screens themselves in a running stream.

### The password rule

Local passwords must be **12 or more characters, of at least two kinds** (lower case, upper case, digits, others), with no name and none of a list of common words, and no long runs. It is enforced by PAM for every password change (`passwd`, `chpasswd`, also by administrators, also root) and by the installer for the administrator's password. **Old passwords are held back from the containers**: the hash of an account is handed to its containers only when the password was set on or after the image's build day, so an existing account has no lock-screen password until its user sets a new one with `passwd`. `sudo chage -d 0 <user>` makes the next login ask for a new password. Existing passwords keep working for everything else. Details: [passwords](passwords.md).

## 0.3.x before 0.3.8-beta (summary)

The documentation does not attribute these to single releases. By 0.3.8-beta the system also had, beyond the first beta:

- **Optional apps on by default**: Brave, an isolated terminal (root inside a container with its own internet-only network), KDE Plasma and XFCE desktops, and a KDE workstation, built on the machine in the background after the first boot with a network; Steam's client is pre-downloaded into a seed so the first launch shows it at once.
- **Roles** (`work`, `desktop`, `hardware`, `gaming`, your own) with `kestrel-role`, a portal form, and a mapping from identity provider groups; a guard ends sessions of apps a user may not run.
- **Portal administration of apps** (tiles), with a restart of the streaming server only when no stream runs, and the **App Center** inside the desktops (portable apps installed into the user's own home from the machine's store, cache or mirror).
- **Usage metering** (`kestrel-meterd`, `kestrel-meter`), with portal pages and Prometheus metrics.
- **SSH for administrators**, chosen at install time, and several storage volumes (a boot/OS volume and up to four data volumes).
- **Browser streaming** with "Fit window" and quality limits; the GPU choice on multi-GPU machines now prefers a card in graphics mode over a datacenter card in compute mode (`GAMING_GPU` chooses by hand).
- **Updates:** release payloads and a signed `SHA256SUMS`, GitHub or directory sources, trial boots and rollback.

## 0.2.0-beta (summary)

The first beta: installer ISO with ZFS layouts and optional encryption, NVIDIA driver branches with `kestrel-gpud`, Moonlight gaming through Wolf, OIDC single sign-on, the web portal with multi-user isolation, browser streaming, and updates as boot environments with signed releases. The screenshots in these documents are from it. An earlier 0.1.x pre-release held only the base system and installer.
