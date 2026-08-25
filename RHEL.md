# RHEL 9 / Linux Fundamentals — Revision Notes (Chapters 1–15)

---

# Table of Contents

- [RHEL 9 / Linux Fundamentals — Revision Notes](#rhel-9--linux-fundamentals--revision-notes-chapters-114)
  - [1. Why Linux / Architecture](#1-why-linux--architecture)
  - [2. Accessing the Command Line](#2-accessing-the-command-line)
  - [3. Linux Filesystem Hierarchy](#3-linux-filesystem-hierarchy)
  - [4. File Types in Linux](#4-file-types-in-linux)
  - [5. File Naming Rules](#5-file-naming-rules)
  - [6. Navigation](#6-navigation)
  - [7. Listing Files (`ls`)](#7-listing-files--ls)
  - [8. Creating, Copying, Moving, Removing](#8-creating-copying-moving-removing)
  - [9. Links & Inodes](#9-links--inodes)
  - [10. Pattern Matching (Globbing)](#10-pattern-matching-globbing)
  - [11. Regular Expressions & `grep`](#11-regular-expressions--grep)
  - [12. `cut` and `tr`](#12-cut-and-tr)
  - [13. Redirection & Piping](#13-redirection--piping)
  - [14. Manual Pages (`man`)](#14-manual-pages-man)
  - [15. Vim Editor](#15-vim-editor)
  - [16. Shell Variables](#16-shell-variables)
  - [17. Terminal Shortcuts](#17-terminal-shortcuts)
  - [18. Misc Simple Commands](#18-misc-simple-commands)
  - [19. Quick-Reference: File Location Cheatsheet](#19-quick-reference-file-location-cheatsheet)

- [Chapter 6 — Users, Groups & Permissions Management](#chapter-6--users-groups--permissions-management)
  - [6.1 What is a User?](#61-what-is-a-user)
  - [6.2 `/etc/passwd` — Local User Database](#62-etcpasswd--local-user-database)
  - [6.3 What is a Group?](#63-what-is-a-group)
  - [6.4 Gaining Superuser Access — `su` vs `sudo`](#64-gaining-superuser-access--su-vs-sudo)
  - [6.5 Creating, Modifying & Deleting Local Users](#65-creating-modifying--deleting-local-users)
  - [6.6 Creating, Modifying & Deleting Groups](#66-creating-modifying--deleting-groups)
  - [6.7 Managing User Passwords — `/etc/shadow`](#67-managing-user-passwords--etcshadow)
  - [6.8 Restricting Access](#68-restricting-access)

- [Chapter 7 — File Permissions](#chapter-7--file-permissions)
  - [7.1 Linux File-System Permissions — Overview](#71-linux-file-system-permissions--overview)
  - [7.2 Effects of Permissions on Files vs Directories](#72-effects-of-permissions-on-files-vs-directories)
  - [7.3 Viewing Permissions and Ownership](#73-viewing-permissions-and-ownership)
  - [7.4 Changing Permissions — Symbolic Method (`chmod`)](#74-changing-permissions--symbolic-method-chmod)
  - [7.5 Changing Permissions — Numeric (Octal) Method (`chmod`)](#75-changing-permissions--numeric-octal-method-chmod)
  - [7.6 Required Permissions for Common Operations](#76-required-permissions-for-common-operations)
  - [7.7 Changing File and Directory Ownership](#77-changing-file-and-directory-ownership)
  - [7.8 Special Permissions](#78-special-permissions)
  - [7.9 Default File Permissions — `umask`](#79-default-file-permissions--umask)

- [Chapter 8 — Monitoring and Managing Linux Processes](#chapter-8--monitoring-and-managing-linux-processes)
  - [8.1 What is a Process?](#81-what-is-a-process)
  - [8.2 Listing Processes — `ps`](#82-listing-processes--ps)
  - [8.3 Process Trees — `pstree` / `ps fax`](#83-process-trees--pstree--ps-fax)
  - [8.4 Finding Processes — `pgrep` / `pidof`](#84-finding-processes--pgrep--pidof)
  - [8.5 Job Control — Foreground & Background](#85-job-control--foreground--background)
  - [8.6 Killing Processes — Signals](#86-killing-processes--signals)
  - [8.7 Logging Users Out Administratively](#87-logging-users-out-administratively)
  - [8.8 Real-Time Process Monitoring — `top`](#88-real-time-process-monitoring--top)
  - [8.9 Process Scheduling & Priority — `nice` / `renice`](#89-process-scheduling--priority--nice--renice)

- [Chapter 9 — Managing Services with `systemd`](#chapter-9--managing-services-with-systemd)
  - [9.1 Introduction to systemd](#91-introduction-to-systemd)
  - [9.2 Listing Service Units](#92-listing-service-units)
  - [9.3 Viewing Service States — `systemctl status`](#93-viewing-service-states--systemctl-status)
  - [9.4 Verifying Specific States](#94-verifying-specific-states)
  - [9.5 Controlling System Services](#95-controlling-system-services)
  - [9.6 Listing Unit Dependencies](#96-listing-unit-dependencies)
  - [9.7 Masking and Unmasking Services](#97-masking-and-unmasking-services)
  - [9.8 Enabling Services to Start or Stop at Boot](#98-enabling-services-to-start-or-stop-at-boot)
  - [9.9 Summary of `systemctl` Commands](#99-summary-of-systemctl-commands)

- [Chapter 10 — OpenSSH & Secure Remote Access](#chapter-10--openssh--secure-remote-access)
  - [10.1 What is OpenSSH?](#101-what-is-openssh)
  - [10.2 Secure Shell Examples](#102-secure-shell-examples)
  - [10.3 SSH Key-Based Authentication](#103-ssh-key-based-authentication)
  - [10.4 Sharing the Public Key — `ssh-copy-id`](#104-sharing-the-public-key--ssh-copy-id)
  - [10.5 `/etc/ssh/` Directory Contents](#105-etcssh-directory-contents)
  - [10.6 Customizing the OpenSSH Service Configuration](#106-customizing-the-openssh-service-configuration)

- [Chapter 11 — System Logging & Time Management](#chapter-11--system-logging--time-management)
  - [11.1 System Logging Overview](#111-system-logging-overview)
  - [11.2 Selected System Log Files](#112-selected-system-log-files)
  - [11.3 Overview of Syslog Priorities](#113-overview-of-syslog-priorities)
  - [11.4 Reviewing Syslog Files — `rsyslog`](#114-reviewing-syslog-files--rsyslog)
  - [11.5 Log Rotation — `logrotate`](#115-log-rotation--logrotate)
  - [11.6 Reviewing the systemd Journal — `journalctl`](#116-reviewing-the-systemd-journal--journalctl)
  - [11.7 Making the Journal Persistent](#117-making-the-journal-persistent)
  - [11.8 Maintaining Accurate Time — `timedatectl`](#118-maintaining-accurate-time--timedatectl)
  - [11.9 Quick Reference: Most-Used `journalctl` Options](#119-quick-reference-most-used-journalctl-options)

- [Chapter 12 — Manage Networking](#chapter-12--manage-networking)
  - [12.1 TCP/IP Network Model](#121-tcpip-network-model)
  - [12.2 Network Interface Names](#122-network-interface-names)
  - [12.3 IPv4 Addresses, Subnets & Netmasks](#123-ipv4-addresses-subnets--netmasks)
  - [12.4 IPv4 Routes](#124-ipv4-routes)
  - [12.5 IPv6 Addresses & Subnets](#125-ipv6-addresses--subnets)
  - [12.6 IPv6 Address Configuration](#126-ipv6-address-configuration)
  - [12.7 Hostnames and IP Addresses](#127-hostnames-and-ip-addresses)
  - [12.8 Validate Network Configuration](#128-validate-network-configuration)
  - [12.9 Troubleshoot Routers, Ports & Services](#129-troubleshoot-routers-ports--services)
  - [12.10 Configure Networking with `nmcli`](#1210-configure-networking-with-nmcli)
  - [12.11 Edit Network Configuration Files](#1211-edit-network-configuration-files)
  - [12.12 Configure Hostnames and Name Resolution](#1212-configure-hostnames-and-name-resolution)
  - [12.13 Quick Reference: Networking Commands](#1213-quick-reference-networking-commands)

- [Quick Recap — Your Own Notes (Consolidated)](#quick-recap--your-own-notes-consolidated)

- [Chapter 13 — Manage Compressed Tar Archives & Secure File Transfer](#chapter-13--manage-compressed-tar-archives--secure-file-transfer)
  - [13.1 Managing Compressed TAR Archives](#131-managing-compressed-tar-archives)
  - [13.2 Creating a Compressed Archive](#132-creating-a-compressed-archive)
  - [13.3 Compress and Extract Files Using gzip, bzip2, and xz](#133-compress-and-extract-files-using-gzip-bzip2-and-xz-independently)
  - [13.4 Transferring Files Using Secure Copy — `scp`](#134-transferring-files-using-secure-copy--scp)
  - [13.5 Transferring Files Using the Secure File Transfer Program — `sftp`](#135-transferring-files-using-the-secure-file-transfer-program--sftp)

- [Chapter 14 — Installing and Managing Software Packages (RPM & YUM/DNF)](#chapter-14--installing-and-managing-software-packages-rpm--yumdnf)
  - [14.1 Explaining and Investigating RPM Software Packages](#141-explaining-and-investigating-rpm-software-packages)
  - [14.2 Examining RPM Packages — the `rpm` Query Commands](#142-examining-rpm-packages--the-rpm-query-commands)
  - [14.3 Installing RPM Packages with the `rpm` Command](#143-installing-rpm-packages-with-the-rpm-command)
  - [14.4 What Are YUM Repositories?](#144-what-are-yum-repositories)
  - [14.5 Finding Software with YUM](#145-finding-software-with-yum)
  - [14.6 Getting Package Details, Locating Providers, and Installing with YUM](#146-getting-package-details-locating-providers-and-installing-with-yum)
  - [14.7 Updating, Removing, and Summarizing Software Packages with YUM](#147-updating-removing-and-summarizing-software-packages-with-yum)
  - [14.8 Quick Reference: Summary of RPM Query Commands](#148-quick-reference-summary-of-rpm-query-commands)
  - [14.9 Quick Reference: Summary of YUM Commands](#149-quick-reference-summary-of-yum-commands)

- [Chapter 15 — Examining File Systems, Mounting & Locating Files](#chapter-15--examining-file-systems-mounting--locating-files)
  - [15.1 Examining File Systems (`df`, `du`)](#151-examining-file-systems-df-du)
  - [15.2 Identifying Block Devices (`lsblk`, `blkid`)](#152-identifying-block-devices-lsblk-blkid)
  - [15.3 Mounting and Unmounting File Systems (`mount`, `umount`, `lsof`)](#153-mounting-and-unmounting-file-systems-mount-umount-lsof)
  - [15.4 Locating Files with `locate` and `updatedb`](#154-locating-files-with-locate-and-updatedb)
  - [15.5 Searching for Files in Real Time with `find`](#155-searching-files-in-real-time-with-find)
  - [15.6 Quick Reference: File System & Search Commands](#156-quick-reference-file-system--search-commands)


## 1. Why Linux / Architecture

**Linux vs Unix**
| Unix | Linux |
|---|---|
| Different pricing per vendor | Freely distributed |
| Developed by commercial vendors | Open source, community-developed |
| Source code closed | Source code public |
| Slow bug-fix turnaround | Fast threat detection/fix (community driven) |

**Why learn Linux:** Free, open source, high security, high stability, customizable, easy maintenance, runs on any hardware, strong community/education support.

**Linux Architecture (layers, inside → out):**
```
Hardware → Kernel → Shell → Applications
```
- **Kernel**: manages Process, Memory, Filesystem, Drivers, Network, Security
- **Shell**: command interpreter between kernel and user (bash, zsh, sh, fish)
- **Applications**: vim, nginx, docker, ls, cat...
- **Hardware**: CPU, RAM, Disk, NIC, Keyboard, terminals, printers, disks

**Shell prompt symbols**
- `$` → regular user
- `#` → admin/root

**Command syntax:** `command option(s) argument(s)`

**Minimum RHEL 9 install requirements**
- 2 GB+ RAM, dual/quad-core CPU
- 20 GB+ disk
- Working network connection + installation media
- Partitioning guide: 10 GB `/` (root), 1 GB swap, 4 GB `/home`, 512 MB `/boot`

---

## 2. Accessing the Command Line

- **Local**: physical terminal
- **Remote**: SSH via a client like MobaXterm → `ssh user@ip_address`

**VMware networking modes**
| Mode | Internet Access | Notes |
|---|---|---|
| Bridge | Yes | VM shares host's LAN subnet directly |
| NAT | Yes | VM behind virtual NAT switch + DHCP |
| Host-Only | No | Isolated virtual network only |

---

## 3. Linux Filesystem Hierarchy

```
/
├── bin, sbin      → symlinked into /usr/bin, /usr/sbin
├── boot           → files needed to start boot process
├── dev            → special device files (hardware access)
├── etc            → system-specific config files
├── home           → users' personal data (alice, bob, eve...)
├── root           → home directory for root (admin superuser)
├── run            → runtime data since last boot (PIDs, locks); recreated on reboot
├── sbin           → admin commands
├── tmp            → world-writable, files auto-deleted after 10 days
├── usr            → installed software, shared libs, read-only program data
│   ├── bin        → user commands
│   ├── sbin       → system admin commands
│   └── local      → locally customized software
└── var            → variable data (databases, logs, cache, spool); persists across boots
    └── tmp        → same as /tmp but files auto-deleted after 30 days
```

> ⚠️ **Key distinction:** `/tmp` clears files after **10 days**; `/var/tmp` (aka `/usr/tmp`) clears after **30 days**.

**Commands:** `tree -L 1 /` → shows root directory tree, 1 level deep.

---

## 4. File Types in Linux

Identify with: `ls -l <filename>` or `file <filename>`

| Symbol | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Link |
| `c` | Special/character file |
| `s` | Socket |
| `p` | Named pipe |
| `b` | Block device |

**`ls -l` output breakdown:**
```
-rwxr-x---  1  walbert  support  0  Oct 31 11:06  test
│└┬┘└┬┘└┬┘  │    │         │     │      │           │
│ U  G   O  │   owner    group  size  modify time  filename
type       # hard links
```
- Permissions split into **User / Group / Other**

**`file` command:** scans beginning of file content, reports type
```bash
file /etc/passwd   → ASCII text
file /etc          → directory
file /dev/sr0      → block special (11/0)
```

---

## 5. File Naming Rules

**Should:**
- Be descriptive
- Use only: UPPERCASE, lowercase, numbers, `@`, `_`

**Should NOT:**
- Include embedded blanks (spaces)
- Contain shell metacharacters: `* ? > < / ; & ! [ ] | ' " ( ) { }`

**Other rules:**
- Case sensitive (`FILE1` ≠ `file1`)
- Names starting with `.` are hidden
- Max filename length: **255 characters**

---

## 6. Navigation

| Command | Effect |
|---|---|
| `pwd` | print full path of current working directory |
| `cd` or `cd ~` | go to home directory |
| `cd ~karim` | go to karim's home directory |
| `cd -` | go to previous directory (stored in `$OLDPWD`) |
| `cd ..` | up one level |
| `cd ../..` | up two levels |

- **Absolute path**: full path from `/`
- **Relative path**: path relative to current directory

---

## 7. Listing Files — `ls`

| Flag | Meaning |
|---|---|
| `-l` | long listing format |
| `-a` | all files, including hidden |
| `-la` | combine both |
| `-lh` | human-readable sizes |
| `-R` | recursive (includes subdirectory contents) |
| `-t` | sort by modified time |
| `-tr` | sort by modified time, reversed |
| `-r` | reverse order |

- `dir` / `dir --color` ≈ alternative to `ls`

---

## 8. Creating, Copying, Moving, Removing

### Create
```bash
mkdir dir1 dir2 dir3          # create multiple dirs
mkdir -p dir4/dir5/dir6        # create parent dirs as needed
mkdir 'Mahara Tech'            # name with spaces (quotes)
mkdir "Mahara Tech"
mkdir Mahara\ Tech             # backslash escapes the space

touch file1 FILE1              # case sensitive, creates empty files
touch /root/Desktop/file
touch {file1,file2,file3,file4}   # brace expansion
```
> If the file already exists, `touch` just resets its timestamp.

### Copy
```bash
cp file1 file2                     # creates file2
cp file1 /root/Desktop/            # last arg must be a directory
cp file1 file2 file3 /root/Desktop/
cp -r /etc dir1                    # copy non-empty directory
cp -r /etc/* dir1                  # copy only the CONTENTS of directory
```

### Move / Rename
```bash
mv file1 new_file1                 # rename (same path = rename)
mv file1 file2 file3 /root/Documents/   # last arg must be a directory
mv dir1 dir2 dir3 dir4             # moves dir1,2,3 INTO dir4
```

### Remove
```bash
rm file1            # interactive by default for root
rm -f file1 file2 file3   # force remove
rm -d dir1           # removes an EMPTY directory
rmdir dir1            # removes an EMPTY directory
rm -rf dir1           # remove directory + contents, no prompts
```

### Quick reference table
| Activity | Syntax |
|---|---|
| Create a directory | `mkdir directory` |
| Copy a file | `cp file new-file` |
| Copy a directory + contents | `cp -r directory new-directory` |
| Move/rename | `mv file new-file` |
| Remove a file | `rm file` |
| Remove dir + contents | `rm -r directory` |
| Remove empty directory | `rmdir directory` |

> 💡 Default aliases on RHEL: `alias cp='cp -i'`, `alias mv='mv -i'`, `alias rm='rm -i'` (interactive/confirm before overwrite).

---

## 9. Links & Inodes

**Inode**: every file/directory gets an index node storing metadata — NOT the actual file content directly, but pointers to it. Metadata includes: file type, permissions, hard link count, owner ID, group ID, size, timestamps, soft/hard links, ACLs.

### Hard Link vs Soft (Symbolic) Link
| Soft Link | Hard Link |
|---|---|
| Alias/shortcut to original file (like Windows shortcut) | Exact replica pointing to same data |
| Stores only the path to the original | Contains the actual file content reference |
| Different inode number than original | **Same inode number** as original |
| Can cross filesystems/partitions | **Cannot** cross filesystems/partitions |
| Breaks (dangling) if original deleted | Still works — data persists as long as ≥1 hard link exists |
| Can link to files OR directories | Can link to files only, **not directories** |

```bash
ln newfile.txt newfile-hlink.txt        # creates hard link (same inode)
ln -s newfile-hlink.txt newfile-symlink.txt  # creates soft/symbolic link

ls -li newfile.txt newfile-hlink.txt
# both show SAME inode number, link count = 2

rm -f newfile.txt
ls -li newfile-hlink.txt
# link count drops to 1, data still accessible via hard link
```
> ⚠️ `ln /home/passwd hard-link1` across different partitions fails: `Invalid cross-device link` — hard links only work within the same filesystem.

---

## 10. Pattern Matching (Globbing)

| Pattern | Matches |
|---|---|
| `*` | any string of zero or more characters |
| `?` | any single character |
| `[abc...]` | any ONE character in the set |
| `[!abc...]` or `[^abc...]` | any ONE character NOT in the set |
| `[[:alpha:]]` | any alphabetic character |
| `[[:lower:]]` | any lowercase character |
| `[[:upper:]]` | any uppercase character |
| `[[:alnum:]]` | alphabetic char or digit |
| `[[:punct:]]` | printable, non-space, non-alphanumeric char |
| `[[:digit:]]` | single digit 0–9 |
| `[[:space:]]` | whitespace (tab, newline, space, etc.) |

```bash
ls file?          # file1, file2, ... (single char after "file")
ls [fa]*          # starts with f or a
ls [a-c]*         # starts with a, b, or c
ls [!fa]*         # starts with anything EXCEPT f or a
ls [^a-c]*        # starts with anything EXCEPT a-c
ls file[[:alnum:]]
ls *[[:space:]]*  # matches filenames containing a space
```

---

## 11. Regular Expressions & `grep`

| Symbol | Meaning |
|---|---|
| `.` | replaces any single character |
| `^` | matches start of string |
| `$` | matches end of string |
| `*` | zero or more of the preceding character |
| `\` | escapes special characters |
| `()` | groups regex |
| `?` | exactly one character (in this course's usage) |

### `grep` flags
| Flag | Meaning |
|---|---|
| `-i` | case insensitive |
| `-v` | invert match (show non-matching lines) |
| `-r` | recursive search through directory |
| `-n` | number the matching lines |
| `-l` | show only filenames that match |
| `-A3` | show 3 lines **after** match |
| `-B3` | show 3 lines **before** match |
| `-e pattern1 -e pattern2` | multiple search patterns (OR) |
| `-w` | match exact whole word |

```bash
grep cat file           # lines containing "cat"
grep ^cat file           # lines starting with "cat"
grep cat$ file            # lines ending with "cat"
grep ^cat$ file           # lines that are EXACTLY "cat"
grep c.t file             # c + any char + t (cat, cot, cut...)
grep ^c.t$ file
grep c[aou]t file           # cat, cot, cut only
grep -e cat -e tele file       # match "cat" OR "tele"
grep -l ericsson /etc/passwd
ps aux | grep ^root
```

Alternative OR syntax: `grep "pattern1\|pattern2" file`

**Quick tip:** `.` in `grep` = any char; `?` in `ls` globbing = any char (different contexts!)

---

## 12. `cut` and `tr`

### `cut` — extract sections from lines
```bash
cut -d: -f1 /etc/passwd    # -d = delimiter, -f = field number
cut -c 1-7 /etc/passwd       # cut chars 1 through 7
cut -c 25- /etc/passwd       # cut from char 25 to end
cut -c 5-                   # cut from 5th char onward
```

### `tr` — translate/delete characters
```bash
echo hello world | tr a-z A-Z              # lowercase → uppercase
echo hello world | tr [a-z] [A-Z]
echo hello world | tr [:lower:] [:upper:]
echo "Welcome To Linux" | tr [:space:] '\t'   # replace spaces with tabs
echo "Welcome To Linux" | tr -d 'W'            # delete character 'W'
echo "my ID is 73535" | tr -d [:digit:]        # delete all digits
```

---

## 13. Redirection & Piping

**Standard File Descriptors**
| FD | Stream |
|---|---|
| 0 | stdin (standard input) |
| 1 | stdout (standard output) |
| 2 | stderr (standard error) |

**Redirection operators**
| Operator | Meaning |
|---|---|
| `>` | overwrite output to file |
| `>>` | append output to file |
| `<` | redirect input from a file |
| `2>` | redirect stderr |
| `2>&1` | redirect stderr to same place as stdout |
| `&>` | redirect both stdout+stderr, overwrite |
| `&>>` | redirect both stdout+stderr, append |
| `2>/dev/null` | discard error messages |

```bash
find /etc -name passwd > /tmp/output 2> /tmp/errors   # separate output & error files
ls -t | head -n 10 > /tmp/ten-last-changed-files       # pipe example
```

> `/dev/null` = special file that quietly discards anything redirected to it (always empty).

### Piping
- A **pipe** (`|`) connects stdout of one command to stdin of the next.
- Sequence of commands separated by `|`.

```bash
echo "foo bar baz" | wc -w        # output: 3
```

---

## 14. Manual Pages (`man`)

```bash
man mkdir            # open manual page
man -K pattern         # search pattern INSIDE all man pages
man 1 passwd           # manual page in section 1
man 5 passwd           # manual page in section 5
```

**Manual sections**
| Section | Content |
|---|---|
| 1 | User commands |
| 2 | System calls |
| 3 | Library functions |
| 4 | Special files (device files) |
| 5 | File formats/configs |
| 6 | Games |
| 7 | Conventions, standards, misc |
| 8 | System administration / privileged commands |
| 9 | Linux kernel API |

**Common man page headings:** NAME, SYNOPSIS, DESCRIPTION, OPTIONS, EXAMPLES, FILES, SEE ALSO, BUGS, AUTHOR

**Other help tools:**
```bash
whereis passwd     # find binary, source, man page locations
which command       # locate the binary being executed
command --help       # quick built-in options summary
```

**`locate` vs `whereis` vs `which`:**
| Command | What it does |
|---|---|
| `which` | Shows the exact path of the executable that would run for a given command name, by searching `$PATH` only. Good for "which binary am I actually running." |
| `whereis` | Shows the binary, source code, and man page locations for a command, searching a fixed set of standard system directories (not `$PATH`). Good for a fuller picture (binary + docs). |
| `locate` | Searches a **prebuilt database** (`mlocate.db`) for any file/path on the filesystem matching a pattern — not just executables. Very fast, but the database can be stale; update it with `updatedb`. |

```bash
locate     => locate any file/command anywhere in the system (via the database)
updatedb   => updates/rebuilds the database that `locate` reads from
```

**Docs:**
- `/usr/share/doc` — local documentation (`firefox /usr/share/doc/`)
- https://docs.redhat.com, https://access.redhat.com/documentation/en/
- The Linux Documentation Project: http://tldp.org/

---

## 15. Vim Editor

### Modes
```
        i / a
[Edit mode] <----------> [Command mode] <-----> [Visual mode]
                Esc            :  Enter               v / Shift+V / Ctrl+V
                                 ↓
                        [Extended/Ex mode]
                              :wq
```

### Command Mode (default on open; press `Esc` to return)
| Key | Action |
|---|---|
| `yy` | copy (yank) a line |
| `3yy` | copy 3 lines |
| `dd` | cut a line |
| `p` | paste after cursor |
| `P` | paste before cursor |
| `/pattern` | search forward |
| `?pattern` | search backward |
| `n` | repeat search, next match |
| `N` | repeat search, previous match |

### Insert Mode (enter from command mode)
| Key | Action |
|---|---|
| `i` | insert before cursor |
| `a` | insert (append) after cursor |
| `I` | insert at beginning of line |
| `A` | insert at end of line |
| `o` | new line below current, enter insert mode |
| `O` | new line above current, enter insert mode |

### Visual Mode
| Key | Mode |
|---|---|
| `v` | character-wise visual |
| `Shift+V` | line-wise visual |
| `Ctrl+V` | block-wise visual |

### Extended (Ex) Mode
```
:%s/old/new/g     → replace every occurrence of "old" with "new" in whole file
:.!date            → insert output of `date` at cursor position
:3!date             → insert into line 3
:set number          → enable line numbers
:set nonumber         → disable line numbers
:wq                   → save & quit
:x                     → save if changes exist, then quit
:w                      → save, stay in editor
:q                       → quit (only if no unsaved changes)
:q!                       → quit, discard changes
:10                        → jump to line 10
```

**Vim cheat sheet summary**
```
Cut/copy/paste:  dd  yy  p
Join lines:      J
Delete char/word: x  X  dw
Search/repeat:    /  n
Undo/redo:        u  .
Save & exit:      ZZ / :wq / :x / :w!
```
> Note: in vim, arrow keys, Del, and Backspace all work too — not just `h j k l`.

---

## 16. Shell Variables

**Assign a value:**
```bash
VARIABLENAME=value
COUNT=40
first_name=John
file1=/tmp/abc
_ID=RH124
```
> Variable names: uppercase/lowercase letters, digits, underscore `_`. Changes are local to the **current shell only**.

**View/list variables:**
```bash
set | less        # list ALL shell variables currently set
echo $HOME          # print value of a variable
```

**Common built-in variables**
| Variable | Meaning |
|---|---|
| `$HOME` | home directory path |
| `$PWD` | current working directory |
| `$OLDPWD` | previous working directory |
| `$PATH` | colon-separated list of dirs the shell searches for executables |
| `$PS1` | primary shell prompt string |
| `$HISTFILESIZE` | number of history lines saved |

```bash
echo $PATH
# /home/user/.local/bin:/home/user/bin:/usr/share/Modules/bin:/usr/local/bin:...
# shell searches these dirs IN ORDER for the executable (e.g. ls → /usr/bin/ls)

PATH=$PATH:/home/karim   # append a new directory to PATH
```

**Unset / unexport variables**
```bash
unset x           # remove variable entirely
export -n PS1       # unexport without unsetting (keeps value, removes env export)
```

> ⚠️ Changing a variable at the prompt is **temporary** — resets on next login unless made permanent.

### Making variables permanent
Edit shell startup scripts — which one depends on shell type (login/non-login/interactive/script):
- `/etc/profile` — system-wide
- `/etc/bashrc` — system-wide, per-shell
- `~/.bashrc` — user-specific, runs on every interactive shell

```bash
# .bashrc
# Source global definitions
if [ -f /etc/bashrc ]; then
    . /etc/bashrc
fi

# User specific environment
PATH="$HOME/.local/bin:$HOME/bin:$PATH"
export PATH
```
Reload with: `source ~/.bashrc` or open a new shell (`bash`).

**`.bash_profile` vs `.bashrc`:**
| `.bash_profile` (or `.bash_login` / `.profile`) | `.bashrc` |
|---|---|
| Runs only for a **login shell** (e.g. fresh SSH login, console login, `su -`) | Runs for every **interactive non-login shell** (e.g. opening a new terminal window/tab while already logged in) |
| Good place for things that should run **once per session**: setting `$PATH`, environment variables, running startup programs | Good place for things needed in **every new shell**: aliases, shell functions, prompt (`$PS1`) customization, shell options |
| Typically sources `.bashrc` itself so both get loaded on login | Does **not** get called automatically by non-bash logins |
| System-wide equivalent: `/etc/profile` | System-wide equivalent: `/etc/bashrc` |

> Rule of thumb: **login shell → `.bash_profile`**, **every other interactive shell → `.bashrc`**. That's why `.bash_profile` commonly contains `if [ -f ~/.bashrc ]; then . ~/.bashrc; fi` to make sure `.bashrc` settings also apply at login.

---

## 17. Terminal Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+A` | jump to beginning of command line |
| `Ctrl+E` | jump to end of command line |
| `Ctrl+U` | clear from cursor to beginning of line |
| `Ctrl+K` | clear from cursor to end of line |
| `Ctrl+←` | jump to beginning of previous word |
| `Ctrl+→` | jump to end of next word |
| `Ctrl+R` | search command history |
| `Tab` (1x) | autocomplete if enough chars typed |
| `Tab` (2x) | show all possible completions |
| `\` at end of line | continue command on a new line |
| `!!` | run the last command |
| `!N` | run the Nth command in history |
| `history` | list previously run commands |

---

## 18. Misc Simple Commands

| Command | Purpose |
|---|---|
| `ifconfig` | show IP address |
| `passwd` | change password |
| `date` | show current date/time; `date +%R` (HH:MM), `date +%x` (MM/DD/YYYY) |
| `cat file` | display entire file content |
| `less file` | display one page at a time (space = next page) |
| `head -n N file` | show first N lines |
| `tail -n N file` | show last N lines |
| `echo` | display a string |

**Command syntax — right vs wrong:**
```bash
# Right
ls -l /dev
ls -a /dev
mail -s test root
who -u
ls -l -d
ls -ld

# Wrong (spacing/order errors)
ls - l /dev        # space between - and flag
ls-a /dev            # missing space before flag
mail test root -s       # option not adjacent to command
-u who                    # option before command
ls -l-d                    # flags not properly separated
```

---

## 19. Quick-Reference: File Location Cheatsheet

| Path | Purpose |
|---|---|
| `/etc` | config files |
| `/var` | variable/changing data (logs, db, cache) |
| `/usr/bin` | user commands |
| `/usr/sbin` | admin commands |
| `/usr/local/bin` | custom/local software |
| `/tmp` | temp files, purged after 10 days |
| `/var/tmp` | temp files, purged after 30 days |
| `/home` | user home directories |
| `/root` | root's home directory |
| `/boot` | boot files |
| `/dev` | device files |
| `/run` | runtime process data |

---
---

# Chapter 6 — Users, Groups & Permissions Management

## 6.1 What is a User?

- A **user account** provides security boundaries between different people and programs that can run commands.
- The system distinguishes user accounts by a unique **User ID (UID)**.
- Three main types of user accounts: **superuser**, **system users**, **regular users**.

**UID Ranges**
| UID Range | Meaning |
|---|---|
| `0` | Always assigned to the superuser account, **root** |
| `1–200` | "System users" assigned **statically** to system processes by Red Hat |
| `201–999` | "System users" used by processes that don't own files; assigned **dynamically** from the pool when the software needing them is installed |
| `1000+` | Available for assignment to **regular users** |

```bash
id                # show info about the currently logged-in user
# uid=1000(user01) gid=1000(user01) groups=1000(user01)

id user02         # show info about a specific user
# uid=1002(user02) gid=1001(user02) groups=1001(user02)
```

> 💡 By default, when you create a new user, they are automatically assigned to a **new private group whose only member is themselves**, and given a unique UID.

## 6.2 `/etc/passwd` — Local User Database

Each line = one user, **7 colon-separated fields**:

```
user01:x:1000:1000:User One:/home/user01:/bin/bash
  1    2  3    4      5           6           7
```

| # | Field | Meaning |
|---|---|---|
| 1 | Username | `user01` |
| 2 | Password placeholder | Always `x` — real (encrypted) password lives in `/etc/shadow` |
| 3 | UID | The user's numeric ID |
| 4 | GID | The GID of the user's **primary group** |
| 5 | GECOS / comment | Real name |
| 6 | Home directory | Initial working directory (`/home/user01`) |
| 7 | Login shell | Program run at login (`/bin/bash`); system users may use `/sbin/nologin` |

## 6.3 What is a Group?

- Groups grant access to files for a **set of users** instead of just one.
- Distinguished internally by a unique **Group ID (GID)**.
- Stored locally in `/etc/group`.

```
group01:x:10000:user01,user02,user03
   1     2   3          4
```
| # | Field | Meaning |
|---|---|---|
| 1 | Group name | `group01` |
| 2 | Password placeholder | Obsolete, always `x` |
| 3 | GID | Numeric group ID |
| 4 | Member list | Users who have this as a **supplementary** group |

> Every user has exactly **one primary group** (recorded in `/etc/passwd`) but can belong to **many supplementary groups** (recorded in `/etc/group`).

## 6.4 Gaining Superuser Access — `su` vs `sudo`

### `su` (switch user)
- Switches to a different user account.
- From a **regular user**, `su` prompts for the **target account's password**.
- If **root** runs `su`, no password is required.
- Omitting the username defaults to switching to **root**.

```bash
su - karim        # switch to karim (prompts for karim's password)
su -               # switch to root (prompts for root's password)
# [root@host ~]#
```
> The `-` makes it a **login shell** (loads the target user's full environment, home dir, etc.).

### `sudo`
- Used when root's account may **not have a valid password** at all (common security practice) — meaning nobody can `su` to root directly.
- Unlike `su`, `sudo` requires the user to enter **their own password**, not root's.
- Must be explicitly configured/allowed per user or group.

```bash
sudo usermod -L user01     # runs a single command as root, authenticating with your own password
```

- If a user tries `sudo` and is **not permitted**, the command is blocked, the attempt is **logged**, and by default an **email is sent to root**.

```bash
[user02@host ~]$ sudo tail /var/log/secure
[sudo] password for user02:
# → "user02 is not in the sudoers file. This incident will be reported."
```

Check the log of a failed/attempted sudo command:
```bash
tail -n 1 /var/log/secure
# regular : user NOT in sudoers ; TTY=pts/5 ; PWD=/home/regular ; USER=root ; COMMAND=/sbin/useradd ali
```

### Configuring `sudo` — `/etc/sudoers`
- Main config file: `/etc/sudoers`.
- **Never edit directly** — always use `visudo` (locks the file, prevents conflicts from simultaneous edits, validates syntax).

```bash
%wheel  ALL=(ALL)  ALL
```
- `%wheel` → the `%` means this is a **group** (group `wheel`), not a user.
- First `ALL` → applies on any host.
- `(ALL)` → can run commands **as any user**.
- Final `ALL` → can run **any command**.

> 💡 **Anyone in the `wheel` group automatically has full `sudo` privileges** — this is the standard RHEL admin group.

Other examples:
```bash
user01 ALL=(ALL) ALL          # full sudo access for a single user
%group01 ALL=(ALL) ALL         # full sudo access for a group
%wheel ALL=(ALL) NOPASSWD: ALL  # wheel group, no password prompt
%users ALL=/sbin/mount /mnt/cdrom, /sbin/umount /mnt/cdrom   # allow only specific commands
```
`/etc/sudoers` also reads drop-in files from `/etc/sudoers.d/` via:
```
#includedir /etc/sudoers.d
```
(the `#` here is a directive, not a comment).

## 6.5 Creating, Modifying & Deleting Local Users

### `useradd` — create a user
```bash
useradd username
```
- Sets up the user's home directory + account info.
- Creates a **private group** named after the user (by default).
- Account has **no valid password** yet — user can't log in until a password is set.

```bash
useradd --help              # show available options
useradd user01 -md /home/user_01 -c "Planning user" -s /bin/sh -g karim -G wheel
```

| Option | Meaning |
|---|---|
| `-m` | create the home directory |
| `-M` | do NOT create home directory |
| `-d HOME_DIR` | specify home directory path |
| `-c COMMENT` | GECOS/comment field (real name) |
| `-s SHELL` | login shell |
| `-g GROUP` | primary group |
| `-G GROUPS` | supplementary group(s), comma-separated |
| `-u UID` | specify UID |
| `-N` | do not create a private group for the user |
| `-r` | create a **system** account |
| `-o` | allow duplicate (non-unique) UID |

> Some defaults (valid UID ranges, password aging rules) come from `/etc/login.defs`. **Changing this file only affects newly created users**, not existing ones.

### `usermod` — modify an existing user
Same options as `useradd`, applied to an existing account:
```bash
usermod -u 2000 -c "user01" -g wheel -s /bin/bash user01
```

| Option | Meaning |
|---|---|
| `-c COMMENT` | change real name field |
| `-g GROUP` | change **primary** group |
| `-G GROUPS` | replace supplementary group list |
| `-a -G GROUPS` | **append** to supplementary groups (use `-a` with `-G`, otherwise `-G` replaces the whole list!) |
| `-d HOME_DIR` | change home directory path |
| `-m` | move home directory contents (must be used with `-d`) |
| `-s SHELL` | change login shell |
| `-L` | **lock** the account |
| `-U` | **unlock** the account |

```bash
usermod -G wheel user02          # replaces supplementary groups with just "wheel"
usermod -aG wheel user02         # ADDS "wheel" without removing existing groups
```

### `userdel` — delete a user
```bash
userdel username        # deletes the user but KEEPS the home directory
userdel -r username      # deletes the user AND the home directory
```

## 6.6 Creating, Modifying & Deleting Groups

```bash
sudo groupadd -g 10000 group01     # -g sets a specific GID
groupmod -n group0022 group02       # -n renames the group
groupdel group0022                   # delete a group
```

### Changing a user's primary group
```bash
usermod -g group01 user02
```

## 6.7 Managing User Passwords — `/etc/shadow`

Like `/etc/passwd`, each user has one line in `/etc/shadow` — **9 colon-separated fields**:

```
user03:$6$CSsX...output omitted...:17933:0:99999:7:2:18113:
   1          2                        3   4    5    6 7   8  9
```

| # | Field | Meaning |
|---|---|---|
| 1 | Username | |
| 2 | Encrypted password | |
| 3 | Last changed | Days since 1970-01-01 (UTC) when password was last changed |
| 4 | Min days | Minimum days that must pass before password can be changed again |
| 5 | Max days | Max days password is valid before it expires (empty = never expires by time) |
| 6 | Warn days | Days before expiry the user is warned at login |
| 7 | Inactive days | Days after expiry the password is still accepted before the account is **locked** |
| 8 | Expire date | Days since 1970-01-01 when the **account** expires (empty = never) |
| 9 | Reserved | Usually empty, reserved for future use |

### `chage` — configure password aging
```bash
chage -m 0 -M 90 -W 7 -I 14 user03
```
| Option | Meaning |
|---|---|
| `-m` | minimum days (`-d`/last change is the anchor) |
| `-M` | maximum days before expiration |
| `-W` | warning period (days before expiry) |
| `-I` | inactive days after expiry before lock |

```
time ─────────────────────────────────────────────────────►
last change (-d)  ...max days (-M)...  expiry   inactive days (-I)   locked
      │←── min days (-m) ──►│      │←warn(-W)→│                │
```

```bash
grep karim /etc/shadow
chage -m 2 -M 90 -W 5 -I 7 karim
grep karim /etc/shadow   # fields 4,5,6,7 updated: ...:2:90:5:7::
```

## 6.8 Restricting Access

```bash
sudo usermod -L user03      # lock the account (disables password login)
su - user03
# Password: redhat
# su: Authentication failure
```

Lock **and** set an expiry date in one command:
```bash
usermod -L -e 2021-12-14 karim
```
- `-e` sets the account expiry date.
- `-L` locks the user's password.

### The `nologin` Shell
- Acts as a replacement shell for accounts **not meant to log in interactively** (e.g. service accounts like a mail server's storage account).
- Security best practice: disable direct login for accounts that don't need it.

```bash
usermod -s /sbin/nologin user03
su - user03
# This account is currently not available.
```

---
---

# Chapter 7 — File Permissions

## 7.1 Linux File-System Permissions — Overview

- File permissions control access to files. Simple but flexible system.
- Every file has **three categories** of user permissions apply to:
  1. **Owning user** — normally whoever created the file
  2. **Owning group** — usually the creator's primary group (can be changed)
  3. **Other** — everyone else on the system
- **Three categories of permission**: `read`, `write`, `execute`.

## 7.2 Effects of Permissions on Files vs Directories

| Permission | Effect on Files | Effect on Directories |
|---|---|---|
| `r` (read) | Contents of the file can be read | Contents (filenames) of the directory can be **listed** |
| `w` (write) | Contents of the file can be changed | Any file in the directory can be **created or deleted** |
| `x` (execute) | File can be executed as a command | Directory contents can be **accessed** (can `cd` into it, read file info, access files if their own permissions allow) |

## 7.3 Viewing Permissions and Ownership

```bash
ls -l file      # detailed listing including permissions & ownership
ls -ld dir      # show info about the DIRECTORY itself, not its contents
```

```
File Type   Permissions   #HardLinks   Owner   Group    Size   ModTime        Name
   │        ┌──┬──┬──┐         │         │       │        │       │             │
   -      rwx r-x ---          1     walbert  support     0   Oct 31 11:06    test
          User Group Other
```

- Each file has exactly **one owner** and **one group**.
- Permissions can only be changed by the **owner** or **root**.

## 7.4 Changing Permissions — Symbolic Method (`chmod`)

```
owner → u          +  → means add            read    → r
group → g           -  → means take away      write   → w
other → o                                     execute → x
all   → a
```
`u, g, o, a` (who) + `+ , - , =` (add/remove/set exactly) + `r, w, x` (what)

```bash
chmod g+w file1                 # add write for group
chmod o+w file1                 # add write for other
chmod u-w file1                 # remove write from user
chmod u+w,g+wx,o+r file1        # multiple changes at once
chmod go-rw file1                # remove read+write from group AND other
chmod u=rw,g=r,o=r file1         # set EXACT permissions per class (resets old ones)
chmod a+x file1                   # add execute for everyone
chmod a=rw file1                   # equivalent to: chmod ugo=rw file1
chmod u= file1                      # removes ALL permissions from owner
chmod +rw file1                      # equivalent to: chmod a=rw file1 (no class = all)
chmod -R g+rwx dir1                   # -R = recursive, apply to dir + all contents
```

**Worked examples seen in lab:**
```bash
ls -ld dir1                 # d--x--x--x
chmod a=rwx dir1             # drwxrwxrwx  (=  sets EXACTLY these bits, wipes rest)
chmod a=- dir1                # d---------  (removes everything)
chmod a= dir1                  # same as above — a=  with nothing = remove all
chmod a=rw- dir1                # drw-rw-rw-
chmod +x dir1                    # drwxrwxrwx (adds x for all classes when none specified)
chmod u-wx,g-x,o-wx dir1          # dr--r--r--   (fine-grained multi-class edit)
chmod a+w dir1                     # drw-rw-rw-
chmod a=x dir1                      # d--x--x--x
```

## 7.5 Changing Permissions — Numeric (Octal) Method (`chmod`)

Each of the 3 classes (user/group/other) gets one octal digit 0–7, built from `read=4 + write=2 + execute=1`.

| Octal | Binary | Permission | Representation |
|---|---|---|---|
| 0 | 000 | no permission | `---` |
| 1 | 001 | execute | `--x` |
| 2 | 010 | write | `-w-` |
| 3 | 011 | write + execute | `-wx` |
| 4 | 100 | read | `r--` |
| 5 | 101 | read + execute | `r-x` |
| 6 | 110 | read + write | `rw-` |
| 7 | 111 | read + write + execute | `rwx` |

```bash
chmod 754 file1     # rwx r-x r--   (owner=7, group=5, other=4)
chmod 400 file1     # r-- --- ---
chmod -R 755 dir1     # recursive: rwx r-x r-x
chmod 777 file2        # rwxrwxrwx — full access to everyone
chmod 000 file2         # ---------  — no access to anyone
chmod 666 file2          # rw-rw-rw-  — default-ish read/write, no execute
```

## 7.6 Required Permissions for Common Operations

Which permissions a command needs on the **source directory**, **source file**, and **target directory**:

| Command | Source directory | Source file | Target Directory |
|---|---|---|---|
| `cd` | x | N/A | N/A |
| `ls` | x, r | N/A | N/A |
| `mkdir`, `rmdir` | x, w | N/A | N/A |
| `cat`, `less` | x | r | N/A |
| `cp` | x | r | x, w |
| `cp -r` | x, r | r | x, w |
| `mv` | x, w | **none!** | x, w |
| `vi` | x, r | r, w | N/A |
| `rm` | x, w | **none!** | N/A |

> ⚠️ **Key insight:** `mv` and `rm` need **no permission on the file itself** — only `x` (traverse) and `w` (modify directory entries) on the **containing directory**. This is because deleting/moving a file is really about editing the directory's list of entries, not the file's own content.

## 7.7 Changing File and Directory Ownership

- **Only root** can change the **owner (user)** of a file.
- **Root or the file's current owner** can change the **group** ownership.

```bash
chown karim file1              # change owner to karim
chown karim dir1                 # change owner of a directory
chown -R karim dir1               # recursive — change owner of dir + all contents
chown :sales file1                 # change GROUP ownership only (note leading colon)
chgrp sales file1                   # equivalent — change group ownership
chown karim:sales file1              # change owner AND group in one command
chown -R karim:sales dir1             # recursive owner + group change
chown root:root file2                  # reset ownership back to root
```

## 7.8 Special Permissions

Beyond the basic `rwx`, three special permission bits provide extra behavior:

| Special Permission | Effect on Files | Effect on Directories |
|---|---|---|
| `u+s` (**setuid**) | File executes **as the user that owns the file**, not the user that ran it | No effect |
| `g+s` (**setgid**) | File executes **as the group that owns the file** | Files newly created inside inherit the **group ownership of the directory** (not the creating user's group) |
| `o+t` (**sticky bit**) | No effect | Users with write access can only **delete/rename files they own**; cannot remove or overwrite files owned by others |

**Symbolic:** `setuid = u+s`, `setgid = g+s`, `sticky = o+t`
**Numeric (4th, leading digit):** `setuid = 4`, `setgid = 2`, `sticky = 1`

### Setuid — example: `passwd`
```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x. 1 root root 32648 Aug 10 2021 /usr/bin/passwd
```
- The lowercase **`s`** replaces the owner's `x` position → setuid is ON **and** owner has execute.
- If the owner does **not** have execute permission, it shows as uppercase **`S`** instead.
- This lets a regular user run `passwd` and have it execute **as root** (needed to edit `/etc/shadow`, which normal users can't touch directly).

```bash
ls -l /etc/shadow
# ----------. 1 root root 1164 ... /etc/shadow    (no access for anyone but root)

chmod u-s /usr/bin/passwd   # remove setuid
# now a regular user's `passwd` command fails:
# passwd: Authentication token manipulation error
chmod u+s /usr/bin/passwd    # restore setuid — works again
```

### Setgid — example: `/run/log/journal`
```bash
ls -ld /run/log/journal
# drwxr-sr-x+ 3 root systemd-journal 60 ... /run/log/journal
```
- Lowercase **`s`** in the group execute position = setgid ON.
- Any file/subdirectory newly created inside inherits group `systemd-journal`, **regardless of which user's primary group actually is**.

```bash
cd /run/log/journal/subdir
touch file
ls -l
# -rw-r--r--+ 1 root systemd-journal 0 ... file   ← inherited the dir's group
```

### Sticky bit — example: `/tmp`
```bash
ls -ld /tmp
# drwxrwxrwt. 16 root root 4096 ... /tmp
```
- Lowercase **`t`** in the other execute position = sticky bit ON (world-writable directory, `/tmp` needs this since everyone must be able to write there, but nobody should delete each other's files).
- Only the **file's owner** (and root) can delete files inside, even though `/tmp` itself is writable by everyone.

### Setting Special Permissions
```bash
chmod g+s directory                  # add setgid on a directory
chmod 2770 directory                  # set setgid + rwx for owner/group, nothing for other
```

**Numeric summary (4-digit form):** `[special][owner][group][other]`
```
chmod 4755 file   → setuid + rwxr-xr-x
chmod 2770 dir    → setgid + rwxrwx---
chmod 1777 dir    → sticky + rwxrwxrwx  (this is exactly /tmp's permission set)
```

## 7.9 Default File Permissions — `umask`

- When a new file or directory is created, it's assigned **initial permissions** based on two things:
  1. Whether you're creating a **regular file** or a **directory**
  2. The current **umask** value

```bash
umask          # show the current shell's umask
# root:  0022
# karim: 0002
```

- The umask value is **subtracted (masked out)** from the maximum default permissions:
  - Directories start from a max of `777` (`rwxrwxrwx`)
  - Regular files start from a max of `666` (`rw-rw-rw-` — files never get execute by default, even with an all-zero umask, for safety)

**Worked example — umask `022`:**
```
022 → 000 010 010
max dir permission (777):  111 101 101 → rwx r-x r-x  (subtract each masked bit)
max file permission (666): 110 101 101 → not applicable to files the same way —
                             actual result: rw- r-- r--  (execute bit never set on new files)
```

**Worked example — umask `002`:**
```
002 → 000 000 010
dir1 created  → rwx rwx r-x
file1 created → rw- rw- r--
```

**Worked example — umask `654`:**
```
654 → 110 101 100
dir3  → --x -w- -wx   (777 minus mask)
file3 → --- -w- -w-   (666 minus mask, no execute bit anyway)
```

### Setting the umask
```bash
umask 666           # set umask for current shell session only
touch file2; mkdir dir2
ls -ltr
# ----------.  file2   (umask 666 masks out everything but... verify per system)
# d--x--x--x.  dir2
```

### Making umask permanent
The system's default umask for Bash users is defined in `/etc/profile` and `/etc/bashrc`.
Users can override the system default in their own `.bash_profile` / `.bashrc`:
```bash
echo "umask 007" >> ~/.bashrc
# (log out and log back in for it to apply)
```

---
---

# Chapter 8 — Monitoring and Managing Linux Processes

## 8.1 What is a Process?

- A **process** is a running instance of a launched, executable program.
- Every new process is assigned a unique **process ID (PID)** for tracking and security.
- The **PID** and the **parent's process ID (PPID)** are elements of the new process environment.
- Any process may create a **child process**.
- **PID #1** is always `systemd` (the first process started by the kernel) — this is the equivalent of `initd` in RHEL 6.

## 8.2 Listing Processes — `ps`

The `ps` command lists current processes and can provide detailed information, including:
- User identification (**UID**) — determines process privileges
- Unique process identification (**PID**)
- CPU and real time already expended
- How much memory the process has allocated
- The location of process stdout, known as the **controlling terminal**
- The current process state

**Plain `ps`** (no options) — only shows processes tied to the *current* shell/terminal:
```bash
[root@server ~]# ps
   PID TTY          TIME CMD
 32066 pts/1    00:00:01 bash
 38209 pts/1    00:00:00 ps
[root@server ~]# echo $$
32066          # $$ = PID of the current shell
```

**`ps -l`** — long listing, more technical detail (F, S, UID, PID, PPID, C, PRI, NI, ADDR, SZ, WCHAN, TTY, TIME, CMD):
```bash
[regular@server ~]$ ps -l
F S   UID   PID  PPID  C PRI  NI ADDR SZ WCHAN  TTY          TIME CMD
0 S  1000  6142  6136  0  80   0    - 56029 do_wai pts/4  00:00:00 bash
0 R  1000  6249  6142  0  80   0    -    -   -     pts/4  00:00:00 ps
```

**Common option sets:**
| Style | Command | Meaning |
|---|---|---|
| BSD-style | `ps aux` | ALL processes, including ones without a controlling terminal |
| BSD-style long | `ps lax` | Long listing of ALL processes (more technical detail) |
| UNIX-style | `ps -ef` | Similar to `aux`, lists all processes |

```bash
[user@host ~]$ ps aux
USER   PID %CPU %MEM   VSZ   RSS TTY  STAT START   TIME COMMAND
root     1  0.1  0.1 51648  7504 ?    Ss   17:45   0:03 /usr/lib/systemd/syst
root     2  0.0  0.0     0     0 ?    S    17:45   0:00 [kthreadd]
...

[user@host ~]$ ps -ef
UID    PID  PPID  C STIME TTY          TIME CMD
root     1     0  0 17:45 ?        00:00:03 /usr/lib/systemd/systemd --switched-ro
root     2     0  0 17:45 ?        00:00:00 [kthreadd]
```

> `ps` output is a **single, one-time snapshot**. For a continuously-updating live view, use `top` (see §8.8).

## 8.3 Process Trees — `pstree` / `ps fax`

`ps` can display processes in a **tree format** to visualize parent/child relationships:

```bash
[root@lab01 ~]# pstree              # process status tree
[root@lab01 ~]# ps fax              # same idea (process status tree)
[root@lab01 ~]# pstree -p           # display PID of each process
[root@lab01 ~]# pstree -p karim     # process tree of a specific user
```

Example output:
```
systemd─┬─ModemManager───3*[{ModemManager}]
        ├─NetworkManager──2*[{NetworkManager}]
        ├─accounts-daemon──3*[{accounts-daemon}]
        ├─sshd───sshd-session───sshd-session───bash───pstree
        │         └─sshd-session───sshd-session───bash
        ...
```

Scoped to one user:
```bash
[root@server ~]# pstree -p regular
sshd-session(6136)───bash(6142)

systemd(3441)───(sd-pam)(3444)
                └─dbus-broker-lau(6271)───dbus-broker(6272)
```

## 8.4 Finding Processes — `pgrep` / `pidof`

`pgrep` behaves much like `pkill` (same options), except it **lists** matching processes instead of killing them:

```bash
pgrep -u user -l         # show process name(s) of a specific user
pgrep -u karim -l
# 38236 systemd
# 38239 (sd-pam)
# 38247 sshd
# 38248 bash
# 38282 vim

pgrep -u regular          # just PIDs
pidof sleep                # PID(s) of a command by name
```

## 8.5 Job Control — Foreground & Background

- **Job control** is a shell feature that lets a single shell instance run and manage multiple commands.
- Only **one job** can read input / keyboard-generated signals from a terminal at a time — this is the **foreground** process of that controlling terminal.
- A **background** process of a terminal is a member of any other job associated with that terminal. It cannot read input or receive keyboard interrupts, but may still write to the terminal. A background job may be **stopped (suspended)** or **running**. If a running background job tries to read from the terminal, it is automatically suspended.
- Each terminal is its own **session**, and can have one foreground process plus any number of independent background processes. A job belongs to exactly one session (its controlling terminal's).

**Starting a job in the background** — append `&`:
```bash
[root@server ~]# ls -lR / &>/tmp/all-files.txt &
[1] 38302

[root@server ~]# jobs
[1]+  Exit 1     ls --color=auto -lR / &> /tmp/all-files.txt

[root@server ~]# sleep 100 &
[1] 38304

[root@server ~]# jobs
[1]+  Running    sleep 100 &
```

**Suspending a foreground job & sending it to background:**
```bash
sleep 10000
^Z                                  # Ctrl+Z suspends it
[1]+  Stopped        sleep 10000

[user@host ~]$ bg %1                # resume it, running in the background
[1]+ sleep 10000 &
```

- `ps j` — displays information relating to jobs.

## 8.6 Killing Processes — Signals

The `kill` command sends a **signal** to a process by PID number. Despite its name, `kill` can send **any** signal — not just those that terminate a program. List all available signal names/numbers with:

```bash
kill -l
#  1) SIGHUP     2) SIGINT    3) SIGQUIT   4) SIGILL    5) SIGTRAP
#  6) SIGABRT    7) SIGBUS    8) SIGFPE    9) SIGKILL  10) SIGUSR1
# 11) SIGSEGV   12) SIGUSR2  13) SIGPIPE  14) SIGALRM  15) SIGTERM
# ... (64 total)
```

**Most important signals:**
| Signal | Meaning |
|---|---|
| `kill -15` / `kill` (default) | **SIGTERM** — terminate the process cleanly |
| `kill -9` | **SIGKILL** — aggressive/forced termination (emergency use only, **not recommended** as a first resort — the process cannot clean up) |
| `kill -1` | **SIGHUP** — reload / re-read the configuration without terminating the process |

```bash
pidof vim
# 4123
kill 4123                # default = SIGTERM (15) — clean termination

pidof vim
# 7073
kill -9 7073              # SIGKILL — forceful
kill -SIGKILL 7073         # same thing, by name

pkill vim                   # kill by process NAME instead of PID (default SIGTERM)
killall vim                  # same idea — kills all processes named "vim"
pkill -U user                 # kill all processes owned by "user"
```

Example — kill all `sleep` processes at once:
```bash
[root@server ~]# pidof sleep
38334 38333 38332
[root@server ~]# killall sleep
[1]   Terminated    sleep 1000
[2]-  Terminated    sleep 1000
[3]+  Terminated    sleep 1000
```

## 8.7 Logging Users Out Administratively

You may need to log other users off the system for reasons such as: a security violation, an unresponsive session, overused resources, or improper access to materials. In these cases, administratively terminate their session using signals.

First identify the PIDs to kill using **`pgrep`**, then kill them with **`pkill`**:
```bash
[root@host ~]# pgrep -l -u bob
6964 bash
6998 sleep
6999 sleep
7000 sleep

[root@host ~]# pkill -SIGKILL -u bob      # kill every process owned by bob
[root@host ~]# pgrep -l -u bob             # confirm — nothing left
```

## 8.8 Real-Time Process Monitoring — `top`

`top` gives a **dynamic**, continuously-updating view of system processes (unlike the one-time snapshot from `ps`).

```bash
top                # live view
top -n 2           # max number of iterations/frames before ending
top -d 2           # delay (seconds) between each screen update
```

**Interactive keystrokes inside `top`:**
| Key | Purpose |
|---|---|
| `1` | Toggle showing all CPU cores individually vs summary |
| `s` | Change the default refresh rate (default: 3 seconds) |
| `h` or `?` | Help for interactive keystrokes |
| `k` | Kill a process (prompts for PID + signal) |
| `r` | Renice a process |
| `M` / `Shift+M` | Sort by memory usage (descending) |
| `P` / `Shift+P` | Sort by CPU utilization (descending) |
| `n` | Change number of processes shown |
| `w` | Save current display configuration |
| `q` | Quit |
| `L, T, M` | Toggle load/threads/memory header lines |
| `Shift+H` | Toggle threads — show process summary vs individual threads |
| `U, Shift+U` | Filter by a specific username |

## 8.9 Process Scheduling & Priority — `nice` / `renice`

- Linux runs many processes "simultaneously" using **time-slicing**; the kernel component that performs the switching is the **process scheduler**.
- There are exactly **40 levels of niceness** a process can have, ranging from **-20 to 19**.
- By default, a process **inherits** its nice level from its parent — usually **0**.
- **Higher** nice values = **less** priority (nicer to other processes). **Lower** (more negative) nice values = **higher** priority.
- Only **root** may set **negative** nice values or lower the nice level of an existing process.
- **Unprivileged users** may only set **positive** nice levels on their own processes, and can only **raise** (never lower) an existing process's nice value.

**Viewing nice values:**
```bash
ps l                                          # shows NI column
ps axo user,pid,nice,command                  # custom columns
ps axo user,pid,command,nice --sort=nice       # sort by nice value
ps axo user,pid,command,nice --sort=user        # sort by user

ps axo user,pid,nice,command | grep ^karim
# karim   38349   0  /usr/lib/systemd/systemd --user
```

**`nice`** — start a NEW process with a user-defined priority (default niceness applied by `nice` alone is **10**):
```bash
nice vim text &            # start vim with default nice offset (10)
nice -n 5 vim text &        # start vim with a specific nice value
```

**`renice`** — change the priority of an **already-running** process:
```bash
renice 10 38505
# 38505 (process ID) old priority 0, new priority 10

renice 19 $(pgrep sleep)     # renice ALL matching PIDs at once
# 38505 (process ID) old priority 10, new priority 19
# 38506 (process ID) old priority 0, new priority 19
# 38507 (process ID) old priority 0, new priority 19
```
> Inside `top`, press **`r`** to renice a process interactively (prompts for PID, then new value).

---
---

# Chapter 9 — Managing Services with `systemd`

## 9.1 Introduction to systemd

- In Red Hat Enterprise Linux, the **first process that starts (PID 1)** is **`systemd`**.
- The `systemd` daemon manages startup for Linux, including service startup and service management in general. It activates system resources, server daemons, and other processes both at **boot time** and on a **running system**.

## 9.2 Listing Service Units

Use `systemctl` to explore the current state of the system.

```bash
systemctl list-units --type=service          # lists all currently loaded, ACTIVE service units (default)
systemctl list-units --type=service --all      # lists ALL service units regardless of activation state
systemctl --failed --type=service               # lists FAILED service units
```
> Use the `--state=` option to filter further by the values shown in the `LOAD`, `ACTIVE`, or `SUB` columns.

## 9.3 Viewing Service States — `systemctl status`

View the status of a specific unit:
```bash
systemctl status sshd.service
```
```
● sshd.service - OpenSSH server daemon
   Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2022-12-21 11:48:58 EET; 3h 16min ago
     Docs: man:sshd(8)
           man:sshd_config(5)
 Main PID: 1017 (sshd)
    Tasks: 1 (limit: 12004)
   Memory: 5.8M
      CPU: 581ms
   CGroup: /system.slice/sshd.service
           └─1017 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
```
> If the unit type is omitted, `systemctl status NAME` will show the status of a **service** unit if one exists by that name.

**Key fields in the output:**
| Field | Description |
|---|---|
| Loaded | Whether the service unit is loaded into memory |
| Active | Whether the service unit is running, and if so, how long |
| Main PID | The main process ID of the service, including command name |
| Status | Additional information about the service |

**Service state keywords (in `systemctl` output):**
| Keyword | Description |
|---|---|
| `loaded` | Unit configuration file has been processed |
| `active (running)` | Running with one or more continuing processes |
| `active (exited)` | Successfully completed a one-time configuration |
| `active (waiting)` | Running but waiting for an event |
| `inactive` | Not running |
| `enabled` | Is started at boot time |
| `disabled` | Is not set to be started at boot time |
| `static` | Cannot be enabled, but may be started automatically by an enabled unit |

## 9.4 Verifying Specific States

```bash
systemctl is-active sshd.service      # → active | inactive
systemctl is-enabled sshd.service      # → enabled | disabled
systemctl is-failed sshd.service        # → active | failed
systemctl is-system-running              # → overall system state, e.g. "running"

systemctl --failed --type=service         # list ALL failed units
```

## 9.5 Controlling System Services

```bash
systemctl start sshd.service       # start a service
systemctl stop sshd.service          # stop a currently running service
systemctl restart sshd.service        # restart a service (full stop + start)
systemctl reload sshd.service          # re-read the configuration file WITHOUT stopping the service
```

## 9.6 Listing Unit Dependencies

`systemctl list-dependencies UNIT` displays a hierarchy mapping of dependencies required to start the unit:
```bash
systemctl list-dependencies sshd.service
# sshd.service
# ├─system.slice
# ├─sshd-keygen.target
# │ ├─sshd-keygen@ecdsa.service
# │ ├─sshd-keygen@ed25519.service
# │ └─sshd-keygen@rsa.service
# └─sysinit.target
#   ...
```

## 9.7 Masking and Unmasking Services

**Masking** completely disables a service — it can't be started **manually or at boot**, until unmasked. This is done by symlinking the unit file to `/dev/null`.

```bash
systemctl mask sendmail.service
# Created symlink /etc/systemd/system/sendmail.service → /dev/null

systemctl list-unit-files --type=service | grep sendmail
# sendmail.service   masked

systemctl start sendmail.service
# Failed to start sendmail.service: Unit sendmail.service is masked.

systemctl unmask sendmail
# Removed "/etc/systemd/system/sendmail.service"
```

## 9.8 Enabling Services to Start or Stop at Boot

```bash
systemctl enable sshd.service       # configure the service to start at boot
systemctl disable sshd.service        # prevent the service from starting automatically at boot
```
> `enable`/`disable` only control **boot-time** startup — they do not start or stop the service *right now*. Combine with `start`/`stop` as needed (or use `systemctl enable --now UNIT`).

## 9.9 Summary of `systemctl` Commands

| Task | Command |
|---|---|
| View detailed information about a unit's state | `systemctl status UNIT` |
| Stop a service on a running system | `systemctl stop UNIT` |
| Start a service on a running system | `systemctl start UNIT` |
| Restart a service on a running system | `systemctl restart UNIT` |
| Reload the configuration file of a running service | `systemctl reload UNIT` |
| Completely disable a service from being started, both manually and at boot | `systemctl mask UNIT` |
| Make a masked service available again | `systemctl unmask UNIT` |
| Configure a service to start at boot time | `systemctl enable UNIT` |
| Disable a service from starting at boot time | `systemctl disable UNIT` |
| List units required and wanted by the specified unit | `systemctl list-dependencies UNIT` |

---
---

# Chapter 10 — OpenSSH & Secure Remote Access

## 10.1 What is OpenSSH?

- **OpenSSH** implements the **Secure Shell (SSH)** protocol on Red Hat Enterprise Linux systems.
- The SSH protocol enables systems to communicate in an **encrypted and secure fashion over an insecure network**.
- The first time a user connects to a particular server via `ssh`, the `ssh` command stores the server's **public key** in the user's `~/.ssh/known_hosts` file.

**SSH connection flow:**
```
SSH Client                                    SSH Server
    │  1. Client initiates connection by contacting server ─────►
    │  ◄───────────────── 2. Sends server public key ────────────│
    │  3. Negotiate parameters and open secure channel ◄────────►│
    │  4. User login to server host operating system ───────────►│
```

## 10.2 Secure Shell Examples

**Interactive login:**
```bash
[user01@host ~]$ ssh user02@remotehost
user02@remotehost's password: shadowman
...output omitted...
[user02@remotehost ~]$
```
Logs you in as `user02`, prompting for that user's password on the remote system.

**Run a single remote command (no interactive shell):**
```bash
[student@servera ~]$ ssh student@serverb hostname
student@serverb's password: student
serverb.lab.example.com
```
Runs the `hostname` command on `serverb` as `student` without dropping into a remote interactive shell.

**First-time connection & host key verification:**
```bash
[root@client ~]# ssh karim@10.140.200.29
The authenticity of host '10.140.200.29 (10.140.200.29)' can't be established.
ED25519 key fingerprint is SHA256:z9gjRbg/pF601acxfFr4nwIpaR9PmCivFMYVTDwvgQ0.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.140.200.29' (ED25519) to the list of known hosts.
karim@10.140.200.29's password:
```
The confirmed host key is then stored in `~/.ssh/known_hosts` (one line per key type — ED25519, RSA, ECDSA, etc.).

## 10.3 SSH Key-Based Authentication

You can configure an SSH server to allow authentication **without a password** using key-based authentication, based on a **private/public key scheme**.

**Generating SSH keys:**
```bash
ssh-keygen
# Generating public/private rsa key pair.
# Enter file in which to save the key (/root/.ssh/id_rsa):
```
- By default, keys are saved as `~/.ssh/id_rsa` (private) and `~/.ssh/id_rsa.pub` (public).
- Keys are stored in the `.ssh/` directory of the user's home directory.
- Required permission modes: **`600`** on the private key, **`644`** on the public key.

```bash
ls -l ~/.ssh/
# -rw-------. 1 root root 2610 ... id_rsa
# -rw-r--r--. 1 root root  573 ... id_rsa.pub
```

## 10.4 Sharing the Public Key — `ssh-copy-id`

Before key-based authentication can be used, the **public key** must be copied to the destination system.

```bash
ssh-copy-id -i .ssh/id_rsa.pub user@remotehost
```
- If the path to the public key is omitted, `ssh-copy-id` defaults to `/home/user/.ssh/id_rsa.pub`.

## 10.5 `/etc/ssh/` Directory Contents

```bash
cd /etc/ssh/
ls -l
```
| File | Purpose |
|---|---|
| `moduli` | Diffie-Hellman key exchange parameters |
| `ssh_config` | System-wide **client**-side SSH configuration |
| `ssh_config.d/` | Drop-in directory for client config snippets |
| `sshd_config` | Main **server**-side (daemon) configuration file |
| `sshd_config.d/` | Drop-in directory for server config snippets |
| `ssh_host_ecdsa_key` / `.pub` | Host's ECDSA key pair |
| `ssh_host_ed25519_key` / `.pub` | Host's ED25519 key pair |
| `ssh_host_rsa_key` / `.pub` | Host's RSA key pair |

## 10.6 Customizing the OpenSSH Service Configuration

- OpenSSH's service is provided by a daemon called **`sshd`**. Its main configuration file is **`/etc/ssh/sshd_config`**.
- The server (daemon) config file **includes** any `*.conf` files under `/etc/ssh/sshd_config.d/` automatically:
```
Include /etc/ssh/sshd_config.d/*.conf
```

### Prohibit the superuser (root) from logging in via SSH
It's good practice to prohibit direct root login from remote systems (reduces attack surface / brute-force risk on a well-known account).

- Controlled by the **`PermitRootLogin`** setting in `/etc/ssh/sshd_config`.
- `PermitRootLogin yes` → root logins are permitted (not recommended).
- The SSH server (`sshd`) must be **reloaded** for configuration changes to take effect:
```bash
systemctl reload sshd
```

### Disable password-based authentication (force key-based only)
```
# In /etc/ssh/sshd_config
PasswordAuthentication no
```
Then save and reload:
```bash
:wq
systemctl reload sshd
```

---
---

# Chapter 11 — System Logging & Time Management

## 11.1 System Logging Overview

- Processes and the operating system **kernel** record a log of events that happen. These logs are used to **audit the system** and **troubleshoot problems**.
- Many systems record logs of events in **text files** kept in the **`/var/log`** directory. These can be inspected with normal text utilities such as `less` and `tail`.
- In RHEL 9, syslog messages are handled by **two services**:

| Service | Role |
|---|---|
| **`systemd-journald`** | A component of `systemd` responsible for viewing and management of log files (the binary "journal") |
| **`rsyslog`** | Sorts and writes syslog messages to log files that **persist across reboots** in `/var/log` |

## 11.2 Selected System Log Files

| Log File | Type of Messages Stored |
|---|---|
| `/var/log/messages` | Most syslog messages are logged here. Exceptions: authentication, email processing, scheduled job execution, and purely debugging-related messages |
| `/var/log/secure` | Syslog messages related to security and authentication events |
| `/var/log/maillog` | Syslog messages related to the mail server |
| `/var/log/cron` | Syslog messages related to scheduled job execution |
| `/var/log/boot.log` | Non-syslog console messages related to system startup |

## 11.3 Overview of Syslog Priorities

The standard **eight** syslog priorities, from **highest to lowest**:

| Code | Priority | Severity |
|---|---|---|
| 0 | `emerg` | System is unusable |
| 1 | `alert` | Action must be taken immediately |
| 2 | `crit` | Critical condition |
| 3 | `err` | Non-critical error condition |
| 4 | `warning` | Warning condition |
| 5 | `notice` | Normal but significant event |
| 6 | `info` | Informational event |
| 7 | `debug` | Debugging-level message |

## 11.4 Reviewing Syslog Files — `rsyslog`

The `rsyslog` service uses the **facility** and **priority** of log messages to decide how to handle them. This is configured by rules in **`/etc/rsyslog.conf`**.

**Sample rules:**
```
#### RULES ####

# Log all kernel messages to the console.
# Logging much else clutters up the screen.
#kern.*                                                /dev/console

# Log anything (except mail) of level info or higher.
# Don't log private authentication messages!
*.info;mail.none;authpriv.none;cron.none               /var/log/messages

# The authpriv file has restricted access.
authpriv.*                                              /var/log/secure

# Log all the mail messages in one place.
mail.*                                                  -/var/log/maillog

# Log cron stuff
cron.*                                                  /var/log/cron
```
Rule format: `facility.priority    destination`

After editing `/etc/rsyslog.conf`, restart the service to apply changes:
```bash
less /etc/rsyslog.conf
systemctl restart rsyslog.service
```

## 11.5 Log Rotation — `logrotate`

Configured in **`/etc/logrotate.conf`** (plus drop-in files under `/etc/logrotate.d/`), `logrotate` prevents log files from growing indefinitely.

```
# see "man logrotate" for details

# global options do not affect preceding include directives

# rotate log files weekly
weekly

# keep 4 weeks worth of backlogs
rotate 4

# create new (empty) log files after rotating old ones
create

# use date as a suffix of the rotated file
dateext

# uncomment this if you want your log files compressed
#compress

# packages drop log rotation information into this directory
include /etc/logrotate.d
```

## 11.6 Reviewing the systemd Journal — `journalctl`

The **journal** is `systemd-journald`'s structured, binary log — `journalctl` is the tool to read it.

- `journalctl` **highlights** important messages: entries at **notice** or **warning** priority appear in **bold**; entries at **error** priority or higher appear in **red**.

```bash
journalctl -n 5           # show the last 5 log entries (default -n with no number = last 10)
journalctl -f              # "follow" mode — like tail -f; outputs last 10 lines then streams new entries; Ctrl+C to exit
journalctl -p err           # show entries at the "err" priority or higher
journalctl -p info            # list entries at "info" priority or higher
journalctl --since yesterday    # entries since a relative/absolute time
journalctl _PID=1                # filter by a specific PID (systemd-style field match)
journalctl _UID=0                 # filter by a specific UID
```

## 11.7 Making the Journal Persistent

By default the journal lives in **`/run/log/journal`**, which is **volatile** (wiped on reboot, since `/run` is tmpfs).

```bash
ls -ld /run/log/journal
# drwxr-sr-x+ 3 root systemd-journal 60 ... /run/log/journal
```

To make journal logs **persist across reboots**, create `/var/log/journal` with the correct ownership/permissions, then set `Storage=persistent`:

```bash
mkdir /var/log/journal
chown -R root:systemd-journal /var/log/journal
chmod g+s /var/log/journal          # setgid so new files inherit the systemd-journal group

vi /etc/systemd/journald.conf
```
```ini
[Journal]
Storage=persistent
#Compress=yes
#Seal=yes
#SplitMode=uid
#SyncIntervalSec=5m
#RateLimitIntervalSec=30s
#RateLimitBurst=10000
```
Save (`:wq`) — journald will now log persistently under `/var/log/journal/`.

## 11.8 Maintaining Accurate Time — `timedatectl`

`timedatectl` shows and manages current time-related system settings: current time, time zone, and NTP synchronization status.

```bash
timedatectl                          # overview of current time settings
# Local time: Sun 2023-01-08 06:27:30 AST
# Universal time: Sun 2023-01-08 10:27:30 UTC
# RTC time: Sun 2023-01-08 10:27:30
# Time zone: America/Aruba (AST, -0400)
# System clock synchronized: no
# NTP service: active
# RTC in local TZ: no

timedatectl list-timezones             # list the available timezone database entries
timedatectl set-timezone Africa/Cairo    # change the system's current timezone (root only)
timedatectl set-timezone America/Aruba

tzselect                                  # interactive helper to determine the right timezone name

timedatectl set-time 9:00:00               # change the system's current time
                                             # format: "YYYY-MM-DD hh:mm:ss" (date or time may be omitted)
```

## 11.9 Quick Reference: Most-Used `journalctl` Options

| Command | Purpose |
|---|---|
| `journalctl` | Show the entire journal (oldest → newest) |
| `journalctl -n` | Show the last **10** log entries (default) |
| `journalctl -n 5` | Show the last **5** log entries |
| `journalctl -p [priority]` | Filter by priority level (`emerg`…`debug`), e.g. `journalctl -p info` |
| `journalctl -f` | Follow mode — stream new entries live (like `tail -f`) |
| `journalctl --since yesterday` | Show entries since a given time expression |
| `journalctl --until "2024-01-01"` | Show entries up to a given time |
| `journalctl _PID=1` | Filter entries by a specific PID |
| `journalctl _UID=0` | Filter entries by a specific UID |
| `journalctl -u UNIT` | Filter entries for a specific systemd unit (e.g. `sshd.service`) |
| `journalctl -k` | Show only kernel messages (like `dmesg`) |
| `journalctl --disk-usage` | Show how much disk space the journal is using |


---
---

# Chapter 12 — Manage Networking

## 12.1 TCP/IP Network Model

- The **TCP/IP network model** is a simplified, four-layer set of protocols describing how data is packetized, addressed, transmitted, routed, and received between computers over a network (RFC 1122).
- It maps loosely onto the 7-layer OSI model, with several OSI layers collapsed together.

**The four TCP/IP layers (top → bottom):**

| TCP/IP Layer | Purpose | Example protocols/services | Corresponding OSI layers |
|---|---|---|---|
| **Application** | App-to-app communication so clients/servers interoperate across platforms | SSH, HTTPS, FTP, SMTP, DNS, DHCP, TLS/SSL | Application, Presentation, Session |
| **Transport** | End-to-end delivery between processes (ports) | **TCP** (reliable, connection-oriented), **UDP** (connectionless datagram) | Transport |
| **Internet** (network) | Carries data from source host to destination host across networks | **IPv4**, **IPv6**, ICMP, IPsec | Network |
| **Link** (media access) | Connection to the physical medium | Ethernet (802.3), Wi-Fi (802.11), MAC addressing | Data link, Physical |

- Application protocols use either **TCP** or **UDP** ports. Well-known/registered ports are listed in **`/etc/services`**.
- A **socket** = the combination of an **IP address + port number**. Every packet has a source socket and a destination socket — useful when monitoring/filtering traffic.
- Each host has an **IP address** and a **prefix** to determine its network address. **Routers** connect different networks together.
- Every physical network device has a **MAC (Media Access Control) address** — a hardware address that identifies it on the local network segment.

---

## 12.2 Network Interface Names

- Older RHEL versions named interfaces `eth0`, `eth1`, `eth2`... in **detection order** — but detection order isn't guaranteed to stay consistent across reboots (PCIe doesn't guarantee ordering), so names could shift unexpectedly.
- **RHEL 7+** uses **persistent naming**: names are generated from firmware info, PCI bus topology, and device type — so a given piece of hardware keeps the same name across reboots, even if other hardware is added/removed.

**Naming prefix by interface type:**
| Prefix | Interface type |
|---|---|
| `en` | Ethernet |
| `wl` | WLAN (Wi-Fi) |
| `ww` | WWAN (mobile broadband) |

**Naming suffix (location info):**
| Pattern | Meaning | Example |
|---|---|---|
| `oN` | On-board device, unique index `N` from firmware | `eno1` = on-board Ethernet device 1 |
| `sN` | Device in PCI hotplug slot `N` | `ens3` = Ethernet card in PCI hotplug slot 3 |
| `pMsN` | Device on PCI bus `M`, slot `N` | `wlp4s0` = WLAN card on PCI bus 4, slot 0 |
| `...fN` | Function `N` of a multi-function device (appended) | `enp0s1f0` / `enp0s1f1` = functions 0 and 1 of the same card on bus 0, slot 1 |

> 💡 A system with a **single** network interface still gets a name from the hardware-information scheme (not the old `eth0` kernel scheme), because persistent naming means the name is set once and never changes even if hardware is added/removed later.

---

## 12.3 IPv4 Addresses, Subnets & Netmasks

- An **IPv4 address** is a **32-bit** number, written as four 8-bit decimal octets (0–255) separated by dots.
- Split into two parts: **network prefix** (identifies the subnet) + **host number** (identifies a specific host on that subnet).
- Hosts sharing the same network prefix are on the same subnet and can talk directly, without a router. A **gateway** (usually a router) connects different networks.

> **segment vs subnet:** *segment* usually refers to the physical/virtual link layer; *subnet* refers to the logical network-layer addressing of that segment. *Subnetting* = dividing one large network address into multiple smaller subnets.

- Historically, fixed prefix sizes existed: **8 bits = Class A**, **16 bits = Class B**, **24 bits = Class C** (for unicast). Modern networking uses **CIDR (Classless Inter-Domain Routing)**, where the prefix can be any length — but admins still informally say "a class C-sized network" etc.

**Netmask notation — two equivalent forms:**
| Form | Example |
|---|---|
| CIDR notation | `/24` |
| Dotted-decimal | `255.255.255.0` |

- A **longer** netmask (e.g. `/28`) = fewer host bits = fewer possible hosts, smaller subnet.
- A **shorter** netmask (e.g. `/16`) = more host bits = more possible hosts, larger subnet.

### Key subnet addresses
| Address | Definition |
|---|---|
| **Network address** | Lowest address in the subnet — host bits all `0` |
| **Broadcast address** | Highest address in the subnet — host bits all `1`; used to send to every host on the subnet |
| **Gateway address** | Any unique host address in the subnet, by convention the **first** usable address (host bits all `0` except the last bit = `1`). Not mandatory — subnets with no external routing needs may have no gateway. |

### Calculating network/host bits
- **Binary AND** the IP address with the netmask (up through the prefix length) → gives the **network** portion.
- **Binary OR** the remaining bits → gives the **host** range boundaries.

```
IP Address:  192.168.5.3   = 11000000.10101000.00000101.00000011
Netmask:     255.255.255.0 = 11111111.11111111.11111111.00000000   (Prefix /24)
                              └──────────Network──────────┘└Host┘
```

```
IP Address:  172.17.5.3    = 10101100.00010001.00000101.00000011
Netmask:     255.255.0.0   = 11111111.11111111.00000000.00000000   (Prefix /16)
                              └────Network────┘└──────Host───────┘
```

### Worked examples

**192.168.1.107/24** — a normal class-C-sized network (8 host bits, 254 usable hosts)
| Field | Value |
|---|---|
| Network prefix | `/24` = `255.255.255.0` |
| Network address | `192.168.1.0` |
| Address range for hosts | `192.168.1.1` – `192.168.1.254` |
| Broadcast address | `192.168.1.255` |

**172.16.181.23/19** — a partial-octet (variable-length) netmask (13 host bits, 8190 usable hosts)
| Field | Value |
|---|---|
| Network prefix | `/19` = `255.255.224.0` |
| Network address | `172.16.160.0` |
| Address range for hosts | `172.16.160.1` – `172.16.191.254` |
| Broadcast address | `172.16.191.255` |

**10.1.1.18/8** — a large network (24 host bits, 16,777,214 usable hosts)
| Field | Value |
|---|---|
| Network prefix | `/8` = `255.0.0.0` |
| Network address | `10.0.0.0` |
| Address range for hosts | `10.0.0.1` – `10.255.255.254` |
| Broadcast address | `10.255.255.255` |

---

## 12.4 IPv4 Routes

- Every host has a **routing table** determining which network interface to use for a given destination network.
- A routing table entry lists: **destination network**, **interface** to use, and (if needed) the **router IP** that forwards the packet toward its destination.
- If **multiple** entries match a destination, the entry with the **longer (more specific) prefix wins**.
- If **no** entry matches, the packet uses the **default route** (`0.0.0.0/0`) — which points at the local gateway router.
- Routers forward non-locally-addressed traffic using their own routing table — possibly straight to the destination host (if on a directly attached subnet) or on to another router. This repeats (hop by hop) until the packet arrives.

**Example routing table (for host `hostb`, with interfaces `ensp01` and `ensp02`):**
| Destination | Interface | Router (if needed) |
|---|---|---|
| `192.168.5.0/24` | `ensp01` | — |
| `192.168.6.0/24` | `ensp02` | — |
| `172.17.0.0/16` | `ensp01` | `192.168.5.1` |
| `0.0.0.0/0` (default) | `ensp01` | `192.168.5.1` |

- Traffic to `192.168.6.0/24` → goes out **directly** via `ensp02` (directly attached network — closest/most specific match).
- Traffic to `172.17.50.120` → matches the `172.17.0.0/16` entry → sent via `ensp01`, forwarded through router `192.168.5.1` (this router is **not** directly attached — an admin configured this route manually with knowledge of the topology).
- Traffic to the Internet (no matching entry) → falls through to the **default route**, also via `ensp01`/`192.168.5.1`.

### IPv4 address & route configuration methods
- **DHCP**: a local DHCP client queries the subnet, negotiates a unique address + settings for a lease period, and must periodically renew the lease.
- **Static**: settings read from local configuration files — must be coordinated with the network admin to avoid conflicts.

---

## 12.5 IPv6 Addresses & Subnets

- IPv6 greatly expands the available address space; used heavily in enterprise networks and especially mobile/ISP networks.
- RHEL operates in **dual-stack mode by default** — a single interface can hold both IPv4 and IPv6 addresses simultaneously.

### IPv6 address format
- **128-bit** number, written as **8 colon-separated groups** of 4 hexadecimal digits (nibbles); each group = 16 bits.

```
2001:0db8:0000:0010:0000:0000:0000:0001    (full form)
2001:db8:0:10:0:0:0:1                      (leading zeros suppressed per group)
2001:db8:0:10::1                           (consecutive all-zero groups compressed with ::)
```

**Rules for writing IPv6 addresses cleanly:**
- Suppress leading zeros within a group.
- Use exactly **one** `::` block to compress the *longest run* of consecutive all-zero groups.
- If two equal-length runs of zero groups exist, compress the **leftmost** with `::` and write the rightmost as `:0:`.
- Never use `::` to compress a **single** zero group — write `:0:` instead; save `::` for runs of 2+ groups.
- Always use **lowercase** `a`–`f`.

> **Important:** When writing a TCP/UDP port after an IPv6 address, wrap the address in square brackets so the port isn't mistaken for part of the address: `[2001:db8:0:10::1]:80`

### IPv6 subnets
- A normal IPv6 unicast address splits into **network prefix** + **interface ID**.
- The **standard subnet mask is `/64`** for almost all normal addresses (64 bits network + 64 bits host/interface ID → 2^64 possible hosts per subnet).
- Providers typically allocate a **shorter** prefix (e.g. `/48`) to an organization, leaving room to create many `/64` subnets from it (a `/48` → 16 bits available → up to 65,536 `/64` subnets).

```
IPv6 address:        2001:db8:0:1::1/64
Allocation from ISP: 2001:db8::/48

2001:0db8:0000:0001 : 0000:0000:0000:0001
└─────/48 allocation─┘└─16 bits for local subnets─┘└──────interface ID (64 bits)──────┘
```

### Common/reserved IPv6 addresses and networks
| Address/network | Purpose | Description |
|---|---|---|
| `::1/128` | Localhost | IPv6 equivalent of `127.0.0.1/8`, on the loopback interface |
| `::` | Unspecified address | IPv6 equivalent of `0.0.0.0`; a service using it listens on all configured addresses |
| `::/0` | Default route | IPv6 equivalent of `0.0.0.0/0` — matched when no more specific route exists |
| `2000::/3` | Global unicast addresses | "Normal" routable IPv6 addresses, allocated by IANA (`2000::/16` – `3fff::/16`) |
| `fd00::/8` | Unique local addresses (RFC 4193) | Closest IPv6 equivalent to RFC 1918 private ranges; self-allocated (randomly pick a `/48`), not usable on the public Internet |
| `fe80::/10` | Link-local addresses | Auto-configured on every interface; usable only on the local link (`fe80::/64`) |
| `ff00::/8` | Multicast | IPv6 equivalent of `224.0.0.0/4`; IPv6 has **no broadcast address**, so multicast fills that role |

- **Two reserved interface IDs** cannot be used as a normal host address on a subnet:
  - The all-zeros ID `0000:0000:0000:0000` ("subnet router anycast") — e.g. on `2001:db8::/64`, the anycast address is `2001:db8::`.
  - The range `fdff:ffff:ffff:ff80` through `fdff:ffff:ffff:ffff`.

### Link-local addresses
- Every IPv6 interface **automatically** configures a link-local address on `fe80::/64` — unroutable, used only to talk to other hosts on the same local link.
- In **RHEL 9**, NetworkManager generates a **random but stable** interface ID (RFC 7217 algorithm) rather than deriving it from the MAC address (which would leak hardware identity/privacy info). Controlled by the `ipv6.addr-gen-mode` setting (default: `stable-privacy`).
- IPv6 Privacy Extensions (RFC 4941) are a related but separate mechanism, **disabled by default**.
- The link-local address is **always kept** by the interface, even after a routable address is assigned manually or automatically.

```bash
ip addr show dev eth0
# inet 10.42.0.1/16 ... scope global eth0
# inet6 fe80::7418:cf98:c742:3681/64 scope link noprefixroute

ip -br addr show dev eth0     # -br = brief listing
# eth0    UP    10.42.0.1/16 fe80::7418:cf98:c742:3681/64
```

### Multicast
- **Multicast**: one system sends to a special address; multiple systems that have "subscribed"/announced interest receive it (unlike broadcast, which reaches every host on the subnet and isn't routable beyond it). Multicast packets *can* be routed to other subnets if intermediary routers support it.
- IPv6 has **no broadcast address** at all — multicast fills that role.
- `ff02::1` = the **all-nodes** link-local multicast address (behaves like a broadcast, reaches all nodes on the link).
- Link-scope multicast addresses (`ff02::/8`) must be given with a **scope/zone identifier**, same as link-local addresses (e.g. `ff02::1%ens3`).

```bash
ping6 ff02::1%ens3
# PING ff02::1%ens3(ff02::1) 56 data bytes
# 64 bytes from fe80::211:22ff:feaa:bbcc: icmp_seq=1 ttl=64 time=0.072 ms
# 64 bytes from fe80::200:aaff:fe33:2211: icmp_seq=1 ttl=64 time=102 ms (DUP!)
```
> If the interface/scope identifier is omitted when pinging a link-local or `ff02::/8` address, you get: `connect: Invalid argument`.

---

## 12.6 IPv6 Address Configuration

IPv6 supports **manual (static)** configuration plus **two** dynamic methods:

| Method | How it works |
|---|---|
| **DHCPv6** | No broadcast in IPv6, so the host sends a request from its link-local address to UDP port **547** on the `ff02::1:2` **all-dhcp-servers** multicast group. A listening DHCPv6 server replies on UDP port **546** to the client's link-local address. RHEL 9's `dhcp` package can act as a DHCPv6 server. |
| **SLAAC** (Stateless Address Autoconfiguration) | The host configures its `fe80::/64` link-local address, then sends a **router solicitation** to the `ff02::2` **all-routers** multicast group. A local IPv6 router replies with the subnet's network prefix (a **router advertisement**), which the host combines with a constructed interface ID. Routers periodically re-send advertisements to confirm/update. RHEL 9's `radvd` package lets a RHEL box act as this kind of router. |

> **Important:** A RHEL 9 system configured for **dynamic IPv4 via DHCP** is typically also configured for **dynamic IPv6 via SLAAC**. Because of this, a host might unexpectedly pick up *additional* IPv6 addresses if a new IPv6 router shows up on the network. Some deployments combine SLAAC (for the address) with DHCPv6 (for extra options like DNS servers/search domains).

---

## 12.7 Hostnames and IP Addresses

- Humans prefer hostnames; Linux performs **name resolution** to map a hostname ⇄ IP address.
- **Static/local method**: entries in each system's **`/etc/hosts`** file — must be manually kept in sync across every server that needs them.
- **DNS (Domain Name System)**: a distributed network of servers providing name-resolution mappings. Requires the host to know a **nameserver** to query (doesn't need to be on the same subnet, just reachable). Nameserver config typically comes from DHCP, or is set statically in **`/etc/resolv.conf`**.

*(Full configuration/testing details are covered in §12.12.)*

---

## 12.8 Validate Network Configuration

### List network interfaces
```bash
ip link show
# 1: lo: <LOOPBACK,UP,LOWER_UP> ...
#     link/loopback 00:00:00:00:00:00 ...
# 2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
#     link/ether 52:54:00:00:00:0a brd ff:ff:ff:ff:ff:ff
# 3: ens4: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
#     link/ether 52:54:00:00:00:1e brd ff:ff:ff:ff:ff:ff
```
- `lo` = loopback device (connects the server to itself).
- The **MAC address** (after `link/ether`) is how you identify which physical/virtual card corresponds to which interface name.

### Display IP addresses
```bash
ip addr show ens3
# 2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> ... state UP          ❶ active interface = UP
#     link/ether 52:54:00:00:00:0b brd ff:ff:ff:ff:ff:ff            ❷ MAC (hardware) address
#     inet 192.0.2.2/24 brd 192.0.2.255 scope global ens3           ❸ IPv4 address + prefix + scope
#     inet6 2001:db8:0:1:5054:ff:fe00:b/64 scope global             ❹ IPv6 address, global scope (normally used)
#     inet6 fe80::5054:ff:fe00:b/64 scope link                      ❺ IPv6 link-local address (local-link only)
```
- A single interface can carry **multiple** IPv4 and/or IPv6 addresses at once.

### Display performance/interface statistics
```bash
ip -s link show ens3
# RX: bytes packets errors dropped overrun mcast
# TX: bytes packets errors dropped carrier collsns
```
- Useful for spotting network problems — errors, drops, overruns, collisions.

### Verify connectivity — `ping` / `ping6`
```bash
ping -c3 192.0.2.254          # -c3 = send exactly 3 packets, then stop
ping6 2001:db8:0:1::1         # IPv6 version of ping
```
- Without `-c`, `ping` runs until `Ctrl+C`.
- Other hosts on the same link can also be reached via their **link-local** address, e.g.:
```bash
ssh fe80::f482:dbff:fe25:6a9f%ens4     # note the %interface scope suffix required for link-local
```

### Describe the routing table
```bash
ip route
# default via 192.0.2.254 dev ens3 proto static metric 1024
# 192.0.2.0/24 dev ens3 proto kernel scope link src 192.0.2.2
# 10.0.0.0/8 dev ens4 proto kernel scope link src 10.0.0.11

ip -6 route          # IPv6 routing table
```
- Directly-attached networks route straight out their device; everything else falls to the `default` route.

### Trace traffic routes
```bash
tracepath access.redhat.com     # shows each hop (router) between source & destination
tracepath6 2001:db8:0:2::451    # IPv6 version
traceroute -6 HOST              # traceroute's IPv6 equivalent
```
- Both `traceroute`/`tracepath` use **UDP** packets by default (many networks block UDP/ICMP); `traceroute` also supports ICMP (`-I`) or TCP (`-T`) probing.
- Output shows **round-trip time (RTT)** and MTU changes per hop; `asymm` means outbound and return paths differ (asymmetric routing).
- `traceroute` is often **not installed by default**; `tracepath`/`tracepath6` usually are.

---

## 12.9 Troubleshoot Routers, Ports & Services

- TCP/UDP services listen on **sockets** (IP address + protocol + port). Standard port names are in **`/etc/services`**.
- **`ss`** displays socket statistics — the modern replacement for the older **`netstat`** (from `net-tools`, not always installed).

```bash
ss -ta
# State   Recv-Q Send-Q Local Address:Port      Peer Address:Port
# LISTEN  0      128    *:ssh                   *:*                 ❶ listening on ALL IPv4 addrs
# LISTEN  0      100    127.0.0.1:smtp          :                   ❷ listening only on IPv4 loopback
# ESTAB   0      0      172.25.250.10:ssh       172.25.254.254:...  ❸ established connection
# LISTEN  0      128    :::ssh                  :::*                ❹ listening on ALL IPv6 addrs
# LISTEN  0      100    ::1:smtp                :::*                ❺ listening only on IPv6 loopback
```
- `*` = "all" for IPv4 addresses/ports; `::` = "all" for IPv6 interfaces.

**Options for `ss` / `netstat`:**
| Option | Meaning |
|---|---|
| `-n` | Show numbers instead of names for interfaces/ports |
| `-t` | Show TCP sockets |
| `-u` | Show UDP sockets |
| `-l` | Show only listening sockets |
| `-a` | Show all (listening + established) sockets |
| `-p` | Show the process using each socket |
| `-A inet` | Active connections only, `inet` family (ignores UNIX domain sockets); for `ss` this covers both IPv4 & IPv6, but for `netstat` only IPv4 (`netstat -A inet6` for IPv6, `netstat -46` for both) |

---

## 12.10 Configure Networking with `nmcli`

### The NetworkManager service
- **NetworkManager** monitors and manages the system's network settings; it's the recommended way to configure networking (CLI via `nmcli`, GUI via a Notification Area applet in GNOME).
- Manages two kinds of objects:
  - **Device** — a physical or virtual network interface.
  - **Connection** (aka **network profile**) — a named collection of settings for a single device. A device can have *multiple* saved connections but only *one active* at a time (e.g. a laptop might have a static "work" profile and a DHCP+VPN "home" profile for the same Wi-Fi card).
- Connection profiles are stored under **`/etc/NetworkManager/system-connections/`**.

> **Important:** Since RHEL 8, the old `ifcfg` format and `/etc/sysconfig/network-scripts/` directory are **deprecated** in favor of the INI-style key-file format stored in `/etc/NetworkManager/system-connections/`. Old `ifcfg` files are still recognized/loaded for compatibility.

> 💡 `nmcli` object/action names can be **abbreviated** to the shortest string that's still unambiguous, e.g. `nmcli device disconnect` → `nmcli dev dis`, `nmcli connection modify` → `nmcli con mod`.

### View network information
```bash
nmcli dev status
# DEVICE  TYPE      STATE         CONNECTION
# eno1    ethernet  connected     eno1
# ens3    ethernet  connected     static-ens3
# eno2    ethernet  disconnected  --
# lo      loopback  unmanaged     --

nmcli con show                # list ALL connection profiles
nmcli con show --active       # list only currently ACTIVE connections
```

### Add a network connection
```bash
# DHCP connection (IPv4 via DHCP, IPv6 via router advertisements)
nmcli con add con-name eno2 type ethernet ifname eno2

# Static IPv4 connection
nmcli con add con-name eno3 type ethernet ifname eno3 \
  ipv4.addresses 192.168.0.5/24 ipv4.gateway 192.168.0.254

# Static IPv4 AND IPv6 in one connection
nmcli con add con-name eno4 type ethernet ifname eno4 \
  ipv6.addresses 2001:db8:0:1::c000:207/64 ipv6.gateway 2001:db8:0:1::1 \
  ipv4.addresses 192.0.2.7/24 ipv4.gateway 192.0.2.1
```
- `con-name` sets the saved filename too — e.g. `con-name eno2` → `/etc/NetworkManager/system-connections/eno2.nmconnection`.
- `nmcli con add` **fails** if the connection name already exists.

### Manage (activate/deactivate) connections
```bash
nmcli con up static-ens3          # activate a connection (by NAME, not device)
nmcli dev disconnect ens3          # disconnect the DEVICE — deactivates its connection
```

> **Important:** Use **`nmcli device disconnect`**, not `nmcli connection down`, to actually stop traffic. Because most connections have `autoconnect=yes`, `nmcli con down` deactivates the connection but NetworkManager **immediately reactivates it** if the device is still up and available (this is intentional — it keeps connections alive through brief outages). Disconnecting the *device* forces it down until the device reconnects.

### Update connection settings
- **Static** properties (admin-configured) live in `/etc/NetworkManager/system-connections/*.nmconnection`.
- **Dynamic** properties (from DHCP) are not stored persistently.
- `nmcli con show NAME` — lowercase settings = static/editable; UPPERCASE settings = active/temporary-in-use values.

```bash
nmcli con show static-ens3
# connection.autoconnect: yes
# ipv4.method: manual
# ipv4.addresses: { ip = 192.168.0.2/24, gw = 192.168.0.254 }
# ipv6.method: manual
# ipv6.addresses: { ip = 2001:db8:0:1::7/64, gw = 2001:db8:0:1::1 }
```

```bash
# Change IPv4 address/gateway, and enable autoconnect
nmcli con mod static-ens3 ipv4.addresses 192.0.2.2/24 \
  ipv4.gateway 192.0.2.254 connection.autoconnect yes

# Change IPv6 address/gateway
nmcli con mod static-ens3 ipv6.addresses 2001:db8:0:1::a00:1/64 \
  ipv6.gateway 2001:db8:0:1::1
```

> **Important:** To convert a DHCP connection to static, change `ipv4.method` (or `ipv6.method`) from `auto`/`dhcp` to **`manual`**. Getting this wrong can leave the connection hanging/incomplete, or pulling an address from BOTH DHCP/SLAAC *and* your static config.

**Multi-value settings** — use `+` or `-` in front of a setting name to *add*/*remove* one value from a list, instead of replacing the whole list:
```bash
nmcli con mod static-ens3 +ipv4.dns 2.2.2.2     # ADD a DNS server (doesn't wipe existing ones)
```

**Reload after manually editing config files:**
```bash
nmcli con reload           # reload ALL connection profiles from disk
nmcli con reload eno2      # reload just one profile (eno2.nmconnection)
```
- Manual file edits are **not** applied automatically — NetworkManager must be told to reload. This lets you build up a complex config across several edits, then load it all at once when ready.

### Delete a network connection
```bash
nmcli con del static-ens3     # disconnects the device AND removes the config file
```

### Permissions to modify NetworkManager settings
- **`root`** can always change network configuration via `nmcli`.
- Non-privileged users logged in on the **physical/virtual console** can usually also make most changes (assumes workstation/laptop use case).
- Non-privileged users connecting via **`ssh`** must switch to `root` to change network settings.

```bash
nmcli gen permissions
# org.freedesktop.NetworkManager.network-control   yes | auth | no
```
- `yes` = always allowed, `auth` = allowed after authenticating (e.g. via polkit), `no` = not allowed.

### Useful `nmcli` commands — quick table
| Command | Purpose |
|---|---|
| `nmcli dev status` | Show NetworkManager status of all interfaces |
| `nmcli con show` | List all connections |
| `nmcli con show NAME` | List current settings for a connection |
| `nmcli con add con-name NAME ...` | Add and name a new connection profile |
| `nmcli con mod NAME ...` | Modify a connection's settings |
| `nmcli con reload` | Reload config files after manual editing |
| `nmcli con up NAME` | Activate a connection |
| `nmcli dev dis DEV` | Disconnect an interface (deactivates its connection) |
| `nmcli con del NAME` | Delete a connection |

---

## 12.11 Edit Network Configuration Files

- Connection profiles use the **INI-style key file format**: `[section]` groups containing `key=value` pairs, one property per line — generally readable enough to hand-edit (e.g. `192.168.0.1/24` instead of raw integer arrays).
- Recommended workflow is still `nmcli`, but manual edits are supported — **always run `nmcli con reload`** afterward so NetworkManager picks up the change.

### Comparison: `nmcli con mod` setting ↔ key-file equivalent
| `nmcli con mod` setting | `*.nmconnection` file | Effect |
|---|---|---|
| `ipv4.method manual` | `[ipv4]` / `method=manual` | Static IPv4 |
| `ipv4.method auto` | `[ipv4]` / `method=auto` | DHCPv4 (no static addr until DHCP responds) |
| `ipv4.addresses 192.0.2.1/24` | `[ipv4]` / `address1=192.0.2.1/24` | Static IPv4 addr/prefix (`address2`, `address3`... for more) |
| `ipv4.gateway 192.0.2.254` | `[ipv4]` / `gateway=192.0.2.254` | Default gateway |
| `ipv4.dns 8.8.8.8` | `[ipv4]` / `dns=8.8.8.8` | Nameserver written into `/etc/resolv.conf` |
| `ipv4.dns-search example.com` | `[ipv4]` / `dns-search=example.com` | `search` directive in `/etc/resolv.conf` |
| `ipv4.ignore-auto-dns true` | `[ipv4]` / `ignore-auto-dns=true` | Ignore DHCP-provided DNS servers |
| `ipv6.method manual` | `[ipv6]` / `method=manual` | Static IPv6 |
| `ipv6.method auto` | `[ipv6]` / `method=auto` | SLAAC (router advertisements) |
| `ipv6.method dhcp` | `[ipv6]` / `method=dhcp` | DHCPv6 only, no SLAAC |
| `ipv6.addresses 2001:db8::a/64` | `[ipv6]` / `address1=2001:db8::a/64` | Static IPv6 addr/prefix |
| `ipv6.gateway 2001:db8::1` | `[ipv6]` / `gateway=2001:db8::1` | Default gateway |
| `ipv6.dns ...` / `ipv6.dns-search ...` / `ipv6.ignore-auto-dns true` | `[ipv6]` equivalents | Same idea as the IPv4 versions |
| `connection.autoconnect yes` | `[connection]` / `autoconnect=true` | Auto-activate at boot |
| `connection.id NAME` | `[connection]` / `id=NAME` | The connection's display name |
| `connection.interface-name ens3` | `[connection]` / `interface-name=ens3` | Bind connection to a named interface |
| `802-3-ethernet.mac-address ...` | `[802-3-ethernet]` / `mac-address=` | Bind connection to a specific MAC address instead |

### Where profiles are stored
| Directory | Purpose |
|---|---|
| `/etc/NetworkManager/system-connections/` | **Persistent** profiles created/edited by the admin |
| `/run/NetworkManager/system-connections/` | **Temporary** profiles — wiped on reboot |
| `/usr/lib/NetworkManager/system-connections/` | **Predeployed, immutable** profiles; edited profiles get copied to persistent/temp storage |

### Sample static-IPv4 connection file
```ini
[connection]
id=Main eth0
uuid=27afa607-ee36-43f0-b8c3-9d245cdc4bb3
type=802-3-ethernet
autoconnect=true

[ipv4]
method=auto

[802-3-ethernet]
mac-address=00:23:5a:47:1f:71
```

**IPv4 config-option cheat sheet (key-file form):**
| Static | Dynamic | Either |
|---|---|---|
| `[ipv4]` `address1=172.25.0.10/24` `gateway=172.25.0.254` `dns=172.25.254.254` | `method=auto` | `[connection]` `interface-name=ens3` `id=Main eth0` `autoconnect=true` `uuid=...` `type=ethernet` |

### After manually editing a config file
```bash
chown root:root /etc/NetworkManager/system-connections/"Main eth0.nmconnection"
chmod 600 /etc/NetworkManager/system-connections/"Main eth0.nmconnection"

nmcli con reload                    # tell NetworkManager to re-read the file
nmcli con up "static-ens3"          # activate it (needed if autoconnect=false)
```

---

## 12.12 Configure Hostnames and Name Resolution

### The system hostname
```bash
hostname                     # display or TEMPORARILY change the fully-qualified hostname
hostname testname            # temporary — lost on reboot, does NOT touch /etc/hostname
```
- The **static** hostname is stored in **`/etc/hostname`**. Set/view it with **`hostnamectl`**:
```bash
hostnamectl set-hostname host.example.com
hostnamectl status
# Static hostname: host.example.com
# ...
cat /etc/hostname
# host.example.com
```
- If `/etc/hostname` doesn't exist, the hostname is instead set via a **reverse DNS query** when an address is assigned to an interface (shown as a **Transient hostname** in `hostnamectl status` until a static one is configured).

> **Important:** In RHEL 7+, the static hostname lives in `/etc/hostname`. (RHEL 6 and earlier stored it as a variable inside `/etc/sysconfig/network` instead.)

### Name resolution basics — the stub resolver
- Converts hostnames ⇄ IP addresses. Lookup order/behavior is driven by **`/etc/nsswitch.conf`**; by default it checks **`/etc/hosts`** first.
```bash
cat /etc/hosts
# 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
# ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
# 172.25.254.254 classroom.example.com
```
- Test hostname resolution against `/etc/hosts` specifically:
```bash
getent hosts classroom.example.com
# 172.25.254.254 classroom.example.com
```

### DNS resolver configuration — `/etc/resolv.conf`
| Directive | Meaning |
|---|---|
| `search` | List of domain names to try appended to a short (unqualified) hostname. `search` and `domain` shouldn't both be set — if they are, only the last one in the file takes effect. |
| `nameserver` | IP of a DNS server to query. Up to **three** `nameserver` lines can be given as backups. |

```bash
cat /etc/resolv.conf
# Generated by NetworkManager
domain example.com
search example.com
nameserver 172.25.254.254
```
- NetworkManager **auto-generates** `/etc/resolv.conf` from each active connection's DNS settings — edit connections with `nmcli`, don't hand-edit `resolv.conf` directly if it will get overwritten.

```bash
nmcli con mod ID ipv4.dns IP         # REPLACES existing DNS server list with the new one
nmcli con mod ID +ipv4.dns IP        # ADDS one DNS server without removing others
nmcli con mod static-ens3 +ipv6.dns 2001:4860:4860::8888   # add an IPv6 DNS server
```
> 💡 On a dual-stack system, keep at least one IPv4-reachable **and** one IPv6-reachable nameserver listed, in case of issues with either stack.

> **Important:** DHCP automatically rewrites `/etc/resolv.conf` on interface start unless told not to. To stop DHCP-provided DNS servers from overwriting your manual settings:
```bash
nmcli con mod "static-ens3" ipv4.ignore-auto-dns yes
```

### Test DNS name resolution
```bash
host classroom.example.com
# classroom.example.com has address 172.25.254.254

host 172.25.254.254
# 254.254.25.172.in-addr.arpa domain name pointer classroom.example.com.

dig classroom.example.com
# ;; ANSWER SECTION:
# classroom.example.com.  85326  IN  A  172.25.254.254

getent hosts classroom.example.com     # tests /etc/hosts specifically (not DNS)
```
- **`host`** and **`dig`** query DNS directly and do **not** consult `/etc/hosts`.
- **`getent hosts`** goes through the full stub-resolver chain (as configured in `nsswitch.conf`), so it *does* pick up `/etc/hosts` entries.

---

## 12.13 Quick Reference: Networking Commands

| Command | Purpose |
|---|---|
| `ip link show` | List network interfaces (name, state, MAC address) |
| `ip addr show [DEV]` | Show IPv4/IPv6 addresses on interface(s) |
| `ip -br addr` | Brief address listing |
| `ip -s link show DEV` | Show RX/TX statistics for an interface |
| `ip route` / `ip -6 route` | Show the IPv4 / IPv6 routing table |
| `ping -cN HOST` / `ping6 HOST` | Test IPv4 / IPv6 connectivity |
| `tracepath HOST` / `tracepath6 HOST` | Trace the hop-by-hop path to a host |
| `traceroute [-I\|-T] [-6] HOST` | Same idea; supports ICMP/TCP probing |
| `ss -ta` / `ss -lt` | Show TCP sockets / listening TCP sockets |
| `nmcli dev status` | Device status summary |
| `nmcli con show [--active]` | List (active) connections |
| `nmcli con add ...` | Create a new connection profile |
| `nmcli con mod NAME setting value` | Modify a connection setting |
| `nmcli con up / dev dis` | Activate a connection / disconnect a device |
| `nmcli con del NAME` | Delete a connection |
| `nmcli con reload [NAME]` | Reload profile(s) from disk after manual edits |
| `nmcli gen permissions` | Show your NetworkManager permission level |
| `hostname` | Show/temporarily set hostname |
| `hostnamectl set-hostname NAME` | Set the persistent static hostname |
| `hostnamectl status` | Show hostname + system info |
| `getent hosts NAME` | Resolve a name via the full resolver chain (incl. `/etc/hosts`) |
| `host NAME` / `dig NAME` | Query DNS directly |

---

## Quiz — Describe Networking Concepts (with Answers)

1. What is the size, in bits, of an IPv4 address? → **32**
2. Which term determines how many leading bits in the IP address contribute to its network address? → **netmask**
3. Which address represents a valid IPv4 *host* address on the `192.168.1.0/24` network? → **192.168.1.188** (`.0` = network addr, `.255` = broadcast addr, `.256` is invalid)
4. Which number is the size, in bits, of an IPv6 address? → **128**
5. Which address does **not** represent a valid IPv6 address? → **`2001:db8::7::2`** (uses `::` twice — only ONE `::` is allowed per address)
6. Which term refers to the ability of one system to send traffic to a special IP address that multiple systems receive? → **multicast**

---
---

# Chapter 13 — Manage Compressed Tar Archives & Secure File Transfer

## 13.1 Managing Compressed TAR Archives

- Archiving and compressing files is useful when **creating backups** and **transferring data across a network**.
- One of the oldest and most common commands for creating and working with backup archives is **`tar`** ("tape archive").

### Options of the `tar` command

The `tar` command expects one of the three following primary options:

| Option | Description |
|---|---|
| `-c`, `--create` | Create a new archive |
| `-x`, `--extract` | Extract from an existing archive |
| `-t`, `--list` | List the table of contents of an archive |

```bash
ls -l
# -rw-r--r--. 1 root root 25159680 Dec  3 15:37 etc_backup_20221203.tar
ls -lh
# -rw-r--r--. 1 root root      24M Dec  3 15:37 etc_backup_20221203.tar

du /etc          # per-subdirectory disk usage of /etc, ends with a total
du -s /etc        # -s = summarize, show only the grand total
```

> 💡 A `.tar` archive is **not compressed** by itself — it just bundles files/directories together. That's why `etc_backup_20221203.tar` (24M) is close in size to the actual `/etc` directory content; compression is a separate step (§13.2).

### Archiving files and directories

```bash
# Creates archive.tar containing file1, file2, and file3 (short options)
[user@host ~]$ tar -cf archive.tar file1 file2 file3

# Same command using long-version options
[user@host ~]$ tar --file=archive.tar --create file1 file2 file3

# Create /root/etc.tar with the /etc directory as content, as user root
[root@host ~]# tar -cf /root/etc.tar /etc
```

> `-f` (`--file`) specifies the archive filename and is required in nearly every `tar` invocation — it tells `tar` which file to operate on.

## 13.2 Creating a Compressed Archive

The `tar` command supports **three compression methods**: `gzip`, `bzip2`, and `xz`.

| Option | Description |
|---|---|
| `-z`, `--gzip` | Use gzip compression (`.tar.gz`) |
| `-j`, `--bzip2` | Use bzip2 compression (`.tar.bz2`). bzip2 typically achieves a **better** compression ratio than gzip |
| `-J`, `--xz` | Use xz compression (`.tar.xz`). xz typically achieves a **better** compression ratio than bzip2 |

```bash
tar -czf etc_backup.tar.gz  etc     # create + gzip in one step
tar -cjf etc_backup.tar.bz2 etc     # create + bzip2 in one step
tar -cJf etc_backup.tar.xz  etc     # create + xz in one step
```

**Worked example — comparing compressed sizes of the same `/etc` directory (~27M uncompressed):**

| File | Size |
|---|---|
| `etc` (original directory) | 27M |
| `etc_backup_20221203.tar` (uncompressed tar) | 24M |
| `etc_backup.tar.gz` | 5.6M |
| `etc_backup.tar.bz2` | 4.8M |
| `etc_backup.tar.xz` | 4.1M |

> ⚠️ **Key insight:** `xz` compresses the smallest, `bzip2` is in the middle, `gzip` compresses the least — but the ordering **reverses** for speed (see below). There's always a compression-ratio vs. speed trade-off.

### Extracting a compressed archive

```bash
tar -xzf etc_backup.tar.gz     # extract a gzip-compressed tar
tar -xjf etc_backup.tar.bz2    # extract a bzip2-compressed tar
tar -xJf etc_backup.tar.xz     # extract an xz-compressed tar
```

> 💡 Mnemonic: the **letter used to create** (`z`/`j`/`J`) is the **same letter used to extract** — only the `-c` (create) swaps for `-x` (extract).

## 13.3 Compress and Extract Files Using `gzip`, `bzip2`, and `xz` Independently

Additionally, **`gzip`, `bzip2`, and `xz`** can be used **independently** to compress single files (not just `.tar` archives):

```bash
gzip etc.tar        # produces etc.tar.gz, REMOVES the original etc.tar
bzip2 abc.tar         # produces abc.tar.bz2, REMOVES the original abc.tar
xz myarchive.tar       # produces myarchive.tar.xz, REMOVES the original
```

The corresponding commands to **decompress** are **`gunzip`, `bunzip2`, and `unxz`**:

```bash
gunzip etc.tar.gz         # restores etc.tar, REMOVES etc.tar.gz
bunzip2 abc.tar.bz2         # restores abc.tar, REMOVES abc.tar.bz2
unxz myarchive.tar.xz         # restores myarchive.tar, REMOVES myarchive.tar.xz
```

> ⚠️ Both compressing and decompressing with these standalone tools are **destructive by default** — the source file is replaced by the output file (no `.tar` + `.tar.gz` coexisting). If a same-named target already exists (e.g. `etc.tar` still present when you `bunzip2 etc.tar.bz2`), the command **fails**:
> ```
> bunzip2: Output file etc.tar already exists.
> ```
> Remove or rename the conflicting file first (`rm -rf etc.tar`) before decompressing.

### Timing comparison — `gzip` vs `bzip2` vs `xz` (same ~27M `etc.tar`)

Using the `time` command to measure wall-clock compression speed:

| Tool | `real` time | Resulting size |
|---|---|---|
| `gzip` | ~0.66s | 5.5M |
| `bzip2` | ~1.8s | 4.8M |
| `xz` | ~9.2s | 4.1M |

```bash
time gzip etc.tar
# real    0m0.659s

tar -cf etc.tar etc     # (re-create the .tar first, since gzip consumed the old one)
time bzip2 etc.tar
# real    0m1.824s

tar -cf etc.tar etc
time xz etc.tar
# real    0m9.244s
```

> ⚠️ **Speed vs. ratio trade-off:** `gzip` is fastest but compresses least; `xz` compresses smallest but is by far the slowest (~14x slower than gzip in this test); `bzip2` sits in between on both axes. Choose based on whether CPU time or storage/bandwidth is the bigger constraint.

## 13.4 Transferring Files Using Secure Copy — `scp`

- The **Secure Copy** command, **`scp`**, part of the OpenSSH suite, copies files from a remote system to the local system, or from the local system to a remote system.
- Traffic is encrypted the same way as a normal `ssh` session.

**Copy a local file to a remote system:**
```bash
[user@host ~]$ scp /etc/yum.conf /etc/hosts remoteuser@remotehost:/home/remoteuser
```
- Copies the local `/etc/yum.conf` and `/etc/hosts` files to the remote user's home directory on `remotehost`.

```bash
[root@client Desktop]# scp etc.tar karim@192.168.220.129:/root
# The authenticity of host '192.168.220.129 (192.168.220.129)' can't be established.
# ED25519 key fingerprint is SHA256:...
# Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
# Warning: Permanently added '192.168.220.129' to the list of known hosts.
# karim@192.168.220.129's password:
```
- As with `ssh`, the **first-time connection** prompts to confirm/accept the remote host's key fingerprint (stored afterward in `~/.ssh/known_hosts`).

```bash
[root@client Desktop]# scp etc.tar root@192.168.220.129:/root
root@192.168.220.129's password:
etc.tar                                    100%   24MB  45.1MB/s   00:00
```
- `scp` shows a **progress bar**: percentage complete, bytes transferred, transfer speed, and estimated time remaining.

**Copy a file FROM a remote system to the local filesystem:**
```bash
[user@host ~]$ scp remoteuser@remotehost:/etc/hostname /home/user
```
- Copies `/etc/hostname` on `remotehost` down to the local `/home/user` directory.

```bash
[root@client Desktop]# scp root@192.168.220.129:/root/date.txt .
root@192.168.220.129's password:
# downloads date.txt into the CURRENT local directory (.)
```

**Copy a whole directory tree recursively — `-r`:**
```bash
[user@host ~]$ scp -r root@remoteuser:/var/log /tmp
```
- Recursively copies the remote `/var/log` directory down to the local `/tmp/` directory.

```bash
[root@client Desktop]# scp -r etc root@192.168.220.129:/root
root@192.168.220.129's password:
# recursively uploads the LOCAL etc/ directory (all files/subdirs) to the remote /root
```

> 💡 Without `-r`, attempting to `scp` a directory fails — `scp` only copies individual files unless told to recurse.

## 13.5 Transferring Files Using the Secure File Transfer Program — `sftp`

- To **interactively** upload or download files from an SSH server, use the **Secure File Transfer Program**, **`sftp`**.
- A session with the `sftp` command uses the same secure authentication mechanism and encrypted data transfer as `ssh`/`scp`, but drops you into an **interactive shell-like prompt** instead of running a single command.

```bash
[user@host ~]$ sftp remoteuser@remotehost
remoteuser@remotehost's password: password
Connected to remotehost.
sftp>
```

```bash
[root@client Desktop]# sftp root@192.168.220.129
root@192.168.220.129's password:
Connected to 192.168.220.129.
sftp>
```

### Key `sftp` interactive commands

| Command | Purpose |
|---|---|
| `pwd` | Show the **remote** working directory |
| `lpwd` | Show the **local** working directory |
| `ls` | List files in the **remote** working directory |
| `lls` | List files in the **local** working directory |
| `cd` / `lcd` | Change **remote** / **local** working directory |
| `get FILE` | Download `FILE` from the remote system to the local working directory |
| `put FILE` | Upload `FILE` from the local system to the remote working directory |
| `help` / `?` | List available `sftp` commands |
| `exit` / `bye` / `quit` | Close the `sftp` session |

```bash
sftp> pwd
Remote working directory: /root
sftp> ls
Cloud_Tools  Desktop  Dev  Documents  Downloads  Music  Pictures  Public
Templates    Videos   anaconda-ks.cfg  backup_20221127_v2  date.txt
error.txt    output.txt  passwd  etc  etc.tar
sftp> lpwd
Local working directory: /root/Desktop
sftp> lls
date.txt  etc  etc.tar

sftp> put etc.tar
Uploading etc.tar to /root/etc.tar
etc.tar                                    100%   24MB  60.7MB/s   00:00

sftp> get error.txt
Fetching /root/error.txt to error.txt
error.txt                                  100%    206  118.2KB/s   00:00
```

> 💡 The prefix `l` (as in `lpwd`, `lls`, `lcd`) always refers to the **local** side of the connection; the plain command (`pwd`, `ls`, `cd`) always refers to the **remote** side. `get` pulls a file down; `put` pushes a file up — same directionality as the `l`-prefixed commands (think of `sftp` as always operating from the "remote" perspective by default).

---
---

# Chapter 14 — Installing and Managing Software Packages (RPM & YUM/DNF)

## 14.1 Explaining and Investigating RPM Software Packages

- RHEL and its derivatives package software as **RPM** (`.rpm`) files. RPM package filenames consist of **four elements** (plus the `.rpm` suffix):

```
coreutils - 8.30 - 4.el8 . x86_64 .rpm
   │          │       │        │
  Name     Version  Release   Arch
```

| Element | Meaning |
|---|---|
| **NAME** | One or more words describing the contents (e.g. `coreutils`) |
| **VERSION** | The version number of the original upstream software (e.g. `8.30`) |
| **RELEASE** | The release number of the *package* based on that version, set by the **packager** — who might not be the original software developer (e.g. `4.el8`) |
| **ARCH** | The processor architecture the package was compiled for. `noarch` = contents are **not** architecture-specific; otherwise `x86_64` (64-bit Intel/AMD), `aarch64` (64-bit ARM), etc. |

**Checking the local system's architecture and OS release:**
```bash
[root@server ~]# uname -a
Linux server.iti.com 5.14.0-160.el9.x86_64 #1 SMP PREEMPT_DYNAMIC Thu Aug 25 20:41:37 EDT 2022 x86_64 x86_64 x86_64 GNU/Linux

[root@server ~]# cat /etc/redhat-release
Red Hat Enterprise Linux release 9.1 Beta (Plow)
```
- `uname -a` shows the kernel version and hardware architecture (repeated three times: hardware platform, processor type, and kernel's OS type — all `x86_64` here).
- `/etc/redhat-release` shows the friendly distribution name/version.

### Downloading an RPM package directly

An RPM package can be fetched from a repository URL with `wget` before installing it manually:
```bash
[root@server ~]# wget https://dl.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/Packages/s/sysstat-12.5.4-3.el9.x86_64.rpm
```

## 14.2 Examining RPM Packages — the `rpm` Query Commands

The **`rpm`** utility is a **low-level** tool that can get information about the contents of package files and already-installed packages.

| Command | Task |
|---|---|
| `rpm -qa` | List **all** RPM packages currently installed |
| `rpm -qf FILENAME` | Find out **what package provides** `FILENAME` |
| `rpm -q NAME` | Display the version of `NAME` currently installed |
| `rpm -qi NAME` | Get **detailed information** about the package |
| `rpm -ql NAME` | List **all files** installed by the package |
| `rpm -qc NAME` | List just the **configuration files** installed by the package |
| `rpm -qd NAME` | List just the **documentation files** installed by the package |
| `rpm -q --scripts NAME` | List shell scripts that run **before/after** the package is installed or removed |
| `rpm -q --changelog NAME` | Show a short summary of the reason for a new package release |

```bash
rpm -qa                       # list every installed package
rpm -qf /etc/passwd            # which package owns /etc/passwd?
rpm -q yum                      # installed version of yum
rpm -qi yum                      # detailed info about yum
rpm -ql yum                       # files installed by yum
rpm -qc yum                        # config files installed by yum
rpm -qd yum                         # documentation files installed by yum
rpm -q --scripts openssh-server      # pre/post install-removal scripts
rpm -q --changelog yum                # changelog entries
```

> 💡 Add the **`-p`** option to any query to inspect a **package file** (`.rpm` on disk) **before installing it**, instead of an already-installed package — e.g. `rpm -qip mypackage.rpm`.

## 14.3 Installing RPM Packages with the `rpm` Command

The `rpm` command can also **install** an RPM package that has been downloaded to a local directory.

| Option | Meaning |
|---|---|
| `-i` | Install package(s) |
| `-v` | Verbosity — provide more detailed output |
| `-h` | Show installation progress via hash marks (`####`) |

```bash
[root@host ~]# rpm -ivh wonderwidgets-1.0-4.x86_64.rpm
Verifying...                          ################################## [100%]
Preparing...                          ################################## [100%]
Updating / installing...
   1:wonderwidgets-1.0-4               ################################## [100%]
```

### Dependency failures

`rpm` is a **low-level** tool — it does **not** automatically resolve or fetch missing dependencies from a repository. If a package needs libraries that aren't installed, the install **fails outright**:

```bash
[root@server ~]# rpm -ivh sysstat-12.5.4-3.el9.x86_64.rpm
warning: sysstat-12.5.4-3.el9.x86_64.rpm: Header V4 RSA/SHA256 Signature, key ID 350d275d: NOKEY
error: Failed dependencies:
	libpcp.so.3()(64bit) is needed by sysstat-12.5.4-3.el9.x86_64
	libpcp.so.3(PCP_3.22)(64bit) is needed by sysstat-12.5.4-3.el9.x86_64
	libpcp_import.so.1()(64bit) is needed by sysstat-12.5.4-3.el9.x86_64
	libpcp_import.so.1(PCP_IMPORT_1.0)(64bit) is needed by sysstat-12.5.4-3.el9.x86_64
	libsensors.so.4()(64bit) is needed by sysstat-12.5.4-3.el9.x86_64
```
> ⚠️ This is exactly the problem **YUM/DNF** (§14.4) is designed to solve — it automatically resolves and installs dependencies from configured repositories.

## 14.4 What Are YUM Repositories?

- The low-level `rpm` command can install packages, but it is **not designed** to work with package repositories or resolve dependencies from multiple sources automatically.
- **Yum** is designed to be a **better system** for managing RPM-based software installation and updates. The `yum` command allows you to install, update, remove, and get information about software packages **and their dependencies** (resolved automatically from configured repos).

> 💡 In RHEL 8/9, `yum` is actually a compatibility wrapper/alias around **DNF** ("Dandified YUM") — running `man yum` redirects to the DNF command reference:
> ```
> YUM(8)                              DNF                              YUM(8)
> NAME
>        yum - redirecting to DNF Command Reference
> SYNOPSIS
>        dnf [options] <command> [<args>...]
> DESCRIPTION
>        DNF is the next upcoming major version of YUM, a package manager
>        for RPM-based Linux distributions. It roughly maintains CLI
>        compatibility with YUM and defines a strict API for extensions
>        and plugins.
> ```

### Introduction to Application Stream

RHEL 8+ splits its default repositories into **two main repositories**:

| Repository | Contents |
|---|---|
| **BaseOS** | Concerns the **operating system** itself — the underlying, foundational packages (e.g. `kernel`, `bash`) |
| **AppStream** | Contains **application modules** (versioned streams, e.g. `postgresql:9.6`, `postgresql:10`, `mariadb:10.3`) and **non-modular RPMs** (e.g. `bind`, `cmake`, `cups`, `gcc`) |

> ⚠️ **Important:** **Both** `BaseOS` and `AppStream` are a **necessary part** of a Red Hat Enterprise Linux 9 system — a complete package set requires both repos configured/enabled.

### Creating local YUM repositories (e.g. from mounted install media)

```bash
mount -o loop /dev/sr0 /media          # mount the installation ISO/DVD

cd /media
ls
# AppStream  EFI  EULA  extra_files.json  GPL  images  isolinux
# BaseOS     RPM-GPG-KEY-redhat-beta     RPM-GPG-KEY-redhat-release  media.repo

ls AppStream/
# Packages  repodata
```

Create `.repo` definition files under `/etc/yum.repos.d/`:
```bash
cd /etc/yum.repos.d/
touch AppStream.repo BaseOS.repo
vim AppStream.repo
```

**Sample `AppStream.repo` contents:**
```ini
[Local_AppStream]
name="RHEL9 Local AppStream Repo"
baseurl=file:///media/AppStream
enabled=1
gpgcheck=0
```

**Sample `BaseOS.repo` contents:**
```ini
[Local_BaseOS]
name="RHEL9 BaseOS"
baseurl=file:///media/BaseOS
enabled=1
gpgcheck=0
```

| Directive | Meaning |
|---|---|
| `[section]` | The repo's short **repo ID**, in brackets |
| `name=` | Human-friendly repo description |
| `baseurl=` | Location of the repo — can be `file://`, `http://`, `https://`, or `ftp://` |
| `enabled=` | `1` = repo is active/used, `0` = repo is disabled |
| `gpgcheck=` | `1` = verify package GPG signatures, `0` = skip signature verification (used here since it's local trusted media) |

**Confirm the repos were picked up:**
```bash
yum repolist
# Updating Subscription Management repositories.
# Unable to read consumer identity
#
# This system is not registered with an entitlement server. You can use subscription-manager to register.
#
# repo id            repo name
# Local_AppStream    RHEL9 Local AppStream Repo
# Local_BaseOS       RHEL9 BaseOS
```
> 💡 The "not registered with an entitlement server" message is expected/harmless on an unregistered lab system — it's just Red Hat's subscription-manager reminding you it can't reach Red Hat's official CDN repos; your locally-defined repos still work fine.

## 14.5 Finding Software with YUM

```bash
yum help              # displays usage information
yum list 'http*'        # displays installed/available packages matching a glob pattern
yum search all 'web server'   # lists packages by keyword found in name/summary/description fields
```

| Command | Purpose |
|---|---|
| `yum help` | Displays usage information |
| `yum list` | Displays installed and available packages |
| `yum search KEYWORD` | Lists packages by keyword found in the **name and summary** fields only |

## 14.6 Getting Package Details, Locating Providers, and Installing with YUM

```bash
yum info firefox
# Installed Packages
# Name         : firefox
# Version      : 91.11.0
# Release      : 2.el9
# Architecture : x86_64
# Size         : 264 M
# Source       : firefox-91.11.0-2.el9.src.rpm
# Repository   : @System
# From repo    : AppStream
# Summary      : Mozilla Firefox Web browser
# URL          : https://www.mozilla.org/firefox/
# License      : MPLv1.1 or GPLv2+ or LGPLv2+
# Description  : Mozilla Firefox is an open-source web browser, designed for
#               : standards compliance, performance and portability.

yum info httpd
# Available Packages
# Name         : httpd
# Version      : 2.4.53
# Release      : 7.el9
# Architecture : x86_64
# Size         : 54 k
# Source       : httpd-2.4.53-7.el9.src.rpm
# Repository   : Local_AppStream
# Summary      : Apache HTTP Server
# URL          : https://httpd.apache.org/
# License      : ASL 2.0
```
- `yum info` on an **installed** package shows `Installed Packages` and `Repository: @System`.
- `yum info` on an **available-but-not-installed** package shows `Available Packages` and the actual source `Repository`.

### Available `yum` subcommands
```bash
yum
# check-update  groupinstall  info          makecache     search
# clean         grouplist     install       provides      shell
# deplist       groupremove   list          remove        update
# erase         groupupdate   localinstall  repolist      upgrade
# groupinfo     help          localupdate   resolvedep    whatprovides
```

```bash
yum clean all          # clear cached package metadata/downloads
# 13 files removed
```

| Command | Purpose |
|---|---|
| `yum info PACKAGENAME` | Returns detailed information about a package, **including the disk space needed** for installation |
| `yum provides PATHNAME` | Displays packages that match the specified path name (often used with wildcard characters) |
| `yum install PACKAGENAME` | Obtains and installs a software package, **including any dependencies** |

```bash
yum provides /var/www/html
yum install httpd
```

**Worked example — installing `httpd` and watching dependency resolution:**
```bash
Dependencies resolved.
==========================================================================
 Package               Architecture   Version          Repository    Size
==========================================================================
Installing:
 httpd                 x86_64         2.4.53-7.el9     Local_AppStream  54 k
Installing dependencies:
 apr                   x86_64         1.7.0-11.el9     Local_AppStream 127 k
 apr-util              x86_64         1.6.1-20.el9     Local_AppStream  98 k
 apr-util-bdb          x86_64         1.6.1-20.el9     Local_AppStream  15 k
 httpd-core            x86_64         2.4.53-7.el9     Local_AppStream 1.5 M
 httpd-filesystem      noarch         2.4.53-7.el9     Local_AppStream  18 k
 httpd-tools           x86_64         2.4.53-7.el9     Local_AppStream  89 k
 redhat-logos-httpd    noarch         90.4-1.el9       Local_AppStream  18 k
Installing weak dependencies:
 apr-util-openssl      x86_64         1.6.1-20.el9     Local_AppStream  17 k
 mod_http2              x86_64        1.15.19-2.el9    Local_AppStream 153 k
 mod_lua                x86_64        2.4.53-7.el9     Local_AppStream  64 k

Transaction Summary
==========================================================================
Install  11 Packages
```
> ⚠️ Notice how `yum install httpd` pulled in **10 additional dependency packages** automatically (including "weak dependencies" — optional but commonly-wanted extras like `mod_http2`) — exactly what plain `rpm -ivh` cannot do on its own.

## 14.7 Updating, Removing, and Summarizing Software Packages with YUM

```bash
systemctl status httpd
# ○ httpd.service - The Apache HTTP Server
#    Loaded: loaded (/usr/lib/systemd/system/httpd.service; disabled; vendor preset: disabled)
#    Active: inactive (dead)

yum list httpd
# Installed Packages
# httpd.x86_64      2.4.53-7.el9      @Local_AppStream
```

| Command | Purpose |
|---|---|
| `yum update PACKAGENAME` | Obtains and installs a **newer version** of the specified package, including any dependencies |
| `yum update` (no package name) | Installs **all relevant updates** for every installed package |
| `yum remove PACKAGENAME` | Removes an installed software package, including any packages that depended on it |
| `yum history` | Displays a **summary** of install and remove transactions |

```bash
yum update httpd       # update just httpd
yum update               # update everything
dnf update                # dnf/yum are interchangeable in RHEL 8+

yum remove httpd
yum history
```

## 14.8 Quick Reference: Summary of RPM Query Commands

| Command | Task |
|---|---|
| `rpm -qa` | List all RPM packages currently installed |
| `rpm -q NAME` | Display the version of `NAME` installed on the system |
| `rpm -qi NAME` | Display detailed information about a package |
| `rpm -ql NAME` | List all files included in a package |
| `rpm -qc NAME` | List configuration files included in a package |
| `rpm -qd NAME` | List documentation files included in a package |
| `rpm -q --changelog NAME` | Show a short summary of the reason for a new package release |
| `rpm -q --scripts NAME` | Display the shell scripts run on package installation, upgrade, or removal |

> 💡 Add `-p` to query an uninstalled **package file** directly, e.g. `rpm -qip package.rpm`.

## 14.9 Quick Reference: Summary of YUM Commands

Packages can be located, installed, updated, and removed **by name** or **by package group**.

| Task | Command |
|---|---|
| List installed and available packages by name | `yum list [NAME-PATTERN]` |
| List installed and available groups | `yum group list` |
| Search for a package by keyword | `yum search KEYWORD` |
| Show details of a package | `yum info PACKAGENAME` |
| Install a package | `yum install PACKAGENAME` |
| Install a package group | `yum group install GROUPNAME` |
| Update all packages | `yum update` |
| Remove a package | `yum remove PACKAGENAME` |
| Display transaction history | `yum history` |

---

## Chapter 15 — Examining File Systems, Mounting & Locating Files

### 15.1 Examining File Systems (`df`, `du`)

- To make the contents of a file system available in the file-system hierarchy, it must be **mounted** on an empty directory, known as a **mount point**.
- Once mounted, listing that directory with `ls` reveals the contents of the mounted file system. Many file systems are automatically mounted as part of the boot process.

#### `df` (Disk Free)
- Provides an overview of local and remote file system devices and the amount of free space available.
- Use the **`-h`** option for human-readable sizes (e.g., MB, GB).

```bash
[user@host ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        892M     0  892M   0% /dev
tmpfs           915M     0  915M   0% /dev/shm
tmpfs           915M   17M  899M   2% /run
tmpfs           915M     0  915M   0% /sys/fs/cgroup
/dev/vda3       8.0G  1.4G  6.7G  17% /
/dev/vda1     1014M  166M  849M  17% /boot
tmpfs           183M     0  183M   0% /run/user/1000
```

#### `du` (Disk Usage)
- Provides detailed information about space used by a certain directory tree recursively.
- Has an **`-h`** option to convert output to human-readable format.

```bash
[root@host ~]# du -h /var/log
...output omitted...
176K   /usr/share/smartmontools
184K   /usr/share/nano
8.0K   /usr/share/cmake/bash-completion
8.0K   /usr/share/cmake
369M   /usr/share
```

### 15.2 Identifying Block Devices (`lsblk`, `blkid`)

#### `lsblk`
- Lists details of a specified block device or all available block devices.
- **`lsblk -fp`** lists the full path of the device, filesystem type, labels, UUIDs, and mount points.

```bash
[root@RHEL9 ~]# lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0          11:0    1 1024M  0 rom 
nvme0n1     259:0    0   20G  0 disk 
├─nvme0n1p1 259:1    0  512M  0 part /boot
├─nvme0n1p2 259:2    0   10G  0 part /
├─nvme0n1p3 259:3    0    1G  0 part [SWAP]
├─nvme0n1p4 259:4    0    1K  0 part 
├─nvme0n1p5 259:5    0    1G  0 part /home
└─nvme0n1p6 259:6    0  4.5G  0 part
```

#### `blkid`
- Displays attributes of block devices (such as UUID and file system type).

```bash
[root@client ~]# blkid
/dev/nvme0n1p5: UUID="4c3c9bde-de21-4eb6-acad-a600d1a3ca15" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-05"
/dev/nvme0n1p3: UUID="2b3ee580-6f5a-4bbc-9df8-1a00147ab9fe" TYPE="swap" PARTUUID="036550da-03"
/dev/nvme0n1p1: UUID="aafae9db-2889-435e-a255-e002514a0b32" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-01"
/dev/nvme0n1p6: UUID="9eb17bae-0ef5-4d04-8553-f92f43532fdc" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-06"
/dev/nvme0n1p2: UUID="c19859a8-8f2b-4107-8a0d-40c2ca6c2c31" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-02"
```

### 15.3 Mounting and Unmounting File Systems (`mount`, `umount`, `lsof`)

#### Specifying File Systems to Mount
Two common ways to specify the file system on a disk partition to the `mount` command:
1. With the name of the device file in `/dev` containing the file system (e.g., `/dev/vdb1`).
2. With the **UUID** written to the file system (universally-unique identifier), which is extremely stable.

```bash
mount /dev/vdb1 /mnt/data
# Or using UUID:
mount UUID="46f543fd-78c9-4526-a857-244811be2d88" /mnt/data
```

#### Unmounting File Systems (`umount`)
- The `umount` command expects the **mount point** as an argument.
- Unmounting is **not possible if the mounted file system is in use** (e.g., a user's shell is currently inside `/mnt/data`).

```bash
[root@host ~]# umount /mnt/data
umount: /mnt/data: target is busy.
```

#### Identifying Open Files / Blocking Processes (`lsof`)
- The `lsof` (List Open Files) command lists all open files and the processes accessing them in the specified directory. Useful for identifying which processes prevent successful unmounting.

```bash
[root@host data]# lsof /data
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash     1520 root  cwd    DIR  259,6       32  128 /data
lsof     1710 root  cwd    DIR  259,6       32  128 /data
```

### 15.4 Locating Files with `locate` and `updatedb`

- **`locate`**: Searches a pregenerated index (`mlocate` database) for file names or file paths and returns results instantly.
  - **Not updated in real time**: Will not find files created since the last database update.
  - Automatically updated daily, but root can force an immediate update using **`updatedb`**.
  - Restricts results for unprivileged users (the user must have search permission on the directory where the file resides).
  - Options:
    - **`-i`**: Case-insensitive search.
    - **`-n N`**: Limits the number of returned search results.

```bash
[root@host ~]# updatedb
[user@host ~$ locate passwd
[user@host ~$ locate -i messages
[user@host ~$ locate -n 5 messages
```

### 15.5 Searching for Files in Real Time with `find`

- **`find`**: Locates files by performing a real-time search in the file-system hierarchy.
  - Slower than `locate`, but **more accurate**.
  - Can search based on criteria other than file name (permissions, file type, size, modification time, ownership).
  - Operates using the user account that executed the search (user must have read and execute permissions on directories to examine their contents).

#### Searching by Name
```bash
find / -name sshd_config         # search for exact filename
find / -name '*.txt'             # search for files ending in .txt
find / -iname '*messages*'       # case-insensitive search (-iname)
```

#### Searching by Ownership
- Options: **`-user`**, **`-group`**, **`-uid`**, **`-gid`**.

```bash
find /home/user -user user       # search files owned by user
find /home/user -group user      # search files owned by group user
find /home/user -uid 1000        # search files owned by UID 1000
find / -user root -group mail    # combine ownership criteria
```

#### Searching by Permissions (`-perm`)
- Permissions can be described as octal values (`4`, `2`, `1` for read, write, execute).
- **`-perm 764`**: Matches exact permissions.
- **`-perm -324`**: Matches files where user has at least write/execute, group has at least write, others have at least read access.
- **`-perm /442`**: Matches files where user has read, or group has read, or others have write access.

```bash
find /home -perm 764
find /home -perm -324
find /home -perm /442
```

#### Searching by Size (`-size`)
- Units: **`k`** (kilobyte), **`M`** (megabyte), **`G`** (gigabyte).
- No prefix = exact size (rounded up). Plus (`+`) = more than size. Minus (`-`) = less than size.

```bash
find -size 10M       # exactly 10MB (rounded up)
find -size +10G      # larger than 10GB
find -size -10k      # smaller than 10KB
```

#### Searching by Modification Time (`-mmin`)
- **`-mmin`**: Searches for files whose content changed $n$ minutes ago in the past.
- Supports modifiers: **`+n`** (more than $n$ minutes ago), **`-n`** (less than $n$ minutes ago).

```bash
find / -mmin 120     # modified exactly 120 minutes ago
find / -mmin +200    # modified more than 200 minutes ago
find / -mmin -150    # modified less than 150 minutes ago
```

### Searching by Type (`-type`)
- Limits search scope to a given file type:
  - **`f`**: regular file
  - **`d`**: directory
  - **`l`**: soft link
  - **`b`**: block device

```bash
find /etc -type d    # find all directories in /etc
find / -type l       # find all symlinks on system
find /dev -type b    # find all block devices in /dev
```

### 15.6 Quick Reference: File System & Search Commands

| Task | Command |
|---|---|
| Display disk space usage | `df -h` |
| Display directory tree space usage | `du -h [DIRECTORY]` |
| List block devices | `lsblk` or `lsblk -fp` |
| Display block device attributes (UUIDs, FSType) | `blkid` |
| Mount a file system | `mount [DEVICE|UUID=...] [MOUNTPOINT]` |
| Unmount a file system | `umount [MOUNTPOINT]` |
| List open files / processes in a directory | `lsof [DIRECTORY]` |
| Update `locate` database | `updatedb` |
| Locate files instantly via database | `locate [FILENAME]` |
| Search for files in real time | `find [PATH] [OPTIONS]` |
| Find by name / case-insensitive name | `find / -name NAME`, `find / -iname NAME` |
| Find by user / group / UID | `find / -user NAME`, `find / -group NAME`, `find / -uid ID` |
| Find by permissions | `find / -perm [MODE]` |
| Find by size | `find / -size [+|-]SIZE[k|M|G]` |
| Find by modification time (minutes) | `find / -mmin [+|-]MINUTES` |
| Find by file type | `find / -type [f\|d\|l\|b]` |


# Chapter 16 — Scheduling Future Tasks: `at` and `cron` (Part 1)

## 16.1 Scheduling One-Time Tasks with the `at` Command
- Use `at TIMESPEC` to schedule a **one-time** job to run in the future. The `at` command then reads the commands to execute from **stdin**.
- While manually entering commands, finish input by pressing **Ctrl+D**.
- For more complex commands that are prone to typographical errors, it is often easier to use **input redirection from a script file** instead of typing everything manually in the terminal:

```bash
at now +5min < myscript
```

- The **TIMESPEC** argument accepts many powerful combinations, letting you describe exactly when a job should run. Typically it starts with a **time** (e.g. `02:00pm`, `15:59`, or even `teatime`), optionally followed by a **date** or a **number of days in the future**.

**Example TIMESPEC combinations:**
```
now +5min
teatime tomorrow        (teatime is 16:00)
noon +4 days
5pm august 3 2021
```

## 16.2 Inspecting and Managing Deferred User Jobs
To get an overview of the pending jobs for the current user, use **`atq`** or **`at -l`**:

```bash
[user@host ~]$ atq
28   Mon Feb  2 05:13:00 2015 a user
29   Mon Feb  3 16:00:00 2014 h user
27   Tue Feb  4 12:00:00 2014 a user
```

Every line represents a different job scheduled to run in the future:

| Field | Meaning |
|---|---|
| **1st column** (e.g. `28`) | The unique **job number** |
| **2nd column** (e.g. `Mon Feb 2 05:13:00 2015`) | The **execution date and time** for the scheduled job |
| **3rd column** (e.g. `a`) | Indicates the job is scheduled with the default **queue `a`**. Different jobs may be scheduled with different queues |
| **4th column** (e.g. `user`) | The **owner** of the job (and the user the job will run as) |

## 16.3 Creating an `at` Task
```bash
at +time      # schedule commands to run at this time, then Enter
```
- **Time** can be things like: `now`, `1hour`, `6AM`, `tomorrow`, `4PM+3days`, `10AM Jul 31`, `teatime` (`teatime` → `4 pm`).
- At the `at>` prompt, write the commands you want to execute — **one command per line** — then press **`Ctrl+D`** to finish.

```bash
atq                   # show all schedules created
atrm +job              # delete a schedule by job number
```

**Time can also be written as:**
```
HH:MM      → 23:15
Midnight   → 12:00 am
Noon       → 12:00 pm
```

## 16.4 `at` — Worked Terminal Examples

### Creating jobs with `at`
```bash
[root@client ~]# at noon
warning: commands will be executed using /bin/sh
at> echo "Hello" >>/tmp/hello.txt
at> <EOT>
job 21 at Tue Jul  4 12:00:00 2023

[root@client ~]# at noon+3days
warning: commands will be executed using /bin/sh
at> mkdir /tmp/backup_system
at> tar -cvf /tmp/backup_system/etc.tar /etc
at> <EOT>
job 22 at Thu Jul  6 12:00:00 2023
```
> 💡 `<EOT>` is what appears on screen once you press **Ctrl+D** to end input at the `at>` prompt.

### Listing, checking current time, and removing jobs
```bash
[root@client ~]# date
Mon Jul  3 10:18:28 PM EET 2023
[root@client ~]# atq
21   Tue Jul  4 12:00:00 2023 a root
22   Thu Jul  6 12:00:00 2023 a root
[root@client ~]# at -l
21   Tue Jul  4 12:00:00 2023 a root
22   Thu Jul  6 12:00:00 2023 a root
[root@client ~]# atrm 21
[root@client ~]# atq
22   Thu Jul  6 12:00:00 2023 a root
[root@client ~]# at -r 22
```
> 💡 `at -l` is equivalent to `atq`; `at -r JOB` is equivalent to `atrm JOB` — both remove a scheduled job.

### TIMESPEC keyword examples — `midnight`, `teatime`, and errors
```bash
[root@client ~]# at midnight
warning: commands will be executed using /bin/sh
at> mkdir /tmp/system
at> <EOT>
job 23 at Tue Jul  4 00:00:00 2023

[root@client ~]# at teamtime
syntax error. Last token seen: t
Garbled time

[root@client ~]# at teatime
warning: commands will be executed using /bin/sh
at> touch /tmp/...
```
> ⚠️ `teamtime` is **not** a valid keyword and produces a `Garbled time` error — the correct keyword is **`teatime`** (which equals 16:00), not `teamtime`.

### Piping a command directly into `at`
Instead of the interactive `at>` prompt, you can **pipe** a command straight into `at`:
```bash
[root@client ~]# echo "date >> /home/karim/myjob.txt" | at now
warning: commands will be executed using /bin/sh
job 25 at Mon Jul  3 22:34:00 2023
[root@client ~]# cat /home/karim/myjob.txt
Mon Jul  3 10:34:00 PM EET 2023
```

### Redirecting an `at` job from a script file
```bash
[root@client ~]# at now+5min </home/karim/script.sh
-bash: /home/karim/script.sh: No such file or directory
```
> ⚠️ Redirecting input with `< myscript` requires the script file to **already exist and be readable** — otherwise the shell fails before `at` even runs, as shown above.

### Confirming jobs and exploring the spool directory
```bash
[root@client ~]# at teatime
warning: commands will be executed using /bin/sh
at> echo "It's teatime" >> /home/karim/tea.txt
at> <EOT>
job 26 at Tue Jul  4 16:00:00 2023

[root@client ~]# atq
23   Tue Jul  4 00:00:00 2023 a root
24   Tue Jul  4 16:00:00 2023 a root
26   Tue Jul  4 16:00:00 2023 a root
[root@client ~]# watch atq
[root@client ~]# cd /var/spool/at/
[root@client at]# ls
a0001701ad6348  a0001801ad6708  a0001a01ad6708  spool
```
- **`watch atq`** re-runs `atq` repeatedly (default every 2 seconds), letting you watch pending jobs live until they disappear (execute).
- Every scheduled job is stored as its **own script file** inside **`/var/spool/at/`**, named with an internally-generated job identifier (not the plain job number shown by `atq`).

### Viewing the contents of a spooled job — `at -c`
```bash
[root@client at]# at -l
23   Tue Jul  4 00:00:00 2023 a root
24   Tue Jul  4 16:00:00 2023 a root
26   Tue Jul  4 16:00:00 2023 a root
[root@client at]# at -c 26
```
- **`at -c JOB`** displays the **full generated script** for a given job number — this is essentially a `cat` of the spool file, including the exported shell environment `at` captured at scheduling time (`PATH`, `USER`, `SSH_CLIENT`, working directory, etc.), followed by the actual command:

```bash
cd /root || {
        echo 'Execution directory inaccessible' >&2
        exit 1
}
${SHELL:-/bin/sh} << 'marcinDELIMITER53c6dd76'
echo "It's teatime" >> /home/karim/tea.txt

marcinDELIMITER53c6dd76
```
> 💡 `at` captures your **entire current shell environment** (working directory, `PATH`, `USER`, etc.) at the moment the job is scheduled, and replays it exactly when the job executes — that's why the spooled script starts with a `cd` back to your original directory and a long block of `export` statements.

## 16.5 `at` Job Important Files
| File | Purpose |
|---|---|
| **`/etc/at.allow`** | The file which has the users who **can** use `at` commands |
| **`/etc/at.deny`** | The file which has the users who are **denied** from using `at` commands |
| **`/var/spool/at/`** | Holds the jobs' **script files** |

**Notes:**
- If **both** files do not exist, that means **all users are denied**.
- The **default installation creates `at.deny`** and makes **all users allowed** to use `at` commands by default — so take care, since an empty/near-empty `at.deny` effectively means "everyone can schedule `at` jobs."

---

## 16.6 Describing Recurring User Jobs
- Jobs scheduled to run **repeatedly** are called **recurring jobs**.
- Red Hat Enterprise Linux systems ship with the **`crond`** daemon, provided by the **`cronie`** package, enabled and started by default specifically for recurring jobs.
- The `crond` daemon reads **multiple configuration files**: one **per user** (edited with the **`crontab`** command), and a set of **system-wide** files. These configuration files give users and administrators fine-grained control over when their recurring jobs should be executed.

**Fields in the `crontab` file appear in the following order:**
```
Minutes  →  Hours  →  Day of month  →  Month  →  Day of week  →  Command
```

## 16.7 Create `crontab` — Syntax Reference
```
# For details see man 4 crontabs
# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  *  user-name  command to be executed
```

```bash
crontab -e      # create a cron; you should enter the FULL PATH of the command
                 # you want to execute (use `which command` to get the full path)
```
- **`*/3`** in the minutes field means **every 3 minutes**; in the hours field it means **every 3 hours**, etc. — the same `*/N` step syntax applies to any field.

```bash
crontab -e -u +user      # edit the cron of a specific user
crontab -l                # list cron jobs scheduled (for the current user)
crontab -l -u +user        # list the crons of a specific user
crontab -r                  # remove your cron
```

## 16.8 Scheduling User Jobs — `crontab` Options Summary
Normal users can use the **`crontab`** command to manage their jobs. This command can be called in **four different ways**:

| Command | Intended Use |
|---|---|
| `crontab -l` | List the jobs for the current user |
| `crontab -r` | Remove all jobs for the current user |
| `crontab -e` | Edit jobs for the current user |
| `crontab filename` | Remove all jobs, and replace with the jobs read from `filename`. If no file is specified, `stdin` is used |

## 16.9 Example Recurring User Jobs

**1. Runs `/usr/local/bin/yearly_backup` at exactly 9 a.m. on February 2nd, every year:**
```
0 9 2 2 * /usr/local/bin/yearly_backup
```

**2. Sends an email containing the word `Chime` to the owner of this job, every five minutes between 9 a.m. and 5 p.m., on every Friday in July:**
```
*/5 9-17 * Jul 5 echo "Chime"
```

**3. Runs `/usr/local/bin/daily_report` every weekday at two minutes before midnight:**
```
58 23 * * 1-5 /usr/local/bin/daily_report
```

**4. Executes the `mutt` command to send the mail message "Checking in" to `boss@example.com` on every workday (Monday to Friday), at 9 a.m.:**
```
0 9 * * 1-5 mutt -s "Checking in" boss@example.com % Hi there boss, just checking in.
```
> 💡 In the last example, the `%` character inside a `mutt`/mail-style cron command line is treated by cron as the start of the **message body** (the part after `%` becomes stdin to the command) — a common pattern for one-line cron mail jobs.

---

## 16.10 Quick Reference: `at` vs `cron`
| Feature | `at` | `cron` |
|---|---|---|
| Purpose | Run a job **once**, in the future | Run a job **repeatedly**, on a schedule |
| Scheduling command | `at TIMESPEC` | `crontab -e` |
| List pending jobs | `atq` / `at -l` | `crontab -l` |
| Remove a job | `atrm JOB` / `at -r JOB` | `crontab -r` (removes ALL jobs) |
| View job contents | `at -c JOB` | `crontab -l` (shows the schedule file) |
| Per-user allow/deny files | `/etc/at.allow`, `/etc/at.deny` | `/etc/cron.allow`, `/etc/cron.deny` (same pattern) |
| Job storage location | `/var/spool/at/` | per-user crontab file (managed via `crontab`, not edited directly) |
| Daemon | `atd` | `crond` (from the `cronie` package) |

> 💡 Rule of thumb: reach for **`at`** when you need something to happen **one time** at a future moment (e.g. "run this backup in 5 minutes"); reach for **`cron`**/`crontab` when you need something to happen **on a recurring schedule** (e.g. "run this backup every day at midnight").


# Chapter 16 — Scheduling Future Tasks: `at` and `cron` (Part 2)

## 16.11 Crontab Examples — Common Recurring Patterns

| Minute | Hour | Day of Month | Month | Day of Week | Meaning |
|---|---|---|---|---|---|
| `0` | `8` | `*` | `*` | `*` | Once a day (8:00 am) |
| `0,30` | `9` | `*` | `*` | `*` | Twice a day (9:00 am & 9:30 am) |
| `0,30` | `8-18` | `*` | `*` | `*` | Twenty-two times a day (every half hour, 8 am–6 pm) |
| `*/5` | `*` | `*` | `*` | `*` | Every five minutes |
| `12` | `13` | `1` | `*` | `*` | Once a month (1st, 13:12) |
| `49` | `23` | `16` | `9` | `*` | Once a year (Sep 16, 23:49) |
| `0` | `15` | `*` | `*` | `1` | Every Monday (15:00) |
| `32` | `14` | `1` | `1` | `1` | **??? (caveat!)** — see note below |

> ⚠️ **The caveat with `32 14 1 1 1`:** When **both** the day-of-month field (`1`) **and** the day-of-week field (`1` = Monday) are restricted (i.e. neither is `*`), cron treats it as **"either/or" — the job runs if EITHER condition is true**, not only when both match simultaneously. So this job actually runs **every January 1st, AND every Monday** — not just on a January 1st that happens to fall on a Monday. This is one of the most common `cron` gotchas.

## 16.12 `crontab -e` — Practical Walkthrough

```bash
[root@client ~]# crontab -e
crontab: installing new crontab
[root@client ~]# cal 1 2024
    January 2024
Su Mo Tu We Th Fr Sa
    1  2  3  4  5  6
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31

[root@client ~]# crontab -l
* * * * * echo "Hello World!" >>/tmp/hello.txt
0 9 * * 1 /root/Desktop/backup.sh
0 8 1 1 1 yearly_backup
[root@client ~]# cal 1 2025
    January 2025
Su Mo Tu We Th Fr Sa
             1  2  3  4
 5  6  7  8  9 10 11
12 13 14 15 16 17 18
19 20 21 22 23 24 25
26 27 28 29 30 31

[root@client ~]# cd /var/spool/cron/
[root@client cron]# ls
root
```
> 💡 `cal 1 2024` / `cal 1 2025` are just being used here to visually check which weekday a given date falls on (useful when reasoning about `0 8 1 1 1 yearly_backup` and the "either/or" caveat above — January 1st, 2024 is a Monday; January 1st, 2025 is a Wednesday).
> 💡 `crontab -l` prints the **raw crontab file content** for the current user, exactly as stored — no header, no formatting, just the scheduled lines.

### Inspecting per-user crontab files directly under `/var/spool/cron/`
```bash
[root@client cron]# cat root
* * * * * echo "Hello World!" >>/tmp/hello.txt
0 9 * * 1 /root/Desktop/backup.sh
0 8 1 1 1 yearly_backup
[root@client cron]# ls
karim  root
[root@client cron]# cat karim
*/5 * * * * echo "Hello from karim" >>/tmp/karim.txt
[root@client cron]# pwd
/var/spool/cron
[root@client cron]# ls -ld /var/spool/cron
drwx------. 2 root root 31 Jul  5 00:45 /var/spool/cron
```
- Every user with a scheduled cron job gets their **own file** inside `/var/spool/cron/`, named exactly after their **username** (e.g. `root`, `karim`).
- The directory `/var/spool/cron` itself is **`drwx------`** (mode `700`), owned by `root:root` — normal users cannot browse or read each other's crontab files directly; they must go through the `crontab` command, which enforces per-user access.

## 16.13 Cron Job Important Files

| File | Purpose |
|---|---|
| **`/etc/cron.d`** | The path to put (your) custom cron files created directly (system-wide, not per-user) |
| **`/etc/cron.deny`** | The file to put the users you want to **deny** from creating cron jobs |
| **`/etc/cron.allow`** | The file to put the users who are **allowed** to create cron jobs |
| **`/var/spool/cron`** | Contains all the crons of all users, so you can access any user's file if needed (as root) |
| **`/etc/crontab`** | See the **syntax reference** for writing a cron task (system-wide crontab; includes the `user-name` field before the command) |
| **`/etc/anacrontab`** | A file containing all scripts that run at a specific time; `cat`-ing this file shows every script scheduled to run in the future, along with its timing |
| **`/etc/cron.daily`** | List of scripts which will be executed **daily** |
| **`/etc/cron.monthly`** | List of scripts which will be executed **every month** |

### Exploring `/etc/cron.d/`
```bash
[root@client ~]# cd /etc/cron.d
[root@client cron.d]#
[root@client cron.d]# ls
0hourly
[root@client cron.d]# cat 0hourly
# Run the hourly jobs
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
01 * * * * root run-parts /etc/cron.hourly
[root@client cron.d]#
```
- **`0hourly`** is the pre-installed system job that drives `/etc/cron.hourly/` — it runs at minute `01` of **every hour**, as `root`.
- **`run-parts /etc/cron.hourly`** is the key mechanism: **`run-parts`** is a utility that executes **every executable script** found inside the given directory, one after another. This is exactly how `/etc/cron.hourly`, `/etc/cron.daily`, `/etc/cron.weekly`, and `/etc/cron.monthly` work — you don't edit `0hourly` itself, you just **drop a script into the matching directory** and `run-parts` will pick it up and execute it on schedule.

### Exploring `/etc/anacrontab`
```bash
[root@client ~]# cat /etc/anacrontab
# /etc/anacrontab: configuration file for anacron

# See anacron(8) and anacrontab(5) for details.

SHELL=/bin/sh
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
# the maximal random delay added to the base delay of the jobs
RANDOM_DELAY=45
# the jobs will be started during the following hours only
START_HOURS_RANGE=3-22

#period in days   delay in minutes   job-identifier   command
1        5      cron.daily                            nice run-parts /etc/cron.daily
7        25     cron.weekly                            nice run-parts /etc/cron.weekly
@monthly 45     cron.monthly                            nice run-parts /etc/cron.monthly
[root@client ~]#
```

| Field | Meaning |
|---|---|
| **period in days** | How often the job should run — `1` = daily, `7` = weekly, `@monthly` = once a month |
| **delay in minutes** | How long `anacron` should wait (after the allowed start-hour window opens) before actually running the job — staggers jobs so they don't all fire at once |
| **job-identifier** | A unique name for the job, used internally to track when it was last run |
| **command** | The actual command executed — almost always `nice run-parts DIRECTORY`, tying back into the `/etc/cron.daily`, `/etc/cron.weekly`, `/etc/cron.monthly` directories |

> 💡 **What is `anacron`, and how is it different from `cron`?** `cron` assumes the machine is **always on** — if the system is powered off at the scheduled time, the job is simply skipped. `anacron` is designed for machines that are **not always running** (like laptops/desktops that get shut down): instead of an exact time, it works off a **period** (daily/weekly/monthly) and guarantees the job runs **at least that often**, catching up on missed jobs the next time the system boots, within the allowed `START_HOURS_RANGE`.
- **`RANDOM_DELAY`** adds a random extra delay (up to the given number of minutes) on top of the fixed delay — useful on shared infrastructure so that many machines running the same `anacron` schedule don't all hit a resource (like a package mirror) at the exact same instant.

### Confirming which directories `anacron` drives
```bash
[root@client ~]# ls /etc/cron.daily /etc/cron.weekly /etc/cron.monthly
/etc/cron.daily:

/etc/cron.monthly:

/etc/cron.weekly:
[root@client ~]#
```
> 💡 On a fresh/minimal system these directories are often **empty** (no output under each heading) — they're just waiting for packages or admins to drop executable scripts into them; `run-parts` (triggered by `anacron`) will pick up anything placed there automatically.

---

## 16.14 Managing Temporary Files — `systemd-tmpfiles`
- Some applications (and users) use the **`/tmp`** directory to hold temporary data. Red Hat Enterprise Linux 7 and later include a new tool called **`systemd-tmpfiles`**, which provides a **structured and configurable method** to manage temporary directories and files.
- When `systemd` starts a system, one of the first service units launched is **`systemd-tmpfiles-setup`**. This service runs the command **`systemd-tmpfiles --create --remove`**. This command reads configuration files from `/usr/lib/tmpfiles.d/*.conf`, `/run/tmpfiles.d/*.conf`, and `/etc/tmpfiles.d/*.conf`. Any files and directories marked for **deletion** in those configuration files are removed, and any files and directories marked for **creation** (or permission fixes) are created with the correct permissions if necessary.
- To ensure that long-running systems do not fill up their disks with stale data, a **`systemd` timer** unit called **`systemd-tmpfiles-clean.timer`** triggers **`systemd-tmpfiles-clean.service`** on a regular interval, which executes the **`systemd-tmpfiles --clean`** command.

### Listing all timer units on the system
```bash
[root@client ~]# systemctl list-units --type=timer
UNIT                            LOAD    ACTIVE  SUB     DESCRIPTION
dnf-makecache.timer             loaded  active  waiting dnf makecache --timer
logrotate.timer                 loaded  active  waiting Daily rotation of log files
mlocate-updatedb.timer          loaded  active  waiting Updates mlocate database every day
systemd-tmpfiles-clean.timer    loaded  active  waiting Daily Cleanup of Temporary Directories
unbound-anchor.timer            loaded  active  waiting daily update of the root trust anchor for DNSSEC

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of SUB.
SUB    = The low-level unit activation state, values depend on unit type.
5 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```
> 💡 `systemctl list-units --type=timer` gives you a quick census of every **timer-driven** systemd job on the box — the systemd-native equivalent of checking `cron`/`anacron`, but for services managed as unit files instead of plain crontab lines.

### Inspecting `sysstat-collect.timer` and checking uptime/reboot history — `sar -r`
```bash
[root@client ~]# systemctl cat sysstat-collect.timer
# /usr/lib/systemd/system/sysstat-collect.timer
# /usr/lib/systemd/system/sysstat-collect.timer
# (C) 2014 Tomasz Torcz <tomek@pipebreaker.pl>
#
# sysstat-12.5.4 systemd unit file:
#       Activates activity collector every 10 minutes

[Unit]
Description=Run system activity accounting tool every 10 minutes

[Timer]
OnCalendar=*:00/10

[Install]
WantedBy=sysstat.service

[root@client ~]# sar -r
Linux 5.14.0-162.6.1.el9_1.x86_64 (client.iti.com)     07/05/2023      _x86_64_        (4 CPU)

06:53:30 PM  LINUX RESTART        (4 CPU)
```
- **`systemctl cat UNIT`** prints the **full contents** of a unit file (or files, if it's assembled from drop-ins) — a quick way to inspect exactly what a timer/service does without hunting through `/usr/lib/systemd/system/` manually.
- **`sar -r`** (from the `sysstat` package, driven by `sysstat-collect.timer` above) reports **memory utilization statistics**; when no prior data exists yet for the current day, it simply shows a `LINUX RESTART` marker at the timestamp the system last booted.

**A fuller `sar -r` output** (memory statistics collected every ~10 minutes across a day) looks like this:
```bash
$ sar -r
Linux 7.0.0-28-generic (ezzeldin)   08/17/2026   _x86_64_   (12 CPU)

12:00:03 AM kbmemfree kbavail kbmemused %memused kbbuffers kbcached kbcommit %commit kbactive kbinact kbdirty
12:10:19 AM   4869324 9395652   5150572    32.01    207868  5298240 16713020   82.40  2434044 4743056     552
12:20:06 AM   4828520 9398612   5147116    31.99    223020  5327348 16713604   82.40  2437604 4786628    1868
...
11:30:08 AM   3024764 7463952   6338996    39.40    222904  5924596 21236092  104.70  3259388 5082344    5344
Average:      4474408 8888758   5490460    34.13    219863  5337763 17973245   88.61  2750689 4604640    3133
```
- Each row is a **10-minute sample** of memory usage (`kbmemfree`, `kbavail`, `kbmemused`, `%memused`, buffers, cache, commit, active/inactive pages, dirty pages), with a final **`Average`** row summarizing the whole collection period — this is exactly the data that `sysstat-collect.timer` gathers automatically in the background every 10 minutes.

## 16.15 Cleaning Temporary Files Manually

- Use the following `systemctl` command to view the contents of the **`systemd-tmpfiles-clean.timer`** unit configuration file:
```bash
[user@host ~]$ systemctl cat systemd-tmpfiles-clean.timer
```
- In the preceding configuration, the parameter **`OnBootSec=15min`** indicates that the service unit `systemd-tmpfiles-clean.service` gets triggered **15 minutes after the system has booted up**. The parameter **`OnUnitActiveSec=1d`** indicates that any further trigger to `systemd-tmpfiles-clean.service` happens **24 hours after the service unit was activated last**.

### Full unit file, as seen on the system
```bash
[root@client ~]# systemctl cat systemd-tmpfiles-clean.timer
# /usr/lib/systemd/system/systemd-tmpfiles-clean.timer
#  SPDX-License-Identifier: LGPL-2.1-or-later
#
#  This file is part of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU Lesser General Public License as published by
#  the Free Software Foundation; either version 2.1 of the License, or
#  (at your option) any later version.

[Unit]
Description=Daily Cleanup of Temporary Directories
Documentation=man:tmpfiles.d(5) man:systemd-tmpfiles(8)
ConditionPathExists=!/etc/initrd-release

[Timer]
OnBootSec=15min
OnUnitActiveSec=1d
[root@client ~]#
```

- Based on your requirement, you can change the parameters in the **`systemd-tmpfiles-clean.timer`** timer unit configuration file. For example, the value **`30min`** for the parameter **`OnUnitActiveSec`** triggers `systemd-tmpfiles-clean.service` **30 minutes after the service unit was last activated**. As a result, `systemd-tmpfiles-clean.service` gets triggered every 30 minutes after bringing the changes into effect.
- After changing the timer unit configuration file, use the **`systemctl daemon-reload`** command to ensure that `systemd` is aware of the change. This command reloads the systemd manager configuration.

```bash
[root@host ~]# systemctl daemon-reload
```
> ⚠️ **Never edit files under `/usr/lib/systemd/system/` directly** — vendor-provided unit files get overwritten on package updates. Instead, copy the unit file into `/etc/systemd/system/` first (which takes precedence over `/usr/lib/systemd/system/`), edit the copy, then run `systemctl daemon-reload` — see the worked example in §16.17 below.

## 16.16 Configuration File Precedence
Configuration files for `systemd-tmpfiles` can exist in **three places**:
- `/etc/tmpfiles.d/*.conf`
- `/run/tmpfiles.d/*.conf`
- `/usr/lib/tmpfiles.d/*.conf`

| Location | Purpose |
|---|---|
| **`/usr/lib/tmpfiles.d/`** | Files here are provided by the **relevant RPM packages** — you should **not** edit these files (they get overwritten by package updates) |
| **`/run/tmpfiles.d/`** | Files here are themselves **volatile**, normally used by daemons to manage their own **runtime** temporary files |
| **`/etc/tmpfiles.d/`** | Files here are meant for **administrators** to configure custom temporary locations, and to **override vendor-provided defaults** |

> 💡 This is the exact same **precedence pattern** used across systemd generally (unit files, `sysctl.d`, `modules-load.d`, etc.): `/etc` = admin overrides (highest precedence), `/run` = runtime/volatile, `/usr/lib` = vendor defaults (lowest precedence, don't touch).

## 16.17 Worked Example — Overriding `systemd-tmpfiles-clean.timer` Safely

```bash
[root@client ~]# systemctl list-units --type=timer
UNIT                            LOAD    ACTIVE  SUB     DESCRIPTION
dnf-makecache.timer             loaded  active  waiting dnf makecache --timer
logrotate.timer                 loaded  active  waiting Daily rotation of log files
mlocate-updatedb.timer          loaded  active  waiting Updates mlocate database every day
sysstat-collect.timer           loaded  active  waiting Run system activity accounting tool every 10 minutes
sysstat-summary.timer           loaded  active  waiting Generate summary of yesterday's process accounting
systemd-tmpfiles-clean.timer    loaded  active  waiting Daily Cleanup of Temporary Directories
unbound-anchor.timer            loaded  active  waiting daily update of the root trust anchor for DNSSEC

7 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```

```bash
[root@client ~]# systemctl cat systemd-tmpfiles-clean.timer
# /usr/lib/systemd/system/systemd-tmpfiles-clean.timer
...
[Timer]
OnBootSec=15min
OnUnitActiveSec=1d
```

**Copy the vendor unit file into `/etc/systemd/system/` before editing it:**
```bash
[root@client ~]# cp /usr/lib/systemd/system/systemd-tmpfiles-clean.timer /etc/systemd/system/systemd-tmpfiles-clean.timer
[root@client ~]#
```
- Once copied, you would edit the `[Timer]` section inside the **`/etc/systemd/system/`** copy (e.g. change `OnUnitActiveSec=1d` to `OnUnitActiveSec=30min`), then run **`systemctl daemon-reload`** followed by **`systemctl restart systemd-tmpfiles-clean.timer`** to apply the new schedule.
- Because `/etc/systemd/system/` takes **precedence** over `/usr/lib/systemd/system/` (§16.16), `systemd` will use your edited copy going forward instead of the original vendor-provided timer file — and the original stays untouched, safe from being clobbered by a future package update.

---

## 16.18 Quick Reference: `cron`/`anacron`/`systemd-tmpfiles` Files & Commands

| Item | Purpose |
|---|---|
| `crontab -e` / `-l` / `-r` | Edit / list / remove the current user's cron jobs |
| `/var/spool/cron/USERNAME` | Per-user crontab file, one per user with scheduled jobs |
| `/etc/cron.d/` | Drop-in directory for extra system-wide cron files |
| `/etc/cron.allow` / `/etc/cron.deny` | Per-user access control for `crontab`, same pattern as `at.allow`/`at.deny` |
| `/etc/crontab` | System-wide crontab syntax reference / system jobs (includes a `user-name` field) |
| `/etc/anacrontab` | Configuration for `anacron` — period-based jobs (`cron.daily`, `cron.weekly`, `cron.monthly`) that catch up after downtime |
| `/etc/cron.hourly` `/etc/cron.daily` `/etc/cron.weekly` `/etc/cron.monthly` | Drop-in directories of scripts, executed via `run-parts` on the matching schedule |
| `run-parts DIRECTORY` | Executes every executable script found in a directory, in order |
| `systemctl list-units --type=timer` | List all active systemd timer units (the systemd-native alternative to cron) |
| `systemctl cat UNIT` | Print the full contents of a unit file |
| `systemd-tmpfiles --create --remove` | Run at boot via `systemd-tmpfiles-setup`; creates/removes files per `tmpfiles.d` config |
| `systemd-tmpfiles --clean` | Run periodically via `systemd-tmpfiles-clean.timer`; purges stale temp files |
| `/etc/tmpfiles.d/*.conf` | Admin-defined tmpfiles config — highest precedence, overrides vendor defaults |
| `/run/tmpfiles.d/*.conf` | Volatile runtime tmpfiles config, used by daemons |
| `/usr/lib/tmpfiles.d/*.conf` | Vendor/package-provided tmpfiles config — do not edit |
| `systemctl daemon-reload` | Reload systemd manager config after editing/copying a unit file |

> 💡 Rule of thumb: **`cron`** = exact-time recurring jobs (assumes the box is always on); **`anacron`** = period-based recurring jobs that catch up after downtime (good for laptops/desktops); **`systemd timers`** = the modern, unit-file-based way to do either, with richer dependency and logging integration via `systemd`/`journalctl`.


# Chapter 16 — Scheduling Future Tasks: `at` and `cron` (Part 3)

## 16.19 Worked Example — Editing the Timer & Reloading `systemd`

Continuing from the copied unit file (§16.17), open the `/etc/systemd/system/` copy and change **both** timer parameters to `30min`:

```bash
[root@client ~]# cp /usr/lib/systemd/system/systemd-tmpfiles-clean.timer /etc/systemd/system/systemd-tmpfiles-clean.timer
[root@client ~]# vi /etc/systemd/system/systemd-tmpfiles-clean.timer
[root@client ~]#
[root@client ~]#
[root@client ~]# systemctl daemon-reload
[root@client ~]#
```

**Resulting `[Timer]` section after editing:**
```ini
[Unit]
Description=Daily Cleanup of Temporary Directories
Documentation=man:tmpfiles.d(5) man:systemd-tmpfiles(8)
ConditionPathExists=!/etc/initrd-release

[Timer]
OnBootSec=30min
OnUnitActiveSec=30min
```
> 💡 Both values were changed here purely as a **demonstration** — in practice you'd typically only touch `OnUnitActiveSec` (how often it repeats) and leave `OnBootSec` (the delay after boot before the first run) at its default unless you have a specific reason to change both.

**Confirming the change took effect — `systemctl cat` now reads from `/etc/systemd/system/`:**
```bash
[root@client ~]# systemctl cat systemd-tmpfiles-clean.timer
# /etc/systemd/system/systemd-tmpfiles-clean.timer
#  SPDX-License-Identifier: LGPL-2.1-or-later
#
#  This file is part of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU Lesser General Public License as published by
#  the Free Software Foundation; either version 2.1 of the License, or
#  (at your option) any later version.

[Unit]
Description=Daily Cleanup of Temporary Directories
Documentation=man:tmpfiles.d(5) man:systemd-tmpfiles(8)
ConditionPathExists=!/etc/initrd-release

[Timer]
OnBootSec=30min
OnUnitActiveSec=30min
[root@client ~]#
```
> ⚠️ Notice the comment header on the first line now reads **`# /etc/systemd/system/systemd-tmpfiles-clean.timer`** instead of `/usr/lib/systemd/system/...` — this confirms `systemd` is now loading the **admin-edited copy** from `/etc/`, which takes precedence over the original vendor file in `/usr/lib/` (per the precedence rule in §16.16), and that `daemon-reload` successfully picked up the change.

## 16.20 Exploring the `tmpfiles.d` Configuration Directories

### `/etc/tmpfiles.d/` starts out empty
```bash
[root@client ~]# ls /etc/tmpfiles.d/
[root@client ~]#
[root@client ~]#
```
> 💡 An empty `/etc/tmpfiles.d/` is normal on a fresh system — it simply means the **administrator** hasn't added any custom or override configuration files yet; the system still runs entirely on the vendor-provided files under `/usr/lib/tmpfiles.d/`.

### `/usr/lib/tmpfiles.d/` — the full set of vendor-provided configs
```bash
[root@client ~]# cd /usr/lib/tmpfiles.d/
[root@client tmpfiles.d]# ls
cockpit-tempfiles.conf     iscsi.conf              podman.conf                  systemd-nologin.conf
colord.conf                journal-nocow.conf      README                       systemd-nspawn.conf
criu.conf                  legacy.conf              rpcbind.conf                systemd-pstore.conf
cryptsetup.conf            libselinux.conf          samba.conf                   systemd-tmp.conf
cups.conf                  libstoragemgmt.conf      selinux-policy.conf          tmp.conf
cups-lp.conf                lockdev.conf             setroubleshoot.conf          tpm2-tss-fapi.conf
dbus.conf                   lvm2.conf                setup.conf                   tuned.conf
dnf.conf                    man-db.conf              spice-vdagentd.conf          udisks2.conf
etc.conf                    mdadm.conf               static-nodes-permissions.conf var.conf
gvfsd-fuse-tmpfiles.conf    ostree-tmpfiles.conf     subscription-manager.conf    x11.conf
home.conf                   pam.conf                 sudo.conf
httpd.conf                  pcp-conf.conf            systemd.conf
[root@client tmpfiles.d]#
```
- Every package that needs to manage its own temp files/directories (e.g. `cups`, `samba`, `sudo`, `httpd`, `dbus`) ships its **own `.conf` file** here — this is exactly the RPM-provided, "don't edit" tier described in §16.16.
- Note **`tmp.conf`**, highlighted above — this is the file that governs the well-known `/tmp` and `/var/tmp` cleanup rules referenced throughout this chapter.

### Reading `tmp.conf` — the rules behind `/tmp` and `/var/tmp` cleanup
```bash
[root@client tmpfiles.d]# cat tmp.conf
#  This file is part of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU Lesser General Public License as published by
#  the Free Software Foundation; either version 2.1 of the License, or
#  (at your option) any later version.

# See tmpfiles.d(5) for details

# Clear tmp directories separately, to make them easier to override
q /tmp 1777 root root 10d
q /var/tmp 1777 root root 30d
[root@client tmpfiles.d]#
```
- This is the **authoritative source** confirming the numbers referenced back in §3 ("File Naming Rules"/filesystem hierarchy notes): `/tmp` is cleared after **10 days**, `/var/tmp` after **30 days** — both enforced by `systemd-tmpfiles`, not by a cron job.

### `tmpfiles.d` line syntax — breaking down `q /tmp 1777 root root 10d`

| Field | Example value | Meaning |
|---|---|---|
| **Type** | `q` | The action to take on this path — `q` means "create the directory (with subvolume/quota awareness) and age-clean its contents", `d` means "create as a plain directory", `f` means "create a file", `r` means "remove", etc. |
| **Path** | `/tmp` | The file or directory this rule applies to |
| **Mode** | `1777` | Permissions to enforce (here: sticky bit + `rwxrwxrwx` — matches the sticky-bit example from §7.8) |
| **UID** | `root` | Owning user to enforce |
| **GID** | `root` | Owning group to enforce |
| **Age** | `10d` | Files untouched for longer than this are **deleted** during a clean pass (`d`=days, also supports `s`, `m`, `h`, `w` for seconds/minutes/hours/weeks) |

## 16.21 Creating a Custom `tmpfiles.d` Override

Copy the vendor `tmp.conf` into `/etc/tmpfiles.d/` (the admin-override tier) before editing it — same safe-override pattern used for the timer unit in §16.17/§16.19:
```bash
[root@client tmpfiles.d]# vi tmp.conf
[root@client tmpfiles.d]# cp tmp.conf /etc/tmpfiles.d/
[root@client tmpfiles.d]#
[root@client tmpfiles.d]#
```
> ⚠️ Just like unit files, **never edit configs directly under `/usr/lib/tmpfiles.d/`** — copy them into `/etc/tmpfiles.d/` first. The `/etc/` copy automatically **overrides** the vendor file of the same name (per §16.16), and stays safe from being overwritten by a future package update.

### Adding a new custom rule
Edit the copy under `/etc/tmpfiles.d/tmp.conf` to add a new line for a custom directory, `/tmp1`, that should be **wiped every 30 seconds**:
```bash
[root@client tmpfiles.d]# cat tmp.conf
#  This file is part of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU Lesser General Public License as published by
#  the Free Software Foundation; either version 2.1 of the License, or
#  (at your option) any later version.

# See tmpfiles.d(5) for details

# Clear tmp directories separately, to make them easier to override
q /tmp 1777 root root 10d
q /var/tmp 1777 root root 30d
q /tmp1 0700 root root 30s
~
```
- The new line **`q /tmp1 0700 root root 30s`** tells `systemd-tmpfiles` to manage a directory called `/tmp1`, with mode `0700` (owner-only access, no sticky bit), owned by `root:root`, and to delete any of its contents that haven't been touched in **30 seconds** — an intentionally short interval here purely to demonstrate the cleanup behavior quickly.

## 16.22 Applying the Rule — `systemd-tmpfiles --create`

**Before applying — `/tmp1` doesn't exist yet:**
```bash
[root@client tmpfiles.d]# vi tmp.conf
[root@client tmpfiles.d]#
[root@client tmpfiles.d]#
[root@client tmpfiles.d]# ls -ld /tmp
drwxrwxrwt. 15 root root 4096 Jul  5 21:30 /tmp
[root@client tmpfiles.d]# systemd-tmpfiles --create
```
- **`systemd-tmpfiles --create`** (with no file argument) re-reads **every** configuration file across all three `tmpfiles.d` locations (`/etc`, `/run`, `/usr/lib`) and creates/fixes anything marked for creation — this is the same action that runs automatically at boot via `systemd-tmpfiles-setup` (§16.15).

**Applying a single specific file instead of the whole set:**
```bash
[root@client tmpfiles.d]# systemd-tmpfiles --create tmp.conf
[root@client tmpfiles.d]#
[root@client tmpfiles.d]#
```
> 💡 Passing a filename directly (as shown here) limits the run to just that one config file — useful when testing a new rule without re-processing every other `tmpfiles.d` file on the system.

**Confirming `/tmp1` was created with the requested permissions:**
```bash
[root@client tmpfiles.d]# ls -ld /tmp*
drwxrwxrwt. 15 root root 4096 Jul  5 21:30 /tmp
drwx------.  2 root root    6 Jul  5 22:18 /tmp1
[root@client tmpfiles.d]#
```
- `/tmp1` now exists with exactly the mode requested (**`drwx------`** = `0700`), owned by `root:root` — proof that `systemd-tmpfiles --create` read the new rule from `/etc/tmpfiles.d/tmp.conf` and acted on it immediately, without needing a reboot.

## 16.23 Testing the Cleanup Behavior — `systemd-tmpfiles --clean`

Create some test files inside `/tmp1`, wait past the 30-second age limit, then trigger a manual clean pass:
```bash
[root@client tmp1]#
[root@client tmp1]#
[root@client tmp1]# sleep 30
[root@client tmp1]# ls
file1  file2
[root@client tmp1]# systemd-tmpfiles --clean /etc/tmpfiles.d/tmp.conf
```
- **`systemd-tmpfiles --clean FILE`** runs only the **age-based deletion** logic (not creation) for the rules in the given config file — this is the same action that `systemd-tmpfiles-clean.timer` triggers automatically on its regular interval (§16.15/§16.19).
- Since `file1` and `file2` were sitting in `/tmp1` for at least the `30s` age limit configured in the custom rule, running `--clean` here removes them — confirming the custom `/tmp1` rule from §16.21 is being enforced exactly as written.

> 💡 **`--create` vs `--clean` vs plain (no flag):**
> - `--create` → creates/fixes permissions on paths marked for creation (`d`, `f`, `q`, etc.), does **not** delete aged-out files.
> - `--clean` → only removes files/directories that have exceeded their configured **age**, does **not** create anything new.
> - `--create --remove` (used together, as seen in `systemd-tmpfiles-setup` at boot, §16.15) → creates everything needed **and** removes anything explicitly marked for deletion (different from age-based `--clean`).

---

## 16.24 Quick Reference: `systemd-tmpfiles` Workflow

| Step | Command |
|---|---|
| 1. Never edit vendor configs directly | Don't touch `/usr/lib/tmpfiles.d/*.conf` or `/usr/lib/systemd/system/*.timer` |
| 2. Copy the file to the admin-override tier | `cp /usr/lib/tmpfiles.d/tmp.conf /etc/tmpfiles.d/` |
| 3. Edit the copy | `vi /etc/tmpfiles.d/tmp.conf` |
| 4. Apply/create immediately (optional, for testing) | `systemd-tmpfiles --create [FILE]` |
| 5. Test cleanup logic manually (optional) | `systemd-tmpfiles --clean [FILE]` |
| 6. If a **timer unit** was also edited, reload systemd | `systemctl daemon-reload` |
| 7. Confirm what systemd is actually using | `systemctl cat UNIT` (shows the winning file's path in the header comment) |

**Line syntax cheat sheet — `tmpfiles.d` config files:**
```
TYPE  PATH  MODE  UID  GID  AGE
q     /tmp  1777  root root 10d
```
| Type | Meaning |
|---|---|
| `d` | Create a directory if it doesn't exist |
| `q` | Create a subvolume/directory (quota-aware) and age-clean its contents |
| `f` | Create a file if it doesn't exist |
| `r` | Remove a file/directory (empty only) |
| `R` | Remove a file/directory **recursively** |
| `z` | Adjust permissions/ownership only (don't create) |

> 💡 Rule of thumb: this whole chapter follows one consistent theme — **`/etc/` always wins.** Whether it's `at.allow`/`at.deny`, per-user crontabs, `cron.d` drop-ins, systemd timer units, or `tmpfiles.d` configs, the pattern is always the same: vendor defaults live in `/usr/lib/`, admins override by placing an edited copy under `/etc/`, and the tool (`systemctl daemon-reload`, `systemd-tmpfiles --create`, etc.) is told to pick the change back up.

# Chapter 17 — Performance Tuning: `nice`/`renice` Recap & the `tuned` Daemon

---

## Table of Contents

- [17.1 Linux Process Scheduling & Multitasking — Recap](#171-linux-process-scheduling--multitasking--recap)
- [17.2 Viewing and Setting Nice Values — Worked Examples](#172-viewing-and-setting-nice-values--worked-examples)
- [17.3 Introducing `tuned`](#173-introducing-tuned)
- [17.4 Static vs Dynamic Tuning](#174-static-vs-dynamic-tuning)
- [17.5 Installing and Enabling `tuned`](#175-installing-and-enabling-tuned)
- [17.6 Tuning Profile Categories](#176-tuning-profile-categories)
- [17.7 Built-in Tuning Profiles — RHEL 9](#177-built-in-tuning-profiles--rhel-9)
- [17.8 Managing Profiles with `tuned-adm`](#178-managing-profiles-with-tuned-adm)
- [17.9 Worked Terminal Examples — `tuned-adm`](#179-worked-terminal-examples--tuned-adm)
- [17.10 Installing Extra Profiles from a Repository](#1710-installing-extra-profiles-from-a-repository)
- [17.11 Exploring `/usr/lib/tuned/` — Profile Files on Disk](#1711-exploring-usrlibtuned--profile-files-on-disk)
- [17.12 `tuned-main.conf` — Global Daemon Configuration](#1712-tuned-mainconf--global-daemon-configuration)
- [17.13 Quick Reference](#1713-quick-reference)

---

## 17.1 Linux Process Scheduling & Multitasking — Recap

- Linux (and other OSes) run more processes than there are CPU cores by using a technique called **time-slicing**.
- The part of the Linux **kernel** that performs this switching between processes is called the **process scheduler**.
- There are exactly **40 levels of niceness** a process can have, ranging from **`-20` to `19`**.
- By default, a process **inherits** its nice level from its parent — usually **`0`**.
- **Higher** nice values = **less** priority (the process is being "nicer" to others). **Lower** (more negative) nice values = **higher** priority.
- Only **root** is allowed to set **negative** nice levels, and only root can **lower** the nice level of an already-running process.
- **Unprivileged users** may only set **positive** nice levels, and can only **raise** — never lower — the nice value of their own existing processes.

> 💡 This is the same 40-level scale (`-20`…`19`) and inheritance behaviour introduced in §8.9 — this section adds the worked command-line examples.

---

## 17.2 Viewing and Setting Nice Values — Worked Examples

### Viewing nice values

```bash
ps l                                        # shows the NI column
# — or —
ps axo user,pid,nice,command
ps axo user,pid,command,nice --sort=nice     # sort by nice value
ps axo user,pid,command,nice --sort=user      # sort by user
```

### Starting a process with `nice`

```bash
[root@lab01 ~]# nice vim text &     # Default nice offset applied by `nice` alone is 10
[1] 9182

[root@lab01 ~]# nice -n vim text &   # specify a custom nice value with -n
```

### Changing a running process's priority with `renice`

```bash
[root@lab01 ~]# renice 19 9182          # 19 is the new nice value; 9182 is the PID
[root@lab01 ~]# top                      # inside top, press "r" to renice a process interactively
```

> 💡 `ps` gives a one-time snapshot of nice values; `top` (press **`r`**) lets you renice a process **interactively**, without needing to look up its PID separately first.

---

## 17.3 Introducing `tuned`

- **System administrators** can optimize the performance of a system by adjusting various **device settings** based on a variety of use-case **workloads**.
- The **`tuned`** daemon applies tuning adjustments both **statically** and **dynamically**, using **tuning profiles** that reflect particular workload requirements.

---

## 17.4 Static vs Dynamic Tuning

### Configuring Static Tuning
- Static tuning configures **predefined kernel parameters** in profiles that `tuned` applies at runtime.
- With static tuning, kernel parameters are set for **overall performance expectations** and are **not adjusted** as activity levels change.

### Configuring Dynamic Tuning
- With dynamic tuning, the `tuned` daemon **monitors system activity** and adjusts settings depending on runtime behaviour changes.
- Dynamic tuning is **continuously adjusting** tuning to fit the current workload, starting with the initial settings declared in the chosen tuning profile.

---

## 17.5 Installing and Enabling `tuned`

```bash
[root@host ~]$ yum install tuned
[root@host ~]$ systemctl enable --now tuned
```

---

## 17.6 Tuning Profile Categories

The `tuned` application provides profiles divided into the following categories:

- **Power-saving profiles**
- **Performance-boosting profiles**

The performance-boosting profiles include profiles that focus on:

- Low latency for storage and network
- High throughput for storage and network
- Virtual machine performance
- Virtualization host performance

---

## 17.7 Built-in Tuning Profiles — RHEL 9

| Tuned Profile | Purpose |
|---|---|
| `balanced` | Ideal for systems that require a compromise between power saving and performance |
| `desktop` | Derived from the `balanced` profile. Provides faster response of interactive applications |
| `throughput-performance` | Tunes the system for maximum throughput |
| `latency-performance` | Ideal for server systems that require low latency at the expense of power consumption |
| `network-latency` | Derived from the `latency-performance` profile. Enables additional network tuning parameters to provide low network latency |
| `network-throughput` | Derived from the `throughput-performance` profile. Additional network tuning parameters are applied for maximum network throughput |
| `powersave` | Tunes the system for maximum power saving |
| `virtual-guest` | Tunes the system for maximum performance if it runs on a virtual machine |
| `virtual-host` | Tunes the system for maximum performance if it acts as a host for virtual machines |

> 💡 A few more profiles exist beyond the core set above — `accelerator-performance` (throughput tuning with disabled higher-latency STOP states), `hpc-compute` (HPC workloads), `intel-sst` (Intel Speed Select Base Frequency), `optimize-serial-console`, and `oracle` (Oracle RDBMS) — visible via `tuned-adm list` (§17.9).

---

## 17.8 Managing Profiles with `tuned-adm`

- The **`tuned-adm`** command is used to **change settings of the `tuned` daemon**.
- The `tuned-adm` command can **query current settings**, **list available profiles**, **recommend** a tuning profile for the system, **change profiles directly**, or **turn off tuning**.

### Identify the currently active profile
```bash
[root@host ~]# tuned-adm active
Current active profile: virtual-guest
```

### List all available profiles
```bash
[root@host ~]# tuned-adm list
```
- Lists **all** available tuning profiles, including both **built-in** profiles and **custom** tuning profiles created by a system administrator.

### Switch the active profile
```bash
[root@host ~]$ tuned-adm profile throughput-performance
[root@host ~]$ tuned-adm active
Current active profile: throughput-performance
```
> Use `tuned-adm profile PROFILENAME` to switch the active profile to a different one that better matches the system's current tuning requirements.

### Get a recommendation
```bash
[root@host ~]$ tuned-adm recommend
virtual-guest
```
- The `tuned-adm` command can **recommend** a tuning profile for the system. This mechanism is used to determine the **default profile** of a system after installation.

### Revert / turn off tuning
```bash
[root@host ~]$ tuned-adm off
[root@host ~]$ tuned-adm active
No current active profile.
```
- To revert the setting changes made by the current profile, either switch to another profile **or** deactivate the `tuned` daemon with **`tuned-adm off`**.

---

## 17.9 Worked Terminal Examples — `tuned-adm`

```bash
[root@server ~]# tuned-adm list
Available profiles:
- accelerator-performance  - Throughput performance based tuning with disabled higher latency STOP states
- balanced                 - General non-specialized tuned profile
- desktop                  - Optimize for the desktop use-case
- hpc-compute               - Optimize for HPC compute workloads
- intel-sst                  - Configure for Intel Speed Select Base Frequency
- latency-performance         - Optimize for deterministic performance at the cost of increased power consumption
- network-latency               - ...focused on low latency network performance
- network-throughput             - ...generally only necessary on older CPUs or 40G+ networks
- optimize-serial-console          - Optimize for serial console use.
- oracle                             - Optimize for Oracle RDBMS
- powersave                           - Optimize for low power consumption
- throughput-performance                - Broadly applicable tuning across a variety of common server workloads
- virtual-guest                           - Optimize for running inside a virtual guest
- virtual-host                              - Optimize for running KVM guests
Current active profile: virtual-guest

[root@server ~]# tuned-adm profile oracle
[root@server ~]# tuned-adm active
Current active profile: oracle

# A profile name can also be a SPACE-SEPARATED LIST of profiles, merged together:
[root@server ~]# tuned-adm profile oracle throughput-performance
[root@server ~]# tuned-adm active
Current active profile: oracle throughput-performance
```

> 💡 **Combining profiles:** `tuned-adm profile oracle throughput-performance` applies **both** profiles' settings together — this is how you layer a workload-specific profile (`oracle`) on top of a general performance profile (`throughput-performance`) instead of picking only one.

---

## 17.10 Installing Extra Profiles from a Repository

Some profiles (e.g. `oracle`) ship in a **separate package** and aren't present until installed:

```bash
[root@server ~]# dnf search profiles
...
tuned-profiles-atomic.noarch            : Additional tuned profile(s) targeted to Atomic
tuned-profiles-cpu-partitioning.noarch  : Additional tuned profile(s) optimized for CPU partitioning
tuned-profiles-mssql.noarch             : Additional tuned profile(s) for MS SQL Server
tuned-profiles-oracle.noarch            : Additional tuned profile(s) targeted to Oracle loads
tuned-profiles-postgresql.noarch        : Additional tuned profile(s) targeted to PostgreSQL server loads
tuned-profiles-spectrumscale.noarch     : Additional tuned profile(s) optimized for IBM Spectrum Scale

[root@server ~]# dnf install tuned-profiles-oracle.noarch
...
Installed:
  tuned-profiles-oracle-2.19.0-1.el9.noarch
Complete!

[root@server ~]# tuned-adm list
...
- oracle    - Optimize for Oracle RDBMS   ← now shows up in the list
```

> 💡 This mirrors the RPM/YUM pattern from §14: `dnf search` locates the package that **provides** a given feature, and `dnf install` pulls it in (with dependencies) — `tuned-adm list` only shows a profile once the RPM providing it is actually installed.

---

## 17.11 Exploring `/usr/lib/tuned/` — Profile Files on Disk

Every profile is really just a directory containing a `tuned.conf` file:

```bash
[root@server ~]# cd /usr/lib/tuned/
[root@server tuned]# ls
accelerator-performance  hpc-compute            network-throughput        recommend.d
balanced                 intel-sst               optimize-serial-console   throughput-performance
desktop                  latency-performance      oracle                    virtual-guest
functions                network-latency           powersave                virtual-host

[root@server tuned]# ls balanced
tuned.conf

[root@server tuned]# ls virtual-guest
tuned.conf

[root@server tuned]# cd desktop
[root@server desktop]# cat tuned.conf
#
# tuned configuration
#

[main]
summary=Optimize for the desktop use-case
include=balanced

[sysctl]
kernel.sched_autogroup_enabled=1
```

> 💡 Notice `include=balanced` in the `desktop` profile's `[main]` section — this is exactly how the "derived from `balanced`" relationship in the profile table (§17.7) is implemented: a profile can **include** another profile and layer its own extra settings (here, `kernel.sched_autogroup_enabled=1`) on top.

Other useful files at this level:
```bash
[root@server tuned]# cat active_profile
oracle throughput-performance

[root@server tuned]# less tuned-main.conf     # the daemon's global config — see §17.12
```

| Item | Purpose |
|---|---|
| `active_profile` | Records the currently active profile(s), read/written by `tuned-adm` |
| `bootcmdline` | Kernel command-line arguments applied by the active profile at next boot |
| `post_loaded_profile` | Tracks the profile applied after a post-boot recommendation pass |
| `profile_mode` | Records how the active profile was selected (manual / auto) |
| `recommend.d/` | Drop-in directory for custom recommendation rules |
| `tuned-main.conf` | The daemon's own global configuration file (§17.12) |
| `<profile-name>/tuned.conf` | Per-profile configuration; each installed profile gets its own directory |

---

## 17.12 `tuned-main.conf` — Global Daemon Configuration

```ini
# Global tuned configuration file.

# Whether to use daemon. Without daemon it just applies tuning. It is
# not recommended, because many functions don't work without daemon,
# e.g. there will be no D-Bus, no rollback of settings, no hotplug,
# no dynamic tuning, ...
daemon = 1

# Dynamicaly tune devices, if disabled only static tuning will be used.
dynamic_tuning = 0

# How long to sleep before checking for events (in seconds)
# higher number means lower overhead but longer response time.
sleep_interval = 1

# Update interval for dynamic tunings (in seconds).
# It must be multiply of the sleep_interval.
update_interval = 10

# Recommend functionality, if disabled "recommend" command will be not
# available in CLI, daemon will not parse recommend.conf but will return
# one hardcoded profile (by default "balanced").
recommend_command = 1

# Whether to reapply sysctl from /run/sysctl.d/, /etc/sysctl.d/ and
# /etc/sysctl.conf.  If enabled, these sysctls will be re-appliead
# after TuneD sysctls are applied, i.e. TuneD sysctls will not
# ...
```

| Directive | Meaning |
|---|---|
| `daemon` | `1` = run as a daemon (enables D-Bus, rollback, hotplug, dynamic tuning); `0` = apply tuning once and exit. **Running without the daemon is not recommended** |
| `dynamic_tuning` | `1` = enable dynamic tuning (§17.4); `0` = static tuning only |
| `sleep_interval` | Seconds to sleep between checking for events; a **higher** number = lower overhead but slower response |
| `update_interval` | Seconds between dynamic-tuning updates; must be a **multiple of `sleep_interval`** |
| `recommend_command` | `1` = the `recommend` CLI command is available and `recommend.conf` is parsed; `0` = always returns one hardcoded profile (default `balanced`) |

---

## 17.13 Quick Reference

| Task | Command |
|---|---|
| Show nice values for processes | `ps l` / `ps axo user,pid,nice,command` |
| Start a new process with a nice offset | `nice [-n VALUE] COMMAND &` |
| Change priority of a running process | `renice VALUE PID` |
| Renice interactively | `top` → press `r` |
| Install and enable `tuned` | `yum install tuned` / `systemctl enable --now tuned` |
| Show the current active profile | `tuned-adm active` |
| List all available profiles | `tuned-adm list` |
| Switch to a different profile | `tuned-adm profile PROFILENAME [PROFILENAME2 ...]` |
| Get a recommended profile | `tuned-adm recommend` |
| Turn off tuning entirely | `tuned-adm off` |
| Find a package that provides a profile | `dnf search profiles` |
| Install an extra profile package | `dnf install tuned-profiles-<name>.noarch` |
| Per-profile config file location | `/usr/lib/tuned/<profile-name>/tuned.conf` |
| Daemon's global config file | `/usr/lib/tuned/tuned-main.conf` |

> 💡 Rule of thumb: **`nice`/`renice`** operate at the level of a single **process's CPU scheduling priority**; **`tuned`** operates at the level of **whole-system kernel/device tuning** (I/O schedulers, power states, sysctls, etc.) via reusable, swappable **profiles** — the two tools solve related but different performance problems.
