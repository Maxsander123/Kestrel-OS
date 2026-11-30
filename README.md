# Kestrel OS

Kestrel OS is a Debian 13 based operating system for servers and virtual machines that stream games, desktops and workstations to other devices. It runs on a ZFS root, boots through ZFSBootMenu (UEFI and legacy BIOS), and gives every user an isolated remote session that they open with a Moonlight client or in a web browser. Users sign in with local accounts or with any OpenID Connect identity provider, and a web portal pairs clients, starts apps and administers the machine. NVIDIA GPUs are supported, but the system also runs without a GPU, with software encoding.

This repository holds **releases, documentation and the issue tracker only**. The source code is not published, see [Closed source](#closed-source).

## Key features

- **Installer** (text UI, or an unattended `install.yaml`) with ZFS layouts single, mirror, RAID-Z1/2/3, several volumes (a boot/OS volume plus data volumes), optional ZFS encryption and per-user quotas.
- **Updates as boot environments**: `kestrel-update` receives a signed release as a new ZFS boot environment next to the running one, carries the machine's state over, boots it as a trial and falls back automatically when it does not come up healthy. Rollback is one command, or a choice in the boot menu.
- **Moonlight and browser streaming**: gaming with Moonlight (the streaming server Wolf runs in Docker; NVENC on NVIDIA GPUs, x264 without one), and WebRTC streaming in a browser tab with no client software.
- **Per-user isolation**: every user streams as themselves, with their own uid, home and games datasets, and a container per session.
- **Roles**: users who only game, users who work (terminal, browser), users who need a desktop, users who administer hardware.
- **Single sign-on (OIDC)** on the console (device flow) and in the portal (authorization code with PKCE), next to local accounts that never depend on it.
- **Apps**: Steam, plus Brave, an isolated terminal, KDE Plasma and XFCE desktops and a KDE workstation, built on the machine in the background; an **App Center** inside the desktops installs more apps into the user's own home.
- **Resource limits that follow the hardware** (small, medium, large, gpu tiers): app CPU and memory, browser stream quality, ZFS cache and compressed swap are decided from the CPUs, RAM and GPU that are found, and anything you write yourself wins.
- **Local usage metering**: a per-user, hash-chained ledger and Prometheus metrics that billing can be built on later. Pricing and invoicing are not part of it.
- **A password rule** for local accounts (12 or more characters, two kinds of characters, no name, no common words), enforced by PAM and by the installer.
- **SSH for administrators** (members of `kestrel-admin` only, never root), chosen at install time; the console is the other place with a shell.

## Screenshots

| | |
|---|---|
| ![The installer's storage screen: two disks as a mirror](docs/img/install-05-storage-mirror.png) | ![The portal's app list](docs/img/portal-06-apps.png) |
| **Installer:** disks, layouts, optional encryption ([installation](docs/installation.md)) | **Web portal:** pair clients, start apps ([first steps](docs/first-steps.md)) |
| ![Browser streaming of the Input test app](docs/img/portal-08-stream-input-test.png) | ![ZFSBootMenu after an update](docs/img/update-05-zfsbootmenu.png) |
| **Browser streaming** of a session, software encoded in a VM ([streaming](docs/gaming-and-streaming.md)) | **Updates** as boot environments: pick the old one at boot ([updating](docs/updating.md)) |

The pictures are captures of a 0.2.0-beta system in QEMU virtual machines without a GPU, taken by the automated tests; the screens look the same in 0.3.x apart from details.

## Status

> **Beta, version 0.3.x. Handle with care.**
>
> **What has been tested.** The automated tests ran against real builds of the system in **QEMU virtual machines without a GPU**: installs from the ISO (UEFI and BIOS; single disk, encrypted mirror, RAID-Z1) and the boot afterwards, the portal, Moonlight pairing and software-encoded streaming with a Moonlight *protocol* test client (not a real Moonlight client), browser streaming with Chrome, single sign-on against a mock identity provider, updates with rollback and fail-over, and metering. A few things were also tried by hand on real machines: the GPU detection logic on an NVIDIA laptop GPU, the optional app images built and run by hand, the password rule against PAM, the lock-screen password check in real containers, and one multi-GPU machine (two Tesla M60 cards and a GTX 1650) on which streams rendered and encoded on the GTX 1650 once the GPU was chosen by hand.
>
> **What has not been tested.** A full run with a real NVIDIA GPU (NVENC encoding, GPU rendering through the streaming server, the driver mounts in session containers); Steam and Proton games (Steam was only seen to start and show its sign-in screen on a VM without a GPU); real Moonlight clients and gamepads; browsers other than Chrome; real identity providers (Keycloak, Entra ID, Authentik and Google were not tested, only a mock); systematic testing of the installer on bare metal or over a BMC console (the source documents only say that Kestrel was installed on one real machine outside the automated tests); latency and NAT/WAN paths; a desktop session with a real GPU; and the optional app images are not built by the automated tests on a freshly installed machine.
>
> The complete list is in [known limitations](docs/known-limitations.md). If something works or fails on your hardware, please tell us in an [issue](https://github.com/Maxsander123/Kestrel-OS/issues).

## Download

Releases are on the [Releases page](https://github.com/Maxsander123/Kestrel-OS/releases). While the major version is 0 every release is marked as a pre-release.

| File | Use |
|---|---|
| `kestrel-<version>-amd64.iso` | the installer ISO: write it to a USB stick or attach it to a VM, and install |
| `kestrel-<version>-amd64.img.zst` | a ready disk image (single disk, no encryption, UEFI or BIOS), for `dd` onto a disk |
| `kestrel-<version>-amd64.zfs.zst` | the update payload that `kestrel-update` receives; you do not need it to install |
| `SHA256SUMS` | checksums of the files of the release |
| `SHA256SUMS.minisig` | the minisign signature of `SHA256SUMS` |
| `kestrel-update-pubkey.pub` | the public minisign key that verifies the signature (minisign key id `E23C1F75A94A19AA`) |

A file above GitHub's 2 GiB asset limit is published in parts (`<file>.part-aa`, `<file>.part-ab`, ...); the release notes then show the command that joins them: `cat <file>.part-* > <file>`.

Verify before you write anything to a disk:

```sh
sha256sum -c SHA256SUMS --ignore-missing
minisign -Vm SHA256SUMS -p kestrel-update-pubkey.pub
```

## Quick start

1. **Write the ISO** to a USB stick (`sudo dd if=kestrel-<version>-amd64.iso of=/dev/sdX bs=4M conv=fsync status=progress`, with the right device) or attach it to a VM as a CD/DVD. **Secure Boot must be off.**
2. **Boot it** and choose *Install Kestrel OS* (or the serial console entry). Go through the installer: keyboard, network, disks and layout (everything on the selected disks is erased), optional encryption and quotas, host name, time zone, administrator (and SSH), optional single sign-on, summary, `yes`. Remove the medium and press Enter. All screens: [installation](docs/installation.md).
3. **First login** on the console with the administrator you created (or over SSH). `ip -brief address` shows the address.
4. **Open the portal** at `https://<address>/`. The certificate is self-signed, so the browser warns you once: compare the certificate's SHA-256 fingerprint with the one `sudo kestrel-portal -fingerprint` prints on the console, then continue. Sign in with a local account.
5. **Pair Moonlight**: add the machine in Moonlight by its IP address, note the four-digit PIN, enter it on the portal's *Pair a client* page. Or open an app in a browser tab from the *Browser* page. Details: [first steps](docs/first-steps.md).

The first start needs a network: the streaming server (about 0.9 GB) is downloaded in the background, and Steam (about 0.7 GB plus Valve's client) and the optional app images (about 8 GB, up to an hour) follow.

## Requirements

- x86_64, UEFI **or** legacy BIOS. **Secure Boot must be off** (the boot loader and the NVIDIA kernel modules are unsigned).
- One or more disks of **at least 16 GB**; every disk you select is erased.
- 2 GB of RAM for the installer (the streaming tests ran with 4 GB). The resource limits follow the hardware: a 4 vCPU / 8 GiB machine without a GPU is meant for one desktop user or up to three browser users at 720p and 30 fps ([resource limits](docs/resource-limits.md)).
- A network for the first start (downloads of the streaming server, Steam and the optional apps).
- An NVIDIA GPU for real gaming. Without one the machine streams with software rendering and x264; Steam without a GPU is untested and slow, and games need a GPU.
- On the client: a Moonlight client, or a browser with H.264 (Chrome is the tested one).

## Updating

```sh
sudo kestrel-update check
sudo kestrel-update apply --reboot
sudo kestrel-update list
sudo kestrel-update rollback
```

While the major version is 0, every release is a pre-release, so an installed machine only sees updates with `channel = prerelease` in `/etc/kestrel/update.conf`, and it needs the update source `github:Maxsander123/Kestrel-OS`. From 0.3.9-beta the image ships exactly that source and channel as the default, and administrators can also update from the portal (**Administration, System update**, see [updating](docs/updating.md#updating-from-the-portal)). **For images up to 0.3.8**, write these two lines into `/etc/kestrel/update.conf` (as root):

```
source = github:Maxsander123/Kestrel-OS
channel = prerelease
```

Everything about updates, trial boots, signatures and rollback: [updating](docs/updating.md).

## Documentation

The index is [docs/README.md](docs/README.md).

| | |
|---|---|
| [Installation](docs/installation.md) | installer screens, layouts, encryption, quotas, `install.yaml`, SSH |
| [First steps](docs/first-steps.md) | console login, the portal, the certificate, pairing, browser streaming |
| [Updating](docs/updating.md) | `kestrel-update`, `update.conf`, channels, sources, signatures, rollback |
| [Gaming and streaming](docs/gaming-and-streaming.md) | Moonlight, Steam, browser streaming, quality, input, ports |
| [Apps and desktops](docs/apps-and-desktops.md) | Brave, terminal, desktops, workstation, roles, App Center, the user name inside containers |
| [Resource limits](docs/resource-limits.md) | the hardware tiers, overrides, `kestrel-autotune --print` |
| [Passwords](docs/passwords.md) | the password rule and where it is enforced |
| [Accounts and SSO](docs/accounts-and-sso.md) | local accounts, roles, OIDC, the admin group |
| [NVIDIA and GPUs](docs/nvidia-and-gpus.md) | driver branches, `kestrel-gpud`, licensing |
| [Metering](docs/metering.md) | per-user usage ledger, metrics, retention |
| [Security](docs/security.md) | what is isolated from what, honest limits |
| [Troubleshooting and FAQ](docs/troubleshooting-faq.md) | ports, common problems |
| [Known limitations](docs/known-limitations.md) | everything not tested or not done |
| [Release notes](docs/release-notes.md) | changes in 0.3.x |

## Closed source

**The source code of Kestrel OS is not published.** This repository has releases, documentation and the issue tracker, and nothing else. No license is granted beyond what [LICENSE](LICENSE) says. We do not accept code contributions ([CONTRIBUTING.md](CONTRIBUTING.md)), but bug reports, feedback and corrections to the documentation are welcome as issues.

## Reporting a problem

Open a [GitHub issue](https://github.com/Maxsander123/Kestrel-OS/issues/new/choose) and include the version (`sudo kestrel-update list`), what you did, what you expected and what happened. **Security problems:** do not open a public issue; see [SECURITY.md](SECURITY.md).
