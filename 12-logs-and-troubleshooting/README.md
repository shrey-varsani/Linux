# 12 — Logs and Troubleshooting

How to inspect systemd journal logs with `journalctl`, browse classic log files in `/var/log/`, check kernel/hardware messages with `dmesg`, and follow a repeatable troubleshooting checklist.

## Quick Reference Table

| Command / Path | Short Description | Example |
|----------------|-------------------|---------|
| `journalctl` | Query logs collected by `systemd-journald` | `journalctl -b -p err` |
| `journalctl -u <svc> -f` | Follow live logs for a specific service | `journalctl -u nginx -f` |
| `journalctl -p <level>` | Filter logs by severity/priority level | `journalctl -p warning` |
| `/var/log/` | Standard directory for traditional plain-text logs | `ls -lh /var/log/` |
| `dmesg` | View kernel ring buffer (boot & hardware messages) | `dmesg -T --level=err,warn` |

---

### `journalctl`

**Syntax**

```bash
journalctl [options]
```

**What it does**
Queries structured logs stored by `systemd-journald` across services, the kernel, and boot sessions. Press `Space`/arrows to scroll, `/` to search, and `q` to quit (or `Ctrl + C` when using `-f`).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-u <service>` | Show logs only for a specific systemd unit (e.g., `-u ssh`). |
| `-f` | Follow new log entries live (like `tail -f`). |
| `-b` | Show logs from the current boot only (`-b -1` for the previous boot). |
| `-n <num>` | Show the most recent `<num>` lines. |
| `-p <priority>` | Filter by minimum severity level (includes that level and worse). |
| `--since "1 hour ago"` | Filter by relative or absolute timestamp (e.g., `"2026-12-29 10:00"`). |
| `-xe` | Jump to the end with extra explanatory notes (helpful after a failed service). |

**Priority levels for `-p`**

| Number | Name | Meaning |
|--------|------|---------|
| `0` | `emerg` | System is unusable |
| `1` | `alert` | Action must be taken immediately |
| `2` | `crit` | Critical conditions |
| `3` | `err` | Error conditions |
| `4` | `warning` | Warning conditions |
| `5` | `notice` | Normal but significant condition |
| `6` | `info` | Informational messages |
| `7` | `debug` | Debug-level messages |

**Examples**

```bash
# Follow live logs for a specific service
sudo journalctl -u nginx -f

# Show only errors (and worse) from the current boot
sudo journalctl -b -p err --no-pager
```

```text
Dec 29 10:15:02 server nginx[912]: bind() to 0.0.0.0:80 failed (98: Address already in use)
```

---

### `/var/log/`

**Syntax (inspection)**

```bash
ls -lh /var/log/
tail -n 50 /var/log/syslog
```

**What it does**
The traditional Linux directory where applications and system daemons store plain-text log files (often rotated/compressed into `.1`, `.gz` files by `logrotate`).

**Common log files**

| File | What It Contains |
|------|------------------|
| `/var/log/syslog` (Debian/Ubuntu) | General system and service messages. |
| `/var/log/messages` (RHEL/Fedora) | General system messages (equivalent of `syslog`). |
| `/var/log/auth.log` (Debian/Ubuntu) | Logins, `sudo` usage, and SSH authentication attempts. |
| `/var/log/secure` (RHEL/Fedora) | Authentication and security events. |
| `/var/log/nginx/` | Web server `access.log` and `error.log` (if installed). |
| `/var/log/apt/` | Package install/upgrade history on Debian/Ubuntu. |

**Example**

```bash
sudo grep -i "failed password" /var/log/auth.log | tail -n 5
```

```text
Dec 29 11:02:14 server sshd[2411]: Failed password for invalid user admin from 198.51.100.7 port 52412 ssh2
```

*(Tip: Use `zgrep` to search rotated `.gz` log files without manually extracting them.)*

---

### `dmesg`

**Syntax**

```bash
sudo dmesg [options]
```

**What it does**
Reads the kernel ring buffer, showing low-level boot, driver, disk, USB, network link, and out-of-memory (OOM) killer messages. Essential when diagnosing hardware problems or crashes.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-T` | Show human-readable timestamps instead of seconds since boot. |
| `--level=err,warn` | Filter to error and warning messages only. |
| `-w` | Watch/follow new kernel messages live (plug in a USB drive to see it!). |
| `-H` | Human-readable colorized paged output. |

**Example**

```bash
sudo dmesg -T --level=err,warn | tail -n 10
```

```text
[Tue Dec 29 08:00:05 2026] nvme 0000:01:00.0: platform quirk: setting simple suspend
[Tue Dec 29 10:41:22 2026] usb 1-2: device descriptor read/64, error -71
```

*(Note: On newer distributions, `sudo journalctl -k -b` shows the same kernel messages for the current boot.)*

---

## Quick Troubleshooting Checklist

When something breaks on a Linux machine, work through these steps in order:

1. **Check disk space and memory** (full disks cause surprisingly cryptic errors)
   ```bash
   df -h && free -h
   ```
2. **Check failed services and the specific service status**
   ```bash
   systemctl --failed
   systemctl status <service>
   ```
3. **Read recent service and system error logs**
   ```bash
   sudo journalctl -u <service> -n 50 --no-pager
   sudo journalctl -b -p err --no-pager
   ```
4. **Verify running processes and resource hogs**
   ```bash
   ps aux | grep <service>
   top   # or htop
   ```
5. **Check open ports, IP addresses, and connectivity**
   ```bash
   sudo ss -tulnp
   ip -br addr
   ping -c 3 8.8.8.8
   ```
6. **Check DNS resolution** (if IPs ping fine but domain names fail)
   ```bash
   dig +short example.com
   ```
7. **Check file permissions & ownership** (for "Permission denied" errors)
   ```bash
   ls -la /path/to/file_or_dir
   ```
8. **Check kernel/hardware/OOM events** (for sudden crashes or missing devices)
   ```bash
   sudo dmesg -T --level=err,warn | tail -n 20
   ```

---

[← Services & systemd](../11-services-and-systemd/README.md) | [Home](../README.md)
