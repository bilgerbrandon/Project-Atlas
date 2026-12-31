# Storage Diagram — December 30, 2026

```mermaid
flowchart LR
    D["Datto · local vg_vmdata"] --> VM["VM 100 · Docker"]
    S["7070 · VM host"] --> I["VM 200 · Immich"]
    L["7040 · local-lvm"] 
    N["TrueNAS"] --- M["tank/docker-media"]
    N --- B["backups/proxmox · 150 GiB quota"]
    N --- P["Immich storage"]
    M -->|"NFS 4.2"| H["Datto /mnt/nas-restore"]
    H -->|"Existing VirtioFS"| VM
    D & S & L -. "NFS backup mount" .-> B
    P -. "Existing design; not retested" .-> I
```

The current media path is distinct from the retired USB RAID mount at `/mnt/pve/media`, whose inactive Proxmox entry was left in place pending a dependency audit. `nas-backups` mounts at `/mnt/pve/nas-backups` on all cluster nodes. The NFS share held four VM backup archives after the change. A new backup of VM 100 passed a ZSTD compression integrity test, not a full restore. External VirtioFS data is not in that VM backup. No shared VM disk storage or HA is implied.

[TrueNAS migration](../Documents/06-Storage/TrueNAS-Build-and-Migration.md) · [Cluster deployment](../Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md)
