# 11 — Services and systemd

Managing background services (daemons) such as `ssh`, `nginx`, or `docker` using `systemctl`, and checking boot performance with `systemd-analyze`.

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `systemctl status` | Check whether a service is running and recent logs | `systemctl status ssh` |
| `systemctl start` | Start a service immediately | `sudo systemctl start nginx` |
| `systemctl stop` | Stop a running service | `sudo systemctl stop nginx` |
| `systemctl restart` | Stop and start a service (applies config changes) | `sudo systemctl restart nginx` |
| `systemctl enable` | Start a service automatically at boot | `sudo systemctl enable --now nginx` |
| `systemctl disable` | Prevent a service from starting automatically at boot | `sudo systemctl disable nginx` |
| `systemd-analyze` | Inspect boot time and slow startup units | `systemd-analyze blame` |

---

### `systemctl`

`systemctl` is the primary tool for controlling `systemd` — the init system and service manager used on most modern Linux distributions (Ubuntu, Debian, Fedora, RHEL, Arch).

#### `systemctl status`

**Syntax**

```bash
systemctl status <service>
```

**What it does**
Shows whether a service is `active (running)`, `inactive (dead)`, or `failed`, whether it is enabled at boot, its main PID, memory usage, and the last few log lines. No `sudo` is needed just to read status.

**Example**

```bash
systemctl status ssh
```

```text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-29 08:00:12 UTC; 4h ago
   Main PID: 650 (sshd)
     Memory: 4.2M
```

---

#### `systemctl start` / `stop` / `restart`

**Syntax**

```bash
sudo systemctl <start|stop|restart|reload> <service>
```

**What it does**
Controls the **current** running state of a service without changing whether it starts automatically on the next reboot. Use `reload` (when supported) to re-read configuration files without dropping active connections.

**Common actions**

| Action | Description |
|--------|-------------|
| `start` | Starts the service now. |
| `stop` | Stops the service now. |
| `restart` | Stops and immediately starts the service again. |
| `reload` | Reloads configuration files gracefully without full downtime. |
| `reload-or-restart` | Reloads if supported; otherwise restarts. |

**Example**

```bash
sudo systemctl restart nginx
sudo systemctl is-active nginx
```

```text
active
```

> **Safety note:** Stopping or restarting critical services (like `ssh` on a remote server) can disconnect you or cause downtime. Always validate configuration files first when possible (e.g., `sudo nginx -t` before restarting `nginx`).

---

#### `systemctl enable` / `disable`

**Syntax**

```bash
sudo systemctl <enable|disable> [options] <service>
```

**What it does**
Controls whether a service starts **automatically when the system boots**. By itself, `enable` does not start a stopped service right away, and `disable` does not stop a running one — add `--now` to do both at once.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `--now` | Also immediately `start` (with `enable`) or `stop` (with `disable`). |
| `is-enabled <svc>` | Prints `enabled`, `disabled`, or `static`. |

**Example**

```bash
sudo systemctl enable --now docker
sudo systemctl is-enabled docker
```

```text
enabled
```

---

### Helpful Service Discovery Commands

| Command | Purpose |
|---------|---------|
| `systemctl list-units --type=service --state=running` | List all currently running services. |
| `systemctl --failed` | List services that failed to start. |
| `sudo systemctl daemon-reload` | Reload systemd unit files after editing or adding a `.service` file. |
| `systemctl cat <service>` | View the exact unit file definition for a service. |

---

### `systemd-analyze`

**Syntax**

```bash
systemd-analyze [command]
```

**What it does**
Measures how long the system took to boot and identifies which services contributed the most to startup time. Great for diagnosing slow boots.

**Common subcommands**

| Subcommand | Description |
|------------|-------------|
| *(none)* | Prints total boot time broken down by firmware, loader, kernel, and userspace. |
| `blame` | Lists services sorted from slowest to fastest startup time. |
| `critical-chain` | Shows the chain of time-critical units delaying the boot target. |

**Example**

```bash
systemd-analyze
systemd-analyze blame | head -n 5
```

```text
Startup finished in 3.214s (kernel) + 8.402s (userspace) = 11.616s
graphical.target reached after 8.390s in userspace.

2.812s NetworkManager-wait-online.service
1.405s docker.service
0.612s snapd.service
0.420s systemd-journald.service
0.210s ssh.service
```

---

[← Shell Scripting](../10-shell-scripting/README.md) | [Home](../README.md) | [Next: Logs & Troubleshooting →](../12-logs-and-troubleshooting/README.md)
