# xrdp Server Installation and Remote Desktop Connection

[Back to assignments](../README.md)

---

## Assignment

Install **xrdp** on **CentOS Stream 9**, enable it on TCP port 3389, allow it through the firewall, check SELinux, and start a Remote Desktop connection to the server from Windows using `mstsc`.

---

## Lab Environment

| Item | Value |
| :--- | :--- |
| Server OS | CentOS Stream 9 (`ns1.dns.test`) |
| Server IP | `192.168.56.10/24` on the Host-Only adapter `enp0s8` |
| RDP service | xrdp 0.10.7 on TCP port 3389 |
| Firewall | `firewalld` |
| SELinux | Enforcing |
| Client | Windows Remote Desktop Connection (`mstsc`) |

---

## Theory: RDP and xrdp

**RDP** (Remote Desktop Protocol) lets you see and control another computer's desktop over the network. Windows has an RDP client built in (`mstsc`). **xrdp** is an open-source RDP server for Linux, so a Windows machine can connect to a Linux server without extra client software.

| Part | Job |
| :--- | :--- |
| `xrdp` | The daemon that listens on TCP port 3389 and speaks RDP |
| `tigervnc-server-minimal` | Installed as a dependency; provides the VNC backend xrdp uses to run a session |
| EPEL | Extra repository where the `xrdp` package lives (it is not in the default CentOS repos) |

Three things must be right for a connection to work:

| Layer | What it controls |
| :--- | :--- |
| Service | `xrdp` must be running and listening on port 3389 |
| `firewalld` | The `rdp` service must be allowed through the server firewall |
| SELinux | Must not block the service. I checked its mode with `getenforce` |

---

## Step 1: Install the EPEL Repository

`xrdp` is not in the base repositories, so I installed `epel-release` first.

```bash
sudo dnf install -y epel-release
sudo dnf install -y xrdp
```

| Part | Meaning |
| :--- | :--- |
| `dnf install -y` | Install packages and answer yes automatically |
| `epel-release` | Adds the EPEL repository (Extra Packages for Enterprise Linux) |

DNF installed `epel-release-9-7.el9` and `epel-next-release` from `extras-common`, and imported the CentOS Extras SIG GPG key. It also printed a note that many EPEL packages need the CodeReady Builder (CRB) repository.

![Installing epel-release](Screenshots/1.png)

---

## Step 2: Install xrdp and Its Dependencies

The second `dnf install -y xrdp` resolved the package and its dependencies.

| Package | Version | Repository |
| :--- | :--- | :--- |
| `xrdp` | 1:0.10.7-1.el9 | `epel` |
| `dbus-x11` | 1:1.12.20-8.el9 | `appstream` |
| `imlib2` | 1.7.4-1.el9 | `epel` |
| `openh264` | 2.3.1-1.el9 | `epel-cisco-openh264` |
| `tigervnc-license` | 1.16.2-6.el9 | `appstream` |
| `tigervnc-server-minimal` | 1.16.2-6.el9 | `appstream` |

DNF installed 6 packages (2.5 MB download, 8.4 MB installed). It imported the EPEL 9 GPG key, and the transaction check and transaction test both succeeded.

![xrdp package resolution and download](Screenshots/2.png)

---

## Step 3: Enable xrdp, Open the Firewall and Check SELinux

```bash
rpm -q xrdp
sudo systemctl enable --now xrdp
sudo systemctl status xrdp --no-pager
ss -tlnp | grep 3389
sudo firewall-cmd --permanent --add-service=rdp
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
getenforce
sudo semanage port -l | grep 3389 || true
```

| Command | Meaning |
| :--- | :--- |
| `rpm -q xrdp` | Confirm the package is installed and show its version |
| `systemctl enable --now xrdp` | Start xrdp now and at every boot |
| `systemctl status xrdp --no-pager` | Show the service state |
| `ss -tlnp \| grep 3389` | Check that something is listening on TCP port 3389 |
| `firewall-cmd --permanent --add-service=rdp` | Allow the `rdp` service (port 3389) in the firewall permanently |
| `firewall-cmd --reload` | Apply the permanent rule |
| `firewall-cmd --list-services` | List all allowed services |
| `getenforce` | Show the SELinux mode |
| `semanage port -l \| grep 3389 \|\| true` | Look for port 3389 in the SELinux port list; `\|\| true` stops the command from reporting an error when grep finds nothing |

Results:

- `rpm -q xrdp` showed `xrdp-0.10.7-1.el9.x86_64`.
- `xrdp.service` is **enabled** and **active (running)** with main PID 6531. The log shows xrdp listening on port 3389 on `0.0.0.0`.
- `ss` shows `LISTEN` on `*:3389`.
- Both firewall commands returned `success`. The allowed services are `cockpit dhcpv6-client ftp rdp samba ssh`, so `rdp` is now included.
- `getenforce` returned `Enforcing`.
- The `semanage` command printed no line for port 3389. xrdp still started and listened on 3389 with SELinux in Enforcing mode.

![xrdp service, firewall and SELinux](Screenshots/3.png)

---

## Step 4: Start the Windows Remote Desktop Client

On the Windows machine I pressed `Win + R` and ran:

```
mstsc
```

`mstsc` is the Windows Remote Desktop Connection program.

![Run dialog with mstsc](Screenshots/4.png)

---

## Step 5: Open the Remote Desktop Connection Window

The Remote Desktop Connection window opened. The server address goes in the **Computer** field:

```
192.168.56.10
```

Clicking **Connect** starts the RDP session. The screenshot shows the client window before the address was typed.

![Remote Desktop Connection window](Screenshots/5.png)

---

## Step 6: Certificate Prompt

After clicking **Connect**, Windows showed a security warning: **The identity of the remote computer cannot be verified**.

| Item | Value |
| :--- | :--- |
| Requested remote computer | `192.168.56.10` |
| Name in the certificate | `XRDP` |
| Error 1 | The server name on the certificate is incorrect |
| Error 2 | The certificate is not from a trusted certifying authority |

This warning is expected. xrdp creates its own **self-signed certificate** named `XRDP`. The name does not match the IP address, and no public authority signed it. The prompt also shows that the Windows client reached the xrdp service on port 3389. Clicking **Yes** continues to the xrdp login screen.

![Certificate warning from xrdp](Screenshots/6.png)

---

## Checklist

| Task | Done |
| :--- | :---: |
| EPEL repository installed | Yes |
| xrdp 0.10.7 and dependencies installed | Yes |
| xrdp enabled and running | Yes |
| Listening on TCP port 3389 | Yes |
| `rdp` service allowed in firewalld | Yes |
| SELinux mode checked (Enforcing) | Yes |
| Windows `mstsc` client reached the server | Yes |

---

## Summary

I installed xrdp from EPEL on CentOS Stream 9, started it on TCP port 3389, opened the `rdp` service in firewalld, and confirmed SELinux was in Enforcing mode. From Windows, `mstsc` reached the server at `192.168.56.10`, and the certificate prompt for the self-signed `XRDP` certificate confirmed the connection. This README ends at that prompt. The xrdp login screen is not shown.