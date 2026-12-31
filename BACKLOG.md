# Project Atlas Backlog

## Highest Priority

- [ ] Audit retired `/mnt/pve/media` storage entry; current Docker media uses TrueNAS via `/mnt/nas-restore` and VirtioFS
- [ ] Establish Linux user, group, UID, GID, and permissions strategy
- [ ] Capture storage milestone screenshots
- [ ] Replace repository placeholders with real photos
- [ ] Complete DeskPi RackMate T2 build

## Infrastructure

- [ ] Install rack shelves
- [ ] Install patch panel
- [ ] Install cable manager
- [ ] Purchase and install UPS
- [ ] Add temperature monitoring
- [ ] Label network and power cables
- [ ] Document shutdown procedure

## Proxmox

- [ ] Create automated VM backup job
- [ ] Test VM restoration
- [ ] Configure email or external alerts
- [ ] Document storage roles
- [x] Add OptiPlex 7070 node
- [x] Add OptiPlex 7040 node
- [x] Verify three-member cluster quorum
- [ ] Refresh Immich VM and application backups
- [ ] Investigate Datto connectivity and review VM 100 startup dependencies
- [ ] Audit legacy media storage entry
- [ ] Test 7040 backup writes and isolated restore

## Docker

- [ ] Move all services to Docker Compose
- [ ] Create `/opt/stacks` standard
- [ ] Create `.env.example`
- [ ] Add restart policies
- [ ] Add health checks
- [ ] Back up Portainer data
- [ ] Back up Homepage configuration
- [ ] Document container update process

## Media

- [ ] Create media folder structure
- [ ] Deploy qBittorrent
- [ ] Deploy Prowlarr
- [ ] Deploy Sonarr
- [ ] Deploy Radarr
- [ ] Deploy Bazarr
- [ ] Deploy Jellyfin
- [ ] Configure Recyclarr
- [ ] Confirm hardlinks
- [ ] Configure hardware transcoding
- [ ] Validate naming and quality profiles against TRaSH Guides

## Monitoring and Security

- [ ] Deploy Wazuh
- [ ] Deploy uptime monitoring
- [ ] Review SSH configuration
- [ ] Review Proxmox firewall
- [ ] Configure automatic security updates where appropriate
- [ ] Create asset inventory
- [ ] Create incident-response notes

## Documentation

- [ ] Add real architecture diagram
- [ ] Add rack diagram
- [ ] Add network diagram
- [ ] Add storage diagram
- [ ] Add screenshots to each completed phase
- [ ] Add verification output to each guide
- [ ] Record lessons learned after every milestone
- [ ] Create GitHub release notes
