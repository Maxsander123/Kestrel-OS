# NVIDIA and GPUs

Every NVIDIA GPU generation is detected at boot and gets the best driver that works for it. The kernel modules are shipped with the system; nothing is compiled on your machine. 32-bit userspace libraries ship too, because Steam and Proton need them. **Secure Boot must be off** (the modules are unsigned).

> **Tested status.** The detection and the decision were unit-tested, and the decision was run in dry-run mode on a real NVIDIA laptop GPU (an RTX A500 Laptop GPU: classified as Ampere, branch `open`, CUDA and NVENC, no AV1). The boot tests ran in VMs without a GPU, where the modules of both branches are inserted into the kernel and refuse with "no device" as expected. **Loading the modules, `nvidia-smi`, Vulkan, EGL, NVENC and nouveau on a real GPU through the full stack are not verified.** One real multi-GPU machine was used by hand ([gaming and streaming](gaming-and-streaming.md#the-video-path)).

## Driver branches

| Branch | Driver | Kernel modules | GPUs | CUDA | NVENC |
|---|---|---|---|---|---|
| `open` | NVIDIA 595.112.07 | open | Turing, Ampere, Ada, Hopper, Blackwell and newer | yes | yes (AV1 on Ada, Blackwell) |
| `580` | NVIDIA 580.196.07 (long-lived branch) | proprietary | Maxwell, Pascal, Volta (and Turing to Ada when mixed with those) | yes | yes (not on GP100/GP108/GV100) |
| `nouveau` | in-kernel nouveau and Mesa | in-kernel | Kepler and older, and GPUs no NVIDIA branch can drive | no | no |

The versions are those at the time of writing; the release notes of a later release may list newer ones. The newest branch is for new cards (Blackwell needs a 570+ driver and the open modules). `580` is the last branch with Maxwell, Pascal and Volta, which need the proprietary modules. Kepler and older are not supported by any current NVIDIA branch; nouveau is the only option, a desktop-only driver (no CUDA, no NVENC); the end-of-life proprietary branches for them are not shipped.

The drivers are NVIDIA's official installers, unmodified, with the kernel modules built from NVIDIA's own source for the kernel of the system (Debian 13's 6.12). The kernel stays on 6.12; `ntsync` needs a newer kernel, which Proton can use but does not require.

## Licensing

- Redistribution of the driver is allowed for use with OSI-licensed kernels if the binary files are not modified and the agreement is provided; the system installs the libraries exactly as shipped and keeps NVIDIA's license text next to them.
- **GeForce and Titan software is not licensed for datacenter deployment, and NVIDIA's agreement forbids "commercial hosting services with the SOFTWARE".** Running Kestrel OS on your own machines for your own use is covered; offering remote gaming or desktops to third parties on GeForce cards may not be. That is a decision for the operator, not something the system can solve.
- Firmware for the GPU system processor is under the same license.

## How the branch is chosen

`kestrel-gpud` reads the PCI devices (vendor NVIDIA, display classes), maps each device ID to a chip and generation with an embedded table of about 1,370 devices (1990s to the RTX 50 series and datacenter parts), and chooses **one branch for the whole machine** (the kernel holds only one driver version):

- take the proprietary branch (`open`, then `580`) that drives the **most** GPUs; on a tie `open` wins;
- if neither drives any GPU, use `nouveau`;
- GPUs the chosen branch cannot drive are flagged, reported as `degraded` and handed to nouveau, best effort and untested on real hardware;
- GPUs bound to `vfio-pci` (passthrough) are reported but ignored.

Examples: Pascal + Volta: `580`. Ampere + Blackwell: `open`. Pascal + Ampere: `580`. Blackwell + Pascal: tie, `open`, the Pascal card falls back to nouveau. Unknown device IDs are classified by ID range (newer than anything known: `open`; the Maxwell to Volta range: `580`; below: nouveau) and reported with a warning.

## What happens at boot

`kestrel-gpud.service` runs once before the multi-user target: it scans PCI, picks the branch, blocks nouveau for an NVIDIA branch, loads the modules in order (`nvidia`, `nvidia-modeset`, `nvidia-uvm`, `nvidia-drm` with `modeset=1 fbdev=1`), points `/run/kestrel/nvidia` at the branch, creates the `/dev/nvidia*` nodes and writes **`/run/kestrel/gpu.json`**, even when something failed. A machine with no NVIDIA GPU (a VM, an AMD or Intel box) is not an error: nothing is loaded and `gpu.json` says `"status": "none"`. The service exits non-zero only when activation of a branch fails (`systemctl --failed`). A driver version cannot be swapped at runtime: the daemon then reports "reboot to switch drivers".

`gpu.json` has `status` (`none`, `ok`, `degraded`, `error`), the branch, driver version, kernel, the `warnings` and `error`, and per GPU: name, PCI address, chip, generation, which branch drives it, whether it is supported, the bound kernel driver, `graphics` (a VGA-class card, as opposed to a compute-mode "3D controller") and `cuda`, `nvenc` and `av1`. Those three capability flags are **derived from tables, not probed**: NVENC is on Maxwell and newer except the compute-only chips and the small GP108; AV1 encoding exists on Ada and Blackwell. `nvidia-smi` stays the ground truth. The portal's admin page shows the report.

Commands: `cat /run/kestrel/gpu.json`, `journalctl -u kestrel-gpud`, `kestrel-gpud --dry-run` (detection without changing anything), `nvidia-smi`.

## Without an NVIDIA GPU

The machine renders with Mesa (llvmpipe) and encodes with x264. Everything in the documentation works that way, but slowly under load, and the [resource limits](resource-limits.md) are tuned for it. Steam without a GPU is untested and games need a GPU.

## Known limits

- Secure Boot is unsupported, so the modules are not signed.
- The driver cannot be switched without a reboot; GPU hotplug (eGPU, hot-added VM GPUs) is not handled.
- Mixed machines that no single branch can drive run the leftover GPU on nouveau, a path only tested against a fake system. The nouveau branch ships no extra firmware, so Maxwell or newer cards that land on nouveau as a fallback will be limited.
- `nvidia-persistenced` is shipped but no service runs it, and suspend/resume handling of GPU memory is not configured; both matter for laptops.
- GeForce cards limit concurrent NVENC sessions (driver dependent, 8 at the time of writing).
- Both branches need a rebuild of the system image for security updates and new kernels, which means a new release.
- A datacenter card in compute mode (Tesla) may have no working OpenGL; see `GAMING_GPU` in [gaming and streaming](gaming-and-streaming.md#the-video-path).
