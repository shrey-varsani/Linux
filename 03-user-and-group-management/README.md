# 03 — User and Group Management

Commands and configuration files for managing Linux user accounts, passwords, groups, and administrative privileges with `sudo`.

## Quick Reference Table

| Command / File | Short Description | Example |
|----------------|-------------------|---------|
| `useradd` | Low-level command to create a user | `sudo useradd -m -s /bin/bash bob` |
| `adduser` | Friendly interactive wrapper to create a user | `sudo adduser bob` |
| `usermod` | Modify an existing user account | `sudo usermod -aG sudo bob` |
| `userdel` | Delete a user account | `sudo userdel -r bob` |
| `passwd` | Set or change a user's password | `sudo passwd bob` |
| `groupadd` | Create a new group | `sudo groupadd developers` |
| `gpasswd` | Administer group membership | `sudo gpasswd -a bob developers` |
| `groups` | List groups a user belongs to | `groups bob` |
| `id` | Show user UID, GID, and group IDs | `id bob` |
| `sudo` | Run a command with root (or another user's) privileges | `sudo apt update` |
| `/etc/passwd` | Stores basic user account info | `grep bob /etc/passwd` |
| `/etc/group` | Stores group names, GIDs, and members | `grep developers /etc/group` |

---

### `useradd`

**Syntax**

```bash
sudo useradd [options] <username>
```

**What it does**
Low-level utility available on all Linux distributions for creating a new user account. Without extra flags, it may not create a home directory or set a login shell like `/bin/bash`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-m` | Create the user's home directory (`/home/<username>`). |
| `-s <shell>` | Set the login shell (e.g., `/bin/bash`). |
| `-G <groups>` | Add the user to supplementary groups (comma-separated). |
| `-c "<comment>"` | Set a descriptive label (typically the full name). |

**Example**

```bash
sudo useradd -m -s /bin/bash -c "Bob Smith" bob
sudo passwd bob
```

```text
New password:
Retype new password:
passwd: password updated successfully
```

---

### `adduser`

**Syntax**

```bash
sudo adduser [options] <username>
```

**What it does**
A beginner-friendly, interactive front-end to `useradd` (primarily on Debian/Ubuntu systems). It automatically creates the home directory, copies default shell dotfiles, and prompts you for a password and user details.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `--system` | Create a system account (for services, not human logins). |
| `--disabled-login` | Create the user without allowing password login yet. |

**Example**

```bash
sudo adduser bob
```

```text
Adding user `bob' ...
Adding new group `bob' (1002) ...
Creating home directory `/home/bob' ...
New password:
```

*(Note: On Fedora/RHEL systems, `adduser` is typically a symlink to `useradd` and is non-interactive.)*

---

### `usermod`

**Syntax**

```bash
sudo usermod [options] <username>
```

**What it does**
Modifies an existing user account — for example, adding the user to a new group, changing their default shell, or locking their account.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-aG <group>` | **Append** the user to a supplementary group without removing existing groups. |
| `-s <shell>` | Change the user's login shell. |
| `-L` / `-U` | Lock (`-L`) or unlock (`-U`) the user's password. |
| `-l <newname>` | Change the username. |

**Example**

```bash
sudo usermod -aG docker bob
groups bob
```

```text
bob : bob docker
```

> **Safety note:** Always use **`-aG`** together when adding a group. Using `-G` alone **replaces** all existing supplementary groups, which can accidentally lock you out of `sudo`!

---

### `userdel`

**Syntax**

```bash
sudo userdel [options] <username>
```

**What it does**
Deletes a user account from the system. By default, it leaves the user's home directory and files intact unless you pass `-r`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-r` | Remove the user's home directory and mail spool along with the account. |
| `-f` | Force removal even if the user is currently logged in. |

**Example**

```bash
sudo userdel -r tempuser
```

```text
(Removes the account `tempuser` and deletes `/home/tempuser`.)
```

> **Safety note:** `userdel -r` permanently deletes the user's home directory and all files inside it. Back up any needed data before deleting an account.

---

### `passwd`

**Syntax**

```bash
passwd [options] [username]
```

**What it does**
Changes your own password, or changes another user's password when run with `sudo`. It can also lock, unlock, or check the status of an account password.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-S` | Show password status (set, locked, last changed). |
| `-l` | Lock the account password. |
| `-u` | Unlock the account password. |
| `-e` | Expire the password immediately so the user must change it at next login. |

**Example**

```bash
sudo passwd -S bob
```

```text
bob P 12/29/2026 0 99999 7 -1
```

*(The `P` indicates an active password; `L` means locked.)*

---

### `groupadd`

**Syntax**

```bash
sudo groupadd [options] <groupname>
```

**What it does**
Creates a new group so you can grant shared file or service permissions to multiple users at once.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-g <GID>` | Specify a numeric group ID manually. |
| `-r` | Create a system group (lower GID range). |

**Example**

```bash
sudo groupadd developers
grep developers /etc/group
```

```text
developers:x:1003:
```

---

### `gpasswd`

**Syntax**

```bash
sudo gpasswd [options] <groupname>
```

**What it does**
Manages group membership cleanly — adding or removing individual users from a group without risking overwriting the entire group list.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-a <user>` | Add `<user>` to the group. |
| `-d <user>` | Remove `<user>` from the group. |
| `-M <u1,u2>` | Set the exact member list (replaces current members). |

**Example**

```bash
sudo gpasswd -a bob developers
```

```text
Adding user bob to group developers
```

---

### `groups`

**Syntax**

```bash
groups [username]
```

**What it does**
Prints the primary and supplementary groups that you (or the specified user) belong to.

**Example**

```bash
groups bob
```

```text
bob : bob developers docker
```

---

### `id`

**Syntax**

```bash
id [options] [username]
```

**What it does**
Displays the numeric user ID (`uid`), primary group ID (`gid`), and all group memberships for a user. Useful when checking ownership inside containers or shared volumes.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-u` | Print only the numeric UID. |
| `-g` | Print only the primary GID. |
| `-n` | Print names instead of numeric IDs (combine with `-u` or `-g`). |

**Example**

```bash
id bob
```

```text
uid=1002(bob) gid=1002(bob) groups=1002(bob),1003(developers),999(docker)
```

---

### `sudo`

**Syntax**

```bash
sudo [options] <command>
```

**What it does**
Executes a single command with elevated privileges (typically `root`) if your account is authorized in `/etc/sudoers`. It is much safer than logging in as `root` directly because actions are logged and scoped to one command.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-u <user>` | Run the command as a specific user instead of `root`. |
| `-l` | List the `sudo` permissions granted to your account. |
| `-i` | Start an interactive login shell as `root` (exit with `exit`). |
| `-v` | Refresh your cached `sudo` timestamp without running a command. |

**Example**

```bash
sudo -u postgres psql
```

```text
(Opens the `psql` client running as the `postgres` system user.)
```

> **Safety note:** Only run `sudo` for commands that truly need administrator rights, and always edit `/etc/sudoers` using `sudo visudo` so syntax errors cannot lock you out.

---

### `/etc/passwd`

**Syntax (read-only inspection)**

```bash
grep <username> /etc/passwd
```

**What it does**
Plain-text system file storing basic metadata for every user account, one user per line. Modern Linux stores encrypted password hashes separately in `/etc/shadow` (readable only by root).

**Field format (7 colon-separated fields)**

```text
username:password:UID:GID:comment:home_directory:login_shell
```

**Example**

```bash
grep bob /etc/passwd
```

```text
bob:x:1002:1002:Bob Smith:/home/bob:/bin/bash
```

*(Here, `x` means the password hash is stored securely in `/etc/shadow`.)*

---

### `/etc/group`

**Syntax (read-only inspection)**

```bash
grep <groupname> /etc/group
```

**What it does**
Plain-text system file defining every group on the machine and listing its supplementary members.

**Field format (4 colon-separated fields)**

```text
group_name:password:GID:member_list
```

**Example**

```bash
grep developers /etc/group
```

```text
developers:x:1003:bob,alice
```

> **Safety note:** Do not edit `/etc/passwd` or `/etc/group` directly in a text editor; use `useradd`, `usermod`, `groupadd`, and `gpasswd` so system files remain consistent.

---

[← File & Directory Management](../02-file-and-directory-management/README.md) | [Home](../README.md) | [Next: File Permissions →](../04-file-permissions/README.md)
