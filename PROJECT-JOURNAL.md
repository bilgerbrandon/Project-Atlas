# Project Atlas Journal

This journal records meaningful changes, problems, solutions, and decisions. Detailed implementation instructions belong in the phase documentation.

## 2026-12-30 — OptiPlex 7040 and Enterprise-Lab cluster expansion

### Completed

- Installed Proxmox VE on the 7040, reserved its management address, configured no-subscription repositories, applied 242 available upgrades and rebooted into kernel 7.0.14-37-pve.
- Verified all three hosts use Proxmox VE 9.3.1, synchronized clocks, and low-latency wired links (40/40 ICMP replies from the new node).
- Created a fresh 22.00 GiB compressed VM 100 backup on TrueNAS, retained the previous archives, passed ZSTD stream verification, and saved a private cluster configuration archive.
- Joined the empty 7040 to Enterprise-Lab. All three nodes independently reported three votes, quorum two, and healthy membership.
- Resolved NFS access denied by adding only the new node to the authorized host list. All three nodes listed the same four backup archives.
- Confirmed VM 100 and VM 200 running, 20 Docker containers up, four reporting healthy, and Jellyfin media listing accessible. Datto certificate fingerprint matched the join prompt on later comparison.

### Problems and resolutions

Datto became unreachable while equipment was being moved; a restart recovered connectivity and production storage, but the root cause remains unconfirmed. A candidate management address was occupied; DHCP reservation avoided a conflict. The installer keyboard was plugged into the wrong host; moving it resolved the input issue. The new node initially could not mount NFS because its address was absent from the export allowlist; adding only that host resolved it.

### Lessons learned

Quorum and workload failover are different capabilities. Check both cluster and NAS access control, confirm the shell before changes, independently verify certificates before trusting them, and validate services after maintenance. Compression integrity is not a restore test.

### Next milestone

Schedule backups and retention, refresh Immich backup and verify app data, test restores, investigate Datto connectivity, and review startup dependencies and historical storage entries. The Home Assistant dashboard and permanent camera installation remain separate workstreams.

[Three-node cluster deployment](Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md) · [Current topology](diagrams/architecture.md)

---

## 2026-12-29 — Atlas Home wall dashboard and doorbell automation

### Completed

- Fit-tested the PLA tablet enclosure and verified it installed on the wall.
- Initialized and bench-tested the Reolink PoE doorbell and integrated its live stream, visitor sensor and person detection into Home Assistant.
- Verified existing go2rtc process, listener and local client connectivity; camera responsiveness improved in the local browser.
- Built and styled a single-page dashboard with clock, weather, lighting, media and TV volume controls. Verified fullscreen tablet presentation using Fully Kiosk, Card Mod and Kiosk Mode from Marketplace.
- Registered the tablet with Browser Mod, tested a targeted fullscreen camera popup, and verified that pressing the doorbell displays the feed and restores the dashboard after 30 seconds.
- Confirmed the native Reolink phone alert. A separate Home Assistant test push arrived with delay; the automated Home Assistant phone push was not independently verified.

### Problems and resolutions

The initial macOS camera view had substantial delay; checked existing streaming services and used a local browser instead of changing server port mappings. The native clock did not display its time on the tablet, so replaced it with a styled Markdown template. The regular tablet user could not directly register its browser, so used administrator-controlled Browser Mod registration without elevating the tablet account.

### Lessons learned

Separate camera recording from dashboard acceptance; test a popup manually on the intended browser before connecting it to a sensor trigger. Preserve a non-admin tablet login and avoid duplicate phone notification paths.

### Next milestone — resume December 30, 2026

- **Step 73:** Create Atlas Mobile, a separate mobile dashboard from scratch with a phone icon and interior/exterior camera controls. Atlas Home remains an exterior-camera and household-control panel. This step has not started.
- Finish permanent camera installation, validate local recording and retention with the camera dataset, and test extended tablet uptime and power behavior.
- Resume Nest enrollment when the registration fee is affordable; thermostat integration is not complete.

[Wall dashboard runbook](Documents/08-Monitoring/Atlas-Home-Wall-Dashboard.md) · [Doorbell automation runbook](Documents/08-Monitoring/Atlas-Doorbell-Tablet-Automation.md)

---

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
