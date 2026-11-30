# Gaming and streaming

Kestrel OS streams apps to **Moonlight** clients and to **browsers**. Both talk to the same sessions: the same apps, the same encoder path, the same per-user isolation and limits. Nothing needs a display, a desktop session or a login on the server.

> **Tested status.** Everything here was tested in virtual machines **without a GPU**, using a Moonlight protocol test client (it does not decode video or speak the input protocol) and Chrome for the browser path. **Not tested:** a real NVIDIA GPU with NVENC, Steam and Proton games, real Moonlight clients, gamepads, latency. See [known limitations](known-limitations.md).

## The streaming server

The streaming server is **Wolf** (an open-source Moonlight server from the Games on Whales project), run in a Docker container by `kestrel-wolf.service`. It is downloaded on the first start with a network (about 0.9 GB; the service retries every 30 seconds in the background and the boot does not wait for it). Steam (the upstream image, about 0.7 GB) is pulled when the system first needs it. Docker uses its ZFS storage driver on the dataset `rpool/docker`; Wolf's configuration, pairings and host key are on `rpool/wolf`. Both datasets live outside the boot environments, so updates keep them.

Useful commands:

```
sudo kestrel-moonlight status     service state, video path and why, images, tier and limits, waiting and paired clients
sudo kestrel-moonlight pending    clients that wait for a PIN
sudo kestrel-moonlight clients    paired clients: id, uid, session home
sudo kestrel-moonlight unpair ID
sudo kestrel-moonlight pull       download the container images now
sudo kestrel-moonlight apps       build and register the optional apps now
```

`GAMING_ENABLE=no` in `/etc/kestrel/gaming.conf` makes the service exit at once and leaves Docker running. `journalctl -u kestrel-wolf -f` shows the download and the start.

## The video path

`kestrel-gpud` reports the GPU in `/run/kestrel/gpu.json` ([NVIDIA and GPUs](nvidia-and-gpus.md)); `kestrel-moonlight status` prints the decision and the reason.

| Situation | Path | Encoders |
|---|---|---|
| NVIDIA driver active, GPU with NVENC, a render node present | **`nvenc`**: GPU rendering, NVENC encoding (H.264, HEVC, AV1 on Ada and Blackwell) | NVENC first, software as fallback |
| NVIDIA GPU without NVENC (compute chips, GP108) or `ENCODER=software` | **`gpu-software`**: GPU rendering, x264/x265 | software only |
| no GPU, nouveau, a driver error, no render node, no report | **`software`**: Mesa rendering on the CPU (llvmpipe), x264/x265 | software only |

AV1 is only advertised when a hardware encoder for it exists. `ZERO_COPY=no` in `gaming.conf` switches off the GPU-memory path, the first thing to try when a new GPU generation or driver shows a broken picture (it is set automatically on the `gpu-software` path).

**Which GPU:** with several NVIDIA GPUs the automatic choice is the first one in graphics mode (a "VGA" PCI class) and, among those, the first with NVENC; a datacenter card in compute mode is used only when there is no GPU in graphics mode. `GAMING_GPU` in `gaming.conf` chooses another one by PCI address (`0000:05:00.0`, the domain may be left out) or by a part of its name (`1650`). On a machine with Tesla M60 cards next to a GTX 1650, the old automatic choice picked an M60 and every session start crashed Wolf's compositor; with `GAMING_GPU` set to the GTX 1650 the streams rendered and encoded on it. The automatic choice now prefers the graphics-mode GPU (tested with that machine's report in unit tests, not yet on the hardware). A machine with only compute-mode cards still renders on one of them; if the streaming server crashes with `CUDA_ERROR_INVALID_VALUE`, set `ZERO_COPY=no`.

## Pairing

1. In Moonlight add the machine by IP address. Moonlight shows a four digit PIN and waits.
2. Enter the PIN in the portal's *Pair a client* page ([first steps](first-steps.md#pair-moonlight)), or on the console: `sudo kestrel-moonlight pair 1234`.

`pair` waits (up to `--wait`, default 60 s) for the client to ask, hands the PIN to the server, waits for the client to finish the exchange and then **binds the new client to the user**: sessions of that client run as the user's uid and gid with `/srv/games/<user>/moonlight` as the base of their homes (`--user` selects another account). A wrong PIN binds nothing. The pairing state is on `rpool/wolf`.

## Apps

Moonlight shows one app list to every paired client; it comes from Steam and the files in `/etc/kestrel/gaming/apps.d/*.toml` (read in file name order). Who may *run* an app is decided by roles ([apps and desktops](apps-and-desktops.md#roles)): the portal's lists follow the roles, Moonlight's list cannot (an app a user may not run is still visible, and a launch of it is ended within seconds).

An app file looks like this:

```toml
[[app]]
title = "Desktop (XFCE)"
# compositor = true            # the server's virtual Wayland compositor (default true)
# roles = ["work"]             # only users with one of these roles (and administrators); none: everybody

[app.docker]                   # or [app.process] run_cmd = "..."
name = "WolfXFCE"
image = "ghcr.io/games-on-whales/xfce:edge"
env = ["GOW_REQUIRED_DEVICES=/dev/input/* /dev/dri/* /dev/nvidia*"]
# mounts = [...]  devices = [...]
# profile = "unprivileged" | "terminal" | "workstation"   container options generated by Kestrel
```

`compositor = false` is for synthetic streams only: in the pinned server image a session of an app without its virtual compositor ends about five seconds after it started. A file that does not parse stops the service with the file name in the log rather than being ignored. Apps with a container get the NVIDIA driver mounts on the GPU paths and hardened container options automatically; a `profile` names other options ([apps and desktops](apps-and-desktops.md#what-the-isolation-is)). Administrators can also add and remove apps on the portal's admin page.

Changes to the app list apply when `kestrel-wolf` restarts, which **ends every running stream**.

## Steam

Valve's client may not be redistributed, so Kestrel OS does not ship it. On its first start the Steam launcher in the upstream image downloads the client into the session's home, and **the Steam client shows Valve's Subscriber Agreement to the user**, who accepts it or not in Steam's own UI. Kestrel never accepts it on anyone's behalf.

- The Steam app is the Steam Deck interface (`steam -gamepadui`). Proton from Steam, and 32-bit libraries for it, are available. The session home is `/srv/games/<user>/moonlight/Steam` on the user's own games dataset (recordsize 1M, lz4, with the user's quota), so the client, the Proton prefixes and the library live there.
- **Steam is ready after boot.** To spare the first user a black screen of minutes, `kestrel-apps.service` pulls the Steam image after every boot and, once, runs the Steam launcher in a throw-away container to download Valve's client into a seed (`/srv/games/.steam-seed`, about 1.5 GB; `READY` appears there when done). Sessions copy the seed into the user's home when it has no client yet. This is `STEAM_SEED=yes`, the default; `journalctl -u kestrel-apps` shows what it did. The seed holds no login and no machine identity.
- `STEAM_COMPOSITOR=auto` (default) uses gamescope when the host has a DRM render node and sway on a machine without one (gamescope needs a Vulkan device with DRM format modifiers; on a machine without a GPU the only device is the CPU renderer, and the container would end after a few seconds). `gamescope` or `sway` force one. `STEAM_FLAGS` changes the launch flags; `STEAM_ROLES` limits Steam to users with a role (none by default).
- **Without a GPU:** the Steam client was seen to start, download itself and show its sign-in screen on a VM without a GPU, by hand and slowly. **Games need a GPU:** Windows games run through Proton (Direct3D translated to Vulkan) and a machine without a render node only has a CPU Vulkan device; a 3D game started that way ran for seconds and left no usable window.
- **With a GPU: untested.** Expect to test it yourself.

## Browser streaming

The portal's *Browser* page opens an app of your session in a browser tab: H.264 video, Opus audio, keyboard, mouse (relative motion with pointer lock for games), wheel and gamepads (the browser's Gamepad API). It streams the same session that Moonlight would, through `kestrel-streamd`, which is itself a Moonlight client of the local server and forwards the encoded video and audio without transcoding, over WebRTC.

1. *Open in browser* next to an app opens the stream page; *Start* connects.
2. The first start of an app can take a while (the server pulls the app's container image). A message such as "the streaming service is not ready yet" means: press *Start* again after a minute.
3. *Disconnect* or closing the tab leaves the app running, *Start* resumes it, *Stop app* ends it. A second browser of the same user takes over the first.

Controls: click the video to give it the keyboard; **Ctrl+Alt+Shift+Q** releases keyboard and pointer; **Esc** leaves pointer lock; **F2** shows statistics; **F** toggles full screen. Click the page once for sound (browsers keep audio muted until a click). Browsers expose a gamepad only after its first button press.

**Tested:** Chrome only (video, audio, keyboard, mouse, gamepad messages, two users, against a VM without a GPU). **Not tested:** Firefox and Safari (expected to work), a physical gamepad or rumble, latency, NAT and WAN paths, a real GPU.

### Quality settings

The quality menu offers *Fit window* (the default: the stream size follows the stage in the page, 30 fps, about 0.16 bit per pixel) and fixed entries 720p30 (5 Mbit/s), 720p60 (8), 1080p30 (10) and 1080p60 (15). The portal clamps every request to the limits of `[limits]` in `/etc/kestrel/browser.toml` (`max_width`, `max_height`, `max_fps`, `max_bitrate_kbps`), which follow the hardware tier unless you write them ([resource limits](resource-limits.md)). The size is fixed per *Start*; changing quality means reconnecting. **H.264 only** (HEVC and AV1 are not offered), **stereo audio only**, IPv4 only.

On a machine without a GPU every stream is encoded on the CPU. A 4 vCPU / 8 GiB machine carries up to three browser users at 720p and 30 fps; a fourth makes all of them stutter. In Moonlight, choose **H.264, 720p, 30 fps** on such a machine: the server cannot force a client's codec, and HEVC and AV1 in software cost much more CPU.

### Configuration

`/etc/kestrel/browser.toml` (every key optional, commented defaults are shipped, unknown keys are an error; `kestrel-streamd -check` validates it; apply with `sudo systemctl restart kestrel-streamd kestrel-sessiond`, which ends running streams):

| Key | Default | Meaning |
|---|---|---|
| `[streamer] udp_port` | `50000` | the WebRTC media port (change the firewall file `/etc/nftables.d/52-kestrel-browser.nft` with it) |
| `[streamer] candidate_ips` | the address of the browser's HTTPS connection | IPv4 addresses announced to browsers (a public address behind NAT, a VPN address) |
| `[streamer] listen`, `wolf_host`, `max_sessions` | all addresses, `127.0.0.1`, `16` | where the UDP socket binds, where the server's Moonlight ports are, how many browser streams run at once |
| `[limits] ...` | by hardware tier | the most a page may ask for |
| `[[quality]]`, `default_quality`, `fit_window` | see above | the quality menu |
| `[[ice.servers]]` | none | STUN and TURN servers handed to the browser |

There is no TURN server built in; for firewalls that block UDP use an external one.

## Ports

The firewall drops everything inbound except what is listed here (and the SSH port you chose, if any).

| Port | Use |
|---|---|
| TCP 443 | the portal (TCP 80 only redirects to it); browser signalling is one POST on it |
| TCP 47989 | Moonlight HTTP: server info and the pairing steps (also Wolf's own PIN web page, which Kestrel OS does not use) |
| TCP 47984 | Moonlight HTTPS: app list, launch, cancel; every request needs the certificate of a paired client |
| TCP 48010 | RTSP: stream setup |
| UDP 47999 | control stream: input, gamepad, rumble |
| UDP 48100 | video (RTP) |
| UDP 48200 | audio (RTP, Opus) |
| UDP 50000 | WebRTC media of browser streams |

The rules are in `/etc/nftables.d/`. **mDNS is not opened**, so Moonlight does not find the machine on its own: add it by IP address. To get discovery, put `add rule inet kestrel input ip daddr 224.0.0.251 udp dport 5353 accept` and its IPv6 twin (`ip6 daddr ff02::fb`) into `/etc/nftables.d/60-mdns.nft` and reboot. Do not restart the `nftables` service on a running machine: it flushes the rules Docker added (apps would lose their network until Docker restarts). Do not expose these ports to the internet: the firewall gives no protection between machines on one network segment beyond the pairing itself.

## Input

Keyboard, mouse and gamepads reach the session as virtual devices created by the streaming server (`/dev/uinput` and `/dev/uhid`, group `input`). The control stream and the devices were not exercised by the automated tests with real clients; the browser path's messages and the server's virtual pad are tested with synthetic input. In the browser, keys are sent by physical position, so the layout of the machine in the session (US) decides what is typed; text input (IME, paste) is not wired in.

## One app at a time

One app runs once per user at a time, in Moonlight and in the browser together ("Another app is already running in your session"). Stop the running one (*Stop* on the Browser page or the dashboard), then open the other.

## Several users

Every user pairs their own clients and streams as themselves. NVENC on GeForce cards limits concurrent encode sessions (driver dependent, 8 at the time of writing), which caps the number of simultaneous users on the GPU path. Several users share one GPU: the per-user limits are CPU, memory and processes, not GPU time or video memory.
