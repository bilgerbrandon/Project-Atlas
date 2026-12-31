<p align="center">
  <img src="assets/project-atlas-banner.svg" alt="Project Atlas: hands-on infrastructure homelab" width="100%">
</p>

# Project Atlas

I built and documented a three-node Proxmox homelab that runs Docker services in an Ubuntu VM, uses a dedicated TrueNAS server for Jellyfin media, Immich storage, and backups, and supports remote administration over Tailscale and SSH. This portfolio shows the build, the failures I ran into, and the checks I used to confirm recovery.

**Brandon Bilger · Personal infrastructure lab**

[Three-node cluster deployment](Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md) · [Dedicated TrueNAS build and migration](Documents/06-Storage/TrueNAS-Build-and-Migration.md) · [Architecture](#architecture) · [Troubleshooting case studies](#what-broke-and-how-i-fixed-it) · [Runbooks and evidence](#runbooks-and-evidence)

## What I built and verified

| Area | Implementation | Verification |
| --- | --- | --- |
| Virtualization | Expanded Enterprise-Lab to three Proxmox VE 9.3.1 nodes: Datto (Docker), 7070 (Immich), and 7040 (lab). | Confirmed three votes, quorum two, existing VMs running, and shared NFS backup access on all nodes. [Three-node cluster deployment](Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md) |
| Dedicated NAS | Built an eight-bay TrueNAS server with six WD Red drives in RAIDZ2. Migrated storage to NFS while keeping the Docker VM's share path. | Verified the pool and NFS mounts, tested a backup export write, and checked media playback after cutover. [Build and migration](Documents/06-Storage/TrueNAS-Build-and-Migration.md) |
| Backup and surveillance capacity | Applied 400 GiB and 150 GiB quotas to the Immich and Proxmox backup datasets; created a 1,000 GiB camera dataset. | Confirmed all quotas and ONLINE pool health with zero read, write, and checksum errors. Camera recording integration is pending. [Quota runbook](Documents/06-Storage/TrueNAS-Backup-and-Surveillance-Quotas.md) |
| Original storage | Initialized a four-drive hardware RAID 5 array, created ext4 directory storage in Proxmox, and shared a directory with the VM via VirtIOFS. | Linux reported 10.92 TiB at the enclosure layer; Proxmox reported the directory storage active after recovery. |
| Containers | Deployed Docker management tools (Portainer, Homepage, and Dozzle) and a Compose-based media stack headed by Jellyfin. | Checked the Docker service and container state; configured Jellyfin libraries and a consistent data path across the media services. |
| Remote administration | Set up Tailscale, SSH, and VS Code Remote SSH for day-to-day management. | Verified VS Code Remote SSH into the Ubuntu VM. |
| Smart home and security | Built a 3D-printed wall tablet enclosure, a single-screen Home Assistant dashboard, and a PoE doorbell-triggered camera popup. | Verified tablet fit, fullscreen presentation, live doorbell stream, physical doorbell-triggered popup, and automatic 30-second return. [Dashboard](Documents/08-Monitoring/Atlas-Home-Wall-Dashboard.md) · [Automation](Documents/08-Monitoring/Atlas-Doorbell-Tablet-Automation.md) |

## Architecture

Current logical topology, verified December 30, 2026. The [TrueNAS case study](Documents/06-Storage/TrueNAS-Build-and-Migration.md) documents the earlier migration away from the USB RAID enclosure.

```mermaid
flowchart TD
    ISP["Spectrum Internet"] --> R["Router"]
    R --> SW["TP-Link TL-SG108E managed switch"]
    SW --- D
    SW --- S
    SW --- L
    SW --- NAS["Dedicated TrueNAS"]
    subgraph Cluster["Enterprise-Lab · Proxmox VE 9.3.1 · 3 votes / quorum 2"]
        D["Datto / 7000 Micro · production"]
        S["OptiPlex 7070 · secondary"]
        L["OptiPlex 7040 · lab, no guests"]
        D --> V100["VM 100 · docker-01"]
        S --> V200["VM 200 · Immich"]
    end
    V100 --> APPS["20 running containers · Jellyfin, Home Assistant, media, monitoring"]
    NAS --- MEDIA["Docker media · tank/docker-media"]
    MEDIA -->|"NFS 4.2 via Datto, then VirtioFS"| V100
    NAS --- BACKUP["Shared Proxmox backup export"]
    D & S & L -. "NFS 4.2 backup access" .-> BACKUP
    NAS --- PHOTO["Immich storage"]
    PHOTO -. "Existing design; access not retested" .-> V200
    ADMIN["Administrator"] -. "Existing Tailscale / SSH workflow" .-> V100
```

## What broke and how I fixed it

| What went wrong | What I changed | How I checked it |
| --- | --- | --- |
| I selected RAID 5 on the enclosure but hadn't committed the setting. The drive LEDs flashed red, and Linux saw a 0-byte disk. | Found the confirmation control for this hardware revision, applied the RAID mode, and restarted the enclosure. | Linux detected one 10.92 TiB device. I created the ext4 mount and checked that Proxmox reported it active. [Storage case study](Documents/06-Storage/README.md) |
| I nearly ran a host disk operation from the Ubuntu guest. A warning about partitions in use made me stop. | Cancelled the operation and returned to the Proxmox host. I now confirm the hostname, device model, capacity, and mount state before touching a disk. | The shell prompt identified the wrong machine before I proceeded. [Troubleshooting log](Documents/10-Lessons-Learned/Troubleshooting.md) |
| After a hardware move, the external storage disconnected. The VM wouldn't start because its VirtIOFS mapping depended on that mount. | Checked device identity and the filesystem UUID, corrected the mount configuration, and restored the shared directory. | Confirmed the Proxmox storage was active, the directory was accessible, and the VM could start. [Recovery notes](Documents/06-Storage/Storage-Recovery.md) |
| Jellyfin couldn't see the media library because its Compose bind mount used a relative host path. | Replaced the relative source with the absolute path to the shared media directory and standardized the container-side path. | The Sprint 2 deployment notes record the volume mapping fix and configuration of the Jellyfin libraries. [Media troubleshooting](Documents/07-Media-Stack/Troubleshooting.md) · [Sprint 2 changelog](CHANGELOG.md#sprint-2--media-platform) |
| The 7040 joined the cluster but TrueNAS denied its backup NFS mount. | Added only the new node to the export authorized-host list. | Verified NFS 4.2 and all four backup archives on all three nodes. [Three-node cluster deployment](Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md) |

## In progress

- Schedule VM backups and retention, test restore of the new VM 100 archive, refresh Immich backups and investigate intermittent Datto connectivity. Three-node quorum is verified; HA and automatic failover are not configured.

- Expand PoE networking and integrate camera recording with the dedicated TrueNAS dataset; validate retention, permissions, and playback before marking the surveillance service complete.
- Complete the permanent doorbell and additional camera installation; expand the wall dashboard with exterior cameras and build a separate mobile dashboard for interior and exterior cameras. Test charging, restart recovery, and extended streaming. The thermostat integration remains pending.

## What worked well and what I'd improve

- **Check each layer before changing the next.** Device detection, the host mount, the VM share, and the Docker bind mount each have different failure modes. Checking them in order helped me narrow down where storage had gone missing.
- **Use consistent container paths.** A shared data path made the relationship between the downloader, library managers, and Jellyfin easier to trace. I would validate the mount from inside each container before setting up its libraries.
- **Treat storage as a startup dependency.** A host that boots without its external mount can still leave dependent VMs down. I would add a mount check and document a full cold-boot test.
- **Test recovery separately from RAID.** RAID provided disk fault tolerance for this build. A separate backup and a tested restore are still needed to recover from deletion or enclosure failure.

## Runbooks and evidence

| Start here | What you'll find |
| --- | --- |
| [Planning](Documents/01-Planning/README.md) · [Hardware inventory](Documents/02-Hardware/Hardware-Inventory.md) | Scope, platform choices, and hardware roles |
| [Proxmox](Documents/04-Proxmox/README.md) · [Three-node cluster deployment](Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md) · [Docker](Documents/05-Docker/README.md) | Host, VM, management services, and verification commands |
| [TrueNAS storage](Documents/06-Storage/TrueNAS-Build-and-Migration.md) · [Backup and camera quotas](Documents/06-Storage/TrueNAS-Backup-and-Surveillance-Quotas.md) · [Media deployment](Documents/07-Media-Stack/README.md) | Storage checks, service layout, and implementation notes |
| [Atlas Home wall dashboard](Documents/08-Monitoring/Atlas-Home-Wall-Dashboard.md) · [Doorbell tablet automation](Documents/08-Monitoring/Atlas-Doorbell-Tablet-Automation.md) | Local camera streaming, tablet mounting, dashboard design, fullscreen kiosk presentation, and doorbell automations |
| [Sprint 1 retrospective](Documents/10-Lessons-Learned/Sprint-01.md) · [Project journal](PROJECT-JOURNAL.md) | Decisions, setbacks, and changes over time |
| [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) | Planning history and completed changes. The changelog records Sprint 2 work beyond the original roadmap snapshot. |

**Scope:** This is a personal lab. The NAS case study records an earlier isolated Immich restore. The December 30 VM 100 backup passed compressed-stream integrity testing, not a full restore. Three-node quorum improves resilience but is not HA or a production availability guarantee.

[Documentation index](Documents/README.md) · [Documentation standard](DOCUMENTATION-STANDARD.md) · [Security policy](SECURITY.md) · [MIT license](LICENSE)
