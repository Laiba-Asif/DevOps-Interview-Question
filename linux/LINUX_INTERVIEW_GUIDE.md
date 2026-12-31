# Linux Interview Preparation Handbook

### Beginner to Advanced \| Linux Administration, DevOps & Troubleshooting

> A practical, command-focused study guide for junior DevOps, Cloud,
> Linux Support and System Administration interviews.
>
> **How to use this guide:** Read the concept, understand the example,
> run the commands in a Linux VM or safe lab, and then practise
> explaining the answer aloud. Commands that change permissions, users,
> disks, services or firewall settings should be tested in a disposable
> lab---not on a production machine.

------------------------------------------------------------------------

## Table of contents

1.  [Linux fundamentals](#1-linux-fundamentals)
2.  [Essential Linux commands](#2-essential-linux-commands)
3.  [Filesystems, disks and mounts](#3-filesystems-disks-and-mounts)
4.  [Users, groups and identity](#4-users-groups-and-identity)
5.  [Authentication and login
    shells](#5-authentication-and-login-shells)
6.  [Permissions and Linux security](#6-permissions-and-linux-security)
7.  [sudo and switching users](#7-sudo-and-switching-users)
8.  [Viewing, searching and processing
    files](#8-viewing-searching-and-processing-files)
9.  [Processes, jobs and signals](#9-processes-jobs-and-signals)
10. [Services, boot and systemd](#10-services-boot-and-systemd)
11. [Networking](#11-networking)
12. [Logs, monitoring and
    performance](#12-logs-monitoring-and-performance)
13. [Package management](#13-package-management)
14. [Shell scripting and scheduling](#14-shell-scripting-and-scheduling)
15. [Advanced Linux internals](#15-advanced-linux-internals)
16. [Linux troubleshooting
    scenarios](#16-linux-troubleshooting-scenarios)
17. [Linux in DevOps, Docker and
    Kubernetes](#17-linux-in-devops-docker-and-kubernetes)
18. [Quick revision command sheet](#18-quick-revision-command-sheet)

------------------------------------------------------------------------

# 1. Linux fundamentals

## Q1. What is Linux?

Linux is an open-source, Unix-like operating system kernel. In everyday
conversation, "Linux" usually refers to an operating system built around
the Linux kernel, together with system libraries, utilities, a package
manager and other software.

Examples of Linux distributions include Ubuntu, Debian, Red Hat
Enterprise Linux (RHEL), Fedora, Rocky Linux and Amazon Linux.

**Why is Linux widely used in DevOps?** - It is stable and well suited
to servers. - It provides powerful command-line and automation tools. -
It supports containers and cloud platforms. - It offers granular user,
permission and networking controls. - Most common server workloads and
DevOps tools support Linux.

## Q2. What is the Linux kernel?

The kernel is the core of the operating system. It manages hardware and
provides essential services to programs.

Its responsibilities include: - Process scheduling and CPU time. -
Memory management. - Device drivers and hardware communication. -
Filesystems and storage. - Networking. - System calls, which let
applications request kernel services.

The shell is not the kernel. The shell is a user interface that lets a
user run commands and programs.

## Q3. What is the difference between the kernel, shell and terminal?

-   **Kernel:** Core component that manages hardware and system
    resources.
-   **Shell:** Command interpreter, such as Bash, that reads commands
    and starts programs.
-   **Terminal:** The application or interface in which the shell runs,
    such as GNOME Terminal or a terminal emulator.
-   **CLI:** Command-line interface; the text-based way of interacting
    with the system.

A terminal can run different shells. Bash is common, but Zsh, Dash and
other shells are also used.

## Q4. What is a Linux distribution?

A distribution packages the Linux kernel with utilities, libraries,
installation tools, repositories and default configuration.

Examples: - Ubuntu/Debian: commonly use `apt` and `.deb` packages. -
RHEL/Rocky/AlmaLinux/Fedora: commonly use `dnf` and RPM packages. -
Alpine: uses `apk` and is popular for small container images.

## Q5. What is the difference between Linux and Unix?

Unix is a family of operating systems and standards with a long history.
Linux is a Unix-like, open-source kernel created independently; it is
not the original Unix source code. Linux systems follow many Unix design
ideas and interfaces.

## Q6. What is a process?

A process is a running instance of a program. Each process has a process
ID (PID), its own execution state and resource context. A process may
create child processes.

Useful commands:

``` bash
ps
ps aux
top
pgrep nginx
pstree
```

A program is a file containing instructions; a process is an executing
instance of those instructions.

## Q7. What is the difference between a process and a thread?

A process is an independent execution environment with its own address
space. Threads are execution paths within a process. Threads in the same
process generally share memory and resources, while each thread has its
own execution state and stack.

Threads can be cheaper to create and communicate between, but shared
memory requires careful synchronization.

## Q8. What is a daemon?

A daemon is a background process that provides a service, often without
direct user interaction. Examples include `sshd`, `cron`/`crond` and
web-server processes.

A daemon may be started and supervised by systemd. Not every background
process is necessarily a daemon.

## Q9. What is the root directory `/`?

`/` is the top of the Linux filesystem hierarchy. Every file and
directory is located under it. It is different from `/root`, which is
the root user's home directory.

## Q10. Explain common Linux directories.

  -----------------------------------------------------------------------
  Directory                           Purpose
  ----------------------------------- -----------------------------------
  `/`                                 Filesystem hierarchy root

  `/home`                             Home directories for normal users

  `/root`                             Root user's home directory

  `/etc`                              System-wide configuration

  `/var`                              Variable data such as logs, caches
                                      and spool files

  `/var/log`                          Log files

  `/tmp`                              Temporary files, often cleared
                                      periodically or at boot

  `/usr`                              Most userland applications,
                                      libraries and shared data

  `/bin`                              Essential user commands; often
                                      merged into `/usr/bin`

  `/sbin`                             System administration commands;
                                      often merged into `/usr/sbin`

  `/boot`                             Bootloader files and kernel-related
                                      boot files

  `/dev`                              Device nodes

  `/proc`                             Virtual filesystem exposing process
                                      and kernel information

  `/sys`                              Virtual filesystem exposing devices
                                      and kernel objects

  `/mnt`                              Common temporary mount point

  `/media`                            Common mount location for removable
                                      media

  `/opt`                              Optional/add-on application
                                      software

  `/run`                              Volatile runtime data since boot
  -----------------------------------------------------------------------

On modern Ubuntu and many distributions, `/bin` may be a symbolic link
to `/usr/bin`, and `/sbin` may link to `/usr/sbin`.

------------------------------------------------------------------------

# 2. Essential Linux commands

## Q11. What is the difference between `ls -la`, `ls -lh`, `ls -ld` and `ls -ls`?

`ls` lists directory entries. Options change what is displayed.

  Command         Meaning
  --------------- -----------------------------------------------------
  `ls -la`        Long listing (`-l`) including hidden entries (`-a`)
  `ls -lh`        Long listing with human-readable file sizes (`-h`)
  `ls -ld path`   Show the directory entry itself, not its contents
  `ls -ls`        Long listing plus allocated size in blocks (`-s`)

Examples:

``` bash
ls -la
ls -lh /var/log
ls -ld /tmp
ls -ls
```

Important distinctions: - Hidden names begin with a dot, for example
`.bashrc`. - `-h` is useful with a size-producing option such as `-l` or
`-s`. - `-d` is useful when checking a directory's own permissions. -
`-s` reports allocated blocks, not necessarily the file's apparent byte
length. - To sort by file size, use `ls -lS`; `-S` sorts largest first.

## Q12. What do `pwd`, `cd`, `mkdir`, `touch`, `cp`, `mv` and `rm` do?

``` bash
pwd                    # print current working directory
cd /var/log            # change directory
cd ..                  # move to parent directory
cd ~                   # move to home directory
mkdir reports          # create a directory
mkdir -p a/b/c         # create parent directories as needed
touch notes.txt        # create an empty file or update timestamps
cp file.txt backup.txt # copy a file
cp -r dir1 dir2        # copy a directory recursively
mv old.txt new.txt     # rename or move
rm file.txt            # remove a file
rm -r old-directory    # remove a directory tree
```

**Caution:** `rm` normally does not move files to a recycle bin. Check
paths carefully before using recursive or forced deletion.

## Q13. What are absolute and relative paths?

-   An **absolute path** starts at `/`, for example
    `/home/laiba/notes.txt`.
-   A **relative path** is interpreted from the current working
    directory, for example `notes.txt`, `../notes.txt` or `./script.sh`.

`~` represents the current user's home directory in common shells. `.`
means the current directory and `..` means its parent.

## Q14. What are hidden files?

In Linux, a filename beginning with `.` is conventionally hidden from
normal `ls` output. Examples include `.bashrc` and `.ssh`.

``` bash
ls -a
ls -la
```

This is a display convention, not a security feature. Hidden files are
not automatically protected.

## Q15. What are standard input, standard output and standard error?

A process normally has three standard streams: - **stdin (0):** input. -
**stdout (1):** normal output. - **stderr (2):** error or diagnostic
output.

Examples:

``` bash
command > output.txt       # redirect stdout; overwrite file
command >> output.txt      # append stdout
command 2> error.txt       # redirect stderr
command >all.txt 2>&1      # send stdout and stderr to same destination
command < input.txt        # read stdin from a file
```

In Bash, `command >all.txt 2>&1` first redirects stdout to the file,
then sends stderr to the same destination.

## Q16. What is a pipe?

A pipe (`|`) sends the stdout of one command to the stdin of another.

``` bash
ps aux | grep nginx
cat access.log | grep " 500 "
```

The second command processes the first command's output. Prefer direct
input where possible, such as `grep "pattern" file.txt`, rather than
using unnecessary `cat`.

## Q17. What are command exit statuses?

A command returns an exit status. By convention, `0` means success and a
non-zero value indicates failure or another condition.

``` bash
some-command
echo $?
```

`$?` contains the exit status of the most recently completed foreground
command. In scripts, use conditions and `set -e` carefully; `set -e` has
exceptions and is not a complete error-handling strategy.

## Q18. What is `man`?

`man` displays a command's manual page.

``` bash
man ls
man chmod
man 5 passwd
```

The section number matters: for example, section 1 generally documents
user commands, while section 5 documents file formats. `command --help`
is also useful for a quick summary.

------------------------------------------------------------------------

# 3. Filesystems, disks and mounts

## Q19. What is a filesystem?

A filesystem defines how data, filenames, directories and metadata are
organized on a storage device or virtual storage area. Examples include
ext4, XFS, Btrfs, FAT32 and NTFS.

The filesystem manages structures such as directories, file metadata and
allocation of storage blocks.

## Q20. What is the difference between a disk, partition, filesystem and mount point?

-   **Disk:** A storage device, physical or virtual, such as `/dev/sda`
    or `/dev/nvme0n1`.
-   **Partition:** A defined region of a disk, such as `/dev/sda1`.
-   **Filesystem:** The data structure created on a partition or logical
    volume.
-   **Mount point:** A directory where that filesystem is made
    accessible in the Linux directory tree.

A partition is not the same thing as a filesystem. A partition may
contain a filesystem, swap, encryption metadata or other data.

## Q21. What is a mount?

Mounting makes a filesystem accessible at a directory in the Linux
filesystem tree.

``` bash
lsblk -f
sudo mount /dev/sdb1 /mnt/data
findmnt
sudo umount /mnt/data
```

The target directory should exist. Unmounting can fail if a process is
using the mount; identify users with tools such as `lsof` or `fuser`
before proceeding.

## Q22. What is UUID in Linux? How is it different from UID and GID?

**UUID** means Universally Unique Identifier. In storage administration,
a filesystem UUID identifies a filesystem independently of a device path
such as `/dev/sda1`.

``` bash
lsblk -f
sudo blkid
```

UUIDs are commonly used in `/etc/fstab` so mounts are less dependent on
device naming, which can change.

Do not confuse: - **UUID:** Identifier for a filesystem or other
object. - **UID:** Numeric user identity. - **GID:** Numeric group
identity.

A UUID is not a user or group ID.

## Q23. Where is UUID used during boot?

`/etc/fstab` describes filesystems that should be mounted, including at
boot. An entry may identify a filesystem by UUID:

``` text
UUID=xxxx-xxxx  /data  ext4  defaults  0  2
```

The UUID above is only an example placeholder. Obtain the actual value
using `lsblk -f` or `blkid`. After editing `fstab`, validate carefully:

``` bash
sudo findmnt --verify
```

A malformed `fstab` entry can cause boot or mount problems.

## Q24. What is the difference between `df` and `du`?

-   `df` reports filesystem-level space usage.
-   `du` estimates space used by files and directories.

``` bash
df -h
df -hT
du -sh /var/log
du -h --max-depth=1 /var
```

If `df` shows a full filesystem but `du` cannot account for the usage,
investigate deleted-but-open files, reserved blocks, mount points and
filesystem metadata. `lsof +L1` can help find deleted files still held
open by processes.

## Q25. What is swap?

Swap is disk-backed space that Linux can use as backing storage for
memory pages. It can be a swap partition or swap file.

``` bash
swapon --show
free -h
```

Swap is not a replacement for sufficient RAM. Heavy swapping can make a
system slow. Linux may use swap even when some RAM is available,
depending on memory pressure and `vm.swappiness`.

## Q26. What is LVM?

Logical Volume Manager (LVM) provides a flexible storage layer: -
Physical volumes (PVs) are devices or partitions prepared for LVM. -
Volume groups (VGs) combine PV capacity. - Logical volumes (LVs) are
virtual block devices created from a VG.

LVM makes it easier to resize and manage logical storage than working
only with fixed partitions, subject to filesystem and layout
constraints.

Useful inspection commands:

``` bash
pvs
vgs
lvs
lsblk
```

------------------------------------------------------------------------

# 4. Users, groups and identity

## Q27. What is a UID?

UID means User Identifier. Linux represents user identities internally
with numeric UIDs. A username is a human-readable name associated with a
UID.

``` bash
id
id username
getent passwd username
```

The root account has UID `0`, which the kernel treats as the superuser
identity. The name `root` is conventional; UID 0 is what matters to the
system.

## Q28. How does Linux UID numbering work?

Typical conventions on Ubuntu/Debian-based systems are: - UID `0`:
root. - System/service accounts: commonly allocated in a lower range,
often `100–999`. - Regular human accounts: commonly start at `1000`.

These are conventions and configurable defaults, not universal rules for
every Linux distribution or installation. Check the actual
configuration:

``` bash
grep -E '^(UID_MIN|UID_MAX|SYS_UID_MIN|SYS_UID_MAX)' /etc/login.defs
```

The `useradd` defaults and distribution policy may also affect account
creation. Existing systems can contain accounts outside the usual
ranges.

## Q29. What is a GID?

GID means Group Identifier. Like UIDs, GIDs are numeric internally.
Groups allow permissions and access to be granted to multiple users
together.

``` bash
id username
getent group docker
```

## Q30. What is the difference between primary and supplementary groups?

Every user has a primary group, recorded in the user's account entry. A
user can also belong to supplementary groups.

``` bash
id username
groups username
```

The primary group is used as the default group for newly created files
unless directory setgid behavior, ACLs or application settings change
the result. Supplementary groups provide additional access.

## Q31. What are the different types of Linux users?

-   **Root user:** UID 0; has superuser privileges.
-   **System user:** Account used for operating-system components.
-   **Service/application user:** Account used to run a particular
    service, such as `postgres` or `jenkins`.
-   **Normal user:** Human account used for interactive work.

System and service accounts often have restricted permissions and
non-interactive shells. The labels can overlap: a service account is
commonly a system account.

## Q32. What is the difference between system users and normal users?

System users generally exist to run operating-system components or
services. Normal users generally represent people who log in and perform
interactive work.

System accounts often: - Have lower UIDs according to local policy. -
Have limited access and ownership of service files. - Use
`/usr/sbin/nologin` or another non-interactive shell. - Have no ordinary
home directory, or use a service-specific one.

Normal users usually have a home directory and an interactive shell.
These are conventions, not absolute guarantees.

## Q33. What is the difference between `useradd` and `adduser`?

-   `useradd` is a low-level account creation utility. It is
    script-friendly and commonly requires explicit options.
-   `adduser` is a higher-level, friendlier helper on Debian/Ubuntu
    systems. It usually prompts for information and applies distribution
    defaults.

Examples:

``` bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
```

On Ubuntu:

``` bash
sudo adduser alice
```

`adduser` behavior and availability differ by distribution. Check
`man useradd` and `man adduser` on the system being administered.

## Q34. How do you create, modify and delete users?

``` bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
sudo usermod -aG developers alice
sudo usermod -s /usr/sbin/nologin serviceuser
sudo userdel alice
sudo userdel -r alice
```

Important: - `-m` creates a home directory. - `-aG` appends
supplementary groups. Omitting `-a` when using `-G` can replace the
existing supplementary group list. - `userdel -r` also removes the home
directory and mail spool; review before using it.

## Q35. How do you check user and group information?

``` bash
whoami
id
id alice
groups alice
getent passwd alice
getent group developers
who
w
last
```

`getent` is useful because systems may obtain identity information from
sources beyond local files, according to Name Service Switch (NSS)
configuration.

## Q36. Why is adding a user to the Docker group a security concern?

Membership in the Docker group commonly grants access to the Docker
daemon socket. The daemon usually runs with root-level privileges. A
user who can control it may be able to start privileged containers or
mount host paths, potentially gaining root-equivalent control of the
host.

Treat Docker group membership as highly privileged. Grant it only to
trusted administrators, protect the socket, and use rootless/container
isolation options where appropriate.

------------------------------------------------------------------------

# 5. Authentication and login shells

## Q37. What is stored in `/etc/passwd`?

`/etc/passwd` stores account records such as username, UID, primary GID,
comment field, home directory and login shell. It normally does **not**
store the actual password hash.

Example structure:

``` text
username:x:UID:GID:comment:home_directory:login_shell
```

The `x` usually indicates that the password hash is stored in
`/etc/shadow`.

## Q38. What is stored in `/etc/shadow`?

`/etc/shadow` stores password hashes and
password-aging/account-expiration information. Access is restricted
because this information is security-sensitive.

``` bash
sudo getent shadow username
```

Avoid sharing or publishing shadow-file contents. Never put password
hashes in a public GitHub repository.

## Q39. What are `/etc/group` and `/etc/gshadow`?

-   `/etc/group` contains group names, GIDs and supplementary member
    lists.
-   `/etc/gshadow` contains protected group authentication information,
    including group administrators and group password fields.

These files are managed by account administration tools. Do not edit
them casually; use commands such as `groupadd`, `groupmod` and
`gpasswd`.

## Q40. What is PAM?

PAM means Pluggable Authentication Modules. It is a framework that
allows services to use configurable authentication, account, password
and session rules.

PAM can be involved in services such as: - Login. - SSH. - `sudo`. -
Display managers and other applications.

PAM configuration is commonly under `/etc/pam.d/`. PAM is not itself a
password database; it controls authentication-related workflows through
modules and service configuration.

## Q41. How do Linux login shells work?

A user's configured login shell is usually the final field in
`/etc/passwd`.

``` bash
getent passwd alice
cat /etc/shells
```

Common shells include `/bin/bash`, `/bin/sh`, `/usr/bin/zsh` and others.
`/etc/shells` lists shells considered valid by some utilities; it is not
necessarily a complete list of every executable shell installed.

## Q42. When should you use `/bin/bash`, `/bin/sh`, `/usr/sbin/nologin` or `/bin/false`?

-   `/bin/bash`: Interactive Bash shell; suitable for many human users
    and Bash scripts.
-   `/bin/sh`: POSIX-style shell interface. The actual implementation
    varies by distribution; scripts using `/bin/sh` should follow POSIX
    shell syntax.
-   `/usr/sbin/nologin`: Refuses interactive login and can display a
    message. Common for service accounts.
-   `/bin/false`: Exits unsuccessfully immediately. Also used to prevent
    interactive shell access.

Service accounts often do not need interactive login. Restricting login
reduces unnecessary attack surface. A non-login shell does not by itself
prevent every possible way a service account could be used; permissions
and service configuration still matter.

## Q43. What is the difference between system users and service users?

A system user is a broad category for accounts used by the operating
system. A service user is an account dedicated to running an application
or daemon. Service users are often system users.

Examples: - `daemon` and `nobody`: conventional system accounts. -
`postgres`, `mysql`, `jenkins`: examples of application/service
accounts, depending on installation.

A service should normally run with only the permissions it needs, rather
than as root.

## Q44. What is the `$PATH` environment variable?

`PATH` is a colon-separated list of directories the shell searches when
you enter a command without specifying its path.

``` bash
echo "$PATH"
which python3
command -v python3
```

If an executable is in a directory listed in `PATH`, you can normally
run it by name. Otherwise, use its full or relative path, such as
`./script.sh`.

To add a directory for the current shell session:

``` bash
export PATH="$HOME/bin:$PATH"
```

For persistence, configure the appropriate shell startup file, such as
`~/.bashrc` for interactive Bash sessions. Avoid adding untrusted or
writable-by-others directories to `PATH`.

------------------------------------------------------------------------

# 6. Permissions and Linux security

## Q45. How does the Linux permission system work?

Traditional Unix permissions define three classes: - **User (u):** File
owner. - **Group (g):** Owning group. - **Other (o):** Everyone else.

Each class can have: - `r`: read. - `w`: write. - `x`: execute for
files; search/traverse for directories.

Example:

``` text
-rwxr-xr--
```

The owner has `rwx`, group has `r-x`, and others have `r--`.

Linux also has additional mechanisms such as ACLs, capabilities and
security modules.

## Q46. What do read, write and execute mean for files and directories?

  -----------------------------------------------------------------------
  Permission              Regular file            Directory
  ----------------------- ----------------------- -----------------------
  `r`                     Read file contents      List directory entries

  `w`                     Modify file contents    Create, delete or
                                                  rename entries, subject
                                                  to other controls

  `x`                     Execute file if it is   Traverse/search the
                          executable              directory
  -----------------------------------------------------------------------

A user generally needs execute permission on each directory in a path to
access an item below it. Deleting a file is mainly controlled by
permissions on its parent directory, not simply by the file's own write
bit. Sticky Bit and ACLs can further affect access.

## Q47. What is `chmod`?

`chmod` changes file mode permissions.

Symbolic examples:

``` bash
chmod u+x script.sh
chmod g-w file.txt
chmod o-rwx private.txt
chmod a+r report.txt
```

Numeric examples:

``` bash
chmod 755 script.sh
chmod 644 file.txt
chmod 700 private-directory
```

Numeric values: read = 4, write = 2, execute = 1. Add the values for
each class. For example, `7 = 4+2+1`, `5 = 4+1`, and `4 = 4`.

## Q48. What is the difference between `chmod`, `chown` and `chgrp`?

-   `chmod`: changes permissions/mode bits.
-   `chown`: changes file owner and optionally group.
-   `chgrp`: changes the owning group.

``` bash
chmod 640 file.txt
sudo chown alice file.txt
sudo chown alice:developers file.txt
sudo chgrp developers file.txt
```

Use `-R` for recursive changes only when you have checked the target
carefully. Recursive ownership changes can break services if applied to
the wrong directory.

## Q49. What are SUID and SGID?

**SUID (Set User ID)** on an executable causes it to run with the
effective UID of the file owner, subject to operating-system rules. It
is commonly used where a narrowly scoped program needs elevated access.

**SGID (Set Group ID)** on an executable causes it to run with the
effective GID of the file's group. On a directory, SGID causes newly
created entries to inherit the directory's group, which is useful for
shared team directories.

Examples:

``` bash
chmod u+s program
chmod g+s shared-directory
chmod 4755 program
chmod 2775 shared-directory
```

SUID and SGID executables must be audited carefully because they can
create privilege-escalation risks.

## Q50. What is the Sticky Bit, how does it work, and when should it be used?

The Sticky Bit is a special permission used primarily on shared
directories. It restricts deletion and renaming of entries so that,
normally, only the file owner, directory owner or a privileged user can
remove or rename an entry.

**Real-world example: `/tmp`**

Many users and services need to create temporary files in `/tmp`. The
Sticky Bit helps stop one unprivileged user from deleting another user's
files in that shared directory.

Check it:

``` bash
ls -ld /tmp
```

Typical output ends in `t`:

``` text
drwxrwxrwt ... /tmp
```

**Two ways to set it:**

Symbolic:

``` bash
chmod +t shared-folder
```

Numeric:

``` bash
chmod 1777 shared-folder
```

The leading `1` represents Sticky Bit; `777` grants read, write and
execute to owner, group and others. Do not blindly use `1777` on
arbitrary directories---choose ordinary permissions appropriate to the
use case.

Remove it:

``` bash
chmod -t shared-folder
```

The Sticky Bit primarily restricts deletion/renaming in a directory; it
does not prevent someone from editing another user's file when file
permissions allow it.

## Q51. What are Linux Access Control Lists (ACLs)?

ACLs provide more detailed permissions than the traditional
owner/group/other permission model. They can grant permissions to
specific users or groups without changing the file's owning group.

``` bash
getfacl file.txt
setfacl -m u:alice:rw file.txt
setfacl -m g:developers:r file.txt
setfacl -x u:alice file.txt
setfacl -b file.txt
```

Default ACLs on directories can apply to newly created items:

``` bash
setfacl -m d:g:developers:rwx shared-directory
```

ACL masks can limit the effective permissions of named users and groups.
Inspect `getfacl` output rather than assuming the displayed entry is the
effective permission.

## Q52. What are Linux capabilities?

Capabilities split traditional root privileges into smaller units.
Instead of granting a process all superuser powers, the system can grant
selected capabilities.

Examples include: - `CAP_NET_BIND_SERVICE`: bind to privileged ports. -
`CAP_NET_ADMIN`: perform certain network administration tasks. -
`CAP_CHOWN`: change file ownership.

Inspect or set file capabilities with:

``` bash
getcap /path/to/program
sudo setcap cap_net_bind_service=+ep /path/to/program
```

Grant capabilities cautiously. They are powerful privileges, not
harmless application flags.

## Q53. What are SELinux and AppArmor?

SELinux and AppArmor are Linux security modules that enforce mandatory
access control policies in addition to traditional discretionary
permissions.

-   **SELinux** commonly uses labels and policy rules to control what
    processes can access.
-   **AppArmor** commonly uses per-program profiles describing allowed
    behavior and resources.

They can restrict a compromised service even when ordinary Unix
permissions would otherwise allow access. Availability and default
enforcement vary by distribution.

------------------------------------------------------------------------

# 7. sudo and switching users

## Q54. What is `sudo`?

`sudo` allows an authorized user to run a command as another user,
usually root, according to policy.

``` bash
sudo apt update
sudo systemctl restart nginx
sudo -u postgres psql
```

It supports controlled privilege delegation and usually records command
activity in logs. It is generally preferable to sharing the root
password.

## Q55. Where is sudo configured?

Main configuration is `/etc/sudoers`, with additional configuration
commonly placed in `/etc/sudoers.d/`.

Use `visudo` to edit and validate sudoers syntax:

``` bash
sudo visudo
sudo visudo -f /etc/sudoers.d/developers
```

Do not edit sudoers casually with a normal editor. A syntax error can
prevent users from obtaining administrative access.

## Q56. How can you grant sudo access to a user or group?

On Ubuntu, users in the `sudo` group commonly receive administrative
privileges:

``` bash
sudo usermod -aG sudo alice
```

On many RHEL-based distributions, the administrative group is `wheel`:

``` bash
sudo usermod -aG wheel alice
```

Group names and policy are distribution-dependent. A new login session
may be needed before supplementary group membership is reflected.

## Q57. How do you grant full or restricted sudo privileges?

A common full-privilege sudoers rule is:

``` text
alice ALL=(ALL:ALL) ALL
```

A group rule can look like:

``` text
%developers ALL=(root) /usr/bin/systemctl status nginx
```

This example permits the listed command under the specified policy. Be
careful: allowing a command with flexible arguments, shells, editors or
interpreters may indirectly grant broad access. Use exact paths and test
the policy.

Validate a user's effective permissions:

``` bash
sudo -l -U alice
```

Avoid `NOPASSWD` unless there is a specific, justified automation
requirement and the permitted command is tightly constrained.

## Q58. What is the difference between `su`, `su -`, `sudo -i`, `sudo -s` and `sudo -u`?

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `su alice`                          Switch to user `alice`; environment
                                      handling differs from a login shell

  `su - alice`                        Start a login shell as `alice` with
                                      a login-style environment

  `sudo -i`                           Start a root (or selected target
                                      user's) login shell using sudo
                                      policy

  `sudo -s`                           Start a shell as the target user,
                                      generally without a full login
                                      environment

  `sudo -u postgres command`          Run one command as `postgres`
  -----------------------------------------------------------------------

Examples:

``` bash
su - alice
sudo -i
sudo -s
sudo -u postgres whoami
sudo -u postgres psql
```

`su` normally authenticates using the target account's password (subject
to PAM configuration). `sudo` normally authenticates the invoking user
and checks sudo policy. Exact environment behavior can depend on
configuration.

## Q59. What are different ways to switch between users?

``` bash
su alice
su - alice
sudo -iu alice
sudo -u alice command
```

Use a login shell when you need the target user's normal login
environment. For a single administrative command, `sudo command` or
`sudo -u user command` is usually clearer and easier to audit.

------------------------------------------------------------------------

# 8. Viewing, searching and processing files

## Q60. What are the different commands to read file contents?

  -----------------------------------------------------------------------
  Command                             Use
  ----------------------------------- -----------------------------------
  `cat`                               Print file contents; useful for
                                      short files and concatenation

  `less`                              Scroll/search through large files
                                      interactively

  `more`                              Basic page-by-page viewing

  `head`                              Display the first lines

  `tail`                              Display the last lines

  `tac`                               Display lines in reverse order

  `nl`                                Display lines with line numbers

  `read`                              Read input into a shell variable in
                                      a script
  -----------------------------------------------------------------------

Examples:

``` bash
cat file.txt
less /var/log/syslog
head -n 20 file.txt
tail -n 50 file.txt
tac file.txt
nl -ba file.txt
```

In a shell script:

``` bash
read -r name
echo "$name"
```

`read` is a shell builtin, not a general-purpose file viewer.

## Q61. What is the difference between `tail -f` and `tail -F`?

-   `tail -f file.log` follows new data appended to a file.
-   `tail -F file.log` follows by filename and retries if the file is
    rotated, replaced or temporarily unavailable.

``` bash
tail -f /var/log/app.log
tail -F /var/log/app.log
```

`-F` is often more useful for logs managed by rotation because a process
may rename the old file and create a new file with the same name.

## Q62. How can you monitor file changes in real time?

Different tools answer different questions:

``` bash
tail -f application.log
tail -F application.log
watch -n 2 'df -h'
journalctl -f
```

-   `tail -f` follows appended file data.
-   `tail -F` follows a filename across rotation/recreation.
-   `watch` reruns a command at an interval and refreshes its displayed
    output; it is polling, not a file-change event monitor.
-   `journalctl -f` follows new systemd journal entries.

For filesystem event monitoring, tools such as `inotifywait` (from
`inotify-tools`) can watch for changes if installed.

## Q63. What is `find` and how do you use it?

`find` searches a directory tree using criteria such as name, type,
size, owner, permissions and timestamps.

``` bash
find /var/log -name '*.log'
find /home -type f
find /etc -type d
find /var -type f -size +100M
find /home -user alice
find /shared -group developers
find /shared -perm 0644
find /tmp -mmin -30
find /var/log -mtime +7
```

Useful options: - `-name`: filename pattern, case-sensitive. - `-iname`:
case-insensitive name pattern. - `-type f`: regular file. - `-type d`:
directory. - `-size`: size; `+` means greater than and `-` means less
than. - `-user` / `-group`: owner or group. - `-perm`: permissions. -
`-mtime`: modified in 24-hour periods. - `-mmin`: modified in minutes. -
`-empty`: empty files or directories.

Run an action after matching:

``` bash
find /tmp -type f -name '*.tmp' -print
find /tmp -type f -name '*.tmp' -delete
```

Preview results before destructive actions. `-exec` can run a command on
matches:

``` bash
find . -type f -name '*.log' -exec ls -lh {} \;
```

## Q64. What is `grep`?

`grep` searches text for matching patterns.

``` bash
grep 'ERROR' app.log
grep -i 'error' app.log
grep -n 'ERROR' app.log
grep -r 'TODO' ./src
grep -v 'healthcheck' access.log
grep -E 'error|failed' app.log
```

Common flags: - `-i`: ignore case. - `-n`: show line numbers. - `-r`:
search recursively. - `-v`: invert match. - `-E`: extended regular
expressions. - `-c`: count matching lines.

## Q65. What is the difference between `sed` and `awk`?

Both process text, but their strengths differ.

-   **sed** is a stream editor, commonly used for substitutions,
    deletion and simple line-oriented transformations.
-   **awk** is a field-oriented text-processing language, useful for
    selecting columns, applying conditions and calculating values.

Examples:

``` bash
sed 's/old/new/g' file.txt
sed -n '1,10p' file.txt
awk '{print $1, $3}' file.txt
awk -F: '{print $1, $3}' /etc/passwd
awk '$3 > 1000 {print $1, $3}' /etc/passwd
```

By default, awk splits input lines into fields using whitespace. `-F:`
sets colon as the field separator.

## Q66. What is the difference between `sort`, `uniq`, `cut` and `tr`?

``` bash
sort names.txt
sort -n numbers.txt
uniq sorted.txt
sort names.txt | uniq -c
cut -d: -f1 /etc/passwd
tr 'a-z' 'A-Z' < file.txt
```

-   `sort`: sorts lines.
-   `uniq`: removes or counts adjacent duplicate lines; sort first if
    duplicates may not be adjacent.
-   `cut`: extracts fields or character positions.
-   `tr`: translates or deletes characters.

## Q67. How do you compare files?

``` bash
diff file1.txt file2.txt
cmp file1.bin file2.bin
comm <(sort a.txt) <(sort b.txt)
```

`diff` shows line-based differences, `cmp` compares byte-by-byte, and
`comm` compares sorted input files in columns.

------------------------------------------------------------------------

# 9. Processes, jobs and signals

## Q68. How do you view running processes?

``` bash
ps aux
ps -ef
top
pgrep -a nginx
pstree -p
```

`ps` gives a snapshot. `top` provides an updating view. `pgrep` finds
processes by name or other criteria.

## Q69. What is the difference between PID and PPID?

-   PID: Process ID of a process.
-   PPID: Parent Process ID, identifying the process that created it.

``` bash
ps -o pid,ppid,user,stat,cmd -p 1234
```

PID values are assigned by the kernel and can be reused after a process
exits.

## Q70. What is a foreground and background process?

A foreground process is attached to the current terminal session and
normally receives terminal input. A background job runs without holding
the shell's foreground.

``` bash
sleep 100
sleep 100 &
jobs
fg %1
bg %1
```

`Ctrl+C` normally sends SIGINT to the foreground process group. `Ctrl+Z`
normally suspends the foreground job with SIGTSTP.

## Q71. What is the difference between `kill`, `killall` and `pkill`?

-   `kill PID`: sends a signal to a process ID.
-   `pkill pattern`: selects processes by attributes such as name and
    sends a signal.
-   `killall name`: sends a signal to processes matching a command name
    on systems that provide this utility.

``` bash
kill 1234
kill -TERM 1234
pkill -TERM nginx
```

Check the target before sending signals. The name `kill` is about
sending signals, not necessarily terminating a process.

## Q72. What are common Linux signals?

-   `SIGTERM` (15): requests graceful termination; a process can handle
    or ignore it.
-   `SIGKILL` (9): forcefully terminates; cannot be caught or ignored.
-   `SIGINT` (2): interactive interrupt, commonly Ctrl+C.
-   `SIGHUP` (1): historically terminal hangup; some daemons use it to
    reload configuration.
-   `SIGSTOP` (19 on many architectures): stop a process; cannot be
    caught or ignored.
-   `SIGCONT` (18 on many architectures): continue a stopped process.

Try graceful termination first:

``` bash
kill -TERM 1234
```

Use SIGKILL only when necessary because the process cannot clean up.

## Q73. What is a zombie process?

A zombie is a process that has exited but whose parent has not yet
collected its exit status using a wait operation. It no longer runs
normally, but its process table entry remains.

Use:

``` bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
```

Usually the fix is to investigate the parent process so it reaps its
children. Killing a zombie itself does not solve the underlying issue
because it has already exited.

## Q74. What is an orphan process?

An orphan is a process whose parent exits while the child is still
running. It is adopted by a designated reaper process, commonly PID 1 or
a subreaper, which can later collect its exit status.

## Q75. What is `nohup`?

`nohup` runs a command so it ignores SIGHUP, commonly allowing it to
continue after the terminal closes.

``` bash
nohup ./script.sh >script.log 2>&1 &
```

It does not provide full process supervision. For long-running
production services, use systemd or an appropriate process supervisor.

------------------------------------------------------------------------

# 10. Services, boot and systemd

## Q76. What is systemd?

systemd is a system and service manager used by many Linux
distributions. It commonly runs as PID 1 and manages services, mounts,
sockets, timers and other units.

## Q77. What is the difference between `systemctl start`, `stop`, `restart`, `reload` and `enable`?

``` bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl enable --now nginx
```

-   `start`: start now.
-   `stop`: stop now.
-   `restart`: stop and start again.
-   `reload`: ask the service to reload configuration without a full
    restart, if supported.
-   `enable`: configure it to start automatically according to its unit
    configuration.
-   `enable --now`: enable and start now.

`enable` does not necessarily start a service immediately. `disable`
does not necessarily stop a currently running service.

## Q78. How do you check service status and logs?

``` bash
systemctl status nginx
journalctl -u nginx
journalctl -u nginx -f
journalctl -u nginx --since '1 hour ago'
```

Check service status, recent logs, configuration and dependencies when
troubleshooting.

## Q79. What is the Linux boot process?

A simplified modern Linux boot sequence is:

1.  Firmware (BIOS/UEFI) initializes hardware and selects a boot device.
2.  Bootloader (often GRUB) loads the kernel and possibly an initramfs.
3.  Kernel initializes hardware, memory and core subsystems.
4.  Initramfs helps locate and mount the real root filesystem.
5.  The kernel starts the init system, commonly systemd as PID 1.
6.  systemd starts units and services according to dependencies and
    targets.
7.  Login services become available.

Exact details vary by system and boot configuration.

## Q80. What are systemd targets?

Targets group units into a desired system state, similar in broad
purpose to traditional runlevels.

``` bash
systemctl get-default
systemctl list-units --type=target
sudo systemctl set-default multi-user.target
```

Common targets include `multi-user.target` for a non-graphical
multi-user system and `graphical.target` for a graphical environment.

------------------------------------------------------------------------

# 11. Networking

## Q81. How do you check IP addresses and network interfaces?

``` bash
ip addr
ip link
ip route
hostname -I
```

`ip` is the modern tool for inspecting and managing interfaces,
addresses and routes. `ifconfig` is older and may not be installed.

## Q82. How do you test network connectivity?

``` bash
ping -c 4 8.8.8.8
curl -I https://example.com
getent hosts example.com
ip route
```

-   `ping` tests ICMP reachability where allowed.
-   `curl` tests an application-layer request.
-   `getent hosts` checks name resolution through the system's
    configured NSS sources.
-   `ip route` shows routing decisions and routes.

A failed ping does not always mean a host is down; ICMP may be blocked.

## Q83. What is DNS?

DNS translates domain names, such as `example.com`, into records
including IP addresses. Linux resolver behavior may be configured
through `/etc/resolv.conf` and system services such as
`systemd-resolved`.

``` bash
getent hosts example.com
resolvectl status
```

`dig` and `nslookup` are also useful if installed.

## Q84. How do you check listening ports and network connections?

``` bash
ss -tulpen
ss -tan
sudo lsof -i -P -n
```

-   `-t`: TCP.
-   `-u`: UDP.
-   `-l`: listening sockets.
-   `-p`: process information, where permitted.
-   `-e`: extended information.
-   `-n`: numeric addresses and ports.

A listening socket indicates a process is waiting for connections on an
address/port; it does not prove that a remote client can reach it
through routing and firewalls.

## Q85. What is SSH?

SSH (Secure Shell) provides encrypted remote login and command
execution.

``` bash
ssh user@server-ip
ssh -i ~/.ssh/id_ed25519 user@server-ip
```

SSH commonly uses public/private key authentication. The private key
must be protected; the public key is placed in the remote account's
`~/.ssh/authorized_keys`.

## Q86. What are common SSH permission requirements?

Typical secure permissions are:

``` bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
```

The exact requirements can depend on server configuration and ownership.
Never share private keys. Use `ssh -v user@host` to troubleshoot
client-side connection and authentication details.

## Q87. What is the difference between TCP and UDP?

-   TCP is connection-oriented and provides ordered, reliable
    byte-stream delivery with retransmission.
-   UDP is connectionless and provides datagrams without built-in
    delivery or ordering guarantees.

TCP is common for SSH and HTTP(S). UDP is common for DNS queries,
streaming, voice and other latency-sensitive protocols, although real
applications may use either.

------------------------------------------------------------------------

# 12. Logs, monitoring and performance

## Q88. Where are Linux logs stored?

Traditional text logs are often under `/var/log`, for example:

-   `/var/log/syslog` on many Ubuntu systems.
-   `/var/log/auth.log` on many Ubuntu systems.
-   `/var/log/messages` on many RHEL-based systems.
-   Application-specific log files.

Systems using systemd may also store logs in the journal, queried with
`journalctl`. Exact paths and retention depend on distribution and
configuration.

## Q89. What is `journalctl`?

`journalctl` reads the systemd journal.

``` bash
journalctl
journalctl -b
journalctl -u ssh
journalctl -f
journalctl --since today
journalctl -p err
```

-   `-b`: current boot.
-   `-u`: filter by unit.
-   `-f`: follow new entries.
-   `--since`: time filter.
-   `-p`: priority filter.

## Q90. How do you check CPU and memory usage?

``` bash
top
free -h
uptime
vmstat 1
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

`free -h` shows memory and swap. On Linux, "available" memory is
generally more useful than treating all cache as unavailable.

## Q91. How do you check disk usage and inodes?

``` bash
df -h
df -i
du -sh /var/*
```

A filesystem can run out of inodes even when it still has free bytes.
`df -i` shows inode usage. Many small files can exhaust inodes.

## Q92. What is load average?

Load average represents the average number of tasks that are runnable or
in uninterruptible sleep over 1, 5 and 15 minutes. It is not simply CPU
percentage.

``` bash
uptime
```

Interpret it relative to the number of CPU cores and the workload. A
high load average can be caused by CPU contention or tasks waiting on
I/O.

## Q93. What is `dmesg`?

`dmesg` displays kernel ring-buffer messages, which can include
hardware, driver, device and kernel events.

``` bash
dmesg -T | tail -n 50
```

Access may be restricted. For boot and service logs, `journalctl -k` and
`journalctl -b` are also useful.

------------------------------------------------------------------------

# 13. Package management

## Q94. What is package management?

A package manager installs, updates, verifies and removes software while
tracking dependencies and package metadata.

On Ubuntu/Debian:

``` bash
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt remove nginx
sudo apt purge nginx
```

-   `apt update` refreshes package index information; it does not
    upgrade installed packages.
-   `apt upgrade` upgrades installed packages.
-   `apt install` installs a package.
-   `remove` removes package binaries but usually leaves configuration
    files.
-   `purge` also removes package-managed configuration files.

## Q95. What are `apt` and `dpkg`?

-   `apt` is a higher-level package manager that works with repositories
    and resolves dependencies.
-   `dpkg` is a lower-level Debian package tool that installs and
    manages `.deb` packages.

``` bash
apt show nginx
dpkg -l
dpkg -L nginx
sudo dpkg -i package.deb
sudo apt --fix-broken install
```

On RPM-based distributions, common tools include `dnf` and `rpm`.

------------------------------------------------------------------------

# 14. Shell scripting and scheduling

## Q96. What is a shell script?

A shell script is a text file containing commands interpreted by a
shell.

Example:

``` bash
#!/usr/bin/env bash
set -u

name="${1:-Linux}"
echo "Hello, ${name}"
```

Run it:

``` bash
chmod +x hello.sh
./hello.sh
```

The shebang (`#!`) identifies the interpreter. `set -u` treats unset
variables as errors; scripts should still validate input and handle
command failures deliberately.

## Q97. What are variables and environment variables?

A shell variable is available in the current shell. An environment
variable is exported so child processes can inherit it.

``` bash
name="Laiba"
export APP_ENV=development
echo "$name"
echo "$APP_ENV"
```

Use quotes around variable expansions in most cases to avoid unintended
word splitting and glob expansion.

## Q98. What are `cron` and `crontab`?

Cron runs scheduled commands. A user crontab can be edited with:

``` bash
crontab -e
crontab -l
```

A common five-field schedule is:

``` text
minute hour day-of-month month day-of-week command
```

Example---run a script at 2:30 AM every day:

``` text
30 2 * * * /home/alice/backup.sh
```

Use absolute paths and redirect output or log it. The cron environment
is usually smaller than an interactive shell environment.

## Q99. What is the difference between cron and systemd timers?

Both schedule tasks. Cron uses crontab-style schedules and is widely
portable. systemd timers are systemd units and can integrate with
service dependencies, journal logging and systemd scheduling features.
The best choice depends on the system and operational requirements.

------------------------------------------------------------------------

# 15. Advanced Linux internals

## Q100. What are Linux namespaces?

Namespaces isolate selected views of system resources so processes can
see different environments. They are a key building block of containers.

Common namespace types include:

-   **PID:** Process ID visibility.
-   **Network:** Network interfaces, routes, firewall rules and sockets.
-   **Mount:** Mount points and filesystem view.
-   **UTS:** Hostname and domain name.
-   **IPC:** Inter-process communication resources.
-   **User:** User and group ID mappings and privilege boundaries.
-   **Cgroup:** Cgroup view and membership isolation.

Namespaces provide isolation, but they do not by themselves provide a
complete security boundary. Container security also depends on
capabilities, seccomp, LSM policies, filesystem restrictions and
configuration.

## Q101. What are Linux cgroups?

Control groups (cgroups) organize processes and limit, account for or
prioritize resource use.

They can manage resources such as: - CPU time. - Memory. - I/O. -
Process counts.

Most modern distributions use cgroups v2, though the exact setup varies.

Useful inspection commands:

``` bash
mount | grep cgroup
systemd-cgtop
cat /proc/self/cgroup
```

Systemd can manage resource controls for services and scopes.

## Q102. How do namespaces and cgroups work together?

Namespaces control what a process can see; cgroups control or account
for how much resource a group of processes can use.

For example, a container can have: - A PID namespace so it sees its own
process tree. - A network namespace with its own network interfaces. - A
mount namespace with its own filesystem view. - Cgroup limits for CPU
and memory.

Together they provide important container building blocks. A container
is not a virtual machine: containers share the host kernel.

## Q103. What is a container?

A container is an isolated application environment built using kernel
features such as namespaces and cgroups, plus filesystem and security
mechanisms. Containers package an application and its dependencies while
sharing the host kernel.

A container image is a template used to create containers. A running
container is an instance of an image with runtime configuration and a
writable layer.

## Q104. What is the difference between a container and a virtual machine?

  -----------------------------------------------------------------------
  Container                           Virtual machine
  ----------------------------------- -----------------------------------
  Shares the host kernel              Runs a guest OS kernel

  Usually lighter-weight              Usually needs more resources

  Isolation uses OS/kernel mechanisms Isolation uses a hypervisor and
                                      virtual hardware

  Starts quickly in many workloads    Often has a longer boot process

  Cannot normally run a different     Can run a different guest kernel
  kernel from the host                
  -----------------------------------------------------------------------

Both provide isolation, but their threat models and operational
characteristics differ.

## Q105. What is `ulimit`?

`ulimit` displays or changes resource limits for the current shell and
its child processes.

``` bash
ulimit -a
ulimit -n
```

`-n` relates to the maximum number of open file descriptors. Persistent
service limits may be configured through systemd unit settings or
system-wide limits configuration, depending on the distribution.

## Q106. What is `sysctl`?

`sysctl` reads or changes kernel parameters exposed through `/proc/sys`.

``` bash
sysctl -a
sysctl net.ipv4.ip_forward
```

A temporary change can be made with `sysctl -w`, while persistent
configuration is commonly placed in `/etc/sysctl.conf` or
`/etc/sysctl.d/*.conf`.

Do not change kernel parameters without understanding the impact.

## Q107. What is the difference between hard links and symbolic links?

-   A **hard link** is another directory entry referring to the same
    inode. It generally cannot cross filesystem boundaries and normally
    cannot be created for directories by ordinary users.
-   A **symbolic link** is a separate file containing a path reference.
    It can cross filesystems and can point to directories or nonexistent
    paths.

``` bash
ln original.txt hardlink.txt
ln -s /path/to/original.txt symlink.txt
ls -li
```

Removing one hard link does not remove the data while another link
remains and the file is still open. A symlink can become dangling if its
target is removed.

## Q108. What is an inode?

An inode stores filesystem metadata about a file, such as ownership,
permissions, timestamps and pointers or references to data blocks. The
filename is stored in a directory entry that maps a name to an inode.

``` bash
ls -i file.txt
stat file.txt
```

Hard links refer to the same inode. A file's content is not stored in
its filename.

## Q109. What is the difference between a hard link and copying a file?

A copy creates a separate file with its own inode and independent
contents. A hard link creates another name for the same underlying file
object (inode), so changes through either name affect the same data.

## Q110. What is the Linux OOM killer?

The Out-Of-Memory (OOM) mechanism can select and terminate processes
when the system cannot satisfy memory demands under relevant conditions.
The kernel records OOM events in kernel logs.

``` bash
journalctl -k | grep -i -E 'oom|out of memory|killed process'
dmesg -T | grep -i oom
```

Investigate memory use, container limits, application leaks and workload
sizing rather than treating a process kill as the root cause.

------------------------------------------------------------------------

# 16. Linux troubleshooting scenarios

## Q111. A Linux server is slow. What would you check?

Use a structured approach:

``` bash
uptime
top
free -h
vmstat 1
df -h
df -i
iostat -xz 1
```

1.  Check load average and CPU usage.
2.  Check available memory and swap activity.
3.  Check disk capacity and inode usage.
4.  Check disk I/O latency and utilization if `iostat` is available.
5.  Identify resource-heavy processes.
6.  Review relevant application and system logs.
7.  Compare with recent deployments or configuration changes.

Do not assume high load means CPU is the only problem; I/O waits can
contribute.

## Q112. A filesystem is 100% full. What do you do?

``` bash
df -h
df -i
sudo du -xhd1 / 2>/dev/null | sort -h
sudo lsof +L1
```

1.  Identify the affected mount point.
2.  Determine whether bytes or inodes are exhausted.
3.  Find large directories and files on that filesystem.
4.  Check for deleted files still held open by processes.
5.  Review logs, caches, temporary files and application data.
6.  Clean only known-safe files or expand storage through the approved
    process.
7.  Recheck usage and investigate why it happened.

Do not blindly delete files under `/var`, database directories or
application data directories.

## Q113. A service is not starting. How do you troubleshoot it?

``` bash
systemctl status service-name
journalctl -u service-name -n 100 --no-pager
systemctl cat service-name
```

Then check: - Configuration syntax. - File ownership and permissions. -
Required environment variables and secrets. - Port conflicts using
`ss -tulpen`. - Disk and memory availability. - Dependencies and
referenced paths. - Recent changes.

Fix the underlying error, then restart and verify the service.

## Q114. A user gets "Permission denied". What do you check?

``` bash
id username
namei -l /path/to/file
ls -l /path/to/file
getfacl /path/to/file
```

Check: - File owner and group. - User's primary and supplementary
groups. - Permissions on the file. - Execute/search permissions on every
parent directory. - ACL entries and ACL mask. - SELinux/AppArmor denials
if applicable. - Whether the filesystem is mounted read-only.

Avoid immediately applying `chmod 777`; it often creates a security
problem instead of fixing the actual cause.

## Q115. A server cannot access a website. How do you troubleshoot?

1.  Check interface and IP: `ip addr`.
2.  Check route: `ip route`.
3.  Test IP reachability where appropriate: `ping -c 4 1.1.1.1`.
4.  Check DNS: `getent hosts example.com`.
5.  Test HTTP/TLS: `curl -Iv https://example.com`.
6.  Check proxy, firewall, security group and routing rules.
7.  Inspect application and resolver logs.

Separate DNS failure, network routing failure, TCP connection failure,
TLS failure and HTTP application errors.

## Q116. An application says "address already in use". What do you do?

Find the process listening on the port:

``` bash
sudo ss -ltnp
sudo lsof -i :8080
```

Confirm whether the existing listener is expected. Check service
configuration and deployment state. Do not kill an unknown process
without identifying its owner and purpose.

## Q117. SSH connection is failing. What do you check?

On the client:

``` bash
ssh -v user@server
```

On the server or via console access:

``` bash
systemctl status ssh
sudo journalctl -u ssh
sudo ss -tlnp | grep ':22'
```

Also check: - Correct hostname/IP and port. - Network path, firewall and
cloud security rules. - SSH server configuration. - User account and
login shell. - Public key placement and permissions. - Server
authentication logs.

Never share private keys while troubleshooting.

## Q118. A process is consuming too much CPU or memory. What do you do?

``` bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
top
```

Identify the process and its owner, inspect logs and workload, and
determine whether the behavior is expected. If action is required, use
the service manager or send a graceful signal. Avoid killing processes
before understanding their role.

------------------------------------------------------------------------

# 17. Linux in DevOps, Docker and Kubernetes

## Q119. Why should a DevOps engineer understand Linux?

DevOps tools commonly run on Linux hosts, containers or Linux-based
cloud instances. Linux knowledge is needed to troubleshoot deployments,
permissions, networking, processes, logs, storage, resource limits and
automation.

## Q120. How does Docker use Linux features?

Docker relies on Linux kernel features including: - Namespaces for
isolation. - Cgroups for resource control. - Layered filesystems for
image/container storage. - Capabilities and security controls for
privilege restriction. - Networking features for container connectivity.

The Docker daemon and runtime create and manage container environments.

## Q121. Why do containers sometimes run as root, and why is that risky?

A process running as UID 0 inside a container is root in that
container's user namespace context. Depending on configuration and
isolation, it may still have meaningful access to host resources.
Privileged containers, mounted host paths and excessive capabilities
increase risk.

Prefer non-root container users, minimal capabilities, read-only
filesystems where practical, and avoid privileged mode unless genuinely
required.

## Q122. How do Linux permissions affect Docker volumes?

A container process accesses mounted files using numeric UID/GID
identities and the host filesystem's permission rules, subject to user
namespace mapping and other security controls. A mismatch can cause
`Permission denied`.

Check IDs and ownership on both sides:

``` bash
id
ls -ln /host/path
```

Do not solve every volume issue with world-writable permissions. Align
user IDs, group ownership and the required access.

## Q123. How are Linux resource controls relevant to Kubernetes?

Kubernetes configures resource requests and limits for containers. On
Linux nodes, the container runtime and kernel cgroups enforce resource
controls. Namespaces provide isolation for process, network and mount
views.

A memory limit can lead to a container being OOM-killed when it exceeds
its allowed memory. CPU limits can throttle CPU usage. Troubleshoot with
Kubernetes events, pod status, container logs and node-level metrics.

## Q124. What is the difference between a Linux host and a container's environment?

A container can have its own process, network and mount namespaces, so
commands inside it may show a different process list, hostname or
filesystem view. It still uses the host kernel unless running inside a
virtual machine or another kernel boundary.

------------------------------------------------------------------------

# 18. Quick revision command sheet

  Task                               Command
  ---------------------------------- --------------------------
  Current directory                  `pwd`
  List hidden files and details      `ls -la`
  Show directory's own permissions   `ls -ld directory`
  Show filesystem types and UUIDs    `lsblk -f`
  Show filesystem space              `df -hT`
  Show directory space               `du -sh directory`
  Show current identity              `id`
  Show user record                   `getent passwd username`
  Show groups                        `groups username`
  Change permissions                 `chmod`
  Change owner/group                 `chown`, `chgrp`
  Show ACL                           `getfacl`
  Search files                       `find`
  Search text                        `grep`
  Process text fields                `awk`
  Replace text in stream             `sed`
  View large file                    `less`
  Follow log file                    `tail -F file.log`
  View service status                `systemctl status name`
  View service logs                  `journalctl -u name`
  Show processes                     `ps aux`
  Interactive process monitor        `top`
  Show memory                        `free -h`
  Show network addresses             `ip addr`
  Show routes                        `ip route`
  Show listening sockets             `ss -tulpen`
  Test HTTP request                  `curl -I URL`
  Check scheduled user jobs          `crontab -l`
  Check kernel messages              `dmesg -T`
  Check sudo permissions             `sudo -l`

------------------------------------------------------------------------

## Recommended hands-on practice lab

Use a disposable Ubuntu VM or lab machine. Do not practise destructive
commands on your main system.

1.  Create two users and a shared group.
2.  Create a shared directory and configure group ownership and SGID.
3.  Configure a Sticky Bit directory and test deletion behavior using
    two unprivileged users.
4.  Create a service-style account with `/usr/sbin/nologin`.
5.  Grant one user a narrowly scoped sudo permission and verify it with
    `sudo -l`.
6.  Create an ACL for a named user and inspect it with `getfacl`.
7.  Find files by size, owner, permissions and modification time.
8.  Create a small systemd service and inspect its journal logs.
9.  Monitor a test log with `tail -F`.
10. Inspect namespaces and cgroup membership using `/proc` and systemd
    tools.

## GitHub repository suggestion

Suggested repository name: `linux-interview-preparation`

Suggested layout:

``` text
linux-interview-preparation/
├── README.md
├── LINUX_INTERVIEW_GUIDE.md
└── labs/
    └── README.md
```

Keep the complete study guide in `LINUX_INTERVIEW_GUIDE.md`. Use
`README.md` as the short landing page with the purpose, contents,
learning order and a link to the guide.

**Git commands:**

``` bash
mkdir linux-interview-preparation
cd linux-interview-preparation

# Put LINUX_INTERVIEW_GUIDE.md and README.md here

git init
git add README.md LINUX_INTERVIEW_GUIDE.md
git commit -m "Add comprehensive Linux interview preparation guide"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/linux-interview-preparation.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username and create the empty
repository on GitHub first.

## Study method

For every topic, make sure you can do four things:

1.  Define the concept in your own words.
2.  Explain why it exists and where it is used.
3.  Demonstrate the relevant command and interpret its output.
4.  Troubleshoot a realistic problem involving it.

**Important:** This is a broad junior-DevOps-to-advanced-administration
foundation, not a claim that every possible Linux interview question is
covered. Add new questions as you encounter them, keeping the same
structure and testing commands in a lab.
