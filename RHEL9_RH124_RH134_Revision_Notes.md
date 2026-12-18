# RHEL 9 — RH124 & RH134 Revision Notes (RHCSA Preparation)

> **How to read these notes**
> - **Part I** = RH124 *Red Hat System Administration I* · **Part II** = RH134 *Red Hat System Administration II* · **Appendix** = RHCSA exam tips, master cheat sheet, config-file locations.
> - Prompts: `[root@server ~]#` = run as root · `[user@host ~]$` = run as a regular user.
> - `> 💡` = tip / insight · `> ⚠️` = gotcha, common mistake or exam trap.
> - Every chapter ends with a **Quick Reference** table; most have a **Worked Example** lab flow.
> - Cross-references look like **§12.8** (chapter 12, section 8).

---

# Table of Contents

- **[Part I — RH124: Red Hat System Administration I](#part-i--rh124-red-hat-system-administration-i)**
  - [Chapter 1 — Get Started with Red Hat Enterprise Linux](#chapter-1--get-started-with-red-hat-enterprise-linux)
    - [1.1 What Is Linux? — Linux vs Unix](#11-what-is-linux--linux-vs-unix)
    - [1.2 Linux Architecture](#12-linux-architecture)
    - [1.3 Open Source & the Red Hat Ecosystem](#13-open-source--the-red-hat-ecosystem)
    - [1.4 Shell Prompt & Command Syntax](#14-shell-prompt--command-syntax)
    - [1.5 Minimum RHEL 9 Install Requirements](#15-minimum-rhel-9-install-requirements)
    - [1.6 Worked Example — Identify the System You're On](#16-worked-example--identify-the-system-youre-on)
    - [1.7 Quick Reference](#17-quick-reference)
  - [Chapter 2 — Access the Command Line](#chapter-2--access-the-command-line)
    - [2.1 Local vs Remote Access](#21-local-vs-remote-access)
    - [2.2 VMware Networking Modes (Lab VMs)](#22-vmware-networking-modes-lab-vms)
    - [2.3 Basic Commands](#23-basic-commands)
    - [2.4 Command Syntax — Right vs Wrong](#24-command-syntax--right-vs-wrong)
    - [2.5 Terminal Shortcuts](#25-terminal-shortcuts)
    - [2.6 Command History & History Expansion](#26-command-history--history-expansion)
    - [2.7 Shell Expansions — Brace, Tilde, Variable, Command Substitution & Quoting](#27-shell-expansions--brace-tilde-variable-command-substitution--quoting)
    - [2.8 Aliases](#28-aliases)
    - [2.9 Worked Example — Bash Productivity Drill](#29-worked-example--bash-productivity-drill)
    - [2.10 Quick Reference](#210-quick-reference)
  - [Chapter 3 — Manage Files from the Command Line](#chapter-3--manage-files-from-the-command-line)
    - [3.1 Linux Filesystem Hierarchy](#31-linux-filesystem-hierarchy)
    - [3.2 File Types in Linux](#32-file-types-in-linux)
    - [3.3 File Naming Rules](#33-file-naming-rules)
    - [3.4 Navigation](#34-navigation)
    - [3.5 Listing Files — `ls`](#35-listing-files--ls)
    - [3.6 Creating, Copying, Moving, Removing](#36-creating-copying-moving-removing)
    - [3.7 Links & Inodes](#37-links--inodes)
    - [3.8 Pattern Matching (Globbing)](#38-pattern-matching-globbing)
    - [3.9 Worked Example — Organize a Project Directory](#39-worked-example--organize-a-project-directory)
    - [3.10 File Location Cheatsheet](#310-file-location-cheatsheet)
    - [3.11 Quick Reference](#311-quick-reference)
  - [Chapter 4 — Get Help in Red Hat Enterprise Linux](#chapter-4--get-help-in-red-hat-enterprise-linux)
    - [4.1 Manual Pages (`man`)](#41-manual-pages-man)
    - [4.2 Other Help Tools — `--help`, `which`, `whereis`, `locate`](#42-other-help-tools----help-which-whereis-locate)
    - [4.3 Documentation](#43-documentation)
    - [4.4 Worked Example — "Which file sets the default UID range, and what is its syntax?"](#44-worked-example--which-file-sets-the-default-uid-range-and-what-is-its-syntax)
    - [4.5 Quick Reference](#45-quick-reference)
  - [Chapter 5 — Create, View, and Edit Text Files](#chapter-5--create-view-and-edit-text-files)
    - [5.1 Redirection & Piping](#51-redirection--piping)
    - [5.2 Regular Expressions & `grep`](#52-regular-expressions--grep)
    - [5.3 `cut` and `tr`](#53-cut-and-tr)
    - [5.4 Vim Editor](#54-vim-editor)
    - [5.5 Shell Variables & the Environment](#55-shell-variables--the-environment)
    - [5.6 Worked Example — Build a Report from the Shell](#56-worked-example--build-a-report-from-the-shell)
    - [5.7 Quick Reference](#57-quick-reference)
  - [Chapter 6 — Manage Local Users and Groups](#chapter-6--manage-local-users-and-groups)
    - [6.1 What is a User?](#61-what-is-a-user)
    - [6.2 `/etc/passwd` — Local User Database](#62-etcpasswd--local-user-database)
    - [6.3 What is a Group?](#63-what-is-a-group)
    - [6.4 Gaining Superuser Access — `su` vs `sudo`](#64-gaining-superuser-access--su-vs-sudo)
    - [6.5 Creating, Modifying & Deleting Local Users](#65-creating-modifying--deleting-local-users)
    - [6.6 Creating, Modifying & Deleting Groups](#66-creating-modifying--deleting-groups)
    - [6.7 Managing User Passwords — `/etc/shadow`](#67-managing-user-passwords--etcshadow)
    - [6.8 Restricting Access](#68-restricting-access)
    - [6.9 Worked Example — Create a Team with sudo Rights and Password Policy](#69-worked-example--create-a-team-with-sudo-rights-and-password-policy)
    - [6.10 Quick Reference](#610-quick-reference)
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
    - [7.10 Worked Example — Shared Group Directory (setgid + sticky)](#710-worked-example--shared-group-directory-setgid--sticky)
    - [7.11 Quick Reference](#711-quick-reference)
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
    - [8.10 Load Average & `uptime`](#810-load-average--uptime)
    - [8.11 Worked Example — Find and Tame a CPU Hog](#811-worked-example--find-and-tame-a-cpu-hog)
    - [8.12 Quick Reference](#812-quick-reference)
  - [Chapter 9 — Managing Services with `systemd`](#chapter-9--managing-services-with-systemd)
    - [9.1 Introduction to systemd](#91-introduction-to-systemd)
    - [9.2 Listing Service Units](#92-listing-service-units)
    - [9.3 Viewing Service States — `systemctl status`](#93-viewing-service-states--systemctl-status)
    - [9.4 Verifying Specific States](#94-verifying-specific-states)
    - [9.5 Controlling System Services](#95-controlling-system-services)
    - [9.6 Listing Unit Dependencies](#96-listing-unit-dependencies)
    - [9.7 Masking and Unmasking Services](#97-masking-and-unmasking-services)
    - [9.8 Enabling Services to Start or Stop at Boot](#98-enabling-services-to-start-or-stop-at-boot)
    - [9.9 Unit Types, Unit Files & More `systemctl`](#99-unit-types-unit-files--more-systemctl)
    - [9.10 Worked Example — Make a Service Run Now and After Reboot](#910-worked-example--make-a-service-run-now-and-after-reboot)
    - [9.11 Quick Reference: Summary of `systemctl` Commands](#911-quick-reference-summary-of-systemctl-commands)
  - [Chapter 10 — OpenSSH & Secure Remote Access](#chapter-10--openssh--secure-remote-access)
    - [10.1 What is OpenSSH?](#101-what-is-openssh)
    - [10.2 Secure Shell Examples](#102-secure-shell-examples)
    - [10.3 SSH Key-Based Authentication](#103-ssh-key-based-authentication)
    - [10.4 Sharing the Public Key — `ssh-copy-id`](#104-sharing-the-public-key--ssh-copy-id)
    - [10.5 `/etc/ssh/` Directory Contents](#105-etcssh-directory-contents)
    - [10.6 Customizing the OpenSSH Service Configuration](#106-customizing-the-openssh-service-configuration)
    - [10.7 Passphrase-Protected Keys — `ssh-agent` & `ssh-add`](#107-passphrase-protected-keys--ssh-agent--ssh-add)
    - [10.8 Client Configuration — `~/.ssh/config` and `ssh -o`](#108-client-configuration--sshconfig-and-ssh--o)
    - [10.9 Host Keys, `known_hosts` & Permission Troubleshooting](#109-host-keys-known_hosts--permission-troubleshooting)
    - [10.10 Worked Example — Key-Only Login, No Root Over SSH](#1010-worked-example--key-only-login-no-root-over-ssh)
    - [10.11 Quick Reference](#1011-quick-reference)
  - [Chapter 11 — System Logging & Time Management](#chapter-11--system-logging--time-management)
    - [11.1 System Logging Overview](#111-system-logging-overview)
    - [11.2 Selected System Log Files](#112-selected-system-log-files)
    - [11.3 Overview of Syslog Priorities](#113-overview-of-syslog-priorities)
    - [11.4 Reviewing Syslog Files — `rsyslog`](#114-reviewing-syslog-files--rsyslog)
    - [11.5 Log Rotation — `logrotate`](#115-log-rotation--logrotate)
    - [11.6 Reviewing the systemd Journal — `journalctl`](#116-reviewing-the-systemd-journal--journalctl)
    - [11.7 Making the Journal Persistent](#117-making-the-journal-persistent)
    - [11.8 Maintaining Accurate Time — `timedatectl`](#118-maintaining-accurate-time--timedatectl)
    - [11.9 Network Time with `chronyd`](#119-network-time-with-chronyd)
    - [11.10 Worked Example — Persistent Journal, Time Zone and NTP](#1110-worked-example--persistent-journal-time-zone-and-ntp)
    - [11.11 Quick Reference: Logging & Time Commands](#1111-quick-reference-logging--time-commands)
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
    - [12.13 Worked Example — Static IPv4 Profile, DNS and Hostname](#1213-worked-example--static-ipv4-profile-dns-and-hostname)
    - [12.14 Quiz — Describe Networking Concepts (with Answers)](#1214-quiz--describe-networking-concepts-with-answers)
    - [12.15 Quick Reference: Networking Commands](#1215-quick-reference-networking-commands)
  - [Chapter 13 — Manage Compressed Tar Archives & Secure File Transfer](#chapter-13--manage-compressed-tar-archives--secure-file-transfer)
    - [13.1 Managing Compressed TAR Archives](#131-managing-compressed-tar-archives)
    - [13.2 Creating a Compressed Archive](#132-creating-a-compressed-archive)
    - [13.3 Compress and Extract Files Using `gzip`, `bzip2`, and `xz` Independently](#133-compress-and-extract-files-using-gzip-bzip2-and-xz-independently)
    - [13.4 Transferring Files Using Secure Copy — `scp`](#134-transferring-files-using-secure-copy--scp)
    - [13.5 Transferring Files Using the Secure File Transfer Program — `sftp`](#135-transferring-files-using-the-secure-file-transfer-program--sftp)
    - [13.6 Synchronizing Files Efficiently — `rsync`](#136-synchronizing-files-efficiently--rsync)
    - [13.7 Worked Example — Back Up `/etc`, Ship It, Restore One File](#137-worked-example--back-up-etc-ship-it-restore-one-file)
    - [13.8 Quick Reference](#138-quick-reference)
  - [Chapter 14 — Installing and Managing Software Packages (RPM & YUM/DNF)](#chapter-14--installing-and-managing-software-packages-rpm--yumdnf)
    - [14.1 Explaining and Investigating RPM Software Packages](#141-explaining-and-investigating-rpm-software-packages)
    - [14.2 Examining RPM Packages — the `rpm` Query Commands](#142-examining-rpm-packages--the-rpm-query-commands)
    - [14.3 Installing RPM Packages with the `rpm` Command](#143-installing-rpm-packages-with-the-rpm-command)
    - [14.4 What Are YUM Repositories?](#144-what-are-yum-repositories)
    - [14.5 Finding Software with YUM](#145-finding-software-with-yum)
    - [14.6 Getting Package Details, Locating Providers, and Installing with YUM](#146-getting-package-details-locating-providers-and-installing-with-yum)
    - [14.7 Updating, Removing, and Summarizing Software Packages with YUM](#147-updating-removing-and-summarizing-software-packages-with-yum)
    - [14.8 Package Groups — `dnf group`](#148-package-groups--dnf-group)
    - [14.9 Modules & Application Streams — `dnf module`](#149-modules--application-streams--dnf-module)
    - [14.10 Transaction History — `dnf history`](#1410-transaction-history--dnf-history)
    - [14.11 Configuring Repositories, GPG Keys & Subscriptions](#1411-configuring-repositories-gpg-keys--subscriptions)
    - [14.12 Worked Example — Configure Repos and Install from a Module](#1412-worked-example--configure-repos-and-install-from-a-module)
    - [14.13 Quick Reference: Summary of RPM Query Commands](#1413-quick-reference-summary-of-rpm-query-commands)
    - [14.14 Quick Reference: Summary of YUM/DNF Commands](#1414-quick-reference-summary-of-yumdnf-commands)
  - [Chapter 15 — Access Linux File Systems: Examining, Mounting & Locating Files](#chapter-15--access-linux-file-systems-examining-mounting--locating-files)
    - [15.1 Examining File Systems (`df`, `du`)](#151-examining-file-systems-df-du)
    - [15.2 Identifying Block Devices (`lsblk`, `blkid`)](#152-identifying-block-devices-lsblk-blkid)
    - [15.3 Mounting and Unmounting File Systems (`mount`, `umount`, `lsof`)](#153-mounting-and-unmounting-file-systems-mount-umount-lsof)
    - [15.4 Locating Files with `locate` and `updatedb`](#154-locating-files-with-locate-and-updatedb)
    - [15.5 Searching for Files in Real Time with `find`](#155-searching-for-files-in-real-time-with-find)
    - [15.6 Acting on Results — `find -exec` vs `xargs`](#156-acting-on-results--find--exec-vs-xargs)
    - [15.7 Worked Example — Classic RHCSA "Find and Copy" Task](#157-worked-example--classic-rhcsa-find-and-copy-task)
    - [15.8 Quick Reference: File System & Search Commands](#158-quick-reference-file-system--search-commands)
  - [Chapter 16 — Analyze Servers and Get Support](#chapter-16--analyze-servers-and-get-support)
    - [16.1 The Cockpit Web Console](#161-the-cockpit-web-console)
    - [16.2 Getting Help from Red Hat — the Customer Portal](#162-getting-help-from-red-hat--the-customer-portal)
    - [16.3 Collecting Diagnostics — `sos report`](#163-collecting-diagnostics--sos-report)
    - [16.4 Red Hat Insights](#164-red-hat-insights)
    - [16.5 Worked Example — Enable Remote Management and Produce a Diagnostic Bundle](#165-worked-example--enable-remote-management-and-produce-a-diagnostic-bundle)
    - [16.6 Quick Reference](#166-quick-reference)
- **[Part II — RH134: Red Hat System Administration II](#part-ii--rh134-red-hat-system-administration-ii)**
  - [Chapter 17 — Improve Command-Line Productivity: Bash Scripts, Loops & Conditionals](#chapter-17--improve-command-line-productivity-bash-scripts-loops--conditionals)
    - [17.1 Writing and Running Bash Scripts](#171-writing-and-running-bash-scripts)
    - [17.2 Variables, Positional Parameters & Exit Codes](#172-variables-positional-parameters--exit-codes)
    - [17.3 Testing Conditions — `test`, ` `, ` `](#173-testing-conditions--test----)
    - [17.4 Conditionals — `if` / `elif` / `else` and `case`](#174-conditionals--if--elif--else-and-case)
    - [17.5 Loops — `for`, `while`, `until`](#175-loops--for-while-until)
    - [17.6 Command Chaining — `&&`, `||`, `;`](#176-command-chaining----)
    - [17.7 Regular Expressions in Scripts](#177-regular-expressions-in-scripts)
    - [17.8 Worked Example — Bulk User Creation Script](#178-worked-example--bulk-user-creation-script)
    - [17.9 Quick Reference](#179-quick-reference)
  - [Chapter 18 — Schedule Future Tasks: `at`, `cron`, `anacron`, systemd Timers & `systemd-tmpfiles`](#chapter-18--schedule-future-tasks-at-cron-anacron-systemd-timers--systemd-tmpfiles)
    - [18.1 Scheduling One-Time Tasks with the `at` Command](#181-scheduling-one-time-tasks-with-the-at-command)
    - [18.2 Inspecting and Managing Deferred User Jobs](#182-inspecting-and-managing-deferred-user-jobs)
    - [18.3 Creating an `at` Task](#183-creating-an-at-task)
    - [18.4 `at` — Worked Terminal Examples](#184-at--worked-terminal-examples)
    - [18.5 `at` Job Important Files](#185-at-job-important-files)
    - [18.6 Describing Recurring User Jobs](#186-describing-recurring-user-jobs)
    - [18.7 Create `crontab` — Syntax Reference](#187-create-crontab--syntax-reference)
    - [18.8 Scheduling User Jobs — `crontab` Options Summary](#188-scheduling-user-jobs--crontab-options-summary)
    - [18.9 Example Recurring User Jobs](#189-example-recurring-user-jobs)
    - [18.10 Comparison: `at` vs `cron`](#1810-comparison-at-vs-cron)
    - [18.11 Crontab Examples — Common Recurring Patterns](#1811-crontab-examples--common-recurring-patterns)
    - [18.12 `crontab -e` — Practical Walkthrough](#1812-crontab--e--practical-walkthrough)
    - [18.13 Cron Job Important Files](#1813-cron-job-important-files)
    - [18.14 Managing Temporary Files — `systemd-tmpfiles`](#1814-managing-temporary-files--systemd-tmpfiles)
    - [18.15 Cleaning Temporary Files Manually](#1815-cleaning-temporary-files-manually)
    - [18.16 Configuration File Precedence](#1816-configuration-file-precedence)
    - [18.17 Worked Example — Overriding `systemd-tmpfiles-clean.timer` Safely](#1817-worked-example--overriding-systemd-tmpfiles-cleantimer-safely)
    - [18.18 Summary: `cron`/`anacron`/`systemd-tmpfiles` Files & Commands](#1818-summary-cronanacronsystemd-tmpfiles-files--commands)
    - [18.19 Worked Example — Editing the Timer & Reloading `systemd`](#1819-worked-example--editing-the-timer--reloading-systemd)
    - [18.20 Exploring the `tmpfiles.d` Configuration Directories](#1820-exploring-the-tmpfilesd-configuration-directories)
    - [18.21 Creating a Custom `tmpfiles.d` Override](#1821-creating-a-custom-tmpfilesd-override)
    - [18.22 Applying the Rule — `systemd-tmpfiles --create`](#1822-applying-the-rule--systemd-tmpfiles---create)
    - [18.23 Testing the Cleanup Behavior — `systemd-tmpfiles --clean`](#1823-testing-the-cleanup-behavior--systemd-tmpfiles---clean)
    - [18.24 `systemd-tmpfiles` Workflow Summary](#1824-systemd-tmpfiles-workflow-summary)
    - [18.25 Scheduling with systemd Timers — `OnCalendar` & User Timers](#1825-scheduling-with-systemd-timers--oncalendar--user-timers)
    - [18.26 Worked Example — Replace a cron Job with a Timer](#1826-worked-example--replace-a-cron-job-with-a-timer)
    - [18.27 Quick Reference — Schedule Future Tasks](#1827-quick-reference--schedule-future-tasks)
  - [Chapter 19 — Tune System Performance: Process Priority & the `tuned` Daemon](#chapter-19--tune-system-performance-process-priority--the-tuned-daemon)
    - [19.1 Process Scheduling & `nice`/`renice` — see §8.9](#191-process-scheduling--nicerenice--see-89)
    - [19.2 Introducing `tuned`](#192-introducing-tuned)
    - [19.3 Static vs Dynamic Tuning](#193-static-vs-dynamic-tuning)
    - [19.4 Installing and Enabling `tuned`](#194-installing-and-enabling-tuned)
    - [19.5 Tuning Profile Categories](#195-tuning-profile-categories)
    - [19.6 Built-in Tuning Profiles — RHEL 9](#196-built-in-tuning-profiles--rhel-9)
    - [19.7 Managing Profiles with `tuned-adm`](#197-managing-profiles-with-tuned-adm)
    - [19.8 Worked Terminal Examples — `tuned-adm`](#198-worked-terminal-examples--tuned-adm)
    - [19.9 Installing Extra Profiles from a Repository](#199-installing-extra-profiles-from-a-repository)
    - [19.10 Exploring `/usr/lib/tuned/` — Profile Files on Disk](#1910-exploring-usrlibtuned--profile-files-on-disk)
    - [19.11 `/etc/tuned/tuned-main.conf` — Global Daemon Configuration](#1911-etctunedtuned-mainconf--global-daemon-configuration)
    - [19.12 Custom Tuning Profiles in `/etc/tuned/`](#1912-custom-tuning-profiles-in-etctuned)
    - [19.13 Kernel Tunables & Modules — `/proc`, `sysctl`, `modprobe`](#1913-kernel-tunables--modules--proc-sysctl-modprobe)
    - [19.14 Quick Reference](#1914-quick-reference)
  - [Chapter 20 — Control Access to Files with ACLs](#chapter-20--control-access-to-files-with-acls)
    - [20.1 What ACLs Add to Standard Permissions](#201-what-acls-add-to-standard-permissions)
    - [20.2 Viewing ACLs — `getfacl`](#202-viewing-acls--getfacl)
    - [20.3 The ACL Mask & Effective Rights](#203-the-acl-mask--effective-rights)
    - [20.4 Changing ACLs — `setfacl`](#204-changing-acls--setfacl)
    - [20.5 Default ACLs on Directories](#205-default-acls-on-directories)
    - [20.6 Worked Example — Shared Directory with Per-User Exceptions](#206-worked-example--shared-directory-with-per-user-exceptions)
    - [20.7 Quick Reference](#207-quick-reference)
  - [Chapter 21 — Manage SELinux Security](#chapter-21--manage-selinux-security)
    - [21.1 SELinux Concepts](#211-selinux-concepts)
    - [21.2 SELinux Modes — `getenforce`, `setenforce`, `/etc/selinux/config`](#212-selinux-modes--getenforce-setenforce-etcselinuxconfig)
    - [21.3 SELinux Contexts — `ls -Z`, `ps -Z`, `id -Z`](#213-selinux-contexts--ls--z-ps--z-id--z)
    - [21.4 How New Files Get Their Context — and the `mv` vs `cp` Trap](#214-how-new-files-get-their-context--and-the-mv-vs-cp-trap)
    - [21.5 Changing File Contexts — `chcon` vs `semanage fcontext` + `restorecon`](#215-changing-file-contexts--chcon-vs-semanage-fcontext--restorecon)
    - [21.6 SELinux Booleans — `getsebool`, `setsebool -P`](#216-selinux-booleans--getsebool-setsebool--p)
    - [21.7 Port Labels — `semanage port`](#217-port-labels--semanage-port)
    - [21.8 Troubleshooting SELinux — AVCs, `ausearch`, `sealert`](#218-troubleshooting-selinux--avcs-ausearch-sealert)
    - [21.9 Worked Example — Apache Serving `/web` on Port 82](#219-worked-example--apache-serving-web-on-port-82)
    - [21.10 Quick Reference](#2110-quick-reference)
  - [Chapter 22 — Manage Basic Storage: Partitions, File Systems, fstab & Swap](#chapter-22--manage-basic-storage-partitions-file-systems-fstab--swap)
    - [22.1 Partitioning Schemes — MBR vs GPT](#221-partitioning-schemes--mbr-vs-gpt)
    - [22.2 Partitioning with `parted`](#222-partitioning-with-parted)
    - [22.3 Creating File Systems — `mkfs`](#223-creating-file-systems--mkfs)
    - [22.4 Persistent Mounts — `/etc/fstab`](#224-persistent-mounts--etcfstab)
    - [22.5 Swap Space](#225-swap-space)
    - [22.6 Worked Example — New Disk: Data Partition + Swap, Persistent](#226-worked-example--new-disk-data-partition--swap-persistent)
    - [22.7 Quick Reference](#227-quick-reference)
  - [Chapter 23 — Manage the Storage Stack: LVM, Stratis & VDO](#chapter-23--manage-the-storage-stack-lvm-stratis--vdo)
    - [23.1 The RHEL Storage Stack](#231-the-rhel-storage-stack)
    - [23.2 LVM Concepts](#232-lvm-concepts)
    - [23.3 Building LVM Storage — PV → VG → LV → FS](#233-building-lvm-storage--pv--vg--lv--fs)
    - [23.4 Extending — VG, LV and the Filesystem](#234-extending--vg-lv-and-the-filesystem)
    - [23.5 Reducing & Removing LVM Storage](#235-reducing--removing-lvm-storage)
    - [23.6 Stratis — Pooled, Thin-Provisioned Local Storage](#236-stratis--pooled-thin-provisioned-local-storage)
    - [23.7 VDO — Deduplication & Compression (via LVM in RHEL 9)](#237-vdo--deduplication--compression-via-lvm-in-rhel-9)
    - [23.8 Worked Example — LVM Exam Flow](#238-worked-example--lvm-exam-flow)
    - [23.9 Quick Reference](#239-quick-reference)
  - [Chapter 24 — Access Network-Attached Storage: NFS & the Automounter](#chapter-24--access-network-attached-storage-nfs--the-automounter)
    - [24.1 NFS Concepts](#241-nfs-concepts)
    - [24.2 Discovering Exports](#242-discovering-exports)
    - [24.3 Mounting NFS Manually](#243-mounting-nfs-manually)
    - [24.4 Persistent NFS Mounts — `/etc/fstab`](#244-persistent-nfs-mounts--etcfstab)
    - [24.5 The Automounter — `autofs`](#245-the-automounter--autofs)
    - [24.6 Worked Example — Automount Remote Home Directories](#246-worked-example--automount-remote-home-directories)
    - [24.7 Quick Reference](#247-quick-reference)
  - [Chapter 25 — Control the Boot Process](#chapter-25--control-the-boot-process)
    - [25.1 The RHEL 9 Boot Sequence](#251-the-rhel-9-boot-sequence)
    - [25.2 systemd Targets](#252-systemd-targets)
    - [25.3 Resetting the Root Password — `rd.break`](#253-resetting-the-root-password--rdbreak)
    - [25.4 Rescue & Emergency Targets](#254-rescue--emergency-targets)
    - [25.5 Repairing a Broken `/etc/fstab`](#255-repairing-a-broken-etcfstab)
    - [25.6 GRUB2 Configuration — `/etc/default/grub`, `grub2-mkconfig`, `grubby`](#256-grub2-configuration--etcdefaultgrub-grub2-mkconfig-grubby)
    - [25.7 Worked Example — Lost Root Password + Default Target](#257-worked-example--lost-root-password--default-target)
    - [25.8 Quick Reference](#258-quick-reference)
  - [Chapter 26 — Manage Network Security: firewalld & SELinux Port Labels](#chapter-26--manage-network-security-firewalld--selinux-port-labels)
    - [26.1 firewalld Concepts](#261-firewalld-concepts)
    - [26.2 Runtime vs Permanent Configuration](#262-runtime-vs-permanent-configuration)
    - [26.3 `firewall-cmd` Essentials](#263-firewall-cmd-essentials)
    - [26.4 Rich Rules — Basics](#264-rich-rules--basics)
    - [26.5 SELinux Port Labeling for Non-Standard Ports](#265-selinux-port-labeling-for-non-standard-ports)
    - [26.6 Worked Example — Web Server on Port 8080, Admin Access from One Subnet](#266-worked-example--web-server-on-port-8080-admin-access-from-one-subnet)
    - [26.7 Quick Reference](#267-quick-reference)
  - [Chapter 27 — Install Red Hat Enterprise Linux: Anaconda, Kickstart & Virtual Machines](#chapter-27--install-red-hat-enterprise-linux-anaconda-kickstart--virtual-machines)
    - [27.1 Installation Media](#271-installation-media)
    - [27.2 Manual Installation with Anaconda](#272-manual-installation-with-anaconda)
    - [27.3 Kickstart — Automated Installation](#273-kickstart--automated-installation)
    - [27.4 Virtualization with KVM — Overview](#274-virtualization-with-kvm--overview)
    - [27.5 Worked Example — Kickstart from an Existing Install](#275-worked-example--kickstart-from-an-existing-install)
    - [27.6 Quick Reference](#276-quick-reference)
  - [Chapter 28 — Run Containers with Podman](#chapter-28--run-containers-with-podman)
    - [28.1 Container Concepts](#281-container-concepts)
    - [28.2 Registries & Authentication — `registries.conf`](#282-registries--authentication--registriesconf)
    - [28.3 Finding & Inspecting Images — `podman search`, `skopeo inspect`](#283-finding--inspecting-images--podman-search-skopeo-inspect)
    - [28.4 Running & Managing Containers](#284-running--managing-containers)
    - [28.5 Environment Variables](#285-environment-variables)
    - [28.6 Persistent Storage — Volume Mounts & SELinux `:Z`](#286-persistent-storage--volume-mounts--selinux-z)
    - [28.7 Rootless Containers as systemd User Services](#287-rootless-containers-as-systemd-user-services)
    - [28.8 Worked Example — Persistent Rootless Web Container that Survives Reboot](#288-worked-example--persistent-rootless-web-container-that-survives-reboot)
    - [28.9 Quick Reference](#289-quick-reference)
- **[Part III — Appendix](#part-iii--appendix)**
  - [Appendix A — RHCSA Exam Tips](#appendix-a--rhcsa-exam-tips)
    - [A.1 About the Exam](#a1-about-the-exam)
    - [A.2 Things That Must Survive a Reboot](#a2-things-that-must-survive-a-reboot)
    - [A.3 The Root Password Reset Flow (memorize)](#a3-the-root-password-reset-flow-memorize)
    - [A.4 How to Check Your Own Work](#a4-how-to-check-your-own-work)
    - [A.5 Exam Strategy](#a5-exam-strategy)
    - [A.6 Time-Saving `man` Pages & Docs](#a6-time-saving-man-pages--docs)
    - [A.7 Quick Reference](#a7-quick-reference)
  - [Appendix B — Master Cheat Sheet](#appendix-b--master-cheat-sheet)
    - [B.1 Files & Text](#b1-files--text)
    - [B.2 Users & Groups](#b2-users--groups)
    - [B.3 Permissions & ACLs](#b3-permissions--acls)
    - [B.4 Processes & Performance](#b4-processes--performance)
    - [B.5 Services, Boot & Scheduling](#b5-services-boot--scheduling)
    - [B.6 Logs & Time](#b6-logs--time)
    - [B.7 Network](#b7-network)
    - [B.8 Storage](#b8-storage)
    - [B.9 SELinux](#b9-selinux)
    - [B.10 Firewall](#b10-firewall)
    - [B.11 Packages](#b11-packages)
    - [B.12 Containers](#b12-containers)
  - [Appendix C — Where's That Config File?](#appendix-c--wheres-that-config-file)
    - [C.1 System & Users](#c1-system--users)
    - [C.2 Services, Boot & Kernel](#c2-services-boot--kernel)
    - [C.3 Logging & Time](#c3-logging--time)
    - [C.4 Network & Remote Access](#c4-network--remote-access)
    - [C.5 Storage](#c5-storage)
    - [C.6 Packages, Scheduling, Temp Files & Containers](#c6-packages-scheduling-temp-files--containers)
  - [Appendix D — Corrections Made to the Original Notes](#appendix-d--corrections-made-to-the-original-notes)
    - [D.1 Structure](#d1-structure)
    - [D.2 Technical Errors](#d2-technical-errors)
  - [Appendix E — RH124 & RH134 Objectives Checklist](#appendix-e--rh124--rh134-objectives-checklist)
    - [E.1 RH124 — Red Hat System Administration I (RHEL 9)](#e1-rh124--red-hat-system-administration-i-rhel-9)
    - [E.2 RH134 — Red Hat System Administration II (RHEL 9)](#e2-rh134--red-hat-system-administration-ii-rhel-9)
    - [E.3 Appendix](#e3-appendix)

---
---

# Part I — RH124: Red Hat System Administration I

# Chapter 1 — Get Started with Red Hat Enterprise Linux

## 1.1 What Is Linux? — Linux vs Unix

**Linux vs Unix**
| Unix | Linux |
|---|---|
| Different pricing per vendor | Freely distributed |
| Developed by commercial vendors | Open source, community-developed |
| Source code closed | Source code public |
| Slow bug-fix turnaround | Fast threat detection/fix (community driven) |

**Why learn Linux:** Free, open source, high security, high stability, customizable, easy maintenance, runs on any hardware, strong community/education support.

## 1.2 Linux Architecture

**Linux Architecture (layers, inside → out):**
```
Hardware → Kernel → Shell → Applications
```
- **Kernel**: manages Process, Memory, Filesystem, Drivers, Network, Security
- **Shell**: command interpreter between kernel and user (bash, zsh, sh, fish)
- **Applications**: vim, nginx, docker, ls, cat...
- **Hardware**: CPU, RAM, Disk, NIC, Keyboard, terminals, printers, disks

## 1.3 Open Source & the Red Hat Ecosystem

**Open source** = the source code can be used, studied, changed and redistributed by anyone, under the terms of its license.

| License family | Examples | Key idea |
|---|---|---|
| **Copyleft** | GPL, LGPL | Changed versions you distribute must stay under the same license (source must stay open) |
| **Permissive** | MIT, BSD, Apache 2.0 | You can reuse the code (even in closed products) as long as you keep the notice |

**Where RHEL comes from:**
```
Fedora  ───►  CentOS Stream  ───►  RHEL
(fast, upstream,      (preview of the NEXT       (stable, supported,
 community)            RHEL minor release)         10-year lifecycle)
```

| Distribution | Role |
|---|---|
| **Fedora** | Community distro, new features land here first (~6-month releases) |
| **CentOS Stream** | Continuous-delivery distro that sits just **upstream** of RHEL; what becomes the next RHEL minor release |
| **RHEL** | Enterprise distro with a subscription: support, certified hardware/software, security errata, long lifecycle |
| **RHEL for Edge / Cloud images / UBI** | Variants and container base images built from RHEL |

- A **Red Hat Developer subscription** (free, individual) gives you RHEL for labs/learning. Register a system with `subscription-manager register` (see §14.11).
- RHEL 9 major release = **"Plow"**; minor releases (9.0, 9.1, …) come out roughly every 6 months.

> 💡 RHEL 9 requires an **x86-64-v2** capable CPU on Intel/AMD (very old CPUs and some odd VM CPU models won't boot the installer). Other architectures: `aarch64`, `ppc64le`, `s390x`.

---

## 1.4 Shell Prompt & Command Syntax

**Shell prompt symbols**
- `$` → regular user
- `#` → admin/root

**Command syntax:** `command option(s) argument(s)`

## 1.5 Minimum RHEL 9 Install Requirements

**Minimum RHEL 9 install requirements**
- 2 GB+ RAM, dual/quad-core CPU
- 20 GB+ disk
- Working network connection + installation media
- Partitioning guide: 10 GB `/` (root), 1 GB swap, 4 GB `/home`, 512 MB `/boot`

> ⚠️ The partitioning guide above is a **lab convention**, not a Red Hat requirement. Red Hat's documented minimums for RHEL 9 are about **1.5 GB RAM** for a local media install (more for network installs) and **10 GB disk** (20 GB recommended). On RHEL 9, the installer's automatic layout puts `/` and `/home` on LVM and `/boot` on a 1 GiB XFS partition.

---

## 1.6 Worked Example — Identify the System You're On

```bash
[root@server ~]# cat /etc/redhat-release            # distro + version
Red Hat Enterprise Linux release 9.4 (Plow)
[root@server ~]# cat /etc/os-release | head -3      # machine-readable version info
NAME="Red Hat Enterprise Linux"
VERSION="9.4 (Plow)"
ID="rhel"
[root@server ~]# uname -r                           # running kernel
5.14.0-427.13.1.el9_4.x86_64
[root@server ~]# hostnamectl | grep -E 'Operating|Kernel|Architecture'
  Operating System: Red Hat Enterprise Linux 9.4 (Plow)
            Kernel: Linux 5.14.0-427.13.1.el9_4.x86_64
      Architecture: x86-64
[root@server ~]# subscription-manager status         # registered? (needs root)
+-------------------------------------------+
   System Status Details
+-------------------------------------------+
Overall Status: Registered
```

---

## 1.7 Quick Reference

| Item | Meaning / Command |
|---|---|
| Fedora → CentOS Stream → RHEL | Upstream → next-minor preview → enterprise product |
| `$` / `#` prompt | Regular user / root |
| `command option(s) argument(s)` | General command syntax |
| `cat /etc/redhat-release` | Show RHEL release |
| `cat /etc/os-release` | Machine-readable OS info |
| `uname -r` / `uname -a` | Kernel release / all kernel + arch info |
| `hostnamectl` | Hostname, OS, kernel, architecture summary |
| `subscription-manager status` | Show subscription/registration state |

---
---

# Chapter 2 — Access the Command Line

## 2.1 Local vs Remote Access

- **Local**: physical terminal
- **Remote**: SSH via a client like MobaXterm → `ssh user@ip_address`

**Graphical vs text console on RHEL 9**
- **GNOME** (on **Wayland** by default) is the desktop on Server-with-GUI/Workstation installs. Press the **Super** key (or click **Activities**) to open the overview, then type to search apps (e.g. "Terminal").
- **Virtual consoles**: `Ctrl+Alt+F1` … `Ctrl+Alt+F6`. On RHEL 9 the graphical login usually runs on the first console, the rest are text logins.
- **Exit a shell**: `exit` or `Ctrl+D`.

## 2.2 VMware Networking Modes (Lab VMs)

**VMware networking modes**
| Mode | Internet Access | Notes |
|---|---|---|
| Bridge | Yes | VM shares host's LAN subnet directly |
| NAT | Yes | VM behind virtual NAT switch + DHCP |
| Host-Only | No | Isolated virtual network only |

---

## 2.3 Basic Commands

| Command | Purpose |
|---|---|
| `ip addr` / `ip -br addr` | show IP addresses — **`ifconfig` is deprecated** on RHEL 9 (`net-tools` is not installed by default); see §12.8 |
| `passwd` | change password |
| `date` | show current date/time; `date +%R` (HH:MM), `date +%x` (date in the locale's format, e.g. `12/17/2026` for en_US), `date +%F` (YYYY-MM-DD) |
| `cat file` | display entire file content |
| `less file` | display one page at a time (space = next page) |
| `head -n N file` | show first N lines |
| `tail -n N file` | show last N lines |
| `echo` | display a string |
| `wc file` | count lines, words, characters (`-l`, `-w`, `-c`) |
| `file file` | identify a file's type by its content |
| `whoami` / `id` | who am I / my UID, GID and groups |

## 2.4 Command Syntax — Right vs Wrong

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

## 2.5 Terminal Shortcuts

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
| `history` | list previously run commands (see §2.6) |
| `Ctrl+W` | delete the word before the cursor |
| `Ctrl+L` | clear the screen (like `clear`) |
| `Ctrl+C` | interrupt (stop) the running command |
| `Ctrl+D` | end of input; on an empty line, log out of the shell |
| `Alt+.` | insert the last argument of the previous command |

---

## 2.6 Command History & History Expansion

Bash keeps the commands you run in memory and writes them to **`~/.bash_history`** when the shell exits.

```bash
[user@host ~]$ history | tail -n 4
  101  ls -l /etc/hosts
  102  cat /etc/hosts
  103  ssh root@servera
  104  history | tail -n 4
```

| Expansion | Meaning | Example |
|---|---|---|
| `!!` | Last command | `sudo !!` → re-run the last command with sudo |
| `!N` | Command number `N` in history | `!102` |
| `!-N` | The command `N` lines back | `!-2` |
| `!string` | Most recent command **starting with** `string` | `!ssh` |
| `!?string?` | Most recent command **containing** `string` | `!?hosts?` |
| `!$` | Last argument of the previous command | `mkdir /tmp/x` then `cd !$` |
| `!*` | All arguments of the previous command | `ls -l file1 file2` then `rm !*` |
| `^old^new` | Re-run the last command, replacing `old` with `new` | `^hostss^hosts` |
| `Alt+.` (or `Esc` then `.`) | Insert the last argument of the previous command at the cursor | interactive version of `!$` |

| Variable | Meaning |
|---|---|
| `HISTSIZE` | Number of commands kept **in memory** for this shell |
| `HISTFILESIZE` | Number of lines kept in the **history file** |
| `HISTFILE` | Path of the history file (default `~/.bash_history`) |
| `HISTCONTROL=ignoreboth` | Don't save duplicates or commands that start with a space |

```bash
history -c        # clear the in-memory history of this shell
history -w        # write the in-memory history to ~/.bash_history now
```

> ⚠️ `!` expansion happens **before** the command runs, even inside double quotes: `echo "Hello!"` can fail with `bash: !": event not found`. Use single quotes (`'Hello!'`) or escape it (`\!`).

---

## 2.7 Shell Expansions — Brace, Tilde, Variable, Command Substitution & Quoting

Bash expands the command line **before** running the command. The order is roughly: brace → tilde → parameter/variable → command substitution → arithmetic → word splitting → pathname (glob, §3.8).

### Brace expansion `{}`
```bash
[user@host ~]$ echo file{1..3}.txt
file1.txt file2.txt file3.txt
[user@host ~]$ echo {a..e}
a b c d e
[user@host ~]$ echo {01..10..3}          # start..end..step, zero-padded
01 04 07 10
[user@host ~]$ echo {Mon,Tue,Wed}_report.log
Mon_report.log Tue_report.log Wed_report.log
[user@host ~]$ mkdir -p project/{src,docs,tests}/{v1,v2}   # 6 directories in one go
[user@host ~]$ cp /etc/hosts{,.bak}                       # = cp /etc/hosts /etc/hosts.bak
```
> 💡 Brace expansion **generates** strings, whether or not files exist. Globbing (`*`, `?`, `[]`) only **matches** files that already exist.

### Tilde expansion `~`
```bash
echo ~          # /home/user  (your home)
echo ~root      # /root       (root's home)
echo ~nonuser   # ~nonuser    (left alone if the user doesn't exist)
```

### Variable expansion `$VAR` / `${VAR}`
```bash
[user@host ~]$ USERNAME=operator
[user@host ~]$ echo $USERNAME
operator
[user@host ~]$ echo ${USERNAME}_backup        # braces separate the name from following text
operator_backup
[user@host ~]$ echo $USERNAME_backup          # looks for a variable called USERNAME_backup → empty

```

### Command substitution `$(...)`
Replaces itself with the **output** of the command inside.
```bash
[user@host ~]$ echo "Today is $(date +%A)"
Today is Thursday
[user@host ~]$ tar -czf /tmp/etc-$(date +%F).tar.gz /etc    # /tmp/etc-2026-12-17.tar.gz
[user@host ~]$ kill $(pgrep sleep)                         # pass every sleep PID to kill
```
> 💡 Older syntax: backticks `` `date` ``. Prefer `$(...)` — it can be nested and is easier to read.

### Arithmetic expansion `$(( ))`
```bash
[user@host ~]$ echo $(( 5 * 4 + 1 ))
21
```

### Quoting rules — protecting from expansion
| Quoting | What it does | Example | Output |
|---|---|---|---|
| **Single quotes** `'...'` | Suppress **all** expansion — everything is literal | `echo '$HOME $(date) *'` | `$HOME $(date) *` |
| **Double quotes** `"..."` | Suppress globbing, brace expansion and word splitting, but **keep** `$VAR`, `$(...)`, `` ` ` ``, `\` and `!` | `echo "$HOME *"` | `/home/user *` |
| **Backslash** `\` | Escape **one** character | `echo \$HOME` | `$HOME` |
| None | Everything expands | `echo $HOME *` | `/home/user file1 file2 ...` |

```bash
[user@host ~]$ myhost=$(hostname -s); echo "***** hostname is ${myhost} *****"
***** hostname is host *****
[user@host ~]$ echo 'Will variable $myhost evaluate to $(hostname -s)?'
Will variable $myhost evaluate to $(hostname -s)?
```

> ⚠️ Always double-quote variables that may contain spaces: `rm "$file"`, not `rm $file`. Unquoted, a file called `my report.txt` becomes two arguments: `my` and `report.txt`.

---

## 2.8 Aliases

An **alias** is a shortcut name for a longer command, expanded only in interactive shells.

```bash
[user@host ~]$ alias                               # list current aliases
alias egrep='egrep --color=auto'
alias l.='ls -d .* --color=auto'
alias ll='ls -l --color=auto'
alias ls='ls --color=auto'
...
[user@host ~]$ alias lh='ls -lh --color=auto'      # define (this shell only)
[user@host ~]$ unalias lh                           # remove
[user@host ~]$ \ls                                  # run the real ls, bypassing the alias
[user@host ~]$ type ll                              # how will bash interpret "ll"?
ll is aliased to `ls -l --color=auto'
```

- To make an alias permanent, add it to **`~/.bashrc`** (per user) or a file in **`/etc/profile.d/*.sh`** (all users) — see §5.5.
- root's `~/.bashrc` on RHEL also defines `rm -i`, `cp -i` and `mv -i` (see §3.6).

---

## 2.9 Worked Example — Bash Productivity Drill

```bash
[user@host ~]$ mkdir -p ~/lab/{logs,configs,scripts}        # brace expansion
[user@host ~]$ touch ~/lab/logs/app{1..5}.log
[user@host ~]$ ls ~/lab/logs
app1.log  app2.log  app3.log  app4.log  app5.log
[user@host ~]$ cp /etc/hosts ~/lab/configs/hosts.$(date +%F)  # command substitution
[user@host ~]$ ls ~/lab/configs
hosts.2026-12-17
[user@host ~]$ cd !$                                         # history: last argument
cd ~/lab/configs
[user@host configs]$ echo "Files here: $(ls | wc -l)"        # double quotes keep $(...)
Files here: 1
[user@host configs]$ echo 'Files here: $(ls | wc -l)'        # single quotes keep it literal
Files here: $(ls | wc -l)
[user@host configs]$ alias golab='cd ~/lab'
[user@host configs]$ golab; pwd
/home/user/lab
```

---

## 2.10 Quick Reference

| Task | Command / Syntax |
|---|---|
| Run the last command again | `!!` |
| Run command number N | `!N` |
| Last argument of the previous command | `!$` or `Alt+.` |
| Search history interactively | `Ctrl+R` |
| Generate a sequence | `{1..10}`, `{a..z}`, `{x,y,z}` |
| Insert a command's output | `$(command)` |
| Arithmetic | `$(( expr ))` |
| Literal text, no expansion | `'text'` |
| Expand variables only | `"text $VAR"` |
| Escape one character | `\` |
| List / define / remove alias | `alias`, `alias name='cmd'`, `unalias name` |
| What will bash run for a name? | `type name` |
| Show the current IP addresses | `ip addr` / `ip -br addr` |
| Count lines / words / chars | `wc -l` / `wc -w` / `wc -c` |

---
---

# Chapter 3 — Manage Files from the Command Line

## 3.1 Linux Filesystem Hierarchy

```
/
├── bin, sbin, lib, lib64 → symlinks to /usr/bin, /usr/sbin, /usr/lib, /usr/lib64
├── boot           → files needed to start boot process
├── dev            → special device files (hardware access)
├── etc            → system-specific config files
├── home           → users' personal data (alice, bob, eve...)
├── root           → home directory for root (admin superuser)
├── run            → runtime data since last boot (PIDs, locks); recreated on reboot
├── proc, sys      → virtual filesystems: live kernel & process info (not on disk)
├── tmp            → world-writable (sticky bit), unused files auto-deleted after 10 days
├── usr            → installed software, shared libs, read-only program data
│   ├── bin        → user commands
│   ├── sbin       → system admin commands
│   └── local      → locally customized software
└── var            → variable data (databases, logs, cache, spool); persists across boots
    └── tmp        → same as /tmp but files auto-deleted after 30 days
```

> ⚠️ **Key distinction:** `/tmp` clears files not used for **10 days**; `/var/tmp` clears after **30 days** (the rules are in `/usr/lib/tmpfiles.d/tmp.conf`, see §18.20). **`/var/tmp` is not "aka `/usr/tmp`"**: `/usr` is meant to be read-only, shareable program data, so temporary files never belong there. If a `/usr/tmp` exists at all, it is only a legacy compatibility symlink to `/var/tmp` — always use `/var/tmp` (temp data that must survive a reboot) or `/tmp`.

**Commands:** `tree -L 1 /` → shows root directory tree, 1 level deep.

**Other top-level directories you will meet**
| Directory | Purpose |
|---|---|
| `/mnt` | Temporary manual mount point (by convention) |
| `/media` | Mount point for removable media (GNOME uses `/run/media/USER/`) |
| `/opt` | Add-on third-party software packages |
| `/srv` | Data served by this system (web, FTP) |
| `/proc` | Virtual FS with process and kernel info (`/proc/cpuinfo`, `/proc/PID/`) |
| `/sys` | Virtual FS with devices and kernel settings |
| `/lib`, `/lib64` | Shared libraries (symlinks to `/usr/lib`, `/usr/lib64`) |

---

## 3.2 File Types in Linux

Identify with: `ls -l <filename>` or `file <filename>`

| Symbol | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic (soft) link — a **hard** link shows its target's own type (usually `-`) |
| `c` | Character device (e.g. `/dev/tty`, `/dev/null`) |
| `s` | Socket |
| `p` | Named pipe |
| `b` | Block device (e.g. `/dev/sda`, `/dev/nvme0n1`) |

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

## 3.3 File Naming Rules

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

> 💡 `.` and `-` are also safe inside names (`backup-2026.tar.gz`) — just never **start** a name with `-`: commands treat it as an option (remove such a file with `rm -- -file` or `rm ./-file`). The 255 limit is in **bytes** per name component; a full path can be up to 4096 bytes.

---

## 3.4 Navigation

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

## 3.5 Listing Files — `ls`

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
| `-d` | show the directory itself, not its contents (`ls -ld /etc`) |
| `-i` | show inode numbers |
| `-S` | sort by size, largest first |
| `-Z` | show SELinux context (§21.3) |

- `dir` / `dir --color` ≈ alternative to `ls`

---

## 3.6 Creating, Copying, Moving, Removing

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
cp -a /etc/. dir1                  # contents INCLUDING hidden files, keeping owner/mode/timestamps
```
> ⚠️ `*` does **not** match hidden files (names starting with `.`), so `cp -r /etc/* dir1` silently skips them. Use `cp -a /etc/. dir1` to copy everything.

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

> 💡 On RHEL, **root's** `~/.bashrc` defines `alias rm='rm -i'`, `alias cp='cp -i'`, `alias mv='mv -i'` (ask before deleting/overwriting). Regular users don't get these aliases by default. Bypass an alias with `\rm` or `command rm`, or override the prompt with `-f`.

---

## 3.7 Links & Inodes

**Inode**: every file/directory gets an index node storing metadata — NOT the actual file content directly, but pointers to it. Metadata includes: file type, permissions, hard link count, owner ID, group ID, size, timestamps (atime/mtime/ctime), pointers to the data blocks, and extended attributes such as ACLs and SELinux labels. **The file name is NOT stored in the inode** — names live in **directory entries** that point to an inode number. That is exactly what makes hard links possible.

### Hard Link vs Soft (Symbolic) Link
| Soft Link | Hard Link |
|---|---|
| Alias/shortcut to original file (like Windows shortcut) | A second **name** (directory entry) for the **same inode** — not a copy |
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

## 3.8 Pattern Matching (Globbing)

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

> 💡 Globs match **existing** file names only, and don't match hidden files unless the pattern itself starts with `.`. Brace expansion (`{a,b}`, `{1..5}`), which **generates** names, is covered in §2.7.

---

## 3.9 Worked Example — Organize a Project Directory

```bash
[user@host ~]$ mkdir -p ~/project/{docs,src,backup}
[user@host ~]$ touch ~/project/src/{main,util,test}.c ~/project/docs/README.md
[user@host ~]$ cd ~/project
[user@host project]$ ls -R
.:
backup  docs  src

./docs:
README.md

./src:
main.c  test.c  util.c
[user@host project]$ cp src/*.c backup/                      # glob matches the 3 .c files
[user@host project]$ mv src/test.c src/test_old.c            # rename
[user@host project]$ ln -s ~/project/docs/README.md ~/README  # absolute-path symlink in home
[user@host project]$ ls -l ~/README
lrwxrwxrwx. 1 user user 30 Dec 17 23:50 /home/user/README -> /home/user/project/docs/README.md
[user@host project]$ ln src/main.c main-hardlink.c
[user@host project]$ ls -li src/main.c main-hardlink.c        # same inode, link count 2
17305721 -rw-r--r--. 2 user user 0 Dec 17 23:49 main-hardlink.c
17305721 -rw-r--r--. 2 user user 0 Dec 17 23:49 src/main.c
[user@host project]$ rm -r backup && ls
docs  main-hardlink.c  src
```

> ⚠️ A **relative** symlink target is resolved relative to the **link's own directory**, not to where you ran `ln`. `ln -s docs/README.md ~/README` creates a link in `~` pointing at `~/docs/README.md`, which doesn't exist → dangling link. Use an absolute path, or compute the path relative to the link's location.

---

## 3.10 File Location Cheatsheet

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

## 3.11 Quick Reference

| Task | Command |
|---|---|
| Show current directory | `pwd` |
| Change directory (home / previous / up) | `cd`, `cd -`, `cd ..` |
| Long listing incl. hidden / human sizes | `ls -la`, `ls -lh` |
| Show the directory itself, not its contents | `ls -ld DIR` |
| Show inode numbers | `ls -i` |
| Identify a file's type | `file FILE` |
| Create file / directory tree | `touch FILE`, `mkdir -p a/b/c` |
| Copy file / directory recursively | `cp SRC DEST`, `cp -r SRC DEST` |
| Copy preserving mode, owner, timestamps | `cp -a SRC DEST` |
| Move / rename | `mv SRC DEST` |
| Remove file / empty dir / dir tree | `rm FILE`, `rmdir DIR`, `rm -r DIR` |
| Hard link / symbolic link | `ln TARGET LINK`, `ln -s TARGET LINK` |
| Show directory tree (1 level) | `tree -L 1 /` |
| Glob: any string / one char / set | `*`, `?`, `[abc]`, `[!abc]` |

---
---

# Chapter 4 — Get Help in Red Hat Enterprise Linux

## 4.1 Manual Pages (`man`)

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

### Searching man pages by keyword — `man -k` / `apropos`

```bash
[user@host ~]$ man -k passwd            # search page NAMES + short descriptions (same as: apropos passwd)
chpasswd (8)         - update passwords in batch mode
gpasswd (1)          - administer /etc/group and /etc/gshadow
passwd (1)           - update user's authentication tokens
passwd (5)           - password file
...
[user@host ~]$ man -k '^passwd'         # regex: entries starting with "passwd"
[user@host ~]$ man -K kickstart         # search the FULL TEXT of every page (slow)
```

| Option | Searches | Speed |
|---|---|---|
| `man -k WORD` / `apropos WORD` | Page names + one-line descriptions (from the `mandb` index) | Fast |
| `man -K WORD` | The full text of every man page | Slow; asks page by page |
| `man -f NAME` / `whatis NAME` | Exact page name only — shows which sections have it | Fast |

> ⚠️ On a fresh system `man -k` can return `nothing appropriate` because the index hasn't been built yet. Build it with **`mandb`** as root (it also runs daily via `man-db-cache-update`).

**Navigating inside `man` (it uses `less`):**
| Key | Action |
|---|---|
| `Space` / `PageDown` | Next page |
| `b` / `PageUp` | Previous page |
| `/word` | Search forward; `n` = next, `N` = previous |
| `g` / `G` | Start / end of the page |
| `q` | Quit |

---

## 4.2 Other Help Tools — `--help`, `which`, `whereis`, `locate`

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

> 💡 `type COMMAND` tells you whether a name is an **alias**, a **shell builtin** or a **file** — `which` only knows about files in `$PATH`. `locate` is covered in depth in §15.4.

---

## 4.3 Documentation

**Docs:**
- `/usr/share/doc` — local documentation (`firefox /usr/share/doc/`)
- https://docs.redhat.com, https://access.redhat.com/documentation/en/
- The Linux Documentation Project: http://tldp.org/

**GNU `info` documents:** Some GNU tools (e.g. `coreutils`, `tar`, `bash`) have fuller manuals in **Info** format than in their man page.
```bash
info coreutils          # open the coreutils manual
pinfo coreutils         # friendlier browser with lynx-style navigation (if installed)
info '(coreutils) ls invocation'
```
Inside `info`: `n` next node, `p` previous, `u` up, `Enter` follow a link, `q` quit.

**Package documentation:** many packages put READMEs, examples and sample configs under `/usr/share/doc/PACKAGE/`. `rpm -qd PACKAGE` lists them (§14.2).

---

## 4.4 Worked Example — "Which file sets the default UID range, and what is its syntax?"

```bash
[root@server ~]# man -k 'login\.defs'           # find pages about the file
login.defs (5)       - shadow password suite configuration
[root@server ~]# man 5 login.defs               # section 5 = file formats
# inside man:  /UID_MIN  → jumps to the UID_MIN description
[root@server ~]# grep -E '^(UID|GID)_(MIN|MAX)' /etc/login.defs
UID_MIN                  1000
UID_MAX                 60000
GID_MIN                  1000
GID_MAX                 60000
[root@server ~]# rpm -qf /etc/login.defs        # which package owns it?
shadow-utils-4.9-8.el9.x86_64
```

> 💡 Exam habit: when you forget a config file's syntax, try **`man 5 <file>`** first, then look for an `EXAMPLES` section (`/EXAMPLE` inside man), then check `/usr/share/doc/<package>/`.

---

## 4.5 Quick Reference

| Task | Command |
|---|---|
| Open a man page | `man COMMAND` |
| Open a page in a specific section | `man 5 passwd` |
| Which sections have this page? | `man -f passwd` / `whatis passwd` |
| Keyword search (names + descriptions) | `man -k WORD` / `apropos WORD` |
| Full-text search of all pages | `man -K WORD` |
| Rebuild the man index | `mandb` |
| Quick option summary | `COMMAND --help` |
| GNU Info manual | `info COMMAND` / `pinfo COMMAND` |
| Executable that will run | `which COMMAND` |
| Binary + man page locations | `whereis COMMAND` |
| Is it an alias, builtin, or file? | `type COMMAND` |
| Package docs | `/usr/share/doc/PACKAGE/`, `rpm -qd PACKAGE` |

---
---

# Chapter 5 — Create, View, and Edit Text Files

## 5.1 Redirection & Piping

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

> ⚠️ **Order matters with `2>&1`.** Redirections are read left to right:
> - `cmd > file 2>&1` → stdout goes to `file`, then stderr is sent to **where stdout points now** (the file). ✅ both in the file.
> - `cmd 2>&1 > file` → stderr is sent to where stdout points **now** (the terminal), then stdout moves to the file. ❌ errors still on screen.
> - `cmd &> file` is the short form of the first one.

### `tee` — write to a file AND keep the output in the pipeline
```
          ┌──────────► file
cmd ──► tee ──► stdout ──► next command / terminal
```
```bash
[user@host ~]$ ls -l /etc | tee /tmp/etc-list.txt | wc -l   # save listing, still count lines
253
[user@host ~]$ df -h | tee -a /tmp/disk-report.txt           # -a = append instead of overwrite
[user@host ~]$ echo "nameserver 1.1.1.1" | sudo tee -a /etc/resolv.conf > /dev/null
```

> 💡 **Why `sudo tee` and not `sudo echo ... >> file`?** The `>>` redirection is done by **your own (unprivileged) shell** before sudo runs, so it fails with `Permission denied`. `tee` is the program opening the file, and it runs under sudo.

> ⚠️ `tee` only copies **stdout**. To capture errors too: `cmd 2>&1 | tee file`.

### Here-documents (`<<`) — feed several lines to a command
```bash
[root@server ~]# cat > /etc/motd << 'EOF'
Authorized use only.
All activity is logged.
EOF
```
- `EOF` is just a marker word; the input ends at a line containing only that word.
- Quoting the marker (`'EOF'`) stops `$VAR` and `$(...)` expansion inside the block.

---

## 5.2 Regular Expressions & `grep`

### Basic (BRE) vs Extended (ERE) regular expressions

`grep` uses **Basic Regular Expressions (BRE)** by default. `grep -E` (the old `egrep`) uses **Extended Regular Expressions (ERE)**, where `? + { } | ( )` are special without backslashes.

| Symbol | Meaning (ERE, `grep -E`) | Same thing in BRE (plain `grep`) |
|---|---|---|
| `.` | Any **single** character | `.` |
| `^` | Start of line | `^` |
| `$` | End of line | `$` |
| `*` | **Zero or more** of the previous item | `*` |
| `?` | **Zero or one** of the previous item (makes it optional) | `\?` |
| `+` | **One or more** of the previous item | `\+` |
| `{n}` | Exactly `n` of the previous item | `\{n\}` |
| `{n,}` | `n` or more | `\{n,\}` |
| `{n,m}` | Between `n` and `m` (inclusive) | `\{n,m\}` |
| `{,m}` | At most `m` | `\{,m\}` |
| `a\|b` | **Alternation**: `a` OR `b` | `a\\|b` |
| `( )` | Group items so a quantifier/alternation applies to the group | `\( \)` |
| `[abc]` / `[^abc]` | One character in / not in the set | same |
| `[[:digit:]]` etc. | POSIX character classes (same names as globbing, §3.8) | same |
| `\<` / `\>` | Start / end of a word | same |
| `\` | Escape a special character (`\.` = a literal dot) | same |

```bash
grep -E 'colou?r' file            # color OR colour        (u is optional)
grep -E 'go+gle' file             # gogle, google, gooogle (one or more o)
grep -E '^[0-9]{3}-[0-9]{4}$' f   # exactly 555-1234 style lines
grep -E 'error|fail|denied' /var/log/messages   # alternation
grep -E '^(root|student):' /etc/passwd          # group + alternation
grep 'colou\?r' file              # same as the first line, but in BRE
```

> ⚠️ **Regex is not globbing.** In a glob (`ls file?`), `?` = exactly one character and `*` = any string. In a regex, `.` = one character, `*` = "zero or more of the previous item", and `?` = "zero or one of the previous item". The regex equivalent of the glob `*` is `.*`.

### Original symbol table (corrected)
| Symbol | Meaning |
|---|---|
| `.` | replaces any single character |
| `^` | matches start of string |
| `$` | matches end of string |
| `*` | zero or more of the preceding character |
| `\` | escapes special characters |
| `()` | groups regex (ERE; in BRE write `\(\)`) |
| `?` | **zero or one** of the preceding item (ERE; in BRE write `\?`) — *not* "exactly one character" |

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
grep 'c[aou]t' file         # cat, cot, cut only (quote it — see the gotcha below)
grep -e cat -e tele file       # match "cat" OR "tele"
grep -l ericsson /etc/passwd
ps aux | grep ^root
```

Alternative OR syntax: `grep "pattern1\|pattern2" file` (BRE, GNU extension) — or, cleaner, `grep -E 'pattern1|pattern2' file`

**Quick tip:** `.` in `grep` = any char; `?` in `ls` globbing = any char; `?` in a regex = **zero or one** of the previous item (different contexts!)

**More useful `grep` flags**
| Flag | Meaning |
|---|---|
| `-E` | Use extended regex (ERE) |
| `-F` | Fixed string — no regex at all (fast, safe for strings with dots) |
| `-c` | Count matching lines instead of printing them |
| `-o` | Print only the matching part of each line |
| `-q` | Quiet: print nothing, only set the exit status (great in scripts) |
| `-C3` | 3 lines of context before **and** after |
| `--color=auto` | Highlight matches (already aliased for most users) |

```bash
grep -v '^#' /etc/ssh/sshd_config | grep -v '^$'     # config without comments and blank lines
grep -Ev '^(#|$)' /etc/ssh/sshd_config                # same thing, one grep with ERE
grep -c '/bin/bash$' /etc/passwd                      # how many users have bash as their shell
```

> ⚠️ Quote your patterns. `grep c[aou]t file` without quotes is a **glob** to the shell first: if a file named `cat` exists in the current directory, bash replaces the pattern with `cat` before grep ever sees it. Write `grep 'c[aou]t' file`.

---

## 5.3 `cut` and `tr`

### `cut` — extract sections from lines
```bash
cut -d: -f1 /etc/passwd    # -d = delimiter, -f = field number
cut -c 1-7 /etc/passwd       # cut chars 1 through 7
cut -c 25- /etc/passwd       # cut from char 25 to end
echo "abcdefgh" | cut -c 5-   # from the 5th char onward (reads stdin) → efgh
```

### `tr` — translate/delete characters
```bash
echo hello world | tr a-z A-Z              # lowercase → uppercase
echo hello world | tr '[a-z]' '[A-Z]'
echo hello world | tr '[:lower:]' '[:upper:]'
echo "Welcome To Linux" | tr '[:space:]' '\t'   # replace spaces with tabs
echo "Welcome To Linux" | tr -d 'W'            # delete character 'W'
echo "my ID is 73535" | tr -d '[:digit:]'        # delete all digits
```

> ⚠️ Quote bracket expressions given to `tr`: unquoted `[a-z]` is a **glob** to the shell and is replaced by any matching one-letter file name in the current directory.

---

## 5.4 Vim Editor

### Modes
```
                       i a I A o O
   [Insert mode]  <──────────────────  [Command (normal) mode]  ──── v / V / Ctrl+V ───►  [Visual mode]
                  ───────  Esc  ──────►  (vim starts here)       ◄─────────  Esc  ───────
                                              │     ▲
                                            :  │     │ Enter (runs the command) / Esc
                                              ▼     │
                                        [Extended (Ex) mode]   e.g. :wq  :q!  :%s/a/b/g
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
:.!date            → REPLACE the current line with the output of `date` (filter)
:3!date             → REPLACE line 3 with the output of `date`
:r !date             → INSERT the output of `date` below the cursor line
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
Undo/redo/repeat: u  Ctrl+R  .   (. repeats the last change)
Save & exit:      ZZ / :wq / :x / :w!
```
> Note: in vim, arrow keys, Del, and Backspace all work too — not just `h j k l`.

> ⚠️ **Corrections to the cheat sheet above:**
> - **`.` is not redo** — it **repeats the last change** (e.g. after `dd`, pressing `.` deletes another line). **Redo** is **`Ctrl+R`**.
> - **`:.!date` does not insert** — `:RANGE!cmd` *filters* that line through `cmd`, so it **replaces** the current line (or line 3 with `:3!date`) with the output. To insert a command's output **below** the cursor without losing anything, use **`:r !date`** (`:3r !date` = insert below line 3).

### More movement & editing keys (command mode)
| Key | Action |
|---|---|
| `h j k l` | Left, down, up, right |
| `w` / `b` / `e` | Next word / back a word / end of word |
| `0` / `^` / `$` | Start of line / first non-blank / end of line |
| `gg` / `G` / `5G` | First line / last line / line 5 |
| `x` / `X` | Delete char under / before cursor |
| `dw` / `d$` / `D` | Delete word / to end of line / to end of line |
| `cw` | Change (replace) a word → enters insert mode |
| `r` + char | Replace one character |
| `u` / `Ctrl+R` | Undo / redo |
| `.` | Repeat the last change |
| `>>` / `<<` | Indent / un-indent line |

### Substitution variants (ex mode)
```
:s/old/new/          → first match on the current line
:s/old/new/g         → all matches on the current line
:%s/old/new/g        → all matches in the whole file
:%s/old/new/gc       → whole file, ask to confirm each one
:5,12s/old/new/g     → only lines 5–12
:g/^#/d              → delete every line that starts with #
:set paste           → paste without auto-indent mess; :set nopaste afterwards
```

### Learn vim interactively — `vimtutor`
```bash
[user@host ~]$ vimtutor        # ~30-minute hands-on lesson on a COPY of the tutorial file
```
> 💡 On a minimal RHEL 9 install, `vi` is provided by `vim-minimal`. `vimtutor` and full `vim` (syntax highlighting, `~/.vimrc` features) come from the **`vim-enhanced`** package: `dnf install vim-enhanced`.

### Persistent settings — `~/.vimrc`
```vim
" ~/.vimrc  — lines starting with " are comments
set number          " show line numbers
set autoindent      " keep indent of previous line
set tabstop=2       " a TAB displays as 2 columns
set shiftwidth=2    " >> and << shift by 2
set expandtab       " insert spaces instead of TAB characters
syntax on           " syntax highlighting (vim-enhanced)
autocmd FileType yaml setlocal ts=2 sw=2 et   " YAML-friendly indentation
```
- System-wide defaults: `/etc/vimrc`. Your `~/.vimrc` overrides them.
- `:set` with no arguments shows options you changed; `:set all` shows every option.

---

## 5.5 Shell Variables & the Environment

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
| `$HISTFILESIZE` | max number of lines kept in the history **file** (`$HISTSIZE` = lines kept in memory; see §2.6) |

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

### Shell variables vs environment variables — `export`
- A **shell variable** exists only in the current shell.
- An **environment variable** is a shell variable that has been **exported**: it is copied into the environment of every program (child process) started from that shell.

```bash
[user@host ~]$ EDITOR=vim
[user@host ~]$ bash -c 'echo "child sees: $EDITOR"'   # child shell
child sees:
[user@host ~]$ export EDITOR                          # now exported
[user@host ~]$ bash -c 'echo "child sees: $EDITOR"'
child sees: vim
[user@host ~]$ export LANG=en_US.UTF-8                 # set + export in one step
[user@host ~]$ env | grep -E '^(EDITOR|LANG)='         # list environment variables
EDITOR=vim
LANG=en_US.UTF-8
[user@host ~]$ LANG=fr_FR.UTF-8 date                   # set a variable for ONE command only
jeu. 17 déc. 2026 23:59:01 EET
```

| Command | Shows |
|---|---|
| `set` | All shell variables **and** functions |
| `env` / `printenv` | Exported (environment) variables only |
| `echo $VAR` / `printenv VAR` | One variable |

**Common environment variables**
| Variable | Purpose |
|---|---|
| `EDITOR` / `VISUAL` | Default editor for `crontab -e`, `visudo`, `git commit`, etc. |
| `LANG` | Language/locale for program messages and formats |
| `TZ` | Time zone for one process (e.g. `TZ=UTC date`) |
| `SHELL` | Your login shell |
| `USER`, `LOGNAME`, `HOSTNAME` | Who / which host |

> 💡 For settings that should apply to **all users**, drop a file into **`/etc/profile.d/`** (e.g. `/etc/profile.d/custom.sh`) instead of editing `/etc/profile` directly — package updates won't overwrite it.

---

## 5.6 Worked Example — Build a Report from the Shell

```bash
[root@server ~]# grep -E '/bin/(ba)?sh$' /etc/passwd | cut -d: -f1 | tee /tmp/shell-users.txt
root
student
karim
[root@server ~]# echo "Users with a shell: $(wc -l < /tmp/shell-users.txt)" | tee -a /tmp/shell-users.txt
Users with a shell: 3
[root@server ~]# find /etc -name '*.conf' -newer /etc/hostname > /tmp/recent.txt 2> /tmp/errors.txt
[root@server ~]# vim /tmp/shell-users.txt
#   :%s/^/user: /       → prefix every line
#   G  then  o          → new line at the end, insert mode
#   type "-- end --", Esc, :wq
[root@server ~]# cat /tmp/shell-users.txt
user: root
user: student
user: karim
user: Users with a shell: 3
-- end --
[root@server ~]# export REPORT=/tmp/shell-users.txt
[root@server ~]# echo 'export REPORT=/tmp/shell-users.txt' >> ~/.bashrc   # persist it
```

---

## 5.7 Quick Reference

| Task | Command / Syntax |
|---|---|
| Overwrite / append stdout | `> file`, `>> file` |
| Redirect stderr / discard it | `2> file`, `2> /dev/null` |
| Both stdout + stderr to file | `&> file` or `> file 2>&1` |
| Save output and keep piping | `cmd \| tee file` (`tee -a` to append) |
| Write a root-owned file with sudo | `echo text \| sudo tee -a /etc/file` |
| Lines matching / not matching | `grep PATTERN`, `grep -v PATTERN` |
| Extended regex (`? + {} \| ()`) | `grep -E 'colou?r\|gr(a\|e)y'` |
| Count matches | `grep -c PATTERN` |
| Cut field 1 of a `:`-separated file | `cut -d: -f1 FILE` |
| Lowercase → uppercase | `tr 'a-z' 'A-Z'` |
| Open / learn vim | `vim FILE`, `vimtutor` |
| Save+quit / quit without saving | `:wq` or `:x` or `ZZ` / `:q!` |
| Search & replace in vim | `:%s/old/new/g` |
| Undo / redo / repeat | `u` / `Ctrl+R` / `.` |
| Insert command output in vim | `:r !cmd` |
| Set + export a variable | `export VAR=value` |
| Show environment | `env` |
| Make settings permanent | `~/.bashrc` (user), `/etc/profile.d/*.sh` (all users) |

---
---

# Chapter 6 — Manage Local Users and Groups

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
%users ALL=/usr/bin/mount /mnt/cdrom, /usr/bin/umount /mnt/cdrom   # allow only specific commands (full, real paths!)
```
`/etc/sudoers` also reads drop-in files from `/etc/sudoers.d/` via:
```
#includedir /etc/sudoers.d
```
(the `#` here is a directive, not a comment; newer sudo also accepts `@includedir`).

> ⚠️ Commands in sudoers rules must be **full paths that really exist**. On RHEL 9, `mount`/`umount` live in **`/usr/bin/`** (check with `which mount`), so a rule written with `/sbin/mount` will not match and the user gets "not allowed to execute". The corrected rule is:
> ```
> %users ALL=/usr/bin/mount /mnt/cdrom, /usr/bin/umount /mnt/cdrom
> ```

### `sudo` extras — `-i`, `-u`, `-l`, `-s`

| Command | What it does |
|---|---|
| `sudo COMMAND` | Run one command as root |
| `sudo -i` | Interactive **login** shell as root (root's environment, starts in `/root`) — like `su -` but with **your** password |
| `sudo -s` | Shell as root, but keeps more of your current environment |
| `sudo -u USER COMMAND` | Run a command as **another user** (not root) |
| `sudo -i -u USER` | Login shell as another user |
| `sudo -l` | List what **you** are allowed to run |
| `sudo -k` | Forget cached credentials (next sudo asks for the password again) |

```bash
[user01@host ~]$ sudo -u postgres psql -c 'select version();'   # run as the postgres user
[user01@host ~]$ sudo -l
User user01 may run the following commands on host:
    (ALL) ALL
[user01@host ~]$ sudo -i
[sudo] password for user01:
[root@host ~]# pwd
/root
```

> 💡 After a successful `sudo`, the password is cached for **5 minutes** per terminal (`timestamp_timeout`).

### Drop-in files — `/etc/sudoers.d/`
Instead of editing the main `/etc/sudoers`, put one small file per rule/team in `/etc/sudoers.d/`. Package updates never touch them, and they are easy to add/remove with automation.

```bash
[root@host ~]# visudo -f /etc/sudoers.d/operators       # edit safely with syntax checking
%operators ALL=(ALL) /usr/bin/systemctl restart httpd, /usr/bin/systemctl status httpd

[root@host ~]# echo 'user05 ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/user05   # exam-speed way
[root@host ~]# chmod 440 /etc/sudoers.d/user05
[root@host ~]# visudo -c                                  # check ALL sudoers files for syntax errors
/etc/sudoers: parsed OK
/etc/sudoers.d/operators: parsed OK
/etc/sudoers.d/user05: parsed OK
```

> ⚠️ Gotchas with `/etc/sudoers.d/`:
> - Files whose names **end in `~`** or **contain a `.`** are **ignored** (so `user05.conf` is silently skipped!). Use plain names like `user05`.
> - A syntax error in any sudoers file can break `sudo` for everyone. If you wrote the file with `echo`, always run **`visudo -c`** afterwards.
> - `%wheel` already has full access on RHEL 9 — often the simplest answer is `usermod -aG wheel USER`.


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

### `/etc/login.defs` — the defaults behind `useradd`

```bash
[root@host ~]# grep -Ev '^(#|$)' /etc/login.defs
MAIL_DIR        /var/spool/mail
UMASK           022
HOME_MODE       0700
PASS_MAX_DAYS   99999
PASS_MIN_DAYS   0
PASS_WARN_AGE   7
UID_MIN                  1000
UID_MAX                 60000
SYS_UID_MIN               201
SYS_UID_MAX               999
GID_MIN                  1000
GID_MAX                 60000
SYS_GID_MIN               201
SYS_GID_MAX               999
CREATE_HOME     yes
USERGROUPS_ENAB yes
ENCRYPT_METHOD SHA512
```

| Directive | Effect on **new** users |
|---|---|
| `PASS_MAX_DAYS` / `PASS_MIN_DAYS` / `PASS_WARN_AGE` | Default password-aging values written into `/etc/shadow` (fields 5, 4, 6) |
| `UID_MIN` / `UID_MAX` | Range for regular users' UIDs |
| `SYS_UID_MIN` / `SYS_UID_MAX` | Range for `useradd -r` system accounts |
| `GID_MIN` / `GID_MAX` | Range for regular groups' GIDs |
| `CREATE_HOME` | Create the home directory by default (so `-m` is implied) |
| `HOME_MODE` | Permissions of new home directories (`0700` on RHEL 9) |
| `UMASK` | Used to compute `HOME_MODE` if that isn't set (not the login-shell umask — see §7.9) |
| `USERGROUPS_ENAB` | Create a private group per user, and delete it with `userdel` if empty |
| `ENCRYPT_METHOD` | Password hash algorithm (`SHA512` → `$6$` in `/etc/shadow`) |

- Other `useradd` defaults (home base dir, default shell, skeleton dir `/etc/skel`) are in **`/etc/default/useradd`** — view with `useradd -D`.
- Files in **`/etc/skel/`** (`.bashrc`, `.bash_profile`, …) are copied into every new home directory.

> ⚠️ Exam trap: "All **new** users must have passwords that expire after 30 days" → edit `PASS_MAX_DAYS 30` in `/etc/login.defs`. That does **not** change existing users — use `chage -M 30 USER` for those.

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


### Setting passwords — `passwd` and the `--stdin` trick
```bash
[root@host ~]# passwd user03                         # interactive (asks twice)
[root@host ~]# echo 'redhat' | passwd --stdin user03  # non-interactive, root only
Changing password for user user03.
passwd: all authentication tokens updated successfully.
[root@host ~]# echo 'user03:redhat' | chpasswd         # alternative; also handles many users at once
```

> 💡 `passwd --stdin` is the fastest way to set passwords for several exam users: `for u in alice bob carol; do echo 'Passw0rd' | passwd --stdin $u; done`. It is RHEL-specific (not on every distro) and leaves the password in your shell history — fine in a lab, not in production.

| `passwd` option | Meaning |
|---|---|
| `-l USER` / `-u USER` | Lock / unlock the password (like `usermod -L/-U`) |
| `-d USER` | Delete the password (empty password) |
| `-e USER` | Expire the password now → must change at next login |
| `-S USER` | Show password status |
| `-n` `-x` `-w` `-i` | Min / max / warn / inactive days (same as `chage -m -M -W -I`) |

### Inspecting and forcing changes — `chage -l`, `chage -d 0`, `chage -E`
```bash
[root@host ~]# chage -l user03
Last password change                                    : Dec 17, 2026
Password expires                                        : Mar 17, 2027
Password inactive                                       : Mar 31, 2027
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 90
Number of days of warning before password expires       : 7

[root@host ~]# chage -d 0 user03          # set "last change" to 1970-01-01 → forced change at next login
[root@host ~]# su - user02 -c 'su - user03'
Password:
You are required to change your password immediately (administrator enforced).
Current password:

[root@host ~]# chage -E 2027-06-30 user03   # ACCOUNT expires on this date
[root@host ~]# chage -E -1 user03           # remove account expiry
```

| Option | Meaning |
|---|---|
| `-l` | List aging info for the user (users can run `chage -l` on themselves) |
| `-d DATE` / `-d 0` | Set the last-change date; **`0` forces a password change at next login** |
| `-E DATE` / `-E -1` | Set / remove the **account** expiry date (`YYYY-MM-DD`) |
| `-m` / `-M` / `-W` / `-I` | Min days / max days / warning days / inactive days |

> 💡 `date -d '+45 days' +%F` prints the date 45 days from now — handy for `chage -E` and `usermod -e`.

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

## 6.9 Worked Example — Create a Team with sudo Rights and Password Policy

*Task: create group `sysadmins` (GID 30000), users `harry` and `natasha` in it (natasha's primary group stays private), user `sarah` with no interactive shell; all passwords `trootent`; sysadmins can run any command with sudo; harry must change his password at first login; natasha's password expires every 60 days.*

```bash
[root@server ~]# groupadd -g 30000 sysadmins
[root@server ~]# useradd -G sysadmins harry
[root@server ~]# useradd -G sysadmins natasha
[root@server ~]# useradd -s /sbin/nologin sarah
[root@server ~]# for u in harry natasha sarah; do echo 'trootent' | passwd --stdin $u; done
[root@server ~]# echo '%sysadmins ALL=(ALL) ALL' > /etc/sudoers.d/sysadmins
[root@server ~]# visudo -c | tail -n 1
/etc/sudoers.d/sysadmins: parsed OK
[root@server ~]# chage -d 0 harry
[root@server ~]# chage -M 60 natasha

# --- verify ---
[root@server ~]# id natasha
uid=1002(natasha) gid=1002(natasha) groups=1002(natasha),30000(sysadmins)
[root@server ~]# grep sysadmins /etc/group
sysadmins:x:30000:harry,natasha
[root@server ~]# getent passwd sarah
sarah:x:1003:1003::/home/sarah:/sbin/nologin
[root@server ~]# chage -l natasha | grep Maximum
Maximum number of days between password change          : 60
[root@server ~]# sudo -l -U natasha | tail -n 1      # root can list another user's sudo rights
    (ALL) ALL
```

> ⚠️ Common mistakes in this kind of task:
> - `usermod -G sysadmins user` **without `-a`** wipes the user's other supplementary groups.
> - A user already logged in won't see a new group until they log in again (`id` in their old shell shows the old list). `newgrp GROUP` or a fresh login fixes it.
> - `useradd -s /sbin/nologin` still needs the password if the task says so (nologin blocks shells, not other services like FTP/Samba).

---

## 6.10 Quick Reference

| Task | Command |
|---|---|
| Show user/group IDs | `id [USER]` |
| Look up a user / group entry | `getent passwd USER`, `getent group GROUP` |
| Create user (with supplementary group) | `useradd [-u UID] [-G GROUP] [-s SHELL] USER` |
| Create system user | `useradd -r USER` |
| Append user to supplementary group | `usermod -aG GROUP USER` |
| Change primary group / shell / comment | `usermod -g GROUP` / `-s SHELL` / `-c "text"` |
| Lock / unlock account | `usermod -L USER` / `usermod -U USER` |
| Delete user (+ home) | `userdel [-r] USER` |
| Create / rename / delete group | `groupadd [-g GID]`, `groupmod -n NEW OLD`, `groupdel` |
| Set password non-interactively | `echo 'PW' \| passwd --stdin USER` |
| Force password change at next login | `chage -d 0 USER` or `passwd -e USER` |
| Show password aging | `chage -l USER` |
| Set aging (min/max/warn/inactive) | `chage -m N -M N -W N -I N USER` |
| Account expiry date | `chage -E YYYY-MM-DD USER` / `usermod -e YYYY-MM-DD USER` |
| Defaults for NEW users | `/etc/login.defs`, `/etc/default/useradd`, `/etc/skel/` |
| Become root (root pw / your pw) | `su -` / `sudo -i` |
| Run as another user | `sudo -u USER CMD` |
| List my sudo rights | `sudo -l` |
| Edit sudo rules safely | `visudo`, `visudo -f /etc/sudoers.d/NAME`, `visudo -c` |
| Disable interactive login | `usermod -s /sbin/nologin USER` |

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
chmod +rw file1                      # ADDS r and w for all classes (filtered by umask) — NOT the same as a=rw
chmod -R g+rwx dir1                   # -R = recursive, apply to dir + all contents
```

> ⚠️ **`chmod +rw` is not `chmod a=rw`.**
> 1. `+` **adds** bits and leaves every other bit alone; `=` sets bits **exactly** (so `a=rw` also **removes** any `x`, and any setuid/setgid/sticky bits for the classes named).
> 2. With no `u/g/o/a`, the change applies to all classes **except bits that are set in your umask**. With umask `022`, `chmod +w file` adds write for the **owner only**. Use `a+rw` to add for everyone regardless of the umask.

**Worked examples seen in lab:**
```bash
ls -ld dir1                 # d--x--x--x
chmod a=rwx dir1             # drwxrwxrwx  (=  sets EXACTLY these bits, wipes rest)
chmod a=- dir1                # d---------  (removes everything)
chmod a= dir1                  # same as above — a=  with nothing = remove all
chmod a=rw- dir1                # drw-rw-rw-  (the trailing "-" is parsed as an empty "remove nothing" op — harmless)
chmod +x dir1                    # drwxrwxrwx (no class given → all classes; umask 022 has no x bits, so all get x)
chmod u-wx,g-x,o-wx dir1          # dr--rw-r--   (u loses w,x → r-- ; g loses only x → rw- ; o loses w,x → r--)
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
- **Root or the file's current owner** can change the **group** ownership (a regular owner can only switch it to a group they are a **member** of).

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
- Only the **file's owner**, the **directory's owner**, or root can delete/rename files inside, even though `/tmp` itself is writable by everyone.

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

> ⚠️ The umask is a **bit mask**, not arithmetic subtraction: every bit that is `1` in the umask is turned **off** in the result (`result = max AND NOT umask`). For "nice" umasks like `022`/`002` subtraction happens to give the same answer, but with umask `033` a file gets `666 AND NOT 033 = 644`, **not** `666 − 033 = 633`.

**Worked example — umask `022`** (root's default):
```
                 user  group  other
umask 022    =   ---   -w-    -w-     ← bits to switch OFF

Directory: start 777 = rwx   rwx    rwx
           mask       ---   -w-    -w-
           result     rwx   r-x    r-x   = 755  → drwxr-xr-x

File:      start 666 = rw-   rw-    rw-
           mask       ---   -w-    -w-
           result     rw-   r--    r--   = 644  → -rw-r--r--
```

**Worked example — umask `002`** (default for regular users with a private group):
```
002 → 000 000 010
dir1 created  → rwx rwx r-x   (775)
file1 created → rw- rw- r--   (664)
```

**Worked example — umask `654`:**
```
654 → 110 101 100
dir3  → --x -w- -wx   (777 AND NOT 654 = 123)
file3 → --- -w- -w-   (666 AND NOT 654 = 022, no execute bit anyway)
```

**Worked example — umask `666`:**
```
666 → 110 110 110
file  → --- --- ---   (666 AND NOT 666 = 000)  → ----------
dir   → --x --x --x   (777 AND NOT 666 = 111)  → d--x--x--x
```

### Setting the umask
```bash
umask 666           # set umask for current shell session only
touch file2; mkdir dir2
ls -ld file2 dir2
# ----------. 1 root root 0 ... file2     (file: every r/w bit masked, and files never get x)
# d--x--x--x. 2 root root 6 ... dir2      (dir: only the x bits survive)
umask 022           # back to normal
umask -S            # show the current umask symbolically: u=rwx,g=rx,o=rx
umask u=rwx,g=rx,o= # set it symbolically (= umask 027)
```

### Making umask permanent
The system's default umask for Bash users is defined in `/etc/profile` and `/etc/bashrc`.
Users can override the system default in their own `.bash_profile` / `.bashrc`:
```bash
echo "umask 007" >> ~/.bashrc
# (log out and log back in for it to apply)
```

> ⚠️ RHEL 9's logic in `/etc/profile` and `/etc/bashrc`: if your **UID is 200 or higher** and your **username equals your primary group name** (user private group), umask is **`002`**; otherwise it is **`022`**. That's why root gets `0022` and `karim` gets `0002` above.

---

## 7.10 Worked Example — Shared Group Directory (setgid + sticky)

*Task: create `/srv/projects` owned by group `devteam`. Members can create files there, new files must belong to `devteam`, nobody else has access, and members must not delete each other's files.*

```bash
[root@server ~]# groupadd devteam
[root@server ~]# usermod -aG devteam alice; usermod -aG devteam bob
[root@server ~]# mkdir -p /srv/projects
[root@server ~]# chown root:devteam /srv/projects
[root@server ~]# chmod 3770 /srv/projects          # 2 (setgid) + 1 (sticky) = 3, then rwxrwx---
[root@server ~]# ls -ld /srv/projects
drwxrws--T. 2 root devteam 6 Dec 17 23:55 /srv/projects
```
- `s` in the group-execute spot = setgid with group `x`.
- `T` (uppercase) in the other-execute spot = sticky bit set **but** other has no `x` — that's expected here.

```bash
[root@server ~]# su - alice -c 'touch /srv/projects/alice.txt'
[root@server ~]# ls -l /srv/projects
-rw-rw-r--. 1 alice devteam 0 Dec 17 23:56 alice.txt     ← group inherited from the directory
[root@server ~]# su - bob -c 'rm /srv/projects/alice.txt'
rm: cannot remove '/srv/projects/alice.txt': Operation not permitted   ← sticky bit
[root@server ~]# su - carol -c 'ls /srv/projects'
ls: cannot open directory '/srv/projects': Permission denied           ← carol isn't in devteam
```

> ⚠️ Common mistakes:
> - Setting `g+s` **after** files were created — existing files keep their old group. Fix them with `chgrp -R devteam /srv/projects`.
> - Forgetting that new group members must **log in again** before the group applies.
> - Expecting `chmod 0770 DIR` to clear setgid: GNU `chmod` **keeps** setuid/setgid on directories when you give a numeric mode with fewer than 5 digits. Remove them explicitly with `chmod g-s DIR` (or `chmod 00770 DIR`).

---

## 7.11 Quick Reference

| Task | Command |
|---|---|
| View permissions of file / directory itself | `ls -l FILE`, `ls -ld DIR` |
| Add / remove a permission | `chmod g+w FILE`, `chmod o-r FILE` |
| Set permissions exactly | `chmod u=rwx,g=rx,o= FILE` or `chmod 750 FILE` |
| Recursive change | `chmod -R g+rwX DIR` (`X` = x only on dirs/already-executable files) |
| Change owner / group / both | `chown USER FILE`, `chgrp GROUP FILE` or `chown :GROUP FILE`, `chown USER:GROUP FILE` |
| setuid / setgid / sticky | `chmod u+s`, `chmod g+s`, `chmod o+t` (octal 4 / 2 / 1 as the leading digit) |
| Shared group directory | `chown :GROUP DIR; chmod 2770 DIR` |
| Show / set umask | `umask`, `umask -S`, `umask 027` |
| Make umask permanent | `umask 027` in `~/.bashrc` (user) or `/etc/profile.d/*.sh` (all) |
| Octal values | r=4, w=2, x=1; setuid=4000, setgid=2000, sticky=1000 |

---
---

# Chapter 8 — Monitoring and Managing Linux Processes

## 8.1 What is a Process?

- A **process** is a running instance of a launched, executable program.
- Every new process is assigned a unique **process ID (PID)** for tracking and security.
- The **PID** and the **parent's process ID (PPID)** are elements of the new process environment.
- Any process may create a **child process**.
- **PID #1** is always `systemd` (the first process started by the kernel) — it replaced the SysV `init` process used up to RHEL 6.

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

### Job control commands
| Command | Effect |
|---|---|
| `cmd &` | Start in the background |
| `jobs` | List this shell's jobs (`+` = current, `-` = previous) |
| `fg %N` | Bring job N to the foreground |
| `bg %N` | Resume a stopped job N in the background |
| `Ctrl+Z` | Suspend the foreground job |
| `kill %N` | Send SIGTERM to job N (job number, not PID) |


## 8.6 Killing Processes — Signals

The `kill` command sends a **signal** to a process by PID number. Despite its name, `kill` can send **any** signal — not just those that terminate a program. List all available signal names/numbers with:

```bash
kill -l
#  1) SIGHUP     2) SIGINT    3) SIGQUIT   4) SIGILL    5) SIGTRAP
#  6) SIGABRT    7) SIGBUS    8) SIGFPE    9) SIGKILL  10) SIGUSR1
# 11) SIGSEGV   12) SIGUSR2  13) SIGPIPE  14) SIGALRM  15) SIGTERM
# ... (62 signals, numbered up to 64)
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

### More signals you should know
| # | Name | Sent by / meaning | Can the process catch or ignore it? |
|---|---|---|---|
| 1 | `SIGHUP` | Terminal hung up; by convention daemons **reload config** | Yes |
| 2 | `SIGINT` | Keyboard interrupt — **`Ctrl+C`** | Yes |
| 3 | `SIGQUIT` | `Ctrl+\` — quit and dump core | Yes |
| 9 | `SIGKILL` | Kill immediately, no cleanup | **No** |
| 15 | `SIGTERM` | Polite "please terminate" (default of `kill`) | Yes |
| 18 | `SIGCONT` | Continue a stopped process (what `fg`/`bg` send) | Always resumes |
| 19 | `SIGSTOP` | Stop (pause) the process | **No** |
| 20 | `SIGTSTP` | Keyboard stop — **`Ctrl+Z`** | Yes |

> 💡 `kill -l` lists **62** signals: 1–31 are the standard signals and 34–64 are real-time signals (32 and 33 are reserved by glibc, so the numbering goes up to 64).

> ⚠️ Escalate gently: `kill PID` (TERM) → wait a few seconds → `kill -9 PID` only if it's still there. A `SIGKILL`ed database or editor can't flush buffers or remove lock files.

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
| `d` or `s` | Change the refresh delay (default: 3 seconds) |
| `h` or `?` | Help for interactive keystrokes |
| `k` | Kill a process (prompts for PID + signal) |
| `r` | Renice a process |
| `M` / `Shift+M` | Sort by memory usage (descending) |
| `P` / `Shift+P` | Sort by CPU utilization (descending) |
| `n` | Change number of processes shown |
| `W` (`Shift+W`) | Write (save) the current display settings to `~/.config/procps/toprc` |
| `q` | Quit |
| `l`, `t`, `m` (lowercase) | Toggle the load / tasks+CPU / memory summary lines (uppercase `M`/`T` **sort** instead) |
| `Shift+H` | Toggle threads — show process summary vs individual threads |
| `u` / `U` | Show only one user's processes (effective user / any user ID) |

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

### Worked lab flow — `nice` + `renice` end-to-end
*(merged from the old Chapter 17 recap — this is now the single full version)*
```bash
[root@lab01 ~]# nice vim text &                # nice alone = +10
[1] 9182
[root@lab01 ~]# nice -n 5 vim text2 &          # explicit nice value 5
[2] 9190
[root@lab01 ~]# ps -o pid,ni,comm -p 9182,9190
    PID  NI COMMAND
   9182  10 vim
   9190   5 vim
[root@lab01 ~]# renice -n 19 -p 9182           # -n VALUE -p PID (both forms work: renice 19 9182)
9182 (process ID) old priority 10, new priority 19
[root@lab01 ~]# renice -n -5 -u karim           # root: change ALL of karim's processes, even negative
[root@lab01 ~]# top                             # press r → enter PID → enter new nice value
```

| Who | Start with `nice` | Change with `renice` |
|---|---|---|
| **root** | Any value `-20`…`19` | Raise **or lower** any process's value |
| **regular user** | `0`…`19` only | Only **raise** the value of **own** processes |

```bash
[user@host ~]$ renice -n -5 -p 4321
renice: failed to set priority for 4321 (process ID): Permission denied
```

> ⚠️ `nice -n vim text &` (no number) is wrong: `-n` needs a value, so it fails with `nice: invalid adjustment 'vim'`. Always write `nice -n 5 vim text &`.

---

## 8.10 Load Average & `uptime`

```bash
[user@host ~]$ uptime
 23:58:12 up 3 days,  4:12,  2 users,  load average: 2.92, 4.48, 5.20
[user@host ~]$ lscpu | grep '^CPU(s):'
CPU(s):              4
```
- The three numbers are the **1, 5 and 15-minute** load averages: the average number of processes that are **running or waiting for CPU** (plus processes in uninterruptible I/O sleep, state `D`).
- Divide by the number of CPUs to judge it: `2.92 / 4 ≈ 73%` busy now, `5.20 / 4 = 130%` 15 minutes ago (overloaded then, recovering now).
- The same numbers appear in the first line of `top`, and in `/proc/loadavg`.

**Process states (`STAT`/`S` column)**
| State | Meaning |
|---|---|
| `R` | Running or runnable (on CPU / in run queue) |
| `S` | Interruptible sleep (waiting for an event) |
| `D` | Uninterruptible sleep (usually waiting on I/O) |
| `T` | Stopped (e.g. `Ctrl+Z`) |
| `Z` | Zombie — finished but the parent hasn't collected its exit status |

---

## 8.11 Worked Example — Find and Tame a CPU Hog

```bash
[root@server ~]# (while true; do :; done) &           # simulate a runaway CPU loop
[1] 5122
[root@server ~]# ps aux --sort=-%cpu | head -n 3       # top CPU consumers
USER    PID %CPU %MEM    VSZ   RSS TTY   STAT START   TIME COMMAND
root   5122 99.6  0.0 224304  1792 pts/0 R    23:59   0:31 -bash
root    873  0.3  0.6 416220 25400 ?     Ssl  Dec14   4:02 /usr/bin/python3 -s /usr/sbin/tuned -l -P
[root@server ~]# renice -n 19 -p 5122                   # step 1: deprioritize
5122 (process ID) old priority 0, new priority 19
[root@server ~]# kill 5122                              # step 2: ask it to stop
[root@server ~]# jobs
[1]+  Terminated              ( while true; do
    :;
done )
[root@server ~]# pgrep -l -u bob ; pkill -u bob        # end every process of a user who left a mess
```

---

## 8.12 Quick Reference

| Task | Command |
|---|---|
| All processes (BSD / UNIX style) | `ps aux` / `ps -ef` |
| Custom columns, sorted | `ps -eo pid,ppid,user,ni,%cpu,%mem,comm --sort=-%cpu` |
| Process tree | `pstree -p`, `ps fax` |
| PIDs by name / user | `pgrep -l NAME`, `pgrep -u USER`, `pidof NAME` |
| Background / list / fg / bg | `cmd &`, `jobs`, `fg %N`, `bg %N` |
| Suspend / interrupt foreground | `Ctrl+Z` / `Ctrl+C` |
| Terminate (TERM) / force (KILL) | `kill PID` / `kill -9 PID` |
| Kill by name / by user | `pkill NAME`, `killall NAME`, `pkill -u USER` |
| Reload a daemon's config by signal | `kill -HUP PID` (prefer `systemctl reload`) |
| Live monitor | `top` (`P` CPU, `M` mem, `k` kill, `r` renice, `q` quit) |
| Load average | `uptime`, `cat /proc/loadavg` |
| Start with priority / change priority | `nice -n N CMD` / `renice -n N -p PID` |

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

## 9.9 Unit Types, Unit Files & More `systemctl`

**Common unit types**
| Extension | Unit type | Example |
|---|---|---|
| `.service` | A daemon or one-shot job | `sshd.service` |
| `.socket` | A socket that starts a service on first connection (socket activation) | `cockpit.socket` |
| `.target` | A group of units / a "runlevel"-like state | `multi-user.target`, `graphical.target` |
| `.timer` | Schedules another unit (systemd's cron) | `logrotate.timer` |
| `.mount` / `.automount` | A mount point managed by systemd | `tmp.mount` |
| `.path` | Starts a unit when a file/dir changes | `cups.path` |
| `.device`, `.swap`, `.slice`, `.scope` | Devices, swap areas, cgroup groupings | `dev-sda.device` |

**Where unit files live (highest precedence first)**
| Directory | Who writes it |
|---|---|
| `/etc/systemd/system/` | The **administrator** (your overrides and custom units) |
| `/run/systemd/system/` | Runtime / generated units (lost on reboot) |
| `/usr/lib/systemd/system/` | **Packages** (don't edit — see §18 for the override pattern) |

```bash
systemctl list-unit-files --type=service        # every installed service + enabled/disabled/static/masked
systemctl cat sshd.service                      # print the unit file(s) systemd actually uses
systemctl show sshd.service -p ExecStart -p Restart   # one or more properties
systemctl edit sshd.service                     # create a drop-in override in /etc/systemd/system/sshd.service.d/
systemctl daemon-reload                         # re-read unit files after editing them by hand
systemctl reload-or-restart httpd               # reload if supported, otherwise restart
systemctl enable --now httpd                    # enable at boot AND start now
systemctl disable --now httpd                   # disable at boot AND stop now
systemctl mask --now cups                       # stop and make it impossible to start
```

> ⚠️ `reload` only works if the unit defines `ExecReload` (e.g. `sshd`, `httpd`). Otherwise you get `Job type reload is not applicable` — use `restart` instead.

> ⚠️ **Stop vs disable vs mask:** `stop` = not running now (but may start at boot); `disable` = not started at boot (but can be started manually or pulled in as a dependency); `mask` = can't be started at all.

---

## 9.10 Worked Example — Make a Service Run Now and After Reboot

*Task: `chronyd` must be running and enabled; `cups` must be stopped and must never start.*

```bash
[root@server ~]# systemctl enable --now chronyd
Created symlink /etc/systemd/system/multi-user.target.wants/chronyd.service → /usr/lib/systemd/system/chronyd.service.
[root@server ~]# systemctl is-active chronyd; systemctl is-enabled chronyd
active
enabled
[root@server ~]# systemctl mask --now cups
Created symlink /etc/systemd/system/cups.service → /dev/null.
[root@server ~]# systemctl start cups
Failed to start cups.service: Unit cups.service is masked.
[root@server ~]# systemctl is-enabled cups
masked
```

> 💡 `enable` works by creating a **symlink** in a `*.target.wants/` directory — that's literally what "enabled" means. The `[Install]` section's `WantedBy=` line decides which target.

---

## 9.11 Quick Reference: Summary of `systemctl` Commands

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
| Enable/disable **and** start/stop in one step | `systemctl enable --now UNIT` / `systemctl disable --now UNIT` |
| Is it running? Is it enabled? | `systemctl is-active UNIT`, `systemctl is-enabled UNIT` |
| List loaded units / installed unit files | `systemctl list-units --type=service [--all]`, `systemctl list-unit-files` |
| Show the unit file(s) in use | `systemctl cat UNIT` |
| Create a drop-in override | `systemctl edit UNIT` |
| Re-read unit files after editing | `systemctl daemon-reload` |
| List failed units | `systemctl --failed` |

> 💡 On RHEL 9.2 and later, the `Loaded:` line of `systemctl status` says `preset: enabled` instead of `vendor preset: enabled` — same meaning.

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
- Required permission modes: **`600`** on the private key, **`644`** on the public key, **`700`** on `~/.ssh/` (see §10.9).
- RHEL 9 ships OpenSSH 8.7: with no `-t`, `ssh-keygen` creates an **RSA 3072-bit** key. `ssh-keygen -t ed25519` gives a smaller, faster modern key.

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
- If `-i` is omitted, `ssh-copy-id` copies the most recently modified `~/.ssh/id*.pub` key (e.g. `id_rsa.pub` or `id_ed25519.pub`).
- It appends the key to `~/.ssh/authorized_keys` of the remote user and fixes that file's permissions.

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
# in vim: :wq
sshd -t                    # check syntax first — no output = OK
systemctl reload sshd
```

> ⚠️ **RHEL 9 default:** `PermitRootLogin` is **not** `yes`. The built-in default is **`prohibit-password`** — root may log in with an **SSH key**, but **not with a password**. (If you ticked "Allow root SSH login with password" in the installer, Anaconda adds a drop-in file under `/etc/ssh/sshd_config.d/` that sets it to `yes`.) Values: `yes`, `no`, `prohibit-password`, `forced-commands-only`.

> ⚠️ **First match wins** in `sshd_config`: `Include /etc/ssh/sshd_config.d/*.conf` is near the **top** of the file, so a setting in a drop-in file beats the same setting further down in `sshd_config`. If your edit "does nothing", check `grep -r PermitRootLogin /etc/ssh/sshd_config.d/` and verify the effective value with **`sshd -T | grep -i permitrootlogin`**.

```bash
[root@server ~]# sshd -t                                   # syntax-check the config before reloading
[root@server ~]# sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
permitrootlogin prohibit-password
passwordauthentication yes
```

---

## 10.7 Passphrase-Protected Keys — `ssh-agent` & `ssh-add`

A private key can be protected by a **passphrase**. `ssh-agent` holds the **decrypted** key in memory so you type the passphrase **once per session**, not on every connection.

```bash
[user@host ~]$ ssh-keygen -f ~/.ssh/key-with-pass -t ed25519      # enter a passphrase when asked
[user@host ~]$ ssh-copy-id -i ~/.ssh/key-with-pass.pub user@remotehost
[user@host ~]$ eval $(ssh-agent)                                  # start an agent for this shell
Agent pid 1729
[user@host ~]$ ssh-add ~/.ssh/key-with-pass                       # add the key (asks for the passphrase once)
Enter passphrase for /home/user/.ssh/key-with-pass:
Identity added: /home/user/.ssh/key-with-pass (user@host)
[user@host ~]$ ssh-add -l                                         # list keys held by the agent
256 SHA256:Yt0eZ...q8 user@host (ED25519)
[user@host ~]$ ssh -i ~/.ssh/key-with-pass user@remotehost        # no passphrase prompt now
[user@host ~]$ ssh-add -D                                         # remove all keys from the agent
```

| Command | Purpose |
|---|---|
| `ssh-keygen -t ed25519` / `-t rsa -b 4096` | Choose key type (RHEL 9's OpenSSH 8.7 defaults to RSA 3072 when `-t` is omitted) |
| `ssh-keygen -f PATH` | Key file name |
| `ssh-keygen -p -f KEY` | Change/add a passphrase on an existing key |
| `ssh-keygen -R HOST` | Remove a host's old key from `~/.ssh/known_hosts` |
| `eval $(ssh-agent)` | Start an agent and export its env variables |
| `ssh-add [KEY]` / `ssh-add -l` / `ssh-add -D` | Add / list / delete agent keys |

> 💡 In a GNOME desktop session an agent is already running, so `ssh-add` alone works.

---

## 10.8 Client Configuration — `~/.ssh/config` and `ssh -o`

`~/.ssh/config` sets per-host defaults so long commands become short aliases:

```
# ~/.ssh/config   (mode 600)
Host servera
    HostName servera.lab.example.com
    User student
    Port 22
    IdentityFile ~/.ssh/lab_ed25519

Host db-*
    User dbadmin
    StrictHostKeyChecking accept-new

Host *
    ServerAliveInterval 60
```
```bash
[user@host ~]$ ssh servera          # = ssh -i ~/.ssh/lab_ed25519 -p 22 student@servera.lab.example.com
```

| Keyword | Meaning |
|---|---|
| `Host` | Pattern(s) this block applies to (the name you type) |
| `HostName` | Real hostname or IP to connect to |
| `User` / `Port` | Remote username / port |
| `IdentityFile` | Private key to use |
| `StrictHostKeyChecking` | `yes` (refuse unknown keys), `accept-new` (auto-accept new, refuse changed), `no` (lab only!) |
| `ServerAliveInterval` | Send keep-alives every N seconds |

- Precedence: **command line** → `~/.ssh/config` → `/etc/ssh/ssh_config` (and `/etc/ssh/ssh_config.d/`). For each option, the **first** value found wins, so put specific `Host` blocks **above** `Host *`.
- **`-o`** sets any config option for one command:
```bash
ssh -o StrictHostKeyChecking=accept-new root@10.0.0.5
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no user@host   # force password login (testing)
ssh -o ConnectTimeout=5 user@host hostname
ssh -p 2222 -i ~/.ssh/other_key user@host                                         # common short options
```

---

## 10.9 Host Keys, `known_hosts` & Permission Troubleshooting

```bash
[user@host ~]$ ssh user@serverb
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
...
Offending ED25519 key in /home/user/.ssh/known_hosts:3
Host key verification failed.
[user@host ~]$ ssh-keygen -R serverb          # remove the stale entry (only if the change is expected, e.g. reinstall)
```

**Required permissions for key login (sshd's `StrictModes yes` checks these on the server):**
| Path (on the server, in the target user's home) | Mode |
|---|---|
| `~` (home directory) | not writable by group/other (e.g. `700` or `755`) |
| `~/.ssh/` | `700` |
| `~/.ssh/authorized_keys` | `600` |
| Private key on the **client** | `600` (otherwise: `UNPROTECTED PRIVATE KEY FILE!` and the key is ignored) |

> 💡 Debug a failing login from the client with **`ssh -v user@host`** (`-vvv` for more), and on the server with `journalctl -u sshd` or `tail /var/log/secure`.

---

## 10.10 Worked Example — Key-Only Login, No Root Over SSH

```bash
# On the client, as student
[student@workstation ~]$ ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519      # -N '' = empty passphrase
[student@workstation ~]$ ssh-copy-id student@servera
[student@workstation ~]$ ssh student@servera hostname                         # no password prompt
servera.lab.example.com

# On the server, as root
[root@servera ~]# cat > /etc/ssh/sshd_config.d/00-hardening.conf << 'EOF'
PermitRootLogin no
PasswordAuthentication no
EOF
[root@servera ~]# sshd -t && systemctl reload sshd
[root@servera ~]# sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication)'
permitrootlogin no
passwordauthentication no

# Back on the client
[student@workstation ~]$ ssh root@servera
root@servera: Permission denied (publickey,gssapi-keyex,gssapi-with-mic).
```

> ⚠️ Before disabling `PasswordAuthentication`, **keep a second session open** and test key login in a new terminal. Otherwise one typo can lock you out of a remote machine.

> ⚠️ Name drop-in files so they sort **before** any file that sets the same option (e.g. `01-...` beats `50-redhat.conf`), because the first value read wins.

---

## 10.11 Quick Reference

| Task | Command |
|---|---|
| Log in / run one remote command | `ssh user@host`, `ssh user@host CMD` |
| Use a specific key / port | `ssh -i KEY -p PORT user@host` |
| One-off option | `ssh -o Option=value user@host` |
| Verbose debugging | `ssh -v user@host` |
| Generate a key pair | `ssh-keygen [-t ed25519] [-f FILE] [-N 'pass']` |
| Copy public key to server | `ssh-copy-id [-i KEY.pub] user@host` |
| Start agent / add key / list | `eval $(ssh-agent)`, `ssh-add KEY`, `ssh-add -l` |
| Remove stale host key | `ssh-keygen -R host` |
| Per-host client settings | `~/.ssh/config` |
| Server config + drop-ins | `/etc/ssh/sshd_config`, `/etc/ssh/sshd_config.d/*.conf` |
| Test config / show effective config | `sshd -t` / `sshd -T` |
| Apply server changes | `systemctl reload sshd` |
| Block root / passwords | `PermitRootLogin no`, `PasswordAuthentication no` |

---
---

# Chapter 11 — System Logging & Time Management

## 11.1 System Logging Overview

- Processes and the operating system **kernel** record a log of events that happen. These logs are used to **audit the system** and **troubleshoot problems**.
- Many systems record logs of events in **text files** kept in the **`/var/log`** directory. These can be inspected with normal text utilities such as `less` and `tail`.
- In RHEL 9, syslog messages are handled by **two services**:

| Service | Role |
|---|---|
| **`systemd-journald`** | Part of `systemd`: **collects** messages from the kernel, early boot, services' stdout/stderr and syslog, and stores them in a structured, indexed binary **journal** (read with `journalctl`). It also forwards messages to rsyslog |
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

### Sending test messages — `logger`
```bash
[root@host ~]# logger -p local7.notice "Log entry created on host"
[root@host ~]# tail -n 1 /var/log/messages
Dec 17 23:59:59 host root[7023]: Log entry created on host
[root@host ~]# logger -p authpriv.warning "auth test"       # should land in /var/log/secure, not messages
```
> 💡 `logger` is the quickest way to **prove a new rsyslog rule works**: add the rule, `systemctl restart rsyslog`, send a message with the matching facility/priority, then `tail` the destination file.

**Custom rule as a drop-in** (preferred over editing `rsyslog.conf`):
```bash
[root@host ~]# echo '*.debug /var/log/messages-debug' > /etc/rsyslog.d/debug.conf
[root@host ~]# systemctl restart rsyslog
[root@host ~]# logger -p user.debug "Debug Message Test"
[root@host ~]# tail -n 1 /var/log/messages-debug
Dec 18 00:00:05 host root[7101]: Debug Message Test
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

**More `journalctl` filters**
```bash
journalctl -u sshd.service --since today          # one unit, since midnight
journalctl -b                                     # current boot only
journalctl -b -1 -p err                           # errors from the PREVIOUS boot (needs persistent journal)
journalctl --list-boots                           # boots stored in the journal
journalctl -o verbose _COMM=sshd                  # all fields of each entry; filter by command name
journalctl --since "2026-12-17 09:00" --until "2026-12-17 10:00"
journalctl _SYSTEMD_UNIT=sshd.service _PID=1182   # several field matches = AND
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
Save (`:wq`), then **restart journald** — only then does it log persistently under `/var/log/journal/`:

```bash
[root@host ~]# systemctl restart systemd-journald     # REQUIRED — journald only reads journald.conf at start
[root@host ~]# ls /var/log/journal/
4ec03abd2f7b40118b1b357f479b3112                    # one directory per machine-id
[root@host ~]# journalctl --list-boots | tail -n 2
```

| `Storage=` value | Behaviour |
|---|---|
| `persistent` | Store in `/var/log/journal/` (creates the directory if missing) |
| `volatile` | Store only in `/run/log/journal/` (lost on reboot) |
| `auto` (default) | Persistent **if** `/var/log/journal/` exists, otherwise volatile |
| `none` | Don't store; only forward (e.g. to rsyslog) |

> ⚠️ Two common misses: (1) forgetting `systemctl restart systemd-journald` after editing the file; (2) editing the commented `#Storage=auto` line without removing the `#`. With `Storage=auto`, simply creating `/var/log/journal` (owner `root:systemd-journal`, mode `2755`) and restarting journald (or `journalctl --flush`) is also enough.

> 💡 Drop-in alternative that survives package updates: `/etc/systemd/journald.conf.d/persist.conf` containing `[Journal]` and `Storage=persistent`.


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


> ⚠️ `timedatectl set-time` fails while NTP sync is on: `Failed to set time: Automatic time synchronization is enabled`. Run `timedatectl set-ntp false` first (and `set-ntp true` afterwards).

---

## 11.9 Network Time with `chronyd`

RHEL 9 synchronizes the clock with **`chronyd`** (package `chrony`), configured in **`/etc/chrony.conf`**.

```bash
[root@host ~]# grep -E '^(server|pool)' /etc/chrony.conf
pool 2.rhel.pool.ntp.org iburst
```
| Directive | Meaning |
|---|---|
| `server HOST iburst` | Use one specific NTP server; `iburst` sends a quick burst of requests at startup to sync faster |
| `pool NAME iburst` | Use several servers resolved from a pool DNS name |
| `driftfile` | Where chronyd records the clock's drift rate |
| `makestep 1.0 3` | Step (jump) the clock if it is off by >1 s during the first 3 updates |

**Point the system at a classroom/company time server:**
```bash
[root@host ~]# vim /etc/chrony.conf          # comment out "pool ..." and add:
server classroom.example.com iburst
[root@host ~]# systemctl restart chronyd
[root@host ~]# chronyc sources -v
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* classroom.example.com         2   6    17    30   +2µs[ +14µs] +/-  301µs
[root@host ~]# timedatectl | grep synchronized
System clock synchronized: yes
```
- **`^*`** = the source chronyd is currently synced to (`^` = server, `*` = selected). `^?` = unreachable/unusable.
- `chronyc tracking` shows the current offset and stratum.
- `timedatectl set-ntp true` enables and starts `chronyd`; `set-ntp false` stops and disables it.

---

## 11.10 Worked Example — Persistent Journal, Time Zone and NTP

```bash
[root@server ~]# mkdir -p /etc/systemd/journald.conf.d
[root@server ~]# printf '[Journal]\nStorage=persistent\n' > /etc/systemd/journald.conf.d/persist.conf
[root@server ~]# systemctl restart systemd-journald
[root@server ~]# ls -d /var/log/journal/*/
/var/log/journal/4ec03abd2f7b40118b1b357f479b3112/
[root@server ~]# timedatectl set-timezone Africa/Cairo
[root@server ~]# sed -i 's/^pool /#pool /' /etc/chrony.conf
[root@server ~]# echo 'server classroom.example.com iburst' >> /etc/chrony.conf
[root@server ~]# systemctl enable --now chronyd; systemctl restart chronyd
[root@server ~]# chronyc sources | tail -n 1
^* classroom.example.com         2   6    17     4   +11us[  +21us] +/- 1036us
[root@server ~]# logger -p user.notice "lab check: journal persistent, NTP ok"
[root@server ~]# journalctl -n 1 --no-pager
Dec 18 00:10:03 server root[7302]: lab check: journal persistent, NTP ok
# after a reboot:
[root@server ~]# journalctl --list-boots | wc -l      # more than 1 line → journal survived the reboot
2
```

---

## 11.11 Quick Reference: Logging & Time Commands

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
| `journalctl -b [-1]` / `--list-boots` | Current (previous) boot / list stored boots |
| `systemctl restart systemd-journald` | Apply `journald.conf` changes (e.g. `Storage=persistent`) |
| `logger -p FACILITY.PRIORITY "msg"` | Send a test syslog message |
| `systemctl restart rsyslog` | Apply `/etc/rsyslog.conf` / `/etc/rsyslog.d/*.conf` changes |
| `timedatectl set-timezone ZONE` | Set the time zone |
| `timedatectl set-ntp true\|false` | Enable/disable NTP sync (chronyd) |
| `chronyc sources -v` / `chronyc tracking` | Check NTP sources / sync state |
| `/etc/chrony.conf` → `server HOST iburst` | Configure an NTP server |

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

> **Important:** In **RHEL 9**, NetworkManager saves new profiles in the INI-style **key-file** format under `/etc/NetworkManager/system-connections/` (RHEL 8 still defaulted to `ifcfg`). The old `ifcfg` format in `/etc/sysconfig/network-scripts/` is **deprecated** — existing `ifcfg` files are still read for compatibility, and `nmcli con migrate` (RHEL 9.3+) converts them.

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

### Sample DHCP (`method=auto`) connection file, bound to a MAC address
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

### Sample static IPv4 connection file
```ini
[connection]
id=static-ens3
type=ethernet
interface-name=ens3
autoconnect=true

[ipv4]
method=manual
address1=172.25.0.10/24,172.25.0.254
dns=172.25.254.254;
dns-search=example.com;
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
- Test name resolution the same way applications do — `/etc/hosts` first, then DNS (order set by `hosts:` in `/etc/nsswitch.conf`):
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
> ⚠️ This sample has **both** `domain` and `search` — only the **last** one in the file takes effect (here `search example.com`).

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

getent hosts classroom.example.com     # full resolver chain per nsswitch.conf: /etc/hosts, then DNS
```
- **`host`** and **`dig`** query DNS directly and do **not** consult `/etc/hosts`.
- **`getent hosts`** goes through the full stub-resolver chain (as configured in `nsswitch.conf`), so it *does* pick up `/etc/hosts` entries.

---
## 12.13 Worked Example — Static IPv4 Profile, DNS and Hostname

*Task: on `ens4`, create profile `static-ens4` with `172.25.250.11/24`, gateway `172.25.250.254`, DNS `172.25.250.254`, search domain `lab.example.com`; set hostname `servera.lab.example.com`; add a local name `cache` for `172.25.250.20`.*

```bash
[root@servera ~]# nmcli con add con-name static-ens4 type ethernet ifname ens4 \
    ipv4.method manual ipv4.addresses 172.25.250.11/24 ipv4.gateway 172.25.250.254 \
    ipv4.dns 172.25.250.254 ipv4.dns-search lab.example.com connection.autoconnect yes
Connection 'static-ens4' (2c1d...) successfully added.
[root@servera ~]# nmcli con up static-ens4
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/5)
[root@servera ~]# ip -br addr show ens4
ens4             UP             172.25.250.11/24 fe80::5054:ff:fe00:fa0b/64
[root@servera ~]# ip route | grep default
default via 172.25.250.254 dev ens4 proto static metric 100
[root@servera ~]# cat /etc/resolv.conf
# Generated by NetworkManager
search lab.example.com
nameserver 172.25.250.254
[root@servera ~]# hostnamectl set-hostname servera.lab.example.com
[root@servera ~]# echo '172.25.250.20  cache.lab.example.com  cache' >> /etc/hosts
[root@servera ~]# getent hosts cache
172.25.250.20   cache.lab.example.com cache
[root@servera ~]# cat /etc/NetworkManager/system-connections/static-ens4.nmconnection
[connection]
id=static-ens4
uuid=2c1d...
type=ethernet
interface-name=ens4

[ipv4]
address1=172.25.250.11/24,172.25.250.254
dns=172.25.250.254;
dns-search=lab.example.com;
method=manual
...
```

> 💡 In the key file NetworkManager writes the gateway **after the address** (`address1=IP/PREFIX,GATEWAY`) — the separate `gateway=` key shown in §12.11 is also accepted when you write files by hand.

> ⚠️ Common mistakes:
> - Setting `ipv4.addresses` but leaving `ipv4.method auto` → you get **both** the DHCP address and the static one.
> - Changing a profile with `nmcli con mod` and forgetting **`nmcli con up NAME`** (or a reboot) — modifications to an active profile are **saved but not applied** until it's re-activated.
> - Doing network changes over SSH on the same interface without a console fallback.

---

## 12.14 Quiz — Describe Networking Concepts (with Answers)

1. What is the size, in bits, of an IPv4 address? → **32**
2. Which term determines how many leading bits in the IP address contribute to its network address? → **netmask**
3. Which address represents a valid IPv4 *host* address on the `192.168.1.0/24` network? → **192.168.1.188** (`.0` = network addr, `.255` = broadcast addr, `.256` is invalid)
4. Which number is the size, in bits, of an IPv6 address? → **128**
5. Which address does **not** represent a valid IPv6 address? → **`2001:db8::7::2`** (uses `::` twice — only ONE `::` is allowed per address)
6. Which term refers to the ability of one system to send traffic to a special IP address that multiple systems receive? → **multicast**

---

## 12.15 Quick Reference: Networking Commands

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


### Listing, verbose output and extracting to another directory
```bash
[root@host ~]# tar -tvf /root/etc.tar | head -n 3        # -t list, -v long format
drwxr-xr-x root/root         0 2026-12-17 10:02 etc/
-rw-r--r-- root/root       583 2026-12-01 09:13 etc/fstab
-rw-r--r-- root/root        44 2026-12-01 09:13 etc/hostname
[root@host ~]# tar -xf /root/etc.tar -C /tmp/restore     # -C = change to this directory before extracting
[root@host ~]# tar -xf /root/etc.tar etc/fstab           # extract only one member
```

> ⚠️ `tar` strips the leading `/` from member names (`tar: Removing leading '/' from member names`). That's a safety feature: archives always extract **relative to the current directory** (or `-C`), never on top of the real `/etc` by accident.

**Preserving metadata**
| Option | Preserves |
|---|---|
| `-p` | Permissions (default when root extracts) |
| `--xattrs` | Extended attributes |
| `--acls` | POSIX ACLs (see §20.4) |
| `--selinux` | SELinux contexts |

```bash
[root@host ~]# tar --acls --selinux --xattrs -czf /root/web.tar.gz /var/www
```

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

> 💡 Modern GNU tar **auto-detects** compression when extracting or listing, so `tar -xf etc_backup.tar.xz` works without `-J`. You still need the right letter when **creating** (or use `-a`/`--auto-compress`, which picks the method from the file extension: `tar -caf backup.tar.xz etc`).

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

> 💡 On RHEL 9, `scp` uses the **SFTP protocol** under the hood by default (the old SCP/RCP protocol is deprecated because of how it handled remote file names). Usage is unchanged; `scp -O` forces the legacy protocol if an old server needs it.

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
[user@host ~]$ scp -r root@remotehost:/var/log /tmp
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

## 13.6 Synchronizing Files Efficiently — `rsync`

`rsync` copies only the **differences** between source and destination, so repeated syncs of big trees are fast. It works locally or over SSH.

| Option | Meaning |
|---|---|
| `-a` | **Archive** mode = `-rlptgoD`: recursive, keep symlinks, permissions, times, group, owner, device files |
| `-v` | Verbose (list files) |
| `-n` | **Dry run** — show what would happen, change nothing |
| `-z` | Compress during transfer |
| `-A` / `-X` | Also preserve **ACLs** / **extended attributes** (incl. SELinux contexts) |
| `--delete` | Delete files in the destination that no longer exist in the source (true mirror) |
| `-e ssh` / `-e 'ssh -p 2222'` | Remote shell to use (ssh is the default) |

```bash
[root@host ~]# rsync -av /var/log /tmp            # → creates /tmp/log/...   (copies the DIRECTORY)
[root@host ~]# rsync -av /var/log/ /tmp           # → copies the CONTENTS of log into /tmp
[root@host ~]# rsync -avz /var/www/ root@serverb:/var/www/          # local → remote over SSH
[root@host ~]# rsync -av root@serverb:/var/log/ /backup/serverb-logs/   # remote → local
[root@host ~]# rsync -avn --delete /srv/data/ /mnt/backup/data/     # preview a mirror first...
[root@host ~]# rsync -av  --delete /srv/data/ /mnt/backup/data/     # ...then run it
```

> ⚠️ **The trailing slash on the SOURCE matters:**
> - `rsync -a dir /dest` → `/dest/dir/...`
> - `rsync -a dir/ /dest` → `/dest/...` (contents only)
>
> A trailing slash on the **destination** makes no difference.

> ⚠️ `--delete` with the wrong source path can wipe the destination. Always do a `-n` dry run first.

> 💡 `rsync` must be installed on **both** ends for remote syncs (`dnf install rsync`).

---

## 13.7 Worked Example — Back Up `/etc`, Ship It, Restore One File

```bash
[root@servera ~]# tar -czf /root/etc-$(date +%F).tar.gz /etc 2>/dev/null
[root@servera ~]# ls -lh /root/etc-*.tar.gz
-rw-r--r--. 1 root root 5.6M Dec 18 00:15 /root/etc-2026-12-18.tar.gz
[root@servera ~]# tar -tzf /root/etc-2026-12-18.tar.gz | grep -c .        # count entries
1874
[root@servera ~]# scp /root/etc-2026-12-18.tar.gz root@serverb:/backup/
etc-2026-12-18.tar.gz                         100% 5732KB  98.4MB/s   00:00
[root@servera ~]# rsync -av /etc/ root@serverb:/backup/etc-mirror/         # incremental mirror too
sent 28,412,302 bytes  received 39,511 bytes  18,967,875.33 bytes/sec
# --- later: restore only /etc/hosts into a scratch dir and compare ---
[root@servera ~]# mkdir /tmp/restore
[root@servera ~]# tar -xzf /root/etc-2026-12-18.tar.gz -C /tmp/restore etc/hosts
[root@servera ~]# diff /tmp/restore/etc/hosts /etc/hosts && echo "identical"
identical
```

---

## 13.8 Quick Reference

| Task | Command |
|---|---|
| Create archive (none / gzip / bzip2 / xz) | `tar -cf`, `tar -czf`, `tar -cjf`, `tar -cJf` `ARCHIVE FILES...` |
| List contents | `tar -tvf ARCHIVE` |
| Extract (here / into DIR) | `tar -xf ARCHIVE`, `tar -xf ARCHIVE -C DIR` |
| Extract one member | `tar -xf ARCHIVE path/in/archive` |
| Keep ACLs/SELinux/xattrs | `tar --acls --selinux --xattrs ...` |
| Compress / decompress a single file | `gzip`/`gunzip`, `bzip2`/`bunzip2`, `xz`/`unxz` |
| Keep the original when compressing | `gzip -k FILE` (same `-k` for bzip2/xz) |
| Copy to / from remote | `scp FILE user@host:/path`, `scp user@host:/path .` |
| Copy a directory to remote | `scp -r DIR user@host:/path` |
| Interactive transfer | `sftp user@host` → `get`, `put`, `ls`/`lls`, `cd`/`lcd` |
| Sync (archive, verbose) | `rsync -av SRC/ DEST/` |
| Sync over SSH | `rsync -avz SRC/ user@host:/DEST/` |
| Mirror (delete extras) — dry run first | `rsync -avn --delete SRC/ DEST/` |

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

> 💡 The `coreutils-8.30-4.el8` filename above is a RHEL **8** example (`el8`); on RHEL 9 you'd see something like `coreutils-8.32-35.el9.x86_64.rpm`.

### Downloading an RPM package directly

An RPM package can be fetched from a repository URL with `wget` before installing it manually:
```bash
[root@server ~]# wget https://dl.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/Packages/s/sysstat-12.5.4-3.el9.x86_64.rpm
```
> 💡 Rocky Linux is a RHEL rebuild, so its RPMs work for this demo. On a real RHEL system, use **`dnf download sysstat`** (from `dnf-plugins-core`) to fetch the RPM from your configured, signed repositories.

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
| **AppStream** | Applications, languages and tools: mostly **non-modular RPMs** (e.g. `bind`, `cmake`, `cups`, `gcc`, `httpd`) plus **module streams** for alternative versions (RHEL 9 examples: `nodejs:20`, `postgresql:15`, `php:8.2` — see §14.9; `postgresql:9.6`/`mariadb:10.3` were RHEL 8 streams) |

> ⚠️ **Important:** **Both** `BaseOS` and `AppStream` are a **necessary part** of a Red Hat Enterprise Linux 9 system — a complete package set requires both repos configured/enabled.

### Creating local YUM repositories (e.g. from mounted install media)

```bash
mount /dev/sr0 /media                  # mount the installation DVD (read-only)
# or, for an ISO FILE: mount -o loop /root/rhel-9.4-x86_64-dvd.iso /media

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
yum help                       # displays usage information
yum list 'http*'               # installed/available packages matching a glob pattern
yum search web server          # name + summary only; package must match ALL keywords
yum search all 'web server'    # also descriptions + URLs; package may match ANY keyword
```

| Command | Searches in | Keyword logic |
|---|---|---|
| `yum help` | — | Displays usage information |
| `yum list [PATTERN]` | Package **names** (glob) | Installed + available |
| `yum search KEYWORD...` | Package **name and summary** only | **All** keywords must match (AND) |
| `yum search all KEYWORD...` (= `--all`) | Name, summary, **description and URL** | **Any** keyword may match (OR) — more results |

> 💡 Use plain `search` first for precise hits; switch to `search all` when the word you know only appears in the long description (e.g. `yum search all 'web server'` finds `httpd`, whose summary is just "Apache HTTP Server").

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
yum                      # with no arguments: prints the DNF command list (abridged)
# List of Main Commands:
# alias  autoremove  check  check-update  clean  deplist  distro-sync  downgrade
# group  help  history  info  install  list  makecache  mark  module  provides
# reinstall  remove  repoinfo  repolist  repoquery  search  shell  swap
# updateinfo  upgrade  upgrade-minimal
# List of Plugin Commands:
# builddep  changelog  config-manager  copr  debug-dump  download  needs-restarting ...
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

## 14.8 Package Groups — `dnf group`

A **group** is a named set of packages installed together (e.g. "Development Tools", "Server with GUI"). Groups contain **mandatory**, **default** and **optional** packages; a plain install pulls in mandatory + default.

```bash
[root@host ~]# dnf group list
Available Environment Groups:
   Server with GUI
   Server
   Minimal Install
   ...
Installed Environment Groups:
   Server
Available Groups:
   Container Management
   Development Tools
   RPM Development Tools
   System Tools
   ...
[root@host ~]# dnf group list hidden                    # include groups not normally shown
[root@host ~]# dnf group info "Development Tools"
Group: Development Tools
 Description: A basic development environment.
 Mandatory Packages:
   autoconf
   automake
   gcc
   ...
 Default Packages:
   ...
 Optional Packages:
   ...
[root@host ~]# dnf group install "Development Tools"
[root@host ~]# dnf install @development                 # same, using the group ID with @
[root@host ~]# dnf group remove "Development Tools"
```

> 💡 Environment groups (like "Server with GUI") are sets of groups. `dnf group install "Server with GUI"` turns a minimal server into a GUI server; then `systemctl set-default graphical.target`.

---

## 14.9 Modules & Application Streams — `dnf module`

AppStream can ship **several versions** of the same software side by side as **module streams** (e.g. `nodejs:18` and `nodejs:20`). Only **one stream** of a module can be enabled at a time. A **profile** is a predefined set of packages inside a stream (e.g. `server`, `client`, `minimal`).

> 💡 RHEL 9 changed the model: the **default version** of most software ships as **plain RPMs** (no module needed). Modules in RHEL 9 are used for **alternative versions** added in later minor releases (e.g. `postgresql:15`, `nodejs:20`, `php:8.2`, `maven:3.9`). So on RHEL 9, `dnf module list` is much shorter than on RHEL 8.

```bash
[root@host ~]# dnf module list
Name        Stream    Profiles                                  Summary
maven       3.8       common [d]                                Java project management and project comprehension tool
nginx       1.22      common [d]                                nginx webserver
nodejs      18        common [d], development, minimal, s2i     Javascript runtime
nodejs      20        common [d], development, minimal, s2i     Javascript runtime
php         8.1       common [d], devel, minimal                PHP scripting language
postgresql  15        client, server [d]                        PostgreSQL server and client module
...
Hint: [d]efault, [e]nabled, [x]disabled, [i]nstalled

[root@host ~]# dnf module info nodejs:20                   # streams, profiles, packages
[root@host ~]# dnf module enable nodejs:20                 # make stream 20 the source of nodejs packages
[root@host ~]# dnf module install nodejs:20/minimal        # enable + install with the "minimal" profile
[root@host ~]# dnf module list --enabled
nodejs      20 [e]    common [d], development, minimal [i], s2i   Javascript runtime
[root@host ~]# dnf module remove nodejs                     # remove the installed profile's packages
[root@host ~]# dnf module reset nodejs                      # back to the initial state (no stream enabled)
```

**Switching streams** (e.g. 18 → 20):
```bash
dnf module remove nodejs     # 1. remove packages from the old stream
dnf module reset nodejs      # 2. reset the module
dnf module enable nodejs:20  # 3. enable the new stream
dnf distro-sync              # 4. sync installed packages to the new stream
```

| Command | Purpose |
|---|---|
| `dnf module list [NAME]` | Show modules, streams, profiles and their state |
| `dnf module info NAME:STREAM` | Details of a stream |
| `dnf module enable NAME:STREAM` | Enable a stream (no install) |
| `dnf module install NAME:STREAM[/PROFILE]` | Enable + install a profile |
| `dnf module remove NAME` | Remove the installed profile's packages |
| `dnf module reset NAME` | Clear enabled/disabled state |
| `dnf module disable NAME` | Hide all streams of the module |

> ⚠️ Enabling a second stream of a module that already has another stream enabled fails — you must `reset` first.

---

## 14.10 Transaction History — `dnf history`

```bash
[root@host ~]# dnf history
ID     | Command line             | Date and time    | Action(s)      | Altered
--------------------------------------------------------------------------------
     7 | install httpd            | 2026-12-17 21:10 | Install        |   11
     6 | remove nano              | 2026-12-17 20:58 | Removed        |    1
     5 | group install Developmen | 2026-12-16 18:02 | Install        |   52
...
[root@host ~]# dnf history info 7              # exactly which packages transaction 7 touched
[root@host ~]# dnf history undo 7              # reverse transaction 7 (here: remove the 11 httpd packages)
[root@host ~]# dnf history redo 7              # do it again
[root@host ~]# dnf history rollback 5          # undo everything AFTER transaction 5
[root@host ~]# dnf history list httpd          # transactions that involved httpd
```
- History is stored in `/var/lib/dnf/history.sqlite`; the plain-text log is `/var/log/dnf.rpm.log` (one line per package installed/removed).

> ⚠️ `undo` of an **update** needs the **old** package versions to still be available in an enabled repo — otherwise it fails.

---

## 14.11 Configuring Repositories, GPG Keys & Subscriptions

### Registering with Red Hat (CDN repos)
```bash
[root@host ~]# subscription-manager register --username=USER    # asks for the password
[root@host ~]# subscription-manager status
[root@host ~]# subscription-manager repos --list-enabled
[root@host ~]# subscription-manager repos --enable codeready-builder-for-rhel-9-x86_64-rpms
```
- Red Hat CDN repos are written to **`/etc/yum.repos.d/redhat.repo`** — managed by `subscription-manager`, don't edit it by hand.

### Adding a third-party / lab repo — `dnf config-manager`
`dnf config-manager` comes from **`dnf-plugins-core`** (installed by default on most RHEL 9 installs).
```bash
[root@host ~]# dnf config-manager --add-repo="http://content.example.com/rhel9.0/x86_64/dvd/BaseOS"
Adding repo from: http://content.example.com/rhel9.0/x86_64/dvd/BaseOS
[root@host ~]# cat /etc/yum.repos.d/content.example.com_rhel9.0_x86_64_dvd_BaseOS.repo
[content.example.com_rhel9.0_x86_64_dvd_BaseOS]
name=created by dnf config-manager from http://content.example.com/rhel9.0/x86_64/dvd/BaseOS
baseurl=http://content.example.com/rhel9.0/x86_64/dvd/BaseOS
enabled=1
[root@host ~]# dnf config-manager --set-disabled content.example.com_rhel9.0_x86_64_dvd_BaseOS
[root@host ~]# dnf config-manager --set-enabled  content.example.com_rhel9.0_x86_64_dvd_BaseOS
[root@host ~]# dnf --disablerepo='*' --enablerepo=Local_BaseOS install tree     # one command, one repo
[root@host ~]# dnf repolist all                    # enabled AND disabled repos
```

> ⚠️ **Exam trap:** the repo file created by `--add-repo` has **no `gpgcheck` line**, so the global default from **`/etc/dnf/dnf.conf` (`gpgcheck=1`)** applies. Installing from that repo then fails with `GPG check FAILED` / `Public key for ... is not installed`. Fix it one of two ways:
> - import the right key (`rpm --import URL`) or add `gpgkey=URL` to the repo file (preferred), **or**
> - add `gpgcheck=0` to the repo file (only if the task explicitly allows it).

### Importing GPG keys
```bash
[root@host ~]# rpm --import http://content.example.com/rhel9.0/x86_64/dvd/RPM-GPG-KEY-redhat-release
[root@host ~]# rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release   # Red Hat's keys are shipped here
[root@host ~]# rpm -q gpg-pubkey --qf '%{NAME}-%{VERSION}-%{RELEASE}\t%{SUMMARY}\n'
gpg-pubkey-fd431d51-4ae0493b	Red Hat, Inc. (release key 2) <security@redhat.com> public key
gpg-pubkey-5a6340b3-6229229e	Red Hat, Inc. (auxiliary key 3) <security@redhat.com> public key
[root@host ~]# rpm -K package.rpm         # verify a downloaded package's signature + digests
package.rpm: digests signatures OK
```

**Full `.repo` file with a key:**
```ini
[epel-lab]
name=EPEL 9 lab mirror
baseurl=http://repo.example.com/epel/9/x86_64/
enabled=1
gpgcheck=1
gpgkey=http://repo.example.com/RPM-GPG-KEY-EPEL-9
```

| File | Purpose |
|---|---|
| `/etc/dnf/dnf.conf` | Global dnf settings (`gpgcheck`, `installonly_limit`, `clean_requirements_on_remove`…) |
| `/etc/yum.repos.d/*.repo` | Repository definitions (`yum.conf`/`/etc/yum.repos.d` are the same files for `yum`) |
| `/etc/yum.repos.d/redhat.repo` | Red Hat CDN repos (managed by subscription-manager) |
| `/etc/pki/rpm-gpg/` | GPG public keys shipped on the system |

---

## 14.12 Worked Example — Configure Repos and Install from a Module

*Task: configure BaseOS and AppStream from `http://content.example.com/rhel9/{BaseOS,AppStream}` with GPG checking; install the `postgresql:15` server profile; undo it afterwards.*

```bash
[root@server ~]# cat > /etc/yum.repos.d/lab.repo << 'EOF'
[lab-baseos]
name=Lab BaseOS
baseurl=http://content.example.com/rhel9/BaseOS
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
enabled=1

[lab-appstream]
name=Lab AppStream
baseurl=http://content.example.com/rhel9/AppStream
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
enabled=1
EOF
[root@server ~]# dnf clean all && dnf repolist
repo id                repo name
lab-appstream          Lab AppStream
lab-baseos             Lab BaseOS
[root@server ~]# dnf module install -y postgresql:15/server
[root@server ~]# rpm -q postgresql-server
postgresql-server-15.6-1.module+el9.4.0+21289+6eda9d01.x86_64
[root@server ~]# dnf history | head -n 3
ID     | Command line                          | Date and time    | Action(s)      | Altered
     8 | module install -y postgresql:15/serve | 2026-12-18 00:20 | Install        |    6
[root@server ~]# dnf history undo 8 -y && dnf module reset -y postgresql
```

---

## 14.13 Quick Reference: Summary of RPM Query Commands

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

## 14.14 Quick Reference: Summary of YUM/DNF Commands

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
| Search names+summaries / everything | `yum search KEY` / `yum search all KEY` |
| Which package provides a file? | `yum provides PATH` (e.g. `yum provides */semanage`) |
| Group details | `yum group info GROUP` |
| Install a module stream/profile | `dnf module install NAME:STREAM/PROFILE` |
| Undo a transaction | `dnf history undo ID` |
| Add / enable / disable a repo | `dnf config-manager --add-repo URL`, `--set-enabled ID`, `--set-disabled ID` |
| List all repos | `dnf repolist all` |
| Import a GPG key | `rpm --import KEY` |
| Download an RPM without installing | `dnf download PACKAGE` |
| Clean cached metadata | `dnf clean all` |

---
---

# Chapter 15 — Access Linux File Systems: Examining, Mounting & Locating Files

## 15.1 Examining File Systems (`df`, `du`)

- To make the contents of a file system available in the file-system hierarchy, it must be **mounted** on an empty directory, known as a **mount point**.
- Once mounted, listing that directory with `ls` reveals the contents of the mounted file system. Many file systems are automatically mounted as part of the boot process.

### `df` (Disk Free)
- Provides an overview of local and remote file system devices and the amount of free space available.
- Use the **`-h`** option for human-readable sizes (e.g., MB, GB).

```bash
[user@host ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        892M     0  892M   0% /dev
tmpfs           915M     0  915M   0% /dev/shm
tmpfs           915M   17M  899M   2% /run
/dev/vda3       8.0G  1.4G  6.7G  17% /
/dev/vda1     1014M  166M  849M  17% /boot
tmpfs           183M     0  183M   0% /run/user/1000
```
> 💡 `tmpfs`/`devtmpfs` lines are memory-backed virtual filesystems. Use `df -hT` to add a **Type** column, or `df -h -x tmpfs -x devtmpfs` to hide them.

### `du` (Disk Usage)
- Provides detailed information about space used by a certain directory tree recursively.
- Has an **`-h`** option to convert output to human-readable format.

```bash
[root@host ~]# du -h /usr/share
...output omitted...
176K   /usr/share/smartmontools
184K   /usr/share/nano
8.0K   /usr/share/cmake/bash-completion
8.0K   /usr/share/cmake
369M   /usr/share
```

> 💡 `du -sh DIR` gives just the total; `du -h --max-depth=1 /var | sort -h` finds the biggest sub-directories.

## 15.2 Identifying Block Devices (`lsblk`, `blkid`)

### `lsblk`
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

### `blkid`
- Displays attributes of block devices (such as UUID and file system type).

```bash
[root@client ~]# blkid
/dev/nvme0n1p5: UUID="4c3c9bde-de21-4eb6-acad-a600d1a3ca15" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-05"
/dev/nvme0n1p3: UUID="2b3ee580-6f5a-4bbc-9df8-1a00147ab9fe" TYPE="swap" PARTUUID="036550da-03"
/dev/nvme0n1p1: UUID="aafae9db-2889-435e-a255-e002514a0b32" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-01"
/dev/nvme0n1p6: UUID="9eb17bae-0ef5-4d04-8553-f92f43532fdc" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-06"
/dev/nvme0n1p2: UUID="c19859a8-8f2b-4107-8a0d-40c2ca6c2c31" BLOCK_SIZE="512" TYPE="xfs" PARTUUID="036550da-02"
```

## 15.3 Mounting and Unmounting File Systems (`mount`, `umount`, `lsof`)

### Specifying File Systems to Mount
Two common ways to specify the file system on a disk partition to the `mount` command:
1. With the name of the device file in `/dev` containing the file system (e.g., `/dev/vdb1`).
2. With the **UUID** written to the file system (universally-unique identifier), which is extremely stable.

```bash
mount /dev/vdb1 /mnt/data
# Or using UUID:
mount UUID="46f543fd-78c9-4526-a857-244811be2d88" /mnt/data
```

### Unmounting File Systems (`umount`)
- The `umount` command expects the **mount point** as an argument.
- Unmounting is **not possible if the mounted file system is in use** (e.g., a user's shell is currently inside `/mnt/data`).

```bash
[root@host ~]# umount /mnt/data
umount: /mnt/data: target is busy.
```

### Identifying Open Files / Blocking Processes (`lsof`)
- The `lsof` (List Open Files) command lists all open files and the processes accessing them in the specified directory. Useful for identifying which processes prevent successful unmounting.

```bash
[root@host data]# lsof /mnt/data
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash     1520 root  cwd    DIR  259,6       32  128 /mnt/data
lsof     1710 root  cwd    DIR  259,6       32  128 /mnt/data
```


```bash
[root@host ~]# fuser -vm /mnt/data          # alternative: which processes use the mount (-k kills them!)
[root@host ~]# cd ; umount /mnt/data        # leave the directory first, then unmount
```

### Showing what is mounted — `findmnt` and `mount`
```bash
[root@host ~]# findmnt                      # tree of ALL mounts (source, fstype, options)
TARGET                SOURCE         FSTYPE   OPTIONS
/                     /dev/vda4      xfs      rw,relatime,seclabel,attr2,inode64,...
├─/proc               proc           proc     rw,nosuid,nodev,noexec,relatime
├─/boot               /dev/vda3      xfs      rw,relatime,seclabel,...
└─/mnt/data           /dev/vdb1      xfs      rw,relatime,seclabel,...
[root@host ~]# findmnt /mnt/data            # one mount point
TARGET    SOURCE    FSTYPE OPTIONS
/mnt/data /dev/vdb1 xfs    rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota
[root@host ~]# findmnt -t xfs               # only XFS mounts
[root@host ~]# findmnt --verify             # sanity-check /etc/fstab (§22.4)
[root@host ~]# mount | grep /mnt/data       # the classic way
/dev/vdb1 on /mnt/data type xfs (rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota)
[root@host ~]# mount -o ro /dev/vdb1 /mnt/data      # mount read-only
[root@host ~]# mount -o remount,rw /mnt/data        # change options without unmounting
```

> ⚠️ A manual `mount` is **not persistent** — it's gone after a reboot. Persistent mounts go in `/etc/fstab` (§22.4).

> 💡 Removable media (USB, DVD) inserted in a GNOME session is auto-mounted under **`/run/media/USERNAME/LABEL`**.

## 15.4 Locating Files with `locate` and `updatedb`

- **`locate`**: Searches a pregenerated index (`mlocate` database) for file names or file paths and returns results instantly.
  - **Not updated in real time**: Will not find files created since the last database update.
  - Automatically updated daily, but root can force an immediate update using **`updatedb`**.
  - Restricts results for unprivileged users (the user must have search permission on the directory where the file resides).
  - Options:
    - **`-i`**: Case-insensitive search.
    - **`-n N`**: Limits the number of returned search results.

> 💡 `locate` comes from the **`mlocate`** package, which isn't on a minimal install (`dnf install mlocate`); its database is refreshed daily by `mlocate-updatedb.timer`.

```bash
[root@host ~]# updatedb
[user@host ~]$ locate passwd
[user@host ~]$ locate -i messages
[user@host ~]$ locate -n 5 messages
```

## 15.5 Searching for Files in Real Time with `find`

- **`find`**: Locates files by performing a real-time search in the file-system hierarchy.
  - Slower than `locate`, but **more accurate**.
  - Can search based on criteria other than file name (permissions, file type, size, modification time, ownership).
  - Operates using the user account that executed the search (user must have read and execute permissions on directories to examine their contents).

### Searching by Name
```bash
find / -name sshd_config         # search for exact filename
find / -name '*.txt'             # search for files ending in .txt
find / -iname '*messages*'       # case-insensitive search (-iname)
```

### Searching by Ownership
- Options: **`-user`**, **`-group`**, **`-uid`**, **`-gid`**.

```bash
find /home/user -user user       # search files owned by user
find /home/user -group user      # search files owned by group user
find /home/user -uid 1000        # search files owned by UID 1000
find / -user root -group mail    # combine ownership criteria
```

### Searching by Permissions (`-perm`)
- Permissions can be described as octal values (`4`, `2`, `1` for read, write, execute).
- **`-perm 764`**: Matches exact permissions.
- **`-perm -324`**: Matches files where user has at least write/execute, group has at least write, others have at least read access.
- **`-perm /442`**: Matches files where user has read, or group has read, or others have write access.

```bash
find /home -perm 764
find /home -perm -324
find /home -perm /442
```

### Searching by Size (`-size`)
- Units: **`k`** (kilobyte), **`M`** (megabyte), **`G`** (gigabyte).
- No prefix = exact size (rounded up). Plus (`+`) = more than size. Minus (`-`) = less than size.

```bash
find -size 10M       # exactly 10MB (rounded up)
find -size +10G      # larger than 10GB
find -size -10k      # smaller than 10KB
```

### Searching by Modification Time (`-mmin`)
- **`-mmin`**: Searches for files whose content changed `n` minutes ago.
- Supports modifiers: **`+n`** (more than `n` minutes ago), **`-n`** (less than `n` minutes ago).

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


> ⚠️ **`-size` rounding trap:** sizes are rounded **up** to whole units before comparing. `find -size -1M` means "less than 1 MiB after rounding up" — only files of size 0 match! Use `-size -1024k` instead.

### Searching by Days — `-mtime`, `-newer`
| Test | Meaning |
|---|---|
| `-mtime N` | Content modified `N` × 24 hours ago (`+N` more than, `-N` less than) |
| `-atime N` / `-ctime N` | Same, for last **access** / last **inode change** (permissions, owner) |
| `-mmin N` | Same idea in minutes |
| `-newer FILE` | Modified more recently than `FILE` |

```bash
find /var/log -mtime -1              # changed in the last 24 h
find /home -mtime +30 -type f        # not modified for more than 30 days
find /etc -newer /etc/passwd         # changed after /etc/passwd was
```

### Combining tests & other useful tests
```bash
find / -user harry -type f                      # AND is implied between tests
find /etc -name '*.conf' -o -name '*.cfg'       # -o = OR
find / -nouser -o -nogroup                      # files whose UID/GID has no account (after userdel)
find /tmp -empty                                # empty files/dirs
find / -type f -links +1                        # files with more than one hard link
find /usr/bin -perm -4000                       # setuid programs
find / -maxdepth 2 -name 'httpd*'               # don't descend more than 2 levels
find / -name '*.log' 2>/dev/null                # hide "Permission denied" noise
```

> ⚠️ Always **quote** wildcards for `find`: `find / -name *.txt` lets the shell expand `*.txt` in the current directory first (if `a.txt` exists, find searches for exactly `a.txt`).

---

## 15.6 Acting on Results — `find -exec` vs `xargs`

### `find -exec`
```bash
find /home/harry -user harry -type f -exec cp -a {} /root/harry-files/ \;   # one cp per file
find /tmp -name '*.tmp' -exec rm -f {} +                                     # one rm, many files
find /etc -name '*.conf' -ok rm {} \;                                        # -ok = ask before each
```
| Form | Meaning |
|---|---|
| `{}` | Placeholder replaced by each found path |
| `\;` | End of the command — runs the command **once per file** (slow for many files) |
| `+` | Packs **many paths** into each command line (like `xargs`, much faster) |
| `-delete` | Built-in delete action (`find /tmp -name '*.tmp' -delete`) |

### `xargs` — build command lines from stdin
```bash
find /var/log -name '*.gz' -print0 | xargs -0 ls -lh          # -print0/-0: safe with spaces in names
find /var/log -name '*.gz' -print0 | xargs -0 -n 2 echo       # at most 2 args per command
cat users.txt | xargs -I{} useradd {}                         # -I{} = one command per line, {} placeholder
grep -rl 'oldhost' /etc | xargs sed -i 's/oldhost/newhost/g'  # edit every file that matches
```

| | `find -exec ... \;` | `find -exec ... +` | `... \| xargs CMD` |
|---|---|---|---|
| Processes started | One per file | Few (batches) | Few (batches) |
| Speed on many files | Slow | Fast | Fast |
| Input source | Only `find` | Only `find` | **Any** command's output |
| Filenames with spaces/newlines | Safe | Safe | Safe **only** with `-print0 \| xargs -0` |
| Exact placement of the path | Anywhere (`{}`) | Must be last (`{} +`) | End, or anywhere with `-I{}` |

> ⚠️ `find ... | xargs rm` without `-print0`/`-0` breaks on names like `my file.txt` (xargs sees two names: `my` and `file.txt`) — potentially deleting the wrong file.

---

## 15.7 Worked Example — Classic RHCSA "Find and Copy" Task

*Task: find all files owned by user `jacques` and copy them, keeping their directory structure and permissions, into `/root/findfiles`. Then list every file under `/usr/share` between 30 KB and 50 KB into `/root/sizelist.txt`.*

```bash
[root@server ~]# mkdir -p /root/findfiles
[root@server ~]# find / -user jacques -type f -exec cp -a --parents {} /root/findfiles/ \; 2>/dev/null
[root@server ~]# find /root/findfiles -type f | head -n 3
/root/findfiles/home/jacques/.bash_logout
/root/findfiles/home/jacques/.bash_profile
/root/findfiles/var/spool/mail/jacques
[root@server ~]# find /usr/share -type f -size +30k -size -50k > /root/sizelist.txt
[root@server ~]# wc -l /root/sizelist.txt
1268 /root/sizelist.txt
[root@server ~]# df -h /root ; du -sh /root/findfiles      # sanity check space used
```
- `cp -a` keeps mode/owner/timestamps; `--parents` recreates the source path under the destination.
- `2>/dev/null` hides errors from `/proc` and other unreadable places.

---

## 15.8 Quick Reference: File System & Search Commands

| Task | Command |
|---|---|
| Display disk space usage | `df -h` |
| Display directory tree space usage | `du -h [DIRECTORY]` |
| List block devices | `lsblk` or `lsblk -fp` |
| Display block device attributes (UUIDs, FSType) | `blkid` |
| Mount a file system | `mount [DEVICE\|UUID=...] [MOUNTPOINT]` |
| Unmount a file system | `umount [MOUNTPOINT]` |
| List open files / processes in a directory | `lsof [DIRECTORY]` |
| Update `locate` database | `updatedb` |
| Locate files instantly via database | `locate [FILENAME]` |
| Search for files in real time | `find [PATH] [OPTIONS]` |
| Find by name / case-insensitive name | `find / -name NAME`, `find / -iname NAME` |
| Find by user / group / UID | `find / -user NAME`, `find / -group NAME`, `find / -uid ID` |
| Find by permissions | `find / -perm [MODE]` |
| Find by size | `find / -size [+\|-]SIZE[k\|M\|G]` |
| Find by modification time (minutes) | `find / -mmin [+\|-]MINUTES` |
| Find by file type | `find / -type [f\|d\|l\|b]` |
| Find by age in days / newer than a file | `find / -mtime [+\|-]N`, `find / -newer FILE` |
| Run a command on each result | `find ... -exec CMD {} \;` (or `{} +` to batch) |
| Pipe results safely to xargs | `find ... -print0 \| xargs -0 CMD` |
| Show mounts (tree / one / by type) | `findmnt`, `findmnt /mnt/data`, `findmnt -t xfs` |
| Who is using a mount? | `lsof /mnt/data`, `fuser -vm /mnt/data` |

---
---

# Chapter 16 — Analyze Servers and Get Support

## 16.1 The Cockpit Web Console

**Cockpit** is a browser-based admin interface for RHEL: system overview, logs, storage, networking, accounts, services, SELinux alerts, software updates, a terminal, and (with plugins) VMs and Podman containers. It runs on **TCP port 9090** over HTTPS.

### Install, enable and open the firewall
```bash
[root@server ~]# dnf install cockpit                 # already installed on most Server installs
[root@server ~]# systemctl enable --now cockpit.socket
Created symlink /etc/systemd/system/sockets.target.wants/cockpit.socket → /usr/lib/systemd/system/cockpit.socket.
[root@server ~]# ss -tlnp | grep 9090
LISTEN 0      4096       *:9090       *:*    users:(("systemd",pid=1,fd=67))
[root@server ~]# firewall-cmd --list-services          # cockpit is allowed by default in the public zone
cockpit dhcpv6-client ssh
[root@server ~]# firewall-cmd --permanent --add-service=cockpit   # only needed if it's missing
[root@server ~]# firewall-cmd --reload
```
- Browse to **`https://SERVER:9090`** and log in with a normal system account. On RHEL 9 the login banner shows `Activate the web console with: systemctl enable --now cockpit.socket` until you do.

> 💡 It's **`cockpit.socket`** you enable, not `cockpit.service`. The socket listens on 9090 and systemd starts `cockpit.service` only when someone connects (**socket activation** — that's why `ss` shows `systemd` as the listener above).

| Cockpit feature | Notes |
|---|---|
| **Administrative access** | Log in as a normal user, then click **"Limited access" → "Turn on administrative access"** (uses your sudo rights). Without it, you can view but not change most things |
| Overview / Metrics | CPU, memory, disk, network graphs; **"View metrics and history"** uses Performance Co-Pilot (`pcp`, `cockpit-pcp`) |
| Logs | Journal browser filtered by priority, time, service |
| Storage / Networking / Services / Accounts | GUI front-ends for the same tools in this document |
| Terminal | A full shell in the browser |
| Extra modules | `cockpit-machines` (VMs), `cockpit-podman` (containers), `cockpit-storaged`, `cockpit-session-recording` |

> ⚠️ `root` login to Cockpit is blocked by default on RHEL 9 (`/etc/cockpit/disallowed-users` lists `root`). Log in as a wheel user and turn on administrative access instead.

---

## 16.2 Getting Help from Red Hat — the Customer Portal

The **Red Hat Customer Portal** — **https://access.redhat.com** — is the single entry point for subscribers:

| Area | What you get |
|---|---|
| **Knowledgebase** | Solutions and articles written by Red Hat support engineers for known problems |
| **Product documentation** | Official guides per RHEL version (also at docs.redhat.com) |
| **Security / CVE database** | Errata, advisories (RHSA/RHBA/RHEA) and CVE pages |
| **Downloads** | ISO images, packages |
| **Labs / tools** | Configuration helpers and check tools |
| **Support cases** | Open and track cases with Red Hat support |

**Opening a support case — what to prepare**
- Product and version, affected system(s), **severity**, and a clear problem statement: what happened, what you expected, when it started, what changed, steps to reproduce.
- Attach diagnostic data — normally an **`sos report`** (§16.3).

| Severity | Meaning |
|---|---|
| **1 — Urgent** | Production down / severe impact, no workaround |
| **2 — High** | Production seriously impaired, or a major function broken |
| **3 — Normal** | Partial, non-critical loss of function |
| **4 — Low** | General question, documentation, feature request |

---

## 16.3 Collecting Diagnostics — `sos report`

`sos` collects configuration files, logs and command outputs from a system into one compressed archive for Red Hat support (or for your own troubleshooting).

```bash
[root@server ~]# dnf install sos
[root@server ~]# sos report                       # interactive: asks for case number etc.
sos report (version 4.6.1)
...
Press ENTER to continue, or CTRL-C to quit.
Optionally, please enter the case id that you are generating this report for []: 03671234
 Setting up archive ...
 Setting up plugins ...
 Running plugins. Please wait ...
  Finished running plugins
Creating compressed archive...

Your sos report has been generated and saved in:
	/var/tmp/sosreport-server-03671234-2026-12-18-abcdef.tar.xz

 Size	12.31MiB
 Owner	root
 sha256	3c1f...e9a

Please send this file to your support representative.
[root@server ~]# sos report --batch --case-id 03671234     # non-interactive
[root@server ~]# sos report -l                              # list plugins (enabled/disabled)
[root@server ~]# sos report -o networking,selinux --batch   # only selected plugins
[root@server ~]# sos clean /var/tmp/sosreport-server-*.tar.xz   # obfuscate hostnames/IPs/usernames before sharing
```

| Option | Meaning |
|---|---|
| `--batch` | Don't prompt (use defaults) |
| `--case-id ID` | Put the case number into the archive name |
| `-o PLUGINS` / `-e PLUGINS` / `-n PLUGINS` | Only / also enable / skip these plugins |
| `--upload` | Upload straight to Red Hat (needs credentials) |
| `--clean` | Obfuscate sensitive data in the same run |

> 💡 On RHEL 9 the command is **`sos report`** (two words). The old `sosreport` still works as a compatibility alias.

> ⚠️ The archive contains configs and logs (hostnames, IPs, sometimes secrets in config files). Treat it as sensitive; run `sos clean` before sending it outside your organization.

---

## 16.4 Red Hat Insights

**Red Hat Insights** is a hosted (SaaS) analytics service, included with RHEL subscriptions. A small client on each system uploads configuration/metadata; Insights compares it against Red Hat's knowledge and shows **risks and recommendations** at **https://console.redhat.com/insights**.

| Insights service | What it shows |
|---|---|
| **Advisor** | Configuration problems that risk availability, stability, performance or security — with remediation steps |
| **Vulnerability** | CVEs affecting your systems, prioritized |
| **Compliance** | OpenSCAP policy compliance (e.g. CIS, PCI-DSS) |
| **Patch** | Applicable errata (RHSA/RHBA/RHEA) per system |
| **Drift** | Compare systems/baselines to spot configuration differences |
| **Policies** | Custom rules that trigger alerts |
| **Remediations** | Generates **Ansible playbooks** to fix findings |

### Register a system
```bash
[root@server ~]# subscription-manager register --username=USER      # system must be registered first
[root@server ~]# dnf install insights-client                         # installed by default on RHEL 9 Server
[root@server ~]# insights-client --register
Successfully registered host server.example.com
Automatic scheduling for Insights has been enabled.
Starting to collect Insights data for server.example.com
Uploading Insights data.
Successfully uploaded report for server.example.com.
View the Red Hat Insights console at https://console.redhat.com/insights/
[root@server ~]# insights-client --status
[root@server ~]# insights-client                                     # upload now (normally a daily timer does it)
[root@server ~]# insights-client --unregister
```
> 💡 RHEL 9 also offers **`rhc connect`** (remote host configuration), which registers the system with subscription-manager **and** Insights in one step, and enables remote remediation from the console.

---

## 16.5 Worked Example — Enable Remote Management and Produce a Diagnostic Bundle

```bash
[root@servera ~]# systemctl enable --now cockpit.socket
[root@servera ~]# firewall-cmd --query-service=cockpit || { firewall-cmd --permanent --add-service=cockpit; firewall-cmd --reload; }
yes
[root@servera ~]# curl -kIs https://localhost:9090 | head -n 1        # web console answers
HTTP/1.1 200 OK
[root@servera ~]# sos report --batch -o system,networking,logs --case-id lab01
...
	/var/tmp/sosreport-servera-lab01-2026-12-18-qwerty.tar.xz
[root@servera ~]# tar -tJf /var/tmp/sosreport-servera-lab01-*.tar.xz | grep -m3 'sos_commands/networking'
sosreport-servera-lab01-2026-12-18-qwerty/sos_commands/networking/ip_-d_address
sosreport-servera-lab01-2026-12-18-qwerty/sos_commands/networking/ip_route_show_table_all
sosreport-servera-lab01-2026-12-18-qwerty/sos_commands/networking/ss_-peaonmi
```
Then, from a workstation browser: `https://servera:9090` → log in as `student` → **Turn on administrative access** → **Logs** (filter: *Error and above*) → **Services** to check failed units.

> ⚠️ Mistakes to avoid: enabling `cockpit.service` instead of `cockpit.socket`; forgetting `--permanent` + `--reload` when you do have to open the firewall; trying to log in as `root`.

---

## 16.6 Quick Reference

| Task | Command / Location |
|---|---|
| Install / enable web console | `dnf install cockpit`, `systemctl enable --now cockpit.socket` |
| Web console URL / port | `https://HOST:9090` (TCP 9090) |
| Allow it through the firewall | `firewall-cmd --permanent --add-service=cockpit; firewall-cmd --reload` |
| Users blocked from Cockpit | `/etc/cockpit/disallowed-users` |
| Customer Portal | https://access.redhat.com |
| Create a diagnostic archive | `sos report [--batch] [--case-id ID]` |
| Choose plugins / list plugins | `sos report -o p1,p2`, `sos report -l` |
| Obfuscate an archive | `sos clean ARCHIVE` |
| Where archives go | `/var/tmp/sosreport-*.tar.xz` |
| Register for subscriptions | `subscription-manager register` |
| Register with Insights / upload now | `insights-client --register`, `insights-client` |
| One-step connect (subscription + Insights) | `rhc connect` |
| Insights console | https://console.redhat.com/insights |

---
---

# Part II — RH134: Red Hat System Administration II

> 📌 Part II follows the RHEL 9 RH134 outline (Chapters 17–28). Chapter 20 (ACLs) is kept as its own chapter because ACLs remain an RHCSA skill.

# Chapter 17 — Improve Command-Line Productivity: Bash Scripts, Loops & Conditionals

## 17.1 Writing and Running Bash Scripts

A **bash script** is a text file of commands that bash runs from top to bottom. Scripts automate tasks you'd otherwise type by hand.

```bash
#!/usr/bin/bash
# first.sh — print some system facts
echo "Host: $(hostname)"
echo "Kernel: $(uname -r)"
echo "Logged-in users: $(who | wc -l)"
```

| Element | Meaning |
|---|---|
| `#!/usr/bin/bash` | **Shebang** (first line): which interpreter runs the file. `#!/bin/bash` also works (`/bin` → `/usr/bin` symlink) |
| `# text` | Comment (ignored) |
| `chmod +x script.sh` | Make it executable so it can be run directly |

```bash
[student@host ~]$ vim first.sh
[student@host ~]$ chmod +x first.sh
[student@host ~]$ ./first.sh                    # run from the current directory
Host: host.lab.example.com
Kernel: 5.14.0-427.13.1.el9_4.x86_64
Logged-in users: 2
[student@host ~]$ bash first.sh                 # run without the x bit (bash reads the file)
[student@host ~]$ mkdir -p ~/bin && mv first.sh ~/bin/first
[student@host ~]$ first                         # ~/bin is in the default $PATH → runs by name
```

> ⚠️ Running `first.sh` (no `./`) from the current directory fails with `command not found`: the current directory is **not** in `$PATH`. Use `./first.sh`, a full path, or put the script in a `$PATH` directory such as `~/bin` or `/usr/local/bin`.

> 💡 Debugging: `bash -x script.sh` prints every command (with expanded values, prefixed by `+`) before running it. Add `set -x` / `set +x` inside a script to trace only a part.

---

## 17.2 Variables, Positional Parameters & Exit Codes

### Positional parameters
| Variable | Meaning |
|---|---|
| `$0` | Name of the script as it was called |
| `$1` … `$9`, `${10}` | First … ninth, tenth argument |
| `$#` | **Number** of arguments |
| `"$@"` | **All** arguments, each as a separate word (use this one) |
| `"$*"` | All arguments joined into **one** string |
| `$$` | PID of the current shell/script |
| `$?` | **Exit status** of the last command |

```bash
#!/usr/bin/bash
# args.sh
echo "Script: $0"
echo "You gave $# argument(s)"
echo "First: $1   Second: $2"
for a in "$@"; do echo "-> $a"; done
```
```bash
[student@host ~]$ ./args.sh alpha "two words" gamma
Script: ./args.sh
You gave 3 argument(s)
First: alpha   Second: two words
-> alpha
-> two words
-> gamma
```

> ⚠️ `"$@"` keeps `"two words"` as one argument; unquoted `$@` or `$*` would split it into `two` and `words`.

### Reading input — `read`
```bash
read -p "Username: " NAME          # prompt, store the answer in $NAME
read -s -p "Password: " PW; echo   # -s = don't echo what is typed
```

### Exit codes — `$?` and `exit`
- Every command returns an **exit status** from `0` to `255`. **`0` = success**, anything else = failure (meaning depends on the command).
- `$?` holds the status of the **last** command — read it immediately, because the next command overwrites it.
- `exit N` ends a script with status `N` (without `exit`, the script returns the status of its last command).

```bash
[student@host ~]$ grep -q root /etc/passwd; echo $?
0
[student@host ~]$ grep -q nosuchuser /etc/passwd; echo $?
1
[student@host ~]$ ls /nonexistent; echo $?
ls: cannot access '/nonexistent': No such file or directory
2
```

| Common status | Meaning |
|---|---|
| `0` | Success |
| `1` | General error (`grep`: no match) |
| `2` | Misuse / serious error (`grep`/`ls`: e.g. file not found) |
| `126` | Command found but not executable |
| `127` | Command not found |
| `128+N` | Killed by signal `N` (e.g. `130` = Ctrl+C / SIGINT) |

---

## 17.3 Testing Conditions — `test`, `[ ]`, `[[ ]]`

`test EXPRESSION` and `[ EXPRESSION ]` are the same thing: they return exit status `0` (true) or `1` (false). `[[ ]]` is a bash keyword with extra features.

```bash
[student@host ~]$ test 1 -gt 0; echo $?
0
[student@host ~]$ [ 1 -gt 5 ]; echo $?
1
[student@host ~]$ [[ "abc" == a* ]]; echo $?          # pattern match (only in [[ ]])
0
[student@host ~]$ [[ "2026-12-18" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]]; echo $?   # ERE regex (only in [[ ]])
0
```

**Integer comparison**
| Operator | Meaning |
|---|---|
| `-eq` / `-ne` | equal / not equal |
| `-gt` / `-ge` | greater than / greater or equal |
| `-lt` / `-le` | less than / less or equal |

**String comparison**
| Operator | Meaning |
|---|---|
| `=` (or `==` in `[[ ]]`) / `!=` | equal / not equal |
| `-z STRING` | string is empty (zero length) |
| `-n STRING` | string is not empty |
| `[[ STR == pattern* ]]` | glob-pattern match |
| `[[ STR =~ regex ]]` | extended regex match (§5.2) |

**File tests**
| Operator | True if… |
|---|---|
| `-e FILE` | exists (any type) |
| `-f FILE` | is a regular file |
| `-d FILE` | is a directory |
| `-L FILE` | is a symbolic link |
| `-r` / `-w` / `-x FILE` | readable / writable / executable by you |
| `-s FILE` | exists and is not empty |
| `FILE1 -nt FILE2` | FILE1 is newer than FILE2 |

**Combining**
| Syntax | Meaning |
|---|---|
| `!` | NOT (`[ ! -d /backup ]`) |
| `[ A ] && [ B ]` or `[[ A && B ]]` | AND |
| `[ A ] \|\| [ B ]` or `[[ A \|\| B ]]` | OR |

| | `[ ]` / `test` | `[[ ]]` |
|---|---|---|
| Type | Command (POSIX, works in `sh`) | Bash keyword |
| Unquoted variable with spaces | Breaks (word splitting) — must quote | Safe |
| `&&`, `\|\|` inside | No (use `-a`/`-o` or two tests) | Yes |
| Patterns `==`, regex `=~` | No | Yes |

> ⚠️ Spaces are mandatory: `[ -f file ]`, not `[-f file]` (that's `command not found: [-f`). Same for `[[ ]]` and around the operator: `[ "$a" = "$b" ]`.

> ⚠️ `[ $NAME = admin ]` with an empty `$NAME` becomes `[ = admin ]` → `unary operator expected`. Always quote inside `[ ]`: `[ "$NAME" = admin ]`.

---

## 17.4 Conditionals — `if` / `elif` / `else` and `case`

```bash
if CONDITION; then
    commands
elif OTHER_CONDITION; then
    commands
else
    commands
fi
```
The CONDITION is **any command** — `if` checks its exit status (0 = true). `[ ]` is just one such command.

```bash
#!/usr/bin/bash
# svccheck.sh — report on a service
SVC=${1:-sshd}                          # default to sshd if no argument
if systemctl is-active --quiet "$SVC"; then
    echo "$SVC is running"
elif systemctl is-enabled --quiet "$SVC" 2>/dev/null; then
    echo "$SVC is enabled but NOT running"
    exit 1
else
    echo "$SVC is stopped and disabled"
    exit 2
fi
```

```bash
if [ "$#" -ne 1 ]; then
    echo "Usage: $0 USERNAME" >&2      # errors go to stderr
    exit 1
fi
if id "$1" &>/dev/null; then echo "$1 exists"; else echo "$1 not found"; fi
```

### `case` — match one value against patterns
```bash
case "$1" in
    start|begin)  echo "Starting...";;
    stop)         echo "Stopping...";;
    [0-9]*)       echo "Number given";;
    *)            echo "Usage: $0 {start|stop}"; exit 1;;
esac
```

---

## 17.5 Loops — `for`, `while`, `until`

```bash
for VARIABLE in LIST; do
    commands using $VARIABLE
done
```

| LIST form | Example |
|---|---|
| Literal words | `for h in servera serverb; do ssh $h uptime; done` |
| Brace expansion | `for i in {1..5}; do echo $i; done` |
| Glob | `for f in /var/log/*.log; do wc -l "$f"; done` |
| Command substitution | `for u in $(cut -d: -f1 /etc/passwd); do ...; done` |
| Script arguments | `for a in "$@"; do ...; done` |
| C style | `for ((i=1; i<=3; i++)); do echo $i; done` |
| `seq` | `for i in $(seq 2 2 10); do echo $i; done`  → 2 4 6 8 10 |

```bash
[student@host ~]$ for HOST in servera serverb; do ssh student@$HOST hostname; done
servera.lab.example.com
serverb.lab.example.com
```

### `while` and `until`
```bash
COUNT=1
while [ $COUNT -le 3 ]; do              # repeat WHILE the condition is true
    echo "Attempt $COUNT"
    COUNT=$((COUNT + 1))
done

until ping -c1 -W1 servera &>/dev/null; do   # repeat UNTIL the condition becomes true
    echo "waiting for servera..."; sleep 5
done

while read -r USER SHELL; do            # read a file line by line, splitting fields
    echo "$USER uses $SHELL"
done < <(awk -F: '{print $1, $7}' /etc/passwd)
```

| Keyword | Effect |
|---|---|
| `break` | Leave the loop immediately |
| `continue` | Skip to the next iteration |

> ⚠️ `for LINE in $(cat file)` iterates over **words**, not lines (spaces split them). To process lines, use `while read -r LINE; do ...; done < file`.

---

## 17.6 Command Chaining — `&&`, `||`, `;`

| Syntax | Runs the second command… |
|---|---|
| `cmd1 ; cmd2` | Always |
| `cmd1 && cmd2` | Only if `cmd1` **succeeded** (exit 0) |
| `cmd1 \|\| cmd2` | Only if `cmd1` **failed** (exit ≠ 0) |

```bash
mkdir -p /backup && tar -czf /backup/etc.tgz /etc            # back up only if the dir exists/was created
grep -q '^student:' /etc/passwd || useradd student             # create the user only if missing
[ -d /data ] && echo "data exists" || echo "data missing"      # common one-liner "if/else"
sshd -t && systemctl reload sshd                               # reload only if the config is valid
```

> ⚠️ `A && B || C` is **not** a true if/else: if `B` itself fails, `C` runs too. Use a real `if` when that matters.

---

## 17.7 Regular Expressions in Scripts

The full regex reference (BRE vs ERE, `? + {n,m} |`) is in **§5.2**. In scripts, regex is mostly used for **tests and filtering**:

```bash
if grep -qE '^PermitRootLogin[[:space:]]+no' /etc/ssh/sshd_config; then echo "root login disabled"; fi
grep -Ev '^(#|$)' /etc/chrony.conf              # strip comments & blank lines from a config
[[ $IP =~ ^([0-9]{1,3}\.){3}[0-9]{1,3}$ ]] && echo "looks like an IPv4 address"
ps -eo user= | sort | uniq -c | sort -rn | head -3    # who runs the most processes
```

> 💡 `grep -q` prints nothing and only sets the exit status — exactly what `if` needs.

---

## 17.8 Worked Example — Bulk User Creation Script

*Task: `/root/mkusers.sh FILE` reads one username per line, skips blank lines and `#` comments, creates missing users with password `redhat` that must be changed at first login, and prints a summary. Exit 1 if no/invalid file was given.*

```bash
#!/usr/bin/bash
# /root/mkusers.sh — create users listed in a file
if [ "$#" -ne 1 ] || [ ! -f "$1" ]; then
    echo "Usage: $0 USERFILE" >&2
    exit 1
fi

CREATED=0; SKIPPED=0
while read -r U; do
    [[ -z "$U" || "$U" =~ ^# ]] && continue      # skip blanks and comments
    if id "$U" &>/dev/null; then
        echo "skip: $U already exists"; SKIPPED=$((SKIPPED + 1))
    else
        useradd "$U" && echo 'redhat' | passwd --stdin "$U" >/dev/null && chage -d 0 "$U"
        echo "created: $U"; CREATED=$((CREATED + 1))
    fi
done < "$1"

echo "Done: $CREATED created, $SKIPPED skipped"
exit 0
```
```bash
[root@server ~]# cat /root/users.txt
# team A
alice
bob

student
[root@server ~]# chmod +x /root/mkusers.sh
[root@server ~]# /root/mkusers.sh /root/users.txt
created: alice
created: bob
skip: student already exists
Done: 2 created, 1 skipped
[root@server ~]# /root/mkusers.sh; echo "exit=$?"
Usage: /root/mkusers.sh USERFILE
exit=1
```

> ⚠️ Common script mistakes: Windows line endings (`/usr/bin/bash^M: bad interpreter` — fix with `sed -i 's/\r$//' file`), forgetting `chmod +x`, missing `then`/`fi`/`done`/`;;`, and using `=` with spaces in assignments (`X = 5` runs a command called `X`; write `X=5`).

---

## 17.9 Quick Reference

| Task | Syntax |
|---|---|
| Shebang | `#!/usr/bin/bash` |
| Make executable / run | `chmod +x s.sh`, `./s.sh`, `bash s.sh` |
| Trace a script | `bash -x s.sh` |
| Arguments: count / all / first | `$#`, `"$@"`, `$1` |
| Exit status of last command | `$?` |
| End script with status | `exit N` |
| Prompt for input | `read -p "Text: " VAR` |
| Test numbers / strings / files | `[ "$a" -eq 5 ]`, `[ "$s" = x ]`, `[ -f FILE ]` |
| Bash test with pattern / regex | `[[ $s == a* ]]`, `[[ $s =~ ^re$ ]]` |
| If / else | `if CMD; then ...; elif CMD; then ...; else ...; fi` |
| Case | `case $x in a) ...;; *) ...;; esac` |
| For loop | `for i in LIST; do ...; done` |
| While / until | `while CMD; do ...; done`, `until CMD; do ...; done` |
| Read a file line by line | `while read -r L; do ...; done < FILE` |
| Run if success / if failure | `cmd1 && cmd2`, `cmd1 \|\| cmd2` |
| Arithmetic | `$(( a + b ))` |
| Quiet match for `if` | `grep -q PATTERN FILE` |

---
---

# Chapter 18 — Schedule Future Tasks: `at`, `cron`, `anacron`, systemd Timers & `systemd-tmpfiles`

## 18.1 Scheduling One-Time Tasks with the `at` Command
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

## 18.2 Inspecting and Managing Deferred User Jobs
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

## 18.3 Creating an `at` Task
```bash
at TIMESPEC   # e.g. "at 16:00" — schedule commands to run at this time, then Enter
```
- **Time** can be things like: `now`, `1hour`, `6AM`, `tomorrow`, `4PM+3days`, `10AM Jul 31`, `teatime` (`teatime` → `4 pm`).
- At the `at>` prompt, write the commands you want to execute — **one command per line** — then press **`Ctrl+D`** to finish.

```bash
atq                   # show all schedules created
atrm JOBNUMBER         # delete a scheduled job by its number (from atq)
```

**Time can also be written as:**
```
HH:MM      → 23:15
Midnight   → 12:00 am
Noon       → 12:00 pm
```

## 18.4 `at` — Worked Terminal Examples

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

## 18.5 `at` Job Important Files
| File | Purpose |
|---|---|
| **`/etc/at.allow`** | The file which has the users who **can** use `at` commands |
| **`/etc/at.deny`** | The file which has the users who are **denied** from using `at` commands |
| **`/var/spool/at/`** | Holds the jobs' **script files** |

**Access-control rules for `at` (checked in this order):**
1. If **`/etc/at.allow` exists** → **only** the users listed in it can use `at` (`at.deny` is ignored completely).
2. Otherwise, if **`/etc/at.deny` exists** → everyone **except** the users listed in it can use `at`. An **empty** `at.deny` = every user is allowed.
3. If **neither file exists** → **only root** can use `at`.

- The **default RHEL installation ships an empty `/etc/at.deny`** (and no `at.allow`), so by default **all users can schedule `at` jobs**.
- One username per line in both files.

> ⚠️ Exam trap: "Neither file exists" does **not** mean "nobody can use `at`" — root still can. And adding a user to `at.deny` does nothing at all if `at.allow` exists.

**The same three rules apply to `cron`** with `/etc/cron.allow` and `/etc/cron.deny` (cronie also ships an empty `/etc/cron.deny`, so everyone may use `crontab` by default):

| Files present | Who may use `at` / `crontab` |
|---|---|
| `*.allow` exists (with or without `*.deny`) | Only users listed in `*.allow` |
| Only `*.deny` exists | Everyone except users listed in `*.deny` |
| Only `*.deny` exists and it's empty (RHEL default) | Everyone |
| Neither exists | Only root |

```bash
[root@host ~]# echo karim >> /etc/cron.deny
[root@host ~]# su - karim -c 'crontab -l'
You (karim) are not allowed to use this program (crontab)
See crontab(1) for more information
```

---

## 18.6 Describing Recurring User Jobs
- Jobs scheduled to run **repeatedly** are called **recurring jobs**.
- Red Hat Enterprise Linux systems ship with the **`crond`** daemon, provided by the **`cronie`** package, enabled and started by default specifically for recurring jobs.
- The `crond` daemon reads **multiple configuration files**: one **per user** (edited with the **`crontab`** command), and a set of **system-wide** files. These configuration files give users and administrators fine-grained control over when their recurring jobs should be executed.

**Fields in the `crontab` file appear in the following order:**
```
Minutes  →  Hours  →  Day of month  →  Month  →  Day of week  →  Command
```

## 18.7 Create `crontab` — Syntax Reference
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
crontab -e -u username   # edit the crontab of a specific user (root only)
crontab -l                # list cron jobs scheduled (for the current user)
crontab -l -u username     # list the crontab of a specific user (root only)
crontab -r                  # remove your cron
```

## 18.8 Scheduling User Jobs — `crontab` Options Summary
Normal users can use the **`crontab`** command to manage their jobs. This command can be called in **four different ways**:

| Command | Intended Use |
|---|---|
| `crontab -l` | List the jobs for the current user |
| `crontab -r` | Remove all jobs for the current user |
| `crontab -e` | Edit jobs for the current user |
| `crontab filename` | Remove all jobs, and replace with the jobs read from `filename`. If no file is specified, `stdin` is used |

## 18.9 Example Recurring User Jobs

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

## 18.10 Comparison: `at` vs `cron`
| Feature | `at` | `cron` |
|---|---|---|
| Purpose | Run a job **once**, in the future | Run a job **repeatedly**, on a schedule |
| Scheduling command | `at TIMESPEC` | `crontab -e` |
| List pending jobs | `atq` / `at -l` | `crontab -l` |
| Remove a job | `atrm JOB` / `at -r JOB` | `crontab -r` (removes ALL jobs) |
| View job contents | `at -c JOB` | `crontab -l` (shows the schedule file) |
| Per-user allow/deny files | `/etc/at.allow`, `/etc/at.deny` | `/etc/cron.allow`, `/etc/cron.deny` (same precedence rules — §18.5) |
| Job storage location | `/var/spool/at/` | per-user crontab file (managed via `crontab`, not edited directly) |
| Daemon | `atd` | `crond` (from the `cronie` package) |

> 💡 Rule of thumb: reach for **`at`** when you need something to happen **one time** at a future moment (e.g. "run this backup in 5 minutes"); reach for **`cron`**/`crontab` when you need something to happen **on a recurring schedule** (e.g. "run this backup every day at midnight").


---

## 18.11 Crontab Examples — Common Recurring Patterns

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

> ⚠️ **The caveat with `32 14 1 1 1`:** When **both** the day-of-month field (`1`) **and** the day-of-week field (`1` = Monday) are restricted (i.e. neither is `*`), cron treats it as **"either/or" — the job runs if EITHER condition is true**, not only when both match simultaneously. So this job actually runs **on January 1st, AND on every Monday in January** (the month field `1` still restricts both) — not just on a January 1st that happens to fall on a Monday. Written `32 14 1 * 1`, it would run on the 1st of every month **and** every Monday of the year. This is one of the most common `cron` gotchas.

## 18.12 `crontab -e` — Practical Walkthrough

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

## 18.13 Cron Job Important Files

| File | Purpose |
|---|---|
| **`/etc/cron.d`** | The path to put (your) custom cron files created directly (system-wide, not per-user) |
| **`/etc/cron.deny`** | The file to put the users you want to **deny** from creating cron jobs |
| **`/etc/cron.allow`** | The file to put the users who are **allowed** to create cron jobs |
| **`/var/spool/cron`** | Contains all the crons of all users, so you can access any user's file if needed (as root) |
| **`/etc/crontab`** | See the **syntax reference** for writing a cron task (system-wide crontab; includes the `user-name` field before the command) |
| **`/etc/anacrontab`** | A file containing all scripts that run at a specific time; `cat`-ing this file shows every script scheduled to run in the future, along with its timing |
| **`/etc/cron.hourly`** | Scripts executed **every hour** (via `/etc/cron.d/0hourly`) |
| **`/etc/cron.daily`** | List of scripts which will be executed **daily** |
| **`/etc/cron.weekly`** | Scripts executed **weekly** |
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

## 18.14 Managing Temporary Files — `systemd-tmpfiles`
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

**A fuller `sar -r` output** (memory statistics collected every ~10 minutes across a day) looks like this *(captured on an Ubuntu machine — note the kernel string — but the RHEL `sysstat` output has the same columns)*:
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

## 18.15 Cleaning Temporary Files Manually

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
> ⚠️ **Never edit files under `/usr/lib/systemd/system/` directly** — vendor-provided unit files get overwritten on package updates. Instead, copy the unit file into `/etc/systemd/system/` first (which takes precedence over `/usr/lib/systemd/system/`), edit the copy, then run `systemctl daemon-reload` — see the worked example in §18.17 below.

## 18.16 Configuration File Precedence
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

## 18.17 Worked Example — Overriding `systemd-tmpfiles-clean.timer` Safely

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
- Because `/etc/systemd/system/` takes **precedence** over `/usr/lib/systemd/system/` (§18.16), `systemd` will use your edited copy going forward instead of the original vendor-provided timer file — and the original stays untouched, safe from being clobbered by a future package update.

---

## 18.18 Summary: `cron`/`anacron`/`systemd-tmpfiles` Files & Commands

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


---

## 18.19 Worked Example — Editing the Timer & Reloading `systemd`

Continuing from the copied unit file (§18.17), open the `/etc/systemd/system/` copy and change **both** timer parameters to `30min`:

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
> ⚠️ Notice the comment header on the first line now reads **`# /etc/systemd/system/systemd-tmpfiles-clean.timer`** instead of `/usr/lib/systemd/system/...` — this confirms `systemd` is now loading the **admin-edited copy** from `/etc/`, which takes precedence over the original vendor file in `/usr/lib/` (per the precedence rule in §18.16), and that `daemon-reload` successfully picked up the change.

## 18.20 Exploring the `tmpfiles.d` Configuration Directories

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
- Every package that needs to manage its own temp files/directories (e.g. `cups`, `samba`, `sudo`, `httpd`, `dbus`) ships its **own `.conf` file** here — this is exactly the RPM-provided, "don't edit" tier described in §18.16.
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
- This is the **authoritative source** confirming the numbers referenced back in §3.1 (filesystem hierarchy): `/tmp` is cleared after **10 days**, `/var/tmp` after **30 days** — both enforced by `systemd-tmpfiles`, not by a cron job.

### `tmpfiles.d` line syntax — breaking down `q /tmp 1777 root root 10d`

| Field | Example value | Meaning |
|---|---|---|
| **Type** | `q` | The action to take on this path — `q` means "create the directory (with subvolume/quota awareness) and age-clean its contents", `d` means "create as a plain directory", `f` means "create a file", `r` means "remove", etc. |
| **Path** | `/tmp` | The file or directory this rule applies to |
| **Mode** | `1777` | Permissions to enforce (here: sticky bit + `rwxrwxrwx` — matches the sticky-bit example from §7.8) |
| **UID** | `root` | Owning user to enforce |
| **GID** | `root` | Owning group to enforce |
| **Age** | `10d` | Files untouched for longer than this are **deleted** during a clean pass (`d`=days, also supports `s`, `m`, `h`, `w` for seconds/minutes/hours/weeks) |

## 18.21 Creating a Custom `tmpfiles.d` Override

Copy the vendor `tmp.conf` into `/etc/tmpfiles.d/` (the admin-override tier) before editing it — same safe-override pattern used for the timer unit in §18.17/§18.19:
```bash
[root@client tmpfiles.d]# vi tmp.conf      # ⚠️ don't do this: it edits the VENDOR file in /usr/lib/tmpfiles.d
[root@client tmpfiles.d]# cp tmp.conf /etc/tmpfiles.d/
[root@client tmpfiles.d]#
[root@client tmpfiles.d]#
```
> ⚠️ In the transcript above, `vi tmp.conf` was run **inside `/usr/lib/tmpfiles.d/`** before copying — that modifies the vendor file. The correct order is: `cp /usr/lib/tmpfiles.d/tmp.conf /etc/tmpfiles.d/` **first**, then `vi /etc/tmpfiles.d/tmp.conf`.

> ⚠️ Just like unit files, **never edit configs directly under `/usr/lib/tmpfiles.d/`** — copy them into `/etc/tmpfiles.d/` first. The `/etc/` copy automatically **overrides** the vendor file of the same name (per §18.16), and stays safe from being overwritten by a future package update.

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

## 18.22 Applying the Rule — `systemd-tmpfiles --create`

**Before applying — `/tmp1` doesn't exist yet:**
```bash
[root@client tmpfiles.d]# vi tmp.conf
[root@client tmpfiles.d]#
[root@client tmpfiles.d]#
[root@client tmpfiles.d]# ls -ld /tmp
drwxrwxrwt. 15 root root 4096 Jul  5 21:30 /tmp
[root@client tmpfiles.d]# systemd-tmpfiles --create
```
- **`systemd-tmpfiles --create`** (with no file argument) re-reads **every** configuration file across all three `tmpfiles.d` locations (`/etc`, `/run`, `/usr/lib`) and creates/fixes anything marked for creation — this is the same action that runs automatically at boot via `systemd-tmpfiles-setup` (§18.15).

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

## 18.23 Testing the Cleanup Behavior — `systemd-tmpfiles --clean`

Create some test files inside `/tmp1`, wait past the 30-second age limit, then trigger a manual clean pass:
```bash
[root@client tmp1]#
[root@client tmp1]#
[root@client tmp1]# sleep 30
[root@client tmp1]# ls
file1  file2
[root@client tmp1]# systemd-tmpfiles --clean /etc/tmpfiles.d/tmp.conf
```
- **`systemd-tmpfiles --clean FILE`** runs only the **age-based deletion** logic (not creation) for the rules in the given config file — this is the same action that `systemd-tmpfiles-clean.timer` triggers automatically on its regular interval (§18.15/§18.19).
- Since `file1` and `file2` were sitting in `/tmp1` for at least the `30s` age limit configured in the custom rule, running `--clean` here removes them — confirming the custom `/tmp1` rule from §18.21 is being enforced exactly as written.

> 💡 **`--create` vs `--clean` vs plain (no flag):**
> - `--create` → creates/fixes permissions on paths marked for creation (`d`, `f`, `q`, etc.), does **not** delete aged-out files.
> - `--clean` → only removes files/directories that have exceeded their configured **age**, does **not** create anything new.
> - `--create --remove` (used together, as seen in `systemd-tmpfiles-setup` at boot, §18.15) → creates everything needed **and** removes anything explicitly marked for deletion (different from age-based `--clean`).

---

## 18.24 `systemd-tmpfiles` Workflow Summary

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

---

## 18.25 Scheduling with systemd Timers — `OnCalendar` & User Timers

A **timer unit** (`NAME.timer`) activates a **service unit** with the same name (`NAME.service`) on a schedule. Compared to cron you get logging in the journal, dependencies, catch-up of missed runs (`Persistent=true`) and randomized delays.

### Timer types
| Directive | Kind | Meaning |
|---|---|---|
| `OnCalendar=` | **Realtime** (wall clock) | Run at calendar times, like cron |
| `OnBootSec=` | Monotonic | Run this long after boot |
| `OnUnitActiveSec=` | Monotonic | Run this long after the service was last activated |
| `OnActiveSec=` / `OnStartupSec=` | Monotonic | After the timer itself was activated / after systemd started |
| `Persistent=true` | Option | If the system was off at the scheduled time, run as soon as possible after boot (like anacron) |
| `RandomizedDelaySec=` | Option | Add a random delay up to this value |
| `Unit=` | Option | Activate a differently named unit |

### `OnCalendar` syntax — `DayOfWeek Year-Month-Day Hour:Minute:Second`
| Expression | Means |
|---|---|
| `hourly` / `daily` / `weekly` / `monthly` | `*-*-* *:00:00` / `*-*-* 00:00:00` / `Mon *-*-* 00:00:00` / `*-*-01 00:00:00` |
| `*-*-* 02:30:00` | Every day at 02:30 |
| `Mon..Fri *-*-* 09:00` | Weekdays at 09:00 |
| `Sat,Sun 10:00` | Weekends at 10:00 (date part may be omitted) |
| `*:0/15` | Every 15 minutes |
| `*-*-01 04:00` | 1st of every month at 04:00 |

```bash
[root@host ~]# systemd-analyze calendar 'Mon..Fri *-*-* 09:00'     # validate + show next run
  Original form: Mon..Fri *-*-* 09:00
Normalized form: Mon..Fri *-*-* 09:00:00
    Next elapse: Fri 2026-12-18 09:00:00 EET
       From now: 9h left
```

### A system-wide timer
```ini
# /etc/systemd/system/backup-etc.service
[Unit]
Description=Back up /etc

[Service]
Type=oneshot
ExecStart=/usr/bin/tar -czf /var/backups/etc.tar.gz /etc
```
```ini
# /etc/systemd/system/backup-etc.timer
[Unit]
Description=Run backup-etc.service every day at 02:30

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```
```bash
[root@host ~]# mkdir -p /var/backups
[root@host ~]# systemctl daemon-reload
[root@host ~]# systemctl enable --now backup-etc.timer       # enable the TIMER, not the service
[root@host ~]# systemctl list-timers backup-etc.timer
NEXT                        LEFT     LAST PASSED UNIT             ACTIVATES
Fri 2026-12-18 02:30:00 EET 2h 9min  -    -      backup-etc.timer backup-etc.service
[root@host ~]# systemctl start backup-etc.service              # test the job right now
[root@host ~]# journalctl -u backup-etc.service -n 3
```

### User timers — `systemctl --user`
Regular users can run their own timers (no root needed). Units live in **`~/.config/systemd/user/`**.
```bash
[student@host ~]$ mkdir -p ~/.config/systemd/user
[student@host ~]$ vim ~/.config/systemd/user/hello.service      # [Service] Type=oneshot, ExecStart=...
[student@host ~]$ vim ~/.config/systemd/user/hello.timer        # [Timer] OnCalendar=*:0/5 ; [Install] WantedBy=timers.target
[student@host ~]$ systemctl --user daemon-reload
[student@host ~]$ systemctl --user enable --now hello.timer
[student@host ~]$ systemctl --user list-timers
[student@host ~]$ journalctl --user -u hello.service
[root@host ~]# loginctl enable-linger student     # keep student's user manager running without a login session
```
> ⚠️ Without **`loginctl enable-linger USER`**, a user's systemd instance (and its timers) stops when the user's last session ends, and starts again only at their next login. Check with `loginctl show-user student -p Linger`.

> ⚠️ `systemctl --user` must be run **as that user in a real login session** (SSH or console). After `su - student`, it fails with `Failed to connect to bus` because no user D-Bus session exists — log in with `ssh student@localhost` instead.

> ⚠️ When overriding a vendor timer with a drop-in (`systemctl edit NAME.timer`), `OnCalendar=`/`OnUnitActiveSec=` values **add up**. Clear the old value first with an empty assignment:
> ```ini
> [Timer]
> OnUnitActiveSec=
> OnUnitActiveSec=30min
> ```

---

## 18.26 Worked Example — Replace a cron Job with a Timer

*Task: every weekday at 18:00, append the output of `df -h /` to `/var/log/disk-report.log`; make sure missed runs are caught up after downtime.*

```bash
[root@server ~]# cat > /etc/systemd/system/disk-report.service << 'EOF'
[Unit]
Description=Append root filesystem usage to a log

[Service]
Type=oneshot
ExecStart=/bin/sh -c '/usr/bin/df -h / >> /var/log/disk-report.log'
EOF
[root@server ~]# cat > /etc/systemd/system/disk-report.timer << 'EOF'
[Unit]
Description=Weekday disk report

[Timer]
OnCalendar=Mon..Fri 18:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
[root@server ~]# systemd-analyze verify /etc/systemd/system/disk-report.*    # no output = OK
[root@server ~]# systemctl daemon-reload && systemctl enable --now disk-report.timer
Created symlink /etc/systemd/system/timers.target.wants/disk-report.timer → /etc/systemd/system/disk-report.timer.
[root@server ~]# systemctl start disk-report.service && tail -n 2 /var/log/disk-report.log
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda4        10G  2.1G  7.9G  21% /
```
**The equivalent cron line** would be `0 18 * * 1-5 /usr/bin/df -h / >> /var/log/disk-report.log`.

---

## 18.27 Quick Reference — Schedule Future Tasks

| Task | Command / File |
|---|---|
| One-time job | `at TIMESPEC` (end input with `Ctrl+D`), `echo CMD \| at now +5min` |
| List / show / remove at jobs | `atq` (`at -l`), `at -c N`, `atrm N` (`at -r N`) |
| Edit / list / remove my crontab | `crontab -e`, `crontab -l`, `crontab -r` |
| Another user's crontab (root) | `crontab -e -u USERNAME`, `crontab -l -u USERNAME` |
| Crontab field order | `min hour day-of-month month day-of-week command` |
| System cron files | `/etc/crontab`, `/etc/cron.d/`, `/etc/cron.{hourly,daily,weekly,monthly}/` |
| Access control | `/etc/{at,cron}.allow` (only these) → `/etc/{at,cron}.deny` (all but these) → neither = root only |
| Catch-up jobs | `/etc/anacrontab` |
| List timers | `systemctl list-timers [--all]` |
| Check a calendar expression | `systemd-analyze calendar 'EXPR'` |
| Enable a timer | `systemctl enable --now NAME.timer` |
| User timers | `~/.config/systemd/user/`, `systemctl --user ...`, `loginctl enable-linger USER` |
| Temp-file rules | `/etc/tmpfiles.d/*.conf` → `systemd-tmpfiles --create` / `--clean` |

---
---

# Chapter 19 — Tune System Performance: Process Priority & the `tuned` Daemon


## 19.1 Process Scheduling & `nice`/`renice` — see §8.9

The full notes on time-slicing, the 40 nice levels (`-20` … `19`), who may raise/lower nice values, and the worked `nice`/`renice`/`top r` examples that used to be repeated here are kept in **one place: §8.9** (with the load-average notes in §8.10).

| Quick recap | |
|---|---|
| Range | `-20` (highest priority) … `19` (lowest); default `0`, inherited from the parent |
| Start with a priority | `nice -n 5 COMMAND &` (`nice` alone = +10) |
| Change a running process | `renice -n 19 -p PID` |
| Who can go negative / lower a value | root only |

---

## 19.2 Introducing `tuned`

- **System administrators** can optimize the performance of a system by adjusting various **device settings** based on a variety of use-case **workloads**.
- The **`tuned`** daemon applies tuning adjustments both **statically** and **dynamically**, using **tuning profiles** that reflect particular workload requirements.

---

## 19.3 Static vs Dynamic Tuning

### Configuring Static Tuning
- Static tuning configures **predefined kernel parameters** in profiles that `tuned` applies at runtime.
- With static tuning, kernel parameters are set for **overall performance expectations** and are **not adjusted** as activity levels change.

### Configuring Dynamic Tuning
- With dynamic tuning, the `tuned` daemon **monitors system activity** and adjusts settings depending on runtime behaviour changes.
- Dynamic tuning is **continuously adjusting** tuning to fit the current workload, starting with the initial settings declared in the chosen tuning profile.

---

## 19.4 Installing and Enabling `tuned`

```bash
[root@host ~]$ yum install tuned
[root@host ~]$ systemctl enable --now tuned
```

---

## 19.5 Tuning Profile Categories

The `tuned` application provides profiles divided into the following categories:

- **Power-saving profiles**
- **Performance-boosting profiles**

The performance-boosting profiles include profiles that focus on:

- Low latency for storage and network
- High throughput for storage and network
- Virtual machine performance
- Virtualization host performance

---

## 19.6 Built-in Tuning Profiles — RHEL 9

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

> 💡 A few more profiles exist beyond the core set above — `accelerator-performance` (throughput tuning with disabled higher-latency STOP states), `hpc-compute` (HPC workloads), `intel-sst` (Intel Speed Select Base Frequency), `optimize-serial-console`, and `oracle` (Oracle RDBMS) — visible via `tuned-adm list` (§19.8).

---

## 19.7 Managing Profiles with `tuned-adm`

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

## 19.8 Worked Terminal Examples — `tuned-adm`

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

## 19.9 Installing Extra Profiles from a Repository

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

## 19.10 Exploring `/usr/lib/tuned/` — Profile Files on Disk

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

> 💡 Notice `include=balanced` in the `desktop` profile's `[main]` section — this is exactly how the "derived from `balanced`" relationship in the profile table (§19.6) is implemented: a profile can **include** another profile and layer its own extra settings (here, `kernel.sched_autogroup_enabled=1`) on top.

Other useful files at this level:
```bash
[root@server tuned]# cat /etc/tuned/active_profile            # state files live in /etc/tuned, not /usr/lib/tuned
oracle throughput-performance

[root@server tuned]# less /etc/tuned/tuned-main.conf     # the daemon's global config — see §19.11
```

| Item (in **`/etc/tuned/`** unless noted) | Purpose |
|---|---|
| `active_profile` | Records the currently active profile(s), read/written by `tuned-adm` |
| `bootcmdline` | Kernel command-line arguments applied by the active profile at next boot |
| `post_loaded_profile` | Tracks the profile applied after a post-boot recommendation pass |
| `profile_mode` | Records how the active profile was selected (manual / auto) |
| `recommend.d/` | Drop-in directory for custom recommendation rules |
| `tuned-main.conf` | The daemon's own global configuration file (§19.11) |
| `/usr/lib/tuned/<profile-name>/tuned.conf` | Per-profile configuration of built-in profiles; each installed profile gets its own directory |

---

## 19.11 `/etc/tuned/tuned-main.conf` — Global Daemon Configuration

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
| `dynamic_tuning` | `1` = enable dynamic tuning (§19.3); `0` = static tuning only |
| `sleep_interval` | Seconds to sleep between checking for events; a **higher** number = lower overhead but slower response |
| `update_interval` | Seconds between dynamic-tuning updates; must be a **multiple of `sleep_interval`** |
| `recommend_command` | `1` = the `recommend` CLI command is available and `recommend.conf` is parsed; `0` = always returns one hardcoded profile (default `balanced`) |

---


---

## 19.12 Custom Tuning Profiles in `/etc/tuned/`

Built-in profiles live under `/usr/lib/tuned/` (don't edit them). To customize, create a **new profile directory under `/etc/tuned/`** with a `tuned.conf` that **includes** a parent profile and overrides only what you need. A profile in `/etc/tuned/` with the same name as a built-in one takes precedence.

> 💡 Newer TuneD releases (RHEL 9.4 and later) keep profiles under `/usr/lib/tuned/profiles/` and `/etc/tuned/profiles/`; the older paths still work. Either way, `tuned-adm list` shows them all.

```bash
[root@server ~]# mkdir /etc/tuned/myprofile
[root@server ~]# vim /etc/tuned/myprofile/tuned.conf
```
```ini
[main]
summary=throughput-performance + lower swappiness
include=throughput-performance

[sysctl]
vm.swappiness=10
vm.dirty_ratio=20

[vm]
transparent_hugepages=never
```
```bash
[root@server ~]# tuned-adm profile myprofile
[root@server ~]# tuned-adm active
Current active profile: myprofile
[root@server ~]# sysctl vm.swappiness                 # confirm the override was applied
vm.swappiness = 10
[root@server ~]# tuned-adm verify                      # check the system matches the profile
Verification succeeded, current system settings match the preset profile.
```

| `tuned.conf` section | Purpose |
|---|---|
| `[main]` | `summary=`, `include=PARENT` (inherit another profile) |
| `[sysctl]` | Kernel parameters (same names as `sysctl -a`) |
| `[vm]` | Virtual-memory settings, e.g. `transparent_hugepages=` |
| `[cpu]` | CPU governor, energy/performance bias, latency |
| `[disk]` | Disk elevator (I/O scheduler), readahead |
| `[bootloader]` | Extra kernel command-line arguments (`cmdline=`) |
| `[script]` | Run a custom script when the profile is applied/removed |

**Files under `/etc/tuned/`**
| File | Purpose |
|---|---|
| `/etc/tuned/active_profile` | The currently active profile name(s), written by `tuned-adm` |
| `/etc/tuned/profile_mode` | `manual` or `auto` — how the profile was chosen |
| `/etc/tuned/tuned-main.conf` | The daemon's global configuration (§19.11) |
| `/etc/tuned/bootcmdline` | Kernel arguments generated by the active profile |
| `/etc/tuned/recommend.d/` | Custom rules for `tuned-adm recommend` |
| `/etc/tuned/<name>/tuned.conf` | Your custom profiles |

> ⚠️ Exam trap: "Set the **recommended** profile" → run `tuned-adm recommend` first and set **that** name with `tuned-adm profile NAME`; don't assume it's `virtual-guest`. Verify with `tuned-adm active`. The setting survives reboots as long as the `tuned` service is **enabled**.

---
## 19.13 Kernel Tunables & Modules — `/proc`, `sysctl`, `modprobe`

### `/proc` and `/proc/sys`
`/proc` is a **virtual filesystem**: its files are generated by the kernel on the fly (size 0 on disk). `/proc/PID/` describes each process; `/proc/sys/` holds **tunable kernel parameters**.

```bash
[root@server ~]# cat /proc/cpuinfo | grep -c processor      # number of CPUs
4
[root@server ~]# head -3 /proc/meminfo
MemTotal:        3836628 kB
MemFree:         2208856 kB
MemAvailable:    3150420 kB
[root@server ~]# cat /proc/sys/vm/swappiness                # a tunable, read as a file
60
[root@server ~]# cat /proc/cmdline                          # kernel command line used at boot
BOOT_IMAGE=(hd0,gpt2)/vmlinuz-5.14.0-427.13.1.el9_4.x86_64 root=/dev/mapper/rhel-root ro crashkernel=1G-4G:192M ...
```

### `sysctl` — read and change kernel parameters
The parameter name is the path under `/proc/sys/` with `/` replaced by `.` (`/proc/sys/net/ipv4/ip_forward` → `net.ipv4.ip_forward`).

```bash
[root@server ~]# sysctl net.ipv4.ip_forward                 # read
net.ipv4.ip_forward = 0
[root@server ~]# sysctl -w net.ipv4.ip_forward=1            # change NOW (lost at reboot)
net.ipv4.ip_forward = 1
[root@server ~]# sysctl -a | grep swappiness                # list all parameters
vm.swappiness = 60
```

**Make it persistent** — drop a file in **`/etc/sysctl.d/`** (name must end in `.conf`):
```bash
[root@server ~]# echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/90-forward.conf
[root@server ~]# echo 'vm.swappiness = 10'     > /etc/sysctl.d/90-swap.conf
[root@server ~]# sysctl -p /etc/sysctl.d/90-forward.conf   # load one file now
net.ipv4.ip_forward = 1
[root@server ~]# sysctl --system                            # load ALL sysctl config files now (as at boot)
```

| Location | Purpose |
|---|---|
| `/usr/lib/sysctl.d/*.conf` | Vendor defaults (don't edit) |
| `/etc/sysctl.d/*.conf` | **Admin settings** — use this |
| `/run/sysctl.d/*.conf` | Runtime |
| `/etc/sysctl.conf` | Old single file; still read last-ish, but prefer `/etc/sysctl.d/` |

> ⚠️ Files are applied in **lexical order of file name** across these directories; a later file wins for the same key. Use a high prefix like `90-` for your overrides. A `tuned` profile's `[sysctl]` section can also set the same keys (see `reapply_sysctl` in `tuned-main.conf`, §19.11).

### Kernel modules — `lsmod`, `modinfo`, `modprobe`
```bash
[root@server ~]# lsmod | head -4                     # loaded modules (from /proc/modules)
Module                  Size  Used by
nft_fib_inet           16384  1
nft_fib_ipv4           16384  1 nft_fib_inet
nft_fib_ipv6           16384  1 nft_fib_inet
[root@server ~]# modinfo xfs | grep -E '^(filename|description|license)'
filename:       /lib/modules/5.14.0-427.13.1.el9_4.x86_64/kernel/fs/xfs/xfs.ko.xz
description:    SGI XFS with ACLs, security attributes, scrub, quota, no debug enabled
license:        GPL
[root@server ~]# modprobe dummy                       # load a module (and its dependencies)
[root@server ~]# lsmod | grep dummy
dummy                  16384  0
[root@server ~]# modprobe -r dummy                    # unload (fails if in use)
```

| Path | Purpose |
|---|---|
| `/lib/modules/$(uname -r)/` | Module files for the running kernel |
| `/etc/modules-load.d/NAME.conf` | Modules to **load at boot** (one name per line) |
| `/etc/modprobe.d/NAME.conf` | Module **options** and **blacklists**: `options MODULE param=value`, `blacklist MODULE` |

```bash
[root@server ~]# echo dummy > /etc/modules-load.d/dummy.conf              # load at every boot
[root@server ~]# echo 'blacklist pcspkr' > /etc/modprobe.d/blacklist-pcspkr.conf   # never auto-load
```

> 💡 Prefer `modprobe` over the low-level `insmod`/`rmmod`: `modprobe` resolves dependencies and reads `/etc/modprobe.d/`.

---

## 19.14 Quick Reference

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
| Daemon's global config file | `/etc/tuned/tuned-main.conf` |
| Custom profile | `/etc/tuned/NAME/tuned.conf` with `include=PARENT` |
| Verify settings match the profile | `tuned-adm verify` |
| Read / set a kernel parameter now | `sysctl KEY`, `sysctl -w KEY=VALUE` |
| Persistent kernel parameter | `/etc/sysctl.d/90-NAME.conf` → `sysctl --system` |
| List / inspect / load / unload modules | `lsmod`, `modinfo MOD`, `modprobe MOD`, `modprobe -r MOD` |
| Load a module at boot / blacklist | `/etc/modules-load.d/NAME.conf`, `blacklist MOD` in `/etc/modprobe.d/NAME.conf` |

---
---

# Chapter 20 — Control Access to Files with ACLs

## 20.1 What ACLs Add to Standard Permissions

Standard permissions (§7) allow exactly **one owner, one group, and "other"**. **POSIX Access Control Lists (ACLs)** let you grant permissions to **additional named users and named groups** on a single file or directory, without changing its owner or group.

- XFS and ext4 on RHEL 9 support ACLs **by default** (no mount option needed).
- Tools: `getfacl` (view) and `setfacl` (change), from the `acl` package (installed by default).
- The file owner (or root) can set ACLs.

**A `+` at the end of the permission string means "this file has an ACL":**
```bash
[root@server ~]# ls -l /srv/reports/q4.txt
-rw-rw-r--+ 1 alice finance 1024 Dec 18 09:10 /srv/reports/q4.txt
```

> ⚠️ When a file has an ACL, the **group** permission bits that `ls -l` shows are the **ACL mask**, not the owning group's permissions. Always use `getfacl` to see the real picture.

---

## 20.2 Viewing ACLs — `getfacl`

```bash
[root@server ~]# getfacl /srv/reports/q4.txt
# file: srv/reports/q4.txt
# owner: alice
# group: finance
user::rw-                 ← file owner (alice)
user:bob:rwx            #effective:rw-     ← named user entry, limited by the mask
group::r--                ← owning group (finance)
group:auditors:r--        ← named group entry
mask::rw-                 ← maximum rights for named users, owning group, named groups
other::r--                ← everyone else
```

| Entry | Meaning |
|---|---|
| `user::` | The file **owner** (same as the user bits) |
| `user:NAME:` | A **named user** |
| `group::` | The **owning group** |
| `group:NAME:` | A **named group** |
| `mask::` | Upper limit for named users, owning group and named groups |
| `other::` | Everyone else (same as the other bits) |
| `default:...` | **Default ACL** entries on a directory (inherited by new files, §20.5) |

---

## 20.3 The ACL Mask & Effective Rights

The **mask** is the **maximum** permission that **named users, the owning group and named groups** can have. Their **effective** permission = entry **AND** mask. The owner (`user::`) and `other::` are **not** limited by the mask.

```
user:bob:rwx   AND   mask::rw-   =   effective rw-   (bob can't execute)
```

- `setfacl` **recalculates the mask automatically** every time you add/modify an entry (to the union of all group-class entries), unless you use `-n`.
- **`chmod g=...` on a file with an ACL changes the MASK**, not the owning group entry. `chmod g-w` can silently take write away from every named user and group.

```bash
[root@server ~]# chmod g-w /srv/reports/q4.txt
[root@server ~]# getfacl -p /srv/reports/q4.txt | grep -E 'bob|mask'
user:bob:rwx            #effective:r--
mask::r--
```

---

## 20.4 Changing ACLs — `setfacl`

| Option | Meaning |
|---|---|
| `-m ENTRY` | **Modify/add** an entry: `u:NAME:perms`, `g:NAME:perms`, `o::perms`, `m::perms` |
| `-x ENTRY` | **Remove** an entry: `u:NAME`, `g:NAME` |
| `-b` | Remove **all** extended ACL entries (back to plain permissions) |
| `-k` | Remove the **default** ACL only |
| `-R` | Recursive |
| `-d` | Operate on the **default** ACL (directories) — same as prefixing entries with `d:` |
| `-n` | Don't recalculate the mask |
| `--set=...` / `--set-file=FILE` | Replace the whole ACL |

```bash
[root@server ~]# setfacl -m u:bob:rw /srv/reports/q4.txt          # give bob read+write
[root@server ~]# setfacl -m g:auditors:r /srv/reports/q4.txt      # give group auditors read
[root@server ~]# setfacl -m u:carol:- /srv/reports/q4.txt         # carol gets NO access (even if in finance)
[root@server ~]# setfacl -m u:bob:rw,g:auditors:r file            # several entries at once
[root@server ~]# setfacl -m m::r /srv/reports/q4.txt              # set the mask explicitly
[root@server ~]# setfacl -x u:bob /srv/reports/q4.txt             # remove bob's entry
[root@server ~]# setfacl -b /srv/reports/q4.txt                   # remove ALL ACL entries ("+" disappears)
[root@server ~]# setfacl -R -m g:auditors:rX /srv/reports         # recursive; X = execute only on dirs (and already-executable files)
```

> 💡 Use capital **`X`** with `-R`: directories need `x` to be entered, but you usually don't want to make every regular file executable.

**Copy one file's ACL to another:**
```bash
[root@server ~]# getfacl file-A | setfacl --set-file=- file-B
```

> ⚠️ Backups & copies: `cp -a` and `tar --acls` keep ACLs; plain `cp` (without `-a`/`--preserve=all`) and plain `tar` do not.

---

## 20.5 Default ACLs on Directories

A **default ACL** exists only on **directories**. It is not used for access to the directory itself — it is **copied onto new files and subdirectories** created inside it (subdirectories also inherit it as their own default ACL).

```bash
[root@server ~]# setfacl -m d:g:auditors:rx /srv/reports         # default entry (d: prefix)
[root@server ~]# setfacl -d -m g:auditors:rx /srv/reports        # same, using -d
[root@server ~]# getfacl -p /srv/reports
# file: /srv/reports
# owner: root
# group: finance
user::rwx
group::rwx
other::---
default:user::rwx
default:group::rwx
default:group:auditors:r-x
default:mask::rwx
default:other::---
[root@server ~]# touch /srv/reports/new.txt; getfacl -p /srv/reports/new.txt | grep auditors
group:auditors:r-x            #effective:r--         ← files are created without x, so the mask is rw-
[root@server ~]# setfacl -k /srv/reports                          # remove only the default ACL
```

> ⚠️ A default ACL only affects files created **after** it is set. For existing content, also run a normal recursive ACL: `setfacl -R -m g:auditors:rX /srv/reports`.

> ⚠️ Giving a user access to a directory **and** everything that will be created in it usually needs **both**: `setfacl -R -m u:NAME:rwX DIR` (existing) **and** `setfacl -R -m d:u:NAME:rwX DIR` (future).

---

## 20.6 Worked Example — Shared Directory with Per-User Exceptions

*Task: `/shares/content` is owned by `root:contractors` (rwx for the group, nothing for others, setgid). User `contractor3` must have **read-only** access; group `operators` must have **read/write**; this must also apply to files created in the future.*

```bash
[root@server ~]# mkdir -p /shares/content
[root@server ~]# chown root:contractors /shares/content
[root@server ~]# chmod 2770 /shares/content
[root@server ~]# setfacl -R -m u:contractor3:rX,g:operators:rwX /shares/content       # existing items
[root@server ~]# setfacl -R -m d:u:contractor3:rX,d:g:operators:rwX /shares/content   # future items
[root@server ~]# getfacl -p /shares/content
# file: /shares/content
# owner: root
# group: contractors
# flags: -s-
user::rwx
user:contractor3:r-x
group::rwx
group:operators:rwx
mask::rwx
other::---
default:user::rwx
default:user:contractor3:r-x
default:group::rwx
default:group:operators:rwx
default:mask::rwx
default:other::---

# --- verify ---
[root@server ~]# su - contractor3 -c 'touch /shares/content/x'
touch: cannot touch '/shares/content/x': Permission denied
[root@server ~]# su - opuser -c 'echo hi > /shares/content/ops.txt'      # opuser is in operators
[root@server ~]# su - contractor3 -c 'cat /shares/content/ops.txt'
hi
[root@server ~]# ls -ld /shares/content
drwxrws---+ 2 root contractors 21 Dec 18 10:02 /shares/content
```

---

## 20.7 Quick Reference

| Task | Command |
|---|---|
| Does a file have an ACL? | `ls -l` shows a trailing `+` |
| View ACL | `getfacl FILE` |
| Add/modify named user / group | `setfacl -m u:NAME:rwx FILE`, `setfacl -m g:NAME:rx FILE` |
| Deny a specific user | `setfacl -m u:NAME:- FILE` |
| Set the mask | `setfacl -m m::rx FILE` |
| Remove one entry | `setfacl -x u:NAME FILE` |
| Remove all ACL entries | `setfacl -b FILE` |
| Recursive (X = dirs only) | `setfacl -R -m g:NAME:rX DIR` |
| Default ACL on a directory | `setfacl -m d:u:NAME:rwx DIR` (or `setfacl -d -m ...`) |
| Remove default ACL | `setfacl -k DIR` |
| Copy an ACL | `getfacl A \| setfacl --set-file=- B` |
| Keep ACLs when copying/archiving | `cp -a`, `tar --acls`, `rsync -A` |

---
---

# Chapter 21 — Manage SELinux Security

## 21.1 SELinux Concepts

**Security-Enhanced Linux (SELinux)** adds **Mandatory Access Control (MAC)** on top of standard permissions (DAC). Even if `rwx` bits allow an access, SELinux policy must **also** allow it. A compromised web server running as `apache` still can't read `/etc/shadow` or home directories, because its process **domain** isn't allowed to touch those file **types**.

- RHEL 9 uses the **targeted** policy: confined system services run in their own domains (`httpd_t`, `sshd_t`…); normal user logins are mostly `unconfined_t`.
- Decisions are based on **labels (contexts)** attached to every process, file, port and other object.
- Denials are logged as **AVC** (Access Vector Cache) messages in `/var/log/audit/audit.log`.

> 💡 SELinux is checked **after** DAC. If standard permissions already deny access, you get a normal "Permission denied" and no AVC. If permissions allow it but SELinux denies it, you also get "Permission denied" — plus an AVC record. Always check both.

---

## 21.2 SELinux Modes — `getenforce`, `setenforce`, `/etc/selinux/config`

| Mode | Behaviour |
|---|---|
| **Enforcing** | Policy is enforced; denials are blocked **and** logged (RHEL 9 default) |
| **Permissive** | Nothing is blocked, but would-be denials are **logged** — for troubleshooting |
| **Disabled** | SELinux is off entirely; no labels are maintained (not recommended) |

```bash
[root@server ~]# getenforce
Enforcing
[root@server ~]# setenforce 0          # Permissive — runtime only, until reboot
[root@server ~]# getenforce
Permissive
[root@server ~]# setenforce 1          # back to Enforcing
[root@server ~]# sestatus | head -5
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
```

**Persistent mode — `/etc/selinux/config`:**
```ini
# /etc/selinux/config
SELINUX=enforcing        # enforcing | permissive | disabled
SELINUXTYPE=targeted     # policy: targeted | minimum | mls
```

| Method | Scope |
|---|---|
| `setenforce 0\|1` | Runtime only (Enforcing ↔ Permissive); cannot enable/disable SELinux |
| `SELINUX=` in `/etc/selinux/config` | Mode at next boot |
| Kernel argument `enforcing=0` | Boot in Permissive this time (e.g. add it in GRUB with `e`) |
| Kernel argument `selinux=0` | Disable SELinux completely at boot |

> ⚠️ RHEL 9 change: setting `SELINUX=disabled` in the config file **no longer fully disables** SELinux at boot — the kernel still initializes it and policy just isn't loaded. To really disable it, use the **`selinux=0`** kernel argument (`grubby --update-kernel ALL --args selinux=0`). For troubleshooting, use **Permissive**, never Disabled.

> ⚠️ Switching from Disabled back to Enforcing requires a full **relabel** (`touch /.autorelabel` and reboot) because files created while disabled have no labels.

---

## 21.3 SELinux Contexts — `ls -Z`, `ps -Z`, `id -Z`

Every context has **four fields**: `user:role:type:level`

```bash
[root@server ~]# ls -Z /var/www/html/index.html
unconfined_u:object_r:httpd_sys_content_t:s0 /var/www/html/index.html
[root@server ~]# ls -Zd /etc /home/student
system_u:object_r:etc_t:s0 /etc
unconfined_u:object_r:user_home_dir_t:s0 /home/student
[root@server ~]# ps -eZ | grep httpd
system_u:system_r:httpd_t:s0     1912 ?        00:00:00 httpd
[root@server ~]# id -Z
unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
```

| Field | Example | Meaning |
|---|---|---|
| **user** | `system_u`, `unconfined_u` | SELinux user (mapped from the Linux user) |
| **role** | `object_r` (files), `system_r` (processes) | Role for role-based access control |
| **type** | `httpd_sys_content_t`, `httpd_t` | **The field that matters** in the targeted policy: process **domain** ↔ file **type** rules |
| **level** | `s0`, `s0:c1,c2` | MLS/MCS sensitivity and categories (used by containers/sVirt) |

**Type enforcement in one picture:**
```
process httpd (domain httpd_t) ──allowed──► files of type httpd_sys_content_t  ✔
process httpd (domain httpd_t) ──DENIED───► files of type user_home_t           ✘  (AVC logged)
```

**Other commands that show contexts:** `ls -Z`, `ps -Z`/`ps -eZ`, `id -Z`, `ss -Ztlnp` (sockets), `stat` (shows `Context:`), `cp --preserve=context`, `mkdir -Z`.

---

## 21.4 How New Files Get Their Context — and the `mv` vs `cp` Trap

- A **new** file normally inherits the type of its **parent directory** (e.g. created in `/var/www/html` → `httpd_sys_content_t`).
- **`cp`** creates a new file → it gets the **destination's** context. ✅
- **`mv`** keeps the **original** context (it's the same inode). ❌ A file created in `/root` and moved into `/var/www/html` stays `admin_home_t` → httpd gets "403 Forbidden".

```bash
[root@server ~]# echo hi > /root/page.html; mv /root/page.html /var/www/html/
[root@server ~]# ls -Z /var/www/html/page.html
unconfined_u:object_r:admin_home_t:s0 /var/www/html/page.html       ← wrong type
[root@server ~]# restorecon -v /var/www/html/page.html
Relabeled /var/www/html/page.html from unconfined_u:object_r:admin_home_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0
```

---

## 21.5 Changing File Contexts — `chcon` vs `semanage fcontext` + `restorecon`

| | `chcon` | `semanage fcontext` + `restorecon` |
|---|---|---|
| What it changes | The label on the file **right now** | The **policy rule** (which label a path *should* have), then applies it |
| Survives `restorecon` / full relabel? | **No** — reverted | **Yes** — persistent |
| Use for | Quick tests only | **Everything on the exam / in production** |

```bash
[root@server ~]# chcon -t httpd_sys_content_t /web/index.html      # temporary
[root@server ~]# restorecon -v /web/index.html                      # reverts it to the policy's default
Relabeled /web/index.html from ...:httpd_sys_content_t:s0 to ...:default_t:s0
```

### The persistent way
```bash
[root@server ~]# semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'   # 1. add a rule (regex!)
[root@server ~]# restorecon -Rv /web                                          # 2. apply it to existing files
Relabeled /web from unconfined_u:object_r:default_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0
Relabeled /web/index.html from unconfined_u:object_r:default_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0
[root@server ~]# semanage fcontext -l -C                                     # list LOCAL customizations only
SELinux fcontext                                   type               Context
/web(/.*)?                                         all files          system_u:object_r:httpd_sys_content_t:s0
[root@server ~]# semanage fcontext -l | grep '/var/www'                       # see how the policy labels a path
```

| `semanage fcontext` option | Meaning |
|---|---|
| `-a` / `-m` / `-d` | Add / modify / delete a rule |
| `-t TYPE` | The type to assign |
| `-l` / `-l -C` | List all rules / only your local changes |
| `-e SRC DEST` | **Equivalence**: label `DEST` like `SRC` (e.g. `-e /var/www /web`) |

| `restorecon` option | Meaning |
|---|---|
| `-R` | Recursive |
| `-v` | Show what was changed |
| `-n` | Dry run — show what *would* change |
| `-F` | Force reset of the whole context (user/role too) |

> ⚠️ The path in `semanage fcontext` is a **regular expression**, not a glob. `'/web(/.*)?'` = the directory **and** everything under it. Quote it, so the shell doesn't touch it.

> ⚠️ `semanage` comes from **`policycoreutils-python-utils`**. If it's missing: `dnf install policycoreutils-python-utils` (find it with `dnf provides */semanage`).

---

## 21.6 SELinux Booleans — `getsebool`, `setsebool -P`

**Booleans** are on/off switches that enable optional parts of the policy without writing policy (e.g. "may httpd serve users' home directories?").

```bash
[root@server ~]# getsebool -a | grep httpd_enable_homedirs
httpd_enable_homedirs --> off
[root@server ~]# semanage boolean -l | grep httpd_enable_homedirs     # with description, current & default
httpd_enable_homedirs     (off  ,  off)  Allow httpd to enable homedirs
[root@server ~]# setsebool httpd_enable_homedirs on                   # runtime only
[root@server ~]# setsebool -P httpd_enable_homedirs on                # PERSISTENT (writes policy, takes a few seconds)
[root@server ~]# semanage boolean -l -C                               # booleans you changed from the default
SELinux boolean                State  Default Description
httpd_enable_homedirs          (on   ,   on)  Allow httpd to enable homedirs
```

| Common boolean | Allows |
|---|---|
| `httpd_enable_homedirs` | Apache to serve `~/public_html` |
| `httpd_can_network_connect` | Apache to make outbound network connections (reverse proxy) |
| `httpd_can_network_connect_db` | Apache to connect to a database server |
| `httpd_use_nfs` | Apache to serve content from NFS |
| `use_nfs_home_dirs` | Home directories on NFS |
| `ftpd_anon_write` | Anonymous FTP uploads |
| `container_manage_cgroup` | Containers to manage cgroups (e.g. systemd inside a container) |

> ⚠️ Without **`-P`** the boolean resets at reboot — a classic exam point loss. Find booleans with `getsebool -a | grep KEYWORD` or `semanage boolean -l | grep KEYWORD`, and read `man 8 httpd_selinux` (install `selinux-policy-doc`).

---

## 21.7 Port Labels — `semanage port`

Services may only **bind** to ports labeled with their port type. Apache (`httpd_t`) can listen on ports of type `http_port_t`:

```bash
[root@server ~]# semanage port -l | grep -w http_port_t
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
[root@server ~]# semanage port -a -t http_port_t -p tcp 82            # allow httpd on TCP 82
[root@server ~]# semanage port -l -C                                  # your local port changes
SELinux Port Type              Proto    Port Number
http_port_t                    tcp      82
[root@server ~]# semanage port -m -t http_port_t -p tcp 8080          # -m if the port already has ANOTHER type
[root@server ~]# semanage port -d -t http_port_t -p tcp 82            # remove
```

> ⚠️ Use `-a` for an unlabeled port; if the port already belongs to another type (e.g. 8080 is `http_cache_port_t`), `-a` fails with `Port tcp/8080 already defined` → use **`-m`** to modify. Port labels are always persistent. The **firewall** must also allow the port (§26).

---

## 21.8 Troubleshooting SELinux — AVCs, `ausearch`, `sealert`

**Workflow:** something says "Permission denied" → (1) check normal permissions → (2) look for AVCs → (3) fix the **label**, **boolean** or **port** — **never** "fix" it by disabling SELinux.

```bash
[root@server ~]# tail /var/log/audit/audit.log | grep AVC
type=AVC msg=audit(1734512345.123:512): avc:  denied  { getattr } for  pid=1912 comm="httpd" path="/web/index.html" dev="vda4" ino=1234 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=0
[root@server ~]# ausearch -m AVC -ts recent        # AVCs from the last 10 minutes (-ts today / boot / time)
[root@server ~]# journalctl -t setroubleshoot --since -10min
Dec 18 10:40:12 server setroubleshoot[2210]: SELinux is preventing /usr/sbin/httpd from getattr access on the file /web/index.html. For complete SELinux messages run: sealert -l 3c7b...
[root@server ~]# sealert -l 3c7b...               # explanation + suggested fix
```

**Reading an AVC:**
| Field | Meaning |
|---|---|
| `denied { getattr }` | The permission that was refused |
| `comm="httpd"` | The program |
| `path=` / `name=` | The target object |
| `scontext=...httpd_t` | **Source** (process) context |
| `tcontext=...default_t` | **Target** (object) context — here the wrong file type |
| `tclass=file` | Object class (file, dir, tcp_socket…) |

| Tool / package | Purpose |
|---|---|
| `/var/log/audit/audit.log` | Raw AVC records (written by `auditd`) |
| `ausearch -m AVC [-ts recent]` | Search the audit log (`audit` package) |
| `setroubleshoot-server` | Analyzes AVCs and logs human-readable messages to the journal / `/var/log/messages` |
| `sealert -l ID` / `sealert -a /var/log/audit/audit.log` | Explain one alert / all alerts with fix suggestions |
| `audit2why` | Explain why a denial happened |
| `audit2allow` | Generate a custom policy module (last resort — usually wrong for exam tasks) |

> 💡 Most "SELinux problems" are one of three things: a **wrong file type** (fix: `semanage fcontext` + `restorecon`), a **boolean** that's off (fix: `setsebool -P`), or a **non-standard port** (fix: `semanage port -a`). `sealert` usually tells you which.

---

## 21.9 Worked Example — Apache Serving `/web` on Port 82

*Task: httpd must serve `/web/index.html` on TCP port 82, in Enforcing mode, and keep working after a reboot and a relabel.*

```bash
[root@server ~]# dnf install -y httpd policycoreutils-python-utils setroubleshoot-server
[root@server ~]# mkdir /web && echo 'Hello from /web' > /web/index.html
[root@server ~]# sed -i 's#^DocumentRoot "/var/www/html"#DocumentRoot "/web"#; s#^<Directory "/var/www">#<Directory "/web">#; s#^Listen 80$#Listen 82#' /etc/httpd/conf/httpd.conf
[root@server ~]# systemctl enable --now httpd
Job for httpd.service failed because the control process exited with error code.
[root@server ~]# journalctl -u httpd -n 3 --no-pager
... (13)Permission denied: AH00072: make_sock: could not bind to address [::]:82
[root@server ~]# semanage port -a -t http_port_t -p tcp 82          # fix 1: port label
[root@server ~]# systemctl enable --now httpd
[root@server ~]# curl -s localhost:82
<!DOCTYPE HTML PUBLIC ...403 Forbidden...                              ← still wrong
[root@server ~]# ls -Zd /web /web/index.html
unconfined_u:object_r:default_t:s0 /web
unconfined_u:object_r:default_t:s0 /web/index.html
[root@server ~]# semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'   # fix 2: file context rule
[root@server ~]# restorecon -Rv /web
[root@server ~]# curl -s localhost:82
Hello from /web
[root@server ~]# firewall-cmd --permanent --add-port=82/tcp && firewall-cmd --reload   # fix 3: firewall (§26)
[root@server ~]# getenforce
Enforcing
```

> ⚠️ Common mistakes: using `chcon` (lost after relabel), forgetting `restorecon` after `semanage fcontext -a`, a glob (`/web/*`) instead of the regex `'/web(/.*)?'`, forgetting the firewall, and "solving" it with `setenforce 0`.

---

## 21.10 Quick Reference

| Task | Command |
|---|---|
| Current mode / full status | `getenforce`, `sestatus` |
| Permissive / Enforcing now | `setenforce 0`, `setenforce 1` |
| Persistent mode | `SELINUX=enforcing` in `/etc/selinux/config` |
| Disable completely (boot arg) | `grubby --update-kernel ALL --args selinux=0` |
| File / process / user contexts | `ls -Z`, `ps -eZ`, `id -Z` |
| Temporary label change | `chcon -t TYPE FILE` |
| Persistent label rule | `semanage fcontext -a -t TYPE '/path(/.*)?'` |
| Apply rules to files | `restorecon -Rv /path` |
| List local fcontext rules | `semanage fcontext -l -C` |
| List / set boolean persistently | `getsebool -a`, `setsebool -P NAME on` |
| Boolean descriptions | `semanage boolean -l` |
| Allow a service on a port | `semanage port -a -t TYPE -p tcp PORT` (`-m` if already typed) |
| List port labels | `semanage port -l` |
| Recent denials | `ausearch -m AVC -ts recent` |
| Explain a denial | `sealert -l ID`, `sealert -a /var/log/audit/audit.log` |
| Relabel whole FS at next boot | `touch /.autorelabel` |
| Install semanage | `dnf install policycoreutils-python-utils` |

---
---

# Chapter 22 — Manage Basic Storage: Partitions, File Systems, fstab & Swap

## 22.1 Partitioning Schemes — MBR vs GPT

| | **MBR** (msdos) | **GPT** |
|---|---|---|
| Firmware | Legacy BIOS | UEFI (also works with BIOS via a BIOS boot partition) |
| Max disk size | **2 TiB** | ~8 ZiB (practically unlimited) |
| Partitions | **4 primary**, or 3 primary + 1 **extended** holding **logical** partitions (numbered from 5) | Up to **128** by default, no primary/extended distinction |
| Partition table copies | One (in the first sector) | Primary at the start **+ backup** at the end of the disk, with CRC checksums |
| Identifiers | Partition type byte (e.g. `83` Linux, `82` swap, `8e` LVM) | Type GUIDs, plus a unique GUID and an optional **name** per partition |

> 💡 Rule of thumb on RHEL 9: use **GPT** unless something forces MBR (very old BIOS-only boot disks).

**Tools**
| Tool | Works with | Style |
|---|---|---|
| `parted` | MBR + GPT | Interactive **or** scriptable one-liners (`parted -s`) — the RH134 tool |
| `fdisk` | MBR + GPT | Interactive menu |
| `gdisk` | GPT only | Interactive, fdisk-like |
| `lsblk`, `blkid` | — | Inspect devices (§15.2) |

---

## 22.2 Partitioning with `parted`

```bash
[root@server ~]# lsblk /dev/vdb
NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
vdb  252:16   0   5G  0 disk
[root@server ~]# parted /dev/vdb print
Error: /dev/vdb: unrecognised disk label
Model: Virtio Block Device (virtblk)
Disk /dev/vdb: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: unknown
```

### Create a partition table, then partitions
```bash
[root@server ~]# parted /dev/vdb mklabel gpt                         # or: mklabel msdos
[root@server ~]# parted /dev/vdb mkpart backup xfs 2048s 1000MB       # GPT: NAME FS-TYPE START END
[root@server ~]# parted /dev/vdb mkpart swap1 linux-swap 1001MB 1501MB
[root@server ~]# parted /dev/vdb print
Model: Virtio Block Device (virtblk)
Disk /dev/vdb: 5369MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system  Name    Flags
 1      1049kB  1000MB  999MB   xfs          backup
 2      1001MB  1501MB  500MB                swap1   swap
[root@server ~]# udevadm settle                                       # wait until /dev/vdb1, /dev/vdb2 exist
```

| `parted` command | Meaning |
|---|---|
| `print` | Show the partition table |
| `mklabel gpt\|msdos` | Write a **new, empty** partition table (destroys existing partitions!) |
| `mkpart NAME FSTYPE START END` | GPT: create a partition (NAME is a label) |
| `mkpart primary\|extended\|logical FSTYPE START END` | MBR: create a partition |
| `rm N` | Delete partition N |
| `set N lvm on` / `set N swap on` | Set a partition flag |
| `unit s\|MiB\|GB` | Display/enter sizes in sectors, MiB, GB… |
| `-s` | Script mode: never prompt (for one-liners) |

> ⚠️ `parted` applies changes **immediately** — there is no "write" step like in `fdisk` (`w`). Double-check the device name with `lsblk` first.

> ⚠️ The **FSTYPE** given to `mkpart` only sets the partition **type** — it does **not** create a filesystem. You still need `mkfs` (§22.3) or `mkswap`.

> 💡 Start the first partition at `2048s` (= 1 MiB) for correct alignment. Units: `MB` = 10⁶ bytes, `MiB` = 2²⁰ bytes.

**Interactive `fdisk` (MBR/GPT) in brief:** `fdisk /dev/vdc` → `g` (new GPT) or `o` (new MBR) → `n` new partition → accept start, type `+1G` for size → `t` change type (e.g. `swap`, `lvm`) → `p` print → **`w` write and exit**.

---

## 22.3 Creating File Systems — `mkfs`

```bash
[root@server ~]# mkfs.xfs /dev/vdb1
meta-data=/dev/vdb1              isize=512    agcount=4, agsize=60992 blks
...
[root@server ~]# mkfs.ext4 /dev/vdc1
mke2fs 1.46.5 (30-Dec-2021)
Creating filesystem with 262144 4k blocks and 65536 inodes
...
Writing superblocks and filesystem accounting information: done
[root@server ~]# blkid /dev/vdb1
/dev/vdb1: UUID="a8063676-44dd-409a-b584-68be2c9f5570" BLOCK_SIZE="512" TYPE="xfs" PARTLABEL="backup" PARTUUID="..."
```

| | **XFS** (RHEL default) | **ext4** |
|---|---|---|
| Create | `mkfs.xfs DEV` | `mkfs.ext4 DEV` |
| Grow (mounted) | `xfs_growfs MOUNTPOINT` | `resize2fs DEV` |
| Shrink | **Not possible** | Possible (unmounted) |
| Repair | `xfs_repair DEV` (unmounted) | `e2fsck -f DEV` / `fsck.ext4` |
| Label | `xfs_admin -L NAME DEV` | `e2label DEV NAME` |

> 💡 `mkfs.xfs -f` overwrites an existing filesystem signature; without `-f` it refuses (a useful safety net).

---

## 22.4 Persistent Mounts — `/etc/fstab`

```
UUID=a8063676-44dd-409a-b584-68be2c9f5570   /backup   xfs    defaults   0 0
  │                                            │        │        │       │ │
  1. device                                    2. mount 3. type  4. opts 5 6
```

| # | Field | Meaning |
|---|---|---|
| 1 | **Device** | `UUID=...` (recommended — stable across reboots and disk reordering), `LABEL=...`, `/dev/mapper/vg-lv`, or `/dev/vdb1` (can change!) |
| 2 | **Mount point** | Existing directory (`none` for swap) |
| 3 | **FS type** | `xfs`, `ext4`, `swap`, `nfs`, `vfat`… |
| 4 | **Options** | `defaults` (= `rw,suid,dev,exec,auto,nouser,async`), or a comma list: `ro`, `noexec`, `nofail`, `_netdev`, `pri=`… |
| 5 | **dump** | `0` = don't back up with `dump` (always 0 today) |
| 6 | **fsck order** | `0` = no check (XFS, swap, network), `1` = root, `2` = other ext4 filesystems |

```bash
[root@server ~]# mkdir /backup
[root@server ~]# lsblk -fp /dev/vdb1                                  # copy the UUID from here (or blkid)
[root@server ~]# echo 'UUID=a8063676-44dd-409a-b584-68be2c9f5570 /backup xfs defaults 0 0' >> /etc/fstab
[root@server ~]# systemctl daemon-reload                               # systemd re-reads fstab into .mount units
[root@server ~]# mount -a                                               # mount everything in fstab that isn't mounted yet
[root@server ~]# findmnt /backup
TARGET  SOURCE    FSTYPE OPTIONS
/backup /dev/vdb1 xfs    rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota
[root@server ~]# findmnt --verify                                       # sanity-check all of fstab
Success, no errors or warnings detected
```

> ⚠️ **Always** test with `mount -a` (and `findmnt --verify`) **before rebooting**. A typo in `/etc/fstab` can drop the system into **emergency mode** at boot (repair steps in §25.5). `mount -a` silently does nothing for entries that are already mounted — unmount first if you changed an existing line.

> ⚠️ After editing `/etc/fstab`, run **`systemctl daemon-reload`**; otherwise `mount` may warn that "fstab has been modified, but systemd still uses the old version".

> 💡 `nofail` lets the system finish booting even if that device is missing — useful for removable or non-critical disks.

---

## 22.5 Swap Space

**Swap** is disk space the kernel uses for memory pages that don't fit in RAM. It can be a **partition** (typical) or a **file**.

```bash
[root@server ~]# parted /dev/vdb mkpart swap1 linux-swap 1001MB 1501MB   # (done in §22.2)
[root@server ~]# mkswap /dev/vdb2                                         # write the swap signature
Setting up swapspace version 1, size = 476 MiB (499118080 bytes)
no label, UUID=cb7f71ca-ee82-430e-ad4b-7dda12632328
[root@server ~]# swapon /dev/vdb2                                         # activate now
[root@server ~]# swapon --show
NAME      TYPE      SIZE USED PRIO
/dev/vda3 partition   1G   0B   -2
/dev/vdb2 partition 476M   0B   -3
[root@server ~]# free -h | grep Swap
Swap:          1.5Gi          0B       1.5Gi
```

**Persistent swap in `/etc/fstab`:**
```
UUID=cb7f71ca-ee82-430e-ad4b-7dda12632328   none   swap   defaults   0 0
UUID=cb7f71ca-ee82-430e-ad4b-7dda12632328   none   swap   pri=10     0 0   ← with a priority
```
```bash
[root@server ~]# systemctl daemon-reload
[root@server ~]# swapon -a                       # activate all swap entries from fstab (mount -a ignores swap)
[root@server ~]# swapoff /dev/vdb2               # deactivate (pages are moved back to RAM)
```

**Swap priority**
- Default priorities are **negative** and assigned in activation order (`-2`, `-3`…).
- Higher `pri=` = used **first**. Areas with the **same** priority are used round-robin.
- Range `-1` to `32767` when set by hand.

> ⚠️ For swap entries, the mount point field is `none` and the type is `swap`. `mount -a` does **not** activate swap — use **`swapon -a`** (and check `swapon --show`).

**Swap file (alternative):**
```bash
dd if=/dev/zero of=/swapfile bs=1M count=512 && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
# fstab:  /swapfile  none  swap  defaults  0 0
```

---

## 22.6 Worked Example — New Disk: Data Partition + Swap, Persistent

*Task on `/dev/vdc` (GPT): a 1 GiB XFS partition mounted at `/archive`, and a 512 MiB swap partition with priority 5; both must survive reboot.*

```bash
[root@server ~]# parted -s /dev/vdc mklabel gpt
[root@server ~]# parted -s /dev/vdc mkpart archive xfs 1MiB 1025MiB
[root@server ~]# parted -s /dev/vdc mkpart swap2 linux-swap 1025MiB 1537MiB
[root@server ~]# udevadm settle && lsblk /dev/vdc
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vdc    252:32   0    5G  0 disk
├─vdc1 252:33   0    1G  0 part
└─vdc2 252:34   0  512M  0 part
[root@server ~]# mkfs.xfs /dev/vdc1 && mkswap /dev/vdc2
[root@server ~]# mkdir /archive
[root@server ~]# U1=$(blkid -s UUID -o value /dev/vdc1); U2=$(blkid -s UUID -o value /dev/vdc2)
[root@server ~]# echo "UUID=$U1 /archive xfs defaults 0 0" >> /etc/fstab
[root@server ~]# echo "UUID=$U2 none swap pri=5 0 0" >> /etc/fstab
[root@server ~]# systemctl daemon-reload && mount -a && swapon -a
[root@server ~]# findmnt /archive; swapon --show
TARGET   SOURCE    FSTYPE OPTIONS
/archive /dev/vdc1 xfs    rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota
NAME      TYPE      SIZE USED PRIO
/dev/vda3 partition   1G   0B   -2
/dev/vdc2 partition 512M   0B    5
```

> 💡 `blkid -s UUID -o value DEV` prints **only** the UUID — handy to avoid copy/paste typos in fstab.

---

## 22.7 Quick Reference

| Task | Command |
|---|---|
| List disks/partitions + FS info | `lsblk`, `lsblk -fp`, `blkid` |
| Show partition table | `parted /dev/vdb print` |
| New GPT / MBR label | `parted /dev/vdb mklabel gpt` / `msdos` |
| Create partition (GPT) | `parted /dev/vdb mkpart NAME xfs 1MiB 1GiB` |
| Create partition (MBR) | `parted /dev/vdb mkpart primary xfs 1MiB 1GiB` |
| Delete partition | `parted /dev/vdb rm N` |
| Wait for device nodes | `udevadm settle` |
| Make XFS / ext4 | `mkfs.xfs DEV`, `mkfs.ext4 DEV` |
| Only the UUID | `blkid -s UUID -o value DEV` |
| fstab line (filesystem) | `UUID=... /mnt xfs defaults 0 0` |
| fstab line (swap) | `UUID=... none swap defaults 0 0` (`pri=N`) |
| Apply fstab | `systemctl daemon-reload; mount -a; swapon -a` |
| Verify fstab | `findmnt --verify` |
| Create / enable / show swap | `mkswap DEV`, `swapon DEV`, `swapon --show`, `free -h` |
| Disable swap | `swapoff DEV` |

---
---

# Chapter 23 — Manage the Storage Stack: LVM, Stratis & VDO

## 23.1 The RHEL Storage Stack

```
   ┌──────────────────────── applications / users ────────────────────────┐
   │   File systems:  XFS · ext4   (or Stratis file systems, NFS, …)       │
   ├──────────────────────────────────────────────────────────────────────┤
   │   Logical Volumes (LVM LV)   ·   Stratis pools   ·   VDO (via LVM)    │
   ├──────────────────────────────────────────────────────────────────────┤
   │   Volume Groups (LVM VG)                                              │
   ├──────────────────────────────────────────────────────────────────────┤
   │   Physical Volumes (LVM PV)   ·   (optionally RAID / multipath / LUKS)│
   ├──────────────────────────────────────────────────────────────────────┤
   │   Block devices: disks, partitions (/dev/vdb, /dev/vdb1, /dev/nvme0n1)│
   └──────────────────────────────────────────────────────────────────────┘
```

All of these are built on the kernel's **device mapper** — LVM volumes appear as `/dev/mapper/VG-LV` (also linked as `/dev/VG/LV`).

---

## 23.2 LVM Concepts

| Term | Meaning |
|---|---|
| **PV** — Physical Volume | A disk or partition initialized for LVM (`pvcreate`) |
| **VG** — Volume Group | A **pool** of one or more PVs |
| **PE** — Physical Extent | The VG is divided into equal chunks; default **4 MiB** (set with `vgcreate -s`) |
| **LV** — Logical Volume | A virtual "partition" carved from a VG's extents; holds a filesystem or swap |
| **LE** — Logical Extent | An LV's extents, mapped 1:1 to PEs |

**Why LVM?** Resize volumes online, span several disks, add disks to a pool later, move data between disks (`pvmove`), snapshots.

---

## 23.3 Building LVM Storage — PV → VG → LV → FS

```bash
# 1. Partitions with the LVM flag (whole disks also work: pvcreate /dev/vdd)
[root@server ~]# parted -s /dev/vdb mklabel gpt mkpart first 1MiB 769MiB set 1 lvm on
[root@server ~]# parted -s /dev/vdb mkpart second 770MiB 1026MiB set 2 lvm on
[root@server ~]# udevadm settle

# 2. Physical volumes
[root@server ~]# pvcreate /dev/vdb1 /dev/vdb2
  Physical volume "/dev/vdb1" successfully created.
  Physical volume "/dev/vdb2" successfully created.

# 3. Volume group
[root@server ~]# vgcreate vg01 /dev/vdb1 /dev/vdb2
  Volume group "vg01" successfully created

# 4. Logical volume
[root@server ~]# lvcreate -n lv01 -L 700M vg01
  Logical volume "lv01" created.

# 5. Filesystem + persistent mount
[root@server ~]# mkfs.xfs /dev/vg01/lv01
[root@server ~]# mkdir /data
[root@server ~]# echo '/dev/vg01/lv01 /data xfs defaults 0 0' >> /etc/fstab
[root@server ~]# systemctl daemon-reload && mount -a
[root@server ~]# df -h /data
Filesystem             Size  Used Avail Use% Mounted on
/dev/mapper/vg01-lv01  696M   38M  658M   6% /data
```

> 💡 For LVs it's fine to use `/dev/VG/LV` or `/dev/mapper/VG-LV` in fstab — those names are stable (UUIDs also work).

### Sizing an LV: `-L` vs `-l`
| Option | Unit | Example |
|---|---|---|
| `-L SIZE` | Bytes with a suffix (`K`, `M`, `G`, `T`) | `-L 700M`, `-L 2G` |
| `-l N` | Number of **extents** | `-l 175` (175 × 4 MiB = 700 MiB) |
| `-l N%VG` / `%FREE` / `%PVS` | Percentage | `-l 100%FREE` (all remaining space), `-l 50%VG` |
| `-L +SIZE` / `-l +N` | **Grow by** (with `lvextend`) | `lvextend -L +300M` |

> ⚠️ Exam trap: "create an LV with **20 extents** in a VG with **16 MiB extents**" → `vgcreate -s 16M vgname ...` **and** `lvcreate -l 20 ...` (lowercase `-l`!). That's 320 MiB. Verify with `vgdisplay vgname | grep 'PE Size'` and `lvdisplay`.

### Inspecting LVM
```bash
[root@server ~]# pvs
  PV         VG   Fmt  Attr PSize   PFree
  /dev/vdb1  vg01 lvm2 a--  764.00m  64.00m
  /dev/vdb2  vg01 lvm2 a--  252.00m 252.00m
[root@server ~]# vgs
  VG   #PV #LV #SN Attr   VSize    VFree
  vg01   2   1   0 wz--n- 1016.00m 316.00m
[root@server ~]# lvs
  LV   VG   Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lv01 vg01 -wi-ao---- 700.00m
[root@server ~]# vgdisplay vg01 | grep -E 'PE Size|Total PE|Free  PE'
  PE Size               4.00 MiB
  Total PE              254
  Free  PE / Size       79 / 316.00 MiB
[root@server ~]# lvdisplay /dev/vg01/lv01 | grep -E 'LV Path|LV Size|Current LE'
  LV Path                /dev/vg01/lv01
  LV Size                700.00 MiB
  Current LE             175
```

| Summary | Detailed |
|---|---|
| `pvs` | `pvdisplay [PV]` |
| `vgs` | `vgdisplay [VG]` |
| `lvs` | `lvdisplay [LV]` |

---

## 23.4 Extending — VG, LV and the Filesystem

### Add space to a VG
```bash
[root@server ~]# pvcreate /dev/vdc1
[root@server ~]# vgextend vg01 /dev/vdc1
  Volume group "vg01" successfully extended
```

### Grow an LV and its filesystem
```bash
[root@server ~]# lvextend -r -L +300M /dev/vg01/lv01      # -r resizes the filesystem too (calls xfs_growfs / resize2fs)
  Size of logical volume vg01/lv01 changed from 700.00 MiB (175 extents) to 1000.00 MiB (250 extents).
  Logical volume vg01/lv01 successfully resized.
meta-data=/dev/mapper/vg01-lv01  isize=512    agcount=4, agsize=44800 blks
data blocks changed from 179200 to 256000
[root@server ~]# df -h /data
Filesystem             Size  Used Avail Use% Mounted on
/dev/mapper/vg01-lv01  994M   41M  953M   5% /data
```

**Without `-r` — two steps:**
| Filesystem | Grow the FS after `lvextend` | Argument |
|---|---|---|
| **XFS** | `xfs_growfs /data` | **Mount point** (FS must be mounted) |
| **ext4** | `resize2fs /dev/vg01/lv01` | **Device** (mounted or not) |

> ⚠️ `lvextend` without `-r` grows only the **LV** — `df` still shows the old size until you run `xfs_growfs`/`resize2fs`. `-L 1G` means "make it **1 GiB in total**"; `-L +1G` means "**add** 1 GiB".

**Extend LV swap:**
```bash
swapoff -v /dev/vg01/swap && lvextend -L +256M /dev/vg01/swap && mkswap /dev/vg01/swap && swapon -va
```

---

## 23.5 Reducing & Removing LVM Storage

### Shrink an LV (ext4 only — XFS cannot shrink)
```bash
[root@server ~]# umount /data2
[root@server ~]# lvreduce -r -L 500M /dev/vg01/lv02          # -r: fsck + resize2fs first, then shrink the LV
[root@server ~]# mount -a
```
> ⚠️ Shrinking the LV **before** the filesystem destroys data. Always use `lvreduce -r` (or `e2fsck -f` + `resize2fs` to a smaller size **first**). For XFS: back up, recreate smaller, restore.

### Remove a PV from a VG
```bash
[root@server ~]# pvmove /dev/vdb2               # move its extents onto other PVs in the VG (online)
[root@server ~]# vgreduce vg01 /dev/vdb2         # take it out of the VG
[root@server ~]# pvremove /dev/vdb2              # wipe the LVM label
```

### Remove everything — top-down
```bash
[root@server ~]# umount /data                    # 1. unmount + delete the fstab line
[root@server ~]# lvremove /dev/vg01/lv01         # 2. LV   (asks for confirmation; -y to skip)
[root@server ~]# vgremove vg01                   # 3. VG
[root@server ~]# pvremove /dev/vdb1 /dev/vdc1    # 4. PVs
```

> ⚠️ Build **bottom-up** (PV → VG → LV → FS → fstab); remove **top-down** (fstab/umount → LV → VG → PV). Forgetting to remove the fstab line → emergency mode at the next boot.

---

## 23.6 Stratis — Pooled, Thin-Provisioned Local Storage

**Stratis** is a volume-managing filesystem service: you create a **pool** from block devices, then **filesystems** in the pool. Filesystems are **thin-provisioned XFS** that grow automatically; snapshots are built in. Managed by the `stratisd` daemon and the `stratis` CLI.

```bash
[root@server ~]# dnf install -y stratis-cli stratisd
[root@server ~]# systemctl enable --now stratisd
[root@server ~]# stratis pool create pool1 /dev/vdd                    # whole, unused block devices
[root@server ~]# stratis pool list
Name                     Total / Used / Free    Properties                                   UUID   Alerts
pool1    5 GiB / 526.20 MiB / 4.49 GiB   ~Ca,~Cr, Op  0f3c...
[root@server ~]# stratis pool add-data pool1 /dev/vde                   # grow the pool
[root@server ~]# stratis blockdev list pool1
Pool Name  Device Node  Physical Size  Tier  UUID
pool1      /dev/vdd             5 GiB  DATA  ...
pool1      /dev/vde             5 GiB  DATA  ...
[root@server ~]# stratis filesystem create pool1 fs1
[root@server ~]# stratis filesystem list
Pool   Filesystem  Total / Used / Free / Limit         Created            Device                  UUID
pool1  fs1         1 TiB / 545 MiB / 1023.47 GiB / None   Dec 18 2026 11:02  /dev/stratis/pool1/fs1  2b6d...
[root@server ~]# stratis filesystem snapshot pool1 fs1 fs1-snap        # point-in-time snapshot (a new FS)
[root@server ~]# mkdir /stratis1
[root@server ~]# lsblk --output=UUID /dev/stratis/pool1/fs1
UUID
2b6d9a31-...
```

**Persistent mount — the Stratis fstab option:**
```
UUID=2b6d9a31-...  /stratis1  xfs  defaults,x-systemd.requires=stratisd.service  0 0
```
```bash
[root@server ~]# systemctl daemon-reload && mount -a && findmnt /stratis1
```

> ⚠️ **`x-systemd.requires=stratisd.service`** is mandatory: without it, systemd tries to mount the filesystem before `stratisd` has assembled the pool, and the boot can fail into emergency mode.

> ⚠️ Stratis filesystems report a huge virtual size (1 TiB) — use `stratis pool list` / `stratis filesystem list` for real usage, not `df`. Never run `mkfs`/`xfs_growfs` on them yourself.

| Command | Purpose |
|---|---|
| `stratis pool create POOL DEV...` | Create a pool |
| `stratis pool add-data POOL DEV` | Add a device |
| `stratis pool list` / `stratis blockdev list` | Show pools / devices |
| `stratis filesystem create POOL FS` | Create a filesystem → `/dev/stratis/POOL/FS` |
| `stratis filesystem snapshot POOL FS SNAP` | Snapshot |
| `stratis filesystem destroy POOL FS` / `stratis pool destroy POOL` | Remove |

---

## 23.7 VDO — Deduplication & Compression (via LVM in RHEL 9)

**Virtual Data Optimizer (VDO)** reduces storage use with **deduplication** (identical blocks stored once), **compression** and **zero-block elimination**. In RHEL 9 VDO is managed **through LVM** as a **VDO LV** (`lvcreate --type vdo`); the old standalone `vdo` command is gone.

| Size | Meaning |
|---|---|
| **Physical size** (`-L`) | Real space taken from the VG |
| **Logical / virtual size** (`-V`) | What the filesystem sees — larger, assuming savings (e.g. up to 10× for VMs/containers, 3× for object storage) |

```bash
[root@server ~]# dnf install -y vdo kmod-kvdo                          # kernel module + tools
[root@server ~]# vgcreate vgvdo /dev/vdf
[root@server ~]# lvcreate --type vdo --name vdo1 --size 5G --virtualsize 50G vgvdo
    The VDO volume can address 2 GB in 1 data slab.
    It can grow to address at most 16 TB of physical storage in 8192 slabs.
  Logical volume "vdo1" created.
[root@server ~]# mkfs.xfs -K /dev/vgvdo/vdo1          # -K: don't discard blocks at mkfs (much faster on VDO)
[root@server ~]# mkdir /vdo1 && echo '/dev/vgvdo/vdo1 /vdo1 xfs defaults 0 0' >> /etc/fstab
[root@server ~]# systemctl daemon-reload && mount -a
[root@server ~]# lvs -o name,vg_name,size,data_percent,vdo_saving_percent vgvdo
  LV       VG    LSize  Data%  VDOSaving%
  vdo1     vgvdo 50.00g   0.00
  vpool0   vgvdo  5.00g  60.11      0.00
[root@server ~]# vdostats --human-readable
Device                    Size      Used Available Use% Space saving%
vgvdo-vpool0-vpool        5.0G      3.0G      2.0G  60%           N/A
```

> 💡 A new VDO volume already shows several GiB "used": that's VDO's own metadata and deduplication index (UDS). Watch **physical** usage with `vdostats` / `lvs` (`Data%` of the vpool), not `df`.

> ⚠️ Running out of **physical** space on a VDO pool while the logical size still looks free causes I/O errors — monitor it and grow with `lvextend -L +XG vgvdo/vpool0`.

---

## 23.8 Worked Example — LVM Exam Flow

*Task: create VG `datastore` with **16 MiB** extents from `/dev/vdb1`; LV `database` with **50 extents**, ext4, mounted persistently at `/mnt/database`. Later, grow it to **1 GiB** total without data loss.*

```bash
[root@server ~]# parted -s /dev/vdb mklabel gpt mkpart lvm1 1MiB 2GiB set 1 lvm on && udevadm settle
[root@server ~]# pvcreate /dev/vdb1
[root@server ~]# vgcreate -s 16M datastore /dev/vdb1
[root@server ~]# lvcreate -n database -l 50 datastore
  Logical volume "database" created.
[root@server ~]# lvs datastore
  LV       VG        Attr       LSize   ...
  database datastore -wi-a----- 800.00m                    ← 50 × 16 MiB
[root@server ~]# mkfs.ext4 /dev/datastore/database
[root@server ~]# mkdir /mnt/database
[root@server ~]# echo '/dev/datastore/database /mnt/database ext4 defaults 0 0' >> /etc/fstab
[root@server ~]# systemctl daemon-reload && mount -a && df -h /mnt/database
Filesystem                        Size  Used Avail Use% Mounted on
/dev/mapper/datastore-database    775M   24K  718M   1% /mnt/database

# --- later: grow to exactly 1 GiB (64 extents of 16 MiB) ---
[root@server ~]# lvextend -r -L 1G /dev/datastore/database
  Size of logical volume datastore/database changed from 800.00 MiB (50 extents) to 1.00 GiB (64 extents).
resize2fs 1.46.5 (30-Dec-2021)
The filesystem on /dev/mapper/datastore-database is now 262144 (4k) blocks long.
[root@server ~]# df -h /mnt/database | tail -1
/dev/mapper/datastore-database    989M   24K  921M   1% /mnt/database
```

> ⚠️ If the requested size isn't a multiple of the extent size, LVM **rounds up** (e.g. `-L 1000M` with 16 MiB extents → 1008 MiB). If the task gives a size range ("between 950 and 1050 MiB"), check the final `lvs` size.

---

## 23.9 Quick Reference

| Task | Command |
|---|---|
| Create PV(s) | `pvcreate /dev/vdb1 /dev/vdc1` |
| Create VG (custom extent size) | `vgcreate [-s 16M] VG PV...` |
| Create LV by size / extents / % | `lvcreate -n LV -L 2G VG`, `-l 50`, `-l 100%FREE` |
| List PV / VG / LV | `pvs`, `vgs`, `lvs` (`*display` for detail) |
| Add a PV to a VG | `vgextend VG PV` |
| Grow LV + filesystem | `lvextend -r -L +1G /dev/VG/LV` |
| Grow filesystem only | `xfs_growfs /mountpoint`, `resize2fs /dev/VG/LV` |
| Shrink ext4 LV safely | `lvreduce -r -L SIZE /dev/VG/LV` (XFS cannot shrink) |
| Evacuate / remove a PV | `pvmove PV`, `vgreduce VG PV`, `pvremove PV` |
| Delete LV / VG | `lvremove /dev/VG/LV`, `vgremove VG` |
| Stratis setup | `dnf install stratis-cli stratisd; systemctl enable --now stratisd` |
| Stratis pool / FS / snapshot | `stratis pool create P DEV`, `stratis filesystem create P FS`, `stratis filesystem snapshot P FS SNAP` |
| Stratis fstab option | `x-systemd.requires=stratisd.service` |
| VDO volume | `lvcreate --type vdo -n NAME -L PHYS -V VIRT VG` |
| mkfs on VDO | `mkfs.xfs -K /dev/VG/NAME` |
| VDO usage | `vdostats --human-readable`, `lvs -o+vdo_saving_percent` |

---
---

# Chapter 24 — Access Network-Attached Storage: NFS & the Automounter

## 24.1 NFS Concepts

**NFS (Network File System)** lets a client mount a directory **exported** by a server over the network, as if it were local.

| Item | RHEL 9 |
|---|---|
| Client package | `nfs-utils` |
| Default protocol | **NFSv4.2** (falls back to 4.1 / 4.0; NFSv3 only if requested) |
| Port | NFSv4 needs only **TCP 2049** (NFSv3 also needs rpcbind 111 + mountd) |
| Server config (for reference) | `/etc/exports` (+ `/etc/exports.d/*.exports`), service `nfs-server` |

> 💡 NFSv4 servers present all exports under a single **pseudo-root** (`/`), so a client can mount `server:/` and browse every export it may access.

---

## 24.2 Discovering Exports

```bash
[root@client ~]# dnf install -y nfs-utils
[root@client ~]# showmount -e serverb.lab.example.com           # NFSv3 mountd query
Export list for serverb.lab.example.com:
/shares/public  *
/shares/team    172.25.250.0/24
[root@client ~]# mkdir /mnt/nfsroot
[root@client ~]# mount serverb:/ /mnt/nfsroot                    # NFSv4 pseudo-root: browse instead
[root@client ~]# ls /mnt/nfsroot/shares
public  team
[root@client ~]# umount /mnt/nfsroot
```

> ⚠️ `showmount -e` uses the NFSv3 **mountd/rpcbind** protocol. An NFSv4-only server (or a firewall that only opens 2049) makes it fail with `clnt_create: RPC: Unable to receive` even though mounting works. Mounting the pseudo-root is the reliable way to discover exports.

---

## 24.3 Mounting NFS Manually

```bash
[root@client ~]# mkdir -p /mnt/public
[root@client ~]# mount -t nfs -o rw,sync serverb:/shares/public /mnt/public
[root@client ~]# findmnt /mnt/public
TARGET      SOURCE                 FSTYPE OPTIONS
/mnt/public serverb:/shares/public nfs4   rw,relatime,sync,vers=4.2,rsize=262144,wsize=262144,namlen=255,hard,proto=tcp,...
[root@client ~]# umount /mnt/public
```

| Option | Meaning |
|---|---|
| `rw` / `ro` | Read-write / read-only |
| `sync` | Write changes to the server immediately (safer, slower) |
| `vers=4.2` / `nfsvers=3` | Force a protocol version |
| `hard` (default) / `soft` | Retry forever / give up after retries (soft can corrupt data on writes) |
| `sec=sys` / `sec=krb5p` | Authentication: UID/GID (default) / Kerberos with encryption |
| `_netdev` | In fstab: this is a **network** device — mount only after the network is up |

---

## 24.4 Persistent NFS Mounts — `/etc/fstab`

```
serverb:/shares/public   /mnt/public   nfs   rw,sync,_netdev   0 0
```
```bash
[root@client ~]# systemctl daemon-reload && mount -a && findmnt /mnt/public
```

> ⚠️ Without `_netdev` (or if the server is down at boot), a hard NFS mount can hang the boot. `_netdev` makes systemd order it after `network-online.target`; adding `nofail` lets boot continue if the server is unreachable. For on-demand mounts that never block boot, prefer **autofs** (§24.5).

---

## 24.5 The Automounter — `autofs`

**autofs** mounts NFS (or other) filesystems **on demand** when someone accesses the path, and **unmounts** them after a period of inactivity (default timeout 300 s).

| Benefit | Why |
|---|---|
| No boot dependency | Nothing is mounted at boot, so a down server can't block startup |
| Unprivileged access | Users trigger mounts just by `cd`-ing into the path |
| Fewer idle mounts | Unused shares unmount automatically |

```bash
[root@client ~]# dnf install -y autofs nfs-utils
```

### Master map — `/etc/auto.master` and `/etc/auto.master.d/*.autofs`
Each line tells autofs: **"this base directory is managed by this map file."** Put your own entries in a drop-in file ending in **`.autofs`**.

```
# /etc/auto.master.d/demo.autofs
/shares     /etc/auto.demo          ← INDIRECT map: mounts appear UNDER /shares
/-          /etc/auto.direct        ← DIRECT map: absolute paths listed in the map file
```

### Indirect map
```
# /etc/auto.demo
# key        mount options        location
work         -rw,sync             serverb:/shares/work
public       -ro                  serverb:/shares/public
```
→ `cd /shares/work` mounts `serverb:/shares/work` on `/shares/work`.
- `/shares` is created and owned by autofs — **don't** create it yourself or put it in fstab.
- `ls /shares` shows nothing until a key is accessed (add `--ghost`/`browse_mode` to show keys).

### Direct map
```
# /etc/auto.direct
/mnt/docs    -rw,sync    serverb:/shares/docs
```
→ An **absolute** path as the key; the master map uses **`/-`** as the base.

### Wildcards — `*` and `&`
```
# /etc/auto.home        (master: /remotehome  /etc/auto.home)
*    -rw,sync    serverb:/homes/&
```
- `*` matches **any** subdirectory name a user accesses; `&` is replaced by that same name.
- `cd /remotehome/alice` → mounts `serverb:/homes/alice` on `/remotehome/alice`.

### Start it
```bash
[root@client ~]# systemctl enable --now autofs
[root@client ~]# ls /shares                      # empty — nothing mounted yet
[root@client ~]# cd /shares/work && pwd          # triggers the mount
/shares/work
[root@client ~]# findmnt /shares/work
TARGET       SOURCE               FSTYPE OPTIONS
/shares/work serverb:/shares/work nfs4   rw,relatime,sync,vers=4.2,...
```
After editing maps: `systemctl reload autofs` (or restart).

| | Indirect map | Direct map |
|---|---|---|
| Master map base | A directory (e.g. `/shares`) | `/-` |
| Key in map file | Relative name (`work`) | Absolute path (`/mnt/docs`) |
| Mount point | `BASE/KEY` | The key itself |
| Supports wildcards | **Yes** (`*`, `&`) | No |

> ⚠️ Common mistakes: drop-in file not ending in **`.autofs`**; options without the leading **`-`** (`-rw,sync`); creating the base directory manually or listing it in fstab too; forgetting `systemctl enable` (not persistent after reboot).

---

## 24.6 Worked Example — Automount Remote Home Directories

*Task: users' homes are exported by `serverb` under `/rhome/USER`. On `servera`, `/rhome/USER` must be mounted automatically, read-write, when accessed — for every user.*

```bash
[root@servera ~]# dnf install -y autofs nfs-utils
[root@servera ~]# echo '/rhome  /etc/auto.rhome' > /etc/auto.master.d/rhome.autofs
[root@servera ~]# echo '*  -rw,sync,fstype=nfs4  serverb.lab.example.com:/rhome/&' > /etc/auto.rhome
[root@servera ~]# systemctl enable --now autofs
[root@servera ~]# ssh remoteuser1@localhost 'pwd; df -h . | tail -1'
/rhome/remoteuser1
serverb.lab.example.com:/rhome/remoteuser1   10G  1.1G  8.9G  11% /rhome/remoteuser1
```
(That user's home directory in `/etc/passwd` or LDAP is `/rhome/remoteuser1`.)

---

## 24.7 Quick Reference

| Task | Command / File |
|---|---|
| Install client tools | `dnf install nfs-utils` |
| List exports (NFSv3 query) | `showmount -e SERVER` |
| Browse NFSv4 pseudo-root | `mount SERVER:/ /mnt/x` |
| Mount manually | `mount -t nfs -o rw,sync SERVER:/path /mnt/x` |
| Persistent mount | `SERVER:/path  /mnt/x  nfs  rw,sync,_netdev  0 0` in `/etc/fstab` |
| Install automounter | `dnf install autofs` |
| Master map drop-in | `/etc/auto.master.d/NAME.autofs` → `BASE  /etc/auto.MAP` |
| Indirect map line | `KEY  -rw,sync  SERVER:/path` |
| Direct map | master: `/-  /etc/auto.direct`; map: `/abs/path  -rw  SERVER:/path` |
| Wildcard map line | `*  -rw,sync  SERVER:/homes/&` |
| Enable / reload autofs | `systemctl enable --now autofs`, `systemctl reload autofs` |

---
---

# Chapter 25 — Control the Boot Process

## 25.1 The RHEL 9 Boot Sequence

| # | Stage | What happens | Configure with |
|---|---|---|---|
| 1 | **Firmware** (BIOS or UEFI) | Power-on self test (POST), initializes hardware, finds a bootable device | Firmware setup screen |
| 2 | **Boot loader** (GRUB2) | BIOS: from the MBR/BIOS boot partition. UEFI: `shimx64.efi` → `grubx64.efi` from the EFI System Partition (`/boot/efi`). Reads `/boot/grub2/grub.cfg` and the boot entries in `/boot/loader/entries/` | `/etc/default/grub`, `grub2-mkconfig`, `grubby` |
| 3 | **Kernel + initramfs** | GRUB loads `vmlinuz-VERSION` and `initramfs-VERSION.img` into memory and passes the **kernel command line** | Kernel args (`grubby`), `dracut` builds the initramfs |
| 4 | **initramfs** (systemd inside it) | Loads drivers, assembles LVM/RAID/LUKS, finds the real root FS and mounts it **read-only** at `/sysroot` | `/etc/dracut.conf.d/`, `dracut -f` |
| 5 | **switch-root** | Control moves from the initramfs to the real root filesystem | — |
| 6 | **systemd (PID 1)** | Re-executes from the real root, mounts `/etc/fstab` entries, starts units to reach the **default target** | `systemctl set-default`, unit files |
| 7 | **Login** | `getty` on consoles, `gdm` on graphical systems | — |

```
Firmware ─► GRUB2 ─► kernel + initramfs ─► [ rd.break stops here ] ─► switch-root ─► systemd ─► default.target ─► login
```

---

## 25.2 systemd Targets

A **target** is a group of units that defines a system state (the systemd replacement for runlevels).

| Target | Purpose | Old runlevel |
|---|---|---|
| `graphical.target` | Multi-user + graphical login | 5 |
| `multi-user.target` | Multi-user, networking, text login | 3 |
| `rescue.target` | Single-user: `sulogin` root shell, basic system initialized, **root FS mounted rw**, other local filesystems mounted, no network | 1 |
| `emergency.target` | Minimal: `sulogin` root shell, **root FS mounted read-only**, nothing else | — |
| `poweroff.target` / `reboot.target` | Shut down / reboot | 0 / 6 |

```bash
[root@server ~]# systemctl get-default
multi-user.target
[root@server ~]# systemctl set-default graphical.target         # persistent default (symlink default.target)
Removed "/etc/systemd/system/default.target".
Created symlink /etc/systemd/system/default.target → /usr/lib/systemd/system/graphical.target.
[root@server ~]# systemctl isolate multi-user.target            # switch NOW, stopping units not needed by it
[root@server ~]# systemctl list-dependencies graphical.target | head -5
[root@server ~]# systemctl list-units --type=target              # active targets
```

> ⚠️ Only targets with **`AllowIsolate=yes`** in their unit file can be isolated (graphical, multi-user, rescue, emergency…). `systemctl cat multi-user.target | grep AllowIsolate`.

### Choosing a target at boot (one time only)
1. At the GRUB menu, press **`e`** on the entry.
2. Go to the end of the line that starts with **`linux`**, append e.g. **`systemd.unit=rescue.target`** (or `emergency.target`, `multi-user.target`).
3. Press **`Ctrl+X`** to boot. The change is **not** saved.

---

## 25.3 Resetting the Root Password — `rd.break`

`rd.break` stops the boot **inside the initramfs**, just before control passes to the real root filesystem (mounted **read-only** at `/sysroot`), and gives a root shell without asking for a password.

```bash
# 1. Reboot; at the GRUB menu press any key to stop the countdown, select the kernel, press "e"
# 2. Move to the end of the "linux ..." line and append:   rd.break
#    (on VMs with a serial console you may also need to remove "console=ttyS0..." arguments)
# 3. Press Ctrl+X

switch_root:/# mount -o remount,rw /sysroot      # 4. make the real root writable
switch_root:/# chroot /sysroot                    # 5. switch into it
sh-5.1# passwd root                               # 6. set the new password
Changing password for user root.
New password:
Retype new password:
passwd: all authentication tokens updated successfully.
sh-5.1# touch /.autorelabel                       # 7. relabel SELinux contexts on next boot
sh-5.1# exit                                      # 8. leave the chroot
switch_root:/# exit                               # 9. continue booting (relabel runs, then the system reboots once)
```

> ⚠️ **Why `touch /.autorelabel`?** `passwd` writes a new `/etc/shadow` while SELinux policy isn't loaded, so the new file gets the **wrong label** (`unlabeled_t`). In Enforcing mode nobody — not even root — can then log in. The relabel fixes it (takes a few minutes and one extra reboot). Faster alternative instead of step 7: before `exit`, run `load_policy -i` and `restorecon -v /etc/shadow` inside the chroot.

> ⚠️ Forgetting `mount -o remount,rw /sysroot` → `passwd: Authentication token manipulation error` (read-only filesystem).

> 💡 On a cloud/VM image whose GRUB has no menu timeout, hold **Shift** (BIOS) or press **Esc** (UEFI) during boot to get the menu.

---

## 25.4 Rescue & Emergency Targets

| | `rescue.target` | `emergency.target` |
|---|---|---|
| How | Kernel arg `systemd.unit=rescue.target` (or `systemctl rescue`) | Kernel arg `systemd.unit=emergency.target`; or automatic when boot fails (e.g. bad fstab) |
| Root password | Required (`sulogin`) | Required (`sulogin`) |
| Root FS | Mounted **rw** | Mounted **ro** |
| Other filesystems | Mounted | **Not** mounted |
| Use for | Fixing services, most repairs | Fixing `/etc/fstab`, filesystem problems |

> 💡 If root's password is locked/unknown, `sulogin` can't let you in — use `rd.break` instead.

> 💡 For hard-to-debug boot hangs: `systemctl enable debug-shell.service` gives a root shell **without a password on `Ctrl+Alt+F9`** early in boot. **Disable it afterwards** — it's a security hole.

---

## 25.5 Repairing a Broken `/etc/fstab`

A wrong device, UUID or mount point in `/etc/fstab` makes `local-fs.target` fail → systemd drops to **emergency mode**:

```
You are in emergency mode. After logging in, type "journalctl -xb" to view
system logs, "systemctl reboot" to reboot, "systemctl default" or "exit"
to boot into default mode.
Give root password for maintenance
(or press Control-D to continue):
```

```bash
[root@server ~]# journalctl -xb | grep -iE 'fail|timed out' | tail -5     # find the offending mount
... Timed out waiting for device /dev/disk/by-uuid/0f6b...
... Dependency failed for /data.
[root@server ~]# mount -o remount,rw /           # root is read-only in emergency mode
[root@server ~]# vim /etc/fstab                   # fix or comment out the bad line
[root@server ~]# systemctl daemon-reload          # IMPORTANT: regenerate the mount units
[root@server ~]# mount -a                         # test — no errors means it's fixed
[root@server ~]# systemctl reboot                 # (or: systemctl default)
```

> ⚠️ After editing fstab in emergency mode, `mount -a` may still try the **old** entries until you run `systemctl daemon-reload`.

---

## 25.6 GRUB2 Configuration — `/etc/default/grub`, `grub2-mkconfig`, `grubby`

### Persistent kernel arguments and menu settings
```bash
[root@server ~]# grep -E '^GRUB_(TIMEOUT|CMDLINE_LINUX)' /etc/default/grub
GRUB_TIMEOUT=5
GRUB_CMDLINE_LINUX="crashkernel=1G-4G:192M,4G-64G:256M,64G-:512M resume=/dev/mapper/rhel-swap rd.lvm.lv=rhel/root rd.lvm.lv=rhel/swap rhgb quiet"
[root@server ~]# vim /etc/default/grub            # e.g. GRUB_TIMEOUT=10
[root@server ~]# grub2-mkconfig -o /boot/grub2/grub.cfg
Generating grub configuration file ...
Adding boot menu entry for UEFI Firmware Settings ...
done
```

| Key in `/etc/default/grub` | Meaning |
|---|---|
| `GRUB_TIMEOUT` | Seconds the menu waits |
| `GRUB_DEFAULT` | Default entry (`saved` = last set by `grubby --set-default`) |
| `GRUB_CMDLINE_LINUX` | Kernel arguments added to **every** kernel |
| `GRUB_ENABLE_BLSCFG=true` | Use Boot Loader Specification entries in `/boot/loader/entries/` |

> ⚠️ RHEL 9 uses **`/boot/grub2/grub.cfg` on both BIOS and UEFI** systems (the file under `/boot/efi/EFI/redhat/grub.cfg` is only a small stub that points to it). Don't overwrite the stub with `grub2-mkconfig`.

### `grubby` — change kernel entries directly
```bash
[root@server ~]# grubby --default-kernel
/boot/vmlinuz-5.14.0-427.13.1.el9_4.x86_64
[root@server ~]# grubby --info=ALL | grep -E '^(index|kernel|args)' | head -6
index=0
kernel="/boot/vmlinuz-5.14.0-427.13.1.el9_4.x86_64"
args="ro crashkernel=... rd.lvm.lv=rhel/root rd.lvm.lv=rhel/swap rhgb quiet"
[root@server ~]# grubby --set-default /boot/vmlinuz-5.14.0-362.8.1.el9_3.x86_64   # boot an older kernel by default
[root@server ~]# grubby --update-kernel=ALL --args="net.ifnames=0"                # add an arg to every kernel
[root@server ~]# grubby --update-kernel=ALL --remove-args="rhgb quiet"            # show boot messages
[root@server ~]# grubby --info=DEFAULT | grep args
```

> 💡 `grubby --update-kernel=ALL --args=...` edits the BLS entries immediately **and** is kept for future kernels — no `grub2-mkconfig` needed. Use `/etc/default/grub` + `grub2-mkconfig` for menu-wide settings like the timeout.

---

## 25.7 Worked Example — Lost Root Password + Default Target

*Task: nobody knows the root password of `serverb`. Set it to `redhat`, then make the system boot to the text console by default.*

```text
1. Reboot serverb (console). At GRUB: press e on the first entry.
2. On the "linux" line: press End, type  rd.break  ; press Ctrl+X.
```
```bash
switch_root:/# mount -o remount,rw /sysroot
switch_root:/# chroot /sysroot
sh-5.1# echo 'redhat' | passwd --stdin root
Changing password for user root.
passwd: all authentication tokens updated successfully.
sh-5.1# touch /.autorelabel
sh-5.1# exit
switch_root:/# exit
```
```text
3. Wait for the SELinux relabel and automatic reboot, then log in as root / redhat.
```
```bash
[root@serverb ~]# systemctl set-default multi-user.target
[root@serverb ~]# systemctl get-default
multi-user.target
[root@serverb ~]# ls -lZ /etc/shadow                  # label was fixed by the relabel
----------. 1 root root system_u:object_r:shadow_t:s0 1167 Dec 18 12:01 /etc/shadow
```

---

## 25.8 Quick Reference

| Task | Command |
|---|---|
| Show / set default target | `systemctl get-default`, `systemctl set-default multi-user.target` |
| Switch target now | `systemctl isolate TARGET` |
| Go to rescue / emergency now | `systemctl rescue`, `systemctl emergency` |
| Pick a target at boot (once) | GRUB `e` → append `systemd.unit=rescue.target` → `Ctrl+X` |
| Root password reset | `rd.break` → `mount -o remount,rw /sysroot` → `chroot /sysroot` → `passwd root` → `touch /.autorelabel` → `exit` ×2 |
| Fix fstab in emergency mode | `mount -o remount,rw /`, edit, `systemctl daemon-reload`, `mount -a` |
| Boot logs of this boot | `journalctl -xb` |
| Regenerate GRUB config | `grub2-mkconfig -o /boot/grub2/grub.cfg` |
| Default kernel / all entries | `grubby --default-kernel`, `grubby --info=ALL` |
| Set default kernel | `grubby --set-default /boot/vmlinuz-VERSION` |
| Add / remove kernel args | `grubby --update-kernel=ALL --args="ARG"` / `--remove-args="ARG"` |
| Rebuild initramfs | `dracut -f` |
| Early debug root shell (tty9) | `systemctl enable debug-shell` (disable afterwards!) |

---
---

# Chapter 26 — Manage Network Security: firewalld & SELinux Port Labels

## 26.1 firewalld Concepts

**firewalld** is RHEL 9's dynamic firewall manager. It programs the kernel's **netfilter** framework through the **nftables** backend. You manage it with `firewall-cmd` (CLI), the Cockpit **Networking → Firewall** page, or `firewall-config` (GUI).

- **Zones** group rules by trust level. Every connection is handled by exactly one zone, chosen by:
  1. the packet's **source** address, if it matches a zone's `sources`; otherwise
  2. the **interface** it arrived on (the zone the interface is assigned to); otherwise
  3. the **default zone** (`public` on RHEL 9).
- **Services** are named bundles of ports/protocols (e.g. `http` = TCP 80), defined in XML under `/usr/lib/firewalld/services/` (custom ones in `/etc/firewalld/services/`).
- Incoming traffic is **rejected** unless allowed; outgoing traffic is allowed.

> ⚠️ Don't run `firewalld` together with another tool that edits the same rules (`iptables-services`, `nftables.service`). Mask the others.

### Predefined zones
| Zone | Default behaviour |
|---|---|
| `trusted` | Allow **all** incoming traffic |
| `home` / `internal` | Reject incoming unless related to outgoing, or matching `ssh`, `mdns`, `ipp-client`, `samba-client`, `dhcpv6-client` |
| `work` | Like home, fewer services: `ssh`, `ipp-client`, `dhcpv6-client` |
| **`public`** (default) | Reject incoming except `ssh`, `dhcpv6-client`, and `cockpit` on RHEL 9 |
| `external` | Like public with **masquerading** (NAT) for outgoing IPv4 |
| `dmz` | Only `ssh` |
| `block` | Reject all incoming (with ICMP prohibited replies) |
| `drop` | **Silently drop** all incoming |

---

## 26.2 Runtime vs Permanent Configuration

| | **Runtime** (default) | **Permanent** (`--permanent`) |
|---|---|---|
| Takes effect | Immediately | Only after `firewall-cmd --reload` or reboot |
| Survives reload/reboot | **No** | **Yes** |
| Stored in | Memory | `/etc/firewalld/zones/ZONE.xml` |

Three correct patterns:
```bash
# A) permanent, then reload (most common)
firewall-cmd --permanent --add-service=http
firewall-cmd --reload

# B) both at once (no reload needed)
firewall-cmd --add-service=http
firewall-cmd --permanent --add-service=http

# C) test at runtime, then save what you have
firewall-cmd --add-service=http
firewall-cmd --runtime-to-permanent
```

> ⚠️ **#1 exam trap:** `--permanent` alone does **not** open the port now — `--list-all` (runtime) won't show it until `--reload`. And a runtime-only change disappears at the next reload/reboot. Always finish with `firewall-cmd --reload` and verify with `firewall-cmd --list-all`.

---

## 26.3 `firewall-cmd` Essentials

```bash
[root@server ~]# systemctl enable --now firewalld
[root@server ~]# firewall-cmd --state
running
[root@server ~]# firewall-cmd --get-default-zone
public
[root@server ~]# firewall-cmd --get-active-zones
public
  interfaces: ens3 ens4
[root@server ~]# firewall-cmd --list-all                 # current (runtime) settings of the default zone
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens3 ens4
  sources:
  services: cockpit dhcpv6-client ssh
  ports:
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
[root@server ~]# firewall-cmd --permanent --list-all      # what's SAVED (may differ from runtime)
```

| Option | Meaning |
|---|---|
| `--get-zones` / `--get-services` | List all zones / all predefined services |
| `--get-default-zone` / `--set-default-zone=ZONE` | Show / change the default zone (runtime **and** permanent) |
| `--get-active-zones` | Zones in use with their interfaces/sources |
| `--list-all [--zone=ZONE]` | All settings of a zone |
| `--list-all-zones` | All settings of all zones |
| `--add-service=SVC` / `--remove-service=SVC` | Allow / disallow a service |
| `--add-port=PORT/PROTO` / `--remove-port=...` | Allow a port: `8080/tcp`, `5000-5010/udp` |
| `--add-source=CIDR` / `--remove-source=CIDR` | Route traffic from these addresses to the zone |
| `--add-interface=IF` / `--change-interface=IF` | Assign an interface to a zone |
| `--zone=ZONE` | Act on a zone other than the default |
| `--permanent` | Change the saved config instead of runtime |
| `--reload` | Load permanent config into runtime (runtime-only changes are lost) |
| `--runtime-to-permanent` | Save the current runtime config |
| `--add-rich-rule='...'` | Add a rich rule (§26.4) |
| `--info-service=SVC` | Show which ports a service opens |

```bash
[root@server ~]# firewall-cmd --info-service=http
http
  ports: 80/tcp
  protocols:
  source-ports:
  modules:
  destination:
[root@server ~]# firewall-cmd --permanent --zone=internal --add-source=192.168.0.0/24
[root@server ~]# firewall-cmd --permanent --zone=internal --add-service=mysql
[root@server ~]# firewall-cmd --reload
```

> 💡 Prefer **services** over raw ports where a service exists (`--add-service=https` instead of `--add-port=443/tcp`) — it's self-documenting and also covers multi-port services (e.g. `nfs`, `samba`).

---

## 26.4 Rich Rules — Basics

**Rich rules** express conditions plain services/ports can't: a specific source address, logging, rejecting vs dropping, rate limits.

```bash
# allow HTTP only from one subnet
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.168.0.0/24 service name=http accept'
# block (reject) one host completely
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.168.0.11/32 reject'
# allow SSH from one host and log it (max 3 log entries per minute)
firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=10.0.0.5 service name=ssh log prefix="ssh-admin " level=info limit value=3/m accept'
firewall-cmd --reload
firewall-cmd --list-rich-rules
```

| Rule part | Examples |
|---|---|
| `family=` | `ipv4`, `ipv6` (needed when using addresses) |
| `source address=` / `destination address=` | `192.168.0.0/24`, `invert="true"` |
| Element | `service name=http`, `port port=8080 protocol=tcp`, `protocol value=icmp`, `masquerade`, `forward-port ...` |
| `log` / `audit` | `log prefix="TXT" level=info limit value=3/m` |
| Action | `accept`, `reject` (sends an error back), `drop` (silent) |

> 💡 See `man 5 firewalld.richlanguage` for the full syntax and examples. Rules are evaluated in this order: port forwarding/masquerade → logging → deny → allow.

---

## 26.5 SELinux Port Labeling for Non-Standard Ports

Opening the firewall is only **half** the job when a service listens on a **non-standard port**: SELinux also controls which ports a confined service may **bind** to (full details in §21.7).

```bash
[root@server ~]# semanage port -l | grep -w ssh_port_t
ssh_port_t                     tcp      22
[root@server ~]# semanage port -a -t ssh_port_t -p tcp 2222      # sshd may now bind to 2222
[root@server ~]# firewall-cmd --permanent --add-port=2222/tcp && firewall-cmd --reload
```

| Symptom | Missing piece |
|---|---|
| Service **fails to start**: `Permission denied ... bind` / `Cannot bind to port` | **SELinux port label** (`semanage port -a`) |
| Service runs (`ss -tlnp` shows it listening) but remote clients **time out / get "No route to host"** | **Firewall** rule |
| Works locally (`curl localhost:PORT`), not remotely | Firewall |

---

## 26.6 Worked Example — Web Server on Port 8080, Admin Access from One Subnet

*Task: httpd must listen on TCP 8080 (in addition to 80) and be reachable from everywhere; SSH must only be allowed from `172.25.250.0/24`. All changes persistent.*

```bash
[root@server ~]# dnf install -y httpd
[root@server ~]# echo 'Listen 8080' > /etc/httpd/conf.d/port8080.conf
[root@server ~]# semanage port -l | grep -w 8080
http_cache_port_t              tcp      8080, 8118, 8123, 10001-10010
[root@server ~]# semanage port -m -t http_port_t -p tcp 8080        # -m: 8080 already has a type
[root@server ~]# systemctl enable --now httpd
[root@server ~]# ss -tlnp | grep httpd
LISTEN 0  511  *:8080  *:*  users:(("httpd",pid=3101,fd=4),...)
LISTEN 0  511  *:80    *:*  users:(("httpd",pid=3101,fd=3),...)

[root@server ~]# firewall-cmd --permanent --add-service=http
[root@server ~]# firewall-cmd --permanent --add-port=8080/tcp
[root@server ~]# firewall-cmd --permanent --remove-service=ssh
[root@server ~]# firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=172.25.250.0/24 service name=ssh accept'
[root@server ~]# firewall-cmd --reload
[root@server ~]# firewall-cmd --list-all | grep -E 'services|ports|rule'
  services: cockpit dhcpv6-client http
  ports: 8080/tcp
  rich rules:
	rule family="ipv4" source address="172.25.250.0/24" service name="ssh" accept
# from workstation:
[student@workstation ~]$ curl -s http://server:8080 | head -1
<!doctype html>
```

> ⚠️ When locking SSH down **over SSH**, add the allowing rich rule **before** removing the `ssh` service, and run `--reload` only when both are in place — or you can cut yourself off.

---

## 26.7 Quick Reference

| Task | Command |
|---|---|
| Start/enable firewall | `systemctl enable --now firewalld` |
| Default zone / active zones | `firewall-cmd --get-default-zone`, `--get-active-zones` |
| Change default zone | `firewall-cmd --set-default-zone=ZONE` |
| Show zone settings (runtime / saved) | `firewall-cmd --list-all`, `firewall-cmd --permanent --list-all` |
| Allow a service persistently | `firewall-cmd --permanent --add-service=SVC; firewall-cmd --reload` |
| Allow a port persistently | `firewall-cmd --permanent --add-port=8080/tcp; firewall-cmd --reload` |
| Remove service / port | `--remove-service=SVC`, `--remove-port=P/tcp` |
| Source-based zone | `firewall-cmd --permanent --zone=internal --add-source=CIDR` |
| Interface to zone | `firewall-cmd --permanent --zone=ZONE --change-interface=IF` |
| Save runtime config | `firewall-cmd --runtime-to-permanent` |
| Rich rule | `firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=X service name=Y accept'` |
| List rich rules | `firewall-cmd --list-rich-rules` |
| Ports of a service | `firewall-cmd --info-service=SVC` |
| SELinux label for a port | `semanage port -a -t TYPE -p tcp PORT` (`-m` if already typed) |
| Service definitions | `/usr/lib/firewalld/services/`, custom: `/etc/firewalld/services/` |
| Saved zone config | `/etc/firewalld/zones/ZONE.xml` |

---
---

# Chapter 27 — Install Red Hat Enterprise Linux: Anaconda, Kickstart & Virtual Machines

## 27.1 Installation Media

| Image | Contents | Use |
|---|---|---|
| **Binary DVD** (`rhel-9.x-x86_64-dvd.iso`, ~10 GB) | Installer **+ BaseOS + AppStream** packages | Installs without network; can serve as a local repo (§14.4) |
| **Boot ISO** (`rhel-9.x-x86_64-boot.iso`, ~1 GB) | Installer only | Packages come from the network (CDN or an HTTP/FTP/NFS repo) |
| **Cloud / KVM guest image** (`.qcow2`) | Pre-installed disk image | Cloud/VM deployments with **cloud-init** |

- Download from the Customer Portal (Downloads) or the free **Red Hat Developer** subscription.
- **Image Builder** (`composer-cli`, Cockpit "Image Builder") creates custom installer/cloud images.

---

## 27.2 Manual Installation with Anaconda

**Anaconda** is the RHEL installer (graphical, text, or VNC). After choosing the language, the **Installation Summary** hub shows the spokes to configure:

| Spoke | What to set |
|---|---|
| **Keyboard / Language support** | Layouts and extra languages |
| **Time & Date** | Time zone, **Network Time** (NTP servers) |
| **Connect to Red Hat** | Register the system (subscription + Insights) during install |
| **Installation Source** | Local media or a network URL (`http://…`, `nfs:…`) |
| **Software Selection** | **Base Environment** (Server with GUI, Server, Minimal Install, Workstation…) + **additional software** (groups) |
| **Installation Destination** | Disk(s), **Automatic** or **Custom** partitioning (Standard / LVM / LVM Thin), encryption |
| **KDUMP** | Kernel crash dump memory reservation |
| **Network & Host Name** | Enable interfaces (off by default!), IP settings, hostname |
| **Security Profile** | Apply an OpenSCAP profile (e.g. CIS) |
| **Root Password** | Set (or keep the root account locked); option *Allow root SSH login with password* |
| **User Creation** | First user; tick **"Make this user administrator"** → added to `wheel` |

Click **Begin Installation**, then **Reboot System** when it finishes.

> ⚠️ Network interfaces are **not** connected automatically in the installer — switch them **ON** in *Network & Host Name*, or the installed system boots without network (and network installs can't find packages).

**Installer helper consoles:** `Ctrl+Alt+F1` is a tmux session with several windows: main installer, a **root shell** (window 2), and logs — useful for debugging. Logs during install are in `/tmp/*.log`; after install they are kept in **`/var/log/anaconda/`**.

> 💡 Every Anaconda install writes the choices you made as a Kickstart file to **`/root/anaconda-ks.cfg`** — the easiest way to start your own Kickstart file.

---

## 27.3 Kickstart — Automated Installation

A **Kickstart file** is a plain-text answer file: Anaconda reads it and installs without asking questions. Same file → identical systems.

### File structure
```bash
# ---- commands section (order doesn't matter) ----
lang en_US.UTF-8
keyboard --xlayouts='us'
timezone Africa/Cairo --utc
timesource --ntp-server=classroom.example.com
rootpw --iscrypted $6$Fb8yk0...                     # hash from: openssl passwd -6
user --name=student --groups=wheel --password=$6$Q2l... --iscrypted
network --bootproto=dhcp --device=link --activate --hostname=servera.lab.example.com
url --url="http://content.example.com/rhel9/BaseOS"
repo --name=AppStream --baseurl="http://content.example.com/rhel9/AppStream"
ignoredisk --only-use=vda
clearpart --all --initlabel --drives=vda
autopart --type=lvm                                 # or explicit: part/volgroup/logvol
# part /boot --fstype=xfs --size=1024
# part pv.01 --size=1 --grow
# volgroup rhel pv.01
# logvol / --vgname=rhel --name=root --fstype=xfs --size=8192
selinux --enforcing
firewall --enabled --service=ssh,cockpit
services --enabled=chronyd,cockpit.socket
bootloader --append="console=ttyS0"
text
reboot

# ---- packages section ----
%packages
@^minimal-environment
vim-enhanced
-plymouth
%end

# ---- scripts ----
%pre --log=/tmp/pre.log
echo "runs BEFORE disks are partitioned"
%end

%post --log=/root/ks-post.log
echo "runs AFTER installation, chrooted into the new system"
dnf config-manager --set-enabled codeready-builder-for-rhel-9-x86_64-rpms || true
%end
```

| Section / command | Meaning |
|---|---|
| `url` / `repo` | Installation source / extra repositories |
| `lang`, `keyboard`, `timezone`, `timesource` | Localization and time (NTP) |
| `network` | Interface config, hostname (`--activate` to use it during install) |
| `rootpw` / `user` | Root password and users (`--iscrypted` for SHA-512 hashes; `--lock` to lock root) |
| `ignoredisk`, `clearpart`, `autopart`, `part`, `volgroup`, `logvol` | Disk selection and partitioning |
| `selinux`, `firewall`, `services` | Security and service state |
| `bootloader` | Boot loader location and kernel args |
| `text` / `graphical` | Installer UI |
| `reboot` / `poweroff` / `shutdown` | What to do when finished (default: wait) |
| `%packages ... %end` | Packages: `@group`, `@^environment`, `name`, `-name` to exclude |
| `%pre ... %end` | Script before installation |
| `%post ... %end` | Script after installation (runs **chrooted** in the new system; `--nochroot` to run in the installer) |

> ⚠️ Every `%packages`, `%pre`, `%post` section must end with **`%end`**. A missing `%end` is the most common Kickstart error.

### Validating — `ksvalidator`
```bash
[root@server ~]# dnf install -y pykickstart
[root@server ~]# ksvalidator /root/myks.cfg                 # no output = valid
[root@server ~]# ksvalidator /root/broken.cfg
The following problem occurred on line 34 of the kickstart file:
Section %packages does not end with %end.
[root@server ~]# ksverdiff -f RHEL8 -t RHEL9               # syntax changes between versions
```
> 💡 `ksvalidator` checks **syntax only** — it can't tell you a URL is unreachable or a disk name is wrong.

### Booting with a Kickstart file — `inst.ks=`
Publish the file where the installer can reach it, then add a **boot option** at the installer menu (`Tab` on BIOS, `e` on UEFI):
```
inst.ks=http://content.example.com/ks/servera.cfg
inst.ks=nfs:server.example.com:/ks/servera.cfg
inst.ks=hd:LABEL=KS:/ks.cfg                     (a disk/USB labelled KS)
inst.ks=cdrom:/ks.cfg
```
Other useful options: `inst.repo=URL` (installation source), `inst.text`, `inst.vnc`, `ip=dhcp`.

> 💡 The **Kickstart Generator** on the Customer Portal (*Labs*) builds a file through a web form.

---

## 27.4 Virtualization with KVM — Overview

RHEL includes **KVM** (Kernel-based Virtual Machine) as the hypervisor, **QEMU** for device emulation and **libvirt** for management (`virsh`, `virt-install`, Cockpit).

```bash
[root@host ~]# grep -E -c '(vmx|svm)' /proc/cpuinfo           # >0 = CPU virtualization extensions (Intel VT-x / AMD-V)
4
[root@host ~]# dnf install -y qemu-kvm libvirt virt-install virt-viewer
[root@host ~]# for drv in qemu network nodedev nwfilter secret storage interface; do \
                 systemctl enable --now virt${drv}d.socket virt${drv}d-ro.socket virt${drv}d-admin.socket; done
[root@host ~]# virt-host-validate qemu
  QEMU: Checking for hardware virtualization                                 : PASS
  QEMU: Checking if device /dev/kvm exists                                   : PASS
  ...
```
> 💡 RHEL 9 uses **modular libvirt daemons** (`virtqemud`, `virtnetworkd`, `virtstoraged`…) started by socket activation, instead of the single monolithic `libvirtd` of RHEL 8.

### Managing VMs with Cockpit
```bash
[root@host ~]# dnf install -y cockpit-machines
[root@host ~]# systemctl enable --now cockpit.socket
```
In `https://host:9090` → **Virtual Machines** → **Create VM**: name, installation type (local ISO, URL, or "Download an OS"), OS, storage size, memory → **Create and run**. Each VM has a console, disk/network editing, and Run / Shut down / Force shut down / Delete actions.

### Managing VMs from the CLI — `virt-install`, `virsh`
```bash
[root@host ~]# virt-install --name vm1 --memory 2048 --vcpus 2 --disk size=10 \
     --location /var/lib/libvirt/images/rhel-9.4-x86_64-dvd.iso --os-variant rhel9.4 \
     --initrd-inject /root/vm1.cfg --extra-args "inst.ks=file:/vm1.cfg console=ttyS0" --graphics none
[root@host ~]# virsh list --all
 Id   Name   State
-----------------------
 1    vm1    running
 -    vm2    shut off
```

| `virsh` command | Purpose |
|---|---|
| `virsh list --all` | All VMs and their state |
| `virsh start VM` / `shutdown VM` | Start / graceful shutdown |
| `virsh destroy VM` | Force power-off (does **not** delete the VM) |
| `virsh reboot VM` | Reboot |
| `virsh autostart VM` | Start with the host |
| `virsh console VM` | Serial console (`Ctrl+]` to leave) |
| `virsh dominfo VM` / `domifaddr VM` | Details / IP addresses |
| `virsh undefine VM [--remove-all-storage]` | Delete the VM definition (and disks) |

---

## 27.5 Worked Example — Kickstart from an Existing Install

*Task: create `/var/www/html/ks/serverc.cfg` based on this system's install, for a minimal install with `vim-enhanced` and `httpd`, hostname `serverc.lab.example.com`, publish it over HTTP and validate it.*

```bash
[root@servera ~]# dnf install -y httpd pykickstart
[root@servera ~]# mkdir -p /var/www/html/ks
[root@servera ~]# cp /root/anaconda-ks.cfg /var/www/html/ks/serverc.cfg
[root@servera ~]# vim /var/www/html/ks/serverc.cfg
#  - network ... --hostname=serverc.lab.example.com
#  - %packages:  @^minimal-environment, vim-enhanced, httpd
#  - add "reboot" and "text"
#  - %post: systemctl enable httpd
[root@servera ~]# ksvalidator /var/www/html/ks/serverc.cfg && echo VALID
VALID
[root@servera ~]# chmod 644 /var/www/html/ks/serverc.cfg
[root@servera ~]# restorecon -Rv /var/www/html/ks
[root@servera ~]# systemctl enable --now httpd
[root@servera ~]# firewall-cmd --permanent --add-service=http && firewall-cmd --reload
[root@servera ~]# curl -s http://servera/ks/serverc.cfg | grep hostname
network  --bootproto=dhcp --device=enp1s0 --ipv6=auto --activate --hostname=serverc.lab.example.com
```
Then boot the new machine from the boot ISO and add **`inst.ks=http://servera.lab.example.com/ks/serverc.cfg`** to the kernel line.

> ⚠️ Mistakes to avoid: the file isn't world-readable (403), SELinux label wrong after `mv` (use `cp` or `restorecon`), the firewall blocks HTTP, a `%packages`/`%post` section without `%end`, and an interface name in `network --device=` that doesn't exist on the new hardware (use `--device=link` to pick the first connected interface).

---

## 27.6 Quick Reference

| Task | Command / Location |
|---|---|
| Kickstart of the current install | `/root/anaconda-ks.cfg` |
| Installer logs (after install) | `/var/log/anaconda/` |
| Validate a Kickstart file | `ksvalidator FILE` (package `pykickstart`) |
| Compare Kickstart syntax versions | `ksverdiff -f RHEL8 -t RHEL9` |
| Boot with Kickstart | Boot option `inst.ks=http://SERVER/path.cfg` |
| Set install source at boot | `inst.repo=URL` |
| Generate a password hash | `openssl passwd -6` |
| Kickstart sections | commands, `%packages … %end`, `%pre … %end`, `%post … %end` |
| Check CPU virtualization | `grep -E '(vmx\|svm)' /proc/cpuinfo` |
| Install KVM stack | `dnf install qemu-kvm libvirt virt-install virt-viewer` |
| Validate host | `virt-host-validate` |
| Manage VMs in Cockpit | `dnf install cockpit-machines` → Virtual Machines page |
| List / start / stop VMs | `virsh list --all`, `virsh start VM`, `virsh shutdown VM` |
| Force off / delete VM | `virsh destroy VM`, `virsh undefine VM --remove-all-storage` |

---
---

# Chapter 28 — Run Containers with Podman

## 28.1 Container Concepts

| Term | Meaning |
|---|---|
| **Container image** | Read-only template: an application + its libraries/dependencies, in layers (OCI format) |
| **Container** | A running (or stopped) instance of an image, with its own writable layer |
| **Registry** | Server that stores images (`registry.redhat.io`, `registry.access.redhat.com`, `quay.io`, `docker.io`) |
| **Repository / tag** | `registry/namespace/name:tag`, e.g. `registry.access.redhat.com/ubi9/ubi:latest` |
| **Rootless container** | Runs as a **normal user** — no root privileges needed (Podman default for non-root users) |
| **UBI** | **Universal Base Image** — freely redistributable RHEL-based images (`ubi9`, `ubi9-minimal`, `ubi9/httpd-24`…) |

**Containers vs VMs:** containers share the **host kernel** and isolate processes with **namespaces** (PID, network, mount, user…), **cgroups** (resource limits) and **SELinux** (sVirt: each container gets unique MCS categories, e.g. `s0:c123,c456`). VMs run a full guest kernel on a hypervisor.

**Tools (package `container-tools`)**
| Tool | Purpose |
|---|---|
| **`podman`** | Run and manage containers and images (daemonless, Docker-compatible CLI) |
| **`skopeo`** | Inspect, copy, sign images in **remote** registries without pulling them |
| **`buildah`** | Build images (Podman's `podman build` uses it under the hood) |

```bash
[root@server ~]# dnf install -y container-tools
```

> 💡 Podman has **no central daemon**: containers are ordinary child processes of `conmon`, which is why they can be managed by **systemd** (§28.7).

---

## 28.2 Registries & Authentication — `registries.conf`

```bash
[student@server ~]$ grep -E '^(unqualified-search-registries|\[\[registry\]\])' /etc/containers/registries.conf
unqualified-search-registries = ["registry.access.redhat.com", "registry.redhat.io", "docker.io"]
```

| File | Scope |
|---|---|
| `/etc/containers/registries.conf` | System-wide registry settings |
| `~/.config/containers/registries.conf` | Per-user override (rootless) |
| `/etc/containers/registries.conf.d/*.conf` | Drop-ins |

```toml
# ~/.config/containers/registries.conf
unqualified-search-registries = ['registry.lab.example.com']

[[registry]]
location = "registry.lab.example.com"
insecure = true          # allow HTTP / self-signed TLS (labs only)
blocked = false
```

- **Unqualified** names (`podman pull httpd-24`) are searched in `unqualified-search-registries` (you may be asked to choose). **Fully qualified** names (`registry.access.redhat.com/ubi9/httpd-24`) avoid ambiguity — **prefer them**.
- `registry.redhat.io` needs a login; `registry.access.redhat.com` does not.

```bash
[student@server ~]$ podman login registry.redhat.io
Username: myrhuser
Password:
Login Succeeded!
[student@server ~]$ podman logout registry.redhat.io
```

---

## 28.3 Finding & Inspecting Images — `podman search`, `skopeo inspect`

```bash
[student@server ~]$ podman search registry.access.redhat.com/ubi9
NAME                                              DESCRIPTION
registry.access.redhat.com/ubi9                   Provides the latest release of the Red Hat Universal Base Image 9.
registry.access.redhat.com/ubi9/httpd-24          Platform for running Apache httpd 2.4 or building httpd-based application
registry.access.redhat.com/ubi9/python-311        Platform for building and running Python 3.11 applications
...
[student@server ~]$ skopeo inspect docker://registry.access.redhat.com/ubi9/httpd-24 | grep -E '"(Name|Digest|Architecture)"|ExposedPorts' -A1 | head
    "Name": "registry.access.redhat.com/ubi9/httpd-24",
    "Digest": "sha256:9c2e...",
    "Architecture": "amd64",
[student@server ~]$ skopeo inspect --config docker://registry.access.redhat.com/ubi9/httpd-24 | grep -A3 ExposedPorts
        "ExposedPorts": {
            "8080/tcp": {},
            "8443/tcp": {}
```

> 💡 `skopeo inspect docker://IMAGE` reads metadata (tags, labels, exposed ports, env, user) **from the registry** — no download. `podman image inspect IMAGE` does the same for a **local** image.

---

## 28.4 Running & Managing Containers

```bash
[student@server ~]$ podman pull registry.access.redhat.com/ubi9/ubi:latest
Trying to pull registry.access.redhat.com/ubi9/ubi:latest...
Getting image source signatures
Writing manifest to image destination
4c19a3c1f9b3...
[student@server ~]$ podman images
REPOSITORY                           TAG     IMAGE ID      CREATED      SIZE
registry.access.redhat.com/ubi9/ubi  latest  4c19a3c1f9b3  2 weeks ago  219 MB

[student@server ~]$ podman run --rm registry.access.redhat.com/ubi9/ubi cat /etc/redhat-release   # one-off command
Red Hat Enterprise Linux release 9.4 (Plow)
[student@server ~]$ podman run -it --name sh1 registry.access.redhat.com/ubi9/ubi /bin/bash        # interactive
[root@3f1c2a8b9d10 /]# exit

[student@server ~]$ podman run -d --name web -p 8080:8080 registry.access.redhat.com/ubi9/httpd-24   # detached, port mapped
b7f0d3c1e2a4...
[student@server ~]$ podman ps
CONTAINER ID  IMAGE                                            COMMAND               CREATED        STATUS        PORTS                   NAMES
b7f0d3c1e2a4  registry.access.redhat.com/ubi9/httpd-24:latest  /usr/bin/run-http...  5 seconds ago  Up 5 seconds  0.0.0.0:8080->8080/tcp  web
[student@server ~]$ curl -s localhost:8080 | grep -o '<title>.*</title>'
<title>Test Page for the HTTP Server on Red Hat Enterprise Linux</title>
[student@server ~]$ podman exec -it web /bin/bash        # shell inside the RUNNING container
[student@server ~]$ podman exec web cat /etc/httpd/conf/httpd.conf | grep ^Listen
Listen 0.0.0.0:8080
[student@server ~]$ podman logs web | tail -2
[student@server ~]$ podman stop web && podman rm web     # or: podman rm -f web
```

| `podman run` option | Meaning |
|---|---|
| `-d` | Detached (background) |
| `-it` | Interactive with a terminal |
| `--name NAME` | Container name (otherwise random) |
| `--rm` | Delete the container when it exits |
| `-p HOSTPORT:CTRPORT` | Publish a port (`-p 8080:8080`, `-p 127.0.0.1:8080:8080`) |
| `-e VAR=value` | Set an environment variable |
| `-v HOSTDIR:CTRDIR[:Z]` | Bind-mount host storage (persistent data) |
| `--restart=always` | Restart policy (for real persistence use systemd, §28.7) |

| Command | Purpose |
|---|---|
| `podman ps` / `podman ps -a` | Running / all containers |
| `podman images` / `podman rmi IMAGE` | List / remove images |
| `podman start\|stop\|restart NAME` | Lifecycle |
| `podman rm NAME` / `podman rm -f NAME` | Remove (force = stop first) |
| `podman logs [-f] NAME` | Container output |
| `podman exec [-it] NAME CMD` | Run a command in a running container |
| `podman inspect NAME` | Full JSON details |
| `podman port NAME` | Port mappings |
| `podman cp FILE NAME:/path` | Copy files in/out |
| `podman top NAME` / `podman stats` | Processes / resource usage |

> ⚠️ **Rootless containers can't publish host ports below 1024** (e.g. `-p 80:8080` fails with `rootlessport cannot expose privileged port 80`). Use a high host port (`-p 8080:8080`), or run as root.

> ⚠️ A port mapping isn't enough for remote clients — open it in the **firewall** too: `firewall-cmd --permanent --add-port=8080/tcp; firewall-cmd --reload`.

---

## 28.5 Environment Variables

Many images are configured entirely through **environment variables** — the image documentation (or `skopeo inspect`) lists them.

```bash
[student@server ~]$ podman login registry.redhat.io
[student@server ~]$ podman run -d --name db -p 3306:3306 \
    -e MYSQL_USER=user1 -e MYSQL_PASSWORD=redhat \
    -e MYSQL_DATABASE=items -e MYSQL_ROOT_PASSWORD=r00tpa55 \
    registry.redhat.io/rhel9/mariadb-105
[student@server ~]$ podman exec db env | grep MYSQL_DATABASE
MYSQL_DATABASE=items
[student@server ~]$ podman logs db | tail -1
... mysqld: ready for connections.
```
> 💡 `--env-file=FILE` reads `VAR=value` lines from a file instead of repeating `-e`.

---

## 28.6 Persistent Storage — Volume Mounts & SELinux `:Z`

A container's writable layer is **deleted with the container**. Keep data on the host with a **bind mount**:

```bash
[student@server ~]$ mkdir -p ~/db_data
[student@server ~]$ podman unshare chown 27:27 ~/db_data      # MariaDB in this image runs as UID 27 INSIDE the container
[student@server ~]$ podman run -d --name db -p 3306:3306 \
    -e MYSQL_USER=user1 -e MYSQL_PASSWORD=redhat -e MYSQL_DATABASE=items -e MYSQL_ROOT_PASSWORD=r00tpa55 \
    -v ~/db_data:/var/lib/mysql:Z registry.redhat.io/rhel9/mariadb-105
[student@server ~]$ ls -Zd ~/db_data
system_u:object_r:container_file_t:s0:c117,c925 /home/student/db_data
```

| Suffix | SELinux effect |
|---|---|
| `:Z` | Relabel the directory **privately** for this container (`container_file_t` + this container's MCS categories) |
| `:z` | Relabel it as **shared** between containers (`container_file_t:s0`, no categories) |
| (none) | No relabel → the container usually gets **Permission denied** on the host directory |

> ⚠️ Two separate permission layers: **SELinux** (fix with `:Z`) **and** ordinary **UID ownership**. In rootless mode, container UIDs are mapped to a range of subordinate UIDs (`/etc/subuid`), so container UID 27 is **not** host UID 27. Use **`podman unshare chown UID:GID DIR`** to set ownership as the container sees it. Check the mapping with `podman unshare cat /proc/self/uid_map`.

> 💡 Named volumes are the alternative: `podman volume create dbvol` then `-v dbvol:/var/lib/mysql:Z` (stored under `~/.local/share/containers/storage/volumes/`).

---

## 28.7 Rootless Containers as systemd User Services

To start a container **at boot** and restart it on failure, let **systemd** manage it — as a **user service** of the user who owns the container.

### Step 0 — let the user's services run without a login
```bash
[root@server ~]# loginctl enable-linger student
[root@server ~]# loginctl show-user student -p Linger
Linger=yes
```
> ⚠️ Log in as that user **directly** (`ssh student@server` or the console). After `su - student`, `systemctl --user` fails with `Failed to connect to bus: No medium found` — there's no user session bus.

### Method A — `podman generate systemd` (works on all RHEL 9; deprecated in newer Podman)
```bash
[student@server ~]$ podman run -d --name web -p 8080:8080 -v ~/www:/var/www/html:Z registry.access.redhat.com/ubi9/httpd-24
[student@server ~]$ mkdir -p ~/.config/systemd/user && cd ~/.config/systemd/user
[student@server user]$ podman generate systemd --name web --files --new
/home/student/.config/systemd/user/container-web.service
[student@server user]$ podman stop web && podman rm web             # systemd will (re)create it because of --new
[student@server user]$ systemctl --user daemon-reload
[student@server user]$ systemctl --user enable --now container-web.service
Created symlink /home/student/.config/systemd/user/default.target.wants/container-web.service → /home/student/.config/systemd/user/container-web.service.
[student@server user]$ systemctl --user status container-web.service | head -3
● container-web.service - Podman container-web.service
     Loaded: loaded (/home/student/.config/systemd/user/container-web.service; enabled; preset: disabled)
     Active: active (running) since Fri 2026-12-18 13:05:41 EET; 4s ago
[student@server user]$ podman ps --format '{{.Names}} {{.Status}}'
web Up 6 seconds
```

| `podman generate systemd` option | Meaning |
|---|---|
| `--name NAME` | Use the container name in the unit (`container-NAME.service`) |
| `--files` | Write the unit file to the current directory (instead of stdout) |
| `--new` | The unit **creates** a fresh container at start and **removes** it at stop (recommended) |

### Method B — Quadlet (RHEL 9.2+ with Podman 4.4+, the recommended way going forward)
Write a small `.container` file; systemd's Quadlet generator turns it into a service.
```ini
# ~/.config/containers/systemd/web.container
[Unit]
Description=Apache web container

[Container]
Image=registry.access.redhat.com/ubi9/httpd-24
ContainerName=web
PublishPort=8080:8080
Volume=%h/www:/var/www/html:Z
Environment=TZ=Africa/Cairo

[Install]
WantedBy=default.target
```
```bash
[student@server ~]$ systemctl --user daemon-reload                 # generates web.service
[student@server ~]$ systemctl --user start web.service
[student@server ~]$ systemctl --user is-active web.service
active
```
> 💡 Quadlet units are **generated**, so you don't `enable` them — the `[Install] WantedBy=default.target` section makes them start at boot (with lingering). Root's Quadlet files go in `/etc/containers/systemd/`.

> ⚠️ Rootless user services start with the **user's** systemd instance, so the target is **`default.target`**, not `multi-user.target`.

| Item | Location |
|---|---|
| User unit files | `~/.config/systemd/user/` |
| User Quadlet files | `~/.config/containers/systemd/*.container` |
| System (root) Quadlet files | `/etc/containers/systemd/` |
| Rootless image/container storage | `~/.local/share/containers/storage/` |
| Root storage | `/var/lib/containers/storage/` |

---

## 28.8 Worked Example — Persistent Rootless Web Container that Survives Reboot

*Task: as user `student`, run `registry.access.redhat.com/ubi9/httpd-24` named `webapp`, serving `~/webcontent/html/` on host port 8080; it must start automatically at boot (without anyone logging in) and be reachable from other hosts.*

```bash
# as root
[root@server ~]# dnf install -y container-tools
[root@server ~]# loginctl enable-linger student
[root@server ~]# firewall-cmd --permanent --add-port=8080/tcp && firewall-cmd --reload

# as student (ssh student@server)
[student@server ~]$ mkdir -p ~/webcontent/html && echo 'Hello from a container' > ~/webcontent/html/index.html
[student@server ~]$ podman run -d --name webapp -p 8080:8080 -v ~/webcontent/html:/var/www/html:Z registry.access.redhat.com/ubi9/httpd-24
[student@server ~]$ curl -s localhost:8080
Hello from a container
[student@server ~]$ mkdir -p ~/.config/systemd/user && cd ~/.config/systemd/user
[student@server user]$ podman generate systemd --name webapp --files --new
[student@server user]$ podman rm -f webapp
[student@server user]$ systemctl --user daemon-reload
[student@server user]$ systemctl --user enable --now container-webapp.service

# verify after a reboot
[root@server ~]# systemctl reboot
[student@workstation ~]$ curl -s http://server:8080
Hello from a container
```

> ⚠️ Checklist of the usual failures: no `enable-linger` (container only runs while student is logged in), `systemctl` without `--user`, unit file not in `~/.config/systemd/user/`, forgetting `daemon-reload`, missing `:Z` (403 / Permission denied), using port `80` rootless, and the firewall.

---

## 28.9 Quick Reference

| Task | Command |
|---|---|
| Install tools | `dnf install container-tools` |
| Registry config | `/etc/containers/registries.conf`, `~/.config/containers/registries.conf` |
| Log in to a registry | `podman login REGISTRY` |
| Search / inspect remote image | `podman search TERM`, `skopeo inspect docker://IMAGE` |
| Pull / list / remove images | `podman pull IMAGE`, `podman images`, `podman rmi IMAGE` |
| Run detached with port + env + volume | `podman run -d --name N -p 8080:8080 -e K=V -v /host:/ctr:Z IMAGE` |
| List containers | `podman ps`, `podman ps -a` |
| Shell / command in container | `podman exec -it N /bin/bash`, `podman exec N CMD` |
| Logs / stop / remove | `podman logs N`, `podman stop N`, `podman rm [-f] N` |
| Fix volume ownership (rootless) | `podman unshare chown UID:GID DIR` |
| Allow user services at boot | `loginctl enable-linger USER` |
| Generate a user unit | `podman generate systemd --name N --files --new` (in `~/.config/systemd/user/`) |
| Enable the user service | `systemctl --user daemon-reload; systemctl --user enable --now container-N.service` |
| Quadlet file | `~/.config/containers/systemd/N.container` → `systemctl --user daemon-reload; systemctl --user start N` |

---
---

# Part III — Appendix

# Appendix A — RHCSA Exam Tips

## A.1 About the Exam

| Item | What to know |
|---|---|
| Format | **Performance-based**: you configure real RHEL systems (usually two VMs) — no multiple choice |
| Duration | Red Hat's EX200 page currently lists **2.5 hours** (older RHEL 9 sessions were often quoted as 3 hours) — check the official page when you book |
| Passing score | **210 / 300 (70%)** |
| Grading | Done **after** the exam, by scripts that check the **final state** of the systems — often **after a reboot** |
| Version | Red Hat's current EX200 is based on **RHEL 10**; these notes target **RHEL 9**. Book the version you studied for and read its objectives list |
| Resources in the exam | Man pages, `--help`, and `/usr/share/doc` on the systems — no internet |

> ⚠️ Anything that doesn't survive a reboot scores **zero**, even if it worked when you tested it. Persistence is the single biggest source of lost points.

---

## A.2 Things That Must Survive a Reboot

| Area | Runtime only (lost at reboot) | Persistent (what the exam wants) | § |
|---|---|---|---|
| Mounts | `mount DEV DIR` | Line in `/etc/fstab` + `systemctl daemon-reload` + `mount -a` | §22.4 |
| Swap | `swapon DEV` | `UUID=… none swap defaults 0 0` + `swapon -a` | §22.5 |
| NFS | `mount -t nfs …` | fstab with `_netdev`, or **autofs** + `systemctl enable --now autofs` | §24.4–24.5 |
| Stratis mount | — | fstab with `x-systemd.requires=stratisd.service` | §23.6 |
| Services | `systemctl start` | `systemctl enable --now` | §9.8 |
| Default target | `systemctl isolate` | `systemctl set-default` | §25.2 |
| Firewall | `firewall-cmd --add-…` | `--permanent` **then** `--reload` | §26.2 |
| SELinux boolean | `setsebool NAME on` | `setsebool -P NAME on` | §21.6 |
| SELinux file label | `chcon` | `semanage fcontext -a` + `restorecon` | §21.5 |
| SELinux port | — | `semanage port -a` (always persistent) | §21.7 |
| SELinux mode | `setenforce` | `/etc/selinux/config` | §21.2 |
| Kernel parameter | `sysctl -w` | `/etc/sysctl.d/*.conf` | §19.13 |
| Kernel module | `modprobe` | `/etc/modules-load.d/*.conf` | §19.13 |
| Hostname | `hostname NAME` | `hostnamectl set-hostname NAME` | §12.12 |
| Network settings | `ip addr add …` | `nmcli con mod …` (+ `nmcli con up`) | §12.10 |
| Time zone / NTP | — | `timedatectl set-timezone`, `/etc/chrony.conf` + `systemctl enable chronyd` | §11.8–11.9 |
| tuned profile | — | `tuned-adm profile NAME` + `tuned` **enabled** | §19.7 |
| Journal | default volatile | `Storage=persistent` + restart journald | §11.7 |
| Rootless container | `podman run -d` | systemd user unit + `systemctl --user enable` + `loginctl enable-linger` | §28.7 |
| User timers | — | `loginctl enable-linger USER` | §18.25 |
| umask / aliases / env vars | typed at the prompt | `~/.bashrc` or `/etc/profile.d/*.sh` | §5.5, §7.9 |

---

## A.3 The Root Password Reset Flow (memorize)

```
GRUB menu → e → end of "linux" line → rd.break → Ctrl+X
switch_root:/# mount -o remount,rw /sysroot
switch_root:/# chroot /sysroot
sh-5.1# passwd root
sh-5.1# touch /.autorelabel
sh-5.1# exit
switch_root:/# exit
→ wait for the relabel + automatic reboot → log in
```
> ⚠️ Do this **first** if the task says the root password is unknown — you can't do anything else on that machine without it. Then check the network settings of that VM (often deliberately broken too). Details: §25.3.

---

## A.4 How to Check Your Own Work

| Task area | Verify with |
|---|---|
| Users / groups | `id USER`, `getent passwd USER`, `getent group GROUP`, `chage -l USER`, `su - USER` |
| sudo | `sudo -l -U USER`, `visudo -c` |
| Permissions / ACLs | `ls -ld DIR`, `getfacl DIR`, test with `su - USER -c 'touch DIR/x'` |
| SELinux | `ls -Z`, `semanage fcontext -l -C`, `getsebool NAME`, `semanage port -l -C`, `ausearch -m AVC -ts recent` |
| Services | `systemctl is-active NAME; systemctl is-enabled NAME` |
| Firewall | `firewall-cmd --list-all` **and** `firewall-cmd --permanent --list-all` (must match) |
| Network | `nmcli con show NAME`, `ip -br addr`, `ip route`, `cat /etc/resolv.conf`, `ping`, `hostnamectl` |
| Storage | `lsblk -f`, `findmnt --verify`, `mount -a` (no errors), `swapon --show`, `lvs`, `vgs`, `df -h` |
| autofs | `ls /base/key` as the right user, `findmnt` afterwards |
| Scheduling | `crontab -l -u USER`, `atq`, `systemctl list-timers` |
| Containers | `podman ps`, `systemctl --user is-enabled container-NAME`, `loginctl show-user USER -p Linger` |
| Packages / repos | `dnf repolist`, `rpm -q PACKAGE` |
| **Everything** | **Reboot at the end** (and once mid-way) and re-check every task |

> 💡 Reboot **before** the last 20–30 minutes, not in the final minute: if the system drops to emergency mode (bad fstab), you still have time to fix it (§25.5).

---

## A.5 Exam Strategy

1. **Read every task first.** Note dependencies (e.g. a user must exist before an ACL or a cron job for it; a repo must work before installing packages).
2. **Fix access first:** root password, then networking/hostname, then repositories.
3. **Do quick wins early** (users, permissions, cron, tuned, time) — then storage/LVM, SELinux, containers.
4. **Prefer persistent commands from the start** (`--permanent`, `-P`, `enable --now`, fstab) rather than "fixing persistence later".
5. **Copy names exactly** — usernames, group names, paths, ports, image names. A typo = zero for that task.
6. **Don't break what you're not asked to touch** (e.g. don't disable SELinux or the firewall to make something work).
7. **Leave nothing half-done in fstab.** A broken line can make the whole VM unbootable.
8. **Use `man`** instead of guessing syntax (§A.6) — it's faster than debugging.

---

## A.6 Time-Saving `man` Pages & Docs

| You need… | Look in |
|---|---|
| fstab fields / options | `man 5 fstab`, `man 8 mount` |
| `semanage fcontext` example with the `(/.*)?` regex | `man semanage-fcontext` (EXAMPLES section) |
| Boolean list for a service | `man 8 httpd_selinux` etc. (install `selinux-policy-doc`) |
| firewalld rich rule syntax | `man 5 firewalld.richlanguage` |
| `nmcli` examples | `man 7 nmcli-examples` |
| crontab field order | `man 5 crontab`, or `cat /etc/crontab` |
| systemd timer options / calendar syntax | `man 5 systemd.timer`, `man 7 systemd.time` |
| autofs map formats | `man 5 auto.master`, `man 5 autofs` |
| LVM examples | `man lvcreate`, `man lvextend`, `man vgcreate` (EXAMPLES) |
| sudoers syntax | `man 5 sudoers` (EXAMPLES) |
| chrony | `man 5 chrony.conf` |
| tuned | `man tuned-adm`, `man 5 tuned.conf` |
| Podman / systemd units | `man podman-run`, `man podman-generate-systemd`, `man 5 quadlet` (`podman-systemd.unit`) |
| Stratis | `man stratis` |
| Kickstart commands | `/usr/share/doc/pykickstart/` (if installed), `ksvalidator` |
| Search everything | `man -k KEYWORD` (run `mandb` first if it returns nothing) |

---

## A.7 Quick Reference

| Rule | Command |
|---|---|
| Services persistent | `systemctl enable --now SVC` |
| Firewall persistent | `firewall-cmd --permanent …; firewall-cmd --reload` |
| Boolean persistent | `setsebool -P NAME on` |
| File label persistent | `semanage fcontext -a -t TYPE '/p(/.*)?'; restorecon -Rv /p` |
| Mount persistent | `/etc/fstab` + `systemctl daemon-reload` + `mount -a` |
| Test fstab | `findmnt --verify; mount -a` |
| Root password reset | `rd.break` → `mount -o remount,rw /sysroot` → `chroot /sysroot` → `passwd` → `touch /.autorelabel` |
| Rootless container at boot | `loginctl enable-linger USER` + `systemctl --user enable` |
| Final check | Reboot, then re-verify every task |

---
---

# Appendix B — Master Cheat Sheet

## B.1 Files & Text

| Task | Command |
|---|---|
| List with hidden, long, human sizes | `ls -lah` |
| Copy dir keeping metadata | `cp -a SRC DEST` |
| Make parents / remove tree | `mkdir -p a/b/c`, `rm -r DIR` |
| Hard / symbolic link | `ln TARGET LINK`, `ln -s TARGET LINK` |
| Find by name / owner / size / perm | `find / -name 'x*'`, `-user U`, `-size +10M`, `-perm -4000` |
| Run a command on found files | `find … -exec cmd {} \;` / `{} +` |
| Fast name lookup | `locate NAME` (after `updatedb`) |
| Search text / regex | `grep -i PAT FILE`, `grep -E 'a\|b' FILE`, `grep -v`, `grep -r` |
| Fields / translate | `cut -d: -f1 /etc/passwd`, `tr 'a-z' 'A-Z'` |
| Redirect / append / errors / both | `>`, `>>`, `2>`, `&>` |
| Save and pass on output | `cmd \| tee FILE` |
| Archive + gzip / list / extract | `tar -czf A.tgz DIR`, `tar -tf A.tgz`, `tar -xf A.tgz -C DIR` |
| Copy / sync over SSH | `scp FILE host:/p`, `rsync -av SRC/ host:/DEST/` |

## B.2 Users & Groups

| Task | Command |
|---|---|
| Create user with supplementary group / UID / shell | `useradd -G GRP -u UID -s SHELL USER` |
| Append to group | `usermod -aG GRP USER` |
| Password non-interactive | `echo 'PW' \| passwd --stdin USER` |
| Force change at next login | `chage -d 0 USER` |
| Max age / show aging | `chage -M 90 USER`, `chage -l USER` |
| Account expiry | `chage -E YYYY-MM-DD USER` |
| Lock / no shell | `usermod -L USER`, `usermod -s /sbin/nologin USER` |
| Delete with home | `userdel -r USER` |
| Group with GID | `groupadd -g GID GRP` |
| sudo rule drop-in | `visudo -f /etc/sudoers.d/NAME` → `%grp ALL=(ALL) ALL` |

## B.3 Permissions & ACLs

| Task | Command |
|---|---|
| Octal / symbolic | `chmod 750 F`, `chmod u=rwx,g=rx,o= F` |
| setuid / setgid / sticky | `chmod u+s`, `chmod g+s` (2xxx), `chmod o+t` (1xxx) |
| Shared group dir | `chown :GRP DIR; chmod 2770 DIR` |
| Owner + group | `chown USER:GRP F` |
| umask | `umask 027` (files 640, dirs 750) |
| View / add ACL | `getfacl F`, `setfacl -m u:USER:rwx F` |
| Default ACL / remove all | `setfacl -m d:g:GRP:rwx DIR`, `setfacl -b F` |

## B.4 Processes & Performance

| Task | Command |
|---|---|
| List / tree / find | `ps aux`, `pstree -p`, `pgrep -l -u USER` |
| Terminate / force | `kill PID`, `kill -9 PID`, `pkill -u USER` |
| Jobs | `cmd &`, `jobs`, `fg %1`, `bg %1`, `Ctrl+Z` |
| Live view | `top` (P, M, k, r) |
| Priority | `nice -n 5 CMD`, `renice -n 10 -p PID` |
| tuned | `tuned-adm recommend`, `tuned-adm profile NAME`, `tuned-adm active` |
| Kernel parameter | `sysctl -w K=V`; persist in `/etc/sysctl.d/` |

## B.5 Services, Boot & Scheduling

| Task | Command |
|---|---|
| Start + enable / stop + disable | `systemctl enable --now SVC`, `systemctl disable --now SVC` |
| Status / enabled? / failed | `systemctl status SVC`, `is-enabled`, `systemctl --failed` |
| Mask | `systemctl mask --now SVC` |
| Default target | `systemctl get-default`, `systemctl set-default multi-user.target` |
| Kernel args | `grubby --update-kernel=ALL --args="ARG"` |
| GRUB config | `grub2-mkconfig -o /boot/grub2/grub.cfg` |
| Cron | `crontab -e [-u USER]` → `m h dom mon dow cmd` |
| One-time job | `echo CMD \| at now +5min`, `atq`, `atrm N` |
| Timers | `systemctl list-timers`, `systemctl enable --now NAME.timer` |

## B.6 Logs & Time

| Task | Command |
|---|---|
| Journal errors / unit / follow | `journalctl -p err`, `journalctl -u SVC`, `journalctl -f` |
| This / previous boot | `journalctl -b`, `journalctl -b -1` |
| Persistent journal | `Storage=persistent` in `journald.conf(.d)` + `systemctl restart systemd-journald` |
| Test syslog | `logger -p user.notice "msg"` |
| Time zone / NTP | `timedatectl set-timezone ZONE`, `timedatectl set-ntp true` |
| NTP server | `server HOST iburst` in `/etc/chrony.conf`, `chronyc sources -v` |

## B.7 Network

| Task | Command |
|---|---|
| Addresses / routes / sockets | `ip -br addr`, `ip route`, `ss -tlnp` |
| Devices / connections | `nmcli dev status`, `nmcli con show` |
| Static IPv4 profile | `nmcli con add con-name N type ethernet ifname IF ipv4.method manual ipv4.addresses IP/P ipv4.gateway GW ipv4.dns DNS` |
| Modify + apply | `nmcli con mod N SETTING VALUE; nmcli con up N` |
| Hostname | `hostnamectl set-hostname FQDN` |
| Name resolution | `getent hosts NAME`, `/etc/hosts`, `/etc/resolv.conf` |

## B.8 Storage

| Task | Command |
|---|---|
| Inspect | `lsblk -fp`, `blkid`, `df -h`, `findmnt` |
| Partition | `parted DEV mklabel gpt`, `parted DEV mkpart NAME xfs 1MiB 1GiB` |
| Filesystem | `mkfs.xfs DEV`, `mkfs.ext4 DEV` |
| fstab line | `UUID=… /mnt xfs defaults 0 0` |
| Swap | `mkswap DEV`, `swapon -a`, fstab `none swap defaults` |
| LVM create | `pvcreate PV; vgcreate [-s 16M] VG PV; lvcreate -n LV -L 1G VG` |
| LVM grow | `vgextend VG PV; lvextend -r -L +1G /dev/VG/LV` |
| Stratis | `stratis pool create P DEV; stratis filesystem create P FS` |
| VDO | `lvcreate --type vdo -n N -L PHYS -V VIRT VG` |
| NFS / autofs | `mount -t nfs S:/p /mnt`, `/etc/auto.master.d/X.autofs` + map |

## B.9 SELinux

| Task | Command |
|---|---|
| Mode | `getenforce`, `setenforce 0\|1`, `/etc/selinux/config` |
| Contexts | `ls -Z`, `ps -eZ`, `id -Z` |
| Persistent file label | `semanage fcontext -a -t TYPE '/p(/.*)?'; restorecon -Rv /p` |
| Booleans | `getsebool -a \| grep X`, `setsebool -P NAME on` |
| Ports | `semanage port -a -t TYPE -p tcp PORT` |
| Denials | `ausearch -m AVC -ts recent`, `sealert -l ID` |

## B.10 Firewall

| Task | Command |
|---|---|
| State / zones | `firewall-cmd --state`, `--get-active-zones`, `--get-default-zone` |
| Show | `firewall-cmd --list-all [--permanent]` |
| Service / port | `firewall-cmd --permanent --add-service=SVC`, `--add-port=P/tcp` |
| Apply | `firewall-cmd --reload` |
| Source to zone | `firewall-cmd --permanent --zone=Z --add-source=CIDR` |
| Rich rule | `--add-rich-rule='rule family=ipv4 source address=X service name=Y accept'` |

## B.11 Packages

| Task | Command |
|---|---|
| Search / info / provides | `dnf search X`, `dnf info X`, `dnf provides */FILE` |
| Install / remove / update | `dnf install X`, `dnf remove X`, `dnf update` |
| Groups / modules | `dnf group install "G"`, `dnf module install N:S/P` |
| History / undo | `dnf history`, `dnf history undo N` |
| Repos | `dnf repolist all`, `dnf config-manager --add-repo URL`, `/etc/yum.repos.d/*.repo` |
| RPM queries | `rpm -qa`, `rpm -qf FILE`, `rpm -ql PKG`, `rpm -qc PKG` |
| GPG key | `rpm --import URL` |

## B.12 Containers

| Task | Command |
|---|---|
| Tools | `dnf install container-tools` |
| Login / search / inspect | `podman login REG`, `podman search X`, `skopeo inspect docker://IMG` |
| Run | `podman run -d --name N -p 8080:8080 -e K=V -v ~/d:/d:Z IMG` |
| Manage | `podman ps -a`, `podman logs N`, `podman exec -it N bash`, `podman rm -f N` |
| Rootless volume ownership | `podman unshare chown UID:GID DIR` |
| Start at boot | `loginctl enable-linger USER`; `podman generate systemd --name N --files --new`; `systemctl --user enable --now container-N` |

---
---

# Appendix C — Where's That Config File?

## C.1 System & Users

| Path | Purpose | § |
|---|---|---|
| `/etc/passwd` | Local user accounts (7 fields) | §6.2 |
| `/etc/shadow` | Password hashes + aging (9 fields) | §6.7 |
| `/etc/group` | Groups and supplementary members | §6.3 |
| `/etc/login.defs` | Defaults for new users (UID ranges, password aging, HOME_MODE) | §6.5 |
| `/etc/default/useradd` | `useradd` defaults (`useradd -D`) | §6.5 |
| `/etc/skel/` | Files copied into new home directories | §6.5 |
| `/etc/sudoers` | sudo rules (edit with `visudo`) | §6.4 |
| `/etc/sudoers.d/` | sudo drop-in files | §6.4 |
| `/etc/profile`, `/etc/bashrc` | System-wide login / interactive shell settings (incl. default umask) | §5.5, §7.9 |
| `/etc/profile.d/*.sh` | System-wide environment drop-ins | §5.5 |
| `~/.bashrc`, `~/.bash_profile` | Per-user shell settings | §5.5 |
| `~/.bash_history` | Command history | §2.6 |
| `/etc/vimrc`, `~/.vimrc` | Vim settings | §5.4 |
| `/etc/redhat-release`, `/etc/os-release` | OS release information | §1.6 |
| `/etc/hostname` | Static hostname | §12.12 |
| `/etc/motd` | Message of the day | §5.1 |

## C.2 Services, Boot & Kernel

| Path | Purpose | § |
|---|---|---|
| `/usr/lib/systemd/system/` | Vendor unit files (don't edit) | §9.9 |
| `/etc/systemd/system/` | Admin unit files and overrides (win) | §9.9 |
| `/etc/systemd/system/UNIT.d/*.conf` | Drop-in overrides (`systemctl edit`) | §9.9 |
| `~/.config/systemd/user/` | User units (`systemctl --user`) | §18.25, §28.7 |
| `/etc/default/grub` | GRUB settings for `grub2-mkconfig` | §25.6 |
| `/boot/grub2/grub.cfg` | Generated GRUB config (BIOS and UEFI on RHEL 9) | §25.6 |
| `/boot/loader/entries/` | BLS boot entries (managed by `grubby`) | §25.6 |
| `/proc/cmdline` | Kernel command line of this boot | §19.13 |
| `/etc/sysctl.d/*.conf` | Persistent kernel parameters | §19.13 |
| `/etc/modules-load.d/*.conf` | Modules loaded at boot | §19.13 |
| `/etc/modprobe.d/*.conf` | Module options / blacklists | §19.13 |
| `/etc/tuned/` | tuned state (`active_profile`, `tuned-main.conf`) and custom profiles | §19.11–19.12 |
| `/usr/lib/tuned/` | Built-in tuned profiles | §19.10 |
| `/etc/selinux/config` | SELinux mode at boot | §21.2 |
| `/.autorelabel` | Trigger a full SELinux relabel at next boot | §25.3 |

## C.3 Logging & Time

| Path | Purpose | § |
|---|---|---|
| `/var/log/messages` | Most syslog messages | §11.2 |
| `/var/log/secure` | Authentication / sudo / sshd | §11.2 |
| `/var/log/cron`, `/var/log/maillog`, `/var/log/boot.log` | Cron, mail, boot messages | §11.2 |
| `/etc/rsyslog.conf`, `/etc/rsyslog.d/` | rsyslog rules | §11.4 |
| `/etc/logrotate.conf`, `/etc/logrotate.d/` | Log rotation | §11.5 |
| `/etc/systemd/journald.conf` (`.d/`) | Journal settings (`Storage=`) | §11.7 |
| `/run/log/journal/` / `/var/log/journal/` | Volatile / persistent journal | §11.7 |
| `/var/log/audit/audit.log` | Audit log incl. SELinux AVCs | §21.8 |
| `/etc/chrony.conf` | NTP servers | §11.9 |
| `/var/log/anaconda/` | Installer logs | §27.2 |

## C.4 Network & Remote Access

| Path | Purpose | § |
|---|---|---|
| `/etc/NetworkManager/system-connections/` | Connection profiles (key files) | §12.11 |
| `/etc/sysconfig/network-scripts/` | Old `ifcfg` files (deprecated) | §12.10 |
| `/etc/hosts` | Static name → IP table | §12.12 |
| `/etc/resolv.conf` | DNS servers / search domains (generated by NetworkManager) | §12.12 |
| `/etc/nsswitch.conf` | Name-service lookup order | §12.12 |
| `/etc/services` | Well-known port names | §12.9 |
| `/etc/ssh/sshd_config`, `/etc/ssh/sshd_config.d/` | SSH server | §10.6 |
| `/etc/ssh/ssh_config`, `~/.ssh/config` | SSH client | §10.8 |
| `~/.ssh/authorized_keys`, `~/.ssh/known_hosts` | Allowed keys / known host keys | §10.4, §10.9 |
| `/etc/firewalld/zones/`, `/etc/firewalld/services/` | Saved firewall config / custom services | §26.3 |
| `/usr/lib/firewalld/services/` | Predefined firewalld services | §26.1 |

## C.5 Storage

| Path | Purpose | § |
|---|---|---|
| `/etc/fstab` | Persistent mounts and swap | §22.4 |
| `/dev/disk/by-uuid/` | UUID links to block devices | §22.4 |
| `/dev/VG/LV`, `/dev/mapper/VG-LV` | LVM logical volumes | §23.3 |
| `/dev/stratis/POOL/FS` | Stratis filesystems | §23.6 |
| `/etc/auto.master`, `/etc/auto.master.d/*.autofs` | autofs master map | §24.5 |
| `/etc/auto.*` (map files) | autofs direct/indirect maps | §24.5 |
| `/etc/exports` | NFS server exports (server side) | §24.1 |

## C.6 Packages, Scheduling, Temp Files & Containers

| Path | Purpose | § |
|---|---|---|
| `/etc/dnf/dnf.conf` | Global dnf settings (`gpgcheck`) | §14.11 |
| `/etc/yum.repos.d/*.repo` | Repository definitions | §14.4 |
| `/etc/pki/rpm-gpg/` | Shipped GPG keys | §14.11 |
| `/var/log/dnf.rpm.log` | Package install/remove log | §14.10 |
| `/etc/crontab`, `/etc/cron.d/` | System cron jobs | §18.13 |
| `/etc/cron.{hourly,daily,weekly,monthly}/` | run-parts script directories | §18.13 |
| `/var/spool/cron/USER` | Users' crontabs | §18.12 |
| `/etc/anacrontab` | anacron jobs | §18.13 |
| `/etc/cron.allow`, `/etc/cron.deny` | cron access control | §18.5 |
| `/etc/at.allow`, `/etc/at.deny`, `/var/spool/at/` | at access control and queued jobs | §18.5 |
| `/usr/lib/tmpfiles.d/`, `/etc/tmpfiles.d/` | systemd-tmpfiles rules (vendor / admin) | §18.16 |
| `/etc/containers/registries.conf`, `~/.config/containers/registries.conf` | Container registries | §28.2 |
| `~/.config/containers/systemd/*.container` | User Quadlet files | §28.7 |
| `~/.local/share/containers/storage/` | Rootless images and containers | §28.7 |
| `/etc/subuid`, `/etc/subgid` | Rootless UID/GID ranges | §28.6 |
| `/root/anaconda-ks.cfg` | Kickstart file of this installation | §27.2 |
| `/etc/cockpit/disallowed-users` | Users blocked from the web console | §16.1 |

---
---

# Appendix D — Corrections Made to the Original Notes

## D.1 Structure

| What was wrong | Fix |
|---|---|
| Title said "Chapters 1–15" but content went to 17 | One document, Parts I–III, Chapters 1–28 + Appendices |
| First 19 sections had no chapter numbers | Turned into RH124 Chapters 1–5 |
| TOC listed a non-existent "Quick Recap" section | Removed; one master TOC generated from the headings |
| Chapter 15 used different heading levels | Normalized to `#` / `##` / `###` |
| Chapter 16 split into Part 1/2/3 with repeated headings | Merged into Chapter 18 |
| Chapter 17 had its own mini TOC | Removed (now Chapter 19) |
| `nice`/`renice` duplicated in §8.9 and §17.1–17.2 | One full version in §8.9; §19.1 cross-references it |
| Unescaped `\|` in some tables broke the table layout | Escaped |

## D.2 Technical Errors

| Where (old section → new §) | Was | Correct |
|---|---|---|
| §3 → §3.1 | `/var/tmp` "aka `/usr/tmp`" | `/var/tmp` is its own directory; `/usr/tmp` is at most a legacy symlink |
| §4 → §3.2 | `l` = "link", `c` = "special/character file" | `l` = **symbolic** link; `c` = character **device** |
| §8 → §3.6 | `rm/cp/mv -i` aliases "default on RHEL" | Only in **root's** `~/.bashrc`; `cp -r /etc/*` skips hidden files |
| §9 → §3.7 | Inode stores links/ACLs; hard link = "exact replica" | Name is in the directory entry, not the inode; a hard link is another name for the **same** inode |
| §11 → §5.2 | `?` = "exactly one character" | In ERE `?` = **zero or one** of the previous item; added `+ {n,m} \|`, BRE vs ERE, `( )` vs `\( \)` |
| §12 → §5.3 | `tr [a-z] [A-Z]` unquoted | Quote brackets (shell globbing) |
| §15 → §5.4 | `.` = redo | `.` repeats the last change; redo = `Ctrl+R` |
| §15 → §5.4 | `:.!date` / `:3!date` "insert" output | They **replace** the line (filter); insert with `:r !date` |
| §16 → §5.5 | `HISTFILESIZE` = "history lines saved" | Lines kept in the history **file**; `HISTSIZE` = in memory |
| §18 → §2.3 | `ifconfig` to show IPs | Deprecated on RHEL 9 (net-tools not installed) → `ip addr` |
| §6.4 | sudoers rule `/sbin/mount` | `/usr/bin/mount` (commands must be real full paths) |
| §7.4 | `chmod +rw` = `chmod a=rw` | `+rw` **adds** bits for all classes, filtered by umask; `=` sets exactly |
| §7.4 lab | `chmod u-wx,g-x,o-wx` → `dr--r--r--` | Result is `dr--rw-r--` |
| §7.7 | Owner can change group freely | Only to a group the owner **belongs to** |
| §7.8 | Sticky: only file owner (and root) can delete | Also the **directory's** owner |
| §7.9 | Confusing umask 022 example; umask = subtraction | Masking (AND NOT): dirs 777→755, files 666→644; umask 666 → file `----------`, dir `d--x--x--x` |
| §8.1 | systemd "equivalent of initd" | Replaced the SysV `init` used up to RHEL 6 |
| §8.6 | `kill -l` "64 total" | 62 signals, numbered up to 64 |
| §8.8 | `top`: `w` save, `L T M` toggles, `U` filter | `W` saves; lowercase `l t m` toggle; `u`/`U` filter user |
| §10.3–10.4 | `ssh-copy-id` defaults to `id_rsa.pub` | Copies the newest `~/.ssh/id*.pub`; added `~/.ssh` 700 |
| §10.6 | Implied root SSH login allowed by default | RHEL 9 default `PermitRootLogin prohibit-password`; drop-ins: first value wins |
| §11.1 | journald "responsible for viewing" logs | It **collects and stores** the journal |
| §11.7 | Persistent journal works after editing the file | Must `systemctl restart systemd-journald` |
| §11.8 | `timedatectl set-time` always works | Fails while NTP is on → `set-ntp false` first |
| §12.10 | ifcfg deprecated "since RHEL 8" | Key files are the default in **RHEL 9** |
| §12.11 | "Static" sample connection file | It was DHCP (`method=auto`); added a real static sample |
| §12.12 | `getent hosts` tests only `/etc/hosts` | Uses `nsswitch.conf`: `/etc/hosts` **and** DNS |
| §12.12 | `resolv.conf` sample with `domain` + `search` | Only the last one takes effect |
| §13.4 | `scp -r root@remoteuser:/var/log` | `root@remotehost:` |
| §14.4 | `mount -o loop /dev/sr0` | No loop for a device; `-o loop` is for ISO **files** |
| §14.4 | AppStream streams `postgresql:9.6`, `mariadb:10.3` | Those are RHEL 8; RHEL 9 defaults are plain RPMs |
| §14.5 | `yum search` vs `search all` unclear | `search`: name + summary, ALL keywords; `search all`: + description/URL, ANY keyword |
| §14.6 | `yum` subcommand list | Was YUM v3 output; replaced with DNF's |
| §15.1 | `df` showing `/sys/fs/cgroup` tmpfs | RHEL 8 (cgroup v1) output — removed |
| §15.1 | `du -h /var/log` with `/usr/share` output | Command changed to match the output |
| §15.3 | `lsof /data` vs `/mnt/data` | Made consistent |
| §15.5 | `-mmin` description used `$n$`; prompts `~$` | Fixed |
| old 16.5 → §18.5 | No `at.allow`/`at.deny` = "all users denied" | **Only root** may use `at`; full allow/deny precedence for at and cron |
| old 16.7 → §18.7 | `crontab -e -u +user`, `atrm +job`, `at +time` | `crontab -e -u username`, `atrm JOBNUMBER`, `at TIMESPEC` |
| old 16.11 → §18.11 | `32 14 1 1 1` runs "every Jan 1st AND every Monday" | Jan 1st AND **every Monday in January** (the month field still applies) |
| old 16.21 → §18.21 | Transcript edited `/usr/lib/tmpfiles.d/tmp.conf` before copying | Copy to `/etc/tmpfiles.d/` first, then edit |
| old 17.2 → §8.9 | `nice -n vim text &` | `nice -n 5 vim text &` |
| old 17.11–17.13 → §19.10–19.14 | `active_profile`, `tuned-main.conf` under `/usr/lib/tuned/` | They live in **`/etc/tuned/`** |

---
---

# Appendix E — RH124 & RH134 Objectives Checklist

## E.1 RH124 — Red Hat System Administration I (RHEL 9)

| Objective | Covered in | Status |
|---|---|---|
| Get started with RHEL: open source, distributions, Fedora → CentOS Stream → RHEL | Ch 1 | ✅ |
| Access the command line: Bash, syntax, shortcuts, history, expansions, quoting, aliases | Ch 2 | ✅ |
| Manage files: FHS, paths, `cp/mv/rm/mkdir`, links, globbing | Ch 3 | ✅ |
| Get help: `man`, `man -k`, `info`, `/usr/share/doc` | Ch 4 | ✅ |
| Create/view/edit text files: redirection, pipes, `tee`, vim, shell variables & environment | Ch 5 | ✅ |
| Manage local users & groups: `useradd/usermod/userdel`, groups, `su`/`sudo`, `sudoers.d`, password aging, `login.defs` | Ch 6 | ✅ |
| Control access to files: permissions, `chmod/chown`, special bits, `umask` | Ch 7 | ✅ |
| Monitor & manage processes: `ps`, jobs, signals, `top`, load average, `nice` | Ch 8 | ✅ |
| Control services & daemons: `systemctl` start/stop/enable/mask, unit files | Ch 9 | ✅ |
| Configure & secure SSH: keys, `ssh-agent`, `~/.ssh/config`, `sshd_config` | Ch 10 | ✅ |
| Analyze & store logs: rsyslog, journal, persistent journal, `logger`, time & `chronyd` | Ch 11 | ✅ |
| Manage networking: IPv4/IPv6, `ip`, `ss`, `nmcli`, key files, hostname, DNS | Ch 12 | ✅ |
| Archive & transfer files: `tar` + compression, `scp`, `sftp`, `rsync` | Ch 13 | ✅ |
| Install & update software: `rpm`, `dnf`, repos, GPG, groups, modules, history | Ch 14 | ✅ |
| Access Linux file systems: `df/du`, `lsblk/blkid`, `mount/umount`, `findmnt`, `locate`, `find` | Ch 15 | ✅ |
| Analyze servers & get support: Cockpit, Customer Portal, `sos report`, Insights | Ch 16 | ✅ |

## E.2 RH134 — Red Hat System Administration II (RHEL 9)

| Objective | Covered in | Status |
|---|---|---|
| Improve command-line productivity: scripts, exit codes, tests, `if`/`case`, loops, regex | Ch 17 | ✅ |
| Schedule future tasks: `at`, `cron`, `anacron`, systemd timers, `systemd-tmpfiles` | Ch 18 | ✅ |
| Tune system performance: `nice/renice`, `tuned` profiles (incl. custom), `sysctl`, kernel modules | Ch 19 (+ §8.9) | ✅ |
| Control access to files with ACLs (also an RHCSA skill) | Ch 20 | ✅ |
| Manage SELinux security: modes, contexts, `semanage fcontext`/`restorecon`, booleans, ports, troubleshooting | Ch 21 | ✅ |
| Manage basic storage: MBR/GPT, `parted`, `mkfs`, `/etc/fstab`, swap | Ch 22 | ✅ |
| Manage the storage stack: LVM (create/extend/reduce/remove), Stratis, VDO | Ch 23 | ✅ |
| Access network-attached storage: NFS client, `_netdev`, autofs direct/indirect/wildcard maps | Ch 24 | ✅ |
| Control the boot process: boot sequence, targets, root password reset, rescue/emergency, fstab repair, GRUB2/`grubby` | Ch 25 | ✅ |
| Manage network security: firewalld zones/services/ports/rich rules, SELinux port labels | Ch 26 | ✅ |
| Install RHEL: Anaconda, Kickstart (`ksvalidator`, `inst.ks=`), KVM VMs with Cockpit/`virsh` | Ch 27 | ✅ |
| Run containers: Podman, `skopeo`, registries, ports, env vars, `:Z` volumes, rootless systemd services (generate systemd / Quadlet) | Ch 28 | ✅ |

## E.3 Appendix

| Item | Where | Status |
|---|---|---|
| RHCSA exam tips (persistence, root reset, self-checks, man pages) | Appendix A | ✅ |
| Master cheat sheet by area | Appendix B | ✅ |
| "Where's that config file?" table | Appendix C | ✅ |
| Corrections log | Appendix D | ✅ |
