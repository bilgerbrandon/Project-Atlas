# Building a dedicated TrueNAS server

I built an eight-bay TrueNAS server in a 3D-printed enclosure to replace the USB-connected RAID enclosure that had tied bulk storage to a single Proxmox host. I moved the media data to network storage, kept the Docker VM's existing share path, and added separate NFS destinations for application data and backups.

## What I built

| Component | Role |
| --- | --- |
| Mini-ITX system in an eight-bay printed enclosure | Dedicated storage host, separate from the Proxmox compute nodes |
| LSI 9207-8i host bus adapter (HBA) and SATA breakout cables | Presents individual drives to TrueNAS so ZFS manages the array |
| Six 4 TB WD Red drives in one RAIDZ2 group | Main ZFS pool for media and the Immich photo library |
| Two other drives | Separate boot and backup storage; neither is part of the six-drive data pool |
| NFS 4.2 | TrueNAS exports used by the Proxmox host and the Immich guest |

```mermaid
flowchart LR
    Disk["6 × 4 TB drives"] --> NAS["TrueNAS · ZFS RAIDZ2"]
    NAS -->|"NFS media export"| Host["Proxmox host"]
    Host -->|"Existing VirtIOFS mapping"| Docker["Ubuntu Docker VM · Jellyfin"]
    NAS -->|"NFS photo library"| Immich["Immich VM"]
    Host -->|"VM backup over NFS"| Backup["Separate backup pool on NAS"]
    Immich -->|"Application backup over NFS"| Backup
```

## What went right

1. **Verified before switching over.** I restored from three external backup disks to the TrueNAS media export. With the Docker VM stopped, I checked that the destination was actually mounted over NFS and ran size-only `rsync` dry runs against the backups. The media checks listed no pending file changes; the remaining comparison listed only a directory timestamp difference. This was a file-size check, not a full checksum comparison.
2. **Kept the application-facing mount stable.** I pointed the existing Proxmox VirtIOFS directory mapping at the new NFS mount without changing the guest's storage path. After starting the VM, I checked the media managers and confirmed playback from a phone.
3. **Tested backup writes and recovery separately.** I confirmed Proxmox could create and delete a test file on its NFS backup export. I verified the Docker VM backup archive and booted a separate, network-isolated restore of the Immich VM. The guest agent responded, and the restored filesystem, app configuration, and database files were present. The VM backup did not include the separately mounted photo library.

## What went wrong and how I fixed it

| Problem | Fix and evidence |
| --- | --- |
| The retired USB RAID device was still listed in the Proxmox mount configuration. | I backed up the configuration, disabled the obsolete entry, and reran `findmnt --verify`. The first check reported an unreachable source; the next reported no errors or warnings. |
| Proxmox discovered the backup export but could not create its `dump` directory. | I corrected the root mapping on the dedicated backup export only, restricted it to the two authorized Proxmox hosts, and verified create/delete access. I did not broaden permissions on the media or Immich exports. |
| The initial build did not have enough airflow across the drive bays. | I installed fans and tracked all eight drive sensors. In one observed cooldown, the dashboard average went from about **61°C to 33°C**, and the hottest reported drive went from **67°C to 35°C** in roughly half an hour. That shows a cooldown, not a sustained-load thermal test. |

## Backup and surveillance capacity (December 2026)

I configured quotas on the separate single-disk backup pool: 400 GiB for Immich backups, 150 GiB for Proxmox backups, and 1,000 GiB for future camera recordings. The pool and quota checks passed without reported errors. The main RAIDZ2 pool and existing backup mountpoints were unchanged. Camera recording and share integration are not yet configured.

See the [backup and surveillance quota runbook](TrueNAS-Backup-and-Surveillance-Quotas.md) for the implementation, verification, and rollback plan.

## What I'd improve

I would plan drive airflow before the first full-population run, then log temperatures during a scrub and large transfer. I would also add a checksum pass for important migrated data and test recovery of the VM and its separate application data together. The backup drive is in the same chassis, so I would retain a separate copy for a NAS-wide failure.

[Original USB RAID build](README.md) · [Storage recovery notes](Storage-Recovery.md) · [Documentation index](../README.md)
