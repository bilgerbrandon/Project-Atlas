# Project Atlas Journal

This journal records meaningful changes, problems, solutions, and decisions. Detailed implementation instructions belong in the phase documentation.

## 2026-12-27 — Backup capacity and surveillance preparation

### Completed

- Established a baseline on the separate TrueNAS backup pool: 68.0 GiB used and 1.69 TiB available.
- Applied 400 GiB and 150 GiB dataset quotas to Immich and Proxmox backups, respectively.
- Created a camera recording dataset with a 1,000 GiB quota, leaving approximately 250 GiB of estimated pool headroom at full quotas.
- Verified quota properties, ONLINE pool status, zero read/write/checksum errors, and no known data errors. The most recent reported scrub completed without repairs or errors.

### Problem and resolution

The backup datasets previously had no quotas. A future continuous recorder could compete with backup workloads for the same storage. I addressed this with independently capped ZFS datasets rather than resizing disk partitions. No existing backup data or mount paths were changed.

### Lessons learned

Quota limits do not reserve capacity, remove old recordings, or provide disk-failure isolation. The dedicated backup pool contains one disk; independent copies, retention rules, and storage monitoring remain important.

### Next milestone

- Connect the camera recording service to the new dataset with restricted permissions and verify recording, playback, and retention.
- Verify scheduled backups succeed under the new quotas.
- Continue the tablet mount fit tests for the planned Home Assistant dashboard; final fabrication and installation are pending.

[Backup and surveillance quota runbook](Documents/06-Storage/TrueNAS-Backup-and-Surveillance-Quotas.md)

---

## 2026-07-24 — RAID 5 Storage Online

### Completed

- Located the hidden RAID confirmation button on the Mediasonic enclosure
- Initialized a four-drive RAID 5 array
- Confirmed the enclosure remained powered on
- Verified the new device on the Proxmox host as `/dev/sda`
- Confirmed raw usable capacity of `10.92 TiB`
- Initialized the disk with GPT through the Proxmox interface
- Created ext4 directory storage named `media`
- Mounted the storage at `/mnt/pve/media`
- Confirmed the Proxmox task log reported success

### Problem

The enclosure powered up, spun all drives, beeped, flashed red, and then shut down the drives. USB detection exposed an ASMedia controller but no usable capacity, while eSATA reported no link.

### Root Cause

The RAID mode had been selected but not committed. This hardware revision required a hidden confirmation button to finalize the RAID configuration.

### Resolution

Selected RAID 5, pressed the hidden confirmation control, allowed the enclosure to power down, and restarted it. The array then remained online and appeared as a single disk in Proxmox.

### Lessons Learned

- A selected configuration is not always an applied configuration.
- Hardware revisions may differ from publicly available manuals.
- Always verify the shell prompt before running destructive disk commands.
- Confirm device identity and size before partitioning or formatting.
- Troubleshooting notes are valuable portfolio material when documented clearly.

### Next Milestone

Revamp the GitHub repository and then create the media-storage folder and permissions model.

---

## 2026-07-21 — Managed Switch Arrived

### Completed

- Added TP-Link TL-SG108E Easy Smart Managed Switch
- Confirmed fanless gigabit switching
- Added VLAN capability to the future network roadmap

### Next Milestone

Document the physical topology and create a VLAN plan.

---

## 2026-07-20 — Internet Upgrade

### Completed

- Upgraded to Spectrum Gig Internet
- Recorded approximately 896 Mbps download, 39 Mbps upload, and 18 ms latency

### Lesson Learned

Internet bandwidth is no longer the primary limitation for remote access, downloads, or future media services.

---

## Docker Platform Milestone

### Completed

- Installed Docker CE
- Verified the Docker service
- Deployed Portainer CE
- Deployed Homepage
- Deployed Dozzle
- Configured Tailscale
- Configured SSH access from the MacBook Air
- Verified VS Code Remote SSH

### Next Milestone

Standardize services with Docker Compose and persistent storage.
