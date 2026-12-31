
# Hardware Inventory

## Project Atlas Hardware

Original inventory: July 2026 · Cluster update: December 30, 2026

---

# Primary Server

## Datto N Series

| Component | Specification |
|-----------|---------------|
| Role | Primary Proxmox Host |
| CPU | Intel Core i5-12500T |
| Memory | 16 GB DDR5 |
| Primary Storage | 2 TB NVMe |
| Operating System | Proxmox VE |

---

# Historical Storage

## Mediasonic ProRAID (retired media design)

| Component | Specification |
|-----------|---------------|
| Connection | USB 3.0 → eSATA Bridge |
| Capacity | 10.9 TB |
| Filesystem | ext4 |
| Mount Point | /mnt/pve/media |

Purpose:

- Docker Media Storage
- VM Shared Storage
- Future Media Library

---

# Networking

## TP-Link TL-SG108E

Role:

- Managed Switch
- Homelab Network
- Future VLAN Support

---

# Rack

## DeskPi RackMate T2

Purpose:

- 10-inch Rack
- Proxmox Host
- Network Equipment
- Future Cluster Expansion

---

# Workstation

## Bambu Lab P1S

Purpose:

- Homelab Parts
- Rack Accessories
- Functional Prints
- Project Atlas Development

---

# Future Hardware

- Rack UPS
- Patch Panel
- Wazuh Server

## Active cluster additions — December 30, 2026

| Hardware | Verified role | Details |
| --- | --- | --- |
| Dell OptiPlex 7070 | Secondary / Immich VM | Proxmox VE 9.3.1; additional CPU/RAM inventory not rechecked |
| Dell OptiPlex 7040 | Lab / testing | i5-6500T, 4 logical CPUs, VT-x, 11 GiB usable RAM, 256 GB Samsung SSD |
| Dedicated TrueNAS | Network storage and backups | Eight-bay NAS; see [build and migration](../06-Storage/TrueNAS-Build-and-Migration.md) |

See [cluster runbook](../04-Proxmox/OptiPlex-7040-Cluster-Expansion.md) for verification.
