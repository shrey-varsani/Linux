# 09 — Text Processing

Essential commands for viewing, searching, slicing, filtering, transforming, sorting, and counting text files and command output — the building blocks of Linux pipelines (`|`).

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `cat` | Print and concatenate file contents | `cat -n app.conf` |
| `head` | Show the first lines of a file or stream | `head -n 20 app.log` |
| `tail` | Show the last lines (or follow live updates) | `tail -f app.log` |
| `less` | View large files interactively page by page | `less /var/log/syslog` |
| `grep` | Search for text or regex patterns | `grep -rn "ERROR" logs/` |
| `awk` | Process and extract columns/fields from text | `awk '{print $1, $4}' access.log` |
| `sed` | Find, replace, and edit text streams | `sed 's/old/new/g' file.txt` |
| `cut` | Extract specific columns or character ranges | `cut -d: -f1 /etc/passwd` |
| `sort` | Sort lines alphabetically or numerically | `sort -nr scores.txt` |
| `uniq` | Filter or count adjacent duplicate lines | `sort list.txt \| uniq -c` |
| `wc` | Count lines, words, and bytes/characters | `wc -l notes.txt` |

---

### `cat`

**Syntax**

```bash
cat [options] <file...>
```

**What it does**
Reads one or more files and prints their entire contents directly to the terminal. Best for short files; prefer `less` for large files.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-n` | Number all output lines. |
| `-b` | Number only non-blank lines. |
| `-A` | Show hidden characters (tabs as `^I`, line endings as `$`). |

**Example**

```bash
cat -n greeting.txt
```

```text
     1  Hello Linux!
     2  Welcome to the terminal.
```

---

### `head`

**Syntax**

```bash
head [options] <file...>
```

**What it does**
Displays the first 10 lines of a file (or piped input) by default. Handy for previewing CSV headers or large output.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-n <num>` | Show the first `<num>` lines. |
| `-c <bytes>` | Show the first `<bytes>` bytes. |

**Example**

```bash
head -n 3 /etc/passwd
```

```text
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
```

---

### `tail`

**Syntax**

```bash
tail [options] <file...>
```

**What it does**
Displays the last 10 lines of a file by default. With `-f`, it stays open and streams new lines in real time — ideal for watching log files.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-n <num>` | Show the last `<num>` lines. |
| `-f` | Follow the file continuously as new lines are appended (`Ctrl + C` to stop). |
| `-F` | Follow by filename and retry if the log file is rotated or recreated. |

**Example**

```bash
tail -n 20 -f /var/log/nginx/access.log
```

```text
(Displays the last 20 lines and prints new HTTP requests as they arrive.)
```

---

### `less`

**Syntax**

```bash
less [options] <file>
```

**What it does**
Opens large files in a scrollable, read-only pager without loading the entire file into memory. Press `/` to search forward, `n`/`N` for next/previous match, `G` for end, `g` for start, and `q` to quit.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-N` | Show line numbers. |
| `-S` | Do not wrap long lines (scroll horizontally instead). |
| `-i` | Case-insensitive searching. |

**Example**

```bash
less -N /var/log/syslog
```

```text
(Opens `/var/log/syslog` with line numbers for smooth scrolling and searching.)
```

---

### `grep`

**Syntax**

```bash
grep [options] <pattern> [file_or_dir...]
```

**What it does**
Searches files or piped output and prints every line matching a literal string or regular expression.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-i` | Case-insensitive match. |
| `-r` / `-R` | Search directories recursively. |
| `-n` | Print matching line numbers. |
| `-v` | Invert match: show lines that do **not** match. |
| `-c` | Print only the count of matching lines. |
| `-E` | Enable extended regex (e.g., `"error\|warn"`). |

**Example**

```bash
grep -inE "error|failed" app.log
```

```text
14:2026-12-29 10:02:11 ERROR Database connection timed out
29:2026-12-29 10:05:44 Failed to retry job #42
```

---

### `awk`

**Syntax**

```bash
awk [options] 'pattern { action }' [file...]
```

**What it does**
A compact text-processing language designed for working with whitespace- or delimiter-separated columns (`$1`, `$2`, ..., `$0` for the whole line).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-F <sep>` | Set the field delimiter (e.g., `-F:` or `-F,`). |
| `NR` / `NF` | Built-in variables: current line number (`NR`) and field count (`NF`). |

**Example**

```bash
awk -F: '$3 >= 1000 {print $1, $3}' /etc/passwd
```

```text
alex 1000
bob 1002
```

*(Prints username and UID for accounts with UID 1000 or greater.)*

---

### `sed`

**Syntax**

```bash
sed [options] 'command' [file...]
```

**What it does**
A **s**tream **ed**itor used primarily for find-and-replace, deleting lines, and transforming text non-interactively. By default, it prints changes to the terminal without modifying the original file.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-i` | Edit the file **in place** (use `-i.bak` to keep a backup copy). |
| `-E` | Use extended regular expressions. |
| `-n` | Suppress automatic printing (often paired with `p`, e.g., `sed -n '5,10p'`). |

**Example**

```bash
echo "hello world" | sed 's/world/Linux/g'
```

```text
hello Linux
```

> **Safety note:** Preview your substitution without `-i` first. Using `sed -i` modifies the file directly and cannot be undone (use `sed -i.bak` to create a safety backup automatically).

---

### `cut`

**Syntax**

```bash
cut [options] [file...]
```

**What it does**
Slices out specific columns (fields) or character positions from every line of input. Simpler than `awk` when you just need one or two fixed-delimiter fields.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-d <delim>` | Field delimiter (default is tab). |
| `-f <fields>` | Field numbers to select (e.g., `-f1,3` or `-f2-4`). |
| `-c <chars>` | Character positions to select (e.g., `-c1-10`). |

**Example**

```bash
cut -d: -f1,7 /etc/passwd | head -n 3
```

```text
root:/bin/bash
daemon:/usr/sbin/nologin
bin:/usr/sbin/nologin
```

---

### `sort`

**Syntax**

```bash
sort [options] [file...]
```

**What it does**
Sorts input lines alphabetically by default, or numerically/by human-readable sizes with flags. Often chained into `uniq`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-n` | Sort numerically (`2` before `10`). |
| `-r` | Reverse sort order (descending). |
| `-h` | Sort human-readable sizes (`500K` before `2M` before `1G`). |
| `-u` | Output only unique lines (removes duplicates). |
| `-k <col>` | Sort by a specific column number. |

**Example**

```bash
printf "10\n2\n35\n" | sort -n
```

```text
2
10
35
```

---

### `uniq`

**Syntax**

```bash
uniq [options] [input_file]
```

**What it does**
Removes or counts **adjacent** duplicate lines. Because it only compares neighboring lines, you almost always pipe `sort` into `uniq` first.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-c` | Prefix each unique line with its occurrence count. |
| `-d` | Show only lines that appeared more than once. |
| `-i` | Ignore letter case when comparing. |

**Example**

```bash
printf "apple\nbanana\napple\n" | sort | uniq -c
```

```text
      2 apple
      1 banana
```

---

### `wc`

**Syntax**

```bash
wc [options] [file...]
```

**What it does**
Counts the number of lines, words, and bytes in a file or command output. Very handy for counting search matches or log entries in pipelines.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-l` | Count lines only. |
| `-w` | Count words only. |
| `-c` | Count bytes only. |
| `-m` | Count characters (useful for UTF-8 text). |

**Example**

```bash
wc -l /etc/passwd
```

```text
42 /etc/passwd
```

---

[← Storage & Disk Management](../08-storage-and-disk-management/README.md) | [Home](../README.md) | [Next: Shell Scripting →](../10-shell-scripting/README.md)
