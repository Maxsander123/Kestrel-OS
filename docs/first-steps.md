# First steps

From the first boot to a stream. The portal, browser streaming and single sign-on pictures are captures of a VM booted from a disk image with the administrator `admin`; the example user is `alice`, the single sign-on user `carol`. The VM has no GPU.

## First boot and console login

After the reboot the firmware starts **ZFSBootMenu**. It counts down and boots the default boot environment (Enter boots at once). Press **Esc** during the countdown to see the menu of every boot environment; after an update you can pick an older one here ([updating](updating.md)).

![ZFSBootMenu counts down](img/boot-01-zfsbootmenu-countdown.png)

![ZFSBootMenu's menu](img/boot-02-zfsbootmenu.png)

On an encrypted pool the passphrase prompt comes first. Then the console shows the login prompt.

![The login prompt](img/boot-03-login.png)

Sign in with the administrator you created, on the console or over SSH. Root cannot log in. A few commands to know:

![zpool status](img/boot-04-zpool.png)

`ip -brief address` shows the address to open in a browser (the VM in the picture got an address from QEMU's network):

![ip -brief address](img/boot-05-address.png)

`sudo kestrel-update list` shows the boot environments (one, for now):

![sudo kestrel-update list](img/boot-07-update-list.png)

If the portal or Moonlight should work, the machine needs a network on its first start: the streaming server downloads in the background. `sudo kestrel-moonlight status` says where it is.

To add an account for somebody else: `sudo useradd -m -s /bin/bash alice && sudo kestrel-mkhome alice && sudo passwd alice` (the password must follow the [password rule](passwords.md)), or let them sign in with [single sign-on](accounts-and-sso.md#single-sign-on-oidc).

## Open the portal

Every installed system serves the **web portal** at `https://<address>/` (port 80 only redirects). Its certificate is **self-signed** and generated on the first start, so the browser warns you:

![The browser's certificate warning](img/portal-01-certificate-warning.png)

That is expected, once. To be sure that you reached your machine and not someone else, compare the certificate's SHA-256 fingerprint (in the browser's certificate details; in Chrome *Advanced*, then *Proceed to ... (unsafe)* once they match) with what the console prints:

![sudo kestrel-portal -fingerprint](img/boot-06-fingerprint.png)

Administrators also see the fingerprint on the portal's admin page. With your own certificate (`cert_file` and `key_file` in `/etc/kestrel/portal.toml`, readable by the portal's account; renew with `systemctl reload kestrel-portal`) the warning does not appear. `kestrel-portal -check` validates the file. ACME is not built in; use certbot or another client and point the two keys at its files.

Sign in with a local account (a regular account with a password and a login shell):

![The portal's sign-in page](img/portal-02-login.png)

![The dashboard](img/portal-03-dashboard.png)

The dashboard shows your sessions, your paired Moonlight clients and the storage (with the quotas) of your home and games datasets. The portal has no terminal, no shell and no file access of any kind. Sign-in sessions last 30 minutes idle and 12 hours at most; *Sign out everywhere* revokes every sign-in of your account.

## Pair Moonlight

Pairing binds a Moonlight client to **your** account: its sessions run as you, with your files.

**In the Moonlight client** (any platform; menus differ between clients):

1. Add the machine **by its IP address** (the portal's *Connect* page shows it). Moonlight does not find the machine by itself: the firewall does not allow mDNS discovery by default ([gaming and streaming](gaming-and-streaming.md#ports) says how to allow it).
2. Moonlight shows a **four-digit PIN** and waits.

**In the portal:** open *Pair a client*. The waiting request appears in the list (with the client's address); type the PIN and press *Pair*.

![Pair a client: the PIN is typed in the portal](img/portal-04-pair-waiting.png)

![The client is paired](img/portal-05-pair-done.png)

3. Moonlight now shows the machine's apps. Choose one and stream.

Always enter the PIN in the portal's *Pair a client* page (or with `sudo kestrel-moonlight pair <PIN>` on the console), never on the streaming server's own PIN page: only the portal binds the client to your account. A client paired another way stays **unbound**, runs as nobody, and apps that need a role are ended a few seconds after they start; that looks like Moonlight crashing on every app. If a device that was paired before shows as *unbound* in the admin overview, an administrator unpairs that entry and the device pairs again.

Only enter a PIN that Moonlight shows on **your own** device: whoever asks you for a PIN wants one of their devices paired with your account.

The tests pair a Moonlight *protocol* test client this way. A real Moonlight client, input devices, gamepads and a real GPU were not tested.

## Apps and sessions

![Apps](img/portal-06-apps.png)

Every paired client sees the same app list: **Steam** (the Steam Deck interface; Valve's client is downloaded on its first start and you accept Valve's agreement there) and, once their images are built, the optional apps ([apps and desktops](apps-and-desktops.md)). The *Start* button prepares a session; then choose the app in Moonlight and it joins that session. You can also start apps from Moonlight directly. A session always runs as you; **one app runs once per user at a time** (one home folder per app), in Moonlight and in the browser together.

The image also ships examples in `/usr/share/kestrel/gaming/apps.d/`: a **Test pattern** (a synthetic video and audio source), an **Input test** (a picture that lights a cell for every key, button and pointer position) and an XFCE desktop. Copy one to `/etc/kestrel/gaming/apps.d/<name>.toml` and run `sudo systemctl restart kestrel-wolf` to offer it (a restart ends running streams).

![Connect: address and ports](img/portal-10-connect.png)

The *Connect* page repeats the address and the ports a firewall between the client and the machine has to let through: TCP 47984, 47989, 48010 and UDP 47999, 48100, 48200 for Moonlight.

## Stream in the browser

No Moonlight needed: the *Browser* page streams the same sessions into a browser tab (H.264 video, Opus audio, keyboard, mouse, gamepads).

![Browser: the apps that can be streamed](img/portal-07-browser.png)

Click *Open in browser* next to an app, then *Start*. The first start of an app can take a while.

![Browser streaming: the Input test app](img/portal-08-stream-input-test.png)

The picture is a real stream of a machine **without a GPU** (software encoding); the cell for the held key `A` is lit. The Test pattern is a quick check of the path; the streaming server ends a session of an app without a compositor after about five seconds, so use the Input test for anything longer:

![Browser streaming: the Test pattern](img/portal-09-stream-test-pattern.png)

Controls: click the video to give it the keyboard; **Ctrl+Alt+Shift+Q** releases keyboard and pointer; **Esc** leaves *Mouse: pointer lock* (switch to it for games, which read relative motion); *Disconnect* leaves the app running and *Start* resumes it; *Stop app* ends it. More: [gaming and streaming](gaming-and-streaming.md#browser-streaming).

## The admin page

Members of `kestrel-admin` (for SSO accounts: the identity provider's admin group) see *Admin* in the navigation.

![The admin page](img/portal-11-admin.png)

It shows the portal's certificate with its fingerprint, the GPU report (`No NVIDIA GPU found` on a machine without one), every user with usage and quota, running sessions, paired clients, the state of the services, and buttons to stop a session or unpair a client; it also manages the Moonlight apps ([apps and desktops](apps-and-desktops.md#managing-apps-from-the-portal)) and the App Center catalog. The group is checked at every request: withdrawing it takes effect at once. The administration page of the picture is from a VM; roles, tiles and the App Center sections are newer than the screenshot.

## Where next

- Keep the system current: [updating](updating.md).
- Sign-in for a team: [accounts and SSO](accounts-and-sso.md).
- Something does not work: [troubleshooting](troubleshooting-faq.md).
