# Passwords of local accounts

(New in 0.3.8-beta.)

The password of a local account is also the password of the **lock screen** inside the user's app containers, and its hash is handed to those containers (`SESSION_PASSWORD` in `/etc/kestrel/gaming.conf`, see [apps and desktops](apps-and-desktops.md#the-password-of-the-account-for-the-lock-screen)). So Kestrel OS holds local passwords to a rule, and it holds a hash back until the password was set under that rule. Single sign-on accounts have no local password and are not concerned.

## The rule

| | |
|---|---|
| Length | at least **12** characters |
| Kinds | at least **two** of: lower case, upper case, digits, others (a space counts) |
| Runs | no character more than 3 times in a row (`aaaa`), no run of more than 4 consecutive characters (`abcde`, `12345`) |
| Name | not the user name, in any form |
| Words | none of `password`, `passwort`, `qwerty`, `qwertz`, `asdfgh`, `letmein`, `welcome`, `iloveyou`, `changeme`, `geheim`, `123456` anywhere in it |

A passphrase such as `correct horse battery staple` is fine; `Klaus!7` is not (too short). The installer's check says the same and adds a list of common passwords (`password1234`, `qwertz123`, ...) and a minimum of five different characters.

## Where it is enforced

- **On the machine, for every change** (`passwd`, `chpasswd`, also when an administrator sets someone else's password): the PAM module `pam_pwquality` in `/etc/pam.d/common-password`, with the numbers in `/etc/security/pwquality.conf`. It applies to root too.
- **In the installer**: the administrator's password, in the interactive installer (the *System* screen says why it is refused) and in an `install.yaml` (`admin.password`; the install stops before anything is written).
- **Not covered**: anything that writes a hash directly (`chpasswd -e`, `usermod -p`, editing `/etc/shadow`), a hash in `admin.password_hash` (nothing is known about the password behind it), and passwords that were set before the rule existed (see below).

## Old passwords are held back

The day on which the image was built is written to `/usr/share/kestrel/pwpolicy-since` (days since 1970). When a session starts, the machine hands the hash of an account to its containers only if the password was **changed on or after that day** (the third field of `/etc/shadow`). A password from before it (an account made by an older Kestrel OS, or kept across an update), an expired one (`chage -d 0`) and one without a date are held back: the lock screen of the container then has no password, as before, until the user sets a new one with `passwd`, which the rule checks. Nothing else changes for them; signing in at the portal and in Moonlight uses the password as always.

To bring everyone onto the rule at once: `sudo chage -d 0 <user>` makes the next login ask for a new password. A machine without the file holds nothing back.

## Settings

- `SESSION_PASSWORD=no` in `gaming.conf`: no hash is handed over and the lock screen of a container has no password. The rule in PAM and the installer stays: it is a rule for local accounts, not only for this feature.
- The numbers are in `/etc/security/pwquality.conf`; an administrator can change them there. `dictcheck` is **off** on purpose: it needs a dictionary that the system does not carry, and without it `pam_pwquality` refuses every password. Do not turn it on without adding one.

## What was checked

- The PAM rule, against the real PAM module in a throw-away Debian container on a real machine, with `chpasswd` as root: it refused `Klaus!7` (too short), `abcdefghijkl` (one kind), `password1234` and `Mein-Passwort-Hund-47` (forbidden word), a password with the user name and `aaaaaaaaaaaaB1` (repeats); it accepted `Tr0ckene-Wiese-91` and `correct horse battery staple`. The same test showed that `dictcheck = 1` without a dictionary refuses everything.
- Automated tests of the rule, the installer check, the *System* screen, and the hold-back rule (old, expired, undated, locked, no policy file).
- **Not checked:** a system image with this configuration (the tests used a container), a real `passwd` on such an image, the installer with a weak password in a VM, and a session started after a password change. The rule in PAM is a little weaker than the installer's (no list of common passwords, only the forbidden words).
