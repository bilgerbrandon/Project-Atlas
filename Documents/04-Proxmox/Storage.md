# Proxmox Storage

## Historical Layout — Original USB RAID deployment

The USB RAID media mount is historical. See the current storage roles below.

### System Disk

The 256 GB KIOXIA NVMe contains:

- EFI partition
- Proxmox root
- Swap
- Default LVM-Thin storage

### VM Data Disk

The 2 TB SK hynix PC801 NVMe provides dedicated LVM-Thin storage for virtual-machine disks.

### Bulk RAID Storage

The Mediasonic hardware RAID enclosure appears to Proxmox as one block device:

```text
/dev/sda
10.92 TiB
```

Proxmox directory storage:

```text
Storage ID: media
Mount path: /mnt/pve/media
Filesystem: ext4
```

## Verification

```bash
lsblk -f
df -hT /mnt/pve/media
pvesm status
findmnt /mnt/pve/media
```

## Important Limitation

RAID 5 provides drive-failure tolerance, but it is not a backup. Critical data still requires a separate copy on another device or location.

## Current layout — December 30, 2026

| Storage ID / path | Role | Verified state |
| --- | --- | --- |
| local / local-lvm | Per-node system and guest storage | Active |
| vg_vmdata | Datto local VM disk storage | Active on Datto only |
| vmdata | 7070 local VM storage | Active on 7070 only |
| nas-backups | Shared NFS 4.2, /mnt/pve/nas-backups | Active on all three |
| /mnt/nas-restore | Datto NFS media mount, passed to Docker via VirtioFS | Active |
| media / /mnt/pve/media | Legacy USB RAID entry | Inactive on Datto; disabled elsewhere |

The current TrueNAS backup export is separate from the Docker media mount. See [cluster deployment](OptiPlex-7040-Cluster-Expansion.md) and [TrueNAS migration](../06-Storage/TrueNAS-Build-and-Migration.md). Do not delete legacy entries without auditing all references.
