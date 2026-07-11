# RHEL 9 / Linux Fundamentals — Revision Notes

---

## 1. Why Linux / Architecture

**Linux vs Unix**
| Unix | Linux |
|---|---|
| Different pricing per vendor | Freely distributed |
| Developed by commercial vendors | Open source, community-developed |
| Source code closed | Source code public |
| Slow bug-fix turnaround | Fast threat detection/fix (community driven) |

**Why learn Linux:** Free, open source, high security, high stability, customizable, easy maintenance, runs on any hardware, strong community/education support.

**Linux Architecture (layers, outside → in isn't right — inside → out):**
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
ln newfile.txt newfile-hlink.txt        # creates hard link (creates a hard link, same inode)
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
