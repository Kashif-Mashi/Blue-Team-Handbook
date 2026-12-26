# Samba Server Installation and Windows Client Connection

[Back to assignments](../README.md)

---

## Assignment

Install and configure a **Samba** file server on **CentOS Stream 9**, create a protected share, and connect to it from a Windows Command Prompt client by mapping it as a network drive.

---

## Lab Environment

| Item | Value |
| :--- | :--- |
| Server OS | CentOS Stream 9 (`ns1.dns.test`) |
| Server IP | `192.168.56.10/24` on the Host-Only adapter `enp0s8` |
| NAT adapter | `enp0s3` (`10.0.2.15/24`) |
| Samba version | 4.24.5 |
| Share name | `LabShare` |
| Shared folder | `/srv/samba/share` |
| Allowed user | `kashif` (Samba user) |
| Client | Windows Command Prompt, drive letter `Z:` |

---

## Theory: Samba and SMB

**SMB** (Server Message Block) is the protocol Windows uses for file and printer sharing. **Samba** is an open-source implementation of SMB for Linux, so a Linux server can share folders with Windows clients.

| Daemon | Job |
| :--- | :--- |
| `smbd` | File and print sharing (the SMB service) |
| `nmbd` | NetBIOS name service |

Three things must be right for a Linux share to work:

| Layer | What it controls |
| :--- | :--- |
| `firewalld` | The `samba` service must be allowed through the server firewall |
| SELinux | The shared folder needs the `samba_share_t` label, otherwise Samba cannot use it |
| Samba user | A user must exist in Samba's own password database (`smbpasswd`), separate from the Linux login password |

---

## Step 1: Check the Network Interfaces

I confirmed the Host-Only address of the server before configuring Samba.

```bash
ip a
```

`enp0s8` has `192.168.56.10/24`. This is the address the Windows client will use.

![ip a output](Screenshots/1.png)

---

## Step 2: Install the Samba Packages

```bash
sudo dnf install -y samba samba-client samba-common
sudo systemctl enable --now smb nmb
sudo systemctl status smb nmb --no-pager
```

| Part | Meaning |
| :--- | :--- |
| `dnf install -y` | Install packages and answer yes automatically |
| `samba` | The Samba server |
| `samba-client` | Client tools such as `smbclient` |
| `samba-common` | Shared files and libraries |
| `enable --now smb nmb` | Start both services now and at every boot |
| `status --no-pager` | Show the state of both services |

DNF resolved the dependencies and installed `samba` and `samba-client` (version 4.24.5-2.el9). It also upgraded related libraries such as `samba-common`, `libsmbclient` and the `sssd` packages. `samba-common` was already installed in an older version.

![Samba package installation](Screenshots/2.png)

---

## Step 3: Enable and Check the Services

The installation finished (`Complete!`). The system created the symlinks that start `smb.service` and `nmb.service` at boot.

`smb.service` shows **active (running)** with `Main PID: 5666` and the status `smbd: ready to serve connections...`.

![smb.service enabled and running](Screenshots/3.png)

---

## Step 4: Firewall, Shared Folder, SELinux and Samba User

```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
sudo mkdir -p /srv/samba/share
sudo chown -R kashif:kashif /srv/samba/share
sudo chmod 0770 /srv/samba/share
sudo semanage fcontext -a -t samba_share_t "/srv/samba/share(/.*)?" 2>/dev/null || sudo chcon -R -t samba_share_t /srv/samba/share
sudo restorecon -Rv /srv/samba/share
sudo smbpasswd -a kashif
sudo smbpasswd -e kashif
sudo pdbedit -L
```

| Command | Purpose |
| :--- | :--- |
| `firewall-cmd --permanent --add-service=samba` | Allow Samba through `firewalld`, saved permanently |
| `firewall-cmd --reload` | Apply the permanent rules now |
| `firewall-cmd --list-services` | Check that `samba` is in the list |
| `mkdir -p /srv/samba/share` | Create the shared folder (and parent folders if needed) |
| `chown -R kashif:kashif` | Make `kashif` the owner of the folder and its contents |
| `chmod 0770` | Owner and group get full access, others get none |
| `semanage fcontext -a -t samba_share_t "..."` | Record the SELinux label `samba_share_t` for this path and everything under it |
| `\|\| chcon -R -t samba_share_t` | Fallback: set the label directly if `semanage` fails |
| `restorecon -Rv` | Apply the recorded label to the real files (`-v` prints the change) |
| `smbpasswd -a kashif` | Add `kashif` to Samba's own user database and set the SMB password |
| `smbpasswd -e kashif` | Make sure the Samba account is enabled |
| `pdbedit -L` | List the Samba users |

What the output shows:

* `nmb.service` is **active (running)** (PID 5624).
* `firewall-cmd --list-services` shows `cockpit dhcpv6-client ftp samba ssh`. (`ftp` is there from the FTP lab.)
* `restorecon` reports: *Relabeled `/srv/samba/share` from `unconfined_u:object_r:var_t:s0` to `unconfined_u:object_r:samba_share_t:s0`*.
* `smbpasswd -a` printed `Added user kashif.` and `smbpasswd -e` printed `Enabled user kashif.` (I ran `-e` twice, with the same result.)
* `pdbedit -L` lists `kashif:1000:kashif`.

![Firewall, folder, SELinux and Samba user](Screenshots/4.png)

---

## Step 5: Add the Share to smb.conf

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo tee -a /etc/samba/smb.conf >/dev/null <<'EOF'

[LabShare]
    path = /srv/samba/share
    valid users = kashif
    browseable = yes
    writable = yes
    read only = no
    guest ok = no
EOF
testparm -s
sudo systemctl restart smb nmb
```

| Setting | Meaning |
| :--- | :--- |
| `[LabShare]` | The share name that Windows will use |
| `path` | The folder on the server that is shared |
| `valid users = kashif` | Only this user can open the share |
| `browseable = yes` | The share is visible in the share list |
| `writable = yes` / `read only = no` | The user can create and change files |
| `guest ok = no` | No anonymous (guest) access |

| Command | Purpose |
| :--- | :--- |
| `cp ... smb.conf.bak` | Backup of the original config |
| `tee -a` | Append the share block to the end of `smb.conf` |
| `testparm -s` | Check the config for errors and print the active settings |
| `systemctl restart smb nmb` | Reload both services so the new share is used |

`testparm` printed `Loaded services file OK.` and `Server role: ROLE_STANDALONE`. It also printed `Weak crypto is allowed by GnuTLS (e.g. NTLM as a compatibility fallback)`, which is an information message, not an error.

![smb.conf share block and testparm](Screenshots/5.png)

---

## Step 6: Verify the Loaded Share

```bash
testparm -s
```

The active configuration lists `[global]` (`security = USER`, `workgroup = SAMBA`), the default `[homes]`, `[printers]` and `[print$]` sections, and my new section:

```ini
[LabShare]
    path = /srv/samba/share
    read only = No
    valid users = kashif
```

`testparm` shows only the values that differ from the defaults, so `browseable`, `writable` and `guest ok = no` are not repeated here.

![testparm output with LabShare](Screenshots/6.png)

---

## Step 7: Connect from Windows and Test

From a Windows Command Prompt (run as Administrator) I mapped the share as drive `Z:`.

```text
net use Z: \\192.168.56.10\LabShare /user:kashif
net use \\192.168.56.10\IPC$ /delete
net use * /delete
net use Z: \\192.168.56.10\LabShare /user:kashif
dir Z:
echo hello samba > Z:\test.txt
type Z:\test.txt
```

| Command | Purpose |
| :--- | :--- |
| `net use Z: \\server\share /user:kashif` | Map the share to drive `Z:` using the Samba user `kashif` (Windows asks for the password) |
| `net use \\192.168.56.10\IPC$ /delete` | Remove a cached connection to the server, if any |
| `net use * /delete` | Remove all cached network connections |
| `dir Z:` | List the mapped drive |
| `echo hello samba > Z:\test.txt` | Write a test file to the share |
| `type Z:\test.txt` | Read the file back |

What happened, in order:

1. **First attempt:** the password prompt was answered and Windows returned **System error 86: The specified network password is not correct.** Because the drive was not mapped, `echo ... > Z:\test.txt` and `type Z:\test.txt` failed with *The system cannot find the path specified.*
2. **Clean-up:** `net use ...\IPC$ /delete` returned *The network connection could not be found*, and `net use * /delete` returned *There are no entries in the list*. So there was no old cached session.
3. **Second attempt:** the same `net use Z:` command, with the correct password, returned **The command completed successfully.**
4. `dir Z:` showed **Volume in drive Z is LabShare** with an empty directory (0 files, about 2 GB free).
5. `echo hello samba > Z:\test.txt` ran without an error, which confirms that the share is writable.

![Windows drive mapping and file test](Screenshots/7.png)

---

## Checklist

| Step | Result |
| :--- | :--- |
| Host-Only IP `192.168.56.10` confirmed | Done |
| `samba`, `samba-client`, `samba-common` installed | Done |
| `smb` and `nmb` enabled and running | Done |
| `firewalld` allows `samba` | Done |
| `/srv/samba/share` created, owner `kashif`, mode `0770` | Done |
| SELinux label `samba_share_t` applied | Done |
| Samba user `kashif` added and enabled | Done |
| `[LabShare]` added and checked with `testparm` | Done |
| Share mapped to `Z:` from Windows | Done (second attempt) |
| File written to the share | Done |

---

## Summary

Samba on CentOS Stream 9 shares `/srv/samba/share` as `LabShare`. Only the Samba user `kashif` can open it. After fixing a wrong password (`System error 86`), the share mapped to drive `Z:` on Windows and accepted a new file.