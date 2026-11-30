# Security policy

## Reporting a vulnerability

Please report security problems **privately**. Use GitHub's **"Report a vulnerability"** button on the [Security tab](https://github.com/Maxsander123/Kestrel-OS/security/advisories/new) of this repository, which opens a private security advisory that only you and the maintainers can see. **Do not open a public issue** for a vulnerability.

Kestrel OS is closed source, so reports are based on how the released system behaves.

### What to include

- the Kestrel OS version (`sudo kestrel-update list`) and how it was installed (ISO, disk image, virtual machine or bare metal);
- what the problem is and what an attacker gains (for example: read another user's files, run commands as another user, become root, bypass sign-in);
- the steps to reproduce it, and the configuration involved (without passwords, tokens, keys or other credentials: remove them before sending);
- relevant log lines (`journalctl -u <service>`), and whether you need the problem kept confidential until a fix is released.

### What to expect

This is a small project. We aim to acknowledge a report and tell you whether we can reproduce it, but we make no promises about response times. We will tell you when a fixed release is out. We will credit you in the release notes if you wish.

There is **no bug bounty**, and no payment is offered for reports.

## Supported versions

Only the **latest release** is supported. Fixes are published as a new release; installed systems receive them with `kestrel-update` ([updating](docs/updating.md)). Older releases are not patched.

## Scope and known limits

The documentation lists known limitations and the design's honest limits: [security](docs/security.md) and [known limitations](docs/known-limitations.md). Behaviour described there as a limit (for example that containers share the machine's kernel, or that a compromise of the streaming server is root on the machine) is known; a way to make it worse, or a case the documentation claims is protected, is still worth reporting.
