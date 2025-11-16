# AWS AMI to Local VMDK - Complete Runbook

This is a single end-to-end runbook that covers everything from exporting your AWS AMI to S3, downloading the exported .vmdk, converting it to a plain VMDK suitable for local hypervisors, injecting a local password (no SSH key), and cleaning up. It ends with simple steps to run the VM in VMware (Player/Workstation).

I included ready-to-run scripts (`setup_vm.sh` and `cleanup_vm.sh`) and all commands you will need.

## Assumptions / Variables Used in Examples

- **AMI ID:** `ami-<some-ami-id>`
- **S3 bucket:** `ami-backups-november`
- **Export task id shown in examples:** `export-ami-<some-ami-id>` (your task id may differ)
- Working on Linux (Ubuntu/Debian style commands). Adjust package manager for other distros.
- You want to inject a password for a user (no SSH key injection).

---

## 1 — Export AMI from AWS to S3

### Create S3 bucket (if not already):

```bash
aws s3 mb s3://ami-backups-november
```

### Start export (example uses VMDK format):

```bash
aws ec2 export-image \
  --image-id ami-<some-ami-id> \
  --disk-image-format VMDK \
  --s3-export-location S3Bucket=ami-backups-november,S3Prefix=exports/
```

This returns a JSON with `"ExportImageTaskId"` (example `export-ami-<some-ami-id>`) and initial status.

### Poll for progress:

```bash
aws ec2 describe-export-image-tasks \
  --export-image-task-ids export-ami-<some-ami-id> \
  --query "ExportImageTasks[0].[Status,Progress,StatusMessage]" \
  --output text
```

Keep running until Status becomes `completed` (and usually Progress reaches 100). Typical status messages: `validating`, `preparing`, `converting`, `completed`.

---

## 2 — Locate Exported VMDK in S3 and Download

### List exported files:

```bash
aws s3 ls s3://ami-backups-november/exports/
```

You should see a `.vmdk` file (example: `export-ami-<some-ami-id>.vmdk`).

### Download the VMDK locally:

```bash
aws s3 cp s3://ami-backups-november/exports/export-ami-<some-ami-id>.vmdk ~/Downloads/
```

If it's large, consider using `--expected-size` to enable multipart/resumable behavior:

```bash
aws s3 cp s3://ami-backups-november/exports/export-ami-<some-ami-id>.vmdk ~/Downloads/ --expected-size 85899345920
```

(Replace the numeric size with the actual file size in bytes from `aws s3 ls` output.)

---

## 3 — Convert the VMDK to a Plain/Compatible VMDK (Recommended)

Some exported VMDKs are stream-optimized and may not be directly importable into VMware/VirtualBox. Convert to a plain VMDK:

### Install qemu-img if missing:

```bash
sudo apt update
sudo apt install -y qemu-utils
```

### Convert:

```bash
qemu-img convert -p -O vmdk ~/Downloads/export-ami-<some-ami-id>.vmdk ~/Downloads/aws-ami-fixed.vmdk
```

`-p` shows progress. Output file: `~/Downloads/aws-ami-fixed.vmdk`.

### Alternate: if you plan to use KVM/virt-manager/GNOME Boxes later, convert to qcow2:

```bash
qemu-img convert -p -O qcow2 ~/Downloads/export-ami-<some-ami-id>.vmdk ~/Downloads/aws-ami.qcow2
```

---

## 4 — Inject a Local Password into the Image (Mount & Chroot Method)

This injects a password for a given username inside the image filesystem (no SSH keys). The script below assumes root partition is `/dev/nbd0p1`. If your root partition is different, change `ROOT_PART` accordingly.

### A. setup_vm.sh — Ready-to-Run Script (Password Only)

Save the script below as `setup_vm.sh` and `chmod +x setup_vm.sh`. Run it with sudo.

```bash
#!/bin/bash
# ==========================================================
# Script: setup_vm.sh
# Purpose: Convert VMDK -> attach -> mount -> chroot -> set password
# Usage: sudo ./setup_vm.sh <input-vmdk> <output-vmdk> <username> <password>
# Example:
#   sudo ./setup_vm.sh export-ami-<some-ami-id>.vmdk aws-ami-fixed.vmdk ubuntu MyPass123
# ==========================================================

set -euo pipefail

if [ "$#" -ne 4 ]; then
  echo "Usage: sudo $0 <input-vmdk> <output-vmdk> <username> <password>"
  exit 1
fi

INPUT_VMDK="$1"
OUTPUT_VMDK="$2"
USERNAME="$3"
PASSWORD="$4"

echo "==> Step 1: Convert AWS stream-optimized VMDK to plain VMDK (if needed)…"
qemu-img convert -p -O vmdk "$INPUT_VMDK" "$OUTPUT_VMDK"

echo "==> Step 2: Load nbd module and attach the VMDK..."
sudo modprobe nbd max_part=16
sudo qemu-nbd --connect=/dev/nbd0 "$OUTPUT_VMDK"

# Let kernel settle partitions
sleep 1
echo "==> Current block devices:"
lsblk

# Default root partition - EDIT if different
ROOT_PART="/dev/nbd0p1"
MOUNT_POINT="/mnt/vmdk_root"

if [ ! -b "$ROOT_PART" ]; then
  echo "ERROR: expected block device $ROOT_PART not found. Run lsblk and set ROOT_PART accordingly in the script."
  sudo qemu-nbd --disconnect /dev/nbd0 || true
  exit 2
fi

echo "==> Step 3: Mount root partition to $MOUNT_POINT..."
sudo mkdir -p "$MOUNT_POINT"
sudo mount "$ROOT_PART" "$MOUNT_POINT"

echo "==> Step 4: Bind /dev, /proc, /sys, /run into chroot (required for many tools)..."
sudo mount --bind /dev  "$MOUNT_POINT/dev"
sudo mount --bind /proc "$MOUNT_POINT/proc"
sudo mount --bind /sys  "$MOUNT_POINT/sys"
# /run can be helpful for systemd-related cmds inside chroot
if [ -d /run ]; then
  sudo mount --bind /run "$MOUNT_POINT/run"
fi

echo "==> Step 5: Ensure user exists (if not, create) and set password inside chroot..."
# If the username exists, chpasswd will change password. If not, create user.
sudo chroot "$MOUNT_POINT" /bin/bash -e <<EOF
set -e
if id "$USERNAME" >/dev/null 2>&1; then
  echo "User $USERNAME exists. Changing password."
else
  echo "User $USERNAME does not exist. Creating user."
  useradd -m -s /bin/bash "$USERNAME"
fi
echo "$USERNAME:$PASSWORD" | chpasswd
# Ensure home and shell perms
home_dir=\$(eval echo "~$USERNAME")
mkdir -p "\$home_dir"
chown "$USERNAME":"$USERNAME" "\$home_dir"
chmod 700 "\$home_dir"
EOF

echo "==> Step 6: Sync filesystem and exit chroot..."
sync

echo "==> Setup complete. Run ./cleanup_vm.sh to unmount and disconnect NBD when ready."
```

### How to run:

```bash
sudo ./setup_vm.sh ~/Downloads/export-ami-<some-ami-id>.vmdk ~/Downloads/aws-ami-fixed.vmdk ubuntu MyPass123
```

The script converts (if needed), attaches the VMDK as `/dev/nbd0`, mounts `nbd0p1` at `/mnt/vmdk_root`, binds `/dev`, `/proc`, `/sys`, (and `/run`) and chroots to set or create the user and set the password.

**Important:** if `lsblk` shows the root partition is `/dev/nbd0p2` (or something else), edit the script variable `ROOT_PART` before mounting.

### B. cleanup_vm.sh — Unmount & Disconnect Safely

Save as `cleanup_vm.sh`, `chmod +x cleanup_vm.sh`, and run with sudo when finished.

```bash
#!/bin/bash
# ==========================================================
# Script: cleanup_vm.sh
# Purpose: Safely unmount and disconnect nbd after setup
# Usage: sudo ./cleanup_vm.sh
# ==========================================================

set -euo pipefail

MOUNT_POINT="/mnt/vmdk_root"

echo "==> Unmount bind mounts (if present)..."
sudo umount -lf "$MOUNT_POINT/dev" 2>/dev/null || true
sudo umount -lf "$MOUNT_POINT/proc" 2>/dev/null || true
sudo umount -lf "$MOUNT_POINT/sys" 2>/dev/null || true
sudo umount -lf "$MOUNT_POINT/run" 2>/dev/null || true

echo "==> Unmount root filesystem..."
sudo umount -lf "$MOUNT_POINT" 2>/dev/null || true

echo "==> Disconnect nbd device..."
sudo qemu-nbd --disconnect /dev/nbd0 2>/dev/null || true

echo "==> Cleanup complete."
```

### Run cleanup:

```bash
sudo ./cleanup_vm.sh
```

---

## 5 — Import / Run in VMware Workstation / Player

VMware reads `.vmdk` directly (the `aws-ami-fixed.vmdk` created above). Steps:

1. Open VMware Player or Workstation.

2. **Create a new virtual machine:**
   - Select "I will install the operating system later" (or "Create a new virtual machine" then choose "Use an existing virtual disk").
   - OS type: choose what matches the AMI (Ubuntu, CentOS, etc.).
   - When it asks about the disk, choose **Use an existing virtual disk** and browse to `~/Downloads/aws-ami-fixed.vmdk`.

3. **Finish VM creation and edit VM settings:**
   - Set memory (2–4 GB recommended unless original needs more).
   - Set CPUs to 1–2 cores (match host capacity).
   - Network: NAT is easiest.

4. **Power on the VM.**

5. **Login:** use the username and password you injected (`USERNAME` / `PASSWORD` from the script).

---

## 6 — Verification Checklist (Quick)

- ☑ `aws ec2 describe-export-image-tasks` returned `Status: completed`.
- ☑ `aws s3 ls s3://ami-backups-november/exports/` lists the `.vmdk`.
- ☑ Download completed without corruption (`aws s3 cp` exit 0).
- ☑ `qemu-img convert` produced `aws-ami-fixed.vmdk`.
- ☑ `setup_vm.sh` ran successfully, and the chroot step finished without errors.
- ☑ `cleanup_vm.sh` unmounted and disconnected `/dev/nbd0`.
- ☑ VM boots in VMware and you can login with the injected credentials.

---

## 7 — Troubleshooting Notes & Tips

- **Root partition not nbd0p1:** sometimes root is `nbd0p2` or uses LVM. Run `lsblk` or `sudo fdisk -l /dev/nbd0` to inspect partitions. If the image uses LVM, extra steps are needed (activate LVM inside the chroot); ask me and I'll add them.

- **Permission/user mismatch:** `chown` inside chroot uses UIDs — if you created a user with different UID mapping, ensure correct owner with `chown -R uid:gid ...` inside chroot.

- **If chroot complains about /bin/bash not found:** check the image's shell path (some images use `/bin/sh`); adjust the chroot command accordingly.

- **If boot fails due to fstab device names:** boot into the VM's recovery console and adjust `/etc/fstab` (use UUIDs or comment problematic entries).

- **If the VM does not get network:** make sure VMware network adapter is set to NAT and the VM uses DHCP.

---

## 8 — Security Notes

- The script accepts a plaintext password parameter; be careful with command-line history and shell history. Consider prompting for password or reading from a file with strict perms if this is a concern.

- Clean up downloaded images if they contain sensitive data.

- When storing exported images in S3, use server-side encryption (`--sse AES256`) or bucket encryption and limit access with IAM.

---

## 9 — Full Example Quick Run (Commands in Order)

```bash
# 1. Export AMI (on your workstation or an admin host)
aws ec2 export-image \
  --image-id ami-<some-ami-id> \
  --disk-image-format VMDK \
  --s3-export-location S3Bucket=ami-backups-november,S3Prefix=exports/

# Poll until completed:
aws ec2 describe-export-image-tasks --export-image-task-ids export-ami-<some-ami-id>

# 2. Download VMDK
aws s3 cp s3://ami-backups-november/exports/export-ami-<some-ami-id>.vmdk ~/Downloads/

# 3. Convert to plain VMDK
sudo apt update && sudo apt install -y qemu-utils
qemu-img convert -p -O vmdk ~/Downloads/export-ami-<some-ami-id>.vmdk ~/Downloads/aws-ami-fixed.vmdk

# 4. Prepare image (set password)
# save setup_vm.sh then:
chmod +x setup_vm.sh
sudo ./setup_vm.sh ~/Downloads/export-ami-<some-ami-id>.vmdk ~/Downloads/aws-ami-fixed.vmdk ubuntu MyPass123

# 5. Cleanup after chroot edits:
chmod +x cleanup_vm.sh
sudo ./cleanup_vm.sh

# 6. Open VMware, create VM and use ~/Downloads/aws-ami-fixed.vmdk as existing disk, then power on
```
