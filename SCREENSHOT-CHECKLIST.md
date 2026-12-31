# Screenshot Checklist

Place screenshots in the `Photos` folder belonging to the relevant phase.

## Storage Milestone

Destination: `Documents/06-Storage/Photos/`

- [ ] `01-mediasonic-front-panel.jpg`
- [ ] `02-hidden-confirmation-button.jpg`
- [ ] `03-raid5-led-status.jpg`
- [ ] `04-proxmox-lsblk-10-92tib.png`
- [ ] `05-proxmox-disk-gpt-task.png`
- [ ] `06-proxmox-media-storage-created.png`
- [ ] `07-proxmox-storage-summary.png`

## Proxmox Milestone

Destination: `Documents/04-Proxmox/Photos/`

- [ ] `01-proxmox-node-summary.png`
- [ ] `02-system-disk-layout.png`
- [ ] `03-vm-storage-lvm-thin.png`
- [ ] `04-ubuntu-docker-vm-hardware.png`
- [ ] `05-ubuntu-docker-vm-console.png`

## Docker Milestone

Destination: `Documents/05-Docker/Photos/`

- [ ] `01-system-update.png`
- [ ] `02-tools-installed.png`
- [ ] `03-docker-repository-added.png`
- [ ] `04-docker-install.png`
- [ ] `05-docker-version.png`
- [ ] `06-docker-service.png`
- [ ] `07-hello-world.png`
- [ ] `08-portainer-container-running.png`
- [ ] `09-portainer-dashboard.png`
- [ ] `10-homepage-dashboard.png`
- [ ] `11-dozzle-dashboard.png`

## Hardware and Rack

Destination: `Documents/02-Hardware/Photos/`

- [ ] `01-rack-before-build.jpg`
- [ ] `02-primary-proxmox-host.jpg`
- [ ] `03-managed-switch.jpg`
- [ ] `04-raid-enclosure.jpg`
- [ ] `05-deskpi-rackmate-t2.jpg`
- [ ] `06-final-rack-front.jpg`
- [ ] `07-final-rack-rear.jpg`

## Dedicated TrueNAS build and migration

Destination: `Documents/06-Storage/Photos/`

- [ ] `08-truenas-8-bay-build.jpg`: enclosure and drive bays with the drives installed.
- [ ] `09-truenas-raidz2-pool-health.png`: main pool online and RAIDZ2 layout visible. Hide disk serials and UUIDs.
- [ ] `10-proxmox-nfs-backup-check.png`: NFS storage active and the create/delete test passed. Hide IPs and host-specific identifiers.
- [ ] `11-truenas-drive-temperature-before-after.png`: cooldown readings with timestamps and all drives visible. Hide device serials and unrelated dashboard content.
- [ ] `12-immich-isolated-restore-check.png`: restored guest responding and local files present. Hide account names, library content, and secrets.

## Three-node Proxmox expansion

Store sanitized evidence under `Documents/04-Proxmox/Photos/`. These are capture targets, not assertions that files already exist. Use two-digit lowercase filenames, per the documentation standard.

| File | Evidence |
| --- | --- |
| `06-7040-installer-summary.png` | Selected SSD and ext4 configuration; crop network fields |
| `07-7040-node-summary.png` | Updated version, hardware and uptime |
| `08-7040-kernel-verification.png` | New kernel and zero failed units |
| `09-cluster-three-node-overview.png` | All three online nodes |
| `10-cluster-quorum-verification.png` | Three votes, quorum two; mask membership addresses |
| `11-cluster-backup-inventory.png` | Fresh VM 100 archive and retained archives |
| `12-7040-nfs-storage.png` | Active shared storage and NFS version; mask addresses |
| `13-cluster-production-vms.png` | VM 100 and VM 200 running |
| `14-cluster-docker-verification.png` | Container states only; no private media filenames |

Do not publish raw installer, router, NFS access-list or certificate screenshots. Capture clean evidence or irreversibly redact it, then review the exported pixels and metadata. Keep raw evidence offline.
