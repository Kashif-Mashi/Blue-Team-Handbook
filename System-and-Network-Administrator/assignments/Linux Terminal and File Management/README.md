# System and Network Administration (SNA)
# Assignment: Linux Terminal and File Management

> **Topic:** Core Linux Terminal Operations — File Creation, Navigation, Permissions, and I/O Redirection  
> **Document Type:** Technical Reference & Practical Command Guide  
> **Target Audience:** Systems Administrators, Linux Users, Network Engineers, and Self-Learners  

---

## 📌 Assignment Overview & Problem Statement

This assignment evaluates hands-on proficiency with fundamental Linux terminal operations. The fifteen tasks cover the complete lifecycle of file and directory management in a Linux environment — from creating and moving files, to navigating the filesystem, modifying permissions, and redirecting command output.

---

## 🧠 Core Objectives & Learning Outcomes

By completing this guide, readers and administrators will be able to:

1. **Create and Manage Files:** Use `touch`, `echo`, and redirection operators to initialize files with content.
2. **Manage Directory Structures:** Create, navigate, and organize directories using `mkdir`, `cd`, and `pwd`.
3. **Move and Rename Files:** Understand how the `mv` command serves both relocation and renaming purposes.
4. **Copy Files Safely:** Use `cp` while being mindful of potential filename typos.
5. **Delete Files:** Remove unwanted files using `rm` and verify results with `ls`.
6. **Control File Permissions:** Apply and verify ownership-based permissions using `chmod` and `ls -l`.
7. **Redirect Output:** Append command output to files using the `>>` operator and inspect content with `cat`.

---

## Task 1 — File Creation

### Objective
Create a new file named `old_report.txt` in the home directory.

### Command
```bash
touch ~/old_report.txt
```

### Explanation
- `touch` creates an empty file if the file does not already exist. If the file exists, it updates the access and modification timestamps.
- `~/` is a shell shorthand for the current user's home directory (e.g., `/home/student`).
- After running this command, `old_report.txt` appears in the home directory with zero bytes of content.

### Visual Evidence & Screenshot

![Task 1-3: File Creation, Directory Management, and Moving Files](Screenshot/1.jpg)
*Figure 1: Terminal output showing `touch old_report.txt`, `mkdir -p archive`, and `mv old_report.txt archive/2026_report.txt`.*

---

## Task 2 — Directory Management

### Objective
Create a new directory named `archive` using the `mkdir` command.

### Command
```bash
mkdir -p archive
```

### Explanation
- `mkdir` (make directory) creates a new empty directory at the specified path.
- The `-p` flag is best practice in scripts — it suppresses the error that would otherwise occur if the directory already exists, and also creates any missing parent directories along the path.
- After this command, `archive/` is an empty directory ready to receive files.

### Visual Evidence & Screenshot

![Task 1-3: File Creation, Directory Management, and Moving Files](Screenshot/1.jpg)
*Figure 2: Terminal showing `mkdir -p archive` execution and directory confirmed with `ls`.*

---

## Task 3 — Moving Files

### Objective
Move `old_report.txt` from the home directory into the `archive` directory and simultaneously rename it to `2026_report.txt`.

### Command
```bash
mv old_report.txt archive/2026_report.txt
ls archive
```

### Explanation
- `mv` (move) is the Linux utility for both **relocating** and **renaming** files.
- The source (`old_report.txt`) is the original path.
- The destination (`archive/2026_report.txt`) specifies the target directory **and** the new filename in a single argument.
- After this command, `old_report.txt` no longer exists in the current directory. It has been moved and renamed to `2026_report.txt` inside `archive/`.

| Component | Value |
|-----------|-------|
| Source path | `old_report.txt` |
| Destination directory | `archive/` |
| New filename | `2026_report.txt` |

### Visual Evidence & Screenshot

![Task 1-3: File Creation, Directory Management, and Moving Files](Screenshot/1.jpg)
*Figure 3: Terminal showing `mv old_report.txt archive/2026_report.txt` and verified with `ls archive`.*

---

## Task 4 — Directory Navigation

### Objective
Change the current working directory to `/home/student/lab`.

### Command
```bash
cd /home/student/lab
```

### Explanation
- `cd` (change directory) moves the shell's current working context to the specified directory path.
- `/home/student/lab` is an **absolute path** — it always starts from the root (`/`) of the filesystem, so its effect is identical regardless of where you currently are in the directory tree.
- After this command, any relative file operations (e.g., `ls`, `touch`, `cp`) operate within `/home/student/lab`.

**Useful Related Navigation Commands:**
```bash
cd ..        # Move up one directory level (to parent)
cd ~         # Jump directly to home directory
cd -         # Return to the previous working directory
```

### Visual Evidence & Screenshot

![Tasks 4-7: Directory Navigation, Handling Typos, File Renaming, and Deletion](Screenshot/2.jpg)
*Figure 4: Terminal showing `cd student`, `cd lab`, and `pwd` confirming the new working directory.*

---

## Task 5 — Handling Typos (File Copy)

### Objective
Copy `test1.txt` to `backup.txt` while being careful about potential filename typos.

### Command
```bash
cp test1.tx backup.txt
cp test1.txt backup.txt
```

### Explanation
- `cp` (copy) duplicates the source file at the specified destination path, leaving the original intact.
- **Typo awareness:** A common mistake is mistyping the source filename (e.g., `test1.tx` instead of `test1.txt`). If the source does not exist, `cp` returns: `cp: cannot stat 'test1.tx': No such file or directory`.
- Notice the terminal output: after attempting `cp test1.tx backup.txt` which failed due to a typo, correcting the command to `cp test1.txt backup.txt` succeeded.

### Visual Evidence & Screenshot

![Tasks 4-7: Directory Navigation, Handling Typos, File Renaming, and Deletion](Screenshot/2.jpg)
*Figure 5: Terminal showing the typo error on `test1.tx` and successful copy with `test1.txt backup.txt`.*

---

## Task 6 — File Renaming

### Objective
Rename the file `old.txt` located inside the `lab` directory to `archive.txt`.

### Command
```bash
mv old.txt archive.txt
```

### Explanation
- In Linux, the `mv` command handles renaming by moving a file within the **same directory** to a new name.
- `mv old.txt archive.txt` keeps the file in the `lab` directory but changes its name from `old.txt` to `archive.txt`.
- The original `old.txt` ceases to exist after the command; only `archive.txt` remains.

### Visual Evidence & Screenshot

![Tasks 4-7: Directory Navigation, Handling Typos, File Renaming, and Deletion](Screenshot/2.jpg)
*Figure 6: Terminal showing `mv old.txt archive.txt`.*

---

## Task 7 — File Deletion

### Objective
Remove the unwanted file `test3.txt` using `rm` and list the remaining directory contents.

### Command
```bash
rm test3.txt
ls
```

### Explanation
- `rm` (remove) permanently deletes the specified file from the filesystem.
- After deletion, `ls` lists the remaining contents (`archive.txt`, `backup.txt`, `sna.txt`, `test1.txt`, `test2.txt`) confirming that `test3.txt` is removed.

### Visual Evidence & Screenshot

![Tasks 4-7: Directory Navigation, Handling Typos, File Renaming, and Deletion](Screenshot/2.jpg)
*Figure 7: Terminal showing `rm test3.txt` and `ls` confirming remaining files.*

---

## Task 8 — Directory Tracking

### Objective
Print the current working directory path using the `pwd` command.

### Command
```bash
pwd
```

### Explanation
- `pwd` (print working directory) outputs the **absolute path** of the shell's current working directory.
- This is essential for orientation when working deep inside complex nested directory structures, especially on remote servers where the shell prompt may not display the full path.
- The output is a single line, for example: `/home/student/lab`

**Use in Scripts:**
```bash
# Capture current directory into a variable for later reference
CURRENT_DIR=$(pwd)
echo "Working from: $CURRENT_DIR"
```

### Visual Evidence & Screenshot

![Tasks 8-9: Directory Tracking and New Folder Setup](Screenshot/3.png)
*Figure 8: Terminal output of `pwd` confirming `/home/kashif/student/lab`.*

---

## Task 9 — New Folder Setup

### Objective
Move back to the parent directory, create a new folder named `downloads`, and enter it.

### Command
```bash
cd ..
mkdir downloads
cd downloads
pwd
```

### Explanation

| Step | Command | Action |
|------|---------|--------|
| 1 | `cd ..` | Navigates one level up to the parent directory (`/home/kashif/student`). |
| 2 | `mkdir downloads` | Creates a new directory named `downloads`. |
| 3 | `cd downloads` | Enters the newly created `downloads` directory. |
| 4 | `pwd` | Confirms the new working path is `/home/kashif/student/downloads`. |

### Visual Evidence & Screenshot

![Tasks 8-9: Directory Tracking and New Folder Setup](Screenshot/3.png)
*Figure 9: Terminal showing `cd ..`, `mkdir downloads`, `cd downloads`, and `pwd` verification.*

---

## Task 10 — File Initialization

### Objective
Create an empty text file named `assignment.txt` using the `touch` command.

### Command
```bash
touch assignment.txt
ls
```

### Explanation
- `touch` creates an empty zero-byte file at the specified path.
- In the lab session, after initializing the file, `ls` confirms that `assignment.txt` is present in the directory.

### Visual Evidence & Screenshot

![Task 10: File Initialization](Screenshot/4.png)
*Figure 10: Terminal showing `touch assignment.txt` and verification with `ls`.*

---

## Task 11 — Permission Modification

### Objective
Grant read, write, and execute permissions to the **file owner** for `assignment.txt` using `chmod`.

### Command
```bash
chmod u+x assignment.txt
```

### Explanation
- `chmod` (change mode) modifies filesystem access control bits.
- `u+x` (or `u+rwx`) grants permissions to the user/owner (`u`).

### Visual Evidence & Screenshot

![Tasks 11-12: Permission Modification and Verification](Screenshot/5.png)
*Figure 11: Terminal showing `chmod u+x assignment.txt` applied to the file.*

---

## Task 12 — Permission Verification

### Objective
Verify the permission settings of `assignment.txt` using the long listing format.

### Command
```bash
ls -l assignment.txt
```

### Explanation
- `ls -l` displays permissions, link count, owner, group, file size, and timestamp.
- Terminal output confirms owner permissions: `-rwxrw-r--. 1 kashif kashif 0 Sep 30 00:25 assignment.txt`

### Visual Evidence & Screenshot

![Tasks 11-12: Permission Modification and Verification](Screenshot/5.png)
*Figure 12: Terminal showing `ls -l assignment.txt` with owner execute permission enabled.*

---

## Task 13 — Script Permissions

### Objective
Create a shell script named `script.sh` and apply owner execute permissions.

### Command
```bash
touch script.sh
chmod u+x script.sh
ls -l script.sh
```

### Explanation
- `touch script.sh` creates the empty shell script.
- `chmod u+x script.sh` grants execute permission to the owner.
- `ls -l script.sh` verifies the permission mode: `-rwxrw-r--. 1 kashif kashif 0 Sep 30 00:27 script.sh`

### Visual Evidence & Screenshot

![Task 13: Script Permissions](Screenshot/6.png)
*Figure 13: Terminal showing `touch script.sh`, `chmod u+x script.sh`, and `ls -l script.sh` verification.*

---

## Task 14 — Output Redirection

### Objective
Use the `echo` command with the append operator (`>>`) to add server details to `server.txt`.

### Command
```bash
echo "server name:SNA-Server" >> server.txt
echo "IP Address:192.168.1.100" >> server.txt
echo "Operating system : Red hat linux" >> server.txt
```

### Explanation
- `>>` is the append output redirection operator. It adds new text to the end of `server.txt` without overwriting previous content.

### Visual Evidence & Screenshot

![Tasks 14-15: Output Redirection and Content Inspection](Screenshot/7.png)
*Figure 14: Terminal showing three `echo >>` commands appending server details.*

---

## Task 15 — Content Inspection

### Objective
Display the final contents of `server.txt` using the `cat` command to verify the logged data.

### Command
```bash
cat server.txt
```

### Expected Output
```text
server name:SNA-Server
IP Address:192.168.1.100
Operating system : Red hat linux
```

### Explanation
- `cat` (concatenate) outputs the complete file content to standard output, verifying all appended lines are present.

### Visual Evidence & Screenshot

![Tasks 14-15: Output Redirection and Content Inspection](Screenshot/7.png)
*Figure 15: Terminal showing `cat server.txt` displaying the full server configuration details.*

---

## 3. Command Summary Matrix

The following table consolidates all 15 tasks into a quick-reference study guide:

| Task | Objective | Key Command | Core Utility |
|------|-----------|-------------|--------------|
| **1** | Create new file | `touch ~/old_report.txt` | `touch` — create/update file timestamps |
| **2** | Create directory | `mkdir ~/archive` | `mkdir` — make directory |
| **3** | Move & rename file | `mv ~/old_report.txt ~/archive/2026_report.txt` | `mv` — move and rename |
| **4** | Navigate directory | `cd /home/student/lab` | `cd` — change directory |
| **5** | Copy file (typo-safe) | `cp test1.txt backup.txt` | `cp` — copy file |
| **6** | Rename file | `mv old.txt archive.txt` | `mv` — rename in-place |
| **7** | Delete file | `rm test3.txt` then `ls` | `rm` — remove file |
| **8** | Print current directory | `pwd` | `pwd` — print working directory |
| **9** | Setup new folder | `cd .. && mkdir downloads && cd downloads` | `cd`, `mkdir` |
| **10** | Create empty file | `touch assignment.txt` | `touch` |
| **11** | Set owner permissions | `chmod u+rwx assignment.txt` | `chmod` — change file mode |
| **12** | Verify permissions | `ls -l assignment.txt` | `ls -l` — long listing format |
| **13** | Script execute bit | `chmod u+x script.sh` | `chmod` |
| **14** | Append to file | `echo "..." >> server.txt` | `echo` + `>>` redirection |
| **15** | Inspect file content | `cat server.txt` | `cat` — concatenate & display |

---

## 4. Linux File Permission Reference

```text
==============================================================
PERMISSION MODEL REFERENCE
==============================================================
Symbol   Numeric   Meaning
------   -------   -----------------------------------------
rwx      7         Read + Write + Execute (full access)
rw-      6         Read + Write (no execute)
r-x      5         Read + Execute (no write)
r--      4         Read only
-wx      3         Write + Execute (no read)
-w-      2         Write only
--x      1         Execute only
---      0         No permissions

CHMOD SYMBOLIC OPERATORS
========================
u = user/owner    g = group    o = others    a = all
+ = add           - = remove   = = set exact

Examples:
  chmod u+x file.sh        → Add execute for owner
  chmod go-rwx secret.txt  → Remove all perms from group and others
  chmod 755 script.sh      → Owner: rwx | Group: r-x | Others: r-x
  chmod 644 config.txt     → Owner: rw- | Group: r-- | Others: r--
==============================================================
```

---

## 5. Conclusion

These fifteen practical tasks establish the foundational Linux command-line skills every system and network administrator must master:

- **File lifecycle management** (`touch`, `cp`, `mv`, `rm`) gives administrators full control over file creation, duplication, relocation, renaming, and deletion.
- **Directory navigation** (`mkdir`, `cd`, `pwd`) enables confident movement through complex, nested filesystem hierarchies on local systems and remote servers.
- **Permission management** (`chmod`, `ls -l`) is a critical security skill — incorrectly set permissions can expose sensitive configuration files or prevent scripts from executing.
- **I/O redirection** (`echo >>`, `cat`) is fundamental to log file management, configuration automation, and shell scripting — the building blocks of system administration automation.

Mastery of these commands forms the core of day-to-day Linux system administration, enabling efficient, scriptable, and secure management of files, directories, and access controls across any Linux-based infrastructure.

