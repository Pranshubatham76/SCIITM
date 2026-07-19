# Complete End-to-End Linux Revision Sheet

This revision sheet is synthesized directly from the provided text materials, covering essential Linux system administration, networking, process management, file system hierarchy, package management, and pattern matching concepts.

---

## 1. System Fundamentals
*   **BIOS (Basic Input/Output System):** Motherboard firmware that acts as the first software to run. It initializes hardware, runs POST (Power-On Self-Test), and loads the Operating System.
*   **UEFI:** A modern, more advanced replacement for traditional BIOS.
*   **ISO Image:** A single, uncompressed digital file containing an exact replica of an entire optical disc.

## 2. File System Hierarchy & Navigation
*   **Paths & Shortcuts:**
    *   `/`: Root directory.
    *   `~`: Home directory.
    *   `.`: Current directory.
    *   `..`: Parent directory.
*   **Crucial Directories:**
    *   `/bin`, `/sbin`: Essential command binaries (user vs. system).
    *   `/boot`: Static files for the boot loader.
    *   `/etc`: Host-specific system configurations (static/unsharable).
    *   `/tmp`: Temporary files (cleared upon reboot, writable by any user).
    *   `/usr`: Secondary hierarchy for shareable files (`/usr/bin`, `/usr/lib`, `/usr/src`).
    *   `/var`: Variable data like logs (`/var/log`), caches, and mail.

## 3. Permissions & File Types
*   **File Types:** `-` (regular), `d` (directory), `l` (symbolic link), `c` (character), `b` (block), `s` (socket), `p` (named pipe).
*   **Permissions Matrix:** Read (`r` = 4), Write (`w` = 2), Execute (`x` = 1).
    *   Represented in sets for **Owner (u)**, **Group (g)**, and **Others (o)**.
    *   Example: `755` = `rwx` for owner, `r-x` for group, `r-x` for others.
*   **Commands:**
    *   `chmod`: Change file permissions (e.g., `chmod g-w folder` removes write permission for the group).
*   **Links:**
    *   **Inodes:** Data structure storing all file info (permissions, size, blocks) except the name/data.
    *   **Hard Link (`ln`)**: A secondary entry pointing to the exact same inode. If the original is deleted, the data remains accessible via the hard link.
    *   **Soft/Symbolic Link (`ln -s`)**: A shortcut pointing to a file path. Different inode. If the original is deleted, the link breaks.

## 4. Core Terminal Commands
*   **System/User Info:** `uname` (OS/kernel info), `whoami`, `groups`, `cal`, `date`, `free` (memory).
*   **File Info:** `file` (determines file type), `stat` (detailed metadata/timestamps), `wc` (word, line, char count), `df -h` (disk space), `du -sh` (directory size).
*   **Reading Files:** `cat` (dump all), `less` / `more` (page by page), `head` (top lines), `tail` (bottom lines).
*   **Finding Commands:** `which`, `whereis`, `whatis`, `apropos` (search by description).

## 5. Text Editors
*   **`ed`**: Basic line editor (`p` to print, `a` to append, `q` to quit).
*   **`nano` / `pico`**: Simple editors (`Ctrl+O` to save, `Ctrl+X` to exit).
*   **`vi` / `vim`**:
    *   **Modes**: Command (Esc), Insert (i, a, o), Ex (:).
    *   **Movement**: `k` (up), `j` (down), `h` (left), `l` (right).
    *   **Ex commands**: `:w` (write), `:q` (quit), `:q!` (force quit), `:wq` (save & quit).
*   **`emacs`**: Command prefix based (`C-x C-c` to quit, `C-x C-s` to save).

## 6. Process Management & Subshells
*   **Process Commands:**
    *   `ps`: Lists processes running in the current shell.
    *   `top`: Live view of system processes and CPU/Memory usage.
    *   `kill -9 <PID>`: Forcefully terminates a process.
    *   `jobs`: Lists commands running in the background.
    *   `fg`: Brings a background job to the foreground.
*   **Background Jobs:** Append `&` to a command (e.g., `sleep 30 &`) or use the `coproc` shell keyword.
*   **Suspension:** `Ctrl+Z` suspends a running foreground process.
*   **Exit Codes (`$?`):** `0` means success. `1-255` denote errors (e.g., `2` = general error, `127` = command not found).
*   **Bash Flags (`$-`):** Tells what capabilities are turned on (e.g., `H` for history expansion).

## 7. I/O Redirection & Combining Commands
*   **File Descriptors:** `0` (stdin), `1` (stdout), `2` (stderr).
*   **Redirection:**
    *   `>`: Overwrite stdout to a file.
    *   `>>`: Append stdout to a file.
    *   `2>`: Redirect stderr to a file.
    *   `2>&1`: Redirect stderr to stdout.
*   **Pipes (`|`)**: Sends the stdout of one command to the stdin of another.
*   **`tee`**: Takes stdin and writes it to BOTH stdout (screen) and a file.
*   **Chaining:**
    *   `;`: Sequential execution.
    *   `&&`: Logical AND (Run right side only if left side succeeds).
    *   `||`: Logical OR (Run right side only if left side fails).

## 8. Package Management
*   **Types:** Debian (`.deb`) and Red Hat (`.rpm`).
*   **Debian / Ubuntu (`apt` and `dpkg`):**
    *   `apt-get update`: Fetches package list updates.
    *   `apt-get upgrade`: Upgrades installed packages.
    *   `apt autoremove`: Cleans up orphaned dependencies.
    *   `apt-cache search`: Searches for a package.
    *   `dpkg -l`: Lists all installed packages natively.
*   **Package Priorities:** Required, Important, Standard, Optional, Extra.
*   **Checksums:** Used for verifying file/package authenticity (`md5sum`, `sha1sum`, `sha256sum`).

## 9. Networking & Security
*   **Crucial Ports:** 21 (FTP), 22 (SSH), 25 (SMTP), 80 (HTTP), 443 (HTTPS), 3306 (MySQL).
*   **Network Tools:** `ping` (reachability), `traceroute` (path to host), `netstat` (active connections), `dig` / `nslookup` (DNS queries).
*   **SELinux (Security-Enhanced Linux):**
    *   Adds Role-Based Access Control (RBAC) and sandboxing.
    *   **Modes:** Disabled, Enforcing, Permissive.

## 10. Pattern Matching & Regex (`grep`)
*   **Engines:** BRE (Basic Regular Expressions) and ERE (Extended Regular Expressions - using `grep -E` or `egrep`).
*   **Key Metacharacters:**
    *   `.`: Any single character.
    *   `*`: Zero or more of the preceding character.
    *   `^`: Anchor for start of the line.
    *   `$`: Anchor for end of the line.
    *   `[]`: Character range/class. `[^...]` means NOT in range.
*   **Backreferences (BRE):** Capturing groups via `\( \)` can be referred to later via `\1`, `\2`, etc.

---

# Practice Quiz: 30 MCQs

## Easy (40% - 12 Questions)

**1. What does the `pwd` command do in a Linux terminal?**
A) Prints word documents
B) Prints the present working directory -
C) Changes the user password
D) Prompts with directories

**2. Which symbol is universally used to represent the current user's home directory?**
A) /
B) .
C) ~ - 
D) -

**3. In Linux file permissions, what numerical value represents read, write, and execute (`rwx`) access?**
A) 5
B) 6
C) 7 - 
D) 8

**4. Which command gives a long-listing format that reveals file permissions, owners, and sizes?**
A) `ls -a`
B) `ls -l` -
C) `ls -s`
D) `ls -R`

**5. What is the standard port number for SSH (Secure Shell)?** WRONG
A) 21
B) 22
C) 80 -
D) 443

**6. Which character is appended to a command to run it in the background?**
A) |
B) ;
C) & - 
D) >

**7. Which command is used to display the first 10 lines of a text file?**
A) `top` 
B) `head` -
C) `tail`
D) `less`

**8. In the Linux file system hierarchy, where are temporary files typically stored?**
A) `/tmp` -
B) `/var`
C) `/etc`
D) `/dev`

**9. What command is used to navigate one directory level UP (to the parent directory)?**
A) `cd .`
B) `cd ~`
C) `cd ..` -
D) `cd /`

**10. Which command shows a manual page for other commands?**
A) `info`
B) `help`
C) `man` -
D) `whatis`

**11. What symbol is used to redirect Standard Output (stdout) and *append* it to an existing file?**
A) `>`
B) `>>` -
C) `<`
D) `|`

**12. In process management, what does PID stand for?** WRONG
A) Process Identifier / ID
B) Program Installation Data
C) Primary Input Device
D) Process Internal Daemon - 

---

## Medium (30% - 9 Questions)

**13. What is the fundamental difference between a Hard Link and a Soft (Symbolic) Link?**
A) Hard links can cross different filesystems; soft links cannot.
B) Hard links share the same inode as the original; soft links have a new inode and point to the path. - 
C) Soft links keep data intact if the original file is deleted; hard links break.
D) Soft links can only be applied to directories.

**14. What does the file descriptor `2` represent in bash?**
A) Standard Input (stdin)
B) Standard Output (stdout) 
C) Standard Error (stderr) -
D) Background job output

**15. If a command runs successfully without errors, what value will `echo $?` return?**
A) 1 
B) 255
C) 0 -
D) 127

**16. In the `vi` editor, which mode allows you to type and insert text directly into the document?**
A) Command Mode
B) Ex Mode
C) Insert Mode - 
D) Visual Mode

**17. What is the purpose of the `tee` command in a pipeline?**
A) It pauses the pipeline execution.
B) It takes stdin and outputs it to both stdout (the screen) and a file simultaneously. -  
C) It filters output based on a regex pattern.
D) It counts the number of lines, words, and characters.

**18. You want to execute `command2` ONLY if `command1` succeeds. Which syntax should you use?**
A) `command1 ; command2`
B) `command1 || command2`
C) `command1 && command2` -
D) `command1 | command2`

**19. What is the purpose of the `sudo apt-get update` command on Debian/Ubuntu systems?**
A) It installs all available package upgrades.
B) It contacts repositories and updates the local cache of available packages and versions. - 
C) It removes unneeded packages.
D) It updates the Linux kernel.

**20. In Basic Regular Expressions (BRE), what does the `^` symbol signify?** WRONG
A) It matches the end of a line. -
B) It acts as a wildcard for any character.
C) It anchors the pattern to the beginning of a line.
D) It escapes the next character.

**21. Which command provides detailed metadata about a file, including its inode number, exact size, access permissions, and timestamps?** WRONG
A) `ls -s`
B) `file` - 
C) `du`
D) `stat` 

---

## Hard (30% - 9 Questions)

**22. Which of the following syntaxes is used to execute a sequence of commands inside a separate subshell, rather than the current shell?**
A) `[command1 ; command2]`
B) `{command1 ; command2}`
C) `(command1 ; command2)` - 
D) `"command1 ; command2"`

**23. SELinux (Security-Enhanced Linux) provides an additional layer of security. Which of the following is NOT one of its operational modes?** NOT ATTEMPT
A) Enforcing
B) Permissive
C) Disabled
D) Restricting

**24. You observe a file with the permission string `drwxr-x---`. What access rights do "others" (non-owner, non-group) have?**
A) Read and execute only
B) Read only
C) No access rights whatsoever - 
D) Full access

**25. A user downloads an `.rpm` package and an `.deb` package. Which of the following underlying package managers processes `.deb` files natively?**
A) `yum`
B) `dpkg` - 
C) `dnf`
D) `rpm`

**26. In the output of `ls -l`, you see a file starting with `s` (e.g., `srwxrwxrwx`). What type of file does this denote?**
A) Symbolic link
B) Shared library
C) Socket file -
D) Static binary

**27. You execute a script, and `echo $?` returns `127`. What does this specific exit code generally indicate in Bash?** NOT ATTEMPT
A) The process was killed by signal 9.
B) Permission denied.
C) Command or file not found.
D) The command completed successfully but found no results.

**28. In Debian package management, packages are assigned priorities. What does the "Standard" priority mean?** NOT ATTEMPT
A) Essential for the proper functioning of the system.
B) Included in a standard, default system installation.
C) Conflicting packages that require manual approval.
D) Specialized requirements meant only for servers.

**29. Which of the following commands correctly utilizes a backreference in BRE to match a line containing the same grouped word twice?**
A) `grep '\(hello\).*\1' filename` -
B) `grep '{hello}.*\1' filename`
C) `grep '(hello).*\2' filename`
D) `grep '[hello].*&' filename`

**30. You want to redirect both `stdout` and `stderr` of a command to the exact same file without overwriting existing contents. Which command achieves this?**
A) `command > file 2>&1`
B) `command >> file 2>&1` -
C) `command 2> file 1>&2`
D) `command > file1 2> file2`

---
---

## Answer Key

**Easy:**
1. B
2. C
3. C
4. B
5. B
6. C
7. B
8. A
9. C
10. C
11. B
12. A

**Medium:**
13. B
14. C
15. C
16. C
17. B
18. C
19. B
20. C
21. D

**Hard:**
22. C
23. D
24. C
25. B
26. C
27. C
28. B
29. A
30. B
