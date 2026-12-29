# Basic Linux Commands

Essential commands for navigating the terminal, inspecting your environment, printing output, and reading built-in documentation.

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `pwd` | Print the current working directory | `pwd` |
| `ls` | List files and directories | `ls -la` |
| `cd` | Change the current directory | `cd /var/log` |
| `clear` | Clear the terminal screen | `clear` |
| `man` | Open the manual page for a command | `man ls` |
| `echo` | Print text or variable values | `echo "$HOME"` |
| `history` | Display previously run commands | `history 10` |
| `whoami` | Print the current username | `whoami` |
| `uname` | Print kernel and system information | `uname -a` |
| `date` | Display or format the current date and time | `date +"%Y-%m-%d"` |

---

### `pwd`

**Syntax**

```bash
pwd [options]
```

**What it does**
Prints the full (absolute) path of the directory you are currently in. Useful when you want to confirm your location before running file commands.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-L` | Print the logical path (keeps symbolic link names; default in most shells). |
| `-P` | Print the physical path (resolves all symbolic links). |

**Example**

```bash
pwd
```

```text
/home/alex/projects
```

---

### `ls`

**Syntax**

```bash
ls [options] [path]
```

**What it does**
Lists files and subdirectories inside the current directory (or the specified path). It is one of the most frequently used commands in Linux.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-l` | Long format showing permissions, owner, size, and modification date. |
| `-a` | Show all files, including hidden dotfiles (names starting with `.`). |
| `-h` | Human-readable file sizes (e.g., `4.0K`, `12M`) when used with `-l`. |
| `-t` | Sort by modification time (newest first). |
| `-r` | Reverse the sort order. |
| `-R` | List subdirectories recursively. |

**Example**

```bash
ls -lh
```

```text
total 12K
drwxr-xr-x 2 alex alex 4.0K Dec 29 10:15 docs
-rw-r--r-- 1 alex alex 1.4K Dec 29 10:12 notes.txt
-rw-r--r-- 1 alex alex  240 Dec 29 09:50 todo.md
```

---

### `cd`

**Syntax**

```bash
cd [directory]
```

**What it does**
Changes your current working directory to the target path. Running `cd` with no arguments returns you to your home directory.

**Common shortcuts/arguments**

| Argument | Description |
|----------|-------------|
| `~` (or none) | Go to your home directory. |
| `..` | Move up one level to the parent directory. |
| `-` | Switch back to the previous directory you visited. |
| `/` | Go to the root directory of the filesystem. |

**Example**

```bash
cd /var/log && pwd
cd -
```

```text
/var/log
/home/alex/projects
```

---

### `clear`

**Syntax**

```bash
clear
```

**What it does**
Clears visible output from the terminal screen so you have a clean workspace. It does not delete your command history or scrollback in most terminals (press `Ctrl + L` for the same quick shortcut).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-x` | Clear the visible screen without clearing the terminal scrollback buffer. |

**Example**

```bash
clear
```

```text
(Clears the terminal screen and places the cursor at the top-left prompt.)
```

---

### `man`

**Syntax**

```bash
man [section] <command>
```

**What it does**
Opens the built-in manual page describing a command's syntax, options, and behavior. Press `/` to search inside a page, `n` for the next match, and `q` to quit.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-k <keyword>` | Search manual page names and short descriptions by keyword. |
| `-f <command>` | Show a one-line summary of the command (same as `whatis`). |

**Example**

```bash
man -f ls
```

```text
ls (1)               - list directory contents
```

---

### `echo`

**Syntax**

```bash
echo [options] [string...]
```

**What it does**
Displays a line of text or expands environment variables directly in the terminal. Commonly used in shell scripts and for writing quick text into files.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-n` | Do not print a trailing newline. |
| `-e` | Interpret backslash escape sequences (like `\n` for newline and `\t` for tab). |

**Example**

```bash
echo -e "Hello, $USER!\nCurrent dir: $PWD"
```

```text
Hello, alex!
Current dir: /home/alex/projects
```

---

### `history`

**Syntax**

```bash
history [n]
```

**What it does**
Lists commands you have previously run in your shell session along with their line numbers. You can re-run entry number `42` with `!42`, or search interactively using `Ctrl + R`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `n` (number) | Show only the last `n` commands. |
| `-c` | Clear the in-memory history list for the current session. |
| `-d <offset>` | Delete a specific history entry by line number. |

**Example**

```bash
history 3
```

```text
  101  pwd
  102  ls -lh
  103  history 3
```

> **Safety note:** Avoid typing secrets (passwords, API tokens) directly in commands because they are saved in plain text inside your shell history file (such as `~/.bash_history`).

---

### `whoami`

**Syntax**

```bash
whoami
```

**What it does**
Prints the effective username of the account currently executing the command. Helpful when switching users with `su` or running commands through `sudo`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `--help` | Display help information. |
| `--version` | Display version information. |

**Example**

```bash
whoami
sudo whoami
```

```text
alex
root
```

---

### `uname`

**Syntax**

```bash
uname [options]
```

**What it does**
Displays basic information about the Linux kernel, machine hardware architecture, and operating system. Often used when troubleshooting or downloading architecture-specific binaries.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-a` | Print all available system information. |
| `-r` | Print the kernel release version. |
| `-m` | Print the machine hardware name (e.g., `x86_64`, `aarch64`). |
| `-s` | Print the kernel name (usually `Linux`). |

**Example**

```bash
uname -a
```

```text
Linux workstation 6.8.0-49-generic #49-Ubuntu SMP x86_64 GNU/Linux
```

---

### `date`

**Syntax**

```bash
date [options] [+FORMAT]
```

**What it does**
Prints the current system date and time using your local timezone (or UTC with `-u`). You can customize the output format, which is useful for naming log files and backups.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-u` | Display time in Coordinated Universal Time (UTC). |
| `-d <string>` | Display the time described by a string (e.g., `-d "yesterday"`). |
| `+"%Y-%m-%d %H:%M:%S"` | Format output as `YYYY-MM-DD HH:MM:SS`. |

**Example**

```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"
```

```text
2026-12-29T13:54:00Z
```

---

[← 01 Overview](./README.md) | [Home](../README.md) | [Next: File & Directory Management →](../02-file-and-directory-management/README.md)
