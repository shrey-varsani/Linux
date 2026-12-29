# 06 — Networking

Commands for viewing IP addresses, testing connectivity, inspecting open ports, querying DNS records, connecting remotely with SSH, and copying files securely over the network.

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `ip` | View/configure network interfaces, IPs, and routes | `ip addr show` |
| `hostname -I` | Print the machine's local IP address(es) | `hostname -I` |
| `curl ifconfig.me` | Print your public (external) IP address | `curl ifconfig.me` |
| `ping` | Test network reachability and latency | `ping -c 4 8.8.8.8` |
| `ss -tulnp` | List listening TCP/UDP ports and processes | `sudo ss -tulnp` |
| `netstat` | Legacy tool to view network connections and ports | `netstat -tulnp` |
| `host` | Simple DNS lookup utility | `host example.com` |
| `dig` | Detailed DNS lookup and troubleshooting tool | `dig +short example.com` |
| `scp` | Securely copy files between hosts over SSH | `scp file.txt user@host:/tmp/` |
| `ssh` | Connect securely to a remote Linux machine | `ssh user@192.168.1.20` |

---

### `ip`

**Syntax**

```bash
ip [options] <object> [command]
```

**What it does**
The modern standard tool for inspecting and managing network interfaces (`addr` / `link`) and routing tables (`route`). It replaces older commands like `ifconfig` and `route`.

**Common subcommands & flags**

| Command / Flag | Description |
|----------------|-------------|
| `ip a` / `ip addr` | Show IP addresses assigned to all interfaces. |
| `ip r` / `ip route` | Show the kernel routing table (including default gateway). |
| `ip link show` | Show interface status (UP/DOWN) and MAC addresses. |
| `-c` | Colorize output for easier reading. |
| `-br` | Brief one-line-per-interface summary. |

**Example**

```bash
ip -br addr
```

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.1.25/24
```

> **Safety note:** Modifying interfaces or deleting routes (e.g., `ip link set eth0 down` or `ip route del default`) on a remote server can immediately drop your SSH connection.

---

### `hostname -I`

**Syntax**

```bash
hostname -I
```

**What it does**
Quickly prints all non-loopback IP addresses assigned to the host, separated by spaces. Much easier to read and script than parsing full `ip addr` output.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-I` | Show all assigned network IP addresses (skips `127.0.0.1`). |
| `-i` | Show IP address resolved from the hostname. |
| `-f` | Show the Fully Qualified Domain Name (FQDN). |

**Example**

```bash
hostname -I
```

```text
192.168.1.25
```

---

### `curl ifconfig.me`

**Syntax**

```bash
curl [options] ifconfig.me
```

**What it does**
Sends an HTTP request to `ifconfig.me` and prints the **public IP address** that external servers see for your network (useful when behind home/office NAT).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-s` | Silent mode (hides progress bar). |
| `-4` / `-6` | Force IPv4 or IPv6 lookup. |

**Example**

```bash
curl -s -4 ifconfig.me; echo
```

```text
203.0.113.42
```

*(Note: Requires internet access and returns your router/NAT's public IP, not your private LAN IP.)*

---

### `ping`

**Syntax**

```bash
ping [options] <host_or_ip>
```

**What it does**
Sends ICMP echo requests to a host to check if it is reachable and measure round-trip latency and packet loss. On Linux, `ping` runs continuously until you stop it with `Ctrl + C` or pass `-c`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-c <count>` | Stop after sending `<count>` packets. |
| `-i <sec>` | Wait `<sec>` seconds between packets. |
| `-4` / `-6` | Force IPv4 or IPv6. |

**Example**

```bash
ping -c 3 8.8.8.8
```

```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=118 time=12.4 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=118 time=11.9 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=118 time=12.1 ms

--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

---

### `ss -tulnp`

**Syntax**

```bash
sudo ss -tulnp
```

**What it does**
The modern replacement for `netstat` that lists all **listening TCP and UDP sockets** along with their port numbers and owning processes. Essential for verifying whether a server (like Nginx, SSH, or a database) is listening on the right interface and port.

**What the flags mean**

| Flag | Description |
|------|-------------|
| `-t` | Show TCP sockets. |
| `-u` | Show UDP sockets. |
| `-l` | Show only **listening** sockets. |
| `-n` | Show numeric port numbers (skip slow service-name lookups). |
| `-p` | Show the process name and PID (requires `sudo` for other users' processes). |

**Example**

```bash
sudo ss -tulnp
```

```text
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
tcp   LISTEN 0      128          0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=650,fd=3))
tcp   LISTEN 0      511          0.0.0.0:80        0.0.0.0:*    users:(("nginx",pid=912,fd=6))
```

---

### `netstat`

**Syntax**

```bash
netstat [options]
```

**What it does**
The classic (deprecated) utility for displaying listening ports, active connections, and routing tables. It is largely replaced by `ss`, and on many modern distros requires installing `net-tools`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-tulnp` | Listening TCP/UDP ports, numeric, with process name/PID. |
| `-r` | Display the kernel routing table (prefer `ip route`). |
| `-s` | Show summary statistics per protocol. |

**Example**

```bash
sudo netstat -tulnp
```

```text
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      650/sshd
```

---

### `host`

**Syntax**

```bash
host [options] <domain_or_ip>
```

**What it does**
Performs a quick, human-readable DNS lookup to resolve a domain name to an IP address (or vice versa for a reverse lookup).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-t <type>` | Query a specific record type (`A`, `AAAA`, `MX`, `TXT`, `NS`). |
| `-a` | Query all available DNS records (verbose). |

**Example**

```bash
host example.com
```

```text
example.com has address 93.184.216.34
example.com has IPv6 address 2606:2800:220:1:248:1893:25c8:1946
```

---

### `dig`

**Syntax**

```bash
dig [@server] <domain> [record_type] [options]
```

**What it does**
Performs detailed DNS queries and returns full response sections (answer, authority, TTL, query time, and DNS server used). It is the go-to tool for debugging DNS propagation and misconfigurations.

**Common flags/options**

| Option | Description |
|--------|-------------|
| `+short` | Print only the final answer (IP/value). |
| `+trace` | Trace DNS resolution step-by-step from root servers. |
| `@1.1.1.1` | Query a specific DNS resolver instead of the system default. |
| `MX` / `TXT` / `CNAME` | Request a specific DNS record type. |

**Example**

```bash
dig +short @1.1.1.1 example.com A
```

```text
93.184.216.34
```

*(Note: Install `dnsutils` on Debian/Ubuntu or `bind-utils` on Fedora/RHEL if `dig` or `host` is missing.)*

---

### `scp`

**Syntax**

```bash
scp [options] <source> <destination>
```

**What it does**
Copies files or directories securely between your local machine and a remote server over SSH. Paths on remote machines use the format `user@host:/path/to/file`.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-r` | Copy directories recursively. |
| `-P <port>` | Specify a custom SSH port (note the capital `-P`). |
| `-i <keyfile>` | Use a specific SSH private key. |
| `-p` | Preserve modification times and file permissions. |

**Example**

```bash
scp -i ~/.ssh/id_ed25519 backup.tar.gz alex@192.168.1.20:/home/alex/
```

```text
backup.tar.gz                                 100%   42MB  14.2MB/s   00:03
```

> **Safety note:** `scp` silently overwrites destination files with the same name. Double-check the destination path before running.

---

### `ssh`

**Syntax**

```bash
ssh [options] <user>@<host> [command]
```

**What it does**
Opens an encrypted remote shell session (or runs a single remote command) on another machine over TCP port `22` by default.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-p <port>` | Connect to a custom SSH port (lowercase `-p`). |
| `-i <keyfile>` | Authenticate using a specific private key file. |
| `-L <local>:<dest>:<port>` | Set up local port forwarding (SSH tunnel). |
| `-v` | Verbose output for troubleshooting connection/auth issues. |

**Example**

```bash
ssh -p 2222 alex@192.168.1.20
```

```text
Welcome to Ubuntu 24.04 LTS (GNU/Linux 6.8.0-49-generic x86_64)
alex@server:~$
```

---

[← Process Management](../05-process-management/README.md) | [Home](../README.md) | [Next: Package Management →](../07-package-management/README.md)
