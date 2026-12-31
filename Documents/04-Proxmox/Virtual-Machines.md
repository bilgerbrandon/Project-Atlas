# Virtual Machines

## Original Ubuntu Docker VM design

| Setting | Value |
|---|---|
| Name | `ubuntu-docker` |
| Purpose | Docker application host |
| Disk | 100 GB virtual disk |
| Remote access | SSH and Tailscale |
| Administration | MacBook Air and VS Code Remote SSH |

## Design Intent

The VM separates application workloads from the Proxmox host. Docker should not be installed directly on the hypervisor.

## Future Improvements

- Document CPU and memory allocation
- Add QEMU guest agent
- Configure backup job
- Test restore
- Present RAID storage using a deliberate and documented method
- Add service-level health checks

## Verified guest inventory — December 30, 2026

| VM | Name | Host | RAM | Boot disk | State |
| --- | --- | --- | --- | --- | --- |
| 100 | docker-01 | datto | 8 GiB | 100 GiB | Running |
| 200 | immich | pve7070 | 8 GiB | 100 GiB | Running |

VM 100 has four vCPUs, PCI passthrough and a VirtioFS mapping for media. Its boot disk is on Datto-local vg_vmdata; its EFI disk is on local-lvm. The VM configuration reported onboot disabled. The 7040 has no guests. Immich application functionality was not retested. See [the cluster expansion runbook](OptiPlex-7040-Cluster-Expansion.md).
