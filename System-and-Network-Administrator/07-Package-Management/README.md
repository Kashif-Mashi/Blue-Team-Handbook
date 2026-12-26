# Package Management in CentOS (`rpm`, `yum`, and `dnf`)

[Back to SNA Curriculum](../README.md)

---

## 🎯 What You Will Learn

- What **package management** is and why Linux uses repositories instead of random installers.
- How the three CentOS / RHEL package tools — **`rpm`**, **`yum`**, and **`dnf`** — work together.
- When to use **`rpm`**, **`yum`**, or **`dnf`** with clear, easy-to-follow examples.

---

## 1. What Is a Package and a Repository?

In Windows, you usually download an `.exe` or `.msi` installer from a website. In **CentOS** and **Red Hat Enterprise Linux (RHEL)**, software comes as **`.rpm` packages** (Red Hat Package Manager files).

A `.rpm` package contains:
- The program files and configuration files.
- Metadata (version, description, and which other packages it needs to run).

Those "other needed packages" are called **dependencies**. For example, a web server might need a specific shared library to run. A **repository (repo)** is an online or local storage server that holds thousands of verified `.rpm` packages and their dependency lists.

```mermaid
flowchart LR
    USER["Administrator<br/>runs dnf or yum"] --> REPO["Software Repository<br/>(AppStream, BaseOS, EPEL)"]
    REPO -->|"Downloads package +<br/>missing dependencies"| CACHE["Local Package Cache<br/>(.rpm files)"]
    CACHE -->|"Passes .rpm files to"| RPM["RPM Engine<br/>(Installs files on disk)"]
    RPM --> DB["RPM Database<br/>(/var/lib/rpm)"]
```

---

## 2. The 3 Package Tools in CentOS: `rpm`, `yum`, and `dnf`

CentOS uses three main package tools. They are not rivals — they represent different layers and generations of the same system:

```mermaid
flowchart TD
    DNF["dnf (Dandified YUM)<br/>CentOS 8 / CentOS Stream 9<br/>High-level, fast, solves dependencies"]
    YUM["yum (Yellowdog Updater, Modified)<br/>CentOS 6 / CentOS 7<br/>High-level, solves dependencies"]
    RPM["rpm (Red Hat Package Manager)<br/>All CentOS / RHEL versions<br/>Low-level, installs single .rpm files"]

    DNF -->|"Calls underneath"| RPM
    YUM -->|"Calls underneath"| RPM
```

| Feature | `rpm` | `yum` | `dnf` |
| :--- | :--- | :--- | :--- |
| **Level** | Low-level tool | High-level tool | High-level tool |
| **Main OS Versions** | All CentOS / RHEL versions | CentOS 6 and CentOS 7 | CentOS 8, CentOS Stream 9, RHEL 8/9 |
| **Resolves Dependencies?** | **No** (manual only) | **Yes** (automatic) | **Yes** (automatic & faster) |
| **Uses Online Repositories?** | **No** (needs local `.rpm` file) | **Yes** | **Yes** |
| **Speed & Memory** | Very fast (single file) | Slower, uses more RAM | Faster, uses less RAM |
| **Notes** | Base engine under `yum` and `dnf` | Legacy standard | Modern replacement (`yum` links to `dnf` on CentOS 8/9) |

---

## 3. `rpm` — Low-Level Package Tool

`rpm` works directly on `.rpm` files that are already on your machine, and it checks the local **RPM database** (`/var/lib/rpm`) to see what is installed.

> **Important Limitation:** `rpm` does **not** download packages from the internet and does **not** automatically install missing dependencies. If a package needs another library, `rpm` stops and tells you what is missing.

### Common `rpm` Flags

| Flag | Meaning |
| :--- | :--- |
| `-i` | **Install** a new `.rpm` package |
| `-U` | **Upgrade** a package (or install it if not present) |
| `-e` | **Erase** (uninstall) a package |
| `-q` | **Query** (ask questions about installed packages) |
| `-v` | **Verbose** (show more details) |
| `-h` | **Hash** (print `#` progress bars during install) |

### Essential `rpm` Commands

```bash
# Install a local .rpm file with progress bar
sudo rpm -ivh package-name.rpm

# Upgrade an existing package (or install if missing)
sudo rpm -Uvh package-name.rpm

# Remove (erase) an installed package
sudo rpm -e httpd

# List all installed packages on the system
rpm -qa

# Search installed packages for "httpd"
rpm -qa | grep httpd

# Show detailed information about an installed package
rpm -qi httpd

# List all files installed by a package
rpm -ql httpd

# Find out which package owns a specific file
rpm -qf /etc/httpd/conf/httpd.conf

# Verify if any files from a package were modified or deleted
rpm -V httpd
```

---

## 4. `yum` — High-Level Manager (CentOS 6 / 7)

`yum` (**Yellowdog Updater, Modified**) was created to solve the biggest headache of `rpm`: **dependency hell**. Instead of hunting down 10 missing `.rpm` files by hand, `yum` checks configured repositories in `/etc/yum.repos.d/`, downloads the package and all its dependencies, and calls `rpm` to install them.

> **Good to know:** On CentOS 8 and CentOS Stream 9, typing `yum` still works because `/usr/bin/yum` is a shortcut (symbolic link) pointing to `dnf`.

### Essential `yum` Commands

```bash
# Install a package and all its dependencies
sudo yum install httpd

# Install without asking for confirmation (-y = yes)
sudo yum install -y httpd

# Remove a package and unused dependencies
sudo yum remove httpd

# Update all installed packages to the latest versions
sudo yum update

# Search repositories for a package by keyword
yum search apache

# Show package details (version, size, repository, description)
yum info httpd

# List all installed packages
yum list installed

# Show enabled repositories
yum repolist

# Clear cached repository data and packages
sudo yum clean all
```

---

## 5. `dnf` — Modern Package Manager (CentOS 8 / Stream 9)

`dnf` (**Dandified YUM**) is the modern replacement for `yum`. It keeps almost the exact same commands as `yum` so administrators do not have to relearn everything, while fixing `yum`'s slow speed and high memory usage using a faster dependency solver (`libsolv`).

```mermaid
flowchart LR
    CMD["sudo dnf install -y httpd"] --> META["1. Check repo metadata<br/>(/etc/yum.repos.d/)"]
    META --> DEPS["2. Solve dependencies<br/>(libsolv finds needed packages)"]
    DEPS --> DL["3. Download .rpm files<br/>and verify GPG signatures"]
    DL --> INST["4. Install via RPM<br/>and update RPM database"]
```

### Essential `dnf` Commands

```bash
# Install a package (example: Apache web server)
sudo dnf install -y httpd

# Remove a package
sudo dnf remove httpd

# Update a single package
sudo dnf upgrade httpd

# Update the entire system
sudo dnf upgrade -y

# Search for a package in repositories
dnf search httpd

# Show detailed package information
dnf info httpd

# Find which package provides a specific command or file
dnf provides /usr/sbin/semanage

# List enabled repositories
dnf repolist

# View package install/update history
dnf history

# Undo a previous dnf transaction by its ID number
sudo dnf history undo 5

# Install the EPEL repository (Extra Packages for Enterprise Linux)
sudo dnf install -y epel-release
```

---

## 6. Side-by-Side Command Comparison

| Task | `rpm` (Local `.rpm` / DB) | `yum` (CentOS 6/7) | `dnf` (CentOS 8 / Stream 9) |
| :--- | :--- | :--- | :--- |
| **Install package** | `rpm -ivh file.rpm` | `yum install pkg` | `dnf install pkg` |
| **Remove package** | `rpm -e pkg` | `yum remove pkg` | `dnf remove pkg` |
| **Update package** | `rpm -Uvh file.rpm` | `yum update pkg` | `dnf upgrade pkg` |
| **List installed** | `rpm -qa` | `yum list installed` | `dnf list installed` |
| **Package info** | `rpm -qi pkg` | `yum info pkg` | `dnf info pkg` |
| **Search repos** | *Not supported* | `yum search word` | `dnf search word` |
| **Find file owner** | `rpm -qf /path/file` | `yum provides /path/file` | `dnf provides /path/file` |

---

## 7. Quick Summary: Which One Should I Use?

1. **Use `dnf`** on modern CentOS Stream 9 / RHEL 8 & 9 for installing, updating, searching, and removing software.
2. **Use `yum`** when working on older CentOS 6 or CentOS 7 servers (the commands are nearly identical to `dnf`).
3. **Use `rpm`** when you want to inspect installed packages (`rpm -qa`, `rpm -qi`, `rpm -ql`, `rpm -qf`) or install a standalone offline `.rpm` file when no repository is available.

---

## 📝 Quick Practice Questions

1. **Why can `rpm -ivh` fail even when the `.rpm` file is valid?**
   <details>
   <summary>Answer</summary>
   Because `rpm` does not automatically download or install missing dependencies. You must either install the dependencies first or use `dnf install ./file.rpm` so `dnf` pulls them from repositories.
   </details>

2. **Which command finds out which package installed `/etc/httpd/conf/httpd.conf`?**
   <details>
   <summary>Answer</summary>
   <code>rpm -qf /etc/httpd/conf/httpd.conf</code> (or <code>dnf provides /etc/httpd/conf/httpd.conf</code>).
   </details>

3. **On CentOS Stream 9, what happens if you run `yum install httpd`?**
   <details>
   <summary>Answer</summary>
   It works normally because `yum` is a symbolic link to `dnf` on CentOS 8 and CentOS Stream 9.
   </details>
