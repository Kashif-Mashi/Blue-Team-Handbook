# FTP Server Installation and Active-Mode Connection

[Back to assignments](../README.md)

---

## Assignment

Install and configure an FTP server on **CentOS Stream 9** using **vsftpd**, connect to it from a Windows Command Prompt client in **Active Mode**, and verify that a file can be listed and downloaded.

---

## Lab Environment

| Item | Value |
| :--- | :--- |
| Server OS | CentOS Stream 9 (`ns1.dns.test`) |
| Server IP | `192.168.56.10/24` on the Host-Only adapter `enp0s8` |
| NAT adapter | `enp0s3` (`10.2.2.15/24`) |
| FTP daemon | vsftpd 3.0.5 |
| Client | Windows Command Prompt (built-in `ftp.exe`) |
| Mode | Active Mode |

---

## Theory: Active Mode

FTP uses two TCP connections.

| Connection | Port | Who starts it |
| :--- | :--- | :--- |
| Control (login, commands) | Server port `21` | Client |
| Data (listing, file transfer) | Server port `20` to a client port | **Server** (in Active Mode) |

In **Active Mode** the client sends a `PORT` command that tells the server which local port to use. The server then connects **back** to the client from port 20. Because the server connects inward, a firewall on the client side can block the data connection. The login works (control connection) but `ls` or `get` fails.

In **Passive Mode** the client opens both connections, so this problem does not appear. The `ftp.exe` client used here is in Active Mode by default, which is why this lab shows the firewall problem.

---

## Step 1: SSH Login and Install vsftpd and the FTP Client

From Windows Command Prompt I connected to the server over SSH and installed the packages.

```bash
ssh kashif@192.168.56.10
ls
sudo dnf install -y vsftpd ftp
```

| Part | Meaning |
| :--- | :--- |
| `ssh kashif@192.168.56.10` | Remote login to the server as user `kashif` |
| `dnf install -y` | Install packages and answer yes automatically |
| `vsftpd` | The FTP server (daemon) |
| `ftp` | The command-line FTP client, used for testing on the server |

Notes from the screen:

* My first SSH attempt was to `192.168.56.101`, which timed out. That address was wrong. The server is `192.168.56.10`, and that one connected.
* `vsftpd` was already installed, so only the `ftp` client was added.

![SSH login and package install](Screenshots/2.png)

---

## Step 2: Enable and Check the Service

The `ftp` package finished installing. Then I enabled and started `vsftpd` and checked its status.

```bash
systemctl enable --now vsftpd
systemctl status vsftpd --no-pager
```

| Part | Meaning |
| :--- | :--- |
| `enable` | Start the service automatically at boot |
| `--now` | Also start it right now |
| `status --no-pager` | Show the service state without a scrolling pager |

The service shows **active (running)** (PID 3829) and is `enabled`.

![vsftpd installed, enabled and running](Screenshots/3.png)

---

## Step 3: Firewall, SELinux and vsftpd Configuration

```bash
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
sudo setsebool -P ftpd_full_access on
getsebool ftpd_full_access
sudo cp /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.bak
sudo tee -a /etc/vsftpd/vsftpd.conf >/dev/null <<'EOF'
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
allow_writeable_chroot=YES
EOF
```

| Command | Purpose |
| :--- | :--- |
| `firewall-cmd --permanent --add-service=ftp` | Allow FTP (port 21) through `firewalld`, saved permanently |
| `firewall-cmd --reload` | Apply the permanent rules now |
| `firewall-cmd --list-services` | Check that `ftp` is in the list |
| `setsebool -P ftpd_full_access on` | Let the FTP daemon access user files under SELinux. `-P` keeps it after reboot |
| `cp ... vsftpd.conf.bak` | Backup of the original config before changing it |
| `tee -a ... <<'EOF'` | Append the new settings to the config file |

Configuration directives added:

| Directive | Meaning |
| :--- | :--- |
| `anonymous_enable=NO` | Anonymous login is disabled |
| `local_enable=YES` | Local system users can log in |
| `write_enable=YES` | Users can upload and change files |
| `chroot_local_user=YES` | Each user is locked inside their home directory |
| `allow_writeable_chroot=YES` | Allows a writable home directory when chroot is on (vsftpd refuses it otherwise) |

Notes from the screen:

* The first `firewall-cmd` without `sudo` gave **Authorization failed**. Running it with `sudo` returned `success`.
* The list of services then shows `cockpit dhcpv6-client ftp ssh`.
* `getsebool ftpd_full_access` shows `ftpd_full_access --> on`.

![Firewall, SELinux and config commands](Screenshots/4.png)

---

## Step 4: Verify the Configuration and Port 21

```bash
sudo grep -nE '^(anonymous_enable|local_enable|write_enable|chroot_local_user|allow_writeable_chroot)=' /etc/vsftpd/vsftpd.conf
sudo systemctl restart vsftpd
echo "hello from centos ftp" > ~/ftp-test.txt
ls -la ~/ftp-test.txt
systemctl is-active vsftpd
ss -tlnp | grep :21
sudo firewall-cmd --list-all
ip -br addr
```

| Command | Purpose |
| :--- | :--- |
| `grep -nE '^(...)='` | Show the active lines of these directives with line numbers |
| `systemctl restart vsftpd` | Reload the service so the new config is used |
| `echo "..." > ~/ftp-test.txt` | Create a small test file (22 bytes) to download later |
| `systemctl is-active vsftpd` | Prints `active` if the service is running |
| `ss -tlnp \| grep :21` | Shows a process listening on TCP port 21 |
| `firewall-cmd --list-all` | Shows the active zone `public` with `ftp` allowed |
| `ip -br addr` | Short list of interface addresses |

What the output shows:

* `systemctl is-active vsftpd` prints `active`.
* `ss` shows `LISTEN` on `*:21`.
* The `public` zone is active on `enp0s3` and `enp0s8`, with services `cockpit dhcpv6-client ftp ssh`.
* `enp0s8` has `192.168.56.10/24`.
* `grep` shows each directive twice: lines 12, 15 and 18 (already present in the default file) and lines 127 to 131 (appended by `tee -a`). Both sets have the same values, so there is no conflict.

![Config check, port 21 and firewall zone](Screenshots/5.png)

---

## Step 5: First Test from Windows: Active Mode Is Blocked

From Windows Command Prompt I tested the connection.

```text
ping -n 3 192.168.56.101
ping -n 3 192.168.56.10
ftp 192.168.56.10
ls
```

| Command | Purpose |
| :--- | :--- |
| `ping -n 3 <IP>` | Send 3 ping packets to test reachability |
| `ftp 192.168.56.10` | Open an FTP control connection to the server |
| `ls` | List the remote directory (needs a data connection) |

Result:

* Ping to `192.168.56.101` timed out (100% loss), because that was the wrong address.
* Ping to `192.168.56.10` replied (0% loss).
* Login worked: `220 (vsFTPd 3.0.5)` then `230 Login successful`.
* `ls` printed `200 PORT command successful` and then **`425 Failed to establish connection`**.
* At the same time Windows Security asked: *Do you want to allow public and private networks to access this app?* for **File Transfer Program**.

This confirms the Active Mode behaviour: the control connection works, but the server cannot open the data connection back to the Windows client because Windows Firewall blocks it.

![Ping, login, 425 error and Windows Firewall prompt](Screenshots/7.png)

---

## Step 6: Allow the FTP Client in Windows Firewall and Transfer a File

I opened Command Prompt as Administrator and added an inbound rule for `ftp.exe`.

```text
netsh advfirewall firewall add rule name="Allow FTP Active Client" dir=in action=allow program="%SystemRoot%\System32\ftp.exe" enable=yes
ftp 192.168.56.10
ls
get ftp-test.txt C:\Users\Public\dl-test.txt
bye
```

| Part | Meaning |
| :--- | :--- |
| `netsh advfirewall firewall add rule` | Create a Windows Firewall rule |
| `name="Allow FTP Active Client"` | Name of the rule |
| `dir=in` | Applies to incoming connections (the server's data connection comes in) |
| `action=allow` | Allow the traffic |
| `program="...\ftp.exe"` | Only for the Windows FTP client program |
| `enable=yes` | Rule is active |
| `get <remote> <local>` | Download `ftp-test.txt` and save it as `C:\Users\Public\dl-test.txt` |
| `bye` | Close the FTP session |

Result:

* `netsh` printed `Ok.`
* Login: `230 Login successful`.
* `ls`: `150 Here comes the directory listing` then `226 Directory send OK`. The list includes `ftp-test.txt` and the home folders.
* `get`: `150 Opening BINARY mode data connection for ftp-test.txt (22 bytes)` then `226 Transfer complete`.
* `bye`: `221 Goodbye`.

![Rule added, listing and file download](Screenshots/6.png)

---

## Checklist

| Step | Result |
| :--- | :--- |
| Host-Only IP `192.168.56.10` confirmed | Done |
| vsftpd and ftp client installed | Done |
| vsftpd enabled and running | Done |
| `firewalld` allows `ftp` | Done |
| SELinux `ftpd_full_access` on | Done |
| Anonymous login disabled, local users allowed | Done |
| Port 21 listening | Done |
| Active Mode blocked by Windows Firewall (`425`) | Reproduced |
| Windows Firewall rule added for `ftp.exe` | Done |
| File listing and download over Active Mode | Done |

---

## Summary

The vsftpd server on CentOS Stream 9 accepts logins from local users only. In Active Mode the login succeeded but the directory listing failed with `425` until an inbound Windows Firewall rule for `ftp.exe` allowed the server's data connection. After the rule was added, `ls` and `get` worked.

**Note:** plain FTP sends the user name and password without encryption. For real use, a secure option such as SFTP or FTPS is better. This lab only demonstrates plain FTP.