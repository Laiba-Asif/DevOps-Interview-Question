# Advanced Linux System Administration — Questions, Explanations and Real-World Examples

A practical study guide for junior DevOps and Linux administration interviews.

> **How to use this guide:** Read the explanation, understand the example, then try the commands in a Linux VM or disposable lab. Some commands require `sudo`. Do not experiment with permissions, users, sudoers or security settings on a production machine.

---

## 1. What is the Sticky Bit, how does it work, and when should it be used?

The **Sticky Bit** is a special permission mainly used on shared directories. When it is set on a directory, users can create files there, but normally only the file's owner, the directory's owner, or root can delete or rename those files.

Without the Sticky Bit, a user with write and execute permission on a shared directory may be able to delete another user's files.

```bash
ls -ld /tmp
sudo chmod +t shared-directory
ls -ld shared-directory
sudo chmod 1777 shared-directory
```

The permission display ends in `t` or `T`. `t` means the Sticky Bit and other-execute are set; `T` means the Sticky Bit is set but other-execute is not.

**Real-world example:** `/tmp` is shared by many users and applications. Users can create temporary files there, but should not normally delete other users' files. That is why `/tmp` commonly has mode `1777` (`drwxrwxrwt`).

**Remember:** Sticky Bit on a directory controls deletion/renaming of entries; it does not make the file itself immutable.

---

## 2. What is the difference between vi and vim, and when should each be used?

`vi` is the traditional Unix text editor interface. `vim` means **Vi IMproved** and adds features such as syntax highlighting, multiple undo levels, search improvements, split windows, plugins and extensive configuration.

On many Linux systems, `vi` may launch Vim, a compatibility build, or another vi-compatible editor. Check what is installed.

```bash
vi --version
vim --version
command -v vi
command -v vim
```

Use `vi` when it is the editor available on a minimal server. Use `vim` when installed and you want its additional features. Basic navigation and editing are very similar.

**Real-world example:** You SSH into a minimal cloud VM to change an Nginx configuration. If only `vi` is installed, you can still edit the file. On your development machine, Vim may provide syntax highlighting and easier navigation through a large configuration.

| Command | Purpose |
|---|---|
| `i` | Enter insert mode |
| `Esc` | Return to normal mode |
| `:w` | Save |
| `:q` | Quit |
| `:wq` or `ZZ` | Save and quit |
| `:q!` | Quit without saving |
| `/text` | Search forward |
| `dd` | Delete current line |
| `yy` | Copy current line |
| `p` | Paste |
| `u` | Undo |

---

## 3. How does Linux user ID (UID) numbering work? Why does the root user have UID 0, where do system users start, and from which UID do normal users start?

A **UID (User Identifier)** is a numeric identity the Linux kernel uses to identify a user. Usernames are convenient labels; the UID is the underlying numeric identity used for ownership and permission checks.

- **UID 0** is the root identity and has special administrative privileges.
- **System/service UIDs** are allocated from a system-defined range.
- **Regular human-user UIDs** are allocated from a regular-user range.

The exact range is distribution- and configuration-dependent. Common defaults include:
- Debian/Ubuntu: system accounts often use UIDs below `1000`; regular users commonly start at `1000`.
- RHEL-family systems: ranges are configured in files such as `/etc/login.defs`; defaults may differ by release and configuration.

Do not assume every UID below 1000 is a service account or every UID above 1000 is a human. Inspect the account and its purpose.

```bash
id
id username
getent passwd
grep -E '^(UID_MIN|UID_MAX|SYS_UID_MIN|SYS_UID_MAX)' /etc/login.defs
```

**Real-world example:** A file shows owner UID `1001`. Linux uses that numeric ID to check ownership, even if the corresponding username is not currently present in `/etc/passwd`. This can happen when a disk is moved between systems or an account is removed while files remain.

**Why is root UID 0?** Linux and Unix permission mechanisms treat UID 0 as the superuser identity. The username `root` is conventional; the numeric UID is what matters to the kernel.

---

## 4. What are the different types of Linux users (root, system, service, and normal users), and what are their purposes?

Linux accounts represent people or software processes.

- **Root user:** The superuser account, conventionally named `root` and assigned UID 0. It can administer the system, change protected files and manage users and services.
- **System users:** Accounts created for operating-system components or background services. They usually do not represent a person. They may own files and processes belonging to a system component.
- **Service users:** Accounts dedicated to running an application or daemon, such as a web server, database or monitoring agent. A service user limits the damage if that service is compromised. A service user is generally a type of system account.
- **Normal users:** Accounts intended for people who log in and perform day-to-day work. They usually have a home directory and an interactive shell.

**Real-world example:** An Nginx process should not normally run as root for all of its work. It can run worker processes as a restricted account such as `www-data` on Ubuntu/Debian. An administrator logs in with a personal account and uses `sudo` for approved administrative tasks.

```bash
getent passwd
id www-data
ps -eo user,uid,pid,comm
```

---

## 5. What is UUID in Linux, where is it used, and how is it different from UID and GID?

**UUID** means Universally Unique Identifier. In Linux administration, it often refers to a unique identifier assigned to a filesystem or storage device. It is not the same as a user or group ID.

- **UID:** identifies a user.
- **GID:** identifies a group.
- **UUID:** identifies an object such as a filesystem, commonly used to identify storage consistently.

A filesystem UUID can be used in `/etc/fstab` to mount a filesystem. Device names such as `/dev/sdb1` can change depending on detection order; a UUID is generally more stable.

```bash
lsblk -f
sudo blkid
```

Example `/etc/fstab` entry (illustrative only; do not copy an unknown UUID):

```fstab
UUID=1111-2222-3333-4444  /data  ext4  defaults  0  2
```

**Real-world example:** A server has an operating-system disk and a separate data disk. After a reboot, the data disk may appear under a different `/dev/sdX` name. Mounting by filesystem UUID helps ensure the intended filesystem is mounted at `/data`.

---

## 6. Where does Linux store user passwords, system passwords, and authentication information? What are the purposes of /etc/passwd, /etc/shadow, /etc/group, and /etc/gshadow?

Linux uses several account databases. These files are commonly used by local account-management tools, although systems may also use LDAP, Active Directory or other identity providers through NSS/PAM.

- **`/etc/passwd`:** Contains account records such as username, UID, primary GID, comment, home directory and login shell. It is normally readable by all users. The password field usually contains `x`, meaning the password hash is stored in `/etc/shadow`.
- **`/etc/shadow`:** Stores password hashes and password-aging information. It is restricted because password hashes must not be readable by ordinary users.
- **`/etc/group`:** Contains group names, GIDs and supplementary group membership lists.
- **`/etc/gshadow`:** Stores protected group administration information, including group password fields and group administrators/members on systems that use it. It is normally restricted.

```bash
getent passwd username
getent group groupname
sudo getent shadow username
sudo getent gshadow groupname
ls -l /etc/passwd /etc/shadow /etc/group /etc/gshadow
```

Avoid displaying or sharing actual `/etc/shadow` contents. Never send password hashes to other people or paste them into public tickets.

**Real-world example:** When a user logs in with a local password, the authentication system verifies the supplied password against the stored password hash and account policy. The plain-text password should not be stored in `/etc/passwd` or `/etc/shadow`.

**Clarification:** Linux does not normally store plain-text passwords in these files. Password hashes and account metadata are stored, and PAM/NSS determine how authentication and account lookup are performed.

---

## 7. What is the difference between system users and normal users?

A **system user** is generally created for an OS component or service. A **normal user** is generally created for a person who needs to log in and work interactively.

| Feature | System user | Normal user |
|---|---|---|
| Main purpose | Run a service or system component | Human login |
| UID range | Usually configured system range | Usually regular-user range |
| Home directory | May have a service-specific or minimal home | Usually `/home/username` |
| Login shell | Often `/usr/sbin/nologin` or `/bin/false` | Usually `/bin/bash` or another interactive shell |
| Sudo access | Usually not granted | Only if explicitly authorised |

These are conventions, not absolute rules. A system account can have a home directory, and a normal user can be configured with a non-login shell.

**Real-world example:** A monitoring agent runs under a dedicated account so it does not need to run as root. An administrator logs in using a personal account and receives only the sudo permissions required for their work.

```bash
getent passwd nginx
id nginx
```

---

## 8. What is the difference between useradd and adduser?

Both commands create user accounts, but their behaviour and availability differ by distribution.

- **`useradd`:** A low-level account-creation utility. It is available on many Linux distributions and is commonly used in scripts. You often specify options explicitly.
- **`adduser`:** Usually a friendlier helper script on Debian/Ubuntu. It may prompt for details and create a home directory with appropriate defaults. On other distributions, availability and behaviour may differ.

```bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
```

On Debian/Ubuntu, an interactive alternative is:

```bash
sudo adduser bob
```

| Option | Meaning |
|---|---|
| `-m` | Create the home directory |
| `-s` | Set the login shell |
| `-u` | Specify UID |
| `-g` | Set primary group |
| `-G` | Set supplementary groups |
| `-r` | Create a system account |
| `-d` | Set home directory path |

**Real-world example:** An administrator creates a human account interactively with `adduser`. An automation script creates a service account with `useradd -r` and explicitly sets its shell and home-directory behaviour.

Check `man useradd` and `man adduser` on the actual distribution because defaults vary.

---

## 9. How do Linux login shells work? Where are shells configured, which shells are available, and when should we create users with /bin/bash, /bin/sh, /sbin/nologin, or /bin/false? Why do service accounts often have no interactive login shell, and where are such accounts used?

A **shell** is a program that provides an interface for running commands. An interactive login shell is started when a user logs in through a supported login method.

The user's configured login shell is usually the final field in their `/etc/passwd` account entry. The list of recognised shells is commonly maintained in `/etc/shells`.

- **`/bin/bash`:** Bash, a feature-rich interactive shell and scripting environment.
- **`/bin/sh`:** POSIX-style shell interface. On many systems it is linked to or implemented by a shell such as `dash` or Bash in POSIX mode.
- **`/usr/sbin/nologin` or `/sbin/nologin`:** Refuses interactive login and displays a message where supported.
- **`/bin/false`:** Exits immediately with a failure status; it is sometimes used to prevent shell access.

Paths can vary. Check what exists:

```bash
cat /etc/shells
command -v bash sh
ls -l /usr/sbin/nologin /sbin/nologin /bin/false 2>/dev/null
getent passwd username
```

The shell is recorded in the final field of the account entry in `/etc/passwd`. Change it with:

```bash
sudo usermod -s /bin/bash username
```

Use Bash for a human user who needs an interactive terminal; `/bin/sh` for POSIX-style shell use; `nologin` for a service account that should not allow interactive login; and `false` when shell execution should immediately fail.

**Why do service accounts often have no interactive shell?** A web server, database or monitoring agent normally needs to run its service process, not provide a person with a command prompt. Disabling interactive login reduces ways an attacker could use the account if credentials or permissions are compromised.

**Real-world example:** The `www-data` account may own or run web-server processes. It should not normally be used by a person to log in interactively. An administrator uses their own account and `sudo` for maintenance.

A non-login shell is one layer of protection, not a complete security boundary. File permissions, service configuration, capabilities, SELinux/AppArmor and other controls still matter.

---

## 10. Where are Linux administrative commands and executable files located? What are /bin, /sbin, /usr/bin, /usr/sbin, and $PATH?

Linux stores executable programs in directories. Historically, the names distinguished general user commands from system-administration commands.

- `/bin`: essential user commands.
- `/sbin`: essential system-administration commands.
- `/usr/bin`: many user commands and applications.
- `/usr/sbin`: many system-administration utilities.

On modern merged-`/usr` distributions, `/bin` may be a symbolic link to `/usr/bin`, and `/sbin` may link to `/usr/sbin`. The historical distinction is still useful, but exact layouts vary.

`PATH` is an environment variable containing a colon-separated list of directories. When you type a command without specifying its full path, the shell searches these directories in order.

```bash
echo "$PATH"
command -v ls
which ls
type ls
```

**Real-world example:** You type `docker` and the shell finds it in a directory listed in `$PATH`. If a tool is installed in `/opt/custom/bin` but that directory is not in PATH, the shell may report `command not found`. You can run it by full path or add the directory to PATH.

**Security note:** Avoid putting writable or untrusted directories early in PATH, especially for privileged scripts.

---

## 11. What is sudo, and what are the different ways to grant sudo privileges to users and groups? How can we provide full administrative access, specific command permissions, temporary privileges, and restricted sudo access? How do /etc/sudoers, /etc/sudoers.d/, visudo, and group-based sudo permissions work?

`sudo` allows an authorised user to run a command as another user, usually root, according to policy. It provides controlled privilege elevation and can log use.

- **`/etc/sudoers`:** Main sudo policy file.
- **`/etc/sudoers.d/`:** Directory for additional policy files, when included by the main configuration.
- **`visudo`:** Safely edits and validates sudo policy syntax before saving.
- Groups such as `sudo` (common on Debian/Ubuntu) or `wheel` (common on RHEL-family systems) may be configured to grant sudo access.

Never edit sudoers with a normal editor unless you have a safe recovery path. Use `visudo`.

### Full administrative access

On Ubuntu/Debian, an authorised administrator may add a user to the `sudo` group:

```bash
sudo usermod -aG sudo alice
```

On many RHEL-family systems, the administrative group is `wheel`:

```bash
sudo usermod -aG wheel alice
```

The actual policy must permit the group in sudoers. Group membership alone does not guarantee sudo access.

### Specific command permissions

A sudoers rule can allow a user or group to run only selected commands as root. Use exact executable paths and carefully considered arguments.

Illustrative rule (validate and adapt on the target system):

```sudoers
%webops ALL=(root) /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
```

Command argument matching and aliases have important security details; allowing a command is not automatically safe for every argument.

### Temporary privilege

A user can run a single approved command with sudo:

```bash
sudo systemctl restart nginx
```

This does not mean the user's account permanently becomes root. Sudo may cache authentication for a configured period, depending on policy.

### Inspect and edit sudo permissions

```bash
sudo -l
groups
id
sudo visudo
sudo visudo -f /etc/sudoers.d/webops
```

Sudoers drop-in files commonly need restrictive ownership and permissions, often root-owned and mode `0440`. Follow the distribution's policy and validation rules.

**Real-world example:** A support engineer needs to restart and check Nginx but should not be able to install packages, change users or edit every system file. A carefully written sudoers rule can grant only the approved service commands.

**Best practice:** Grant least privilege. Full sudo access is effectively administrative/root access, so reserve it for trusted administrators.

---

## 12. What is the difference between su, su -, sudo -i, sudo -s, and sudo -u? What are the different ways to switch between users?

These commands change the effective user or start a shell with another user's identity, but their environment handling and authentication differ.

- **`su username`:** Switches to another user. Without `-`, it generally preserves much of the current environment and does not perform a full login-shell setup. By default, it normally asks for the target user's password, subject to configuration.
- **`su - username`:** Starts a login shell for the target user and loads a login-style environment, including that user's home directory and startup files.
- **`sudo -i`:** Starts a login shell as the target user (root by default), using sudo authorisation.
- **`sudo -s`:** Starts a shell as the target user (root by default), but generally keeps more of the caller's environment than `sudo -i`.
- **`sudo -u username command`:** Runs a specific command as another user without necessarily opening a shell.

```bash
su alice
su - alice
sudo -i
sudo -s
sudo -u www-data id
sudo -u postgres psql
```

| Command | Typical use |
|---|---|
| `su alice` | Become another user, preserving more current environment |
| `su - alice` | Load Alice's login environment |
| `sudo -i` | Start a root login shell |
| `sudo -s` | Start a privileged shell |
| `sudo -u postgres command` | Run one command as a service account |

**Real-world example:** An administrator needs to run a database command as the `postgres` service account. Instead of logging in as that account, they can run `sudo -u postgres psql`.

Prefer `sudo` for auditable, controlled administrative actions. Exit privileged shells when finished.

---

## 13. What are Linux groups, why are they required, and how do primary and supplementary groups work?

A **group** is a collection of users used to manage access to files and resources. Groups let administrators grant permissions to several users without configuring each user separately.

- **Primary group:** Each user has one primary GID. New files normally use this group, subject to directory SGID behaviour and other settings.
- **Supplementary groups:** A user can belong to additional groups. These groups provide extra access permissions.

```bash
id alice
groups alice
getent group docker
sudo groupadd developers
sudo usermod -aG developers alice
sudo gpasswd -d alice developers
```

`usermod -aG group user` appends a supplementary group. `usermod -G group user` replaces the supplementary group list. Omitting `-a` can unintentionally remove existing supplementary memberships.

A user may need to log out and back in for new group membership to apply to their session.

**Real-world example:** A team needs shared access to deployment files. The administrator creates a `deployers` group, makes the directory group-owned by `deployers`, and grants group read/write/execute permissions. Team members receive access by joining the group.

---

## 14. What is the difference between sed and awk, and when should each be used?

Both are text-processing tools, but they are designed around different strengths.

- **`sed`:** A stream editor, commonly used for substitutions, deletion, insertion and simple line-oriented transformations.
- **`awk`:** A pattern-scanning and processing language, especially useful for columns/fields, conditions, calculations and formatted output.

### sed examples

```bash
sed 's/old/new/' file.txt
sed 's/old/new/g' file.txt
sed -n '2,5p' file.txt
```

### awk examples

```bash
awk '{print $1, $3}' file.txt
awk '$3 > 80 {print $1, $3}' scores.txt
awk -F: '{print $1, $3}' /etc/passwd
```

**Real-world example:** Use `sed` to update a known configuration value in a generated text file. Use `awk` to extract usernames and UIDs from `/etc/passwd`, or calculate totals from structured command output.

Avoid blindly applying in-place substitutions to production configuration. Back up files and validate the result.

---

## 15. What are the different ways to read, display, and view file contents in Linux? How do cat, less, more, head, tail, tac, nl, and read work, and when should each be used?

| Command | What it does | Typical use |
|---|---|---|
| `cat` | Writes file contents to standard output | Small files, concatenating files |
| `less` | Interactive pager with forward/backward navigation and search | Large logs and configuration files |
| `more` | Pager that traditionally moves mainly forward | Basic viewing on minimal systems |
| `head` | Shows first lines | Inspect beginning of a file |
| `tail` | Shows last lines | Inspect recent log entries |
| `tac` | Prints lines in reverse order | Read last records first |
| `nl` | Numbers lines | Refer to line numbers during review |
| `read` | Reads input into shell variable(s) | Shell scripts and interactive input |

```bash
cat /etc/hostname
less /var/log/syslog
more large-file.txt
head -n 20 app.log
tail -n 50 app.log
tac events.txt
nl -ba config.yaml
```

`read` is a shell built-in that reads a line from standard input and assigns it to a variable:

```bash
read -r -p "Enter your name: " name
echo "Hello, $name"
```

`-r` prevents backslashes from being treated as escape characters.

**Real-world example:** When an application fails, an engineer might use `tail -n 100 app.log` to inspect recent messages. For a large log, `less app.log` makes it easier to search for `ERROR` and move around without printing the entire file.

---

## 16. How can we monitor any file's contents and changes in real time? How do tail -f, tail -F, watch, journalctl, and other monitoring commands work with different types of files?

Different tools monitor different kinds of information.

### `tail -f`

Displays the end of a file and waits for new lines to be appended.

```bash
tail -f /var/log/app.log
```

It follows the file descriptor. If a log is rotated and replaced, it may continue following the old file.

### `tail -F`

Follows by filename and retries if the file is replaced or temporarily unavailable. This is often more suitable for log files that rotate.

```bash
tail -F /var/log/app.log
```

### `watch`

Repeatedly runs a command and refreshes its output at an interval. It does not follow a file's append stream; it reruns a command.

```bash
watch -n 2 'df -h'
watch -n 1 'ls -lh /var/log/app.log'
```

### `journalctl`

Reads logs from the systemd journal, rather than a normal text file.

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -f
journalctl --since "10 minutes ago"
```

### Other useful commands

```bash
less +F /var/log/app.log
dmesg -w
inotifywait -m /path/to/directory
```

`inotifywait` is provided by the `inotify-tools` package on distributions that package it. It monitors filesystem events such as file creation, modification and deletion; it is not itself a complete log viewer.

**Real-world example:** A DevOps engineer deploys a new Nginx configuration and wants to observe incoming error messages. They can run `tail -F /var/log/nginx/error.log`. To watch service-managed logs, they can use `journalctl -u nginx -f`.

**Remember:** `tail -f` follows appended content, `watch` reruns a command, and `journalctl` reads systemd journal records.

---

## 17. What is the find command, and what are its different options and use cases? How can we search by name, type, size, owner, group, permissions, timestamps, and other attributes?

`find` recursively searches directory trees and evaluates tests against each filesystem entry. It can print results or perform actions on matching entries.

```bash
find STARTING_PATH EXPRESSION
```

### Search by name

```bash
find /etc -name "*.conf"
find /var/log -iname "*nginx*"
```

`-name` is case-sensitive; `-iname` is case-insensitive.

### Search by type

```bash
find /path -type f   # regular files
find /path -type d   # directories
find /path -type l   # symbolic links
```

### Search by size

```bash
find /var/log -type f -size +100M
find /tmp -type f -size -1M
```

Common suffixes include `k`, `M` and `G`. `+` means greater than and `-` means less than.

### Search by owner and group

```bash
find /home -user alice
find /shared -group developers
```

### Search by permissions

```bash
find /shared -type f -perm 0644
find /path -type f -perm -002
find /path -type f -perm /4000
```

- `-perm 0644`: exact permission match.
- `-perm -002`: all specified bits must be present (here, world-write).
- `-perm /4000`: at least one specified bit must be present (here, SUID).

### Search by timestamps

```bash
find /var/log -type f -mtime -1
find /home -type f -mmin -30
find /etc -type f -newermt "2026-12-31"
```

`-mtime` uses 24-hour periods; `-mmin` uses minutes. `-newermt` is available in GNU find.

### Combine conditions and execute actions

```bash
find /var/log -type f -name "*.log" -size +10M
find /home -type f -user alice -mtime -7
find /tmp -type f -name "*.tmp" -print
find /tmp -type f -name "*.tmp" -exec ls -lh {} \;
```

For deletion, first inspect matches with `-print`. Only then, if certain and authorised:

```bash
find /tmp -type f -name "*.tmp" -delete
```

**Real-world example:** A server's disk is nearly full. An engineer searches `/var/log` for files larger than 100 MB, checks their owners and timestamps, and follows the log-retention process. They do not delete files blindly.

---

## 18. What do Linux permissions mean, and how does the permission system work for files, directories, devices, processes, and other system resources?

Traditional Linux discretionary access control (DAC) permissions define access for three classes: **owner (user), group, and others**. Each class can have read (`r`), write (`w`) and execute (`x`) permissions.

### File permissions

- `r`: read file contents.
- `w`: modify file contents.
- `x`: execute the file as a program, subject to other requirements.

### Directory permissions

- `r`: list directory entries.
- `w`: create, remove or rename entries, usually in combination with execute.
- `x`: traverse/search the directory and access entries when other permissions allow.

This is why a user may be unable to access a file even if the file itself grants read permission: the user also needs execute/traverse permission on the parent directories.

```bash
ls -l file.txt
```

Example:

```text
-rwxr-x--- 1 alice developers 1200 Jan 1 10:00 deploy.sh
```

Owner `alice` has read/write/execute; group `developers` has read/execute; others have no permissions.

Numeric values are `r = 4`, `w = 2`, `x = 1`. Therefore `750` means owner `rwx`, group `r-x`, others `---`.

```bash
chmod 750 deploy.sh
```

Device nodes under `/dev` are filesystem objects with ownership and permissions. Processes have credentials such as real, effective and saved UIDs/GIDs. These credentials influence permission checks. Linux also applies capabilities, namespaces, LSM policies and other controls.

**Real-world example:** A deployment script should be executable by its owner and perhaps a deployment group, but not writable by every user. A directory containing private deployment configuration should not be readable by unrelated accounts.

Linux permissions are not only about files. Access to directories, device nodes and other kernel-managed resources also involves credentials and additional security mechanisms.

---

## 19. What is the difference between chmod, chown, and chgrp? What other commands are available to manage ownership, permissions, and access control?

- **`chmod`:** Changes permission bits, including special bits.
- **`chown`:** Changes file owner and optionally group.
- **`chgrp`:** Changes group ownership.

```bash
chmod 640 config.txt
chmod u+x deploy.sh
sudo chown alice config.txt
sudo chown alice:developers config.txt
sudo chgrp developers shared-directory
```

Other useful commands:

```bash
umask
getfacl file.txt
setfacl -m u:alice:r file.txt
namei -l /path/to/file
stat file.txt
id alice
```

- `umask` influences default permissions for newly created files and directories.
- `getfacl` displays ACLs.
- `setfacl` modifies ACLs.
- `namei -l` displays permissions along a path.
- `stat` shows detailed file metadata.

**Real-world example:** A team shares `/srv/deploy`. The directory is group-owned by `deployers`, and group permissions allow authorised team members to work there. An ACL can grant a specific additional user read access without changing the main group arrangement.

**Caution:** `chmod -R` and `chown -R` can have a large impact. Confirm the target path before using recursive options.

---

## 20. What are Linux Access Control Lists (ACLs), SUID, SGID, Sticky Bit, capabilities, SELinux, and other Linux security and permission mechanisms? How do they work, and when should each be used?

Linux uses several layers of access control. Traditional owner/group/other permissions are only one part.

### A. ACLs — Access Control Lists

ACLs provide more detailed permissions for additional users and groups beyond the traditional owner/group/others model.

```bash
getfacl file.txt
setfacl -m u:alice:r file.txt
setfacl -m g:developers:rw file.txt
setfacl -x u:alice file.txt
```

A default ACL on a directory can influence permissions inherited by newly created entries.

**Example:** Give one colleague read access to a file without making it readable by everyone.

### B. SUID — Set User ID

When SUID is set on an executable file, the process normally runs with the effective UID of the file's owner, subject to filesystem and security restrictions.

```bash
ls -l /usr/bin/passwd
```

A traditional example is the `passwd` command, which needs controlled access to update protected password data.

Numeric special bit: `4` in the thousands position, such as `4755`.

**Security note:** SUID executables are sensitive. A vulnerability in one can allow privilege escalation. Do not add SUID casually, and do not assume SUID works on scripts.

### C. SGID — Set Group ID

On an executable file, SGID causes the process to use the file's group as its effective group, subject to system rules.

On a directory, SGID causes newly created files and subdirectories to inherit the directory's group, which is useful for shared team directories.

```bash
sudo chmod 2775 /srv/team
```

**Example:** A development team shares `/srv/team`. SGID helps new files inherit the `developers` group rather than each user's default primary group.

Numeric special bit: `2` in the thousands position, such as `2755`.

### D. Sticky Bit

On a shared directory, it restricts deletion/renaming of entries to the entry owner, directory owner or root in normal cases.

```bash
sudo chmod 1777 /shared-temp
```

**Example:** `/tmp`. Numeric special bit: `1` in the thousands position.

### E. Linux capabilities

Capabilities split some traditional root privileges into smaller units. Instead of giving a process broad root power, an administrator can grant a specific capability.

Examples:
- `CAP_NET_BIND_SERVICE`: bind to privileged ports.
- `CAP_NET_ADMIN`: perform certain network administration operations.
- `CAP_CHOWN`: change file ownership.

```bash
getcap /path/to/program
sudo setcap cap_net_bind_service=+ep /path/to/program
```

**Example:** A web service may need to bind to port 80 without running with full root privileges. A capability can sometimes provide that narrow permission, although service managers or reverse proxies may be preferable.

Capabilities must be granted carefully; some are very powerful.

### F. SELinux

Security-Enhanced Linux is a Mandatory Access Control (MAC) system. It applies security labels and policy rules to control what processes can access, even when traditional Unix permissions would allow access.

```bash
getenforce
sestatus
ls -Z
ps -eZ
```

Common modes:
- `Enforcing`: policy is enforced.
- `Permissive`: violations are logged but not blocked.
- `Disabled`: SELinux is disabled.

**Example:** An Nginx process may be denied access to a file because its SELinux label or policy does not permit that access, even when `ls -l` shows apparently correct Unix permissions.

Do not disable SELinux as the first troubleshooting step. Inspect audit logs and correct the label or policy appropriately.

### G. AppArmor

AppArmor is another Linux Mandatory Access Control system. It applies per-program profiles that restrict file paths, capabilities and other operations.

```bash
sudo aa-status
```

**Example:** A confined service may be prevented from reading files outside its approved paths.

### H. umask

`umask` removes permission bits from the defaults used when new files and directories are created.

```bash
umask
umask 027
```

With typical base modes of `666` for files and `777` for directories, a umask of `027` commonly results in files `640` and directories `750`. Applications can choose different creation modes.

### I. Read-only mounts and filesystem flags

Mount options such as `ro` can make a filesystem read-only. Filesystem attributes such as immutable (where supported) can further restrict modification.

```bash
findmnt
lsattr file.txt
```

Changing filesystem attributes requires care and may depend on the filesystem.

### J. How to choose the right mechanism

| Mechanism | Use it when |
|---|---|
| Owner/group/other permissions | Basic access control is enough |
| ACL | A specific extra user/group needs access |
| SUID | A carefully reviewed executable needs owner identity |
| SGID | A shared directory should inherit its group |
| Sticky Bit | Users share a writable directory but should not delete each other's files |
| Capabilities | A process needs one specific privileged operation |
| SELinux/AppArmor | You need mandatory policy-based process confinement |
| umask | You want safe defaults for newly created files |
| Read-only mount | A filesystem should not be modified through that mount |

---

## 21. What are Linux namespaces, why are they used, and what are their different types?

**Namespaces** isolate a process's view of certain system resources. They are a key building block of containers. A process in one namespace can see a different set of resources from a process in another namespace.

Namespaces do not, by themselves, limit how much CPU or memory a process can consume. Resource limits are primarily handled by cgroups.

| Namespace | What it isolates |
|---|---|
| PID | Process ID numbering and process visibility |
| NET | Network interfaces, routes, ports and network stack |
| MNT | Mount points and filesystem mount view |
| UTS | Hostname and domain name |
| IPC | System V IPC and POSIX message queues |
| USER | User and group ID mappings and related privilege view |
| CGROUP | View of cgroup hierarchy paths |
| TIME | Certain system clocks, such as monotonic and boot-time offsets |

Useful commands:

```bash
lsns
readlink /proc/$$/ns/pid
unshare --pid --fork --mount-proc bash
```

The `unshare` command can create new namespaces for a process. Some namespace operations require privileges or kernel support.

**Real-world example:** A container may have its own PID namespace. Inside the container, its main application may appear as PID 1, while on the host it has a different PID. The container's process view is isolated from the host's general process view.

Namespaces isolate visibility and identity of resources; they are not a complete security boundary by themselves.

---

## 22. What are Linux cgroups, how do they work, and how do they manage CPU, memory, and other system resources?

**cgroups (control groups)** are a Linux kernel feature for organising processes into groups and monitoring or controlling their resource usage. They are widely used by systemd, containers and orchestration platforms.

Depending on kernel version and cgroup mode, controllers can manage:
- CPU time and scheduling weight/limits.
- Memory usage and memory pressure.
- Block I/O usage and limits.
- Process counts (`pids` controller).
- Other supported resource controls.

### cgroups v1 and v2

- **cgroups v1:** Older design with separate controller hierarchies.
- **cgroups v2:** Unified hierarchy with a more consistent model. Modern Linux distributions increasingly use v2 by default.

```bash
mount | grep cgroup
stat -fc %T /sys/fs/cgroup
systemd-cgtop
systemctl status nginx
```

On a cgroup v2 system, `/sys/fs/cgroup` is commonly mounted as the unified hierarchy. Exact files and paths depend on the system and service manager.

### How do CPU and memory controls work?

- CPU controls can influence relative CPU weight or limit how much CPU time a group can consume.
- Memory controls can set limits and expose usage/pressure information. A process may be killed by the kernel's OOM mechanism if its cgroup exceeds configured memory constraints.

**Real-world example:** A container runs a memory-hungry process. Its cgroup memory limit is set to 512 MiB. If the process exceeds its allowed memory and cannot reclaim enough, it may be killed, even though the host still has free memory.

**Important distinction:** A CPU limit controls resource consumption; it does not isolate the process's view of the system. That is the job of namespaces.

---

## 23. How do namespaces and cgroups work together?

Namespaces and cgroups solve different problems and are commonly combined to provide container isolation and resource control.

- **Namespaces** isolate what a process can see: processes, network interfaces, mounts, hostnames, user IDs and other resources.
- **cgroups** control and account for how much resource a group of processes can use: CPU, memory, I/O and process counts.

Together they allow a container to have an isolated environment while being constrained by resource limits.

### Example: running a web container

1. **PID namespace:** The app sees its own process tree and may see itself as PID 1.
2. **NET namespace:** It has its own network interfaces and network namespace.
3. **MNT namespace:** It sees a container-specific filesystem mount layout.
4. **UTS namespace:** It can have its own hostname.
5. **USER namespace (if configured):** User IDs inside the container can map to different IDs on the host.
6. **cgroup:** The container's processes are grouped and constrained, for example to a defined CPU and memory allocation.

### Why is this useful?

Without namespaces, a containerised process could see more of the host's resources than intended. Without cgroups, a container could consume excessive host CPU or memory. Both are needed for a more controlled container environment.

### How Docker and Kubernetes relate

Docker and other container runtimes use Linux kernel features, including namespaces and cgroups, to create and manage containers. Kubernetes schedules and manages Pods, while the container runtime and Linux kernel provide the underlying process isolation and resource controls.

**Interview-ready answer:** Namespaces provide isolation of resource visibility, while cgroups provide resource accounting and limits. Container platforms combine them so workloads have separate views of the system and controlled resource consumption.

---

# Final Revision: Commands to Practise

```bash
# Users and groups
id
getent passwd username
getent group groupname
sudo useradd -m -s /bin/bash testuser
sudo usermod -aG developers testuser
sudo passwd testuser

# Permissions and ownership
ls -l
stat file
chmod 640 file
chown user:group file
chgrp group file
umask
getfacl file
setfacl -m u:username:r file
namei -l /path/to/file

# Special permissions
chmod 4755 program       # SUID example; only in a safe lab
chmod 2775 shared-dir    # SGID directory
chmod 1777 shared-temp   # Sticky directory

# Text processing and viewing
sed -n '1,10p' file
awk -F: '{print $1, $3}' /etc/passwd
less file
head -n 20 file
tail -F /var/log/app.log
journalctl -u nginx -f

# Searching
find /var/log -type f -name '*.log'
find /var/log -type f -size +100M
find /home -user username
find /path -type f -perm -002

# Shell and paths
cat /etc/shells
getent passwd username
echo "$PATH"
command -v systemctl

# Privilege management
sudo -l
sudo -u postgres psql
sudo visudo

# Namespaces and cgroups
lsns
systemd-cgtop
stat -fc %T /sys/fs/cgroup
```

## Final practical advice

For every command, be able to explain:
1. What does it do?
2. What does each important option mean?
3. What changes on the system?
4. How do you verify the result?
5. What could go wrong, and how would you recover?

That is the difference between memorising Linux commands and being able to administer a Linux system.
