# Known limitations

Kestrel OS is a beta (0.3.x). This page collects what has **not been tested** and what is **not done**, taken from the status sections of the documentation. If a statement here is no longer true for your release, the release notes say so.

## How it was tested

The automated tests boot real builds in QEMU virtual machines **without a GPU** and check: installs from the ISO (UEFI and BIOS; single disk, encrypted mirror, RAID-Z1) and the boot afterwards; the portal; Moonlight pairing and streaming with a protocol test client that decodes nothing; browser streaming with Chrome; single sign-on against a mock identity provider; updates, rollback and fail-over; metering. Some items were also tried by hand on real machines, as noted below.

## Hardware

- **NVIDIA GPUs:** nothing NVIDIA-, NVENC- or driver-related has been verified end to end on a real GPU: loading the modules, `nvidia-smi`, Vulkan, EGL, NVENC encoding, GPU rendering through the streaming server's compositor, and the driver mounts in session containers. Only the detection logic ran against real PCI data (a laptop RTX A500), and one multi-GPU machine (two Tesla M60 cards and a GTX 1650) was used by hand, where the automatic GPU choice was wrong and has since been changed without being re-tested on that hardware.
- **Installer on real hardware:** no systematic test on bare metal or over a BMC console. (The source documents mention one real machine that Kestrel was installed on outside the automated tests.)
- **Secure Boot is unsupported**: the boot loader and the NVIDIA modules are unsigned.
- GPU hotplug is not handled; the driver cannot be switched without a reboot. Mixed machines that no single driver branch can drive run the leftover GPU on nouveau, which was only tested against a fake system, and without extra firmware.
- `nvidia-persistenced` and GPU memory suspend/resume handling are not configured.
- Only NVIDIA GPUs and software rendering are wired into streaming; Intel and AMD GPUs are not used by the streaming server.
- **NVIDIA licensing:** GeForce drivers on datacenter or hosting use are excluded by NVIDIA's license ([NVIDIA and GPUs](nvidia-and-gpus.md#licensing)).

## Streaming and games

- **Steam and Proton games** have not run on a real GPU. On a VM without a GPU Steam was seen to start, download its client and show its sign-in screen, by hand and slowly; **games need a GPU**, because without a render node the only Vulkan device is a CPU renderer. A Steam session on a seeded home in a Moonlight session was not seen. Whether Valve's Subscriber Agreement dialog appears as expected was not seen.
- **Real Moonlight clients** (Qt, Android, iOS), real input devices, **gamepads and rumble**, audio quality, latency, bitrate adaptation, HDR, 4K and several simultaneous sessions were not tested. The control stream (input) and the virtual devices were not exercised with a real client.
- **Browsers:** only Chrome was tested. Firefox and Safari are expected to work but were not run; Safari's handling of the H.264 profile is an open question. Keyboard lock in full screen, key layouts and IME were not tested. The browser path offers H.264 and stereo audio only, IPv4 only, no TURN server of its own, and text input (IME, paste) is not wired in.
- **NAT, WAN, TURN and IPv6** paths for browser streaming are documented, not tested.
- **One Moonlight app list for all users**: the streaming server has one list for every paired client. Moonlight users see apps they may not run (those sessions are ended within seconds). Per-user app lists are not possible without one server per user.
- One app runs once per user at a time, and the same app not twice (Moonlight and browser share its home folder).
- **NVENC session limit** on GeForce cards (driver dependent, 8 at the time of writing) caps concurrent users on the GPU path. Users share the GPU: no limits on GPU time or video memory.
- Software encoding is CPU bound: three simultaneous streams is the limit of a small 4 vCPU machine; the server cannot force a Moonlight client's codec.
- Moonlight stream egress is not metered per user.
- A session's home is on the user's **games** dataset; the real home dataset is not mounted into session containers.
- The server's own PIN page on port 47989 stays reachable (Kestrel OS does not use it; a client paired there is unbound).
- Pairing is serialised (one at a time) and pending requests are visible to every signed-in user.
- The upstream Steam container image comes from Games on Whales; whether that is acceptable for a product, or Kestrel builds its own, is undecided. Steam and the streaming server are downloaded on first use.
- Restarting the `nftables` service on a running machine removes Docker's NAT rules until Docker restarts; reboot instead.

## Apps and desktops

- The **optional app images** (Brave, terminal, XFCE, KDE Plasma, KDE workstation) were built and run by hand; the automated tests check the build-and-register logic on a stand-in image, not the real images, and not on a freshly installed machine.
- **Not verified:** that the terminal and Brave start on the streaming server's real display and appear in a Moonlight or browser stream (only a headless session was tried); that a private IPC namespace is enough for them; the terminal network unit and firewall rules on a booted image; a real GPU. **The KDE workstation was not started as a streaming session.** No desktop ran with a real GPU.
- The containers are **not VM-grade isolation** (shared kernel, no user namespace); see [security](security.md).
- The terminal network uses 172.29.8.0/24; a clash with your own network can only be avoided with the unit's override and is not a fully supported configuration.
- **Tiles on the admin page:** not tested against a live streaming server (that a new tile reaches a real Moonlight client and starts), nor that the restart works from the helper's sandbox on a booted machine.
- **Roles:** unit-tested against fakes; not seen against a live streaming server and a real client (the exact seconds a launch of a restricted app runs before the guard acts, what a client shows when its session is ended). The roles form of the portal on a booted machine should be checked (the helper's sandbox makes `/etc` read-only except the tile directory; the form writes the group file).
- **The App Center:** nothing ran in a real desktop session; the portal section was not looked at in a real browser; the mirror at scale and GitHub rate limits with many entries were not tested; nothing in the catalog was started, only unpacked (52 of the first 54 entries). Updates of installed apps are manual.
- **User name and lock-screen password in containers** (0.3.8-beta): checked against the images with throw-away accounts and passwords, but not through a full session with a Moonlight client or the browser; the KDE and XFCE lock screens themselves were not tested in a running stream.

## Accounts, sign-in and passwords

- **Real identity providers:** Keycloak, Entra ID, Authentik and Google were not tested; only a mock. Entra group overage is not resolved. The console's QR code was never scanned with a phone from a real screen.
- No account self-service in the portal (password change, SSO linking), no e-mail, no audit log beyond the journal. Tickets and portal sessions are in memory: restarting the portal services signs everybody out.
- The password rule is not enforced for anything that writes a hash directly (`chpasswd -e`, `usermod -p`, `/etc/shadow`) or for `admin.password_hash`. The PAM rule is a little weaker than the installer's. An image with the rule configured and a real `passwd` on it were not tested (a container was), nor the installer with a weak password in a VM.
- A deleted SSO account's data is not removed automatically.

## Updates

- The **boot loader** on the EFI partitions is not updated by `kestrel-update`.
- **Early-boot failures** (before systemd starts) are not rolled back automatically; pick the previous environment in ZFSBootMenu.
- ACLs and extended attributes are not carried; deleting a default file is not carried; edits to files that the image also changed are kept with a `.kestrel-new` note, not merged.
- `apply` needs about 2-4 GB free for the second boot environment. The rollback target is a single step.
- The release signing key shipped in installed images cannot be changed for machines that are already installed.
- Tested in VMs (plain, encrypted mirror), not on bare metal.

## Metering

- Not tested: a real GPU, real network rates, long-term accuracy, clock steps and power loss on real hardware, many users, a full ZFS pool, billing correctness (none exists). Prices and invoices are out of scope. Tail truncation of the ledger is only detectable with an externally kept head hash.

## Resource limits

- The tier thresholds (8 CPUs and 16 GiB for `medium`, 16 CPUs and 32 GiB for `large`) are heuristics. The values were tried with simulated hardware and unit tests, **not measured on machines of every tier**. The detected hardware is the machine's, not a cgroup's.

## Known inconsistencies in these documents

- The pictures show a 0.2.0-beta system and a portal admin page older than the roles, tiles and App Center sections.
- Where older text gives fixed numbers for the terminal and workstation limits, the tier values in [resource limits](resource-limits.md) are the current rule.
