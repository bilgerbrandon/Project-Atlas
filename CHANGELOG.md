# Changelog

All notable changes to Project Atlas are documented here.

## [Unreleased]

### Added

- [Three-node cluster deployment](Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md): installed and updated the OptiPlex 7040 and expanded Enterprise-Lab to three nodes; verified quorum, shared NFS access, production guests and a new compression-tested VM backup (2026-12-30).

- [Atlas Home wall dashboard](Documents/08-Monitoring/Atlas-Home-Wall-Dashboard.md): installed 3D-printed enclosure, verified local live Reolink preview, clock, weather, smart home controls and tablet fullscreen presentation (2026-12-29).
- [Doorbell tablet automation](Documents/08-Monitoring/Atlas-Doorbell-Tablet-Automation.md): verified 30-second enlarged live camera popup triggered by physical doorbell press; native Reolink mobile alert confirmed (2026-12-29).
- [TrueNAS backup and surveillance quota runbook](Documents/06-Storage/TrueNAS-Backup-and-Surveillance-Quotas.md): 400 GiB Immich backups, 150 GiB Proxmox backups, and a 1,000 GiB camera dataset; quota settings and pool health verified (2026-12-27).
- [Dedicated TrueNAS build and migration](Documents/06-Storage/TrueNAS-Build-and-Migration.md), including the storage cutover, backup verification, and cooling fix.

- Branded Project Atlas SVG banner
- Employer-focused README landing page
- Documentation index and phase navigation
- Contribution guide and security policy
- MkDocs configuration
- GitHub Pages publishing workflow
- Portfolio release checklist

### Changed

- Updated the logical topology and storage diagrams to distinguish the current TrueNAS-backed three-node design from the original USB RAID build.

- Repository organization now follows a phased case-study format
- Photos are stored with the phase where they are used
- Project journal uses a consistent milestone format

### Fixed

- Resolved NFS access denied for the new node by extending the backup export host allowlist without widening access to the LAN.

### In progress

- PoE surveillance integration with the camera dataset; recorder, retention, and playback verification pending.
- Home Assistant: separate Atlas Mobile dashboard (Step 73), remaining camera installation, thermostat integration and long-duration tablet stability tests pending.

## [0.2.0] — 2026-07-24

### Added

- 12 TB RAID 5 array
- Proxmox directory storage named `media`
- Mount point `/mnt/pve/media`

### Fixed

- Mediasonic enclosure initialization failure caused by an unconfirmed RAID mode

## [0.1.0]

### Added

- Initial Proxmox host
- Ubuntu Docker VM
- Docker CE
- Portainer
- Homepage
- Dozzle
- Tailscale remote access

## Sprint 2 – Media Platform

### Added

- Jellyfin media server
- Prowlarr index management
- Sonarr TV automation
- Radarr movie automation
- qBittorrent download client
- FlareSolverr support

### Configured

- Shared `/media/data` storage
- Docker networking
- Unified media library structure
- Jellyfin media libraries
- Sonarr and Radarr root folders
- qBittorrent integration

### Fixed

- VirtIOFS storage mapping
- Proxmox storage mount
- Jellyfin volume mapping
- Container path standardization
