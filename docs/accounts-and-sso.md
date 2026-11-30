# Accounts and single sign-on

## Local accounts

- **The administrator** is made by the installer (or at the first boot of a disk image). It is a member of `kestrel-admin` and uses `sudo`. The root account is locked.
- **Other users:** `sudo useradd -m -s /bin/bash alice && sudo kestrel-mkhome alice && sudo passwd alice`. `kestrel-mkhome` creates the ZFS datasets `rpool/home/<name>` and `rpool/games/<name>` with the default quotas from `/etc/kestrel/quota.conf`. Each user should have a private primary group (what `useradd` does here): the games directory is readable by the user's primary group.
- **Passwords** follow the [password rule](passwords.md).
- **Who can use the portal:** regular accounts (uid 1000 to 59999, with a login shell) that have a password. Accounts created by single sign-on have a locked password and can only sign in through SSO. `/etc/pam.d/kestrel-portal` can be changed (a second-factor module, `pam_faillock`); it is not shared with the console login or `sudo`.
- **Administrators** are the members of the local group `kestrel-admin`; for SSO accounts the identity provider decides ([below](#groups)). The group is checked on every portal request, so withdrawing it takes effect at once.
- **Roles** (who may run which app) are the local groups `kestrel-role-<name>`: [apps and desktops](apps-and-desktops.md#roles).
- **The console** (screen, BMC KVM, serial, VM console) and **SSH for administrators** are the only places with a shell. Root cannot log in anywhere. The other remote shell servers are forbidden. Remote sessions through Moonlight or the browser carry no shell, except in the optional terminal, desktop and workstation apps, which are for users with the matching roles.
- **Account names:** the installer, SSO and the first-boot prompt refuse names of the system: `root` and other system accounts, the groups of the image (`docker`, `render`, `video`, `input`, `sudo`, ...), `sso` and anything starting with `kestrel-` or `systemd-`.

The portal has no account self-service: no password change, no SSO linking.

## Single sign-on (OIDC)

Kestrel OS accepts local accounts and accounts of any standard OpenID Connect identity provider (IdP). At the **console**, users type `sso` and approve a code on their phone (the OAuth device flow). In the **portal**, the sign-in page offers *Sign in with SSO* (the authorization code flow with PKCE). Both use the same accounts. **Local accounts never depend on SSO**: if the IdP, the network or `kestrel-authd` is down, the normal password login works exactly as before.

> **Tested:** only against a mock identity provider, in virtual machines. **Keycloak, Entra ID, Authentik and Google were not tested**; the client settings below come from their documentation. Nobody has scanned the console's QR code with a phone from a real screen.

### At the console

Type `sso` as the login name. The screen shows an address and a code; open the address on any device, sign in and enter the code. Enter cancels. When the console is tall enough it also shows a QR code.

![Console login with sso: an address and a code](img/sso-01-console-device-flow.png)

A Linux virtual console cannot draw the half-block characters of the compact QR code, so there it is drawn with coloured spaces, which needs roughly 40 to 50 lines; the 80x25 text mode of a PC BIOS or QEMU shows only the address and the code. On a serial line or in a terminal emulator the compact code needs about 25 lines. Some providers (Entra ID) do not offer a complete URL, so there is no QR code at all.

![Signed in on the console](img/sso-02-console-signed-in.png)

The first sign-in creates the local account (locked password, ZFS datasets). Later, typing your account name starts the same flow and checks that the IdP identity is the one that owns that account. Administrators from the IdP re-authenticate through the IdP when they run `sudo` (same prompt); `sudo -n` and scripts without a terminal do not start a flow and fail. So revoking the admin grant at the IdP takes effect.

### In the portal

![The sign-in page with SSO](img/sso-03-portal-login.png)

![Signed in through the identity provider](img/sso-04-portal-signed-in.png)

The page shows "Sign in with SSO" only while `kestrel-authd` answers. The browser must reach the portal under the name in the redirect URL.

### Setting it up

1. Register an OIDC client at your IdP: a **public** client with the **device authorization grant** for the console, and for the portal an **authorization code** client with PKCE (public, or confidential with a secret) with the portal's exact redirect URL registered. Make sure the ID token carries a user name and, if you want groups, a groups claim.
2. Give Kestrel the issuer URL and client ID, either in the installer (the SSO screen or `sso:` in `install.yaml`) or by writing `/etc/kestrel/auth.toml` (mode 0600) and running `sudo systemctl restart kestrel-authd`.
3. Check it: `kestrel-authd -check` validates the file, contacts the IdP and shows the redirect URI. `journalctl -u kestrel-authd -f` shows sign-ins and refusals.

`kestrel-authd.service` only starts when `/etc/kestrel/auth.toml` exists. To turn SSO off: `systemctl disable --now kestrel-authd` or remove the file.

```toml
[oidc]
issuer    = "https://idp.example.com/realms/kestrel"   # required, https, exactly as in the discovery document
client_id = "kestrel"                                    # required

# --- optional, with their defaults ---
client_secret      = ""                    # only for confidential clients (for example Google)
client_secret_file = ""                    # alternative: read the secret from this file (mode 0600)
scopes             = ["openid", "profile", "email"]   # add "groups" if your IdP needs a scope for it
ca_file            = ""                    # extra PEM CA bundle trusted for the IdP's TLS (private CA)

username_claim     = "preferred_username"  # claim the login name is derived from
username_fallbacks = ["email"]             # tried in order when the claim is missing; [] disables
display_name_claim = "name"

groups_claim   = "groups"                  # claim with the user's groups; "a.b" walks nested objects
admin_group    = ""                        # IdP group that grants kestrel-admin (sudo); empty: nobody
allowed_groups = []                        # restrict sign-in to these groups (admin_group counts too)
require_claims = {}                        # for example { hd = "example.com" }
role_groups    = {}                        # app roles, role = IdP group: { work = "kestrel-work" }

login_name            = "sso"              # console login name that starts the flow
login_timeout_seconds = 300                # how long the user may take to approve (30..1800)

[oidc.group_map]                           # extra IdP group -> local group mappings
# gamers = "video"

[portal]                                   # for the portal's SSO sign-in
public_hostname = "kestrel.example.com"                        # what users type in the browser
redirect_url    = "https://kestrel.example.com/auth/callback"  # default: https://<public_hostname>/auth/callback
```

Unknown keys are ignored with a warning in the journal; an invalid file makes the service fail to start with all problems listed, and local logins are unaffected.

### Client settings per provider (from documentation, not tested)

**Keycloak:** a client with client authentication off (public). Console: enable **OAuth 2.0 Device Authorization Grant**. Portal: enable **Standard flow**, set *Valid redirect URIs* to the exact redirect URL and *Proof Key for Code Exchange Code Challenge Method* to `S256`. Issuer `https://<host>/realms/<realm>`. For groups add a **Group Membership** mapper (claim name `groups`); realm roles work with `groups_claim = "realm_access.roles"`.

**Microsoft Entra ID:** app registration with *Allow public client flows = Yes* (console); for the portal a redirect URI of platform *Mobile and desktop applications* or *Single-page application*, or *Web* plus a secret (`client_secret_file`). Issuer `https://login.microsoftonline.com/<tenant-id>/v2.0` (one tenant; the multi-tenant endpoints are not supported). Groups arrive as object IDs, so `admin_group` is the object ID; users in more than about 200 groups get an "overage" claim that is not resolved (use app roles with `groups_claim = "roles"`). Entra offers no complete URL, so no QR code.

**Authentik:** an OAuth2/OpenID provider with a public client type; the device code flow must be enabled (needs a version that supports it); the redirect URI as a *strict* entry. Issuer `https://<host>/application/o/<slug>/` with the trailing slash.

**Google:** an OAuth client of type "TVs and Limited Input devices" for the console and *Web application* for the portal, both with a `client_secret_file`; only the scopes `openid email profile`; issuer `https://accounts.google.com`. Google has no `preferred_username` and no groups: the name comes from the verified e-mail address. **Anyone with a Google account can complete such a flow**, so restrict it, for example `require_claims = { hd = "example.com" }`.

### Identity mapping

An account is identified by the pair (issuer, subject) of the ID token, not by its name, so a rename at the IdP does not move or duplicate the local account. The login name (on first login only) comes from `username_claim`, then the fallbacks; an e-mail claim is only used when it is verified. It is sanitized: only the part before the at sign of an address is kept, lower case with common accented letters transliterated, runs of other characters become one `_`, a leading digit or `-` gets a `u` prefix, cut to 31 characters. SSO never takes over an existing account: if the name is used by a local account, a group, a system account, a reserved name or an SSO account of another identity, the next free `name2`, `name3`, ... is used.

### Groups

- `admin_group`: IdP users in this group are members of `kestrel-admin` (full `sudo`). The membership is re-synchronized **at every login and every `sudo`**, so withdrawing the grant at the IdP takes effect at the user's next login. For SSO accounts the IdP alone controls `kestrel-admin`, even when `admin_group` is empty (then nobody gets it).
- `[oidc.group_map]`: further IdP groups to local groups, managed the same way. Only mapped groups are ever changed. Groups that grant system privileges (`root`, `sudo`, `shadow`, `adm`, `disk`, `docker`, ...) cannot be mapped.
- `allowed_groups` limits who may sign in; `require_claims` requires claims with given values.

### Roles from the identity provider

`role_groups = { work = "kestrel-work", gaming = "kestrel-players" }` maps roles to IdP groups. At every sign-in a user in the IdP group is put into the local group of the role, and one who is not is taken out, exactly as for `admin_group`. **A role with an entry here is the IdP's to give**: a grant made by hand for an SSO account is replaced at the next sign-in. A role without an entry is never touched. The installer does not write this key.

### Provisioning

On the first successful login: the account is created without a password, shell `/bin/bash`; the home and games datasets are created (with the default quotas) and the home populated from the skeleton; groups are synchronized; a state record without tokens is written under `/var/lib/kestrel/sso/`. Accounts are **not removed** when a user disappears from the IdP: without the IdP nobody can sign in as them, and running sessions are not terminated. To remove one: `userdel`, destroy the two datasets, and delete the state record and its index entry under `/var/lib/kestrel/sso/`.

### Things to know

- The IdP is trusted to authenticate its users and to say who is an administrator. A compromised IdP can sign in as any of its users and mint administrators; use `allowed_groups` and `require_claims`.
- Device flow social engineering: whoever stands at the console can start a sign-in and talk someone into approving the code. Approve only codes you started yourself.
- Revocation is per login: running sessions are not killed; new logins and `sudo` need the IdP's approval again.
- The system clock must be right (60 seconds of skew), or the journal shows "token expired" or "not valid yet".
- When SSO is not configured, `sso` is just an unknown user name and the stack falls through to the password prompt.
- Not implemented: Entra group overage, Graph or LDAP lookups, refresh tokens, logout and back-channel logout.
- The portal's sign-in for SSO is the browser flow with PKCE (S256) and a nonce; the ID token is verified against the issuer's keys (RS256, ES256, EdDSA only, issuer, audience, expiry, nonce). Neither the portal nor its helper ever sees a token or client secret.
