# Changelog

All notable changes to Project Atlas are documented here.

## [Unreleased]

### Added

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

- Repository organization now follows a phased case-study format
- Photos are stored with the phase where they are used
- Project journal uses a consistent milestone format

### In progress

- PoE surveillance integration with the camera dataset; recorder, retention, and playback verification pending.
- Home Assistant tablet mount prototype; fit-test printing started, final fit not yet verified.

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
