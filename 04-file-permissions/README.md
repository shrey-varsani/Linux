# 04 — File Permissions

Understanding and managing who can read, write, and execute files and directories — including numeric vs symbolic notation, special permission bits, and Access Control Lists (ACLs).

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `chmod` | Change file or directory permissions | `chmod 755 script.sh` |
| `chown` | Change file owner (and optionally group) | `sudo chown alice:devs app.py` |
| `chgrp` | Change file group ownership | `sudo chgrp developers docs/` |
| `umask` | View or set default permission mask for new files | `umask 022` |
| `getfacl` | Display Access Control List (ACL) permissions | `getfacl report.txt` |
| `setfacl` | Set or modify ACL permissions for specific users/groups | `setfacl -m u:bob:rw report.txt` |

---

## Understanding Permission Strings

When you run `ls -l`, the first 10 characters describe the file type and permissions:

```text
-rwxr-xr--  1 alice devs  1200 Dec 29 10:00 script.sh
│├─┘├─┘├─┘
│ │  │  └── Others (o): read only (r--)
│ │  └───── Group (g): read + execute (r-x)
│ └──────── Owner/User (u): read + write + execute (rwx)
└────────── File type: `-` file, `d` directory, `l` symlink
```

### Numeric (Octal) vs Symbolic Notation

| Permission | Letter | Number | Meaning on File | Meaning on Directory |
|------------|--------|--------|-----------------|----------------------|
| Read | `r` | `4` | View contents | List filenames (`ls`) |
| Write | `w` | `2` | Modify contents | Create/delete/rename entries |
| Execute | `x` | `1` | Run as a program/script | Enter directory (`cd`) |
| None | `-` | `0` | No access | No access |

Add numbers for each group (`u`, `g`, `o`):
- `755` = `rwxr-xr-x` (owner: all, group/others: read & execute — common for scripts/dirs)
- `644` = `rw-r--r--` (owner: read/write, group/others: read — common for regular files)
- `600` = `rw-------` (owner only — required for SSH private keys)

Symbolic notation uses `u` (user), `g` (group), `o` (others), `a` (all) with `+` (add), `-` (remove), or `=` (set exactly).

---

### `chmod`

**Syntax**

```bash
chmod [options] <mode> <file_or_dir...>
```

**What it does**
Changes the read, write, and execute permissions on files or directories using either numeric (`755`) or symbolic (`u+x`) notation.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-R` | Apply permission changes recursively inside a directory. |
| `-v` | Verbose: report every file changed. |
| `-c` | Report only files whose permissions actually changed. |

**Example**

```bash
chmod u+x deploy.sh          # Symbolic: add execute for owner
chmod 644 index.html         # Numeric: rw-r--r--
ls -l deploy.sh index.html
```

```text
-rwxr--r-- 1 alex alex  412 Dec 29 11:00 deploy.sh
-rw-r--r-- 1 alex alex 2048 Dec 29 11:00 index.html
```

> **Safety note:** Avoid `chmod 777` (especially `chmod -R 777`). It grants **every user** on the system full read, write, and execute access, creating serious security risks. Use the least-permissive mode needed (such as `755`, `644`, or `600`).

---

### `chown`

**Syntax**

```bash
sudo chown [options] <owner>[:<group>] <file_or_dir...>
```

**What it does**
Changes the owning user, and optionally the owning group, of a file or directory. Only `root` (via `sudo`) can transfer ownership to another user.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-R` | Change ownership recursively for directories and their contents. |
| `-v` | Print a message for every file processed. |
| `--reference=<file>` | Copy owner and group from another file. |

**Example**

```bash
sudo chown www-data:www-data /var/www/html/index.html
```

```text
(Sets both the owner and group of `index.html` to `www-data`.)
```

> **Safety note:** Be very careful with `sudo chown -R` on system directories like `/` or `/etc`, as wrong ownership can break logins and services.

---

### `chgrp`

**Syntax**

```bash
chgrp [options] <group> <file_or_dir...>
```

**What it does**
Changes only the group ownership of a file or directory. A non-root file owner can run `chgrp` as long as they belong to the target group.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-R` | Recursively change group ownership. |
| `-v` | Show each file changed. |

**Example**

```bash
sudo chgrp developers /srv/shared_project
ls -ld /srv/shared_project
```

```text
drwxr-xr-x 2 root developers 4096 Dec 29 11:10 /srv/shared_project
```

---

### `umask`

**Syntax**

```bash
umask [options] [mask]
```

**What it does**
Displays or sets the permission bits **subtracted** from default permissions when new files (`666`) or directories (`777`) are created. For example, a `umask` of `022` yields `644` for new files and `755` for new directories.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-S` | Display the resulting default permissions in symbolic form (e.g., `u=rwx,g=rx,o=rx`). |

**Example**

```bash
umask
umask -S
```

```text
0022
u=rwx,g=rx,o=rx
```

---

## Special Permission Bits

Beyond standard `rwx`, Linux has three special bits that appear in the 4th (leading) octal digit:

| Bit | Octal | Letter | Where Shown | Purpose |
|-----|-------|--------|-------------|---------|
| **SUID** (Set User ID) | `4000` | `s` | Owner `x` (`rws`) | Runs an executable with the **file owner's** privileges (e.g., `/usr/bin/passwd`). |
| **SGID** (Set Group ID) | `2000` | `s` | Group `x` (`rws`) | On a directory, new files inherit the **directory's group** instead of the creator's primary group. |
| **Sticky Bit** | `1000` | `t` | Others `x` (`rwt`) | On a shared directory (like `/tmp`), users can only delete/rename files **they own**. |

```bash
chmod 2775 /srv/team-share    # Enable SGID on a shared team directory
chmod 1777 /srv/public-drop   # Enable Sticky Bit (like /tmp)
```

> **Safety note:** Only set SUID (`4xxx`) when strictly necessary — misconfigured SUID binaries can allow privilege escalation.

---

## Access Control Lists (ACLs)

Standard Unix permissions only support one owner, one group, and everyone else. ACLs let you grant fine-grained access to multiple specific users or groups on the same file.

### `getfacl`

**Syntax**

```bash
getfacl [options] <file_or_dir>
```

**What it does**
Displays the standard permissions plus any extended ACL entries attached to a file or directory.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-R` | Display ACLs recursively. |
| `-p` | Do not strip leading slashes from absolute paths. |

**Example**

```bash
getfacl report.txt
```

```text
# file: report.txt
# owner: alice
# group: devs
user::rw-
user:bob:r--
group::r--
mask::r--
other::---
```

---

### `setfacl`

**Syntax**

```bash
setfacl [options] <acl_spec> <file_or_dir>
```

**What it does**
Adds, updates, or removes ACL permission entries for specific users or groups on a file or directory. (Files with extended ACLs show a `+` sign at the end of their permission string in `ls -l`.)

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-m <spec>` | Modify/add an ACL entry (e.g., `-m u:bob:rw` or `-m g:qa:rx`). |
| `-x <spec>` | Remove a specific ACL entry (e.g., `-x u:bob`). |
| `-b` | Remove **all** extended ACL entries from the file. |
| `-d` | Set a **default** ACL on a directory so newly created files inherit it. |
| `-R` | Apply recursively. |

**Example**

```bash
setfacl -m u:bob:rw report.txt
setfacl -m d:g:devs:rwx /srv/shared_project   # Default ACL for new files
```

```text
(Grants `bob` read/write access on `report.txt` without changing its owner or primary group.)
```

---

[← User & Group Management](../03-user-and-group-management/README.md) | [Home](../README.md) | [Next: Process Management →](../05-process-management/README.md)
