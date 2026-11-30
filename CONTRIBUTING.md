# Contributing

Kestrel OS is **closed source**. This repository holds releases, documentation and the issue tracker only, and there is no source code here to change. For that reason **we do not accept code contributions** (pull requests that add or change code are not reviewed), and no license to the source code is granted; see [LICENSE](LICENSE).

What we do welcome, as [issues](https://github.com/Maxsander123/Kestrel-OS/issues/new/choose):

- **Bug reports**: what you did, what you expected, what happened, the version (`sudo kestrel-update list`), and the hardware (CPU, RAM, GPU, VM or bare metal). Log lines help (`journalctl -u kestrel-wolf`, `journalctl -u kestrel-portal`, `/var/log/kestrel-update.log`, `/var/log/kestrel-installer.log`).
- **Test reports**: the documentation lists what has not been tested ([known limitations](docs/known-limitations.md)). Reports of what works or fails on a real GPU, a real Moonlight client, a real identity provider or bare metal are especially valuable.
- **Feedback and feature requests**: what you would like to do and why.
- **Documentation corrections**: a wrong command, a broken link, an unclear step. Say which page and what is wrong, and ideally what it should say. We apply the correction ourselves.

**Security problems** go through a private report, not an issue: see [SECURITY.md](SECURITY.md).

Please never post passwords, tokens, private keys or other credentials, and remove personal data from logs before attaching them.
