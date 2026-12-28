# TrueNAS backup and surveillance storage quotas

**Date:** 2026-12-27  
**Status:** Dataset configuration complete; surveillance recording integration pending.

## Purpose

Limit backup and future camera recording consumption on the dedicated TrueNAS backup pool without repartitioning the disk, relocating existing backups, or changing the main media pool.

## Scope

This runbook covers ZFS dataset creation, quotas, and storage health verification. It does not configure NFS exports, permissions, Frigate, retention rules, or camera hardware.

## Prerequisites

- TrueNAS shell with authorized administrative access and sudo.
- Existing, healthy ZFS pool named `backups` and datasets `backups/immich` and `backups/proxmox`.
- Verify available capacity and existing quotas before applying the limits.
- Confirm a separate recovery copy of irreplaceable data and obtain approval for storage configuration changes.

## Architecture

```mermaid
flowchart TD
    NAS["TrueNAS server"] --> Tank["tank: existing media and photo library"]
    NAS --> Backup["backups: single-disk ZFS pool"]
    Backup --> Immich["immich: 400 GiB"]
    Backup --> Proxmox["proxmox: 150 GiB"]
    Backup --> Cameras["cameras: 1,000 GiB"]
```

The existing live photo library remains at `tank/immich`; these changes concern the separate Immich backup dataset only. A separate boot pool was not modified.

## Implementation

All commands were executed on the TrueNAS server, not on the Proxmox host or Docker guest.

### 1. Establish baseline

```bash
zpool list
zfs list -o name,used,avail,refer,mountpoint -r backups
zfs get -r quota,refquota,reservation,refreservation backups
```

Observed: pool size 1.81 TiB (raw reported capacity); 68.0 GiB used, 1.69 TiB reported available by ZFS. Immich backups occupied 25.5 GiB and Proxmox backups 42.4 GiB. All inspected quota and reservation properties had default values of `none`.

### 2. Set dataset limits

The operator approved the following capacities before changes were made. Each change was executed and checked separately.

```bash
sudo zfs set quota=400G backups/immich
zfs list backups/immich
```

```bash
sudo zfs set quota=150G backups/proxmox
zfs list backups/proxmox
```

```bash
sudo zfs create -o quota=1000G backups/cameras
zfs list -r backups
```

Quotas cap space consumption; they are not preallocated partitions or guaranteed reservations. Dataset quota accounting also includes applicable descendant and snapshot usage. Existing mountpoints and data were not moved.

## Verification

```bash
zfs list -r backups
zfs get -r quota backups
zpool status backups
```

Observed after configuration:

| Dataset | Quota | Used | Available | Mountpoint |
| --- | ---: | ---: | ---: | --- |
| backups | none | 68.0 GiB | 1.69 TiB | /mnt/backups |
| backups/immich | 400 GiB | 25.5 GiB | 374 GiB | /mnt/backups/immich |
| backups/proxmox | 150 GiB | 42.4 GiB | 108 GiB | /mnt/backups/proxmox |
| backups/cameras | 1,000 GiB | 96 KiB | 1,000 GiB | /mnt/backups/cameras |

All three quotas were reported with source `local`. The pool and its single member were ONLINE, with zero read, write, or checksum errors. The last reported scrub completed on December 20, 2026, in 8 minutes 59 seconds, repaired 0 bytes, and reported zero errors. ZFS reported no known data errors.

Estimated headroom if every dataset reaches its quota: approximately 250 GiB, based on ZFS-reported availability and existing usage. Actual usable capacity varies with ZFS overhead and other pool activity.

### Screenshot evidence

Terminal outputs were provided and verified. Screenshots have not been captured or added to the repository. Suggested filenames and destination:

- `Documents/06-Storage/Photos/backup-quotas/01-backup-datasets-before.png` — original dataset usage.
- `Documents/06-Storage/Photos/backup-quotas/02-backup-dataset-quotas.png` — final `zfs list -r backups` and quota properties.
- `Documents/06-Storage/Photos/backup-quotas/03-backup-pool-health.png` — final pool status and scrub results.

Redact device identifiers, addresses, user-specific information, and unrelated terminal output before committing evidence. The screenshot destination above is proposed, not an existing confirmed folder.

## Troubleshooting and rollback

**Problem:** Backup datasets previously had no individual space limits. Adding continuous surveillance recording without limits would allow competing workloads to exhaust the shared pool.

**Resolution:** Create an independent camera dataset and cap all three workloads using ZFS quotas. No implementation errors occurred in the verified commands.

If a backup or recorder reports insufficient space, check the relevant dataset's usage and quota and the overall pool before adjusting retention or quota. A quota prevents additional writes when exhausted; it does not automatically prune recordings or backups.

To restore the original unlimited backup dataset properties, after approval:

```bash
sudo zfs set quota=none backups/immich
sudo zfs set quota=none backups/proxmox
```

The cameras dataset can remain in place without affecting existing mounts. If it is ever removed, verify it contains no needed recordings, snapshots, shares, or active mounts and obtain explicit authorization before destroying it. Do not destroy the pool.

## Security considerations

- No new network export was created in this milestone.
- Restrict the future camera recording share to the specific authorized recorder host and service identity.
- Use a dedicated recording path; do not grant Frigate access to application backups.
- Set recorder retention and space alerts before enabling sustained recording.
- Quotas provide logical consumption limits, not physical failure isolation. The pool has one disk, so a disk failure can affect all three datasets. Keep independent copies of irreplaceable backups.
- This pool health check does not prove backup restoration or camera recording functionality.

## Lessons learned

ZFS datasets provide adjustable space limits on shared storage without the disruptive process of resizing disk partitions. Quota limits need to be paired with workload-specific retention rules and sufficient pool headroom. A healthy single-disk pool is not redundant storage.

## Next steps

1. Decide which host will run Frigate.
2. Configure the camera dataset share and narrowly scoped permissions.
3. Validate the recorder's mount and read/write operations.
4. Configure recording retention below the quota, monitor real throughput and storage usage, and test playback and expiry.
5. Verify the existing Immich and Proxmox scheduled backups continue to complete within their respective quotas.

## Related documentation

[TrueNAS build and migration](TrueNAS-Build-and-Migration.md) · [Documentation index](../README.md)

