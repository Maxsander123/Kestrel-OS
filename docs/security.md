# Security

What is isolated from what, what the services run as, and where the limits are. This describes the intended design and what the automated tests checked; it is not an audit. The project is a beta and closed source, so you cannot review the code; treat the machine accordingly (do not expose it to the internet without thought). To report a vulnerability, see [SECURITY.md](../SECURITY.md).

## The front door

- The firewall (nftables) **drops everything inbound** except TCP 443 (portal; 80 only redirects), the Moonlight ports (TCP 47984, 47989, 48010; UDP 47999, 48100, 48200), UDP 50000 for browser streaming, and the SSH port you chose. The list is in [gaming and streaming](gaming-and-streaming.md#ports). Nothing from outside reaches an app container.
- The Moonlight ports are open to the whole network, which is how Moonlight works on a LAN. **Do not forward them from the internet**, and do not treat the portal as a tunnel for them. The firewall gives no protection between machines on the same network segment beyond the pairing itself.
- Secure Boot is unsupported, so the boot loader and the NVIDIA modules are unsigned. Physical or console access is out of scope of the protections below.

## Who can log in where

- **Shell:** only the console and SSH for members of `kestrel-admin`, never root. SSH is limited by key or password as configured, with few tries, no forwarding and a rate limit on new connections.
- **Portal:** local accounts (PAM) or single sign-on; password guessing is rate limited per client address and per account (an attacker who can reach the portal can lock an account out of the *portal* for ten minutes; the console is not affected); sign-in cookies are secure, HTTP-only and bound to the browser session, with idle and absolute timeouts; every form carries a CSRF token and origin checks; the pages load nothing from outside the machine and send a strict content security policy.
- **Single sign-on:** IdP tokens are validated strictly and never written to disk; local accounts keep working when the IdP is down, and nothing ever grants access on an error ([accounts and SSO](accounts-and-sso.md)).
- **Password rule** for local accounts: [passwords](passwords.md).

## What runs as whom

| Service | Runs as | Purpose and limits |
|---|---|---|
| Portal (`kestrel-portal`) | an unprivileged account with no shell, no home, no groups, and only the right to bind port 443 | parses web requests; sandboxed (read-only system, no access to user data, password files, Docker or the streaming server's state, no devices, a system call filter). It cannot act for anybody who is not signed in and cannot reach the streaming server's control interface. A compromised portal yields the sign-ins of users signed in at that moment, and the App Center's admin socket, not root. |
| Session helper (`kestrel-sessiond`) | root, sandboxed, with only the capabilities it needs | the privileged half of the portal. It speaks a **closed list of typed operations** over a socket, with no command, file, shell or proxy operation; it identifies the caller by a ticket it issued after a password check or an identity provider's code, and re-checks ownership and administrator rights on every call |
| Password check helper | root, started per sign-in attempt | one PAM check; the password arrives on its standard input, never in arguments or environment |
| Sign-in daemon (`kestrel-authd`) | root, sandboxed | OIDC flows and account provisioning; its sockets are root-only |
| Browser streamer (`kestrel-streamd`) | an account with no capabilities, no groups, no devices and no files | a Moonlight client of the streaming server on 127.0.0.1 and a WebRTC server on UDP 50000; its control socket answers root only. It is the smallest privilege because it parses what browsers send |
| Streaming server (Wolf) | root **inside its container**, which has the Docker socket | see limits below |
| Session containers | the **user's own uid and gid** | one container per app session; see below |
| Meter (`kestrel-meterd`) | root without capabilities, sandboxed | writes only its two directories |
| App Center service (`kestrel-store`) | sandboxed service | fetches, verifies and hands out files; runs nothing it downloads |

## Isolation between users

- **Each user streams as themselves**: the session container runs with the user's uid and gid, and mounts exactly `/srv/games/<user>/moonlight/<app>` (plus the NVIDIA driver, read-only, and devices): no other user's path, and not the user's real home dataset.
- The directory layout is arranged so that **no directory above an app home belongs to the user** (`/srv/games/<user>` is root-owned and readable by the user; `moonlight` is root-owned), so a user cannot swap a directory for a symlink to another user's data. The portal repairs this before every session and every 30 seconds for users with paired clients. This relies on every user having a private primary group.
- A Moonlight client that nobody has bound runs as `nobody` with an empty home.
- **Ownership checks:** every portal operation on clients and sessions first filters to the user's own; a foreign id is "not found". A user cannot see, unpair or stop another user's clients and sessions, and administrator operations need `kestrel-admin` membership, read at call time.
- **Roles** decide who may run which app, enforced in the portal and, for Moonlight, by a guard that ends unauthorised sessions within seconds ([apps and desktops](apps-and-desktops.md#roles)).
- **Resources:** per-user memory, CPU and process limits, a session limit, and ZFS quotas, on top of the [hardware-tier limits](resource-limits.md).
- **Pairing:** a PIN pairs the client that shows it, to the account that enters it. Wolf cannot say whose pending request is whose, so every signed-in user sees all waiting clients' addresses. Someone who talks a user into typing a PIN gets their own device bound to that user's account: enter only PINs you see on your own screen.

## The containers

| | Steam and the desktops | Terminal and workstation (Brave: no added capabilities, Docker's seccomp and AppArmor, private IPC, but Docker's normal bridge network) |
|---|---|---|
| Privilege | not privileged, but with `SYS_ADMIN`, `SYS_PTRACE`, `NET_ADMIN`, and seccomp and AppArmor unconfined: the upstream defaults that Steam's sandbox and gamescope need | all capabilities dropped except Docker's default set without `MKNOD` and `NET_RAW`; Docker's seccomp and AppArmor on |
| Network | Docker's bridge (no host network); a game cannot touch the machine's interfaces or firewall | the terminal's own bridge: the internet only, nothing on the machine or the LAN |
| IPC | shared with the streaming server | private |

Details of the terminal's isolation: [apps and desktops](apps-and-desktops.md#what-the-isolation-is).

## Honest limits

- **A compromise of the streaming server is root on the machine.** It creates the session containers through the Docker socket; that is how it works, not something added. The exposure is its network side: the HTTP, HTTPS and RTSP parsers and the pairing. Hardening such as a filtering proxy in front of the socket or rootless containers is not done.
- **Containers share the machine's kernel.** A game or a root user in a container that finds a kernel or runtime vulnerability is a step away from root on the machine. The desktops' containers are weaker than the terminal's; the workstation gives root in a container. This is not VM-grade isolation.
- **Root in the workstation can read the container's account database**, which holds the hash of the user's password when `SESSION_PASSWORD` is on (default); set it to `no` if you do not want that ([passwords](passwords.md)).
- A user with the `hardware` role can do what the GPU driver lets a root user do, for every user of the machine.
- **The App Center's roles are a filter, not a boundary**, and its admin socket is open to the portal's account: code running inside the portal process could change the catalog (the entries users install and run, as themselves, in their container) without an administrator signed in. An administrator-added entry downloads from an address the administrator chose.
- **Several users on one GPU share it**; limits are CPU, memory and processes, not GPU time or video memory.
- Not protected: someone with console or physical access, a malicious administrator, denial of service by a flood (there are rate limits and caps, not a DDoS defence), a kernel exploit in a session container.
- The self-signed portal certificate is trust on first use: compare the fingerprint once. HSTS is sent only with your own certificate.
- No audit log beyond the journal. Portal tickets and sessions are kept in memory: restarting the portal services signs everybody out.
- Updates are signed (minisign) and verified before anything is received; a key that is already in installed images cannot be changed for them. Signatures do not protect against being kept on an old release.

## Data

Per-user data lives on separate ZFS datasets (`rpool/home/<user>`, `rpool/games/<user>`), optionally encrypted with the whole pool (AES-256-GCM; **no recovery without the passphrase**). The metering ledger holds personal usage data, root-only ([metering](metering.md#retention-and-personal-data)).
