# Network Diagram — December 30, 2026

```mermaid
flowchart LR
    Internet --> Router["Spectrum router"]
    Router --> Switch["TP-Link managed switch"]
    Switch --- Datto["Datto"]
    Switch --- S["7070"]
    Switch --- L["7040"]
    Switch --- NAS["TrueNAS"]
    Router --- Clients["Household clients"]
    Admin["Admin workstation"] -. "Existing Tailscale / SSH" .-> Docker["Docker VM"]
    Datto --> Docker
```

Logical LAN view; exact addresses, physical ports and gateway details are intentionally private. Corosync uses one shared LAN link. The 7040 has a static address backed by a router reservation. VLAN segmentation, hardwired access point and camera expansion are planned, not implemented in this milestone. See the [cluster runbook](../Documents/04-Proxmox/OptiPlex-7040-Cluster-Expansion.md).
