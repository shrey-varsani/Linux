# Linux Command Reference

A clean, beginner-friendly, well-structured documentation repository for learning essential Linux commands — from basic navigation to networking, systemd services, and troubleshooting.

Each topic folder includes a **Quick Reference Table**, concise explanations, **syntax**, **common flags**, **practical examples** with expected output, and **safety notes** for destructive commands.

---

## Table of Contents

| # | Topic | Guide |
|---|-------|-------|
| 01 | Linux Basics | [Overview](./01-linux-basics/README.md) · [Basic Commands](./01-linux-basics/basic-commands.md) |
| 02 | File and Directory Management | [README.md](./02-file-and-directory-management/README.md) |
| 03 | User and Group Management | [README.md](./03-user-and-group-management/README.md) |
| 04 | File Permissions | [README.md](./04-file-permissions/README.md) |
| 05 | Process Management | [README.md](./05-process-management/README.md) |
| 06 | Networking | [README.md](./06-networking/README.md) |
| 07 | Package Management | [README.md](./07-package-management/README.md) |
| 08 | Storage and Disk Management | [README.md](./08-storage-and-disk-management/README.md) |
| 09 | Text Processing | [README.md](./09-text-processing/README.md) |
| 10 | Shell Scripting | [README.md](./10-shell-scripting/README.md) |
| 11 | Services and systemd | [README.md](./11-services-and-systemd/README.md) |
| 12 | Logs and Troubleshooting | [README.md](./12-logs-and-troubleshooting/README.md) |

### Recommended Learning Path

1. **Foundations** — Start with [01-linux-basics](./01-linux-basics/basic-commands.md), [02-file-and-directory-management](./02-file-and-directory-management/README.md), and [04-file-permissions](./04-file-permissions/README.md).
2. **System Awareness** — Continue with [03-user-and-group-management](./03-user-and-group-management/README.md), [05-process-management](./05-process-management/README.md), and [09-text-processing](./09-text-processing/README.md).
3. **Administration** — Move into [06-networking](./06-networking/README.md), [07-package-management](./07-package-management/README.md), and [08-storage-and-disk-management](./08-storage-and-disk-management/README.md).
4. **Automation & Operations** — Finish with [10-shell-scripting](./10-shell-scripting/README.md), [11-services-and-systemd](./11-services-and-systemd/README.md), and [12-logs-and-troubleshooting](./12-logs-and-troubleshooting/README.md).

---

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── 01-linux-basics/
│   ├── README.md
│   └── basic-commands.md
├── 02-file-and-directory-management/
│   └── README.md
├── 03-user-and-group-management/
│   └── README.md
├── 04-file-permissions/
│   └── README.md
├── 05-process-management/
│   └── README.md
├── 06-networking/
│   └── README.md
├── 07-package-management/
│   └── README.md
├── 08-storage-and-disk-management/
│   └── README.md
├── 09-text-processing/
│   └── README.md
├── 10-shell-scripting/
│   └── README.md
├── 11-services-and-systemd/
│   └── README.md
└── 12-logs-and-troubleshooting/
    └── README.md
```

---

## How to Contribute

Contributions that make these guides clearer, more accurate, or more useful for beginners are welcome!

### Contribution Steps

1. Fork this repository and create a new branch (e.g., `docs/add-rsync-command`).
2. Add your new command or improvement to the appropriate topic folder.
3. Update that file's **Quick Reference Table** (and the root `README.md` Table of Contents if adding a new file or topic).
4. Double-check all internal relative links and verify command syntax and examples on a Linux shell.
5. Open a pull request with a short description of what you added or updated.

### Standard Command Template

Please follow this Markdown template when adding a new command so the documentation stays consistent:

````markdown
### `command-name`

**Syntax**

```bash
command-name [options] <arguments>
```

**What it does**
Brief 1–2 sentence explanation in plain, beginner-friendly language.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-a` | Explain what `-a` does. |
| `-v` | Explain what `-v` does. |

**Example**

```bash
command-name -a target
```

```text
Expected output or a brief explanation of the result.
```

> **Safety note:** Include this callout only if the command can overwrite, delete, or break data/system state (e.g., `rm -rf`, `chmod 777`, `dd`, `kill -9`).
````
