# Resource limits that follow the hardware

(New in 0.3.8-beta.)

Kestrel OS runs on a 4 vCPU VPS without a GPU and on a server with a GPU. The two need opposite limits: on the VPS every stream is encoded in software (x264/x265 on the CPU), so a few users fill the machine; on a GPU machine or a big server limits would only get in the way. So a limit that the administrator did not write is no longer "unlimited": it is **decided by the hardware tier** that Kestrel detects at start. **A value you write yourself always wins.**

## What is detected

| What | From | Environment variable that replaces it (for trying a tier) |
|---|---|---|
| CPUs | the number of CPUs the system sees | `KESTREL_AUTOTUNE_CPUS` |
| RAM | `MemTotal` in `/proc/meminfo` | `KESTREL_AUTOTUNE_MEM_MIB` (MiB) |
| A GPU that can encode with NVENC | `/run/kestrel/gpu.json`, written by `kestrel-gpud` | `KESTREL_AUTOTUNE_NVENC` (`yes` or `no`) |

Anything that cannot be read counts as "no GPU": the software limits are the safe side. A machine that reports "16 GiB" really reports a little less, so the thresholds sit below the nominal sizes (15000 MiB for 16 GiB, 30000 MiB for 32 GiB).

## The tiers

| Tier | When | Meaning |
|---|---|---|
| `gpu` | a GPU with NVENC is present (whatever the CPUs and RAM) | the CPU does not encode, no CPU limits |
| `large` | no NVENC, 16+ CPUs and 30000+ MiB RAM (32 GiB) | software encoding on a big server: no limits |
| `medium` | no NVENC, 8+ CPUs and 15000+ MiB RAM (16 GiB) | software encoding with room to spare |
| `small` | everything else | software encoding, every CPU counts |

"half" below is half the CPUs, at least 1. "RAM x 0.38" is rounded to whole GiB, at least 1G.

| Value | small | medium | large | gpu |
|---|---|---|---|---|
| `APP_CPUS` (apps) | half | half | no limit | no limit |
| `APP_MEMORY_MAX` (apps) | 38% of RAM | 40% of RAM | no limit | 50% of RAM if RAM is under 30000 MiB, else no limit |
| `TERMINAL_CPUS`, `TERMINAL_MEMORY_MAX` | 1, 1G | 2, 4G | 2, 4G | 2, 4G (1, 1G if RAM is under 12000 MiB) |
| `WORKSTATION_CPUS` | as `APP_CPUS` | as `APP_CPUS` | half, but 4 to 16 | half, but 4 to 16 |
| `WORKSTATION_MEMORY_MAX` | as `APP_MEMORY_MAX` | as `APP_MEMORY_MAX` | 16G | 16G (as `APP_MEMORY_MAX` when that is set) |
| Browser `max_width` x `max_height` | 1280 x 720 | 1920 x 1080 | 1920 x 1080 | 1920 x 1080 |
| Browser `max_fps` | 30 | 30 | 60 | 60 |
| Browser `max_bitrate_kbps` | 6000 | 12000 | 30000 | 30000 |
| ZFS ARC (`zfs_arc_max`) | RAM / 8, at least 1024 MiB, only if RAM is 65536 MiB or less (same rule in every tier) | same | same | same |
| zram swap | RAM / 4, at most 4096 MiB, only if RAM is 17000 MiB or less (same rule in every tier) | same | same | same |

The terminal and the workstation apps were never unlimited, so they have numbers in every tier. ARC and zram depend on the RAM alone, not the tier: above 64 GiB the OS default cache is better, and a compressed swap is only set up for small machines (a GPU machine with 8 GiB gets one too).

### Where the numbers go

| Value | Applied by | Read from |
|---|---|---|
| App container limits (`APP_CPUS`, `APP_MEMORY_MAX`, `TERMINAL_*`, `WORKSTATION_*`) | `kestrel-moonlight`, when it writes the streaming server's configuration | `/etc/kestrel/gaming.conf` |
| Per-user session limits (`memory`, `cpus`, `pids` under `[limits]`) | `kestrel-sessiond` | `/etc/kestrel/portal.toml` |
| Browser stream limits (`max_width`, `max_height`, `max_fps`, `max_bitrate_kbps`) | `kestrel-sessiond`, which cuts the quality menu and clamps requests | `/etc/kestrel/browser.toml` |
| ZFS ARC size and zram swap | `kestrel-autotune` | `/etc/kestrel/autotune.conf` |

## Overriding

A value written by the administrator always wins, in every tier. Uncomment the key and set it:

- `gaming.conf`: `APP_CPUS=6`, `APP_MEMORY_MAX=12G`, ... An explicit `APP_CPUS=0` (or `APP_MEMORY_MAX=0`) stays **unlimited**: "0" is a decision, empty or commented out means "let the tier decide".
- `browser.toml`: `[limits] max_width`, `max_height`, `max_fps`, `max_bitrate_kbps`.
- `portal.toml`: `[limits] memory`, `cpus`, `pids` (per-account overrides: `[limits.users.<name>]`).
- `/etc/kestrel/autotune.conf`:

  | Key | Values | Meaning |
  |---|---|---|
  | `ENABLE` | `yes` (default), `no` | `no`: `kestrel-autotune` changes nothing (ARC and swap stay as the OS has them) |
  | `ZFS_ARC_MAX` | `auto` (default), `default`, a size such as `2G` | `auto`: the tier's value; `default`: leave the OS default; a size: that size |
  | `ZRAM` | `auto` (default), `off`, a number of MiB | `auto`: the tier's value; `off`: no compressed swap; a number: that many MiB |

Changes to `gaming.conf` apply when `kestrel-wolf` restarts, `browser.toml` and `portal.toml` when `kestrel-streamd` and `kestrel-sessiond` restart, and `autotune.conf` at the next boot (or run `kestrel-autotune` as root).

## Inspecting

```sh
kestrel-autotune --print        # detected hardware, the tier and every value
sudo kestrel-moonlight status   # the tier and the limits that apply now
```

To see what another machine would get, without being on it, simulate its hardware with the `KESTREL_AUTOTUNE_*` variables:

```sh
KESTREL_AUTOTUNE_CPUS=4 KESTREL_AUTOTUNE_MEM_MIB=8192 KESTREL_AUTOTUNE_NVENC=no kestrel-autotune --print
```

## Example: a 4 vCPU, 8 GiB VPS without a GPU

The small tier: apps get 2 CPUs and 3G, the terminal 1 CPU and 1G, browser streams at most 1280x720 at 30 fps and 6 Mbit/s, a 1024 MiB ZFS cache and a 2048 MiB zram swap (a real "8 GiB" VPS reports a little less, for example 7943 MiB, and then gets a 1985 MiB swap; the other numbers stay the same). This is meant for one desktop user or up to three browser users. The client should pick **H.264, 720p, 30 fps**: the encoder runs on the CPUs that the apps also need.

## Limits of this feature

- **Software encoding is CPU bound.** Autotune cannot make x264 cheaper; it only keeps apps from taking the CPUs that the streaming server needs to encode. Three simultaneous streams is the limit of a small VPS; a fourth makes all of them stutter.
- **The server cannot force the codec of a Moonlight client.** The client chooses H.264, HEVC or AV1; HEVC and AV1 in software cost much more CPU than H.264. The browser path offers H.264 only.
- **The thresholds are heuristics**, not measurements. 8 CPUs and 16 GiB for `medium` and 16 CPUs and 32 GiB for `large` are rules of thumb. Set the values yourself when your load is different.
- The detected hardware is the machine's, not a cgroup's: inside a VM with fewer CPUs than the host it counts what the VM sees. NVENC counts when `kestrel-gpud` reports it, not whether a session can still be opened (GeForce cards have a limit of concurrent encode sessions).
- The values were tried with simulated hardware (the variables above) and unit tests; they were **not measured on machines of every tier**.
