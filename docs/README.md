# Kestrel OS documentation

Documentation for people who have the ISO. For an overview, the status and the download, see the [project README](../README.md).

## Getting started

| Page | Content |
|---|---|
| [Installation](installation.md) | the installer screens, ZFS layouts, encryption, quotas, the SSO step, unattended `install.yaml`, SSH administration |
| [First steps](first-steps.md) | console login, the portal and its certificate, pairing Moonlight, browser streaming, the admin page |
| [Updating](updating.md) | `kestrel-update`, `update.conf`, channels and sources, signatures, trial boots and rollback, carried state |

## Using it

| Page | Content |
|---|---|
| [Gaming and streaming](gaming-and-streaming.md) | the video path, Moonlight, Steam, browser streaming, quality, ports, input |
| [Apps and desktops](apps-and-desktops.md) | Brave, terminal, KDE Plasma, XFCE, workstations, roles, portal-managed apps, the App Center, the user name and password inside containers |
| [Accounts and SSO](accounts-and-sso.md) | local accounts, OIDC single sign-on, groups, roles from the identity provider |
| [Passwords](passwords.md) | the password rule and where it is enforced |

## Administering it

| Page | Content |
|---|---|
| [Resource limits](resource-limits.md) | the hardware tiers, what they set, overrides, `kestrel-autotune --print` |
| [NVIDIA and GPUs](nvidia-and-gpus.md) | driver branches, `kestrel-gpud`, `gpu.json`, licensing |
| [Metering](metering.md) | per-user usage ledger, metrics, retention and personal data |
| [Security](security.md) | what is isolated from what, what runs as whom, honest limits |

## Help and status

| Page | Content |
|---|---|
| [Troubleshooting and FAQ](troubleshooting-faq.md) | ports and common problems |
| [Known limitations](known-limitations.md) | everything not tested or not done |
| [Release notes](release-notes.md) | changes in 0.3.x |

Reporting a problem: [GitHub Issues](https://github.com/Maxsander123/Kestrel-OS/issues); security problems: [SECURITY.md](../SECURITY.md). The project is closed source: see [CONTRIBUTING.md](../CONTRIBUTING.md).
