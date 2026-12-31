# 06 — Networking

A compact, scenario-based guide to the core Linux networking commands.

| Command | Purpose |
|---------|---------|
| `ip` | View/configure interfaces, IPs, and routes (replaces `ifconfig`) |
| `hostname -I` | Quickly print the machine's local IP(s) |
| `curl ifconfig.me` | Print your public IP address |
| `ping` | Test reachability and latency |
| `host` / `dig` | Quick / detailed DNS lookups |
| `ss -tulnp` | List listening TCP/UDP ports and processes (modern `netstat`) |
| `netstat -tulnp` | Legacy tool for listening ports and connections |
| `ssh` | Open an encrypted shell on a remote machine |
| `scp` | Securely copy files between hosts over SSH |

---

## Scenario 1: Your Website Isn't Loading — Debug Step by Step

Start from your own machine and work outward to the app.

1. **Check your network interface and local IP**
   ```bash
   ip -br addr        # brief status of all interfaces (use `ip r` for routes)
   hostname -I        # just the local IP address(es), easy to copy or script
   ```
   If the interface is `DOWN` or has no IP, fix that first before testing anything else.

2. **Confirm your public IP and internet connectivity**
   ```bash
   curl -s -4 ifconfig.me; echo   # public IP visible outside your router/NAT
   ping -c 4 8.8.8.8              # stop after 4 packets; 0% loss = internet works
   ```
   If `ping` fails, it's a routing, firewall, or ISP issue rather than DNS.

3. **Check DNS resolution**
   ```bash
   host example.com                    # quick human-readable lookup
   dig +short @1.1.1.1 example.com A   # test against a specific DNS resolver
   ```
   Use `dig +trace example.com` or swap `A` for `MX`/`TXT`/`CNAME` when debugging propagation. *(Install `dnsutils` on Debian/Ubuntu or `bind-utils` on Fedora/RHEL if missing.)*

4. **Verify the service is actually listening on the server**
   ```bash
   sudo ss -tulnp       # TCP/UDP, listening, numeric ports, process/PID
   sudo netstat -tulnp  # legacy equivalent (requires `net-tools`)
   ```
   Look for your app (e.g., `nginx` on `0.0.0.0:80`). If it only binds to `127.0.0.1`, external traffic can't reach it.

---

## Scenario 2: Deploy a Backup to a Remote Server and Verify It

You have a local archive (`backup.tar.gz`) that needs to go to a remote Linux server on custom SSH port `2222`.

1. **Copy the file securely to the server**
   ```bash
   scp -P 2222 -i ~/.ssh/id_ed25519 backup.tar.gz alex@192.168.1.20:/home/alex/
   ```
   Add `-r` to copy directories recursively, or `-p` to preserve timestamps and permissions.

2. **Log in to verify it (and run remote checks)**
   ```bash
   ssh -p 2222 -i ~/.ssh/id_ed25519 alex@192.168.1.20
   ```
   Once connected, you can inspect the uploaded file or run Scenario 1 checks (`ss -tulnp`, `ip -br addr`) on the remote host. Add `-v` if login fails, or `-L 8080:localhost:80` to forward a remote port locally.

---

## Quick Gotchas

- **`ssh -p` vs `scp -P`:** lowercase `-p` sets the port in `ssh`; uppercase `-P` sets the port in `scp`.
- **Silent overwrites:** `scp` overwrites destination files with the same name without asking.
- **Don't cut your own SSH session:** avoid taking interfaces down (`ip link set ... down`) or deleting the default route on a remote server.

---

[← Process Management](../05-process-management/README.md) | [Home](../README.md) | [Next: Package Management →](../07-package-management/README.md)
