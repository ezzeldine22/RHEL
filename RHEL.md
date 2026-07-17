# RHEL 9 / Linux Fundamentals — Revision Notes (Chapters 1–7)

---

# Table of Contents

- [RHEL 9 / Linux Fundamentals — Revision Notes](#rhel-9--linux-fundamentals--revision-notes-chapters-17)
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

- [Quick Recap — Your Own Notes (Consolidated)](#quick-recap--your-own-notes-consolidated)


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

## Quick Recap — Your Own Notes (Consolidated)

```text
• By default, when you add a new user, they're assigned to a private group
  whose only member is themselves, and given a unique UID.

• Anyone in the "wheel" group has sudo privileges (via %wheel ALL=(ALL) ALL
  in /etc/sudoers).

• userdel username     → delete the user but KEEP the home directory
• userdel -r username  → delete the user AND its home directory

• Lock a user:    usermod -L
• Unlock a user:  usermod -U

• chage → change a user's password aging parameters (-m, -M, -W, -I)

• locate    → search a prebuilt DB for any file/command in the system
• updatedb  → rebuilds/updates the database that `locate` reads from
• which vs whereis vs locate → see section 14 for the full comparison

• .bash_profile → runs once at LOGIN shell start (env vars, PATH)
• .bashrc       → runs for EVERY interactive shell (aliases, prompt, functions)
  .bash_profile usually sources .bashrc so both apply at login.
```
