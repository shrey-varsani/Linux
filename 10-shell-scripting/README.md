# 10 — Shell Scripting

The fundamentals of writing clean, reliable Bash scripts — shebangs, variables, conditionals, loops, exit codes, and a minimal starter script you can run right away.

## Quick Reference Table

| Concept | Syntax | Example |
|---------|--------|---------|
| Shebang | `#!/bin/bash` | First line of script |
| Variable | `NAME="value"` | `echo "$NAME"` (no spaces around `=`) |
| Command substitution | `$(command)` | `TODAY=$(date +%F)` |
| Conditional | `if [ ... ]; then ... fi` | `if [ -f "$FILE" ]; then ... fi` |
| `for` loop | `for x in ...; do ... done` | `for f in *.txt; do echo "$f"; done` |
| `while` loop | `while [ ... ]; do ... done` | `while read -r line; do ... done` |
| Exit code | `$?` / `exit 0` | `0` = success, non-zero = error |
| Make executable | `chmod +x script.sh` | Run with `./script.sh` |

---

### Shebang (`#!/bin/bash`)

**Syntax**

```bash
#!/bin/bash
```

**What it does**
Placed on line 1 of a script, the shebang tells the Linux kernel which interpreter should run the file when executed directly (e.g., `./script.sh`). Alternatively, `#!/usr/bin/env bash` locates `bash` in the user's `PATH` for better portability across systems.

**Example**

```bash
#!/usr/bin/env bash
set -euo pipefail   # Exit on errors, unset variables, or failed pipes
```

```text
(Using `set -euo pipefail` is a widely recommended safety habit for catching bugs early.)
```

---

### Variables & User Input

**Syntax**

```bash
NAME="value"          # No spaces allowed around `=`
echo "$NAME"          # Always double-quote variables to protect spaces
```

**What it does**
Stores text, numbers, paths, or command output so you can reuse them throughout a script. Positional arguments passed on the command line are available as `$1`, `$2`, ..., and `$#` holds the total count of arguments.

**Common special variables**

| Variable | Meaning |
|----------|---------|
| `$0` | Script filename |
| `$1`, `$2` | First and second arguments passed to the script |
| `$#` | Number of arguments passed |
| `$@` | All arguments as separate quoted strings (`"$@"`) |
| `$?` | Exit code of the most recently executed command |

**Example**

```bash
USER_NAME="${1:-World}"    # Use first arg, or default to "World"
TODAY=$(date +"%Y-%m-%d")
echo "Hello, $USER_NAME! Today is $TODAY."
```

```text
Hello, World! Today is 2026-12-29.
```

---

### Conditionals (`if` / `elif` / `else`)

**Syntax**

```bash
if [ condition ]; then
    # commands if true
elif [ other_condition ]; then
    # commands if second condition is true
else
    # fallback commands
fi
```

**What it does**
Runs different commands depending on whether a file test, string comparison, numeric comparison, or command succeeds. Always keep spaces inside `[` and `]`.

**Common test operators**

| Operator | Category | True When |
|----------|----------|-----------|
| `-f "$path"` | File | Path exists and is a regular file |
| `-d "$path"` | File | Path exists and is a directory |
| `-e "$path"` | File | Path exists (file or directory) |
| `"$a" = "$b"` | String | Strings are equal |
| `-z "$a"` | String | String is empty |
| `-eq`, `-ne`, `-gt`, `-lt` | Number | Equal, not equal, greater than, less than |

**Example**

```bash
FILE="notes.txt"
if [ -f "$FILE" ]; then
    echo "$FILE exists."
else
    echo "$FILE not found."
fi
```

```text
notes.txt exists.
```

---

### Loops (`for` and `while`)

**Syntax**

```bash
# for loop
for item in item1 item2 item3; do
    echo "$item"
done

# while loop
while [ condition ]; do
    # commands
done
```

**What it does**
Repeats a block of commands either once per item in a list/glob (`for`) or as long as a condition remains true (`while`).

**Example**

```bash
for file in *.md; do
    echo "Found markdown file: $file"
done

count=1
while [ "$count" -le 3 ]; do
    echo "Attempt #$count"
    count=$((count + 1))
done
```

```text
Found markdown file: README.md
Attempt #1
Attempt #2
Attempt #3
```

---

### Exit Codes (`$?` and `exit`)

**Syntax**

```bash
command
echo $?          # Check exit code of previous command
exit 0           # Exit script successfully
exit 1           # Exit script indicating an error
```

**What it does**
Every Linux command returns a numeric exit code from `0` to `255` when it finishes. By convention, **`0` means success** and any **non-zero value indicates an error** (allowing `&&` and `||` chaining to work).

**Common exit codes**

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error |
| `2` | Misuse of shell command / invalid syntax |
| `126` | Command found but not executable (missing `chmod +x`) |
| `127` | Command not found |

**Example**

```bash
grep -q "root" /etc/passwd
echo "Exit code: $?"
```

```text
Exit code: 0
```

---

## Minimal Starter Script Example

Save the following as `health-check.sh`, make it executable, and run it:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Minimal starter script: prints system summary and checks a target directory
TARGET_DIR="${1:-$HOME}"

echo "=== System Quick Check ==="
echo "User   : $(whoami)"
echo "Host   : $(hostname)"
echo "Date   : $(date '+%Y-%m-%d %H:%M:%S')"

if [ -d "$TARGET_DIR" ]; then
    COUNT=$(ls -1A "$TARGET_DIR" | wc -l)
    echo "Target : $TARGET_DIR ($COUNT entries)"
else
    echo "Error  : Directory '$TARGET_DIR' does not exist." >&2
    exit 1
fi

exit 0
```

**How to run it**

```bash
chmod +x health-check.sh
./health-check.sh /etc
```

```text
=== System Quick Check ===
User   : alex
Host   : workstation
Date   : 2026-12-29 19:20:00
Target : /etc (184 entries)
```

> **Safety note:** Always double-quote variables (`"$TARGET_DIR"`) inside scripts, especially in file commands like `cp`, `mv`, or `rm`, to avoid word splitting and unexpected path expansions. Test new scripts on safe sample directories first.

---

[← Text Processing](../09-text-processing/README.md) | [Home](../README.md) | [Next: Services & systemd →](../11-services-and-systemd/README.md)
