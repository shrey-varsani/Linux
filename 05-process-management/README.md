# 05 — Process Management

Commands for inspecting running programs, monitoring CPU and memory usage, controlling background jobs, adjusting priority, and stopping unresponsive processes.

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `ps` | Show a snapshot of running processes | `ps -ef` |
| `ps aux` | List all running processes with CPU/RAM usage | `ps aux \| grep nginx` |
| `top` | Real-time interactive process monitor | `top` |
| `htop` | Colorized, beginner-friendly interactive monitor | `htop` |
| `kill` | Send a signal to a process by PID | `kill 1234` |
| `killall` | Send a signal to processes by exact name | `killall firefox` |
| `bg` | Resume a suspended job in the background | `bg %1` |
| `fg` | Bring a background/suspended job to foreground | `fg %1` |
| `jobs` | List jobs started in the current shell | `jobs -l` |
| `nice` | Start a process with a custom scheduling priority | `nice -n 10 tar -czf bak.tar.gz data/` |

---

## Common Process States

In `ps` and `top`, the `STAT`/`S` column shows a single-letter state for each process:

| State | Name | Meaning |
|-------|------|---------|
| `R` | Running / Runnable | Actively executing on a CPU or waiting in the run queue. |
| `S` | Interruptible Sleep | Waiting for an event (e.g., user input, network I/O). Normal for idle apps. |
| `D` | Uninterruptible Sleep | Waiting directly on hardware/disk I/O. Cannot be killed until I/O finishes. |
| `T` | Stopped / Traced | Paused (for example by `Ctrl + Z` or a debugger). |
| `Z` | Zombie | Process has finished, but its parent hasn't read its exit status yet. |

---

### `ps`

**Syntax**

```bash
ps [options]
```

**What it does**
Prints a static snapshot of currently running processes. By default, without flags, it only shows processes attached to your current terminal.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-e` / `-A` | Show every process on the system. |
| `-f` | Full-format listing (UID, PID, PPID, command). |
| `-u <user>` | Show processes owned by a specific user. |
| `-o pid,comm,%cpu` | Customize which columns to display. |

**Example**

```bash
ps -ef | head -n 5
```

```text
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 08:00 ?        00:00:02 /sbin/init
root       412     1  0 08:00 ?        00:00:00 /lib/systemd/systemd-journald
alex      1842  1800  0 09:15 pts/0    00:00:00 bash
```

---

### `ps aux`

**Syntax**

```bash
ps aux
```

**What it does**
A widely used BSD-style preset that lists all running processes across all users, including CPU percentage, memory percentage, process state, and full command lines.

**What the flags mean**

| Flag | Description |
|------|-------------|
| `a` | Show processes for all users. |
| `u` | Display the user-oriented format (`USER`, `%CPU`, `%MEM`, `STAT`). |
| `x` | Include processes without a controlling terminal (background daemons). |

**Example**

```bash
ps aux | grep -i ssh
```

```text
root       650  0.0  0.1  15428  9216 ?        Ss   08:00   0:00 sshd: /usr/sbin/sshd -D
alex      2105  0.0  0.0   6620  2432 pts/0    S+   10:20   0:00 grep -i ssh
```

---

### `top`

**Syntax**

```bash
top [options]
```

**What it does**
Displays a live, continuously updating view of running processes, CPU load, memory usage, and swap usage. Available on nearly every Linux system out of the box.

**Common flags/options & interactive keys**

| Flag / Key | Description |
|------------|-------------|
| `-u <user>` | Show only processes for `<user>`. |
| `-p <PID>` | Monitor specific process ID(s). |
| `M` (interactive) | Sort by memory usage. |
| `P` (interactive) | Sort by CPU usage. |
| `k` (interactive) | Kill a process by entering its PID. |
| `q` (interactive) | Quit `top`. |

**Example**

```bash
top -u alex
```

```text
top - 10:25:14 up 2:25,  1 user,  load average: 0.24, 0.19, 0.12
Tasks: 198 total,   1 running, 197 sleeping,   0 stopped,   0 zombie
%Cpu(s):  3.2 us,  1.1 sy,  0.0 ni, 95.4 id,  0.2 wa
```

---

### `htop`

**Syntax**

```bash
htop [options]
```

**What it does**
An interactive, color-coded upgrade to `top` featuring per-core CPU bars, tree view, mouse support, and easier searching/killing. Install it with `sudo apt install htop` (or `sudo dnf install htop`) if missing.

**Common flags/options & interactive keys**

| Flag / Key | Description |
|------------|-------------|
| `-u <user>` | Filter to a specific user's processes. |
| `F3` (interactive) | Search processes by name. |
| `F5` (interactive) | Toggle parent/child tree view. |
| `F9` (interactive) | Send a signal (e.g., `SIGTERM`, `SIGKILL`) to the selected process. |
| `F10` / `q` | Quit `htop`. |

**Example**

```bash
htop -t
```

```text
(Opens the interactive process monitor in tree view.)
```

---

### `kill`

**Syntax**

```bash
kill [signal] <PID...>
```

**What it does**
Sends a signal to a running process using its Process ID (PID). By default, it sends `SIGTERM` (`-15`), which asks the process to shut down gracefully and save state.

**Common signals/options**

| Flag | Signal | Description |
|------|--------|-------------|
| `-l` | — | List all available signal names and numbers. |
| `-15` / `-TERM` | `SIGTERM` | Graceful termination (default). |
| `-9` / `-KILL` | `SIGKILL` | Immediate forced termination (cannot be ignored). |
| `-1` / `-HUP` | `SIGHUP` | Hangup; often used to ask daemons to reload config. |

**Example**

```bash
kill 2410        # Ask PID 2410 to exit gracefully first
kill -9 2410     # Force-kill only if it refuses to stop
```

```text
(Sends SIGTERM, then SIGKILL if the process is unresponsive.)
```

> **Safety note:** Always try plain `kill <PID>` (`SIGTERM`) before `kill -9 <PID>` (`SIGKILL`). `kill -9` stops the process instantaneously with no cleanup, which can corrupt open files, databases, or leave lock files behind.

---

### `killall`

**Syntax**

```bash
killall [options] <process_name>
```

**What it does**
Sends a signal to **every** running process matching the exact executable name, saving you from looking up individual PIDs.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-i` | Interactive: ask confirmation before killing each matching process. |
| `-I` | Case-insensitive name matching. |
| `-u <user>` | Kill only matching processes owned by `<user>`. |
| `-9` | Send `SIGKILL` (force kill). |

**Example**

```bash
killall -i python3
```

```text
Kill python3(3120) ? (y/N) y
```

> **Safety note:** `killall` matches *all* processes with that name. Pass `-i` or check with `pgrep -a <name>` first — especially when running with `sudo`.

---

### `bg`

**Syntax**

```bash
bg [%job_id]
```

**What it does**
Resumes a job that was paused (for example, by pressing `Ctrl + Z`) so it continues running in the **background**, freeing your terminal prompt.

**Example**

```bash
sleep 60
# Press Ctrl + Z to suspend
bg %1
```

```text
[1]+ sleep 60 &
```

---

### `fg`

**Syntax**

```bash
fg [%job_id]
```

**What it does**
Moves a suspended or background job back into the **foreground** so you can interact with its terminal input/output again. Without a job number, it brings back the most recent job.

**Example**

```bash
fg %1
```

```text
sleep 60
```

---

### `jobs`

**Syntax**

```bash
jobs [options]
```

**What it does**
Lists background and suspended jobs started within your current shell session, along with their job ID (`[1]`, `[2]`, ...) and state (`Running` or `Stopped`).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-l` | Include each job's process ID (PID). |
| `-r` | Show only running jobs. |
| `-s` | Show only stopped/suspended jobs. |

**Example**

```bash
jobs -l
```

```text
[1]+  4512 Running                 sleep 60 &
[2]-  4530 Stopped                 vim notes.txt
```

---

### `nice`

**Syntax**

```bash
nice -n <adjustment> <command>
```

**What it does**
Launches a new command with a modified CPU scheduling priority ("niceness") ranging from `-20` (highest priority) to `19` (lowest priority / "nicest" to other processes). Default niceness is `0`; only `root` can set negative values.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-n <num>` | Set the niceness increment (e.g., `10` or `19` for low-priority background work). |

**Example**

```bash
nice -n 15 tar -czf backup.tar.gz ~/Documents
```

```text
(Runs the archive compression at lower CPU priority so interactive apps stay responsive.)
```

*(Tip: To change the priority of an **already running** process, use `renice -n 10 -p <PID>`.)*

---

[← File Permissions](../04-file-permissions/README.md) | [Home](../README.md) | [Next: Networking →](../06-networking/README.md)
