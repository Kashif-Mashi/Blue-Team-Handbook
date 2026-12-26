# SELinux in SNA (Security-Enhanced Linux)

[Back to SNA Curriculum](../README.md) | [Previous: Package Management](../07-Package-Management/README.md)

---

## 🎯 What You Will Learn

- The difference between **DAC (Discretionary Access Control)** and **MAC (Mandatory Access Control)**.
- The **3 types** of SELinux policies (`targeted`, `minimum`, `mls`).
- The **3 modes** of SELinux (`disabled`, `enforcing`, `permissive`) and how to check or change them.
- How to install `httpd` and manage SELinux using **11 essential commands** (`sestatus`, `getenforce`, `setenforce 0`, `ls -lZ`, `getsebool`, `id -Z`, `ps -eZ`, `setsebool`, `setsebool -P`, `chcon`, and `restorecon`).

---

## 1. What Is SELinux?

**SELinux (Security-Enhanced Linux)** is an extra security system built directly into the Linux kernel.

Think of normal Linux permissions as **locks on doors**. SELinux adds **security guards** who check *who* is opening the door and *what* they are allowed to do inside. Even if a hacker breaks into a service like a web server (`httpd`), SELinux stops that service from reading private user folders or system files it is not supposed to touch.

---

## 2. DAC vs. MAC

Linux uses two layers of access control: **DAC** first, then **MAC**.

```mermaid
flowchart LR
    REQ["Process or User<br/>requests file access"] --> DAC{"1. DAC Check<br/>(rwx permissions & owner)"}
    DAC -->|"Denied"| BLOCK1["Blocked by DAC"]
    DAC -->|"Allowed"| MAC{"2. MAC Check<br/>(SELinux Policy Rules)"}
    MAC -->|"Denied"| BLOCK2["Blocked by SELinux"]
    MAC -->|"Allowed"| ALLOW["Access Granted"]
```

| Feature | DAC (Discretionary Access Control) | MAC (Mandatory Access Control) |
| :--- | :--- | :--- |
| **How it works** | Standard Linux permissions (`rwx`, `chmod`, `chown`). | Kernel-enforced security policies (**SELinux**). |
| **Who controls access?** | The **file owner** decides who can read, write, or execute the file. | The **system security policy** decides what each process and user can access. |
| **Root user bypass?** | `root` can access almost everything. | Even `root` or a service running as `root` is restricted by SELinux rules. |
| **Example** | `chmod 755 index.html` | `httpd_t` process is only allowed to read files labeled `httpd_sys_content_t`. |

> **Key Rule:** Both DAC **and** MAC must say "Yes" before access is allowed. If DAC allows access (`chmod 777`) but SELinux denies it, the action is still **blocked**.

---

## 3. Types of SELinux (Policies)

SELinux uses a **policy** (a rulebook) to decide what is allowed. The policy type is set in `/etc/selinux/config` using `SELINUXTYPE=`.

```mermaid
flowchart TD
    POL["SELinux Policy Types"]
    POL --> T["1. targeted (Default)<br/>Protects specific network services<br/>(httpd, sshd, vsftpd, samba)"]
    POL --> M["2. minimum (Custom)<br/>Smaller targeted policy;<br/>only selected minimal services protected"]
    POL --> MLS["3. mls (Multi-Level Security)<br/>Strict clearance levels<br/>(e.g., Top Secret, Secret, Confidential)"]
```

| Policy Type | Description | When It Is Used |
| :--- | :--- | :--- |
| **1. `targeted` (Default)** | Only targeted system/network services (like `httpd`, `sshd`, `vsftpd`, `named`) are restricted by SELinux. Regular user sessions run unconfined. | Default on CentOS / RHEL servers. Best balance of security and usability. |
| **2. `minimum` (Custom)** | A stripped-down version of `targeted` where only a small, custom set of basic services is confined. | Lightweight or custom minimal environments. |
| **3. `mls` (Multi-Level Security)** | Strict military/government model using sensitivity levels and clearance labels (Bell-LaPadula model). | High-security government or defense systems. |

---

## 4. Modes of SELinux

SELinux can run in **3 modes**:

```mermaid
flowchart LR
    M1["1. disabled<br/>SELinux is OFF<br/>Nothing blocked, nothing logged"]
    M2["2. enforcing<br/>SELinux is ON<br/>Blocks violations AND logs them"]
    M3["3. permissive<br/>SELinux warns only<br/>Allows violations BUT logs them"]

    M2 <-->|"Temporary switch:<br/>setenforce 0 / setenforce 1"| M3
    M1 -.->|"Requires editing /etc/selinux/config<br/>and rebooting"| M2
```

| Mode | Blocks Unauthorized Actions? | Logs Denials? | Best Used For |
| :--- | :--- | :--- | :--- |
| **1. `disabled`** | No | No | Legacy environments where SELinux is completely turned off (not recommended). |
| **2. `enforcing`** | **Yes** | **Yes** | Normal production servers (default in CentOS / RHEL). |
| **3. `permissive`** | **No** | **Yes** | Troubleshooting — lets you see what SELinux *would* block in logs without breaking the app. |

### Checking Status and Switching Modes

- **Check full status (`sestatus`):** Shows current mode, config file mode, and policy type (`targeted`).
- **Check current mode (`getenforce`):** Prints `Enforcing`, `Permissive`, or `Disabled`.
- **Switch mode temporarily (`setenforce`):**
  - `sudo setenforce 0` -> Switches to **Permissive** mode (until next reboot).
  - `sudo setenforce 1` -> Switches to **Enforcing** mode (until next reboot).
- **Make mode changes permanent:** Edit `/etc/selinux/config` and change `SELINUX=enforcing` (or `permissive` / `disabled`), then reboot.

> **Note:** `setenforce` cannot switch to or from `disabled` mode — disabling or re-enabling SELinux always requires editing `/etc/selinux/config` and rebooting.

---

## 5. Prerequisite Package: Install `httpd`

To practice managing SELinux contexts and booleans in real life, install the Apache web server package (**`httpd`**) using `dnf`:

```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
```

Why `httpd`? Because `httpd` is confined by the `targeted` policy. By default, Apache is only allowed to read files labeled with the **`httpd_sys_content_t`** SELinux type (such as files inside `/var/www/html`).

```mermaid
flowchart LR
    PROC["Apache Process<br/>Context: httpd_t"] -->|"Allowed"| GOOD["/var/www/html/index.html<br/>Type: httpd_sys_content_t"]
    PROC -.->|"Blocked by SELinux"| BAD["/root/secret.txt<br/>Type: admin_home_t"]
```

---

## 6. Management of SELinux (11 Essential Commands)

Below are the 11 core commands used to inspect and manage SELinux on CentOS / RHEL.

### 1. `sestatus` — View Full SELinux Status
Shows whether SELinux is enabled, the current mode, the config file mode, and the active policy (`targeted`).
```bash
sestatus
```

### 2. `getenforce` — View Current Mode Only
Quickly prints a single word: `Enforcing`, `Permissive`, or `Disabled`.
```bash
getenforce
```

### 3. `setenforce 0` — Switch to Permissive Mode Temporarily
Temporarily sets SELinux to **Permissive** mode (`0`) for troubleshooting. Use `setenforce 1` to switch back to **Enforcing** mode (`1`). Resets after reboot.
```bash
sudo setenforce 0
getenforce   # Output: Permissive

sudo setenforce 1
getenforce   # Output: Enforcing
```

### 4. `ls -lZ` — View File SELinux Contexts
The `-Z` flag shows the SELinux security context (`user:role:type:level`) of files and directories.
```bash
ls -lZ /var/www/html
```
Example output:
```text
-rw-r--r--. 1 root root unconfined_u:object_r:httpd_sys_content_t:s0 120 Dec 26 13:00 index.html
```
Here, `httpd_sys_content_t` is the **type** that tells SELinux this file is web content readable by Apache.

### 5. `getsebool -a | grep ftp` — View SELinux Booleans
**Booleans** are simple ON/OFF switches in the SELinux policy that enable or disable extra features for a service without rewriting policies.
```bash
getsebool -a | grep ftp
```
This lists all FTP-related booleans (for example, `ftpd_anon_write --> off`, `ftpd_full_access --> off`). You can also filter for web booleans with `getsebool -a | grep httpd`.

### 6. `id -Z` — View Your User's SELinux Context
Displays the SELinux security context of your current logged-in user session.
```bash
id -Z
```
Example output:
```text
unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```

### 7. `ps -eZ` — View Process SELinux Contexts
Lists running processes along with their SELinux context. Combine with `grep` to inspect a specific daemon such as `httpd` (note that Linux commands are lowercase: `ps -eZ`).
```bash
ps -eZ | grep httpd
```
Example output:
```text
system_u:system_r:httpd_t:s0      1234 ?        00:00:00 httpd
```

### 8. `setsebool -P` — Change a Boolean Permanently
The `-P` (capital P) flag writes the boolean change to disk so it stays active **even after a reboot**.
```bash
# Example: permanently allow FTP full access
sudo setsebool -P ftpd_full_access on

# Example: permanently allow Apache (httpd) to make network connections
sudo setsebool -P httpd_can_network_connect on
```

### 9. `setsebool` — Change a Boolean Temporarily
Without `-P`, `setsebool` changes the boolean **only until the next reboot**.
```bash
# Temporarily allow FTP full access (resets on reboot)
sudo setsebool ftpd_full_access on
```

### 10. `chcon -t httpd_sys_content_t <path>` — Change File Context Temporarily
Changes the SELinux **type** label of a file or directory directly so a service like `httpd` can access it. Use `-R` for directories and everything inside them.
```bash
# Change context on a single file
sudo chcon -t httpd_sys_content_t /var/www/html/page.html

# Change context recursively on a custom web directory
sudo chcon -R -t httpd_sys_content_t /custom_web/
```
> **Note:** `chcon` changes are temporary and can be lost if the filesystem is relabeled or if `restorecon` runs. (For permanent custom paths, register the path with `semanage fcontext -a -t httpd_sys_content_t "/custom_web(/.*)?"` and then run `restorecon -rv /custom_web`.)

### 11. `restorecon -rv <path>` — Restore Default SELinux Contexts
Resets files and directories back to their official default SELinux context from the system policy (`-r` = recursive through subdirectories, `-v` = verbose output showing what changed).
```bash
# Restore default contexts on /var/www/html recursively and show changes
sudo restorecon -rv /var/www/html
```

---

## 7. Quick Command Cheat Sheet

| # | Command | Purpose | Temporary or Permanent? |
| :---: | :--- | :--- | :--- |
| 1 | `sestatus` | Show full SELinux status, mode, and policy | Read-only |
| 2 | `getenforce` | Show current SELinux mode only | Read-only |
| 3 | `sudo setenforce 0` | Switch to **Permissive** mode (`1` for Enforcing) | Temporary (until reboot) |
| 4 | `ls -lZ` | Show SELinux context of files/directories | Read-only |
| 5 | `getsebool -a \| grep ftp` | List SELinux booleans matching `ftp` | Read-only |
| 6 | `id -Z` | Show current user's SELinux context | Read-only |
| 7 | `ps -eZ` | Show SELinux context of running processes | Read-only |
| 8 | `sudo setsebool -P <bool> on` | Enable/disable a boolean **permanently** | **Permanent** |
| 9 | `sudo setsebool <bool> on` | Enable/disable a boolean **temporarily** | Temporary (until reboot) |
| 10 | `sudo chcon -t httpd_sys_content_t <path>` | Change SELinux type label on a file/folder | Temporary |
| 11 | `sudo restorecon -rv <path>` | Restore default SELinux labels recursively (`-r`) and verbosely (`-v`) | Restores policy default |
