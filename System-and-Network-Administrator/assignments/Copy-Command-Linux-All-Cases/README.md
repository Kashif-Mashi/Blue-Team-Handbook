# System and Network Administration (SNA)
# Assignment: Copy Command in Linux with All Possible Cases

> **Topic:** File Management — The `cp` Command and Its Practical Use Cases  
> **Document Type:** Technical Reference & Operational Guide  
> **Target Audience:** Systems Administrators, Network Engineers, Linux Users, and Self-Learners  

---

## 📌 Assignment Overview & Problem Statement

This assignment demonstrates practical proficiency in Linux file management using the `cp` (copy) command. The `cp` command is one of the most fundamental utilities in any Linux system administrator's toolkit, enabling efficient duplication of files and directory trees across the filesystem.

The following four cases demonstrate progressively advanced usage of the `cp` command — from simple single-file copying to recursive directory tree duplication.

---

## 🧠 Core Objectives & Learning Outcomes

By studying and completing this guide, readers and administrators will be able to:

1. **Copy Individual Files:** Understand how the `cp` command duplicates file content from a source file to a destination file.
2. **Copy Files into Directories:** Learn how to place a file into an existing directory while preserving the original filename.
3. **Copy Multiple Files Simultaneously:** Use a single `cp` command to transfer multiple source files into a target directory in one operation.
4. **Perform Recursive Directory Copying:** Use the `-r` flag to replicate entire directory trees, including all nested subdirectories and their files, to a target location.

---

## 1. Introduction to the `cp` Command

The `cp` command in Linux is used to copy files and directories from one location to another. Unlike `mv` (move), `cp` preserves the original source file and creates a new independent copy at the destination.

### Basic Syntax

```bash
cp [OPTIONS] SOURCE DESTINATION
```

### Common Flags

| Flag | Description |
|------|-------------|
| `-r` or `-R` | Recursively copy directories and their contents |
| `-i` | Interactive mode — prompts before overwriting existing files |
| `-v` | Verbose mode — prints each file being copied |
| `-p` | Preserve file attributes (timestamps, ownership, permissions) |
| `-u` | Copy only when the source file is newer than the destination |
| `-f` | Force copy — overwrite destination files without prompting |
| `-n` | No-clobber — do not overwrite existing files |

---

## 2. Case Studies

---

### Case 1: Copy Data from One File to Another

#### Objective
Demonstrate how to copy the contents of one file into a new or existing file using `cp`.

#### Command

```bash
echo "kashifmashi" > file1.txt
cp file1.txt file2.txt
cat file2.txt
```

#### Step-by-Step Explanation

| Step | Command | Action |
|------|---------|--------|
| 1 | `echo "kashifmashi" > file1.txt` | Creates `file1.txt` and writes the string `kashifmashi` into it using shell output redirection. |
| 2 | `cp file1.txt file2.txt` | Copies `file1.txt` to a new file named `file2.txt` in the same directory. |
| 3 | `cat file2.txt` | Reads and displays the contents of `file2.txt` to verify the copy was successful. |

#### Expected Output

```text
kashifmashi
```

#### Visual Evidence & Screenshot

![Case 1: Copy Data from One File to Another](screenshots/case1.png)
*Figure 1: Terminal output showing `file1.txt` created with `echo`, copied to `file2.txt` using `cp`, and contents verified using `cat`.*

---

### Case 2: Copy a Single File into a Directory

#### Objective
Demonstrate how to copy a single file into an existing directory. The file retains its original filename inside the destination directory.

#### Command

```bash
mkdir kashif
cp file1.txt kashif/
ls kashif/
cat kashif/file1.txt
```

#### Step-by-Step Explanation

| Step | Command | Action |
|------|---------|--------|
| 1 | `mkdir kashif` | Creates a new directory named `kashif` in the current working directory. |
| 2 | `cp file1.txt kashif/` | Copies `file1.txt` into the `kashif/` directory. The trailing `/` explicitly tells the shell the destination is a directory. |
| 3 | `ls kashif/` | Lists the contents of the `kashif/` directory to confirm `file1.txt` was placed inside. |
| 4 | `cat kashif/file1.txt` | Reads the copied file inside the directory to verify content integrity. |

#### Expected Output

```text
file1.txt
kashifmashi
```

#### Visual Evidence & Screenshot

![Case 2: Copy a Single File into a Directory](screenshots/case2.png)
*Figure 2: Terminal showing `mkdir kashif`, copying `file1.txt` into the `kashif/` directory, and verifying via `ls` and `cat`.*

---

### Case 3: Copy Multiple Files into a Directory

#### Objective
Demonstrate how to copy multiple source files into a single target directory using one `cp` command.

#### Command

```bash
echo "new file" > file3.txt
cp file1.txt file2.txt file3.txt kashif/
ls kashif/
```

#### Step-by-Step Explanation

| Step | Command | Action |
|------|---------|--------|
| 1 | `echo "new file" > file3.txt` | Creates a third file `file3.txt` with the content `new file`. |
| 2 | `cp file1.txt file2.txt file3.txt kashif/` | Copies all three files (`file1.txt`, `file2.txt`, `file3.txt`) into the `kashif/` directory simultaneously. When multiple sources are specified, the final argument must be a directory. |
| 3 | `ls kashif/` | Lists the contents of `kashif/` to confirm all three files are now present inside the directory. |

#### Expected Output

```text
file1.txt  file2.txt  file3.txt
```

> [!NOTE]
> When using `cp` with multiple source files, the last argument **must** always be a directory. If it is a regular file or does not exist, the command will fail with an error.

#### Visual Evidence & Screenshot

![Case 3: Copy Multiple Files into a Directory](screenshots/case3.png)
*Figure 3: Terminal showing three files created and copied into the `kashif/` directory, confirmed with `ls`.*

---

### Case 4: Recursively Copy Directories and Subdirectories

#### Objective
Demonstrate how to use the `-r` (recursive) flag to copy an entire directory tree — including all files and nested subdirectories — to a target location.

#### Command

```bash
mkdir -p source_dir/subdir
echo "Main file" > source_dir/file.txt
echo "Nested file" > source_dir/subdir/nested.txt
cp -r source_dir kashif/
ls -R kashif/
```

#### Step-by-Step Explanation

| Step | Command | Action |
|------|---------|--------|
| 1 | `mkdir -p source_dir/subdir` | Creates the directory `source_dir` and the nested subdirectory `subdir` inside it. The `-p` flag creates all intermediate directories as needed without error if they already exist. |
| 2 | `echo "Main file" > source_dir/file.txt` | Creates `file.txt` directly inside `source_dir` with the content `Main file`. |
| 3 | `echo "Nested file" > source_dir/subdir/nested.txt` | Creates `nested.txt` inside the nested `subdir/` subdirectory. |
| 4 | `cp -r source_dir kashif/` | Recursively copies the entire `source_dir/` tree — including `file.txt` and `subdir/nested.txt` — into the `kashif/` directory. The `-r` flag is **required** when copying directories. |
| 5 | `ls -R kashif/` | Recursively lists all files and directories inside `kashif/`, including the newly copied `source_dir/` tree with its subdirectory contents. |

#### Expected Output

```text
kashif/:
file1.txt  file2.txt  file3.txt  source_dir

kashif/source_dir:
file.txt  subdir

kashif/source_dir/subdir:
nested.txt
```

> [!IMPORTANT]
> The `-r` flag is **mandatory** when copying directories. Running `cp source_dir kashif/` without `-r` will produce the error:  
> `cp: omitting directory 'source_dir'`

#### Visual Evidence & Screenshot

![Case 4: Recursively Copy Directories and Subdirectories](screenshots/case4.png)
*Figure 4: Terminal demonstrating recursive directory structure creation, `cp -r` execution, and full tree verification using `ls -R`.*

---

## 3. Summary Matrix

The following table consolidates all four assignment cases into a quick-reference guide:

| Case | Operation | Key Command | Critical Flag / Mechanism |
|------|-----------|-------------|---------------------------|
| **Case 1** | Copy file → file | `cp file1.txt file2.txt` | No special flag; direct file-to-file duplication. |
| **Case 2** | Copy file → directory | `cp file1.txt kashif/` | Trailing `/` signals that the destination is a directory. |
| **Case 3** | Copy multiple files → directory | `cp file1.txt file2.txt file3.txt kashif/` | Multiple sources; last argument **must** be a directory. |
| **Case 4** | Copy directory tree recursively | `cp -r source_dir kashif/` | `-r` flag is **mandatory** for directory tree duplication. |

---

## 4. Conclusion

The four practical cases demonstrate how the Linux `cp` command can be used to copy files, multiple files, directories, and subdirectories.

- **Case 1** establishes the core concept: `cp` duplicates the content of a source file into a named destination file, leaving the original untouched.
- **Case 2** shows how `cp` intelligently places a file inside a target directory when the destination ends with `/` or is an existing directory path.
- **Case 3** extends this capability to multi-file operations, allowing an administrator to consolidate many files into a directory in a single command invocation.
- **Case 4** unlocks the full power of `cp` through the `-r` recursive flag, enabling complete directory tree cloning — an essential operation for backups, deployments, and environment provisioning in real-world Linux system administration.

Mastering these four cases gives any Linux administrator full command over file duplication workflows at every scale — from a single configuration file to an entire project directory tree.

