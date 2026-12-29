# 02 — File and Directory Management

Commands for creating, copying, moving, deleting, linking, and searching for files and directories — plus practical habits to prevent accidental data loss.

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `touch` | Create an empty file or update its timestamp | `touch app.log` |
| `mkdir` | Create one or more directories | `mkdir -p src/components` |
| `cp` | Copy files or directories | `cp -r docs/ backup/` |
| `mv` | Move or rename files and directories | `mv old.txt new.txt` |
| `rm` | Delete files or directories permanently | `rm -i old.txt` |
| `rmdir` | Remove an empty directory | `rmdir empty_dir` |
| `find` | Search the filesystem in real time | `find . -name "*.log"` |
| `locate` | Search files quickly using an index database | `locate nginx.conf` |
| `ln` | Create hard or symbolic links | `ln -s /path/file link` |
| `tree` | Display directory contents as a tree | `tree -L 2` |

---

### `touch`

**Syntax**

```bash
touch [options] <file...>
```

**What it does**
Creates a new empty file if it does not exist, or updates its last-access and modification timestamps if it already exists. It never overwrites existing file contents.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-c` | Do not create any files; only update timestamps of existing ones. |
| `-t <STAMP>` | Set a specific timestamp (`[[CC]YY]MMDDhhmm[.ss]`). |

**Example**

```bash
touch notes.txt todo.md
ls notes.txt todo.md
```

```text
notes.txt  todo.md
```

---

### `mkdir`

**Syntax**

```bash
mkdir [options] <directory...>
```

**What it does**
Creates new directories at the paths you specify. Use `-p` to create nested parent directories in a single command without throwing errors if they already exist.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-p` | Create parent directories as needed; succeed silently if directory exists. |
| `-v` | Verbose mode; print a message for each directory created. |
| `-m <mode>` | Set directory permissions immediately (e.g., `-m 700`). |

**Example**

```bash
mkdir -pv project/src/utils
```

```text
mkdir: created directory 'project'
mkdir: created directory 'project/src'
mkdir: created directory 'project/src/utils'
```

---

### `cp`

**Syntax**

```bash
cp [options] <source...> <destination>
```

**What it does**
Copies files or directories from a source location to a destination. To copy a directory and everything inside it, you must pass `-r` (or `-a` to preserve attributes).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-r` / `-R` | Copy directories recursively. |
| `-a` | Archive mode: recursive and preserves permissions, ownership, timestamps, and symlinks. |
| `-i` | Interactive: prompt before overwriting an existing file. |
| `-v` | Verbose: show each file copied. |

**Example**

```bash
cp -iv config.yml config.yml.bak
```

```text
'config.yml' -> 'config.yml.bak'
```

> **Safety note:** By default, `cp` silently overwrites an existing destination file with the same name. Use `-i` (interactive) or `-n` (no-clobber) when unsure.

---

### `mv`

**Syntax**

```bash
mv [options] <source...> <destination>
```

**What it does**
Moves files or directories to a new location, or renames them when the source and destination are in the same directory. Unlike `cp`, the original path no longer exists afterward.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-i` | Prompt before overwriting an existing destination file. |
| `-n` | Never overwrite an existing file. |
| `-v` | Show each file moved or renamed. |

**Example**

```bash
mv -v draft.md README.md
```

```text
renamed 'draft.md' -> 'README.md'
```

> **Safety note:** `mv` silently overwrites an existing file at the destination unless you pass `-i` or `-n`.

---

### `rm`

**Syntax**

```bash
rm [options] <file_or_dir...>
```

**What it does**
Permanently removes files or directories from the filesystem without sending them to a Recycle Bin or Trash folder.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-i` | Prompt for confirmation before deleting each file. |
| `-r` / `-R` | Remove directories and their contents recursively. |
| `-f` | Force deletion without prompting and ignore nonexistent files. |
| `-v` | Print the name of each deleted file. |

**Example**

```bash
rm -iv temp.log
```

```text
rm: remove regular file 'temp.log'? y
removed 'temp.log'
```

> **Safety note:** `rm -rf` permanently deletes directories and everything inside them with **no confirmation and no undo**. Double-check your path (and avoid accidental spaces after `/` or empty variables like `rm -rf "$DIR/"`) before pressing Enter.

---

### `rmdir`

**Syntax**

```bash
rmdir [options] <directory...>
```

**What it does**
Removes directories **only if they are empty**. Because it refuses to delete non-empty folders, it is safer than `rm -r` when cleaning up unused directories.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-p` | Remove the directory and its parent directories if they also become empty. |
| `-v` | Print a message for each removed directory. |

**Example**

```bash
rmdir -v old_empty_folder
```

```text
rmdir: removing directory, 'old_empty_folder'
```

---

### `find`

**Syntax**

```bash
find <path> [expressions]
```

**What it does**
Walks through a directory tree in real time and finds files or directories matching criteria like name, type, size, or modification time.

**Common flags/options**

| Option | Description |
|--------|-------------|
| `-name "*.txt"` | Match filenames (case-sensitive). |
| `-iname "*.txt"` | Match filenames (case-insensitive). |
| `-type f` / `-type d` | Match only files (`f`) or only directories (`d`). |
| `-size +100M` | Match files larger than 100 MB. |
| `-mtime -7` | Match files modified within the last 7 days. |
| `-maxdepth 2` | Limit search depth to 2 directory levels. |

**Example**

```bash
find . -maxdepth 2 -type f -name "*.md"
```

```text
./README.md
./docs/guide.md
```

> **Safety note:** Test search criteria first before combining `find` with `-delete` or `-exec rm {} +`, so you can verify exactly which files match.

---

### `locate`

**Syntax**

```bash
locate [options] <pattern>
```

**What it does**
Finds file paths almost instantaneously by searching a prebuilt filename index database (maintained by `updatedb`). Unlike `find`, newly created files may not appear until the database updates.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-i` | Case-insensitive search. |
| `-c` | Only count matching entries instead of printing paths. |
| `-l <n>` | Limit output to `n` results. |

**Example**

```bash
sudo updatedb    # optional: refresh the index first
locate -i sshd_config
```

```text
/etc/ssh/sshd_config
/usr/share/man/man5/sshd_config.5.gz
```

*(Note: On some distributions you may need to install `plocate` or `mlocate`.)*

---

### `ln`

**Syntax**

```bash
ln [options] <target> <link_name>
```

**What it does**
Creates either a **hard link** (another directory entry pointing to the exact same file data/inode) or a **symbolic/soft link** (`-s`, a shortcut storing a path to the target). Deleting a target breaks a soft link, whereas a hard link stays valid as long as at least one link remains.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-s` | Create a symbolic (soft) link (works across filesystems and for directories). |
| `-f` | Replace an existing destination link if it already exists. |
| `-v` | Verbose output showing the link created. |

**Example**

```bash
ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/mysite
ls -l /etc/nginx/sites-enabled/mysite
```

```text
lrwxrwxrwx 1 root root 33 Dec 29 12:00 /etc/nginx/sites-enabled/mysite -> /etc/nginx/sites-available/mysite
```

| Feature | Hard Link (`ln`) | Symbolic / Soft Link (`ln -s`) |
|---------|------------------|--------------------------------|
| Works on directories | No | Yes |
| Works across filesystems | No | Yes |
| Survives target deletion | Yes | No (becomes broken/dangling) |

---

### `tree`

**Syntax**

```bash
tree [options] [directory]
```

**What it does**
Prints the directory structure in a clean, visual tree format. Install it with `sudo apt install tree` (or `sudo dnf install tree`) if it is not available by default.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-L <level>` | Limit how many directory levels deep to display. |
| `-a` | Include hidden files and directories. |
| `-d` | Show directories only. |
| `-I "pattern"` | Exclude matching names (e.g., `-I "node_modules|.git"`). |

**Example**

```bash
tree -L 2 -d
```

```text
.
├── docs
│   └── images
└── src
    └── utils

4 directories
```

---

## Preventing Accidental Deletion

Because `rm` bypasses the Trash and deletes permanently, these habits save hours of regret:

1. **Use `trash-cli` instead of `rm`:**
   Install it with `sudo apt install trash-cli` and use `trash-put file.txt` to move files to the system Trash. Restore later with `trash-restore` or list with `trash-list`.
2. **Use interactive confirmation:**
   Pass `-i` when deleting (`rm -i`) or preview wildcard matches with `ls` first: run `ls *.log` before `rm *.log`.
3. **Keep projects in Git:**
   Commit code, scripts, and configs regularly (`git add . && git commit -m "..."`). Even an accidental `rm` inside a repo can be undone with `git restore <file>`.
4. **Automate backups:**
   Back up important directories to another drive or remote storage (e.g., with `rsync` or cloud backups) before performing major cleanup or disk operations.

---

[← Basic Commands](../01-linux-basics/basic-commands.md) | [Home](../README.md) | [Next: User & Group Management →](../03-user-and-group-management/README.md)
