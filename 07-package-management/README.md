# 07 — Package Management

How to install, update, inspect, and remove software on Debian/Ubuntu systems using `apt` and `dpkg`, plus quick equivalents for Fedora/RHEL (`dnf`/`yum`).

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `apt update` | Refresh local list of available packages | `sudo apt update` |
| `apt upgrade` | Upgrade all installed packages to newer versions | `sudo apt upgrade -y` |
| `apt install` | Install one or more packages | `sudo apt install htop curl` |
| `apt remove` | Uninstall a package (keeps config files) | `sudo apt remove nginx` |
| `dpkg -i` | Install a local `.deb` package file | `sudo dpkg -i app.deb` |
| `dpkg -l` | List installed packages | `dpkg -l \| grep nginx` |
| `dnf` / `yum` | Package managers for Fedora / RHEL / CentOS | `sudo dnf install htop` |

---

### `apt`

`apt` (Advanced Package Tool) is the high-level package manager on Debian, Ubuntu, Linux Mint, and derivatives. It downloads packages from configured repositories and resolves dependencies automatically.

#### `apt update`

**Syntax**

```bash
sudo apt update
```

**What it does**
Downloads the latest package metadata and version lists from configured repositories. It does **not** install or upgrade any software by itself — run it before installing or upgrading.

**Example**

```bash
sudo apt update
```

```text
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Fetched 1,420 kB in 2s (710 kB/s)
12 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

---

#### `apt upgrade`

**Syntax**

```bash
sudo apt upgrade [options]
```

**What it does**
Upgrades all currently installed packages to their latest available versions (based on the list fetched by `apt update`).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-y` | Automatically answer **yes** to confirmation prompts (great for scripts, use cautiously interactively). |
| `-s` | Simulate / dry-run without changing anything on the system. |

**Example**

```bash
sudo apt update && sudo apt upgrade -y
```

```text
Reading package lists... Done
Building dependency tree... Done
12 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
```

> **Safety note:** The `-y` flag skips manual review of what will be upgraded or removed. Review changes first on production servers (or run with `-s` to simulate).

---

#### `apt install`

**Syntax**

```bash
sudo apt install [options] <package...>
```

**What it does**
Downloads and installs the requested package(s) along with any required dependencies.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-y` | Automatically confirm installation prompts. |
| `--no-install-recommends` | Skip optional recommended packages to keep installs minimal. |
| `./file.deb` | Install a local `.deb` file and automatically pull its dependencies. |

**Example**

```bash
sudo apt install -y tree htop
```

```text
Setting up tree (2.1.1-2) ...
Setting up htop (3.3.0-4) ...
```

---

#### `apt remove`

**Syntax**

```bash
sudo apt remove [options] <package...>
```

**What it does**
Uninstalls a package while leaving its configuration files intact in case you reinstall it later. Use `sudo apt purge <package>` to delete config files too, and `sudo apt autoremove` to clean up unused dependencies.

**Common flags/options**

| Flag / Subcommand | Description |
|-------------------|-------------|
| `apt remove <pkg>` | Remove package binaries, keep config files. |
| `apt purge <pkg>` | Remove package binaries **and** config files. |
| `apt autoremove` | Remove dependencies that are no longer needed by any package. |
| `-y` | Skip confirmation prompts. |

**Example**

```bash
sudo apt remove nginx
sudo apt autoremove
```

```text
Removing nginx (1.24.0-2ubuntu7) ...
0 upgraded, 0 newly installed, 1 to remove.
```

> **Safety note:** Always read the list of packages `apt remove` or `apt autoremove` plans to uninstall before confirming, especially when using `-y`.

---

### `dpkg`

**Syntax**

```bash
dpkg [options] <package_or_file>
```

**What it does**
The low-level package manager underneath `apt` on Debian/Ubuntu systems. It installs, removes, and inspects individual `.deb` files directly, but does **not** automatically download missing dependencies from the internet.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-i <file.deb>` | Install a local `.deb` file. |
| `-r <pkg>` | Remove an installed package (keep configs). |
| `-P <pkg>` | Purge a package and its config files. |
| `-l [pattern]` | List installed packages (optionally filtered by pattern). |
| `-L <pkg>` | List all files installed by `<pkg>`. |
| `-S <path>` | Show which installed package owns a specific file path. |

**Example**

```bash
sudo dpkg -i mytool_1.0_amd64.deb
sudo apt -f install    # Fix any missing dependencies afterward
```

```text
Selecting previously unselected package mytool.
Unpacking mytool (1.0) ...
Setting up mytool (1.0) ...
```

*(Tip: On modern Debian/Ubuntu, `sudo apt install ./mytool_1.0_amd64.deb` is often easier because it resolves dependencies in one step.)*

---

## Equivalents for `dnf` / `yum` (Fedora, RHEL, CentOS, AlmaLinux, Rocky)

Red Hat-based distributions use `.rpm` packages managed by `dnf` (modern) or `yum` (older systems). `dnf` automatically refreshes metadata when needed.

| Task | Debian / Ubuntu (`apt`) | Fedora / RHEL (`dnf` / `yum`) |
|------|-------------------------|-------------------------------|
| Refresh package metadata | `sudo apt update` | `sudo dnf check-update` |
| Upgrade all packages | `sudo apt upgrade` | `sudo dnf upgrade` (or `yum update`) |
| Install a package | `sudo apt install git` | `sudo dnf install git` |
| Install auto-confirm | `sudo apt install -y git` | `sudo dnf install -y git` |
| Remove a package | `sudo apt remove git` | `sudo dnf remove git` |
| Search for a package | `apt search git` | `dnf search git` |
| Remove unused dependencies | `sudo apt autoremove` | `sudo dnf autoremove` |
| List installed packages | `dpkg -l` | `dnf list installed` (or `rpm -qa`) |
| Install a local package file | `sudo dpkg -i pkg.deb` | `sudo dnf install ./pkg.rpm` (or `rpm -i`) |

---

[← Networking](../06-networking/README.md) | [Home](../README.md) | [Next: Storage & Disk Management →](../08-storage-and-disk-management/README.md)
