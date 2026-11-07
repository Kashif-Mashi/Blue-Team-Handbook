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

![Task 1: File Creation — Creating old_report.txt in home directory](1.png)
*Figure 1: Terminal output showing `touch ~/old_report.txt` creating the file, verified with `ls ~` or `ls -l`.*

---

## Task 2 — Directory Management

### Objective
Create a new directory named `archive` using the `mkdir` command.

### Command
```bash
mkdir ~/archive
```

> **With the `-p` flag (creates intermediate directories safely):**
> ```bash
> mkdir -p ~/archive
> ```

### Explanation
- `mkdir` (make directory) creates a new empty directory at the specified path.
- The `-p` flag is best practice in scripts — it suppresses the error that would otherwise occur if the directory already exists, and also creates any missing parent directories along the path.
- After this command, `~/archive/` is an empty directory ready to receive files.

### Visual Evidence & Screenshot

![Task 2: Directory Management — Creating the archive directory](2.png)
*Figure 2: Terminal showing `mkdir ~/archive` execution and directory confirmed with `ls -l ~`.*

---

## Task 3 — Moving Files

### Objective
Move `old_report.txt` from the home directory into the `archive` directory and simultaneously rename it to `2026_report.txt`.

### Command
```bash
mv ~/old_report.txt ~/archive/2026_report.txt
```

### Explanation
- `mv` (move) is the Linux utility for both **relocating** and **renaming** files.
- The source (`~/old_report.txt`) is the original path.
- The destination (`~/archive/2026_report.txt`) specifies the target directory **and** the new filename in a single argument.
- After this command, `old_report.txt` no longer exists in the home directory. It has been moved and renamed to `2026_report.txt` inside `~/archive/`.

| Component | Value |
|-----------|-------|
| Source path | `~/old_report.txt` |
| Destination directory | `~/archive/` |
| New filename | `2026_report.txt` |

### Visual Evidence & Screenshot

![Task 3: Moving Files — Moving and renaming old_report.txt to archive/2026_report.txt](3.png)
*Figure 3: Terminal showing `mv` command execution and verification with `ls ~/archive/`.*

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

![Task 4: Directory Navigation — Changing to /home/student/lab](4.png)
*Figure 4: Terminal showing `cd /home/student/lab` and `pwd` confirming the new working directory.*

---

## Task 5 — Handling Typos (File Copy)

### Objective
Copy `test1.txt` to `backup.txt` while being careful about potential filename typos.

### Command
```bash
cp test1.txt backup.txt
```

### Explanation
- `cp` (copy) duplicates the source file at the specified destination path, leaving the original intact.
- **Typo awareness:** A common mistake is mistyping the source filename (e.g., `tset1.txt` instead of `test1.txt`). If the source does not exist, `cp` returns: `cp: test1.txt: No such file or directory`.
- Use **tab completion** (press `Tab` after typing the first few characters) to auto-complete filenames — this eliminates typos entirely and is best practice for professional terminal work.

**Safe Copy with Verification:**
```bash
# Check source file exists first
ls -l test1.txt

# Perform the copy
cp test1.txt backup.txt

# Verify both files exist
ls -l test1.txt backup.txt
```

### Visual Evidence & Screenshot

![Task 5: Handling Typos — Copying test1.txt to backup.txt](5.png)
*Figure 5: Terminal showing `cp test1.txt backup.txt` and both files confirmed with `ls -l`.*

---

## Task 6 — File Renaming

### Objective
Rename the file `old.txt` located inside the `lab` directory to `archive.txt`.

### Command
```bash
mv lab/old.txt lab/archive.txt
```

> **Or, if already inside the `lab` directory:**
> ```bash
> mv old.txt archive.txt
> ```

### Explanation
- In Linux, there is no dedicated `rename` command for simple single-file renames (unlike Windows). The `mv` command handles renaming by moving a file within the **same directory** to a new name.
- `mv lab/old.txt lab/archive.txt` keeps the file in the `lab` directory but changes its name from `old.txt` to `archive.txt`.
- The original `old.txt` ceases to exist after the command; only `archive.txt` remains.

### Visual Evidence & Screenshot

![Task 6: File Renaming — Renaming old.txt to archive.txt inside lab directory](6.png)
*Figure 6: Terminal showing `mv old.txt archive.txt` and the rename confirmed with `ls lab/`.*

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
- `rm` (remove) permanently deletes the specified file from the filesystem. **There is no Recycle Bin in Linux** — files removed with `rm` are not recoverable through normal means.
- After deletion, `ls` lists the remaining contents of the current directory to confirm that `test3.txt` is gone.

**Safety Flags:**
```bash
rm -i test3.txt    # Interactive mode: prompts "remove test3.txt?" before deleting
rm -v test3.txt    # Verbose mode: prints "removed 'test3.txt'" as confirmation
```

> [!CAUTION]
> Never run `rm -rf` on a directory unless you are absolutely certain of its contents. This recursively and forcefully deletes the entire directory tree with no recovery option.

### Visual Evidence & Screenshot

![Task 7: File Deletion — Removing test3.txt and listing remaining files](7.png)
*Figure 7: Terminal showing `rm test3.txt` execution and `ls` confirming the file has been removed.*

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

![Task 8: Directory Tracking — Printing current working directory with pwd](8.png)
*Figure 8: Terminal output of `pwd` confirming the current absolute working directory path.*

---

## Task 9 — New Folder Setup

### Objective
Move back to the parent directory, create a new folder named `downloads`, and enter it.

### Command
```bash
cd ..
mkdir downloads
cd downloads
```

### Explanation

| Step | Command | Action |
|------|---------|--------|
| 1 | `cd ..` | Navigates one level up to the **parent directory** (e.g., from `/home/student/lab` to `/home/student`). |
| 2 | `mkdir downloads` | Creates a new empty directory named `downloads` in the current (parent) directory. |
| 3 | `cd downloads` | Enters the newly created `downloads` directory. |

**Verify with:**
```bash
pwd
# Output: /home/student/downloads
```

### Visual Evidence & Screenshot

![Task 9: New Folder Setup — Moving to parent, creating downloads folder, and entering it](9.png)
*Figure 9: Terminal showing `cd ..`, `mkdir downloads`, `cd downloads`, and `pwd` confirming the new location.*

---

## Task 10 — File Initialization

### Objective
Create an empty text file named `assignment.txt` using the `touch` command.

### Command
```bash
touch assignment.txt
```

### Explanation
- `touch` creates an empty zero-byte file at the specified path if it does not exist.
- If `assignment.txt` already exists, `touch` updates its **last-accessed** and **last-modified** timestamps to the current system time — a commonly used technique in build systems and Makefile workflows to trigger rebuild rules.
- Verify the file was created: `ls -l assignment.txt`

**Expected `ls -l` output:**
```text
-rw-r--r-- 1 student student 0 Nov  7 12:30 assignment.txt
```
*(Note: 0 bytes, default permissions `rw-r--r--`)*

### Visual Evidence & Screenshot

![Task 10: File Initialization — Creating empty assignment.txt with touch](10.png)
*Figure 10: Terminal showing `touch assignment.txt` and the file confirmed with `ls -l assignment.txt`.*

---

## Task 11 — Permission Modification

### Objective
Grant read, write, and execute permissions to the **file owner** for `assignment.txt` using `chmod`.

### Command
```bash
chmod u+rwx assignment.txt
```

> **Equivalent numeric (octal) form:**
> ```bash
> chmod 700 assignment.txt
> ```

### Explanation

Linux file permissions are structured across three **permission classes** and three **permission types**:

| Class Symbol | Represents |
|:---:|---|
| `u` | **User** — the file owner |
| `g` | **Group** — users in the file's group |
| `o` | **Others** — all other users |

| Permission Symbol | Meaning | Numeric Value |
|:---:|---|:---:|
| `r` | Read | `4` |
| `w` | Write | `2` |
| `x` | Execute | `1` |

**`chmod u+rwx`** adds (`+`) read (`r`), write (`w`), and execute (`x`) permissions for the user/owner (`u`) without affecting group or others permissions.

**`chmod 700`** sets permissions explicitly:
- Owner: `7` = `4+2+1` = read + write + execute ✅
- Group: `0` = no permissions ❌
- Others: `0` = no permissions ❌

### Visual Evidence & Screenshot

![Task 11: Permission Modification — Granting rwx to file owner on assignment.txt](11.png)
*Figure 11: Terminal showing `chmod u+rwx assignment.txt` applied successfully.*

---

## Task 12 — Permission Verification

### Objective
Verify the permission settings of `assignment.txt` using the long listing format.

### Command
```bash
ls -l assignment.txt
```

### Explanation

The `ls -l` output format is:

```text
-rwxr--r-- 1 student student 0 Nov  7 12:30 assignment.txt
```

**Reading the Permission String:**

```text
- rwx r-- r--
│ │   │   │
│ │   │   └─ Others: read-only (r--)
│ │   └───── Group: read-only (r--)
│ └───────── Owner: read + write + execute (rwx)
└─────────── File type: '-' = regular file, 'd' = directory
```

After running `chmod u+rwx`, the owner section should display `rwx` confirming all three owner permissions are active.

### Visual Evidence & Screenshot

![Task 12: Permission Verification — Verifying assignment.txt permissions with ls -l](12.png)
*Figure 12: Terminal showing `ls -l assignment.txt` with the owner permission string displaying `rwx`.*

---

## Task 13 — Script Permissions

### Objective
Create a shell script named `script.sh` and apply owner execute permissions.

### Command
```bash
touch script.sh
chmod u+x script.sh
```

> **Or create with content and set execute in one workflow:**
> ```bash
> echo "#!/bin/bash" > script.sh
> echo "echo 'Hello from script.sh'" >> script.sh
> chmod u+x script.sh
> ```

### Explanation
- `touch script.sh` creates the shell script file.
- `chmod u+x` adds the **execute** (`x`) bit for the **owner** (`u`), allowing the owner to run the script directly as: `./script.sh`
- Without the execute bit, running `./script.sh` returns: `bash: ./script.sh: Permission denied`
- The shebang line `#!/bin/bash` on the first line of the script tells the kernel which interpreter to use when the script is executed.

**Verify with:**
```bash
ls -l script.sh
# Output: -rwxr--r-- 1 student student ... script.sh
#                ^─ execute bit set for owner
```

### Visual Evidence & Screenshot

![Task 13: Script Permissions — Creating script.sh and applying execute permissions](13.png)
*Figure 13: Terminal showing `touch script.sh`, `chmod u+x script.sh`, and `ls -l` confirming the execute bit.*

---

## Task 14 — Output Redirection

### Objective
Use the `echo` command with the append operator (`>>`) to add server details to `server.txt`.

### Command
```bash
echo "Server: web-server-01" >> server.txt
echo "IP: 192.168.1.10" >> server.txt
echo "Status: Active" >> server.txt
echo "OS: Ubuntu 22.04 LTS" >> server.txt
```

### Explanation

Linux provides two output redirection operators:

| Operator | Behavior |
|:---:|---|
| `>` | **Overwrite** — creates the file if it doesn't exist; replaces all existing content if it does. |
| `>>` | **Append** — creates the file if it doesn't exist; adds new content at the **end** of existing content without erasing it. |

- Each `echo "..." >> server.txt` call adds one line to the end of `server.txt`.
- After all four commands, `server.txt` contains four lines of server details.

> [!NOTE]
> The `>>` operator is critical for log files and configuration scripts where existing data must be preserved and new entries only added at the bottom.

### Visual Evidence & Screenshot

![Task 14: Output Redirection — Appending server details to server.txt with echo >>](14.png)
*Figure 14: Terminal showing four `echo >>` commands appending server information lines to `server.txt`.*

---

## Task 15 — Content Inspection

### Objective
Display the final contents of `server.txt` using the `cat` command to verify the logged data.

### Command
```bash
cat server.txt
```

### Explanation
- `cat` (concatenate) reads one or more files sequentially and outputs their entire contents to standard output (`stdout`).
- After all four `echo >>` appends in Task 14, `cat server.txt` should display all four server detail lines.

**Expected Output:**
```text
Server: web-server-01
IP: 192.168.1.10
Status: Active
OS: Ubuntu 22.04 LTS
```

**Alternative Viewing Commands for Larger Files:**
```bash
less server.txt    # Paginated viewer — use arrow keys to scroll, q to quit
head -5 server.txt # Display only the first 5 lines
tail -5 server.txt # Display only the last 5 lines (useful for logs)
```

### Visual Evidence & Screenshot

![Task 15: Content Inspection — Displaying server.txt contents with cat](15.png)
*Figure 15: Terminal showing `cat server.txt` output with all four server detail lines displayed.*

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

