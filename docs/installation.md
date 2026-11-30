# Installation

This page walks through the installer with a picture of every screen, explains the ZFS layouts, encryption, quotas, SSH and the unattended `install.yaml`. The pictures were taken in a virtual machine with the 0.2.0-beta installer; the screens of 0.3.x are the same in structure.

## Before you start

| | |
|---|---|
| Machine | x86_64, UEFI **or** legacy BIOS. **Secure Boot must be off**: the boot loader (ZFSBootMenu) and the NVIDIA kernel modules are not signed. |
| Disks | one or more of **at least 16 GB**. Every disk you select is erased. |
| Memory | 2 GB for the installer. |
| Network | DHCP or a static address. The installed system downloads the streaming server (about 0.9 GB) on its first start and Steam (about 0.7 GB) when first used. |

Download the ISO from the [Releases page](https://github.com/Maxsander123/Kestrel-OS/releases) and verify it ([updating](updating.md#verification) explains the signature, the short form is `sha256sum -c SHA256SUMS --ignore-missing`). Write it to a USB stick, or attach it to a VM as a CD/DVD:

```sh
sudo dd if=kestrel-<version>-amd64.iso of=/dev/sdX bs=4M conv=fsync status=progress
```

If a release file was published in parts, join them first (`cat kestrel-<version>-amd64.iso.part-* > kestrel-<version>-amd64.iso`) and check the joined file against `SHA256SUMS`.

## The boot menu

![The boot menu of the installer ISO](img/install-01-grub.png)

- **Install Kestrel OS** runs the installer on the screen (VGA, or a BMC's KVM).
- **Install Kestrel OS (serial console)** runs it on the first serial port, for installs over a serial line or serial-over-LAN. The console you install from becomes the primary console of the installed system (its boot menu and the encryption passphrase prompt).

The installer is a text UI: **up/down** move between fields, **left/right/space** change a value, **Enter** continues, **Esc** goes back. A rescue shell is on the second virtual console (Alt+F2). The installer's log is `/var/log/kestrel-installer.log`.

## Keyboard

![Keyboard layout](img/install-02-keyboard.png)

The layout applies to the installer (so that the passwords you type are the ones you get) and to the installed system.

## Network

![Network interfaces](img/install-03-network.png)

Every interface uses DHCP unless you switch it to *Static* and give an address with prefix length, a gateway and DNS servers.

## Storage

![Storage: the disks found](img/install-04-storage.png)

Give every disk a role with the space bar: *not used*, *Boot/OS*, or *Data 1* to *Data 4*. **The disks you use are erased.** A disk belongs to exactly one volume.

### Layouts

| Layout | Disks | Survives |
|---|---|---|
| `single` | 1 | no disk failure |
| `mirror` | 2+ | all but one disk failing |
| `raidz1` | 3+ | 1 disk failing |
| `raidz2` | 4+ | 2 disks failing |
| `raidz3` | 5+ | 3 disks failing |

![Storage: two disks as a mirror](img/install-05-storage-mirror.png)

Every Boot/OS disk gets its own EFI system partition with ZFSBootMenu (UEFI and BIOS), so the machine still boots when any single disk is gone.

### Boot/OS volume and data volumes

The **boot/OS volume** is the pool `rpool`: the system, `/home` and `/srv/games`. A **data volume** is a further ZFS pool on disks of its own, with its own layout, mounted at `/srv/<name>` (the first is `data`, then `data2`, and so on) or wherever `install.yaml` says. A typical machine: two SSDs as a mirror for Boot/OS, four hard disks as `raidz1` for Data.

- Data disks get one ZFS partition and no boot loader. The machine starts without them (the volume then fails to import and is skipped; everything else starts). The installer erases data disks together with the boot/OS disks, after one check of all of them.
- The mount point of a volume is the top dataset of its pool, owned by root: make folders for people with `sudo`. The per-user quotas concern `rpool/home` and `rpool/games` only.
- At boot, `/etc/kestrel/volumes.conf` (one line per volume: name, numeric pool id, mount point) tells `kestrel-volumes.service` what to import. It imports every pool **by its id**, unlocks it when it is encrypted and `zfs-mount.service` mounts it. A missing volume is reported by `systemctl status kestrel-volumes` and `journalctl -u kestrel-volumes`. `volumes.conf` and the key files are carried into every new boot environment by `kestrel-update`.
- Volume names must not be `rpool`, a ZFS word (`mirror`, `raidz1`, `spare`, `log`, ...) or taken. The installer refuses to start while a disk that it is **not** erasing holds a pool with the name of one of the pools it creates (typically an earlier installation): the new system could not choose between them at boot. Add that disk to the install or erase it first.
- To add a volume to an installed machine, create the pool yourself (`zpool create -o cachefile=none ...`) and add a line `name pool-id mountpoint` to `/etc/kestrel/volumes.conf` (`zpool get -H -o value guid <name>` prints the id). For an encrypted pool use `keylocation=file:///etc/kestrel/volumes/<name>.key`, as the installer does.

### Encryption

ZFS native encryption (AES-256-GCM) of the whole pool, all volumes with the same passphrase of at least eight characters. ZFSBootMenu asks for it once per boot (with UEFI on the VGA console); the system then unlocks with a key file inside the encrypted pool, and every data volume has a key file `/etc/kestrel/volumes/<name>.key` (mode 0400, root only) in the encrypted boot/OS volume. **There is no way to recover the data without the passphrase.**

![Storage: encryption switched on](img/install-06-storage-encryption.png)

### Quotas

The last two fields set optional **quotas per user** for the home and games datasets (for example `200G` and `1T`; empty means none).

![Storage: per-user quotas](img/install-07-storage-quotas.png)

## System and administrator

![System: host name, time zone, administrator](img/install-08-system.png)

The host name (default `kestrel`), the time zone, and the local administrator. The administrator is a member of `kestrel-admin` and uses `sudo`; the root account is locked. The administrator's password must follow the [password rule](passwords.md); the screen says why a password is refused. The name may not be a name of the system: `root` and the other system accounts, the groups of the image (`docker`, `render`, `video`, `input`, `sudo`, ...), `sso` (typing it at the login prompt starts single sign-on) and anything starting with `kestrel-` or `systemd-`.

The same screen sets up SSH, see [below](#ssh-administration-over-the-network).

## Single sign-on (optional)

![Single sign-on, off by default](img/install-09-sso.png)

Leave it off, or switch it on and enter the issuer URL and client ID of your OpenID Connect provider, and the group that gets administrator rights.

![Single sign-on filled in](img/install-10-sso-filled.png)

(The picture uses `idp.example.com` to show the form.) Local accounts keep working whatever you choose, and you can configure SSO later in `/etc/kestrel/auth.toml` ([accounts and SSO](accounts-and-sso.md)).

## Summary and installation

![Summary](img/install-11-summary.png)

The summary lists what will happen. Type `yes` and press Enter: **the selected disks are erased.**

![The installation is running](img/install-12-progress.png)

![Installation complete](img/install-13-done.png)

When it says *Installation complete*, remove the installation medium and press Enter. The installer restarts the machine itself (it asks the kernel directly, which needs nothing from the medium that was just removed), and the pool was exported before that screen. If a firmware does not reset, hold the power button: nothing is lost.

## Unattended install (`install.yaml`)

Give the installer an `install.yaml` and it installs without questions. It looks, in this order, at:

1. the kernel command line: `kestrel.autoinstall=/path/or/https://url/install.yaml`
2. QEMU fw_cfg: `-fw_cfg name=opt/kestrel/install.yaml,file=install.yaml`
3. a filesystem labelled `KESTREL-CFG` that contains `install.yaml` (for example a second USB stick)

Without `unattended: true` it still asks for `yes` before erasing disks.

```yaml
unattended: true            # skip the "erase disks?" confirmation
storage:
  layout: raidz1            # single | mirror | raidz1 | raidz2 | raidz3 (default: single for 1 disk)
  disks: [/dev/disk/by-id/ata-A, /dev/disk/by-id/ata-B, /dev/disk/by-id/ata-C]
  encryption:               # optional
    passphrase: "at least 8 characters"
  home_quota: 200G          # optional, per user
  games_quota: 2T           # optional, per user
  volumes:                  # optional: more volumes, each a pool on disks of its own
    - name: data            # pool name; default data, data2, ...
      layout: mirror        # same layouts; default single for one disk
      disks: [/dev/disk/by-id/ata-D, /dev/disk/by-id/ata-E]
      mountpoint: /srv/data # default /srv/<name>
system:
  hostname: gamebox         # default kestrel
  keyboard: de              # XKB layout, default us; variants like "de(nodeadkeys)"
  timezone: Europe/Berlin   # default UTC
admin:
  username: admin
  password_hash: "$6$..."   # or password: plain text (12+ characters, two kinds, no name: see passwords.md)
                            # make a hash with: openssl passwd -6
ssh:                        # optional; SSH is ON by default: port 22, the administrator's password
  enabled: true             # false: no sshd, no open port
  port: 2222                # 1-65535, default 22; not 80, 443 or a streaming port
  authorized_keys:          # optional: public keys of the administrator, no options in front
    - "ssh-ed25519 AAAAC3... my-laptop-key"
  password_login: false     # default: yes without keys, no with keys; false needs a key
network:                    # optional; interfaces not listed use DHCP
  interfaces:
    - name: enp1s0
      address: 192.168.1.10/24
      gateway: 192.168.1.1
      dns: [192.168.1.1, 9.9.9.9]
sso:                        # optional; only issuer and client_id are required
  issuer: https://idp.example.com/realms/kestrel
  client_id: kestrel
  admin_group: kestrel-admins      # IdP group that gets kestrel-admin (sudo)
  # client_secret: "..."           # confidential clients only (for example Google)
  # scopes: [openid, profile, email, groups]
  # username_claim: preferred_username
  # groups_claim: groups
  # allowed_groups: [players, kestrel-admins]
  # ca_pem: |                      # private CA of the IdP, installed as /etc/kestrel/idp-ca.pem
  #   -----BEGIN CERTIFICATE-----
finish: reboot              # reboot (default) | poweroff | none
```

Unknown keys are rejected and all problems are reported at once. Check a file without touching a disk with `kestrel-installer -config install.yaml -dry-run`. With `admin.password` the installer applies the password rule and stops before anything is written when it fails; an `admin.password_hash` cannot be checked.

![An unattended install on the screen](img/install-14-unattended.png)

The automated tests install this way (single disk, an encrypted mirror, RAID-Z1) and boot the result. All addresses, disk names and the host name above are examples.

## SSH (administration over the network)

Every installation has an OpenSSH server for administering the machine, **on by default** (port 22, the administrator's password). The *System* screen, or the `ssh:` block, switches it on or off, sets the **port**, takes an optional **public key** of the administrator and decides whether the **password** is accepted.

- **Who:** only members of `kestrel-admin`, never root. Everybody else is refused before a password is asked. No port, X11 or agent forwarding.
- **Keys:** the installer puts the administrator's public key into `/etc/ssh/authorized_keys.d/<user>`, a directory only root can write to; `~/.ssh/authorized_keys` works too. Giving a key turns password login off unless `password_login: true`; switching passwords off without a key is refused (nobody could log in).
- **Port:** 1 to 65535, not one of the portal's or the streaming server's (80, 443, 47984, 47989, 48010). The firewall opens exactly this port and drops new connections from an address that makes more than 6 a minute (after a burst of 10). A port other than 22 keeps automated scans out of the log; it is no protection by itself: the protection is a key and no password.
- **Off:** with `ssh: {enabled: false}` sshd never starts and no port is opened. The disk images have no installer, so they run no sshd.
- **Host keys** are made once, at the first start of sshd (every machine its own), and `kestrel-update` carries them, so clients do not see a changed key after an update. A reinstall makes new ones.
- **Changing the port later:** edit `Port` in `/etc/ssh/sshd_config.d/20-kestrel-install.conf` and the three `tcp dport` rules in `/etc/nftables.d/55-kestrel-ssh.nft`, then **reboot**. Do not restart the `nftables` service on a running machine: its rules start with a flush and would wipe the rules Docker added.

Connect with `ssh -l <administrator> <address>` (add `-p <port>` for another port).

## Disk image instead of the installer

The raw image (`.img.zst`) contains the same system on a single disk without encryption and boots with UEFI or BIOS:

```sh
zstd -dc kestrel-<version>-amd64.img.zst | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

On first boot the console asks for the initial administrator account. For unattended VMs the account can be passed as a systemd credential instead, for example with QEMU `-smbios type=11,value=io.systemd.credential:kestrel.admin=admin:<password hash>` (make the hash with `openssl passwd -6`). A VM image in qcow2 format is only published when it is small (at most 1 GiB), which it normally is not.

## If the installer or the first boot fails

See [troubleshooting](troubleshooting-faq.md#installation-and-boot). The usual causes: Secure Boot is on, a disk is under 16 GB, or another disk holds an old pool called `rpool`.
