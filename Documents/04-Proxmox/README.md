# Proxmox

This section documents the virtualization platform used by Project Atlas.

## Topics

- Installation
- Configuration
- Virtual Machines
- Storage
- Backups
- Recovery Procedures

## Related Documents

- External Storage Recovery

## Current deployment (December 30, 2026)

- [OptiPlex 7040 and three-node cluster expansion](OptiPlex-7040-Cluster-Expansion.md) — current deployment, backups, troubleshooting, quorum and NFS.
- [Storage roles](Storage.md) and [guest inventory](Virtual-Machines.md).

All three nodes run Proxmox VE 9.3.1. Shared backup storage is active on all three, and quorum requires two votes. HA is not configured.
