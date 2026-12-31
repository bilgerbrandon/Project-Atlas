# Architecture Diagram — December 30, 2026

Current logical topology, verified after the Enterprise-Lab cluster expansion. The original USB RAID 5 build is historical; see the [migration case study](../Documents/06-Storage/TrueNAS-Build-and-Migration.md).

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

- All three nodes independently reported quorum and saw four backup archives.
- VM 100 uses host-local disks; VM 200 disk mapping was not independently rechecked. No HA or automatic failover was configured.
- Single Corosync LAN link; physical port map, remote access and Immich application functionality were not retested during this change.
- For implementation and limitations see the [cluster runbook](../Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md).
