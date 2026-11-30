---
name: Bug report
about: Something does not work as documented
title: ""
labels: bug
assignees: ""
---

**Do not post passwords, tokens or keys. Security problems: see SECURITY.md, not here.**

## What happened

<!-- What you did, what you expected, what you got. -->

## Version

<!-- Output of: sudo kestrel-update list -->

## Setup

- Installed with: ISO / disk image
- Machine: bare metal / virtual machine (which hypervisor)
- CPUs and RAM:
- GPU (output of `cat /run/kestrel/gpu.json` or "none"):
- Disk layout: single / mirror / raidz, encrypted yes/no
- Client: Moonlight (which client and platform) / browser (which)
- Sign-in: local / single sign-on (which provider)

## Steps to reproduce

1.
2.
3.

## Logs

<!-- For example: journalctl -u kestrel-wolf -n 100, journalctl -u kestrel-portal -u kestrel-sessiond -n 100,
     sudo kestrel-moonlight status, /var/log/kestrel-update.log. Remove personal data first. -->

## Already checked

- [ ] I read [known limitations](https://github.com/Maxsander123/Kestrel-OS/blob/main/docs/known-limitations.md) and [troubleshooting](https://github.com/Maxsander123/Kestrel-OS/blob/main/docs/troubleshooting-faq.md)
