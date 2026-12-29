# 08 — Storage and Disk Management

Commands for checking free disk space, finding large folders, inspecting block devices and partitions, mounting filesystems, and managing disk partitions safely.

## Quick Reference Table

| Command | Short Description | Example |
|---------|-------------------|---------|
| `df -h` | Show disk space usage of mounted filesystems | `df -h` |
| `du -sh` | Show total size of a file or directory | `du -sh /var/log/*` |
| `lsblk` | List disks, partitions, and mount points | `lsblk -f` |
| `mount` | Attach a filesystem/device to a directory | `sudo mount /dev/sdb1 /mnt/usb` |
| `umount` | Safely detach a mounted filesystem | `sudo umount /mnt/usb` |
| `fdisk` | View or edit disk partition tables | `sudo fdisk -l` |

---

### `df -h`

**Syntax**

```bash
df [options] [path]
```

**What it does**
Reports total, used, and available disk space on every mounted filesystem. Adding `-h` displays sizes in human-readable units (`M`, `G`, `T`) instead of raw 1K blocks.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-h` | Human-readable sizes (powers of 1024: `Gi`, `Mi`, shown as `G`, `M`). |
| `-T` | Include the filesystem type column (e.g., `ext4`, `xfs`, `tmpfs`). |
| `-i` | Show inode usage instead of disk bytes (helps when disk shows free space yet says "No space left"). |

**Example**

```bash
df -hT /
```

```text
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/nvme0n1p2 ext4  234G   48G  174G  22% /
```

---

### `du -sh`

**Syntax**

```bash
du [options] [path...]
```

**What it does**
Calculates how much disk space individual files or directories occupy. Use `-sh` to print a single human-readable summary total per argument rather than listing every nested file.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-s` | Summary only (show total for each specified path). |
| `-h` | Human-readable sizes (`K`, `M`, `G`). |
| `-d <n>` / `--max-depth=<n>` | Limit directory depth shown (e.g., `-d 1`). |

**Example**

```bash
du -sh /var/log/* 2>/dev/null | sort -h
```

```text
4.0K    /var/log/private
12M     /var/log/apt
148M    /var/log/journal
```

---

### `lsblk`

**Syntax**

```bash
lsblk [options]
```

**What it does**
Displays all block devices (SSDs, HDDs, USB drives, NVMe disks) and their partitions in a clean tree layout. It is read-only, so it is the safest first command to run before mounting or partitioning a disk.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-f` | Show filesystem type, label, UUID, and mount point. |
| `-o NAME,SIZE,TYPE,MOUNTPOINT` | Show only selected columns. |
| `-p` | Display full device paths (e.g., `/dev/sda1`). |

**Example**

```bash
lsblk -f
```

```text
NAME        FSTYPE LABEL UUID                                 MOUNTPOINTS
nvme0n1
├─nvme0n1p1 vfat         A1B2-C3D4                            /boot/efi
└─nvme0n1p2 ext4         8f3c...                              /
sdb
└─sdb1      ext4   data  9e4d...
```

---

### `mount`

**Syntax**

```bash
sudo mount [options] <device> <mount_point>
```

**What it does**
Attaches a disk partition or filesystem image to an existing directory (the mount point) so its files can be accessed there. Running `mount` with no arguments lists all currently mounted filesystems.

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-o ro` | Mount read-only (safe for inspecting or recovering data). |
| `-t <fstype>` | Explicitly specify filesystem type (e.g., `ext4`, `ntfs`, `vfat`). |
| `-a` | Mount all filesystems listed in `/etc/fstab` that aren't already mounted. |

**Example**

```bash
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
ls /mnt/usb
```

```text
backups  photos
```

*(Note: Manual mounts disappear after reboot. Add an entry to `/etc/fstab` using the UUID from `lsblk -f` for persistent mounts.)*

---

### `umount`

**Syntax**

```bash
sudo umount [options] <mount_point_or_device>
```

**What it does**
Flushes pending writes and safely detaches a mounted filesystem before disconnecting a USB drive or modifying partitions. Notice the spelling: **`umount`** (no `n` after `u`).

**Common flags/options**

| Flag | Description |
|------|-------------|
| `-l` | Lazy unmount: detach immediately from the directory tree, clean up when no longer busy. |
| `-f` | Force unmount (primarily for unresponsive network mounts like NFS). |

**Example**

```bash
sudo umount /mnt/usb
```

```text
(Safely unmounts `/mnt/usb`. If it says "target is busy", `cd` out of `/mnt/usb` or check open files with `lsof +f -- /mnt/usb`.)
```

> **Safety note:** Never physically unplug a drive before running `umount` — buffered writes may be lost and the filesystem can be corrupted.

---

### `fdisk`

**Syntax**

```bash
sudo fdisk -l [device]
sudo fdisk <device>
```

**What it does**
Lists disk partition tables (`-l`, read-only) or opens an interactive tool to create, resize, or delete partitions on a block device. Changes inside interactive mode are not written until you press `w`.

**Common flags/options & interactive keys**

| Flag / Key | Description |
|------------|-------------|
| `-l` | Read-only: list all disks and partition tables. |
| `p` (interactive) | Print the current partition table. |
| `n` (interactive) | Create a new partition. |
| `d` (interactive) | Delete a partition. |
| `w` (interactive) | Write changes to disk and exit. |
| `q` (interactive) | Quit **without** saving changes. |

**Example**

```bash
sudo fdisk -l /dev/sdb
```

```text
Disk /dev/sdb: 14.9 GiB, 16000000000 bytes
Device     Boot Start      End  Sectors  Size Id Type
/dev/sdb1        2048 31249999 31247952 14.9G 83 Linux
```

> **Safety note:** Writing wrong partition changes with `fdisk` (or running `dd` / `mkfs` on the wrong device) can **permanently wipe an entire drive**. Always verify the target device path with `lsblk` first, and back up important data beforehand.
>
> *(Bonus note on `dd`: When cloning or flashing ISOs with `dd if=image.iso of=/dev/sdX`, double- and triple-check `of=` because `dd` asks for no confirmation and overwrites raw bytes immediately.)*

---

[← Package Management](../07-package-management/README.md) | [Home](../README.md) | [Next: Text Processing →](../09-text-processing/README.md)
