# OptiPlex 7040 deployment and three-node cluster expansion

**Date:** 2026-12-30 · **Status:** Implemented; post-join checks passed

## Purpose

I expanded the existing Enterprise-Lab Proxmox cluster from two to three nodes using a spare OptiPlex 7040. The goal was to establish a dedicated testing environment, centralize administration and improve quorum resilience without restarting the existing production guests.

## Scope

This runbook covers the clean hypervisor installation, network reservation, repository configuration, upgrades, pre-change backups, cluster join, NFS authorization and post-change validation. It does not configure HA, migrate production workloads, implement scheduled backups, test node failure, or certify disaster recovery. Addresses and sensitive identifiers are intentionally omitted. Commands with uppercase shell variables require values from the private inventory; never paste an example address into a live configuration.

## Prerequisites

- Empty 256 GB Samsung SSD in the 7040; permission to erase the selected disk.
- Proxmox VE 9.2 installation USB, monitor, keyboard and wired network connection.
- Existing healthy Enterprise-Lab cluster (Datto and OptiPlex 7070), root access and TrueNAS administrative access.
- Router access for a DHCP reservation; unique hostname and verified IP.
- Maintenance window, valid backup destination and sufficient capacity. Confirm each shell hostname before proceeding.
- Secure private storage for the cluster configuration archive, passwords and certificate fingerprints.

## Architecture

| Node | Role | Guests | Proxmox VE | Running kernel at completion |
| --- | --- | --- | --- | --- |
| datto (OptiPlex 7000 Micro) | Production | VM 100, docker-01 | 9.3.1 | 7.0.14-30-pve |
| pve7070 | Secondary | VM 200, immich | 9.3.1 | 7.0.14-30-pve |
| pve7040 | Lab and testing | None | 9.3.1 | 7.0.14-37-pve |

All three nodes reported the same manager build, `4cbab754a7da645d`. Corosync uses knet, secure authentication, and one LAN link. Each member has one vote; two votes are required for quorum. Storage access and voting do not imply automatic failover.

```mermaid
flowchart TD
    LAN["Wired LAN / managed switch"]
    subgraph C["Enterprise-Lab · 3 votes · quorum 2"]
      D["Datto · production"] 
      S["7070 · secondary"]
      L["7040 · lab"]
      D --> V100["VM 100 · Docker"]
      S --> V200["VM 200 · Immich"]
    end
    LAN --- D
    LAN --- S
    LAN --- L
    LAN --- N["Dedicated TrueNAS"]
    D & S & L -. "NFS backup access" .-> B["Proxmox backup dataset"]
    N --- B
    N --- M["Docker media dataset"]
    M -->|"NFS 4.2 to Datto"| H["/mnt/nas-restore"]
    H -->|"VirtioFS"| V100
    N --- P["Immich storage"]
    P -. "Existing design; app access not retested" .-> V200
```

The backup storage is shared; guest disks are not presented as shared cluster storage. VM 100 is confirmed host-local; VM 200 disk mapping was not independently rechecked during this milestone. See [current logical topology](../../diagrams/architecture.md) and the [TrueNAS migration case study](../06-Storage/TrueNAS-Build-and-Migration.md).

## Implementation

### 1. Install and provision the 7040

Booted the graphical Proxmox VE 9.2 installer. Selected the 256 GB Samsung SSD (238.5 GiB) and the standard ext4/LVM-thin layout, not ZFS. Confirmed there was no data to retain before installation.

Set the hostname to `pve7040`, with a unique FQDN in the existing local namespace. Selected the wired e1000e interface, retained interface-name pinning, and used a static IPv4 address with a /24 prefix, the existing LAN gateway and DNS. A proposed address answered ICMP and was rejected. Another silent address was not assumed free. The Spectrum application showed the 7040's existing DHCP lease; reserved that exact address for the 7040's NIC and entered it in the installer. No port forwarding was configured.

After installation I accessed the local Proxmox management interface, logged in, and verified network connectivity from the Docker guest. From the 7040 shell:

```bash
ping -c 4 deb.debian.org
```

All four packets returned; DNS resolution worked and average RTT was 19.738 ms.

### 2. Configure package repositories and update

**Host:** pve7040, root shell. Backed up the original DEB822 source files and disabled the subscription-only Proxmox and Ceph repositories; Ceph is not part of this deployment.

```bash
cp -av /etc/apt/sources.list.d /root/apt-sources-backup-$(date +%F-%H%M%S)
mv -v /etc/apt/sources.list.d/pve-enterprise.sources /etc/apt/sources.list.d/pve-enterprise.sources.disabled
mv -v /etc/apt/sources.list.d/ceph.sources /etc/apt/sources.list.d/ceph.sources.disabled
cat > /etc/apt/sources.list.d/pve-no-subscription.sources <<'REPO'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
REPO
apt update
apt full-upgrade
```

Debian Trixie, updates and security repositories remained enabled. APT retrieved signed package metadata without reported errors and identified 242 upgrades. I installed the updates and checked the installed and running kernel. The no-subscription repository suits a lab; it is not the enterprise support channel. Rollback of repository settings is possible from the saved directory; reverting sources does not undo package upgrades.

```bash
apt list --upgradable
dpkg -l 'proxmox-kernel-*' | grep '^ii'
pveversion
uname -r
```

The running kernel was initially 7.0.2-6-pve with 7.0.14-37-pve installed. Removed the installation USB and rebooted only the empty 7040. Confirmed the newer kernel, zero outstanding upgrades (before reboot), recent uptime and no failed units. If the new kernel cannot boot, use the previous installed kernel through the boot menu.

### 3. Establish hardware and storage baseline

**Host:** pve7040.

```bash
lscpu | grep -E 'Model name:|^CPU\(s\):|Virtualization:'
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
pvesm status
```

| Component | Observed |
| --- | --- |
| CPU | Intel Core i5-6500T, 4 logical CPUs, VT-x |
| RAM | 11 GiB reported usable; approximately 12 GB installed (inventory estimate) |
| Swap | 8 GiB |
| SSD | 238.5 GiB detected; nominal 256 GB |
| Root | 69.2 GiB ext4 logical volume |
| VM/LXC storage | 140.9 GiB LVM-thin pool |
| Local storage | Active, ~8% used |
| Local-LVM | Active, 0% used |

### 4. Check existing cluster and readiness

**Host:** datto. Confirmed the existing Enterprise-Lab cluster was already quorate with two members (configuration version 2). No new cluster was created.

```bash
pvecm status
pvecm nodes
cat /etc/pve/corosync.conf
pveversion
```

**Host:** each existing node. Verified versions, system health and synchronized time.

```bash
pveversion
uname -r
systemctl --failed
timedatectl status
```

**Host:** pve7040. Set these variables privately to the existing nodes' verified management addresses.

```bash
ping -c 20 "$DATTO_IP"
ping -c 20 "$PVE7070_IP"
timedatectl status
hostname
hostname -f
qm list
pct list
cat /etc/pve/storage.cfg
cat /etc/hosts
```

| Destination from 7040 | Received | Loss | Average RTT | Maximum RTT |
| --- | ---: | ---: | ---: | ---: |
| Datto | 20/20 | 0% | 0.566 ms | 0.653 ms |
| 7070 | 20/20 | 0% | 0.753 ms | 1.134 ms |

All three clocks reported synchronization and active NTP. The joining node had no VMs or containers and used standard local storage definitions. Short ICMP tests are a baseline, not a sustained network reliability test.

### 5. Establish a production recovery path

**Host:** datto. Existing VM archives were 33 days old. No standard scheduled backup configuration was found; this does not rule out external automation. Reviewed the backup inventory, storage definitions, VM configuration and the currently mounted media export.

```bash
pvesm list nas-backups --content backup
df -h /mnt/pve/nas-backups
qm config 100
findmnt --mountpoint /mnt/nas-restore
```

After explicit approval, created a new snapshot-mode VM backup with Zstandard compression and no pruning. The production VM stayed running; backup I/O can temporarily reduce performance and a guest can briefly pause.

```bash
vzdump 100 --storage nas-backups --mode snapshot --compress zstd --remove 0
```

Verified the new archive and all older archives were present. Tested the compressed stream with the actual newly created archive (set `ARCHIVE` to the correct local path):

```bash
zstd -t "$ARCHIVE"
```

| Backup evidence | Observed |
| --- | --- |
| New VM 100 archive | 23,623,265,285 bytes (~22.00 GiB) |
| Decompressed stream checked | 45,494,392,832 bytes (~42.37 GiB) |
| Earlier VM 100 archive | 32,800,475,326 bytes (~30.55 GiB) |
| Existing archives | Preserved; four total after backup |
| Backup share quota | 150 GiB |
| Available after backup | ~86 GiB (rounded) |
| ZSTD integrity | No error reported |

The compressed-stream check is not a VMA semantic validation or a restore test. The VM backup does not include externally mounted VirtioFS data. The earlier Immich isolated restore documented in the TrueNAS case study was an earlier test, not a restore of today's backup.

Backed up the existing cluster configuration to a private root-only archive:

```bash
BACKUP="/root/enterprise-lab-config-$(date +%F-%H%M%S).tar.gz"
umask 077
tar -czf "$BACKUP" -C /etc pve
ls -lh "$BACKUP"
tar -tzf "$BACKUP" >/dev/null && echo "Configuration archive verified"
```

The archive was approximately 20 KiB and readable, with mode 0600. Keep it private; it may contain cluster credentials. It is not a complete supported cluster rollback or independent off-host recovery copy.

### 6. Join the existing cluster

**Host:** pve7040 ONLY. Confirm hostname and no guests before proceeding. This change was explicitly approved. Joining replaces the joining node's cluster filesystem configuration, merges authorized SSH keys and changes its management certificate. It can briefly disconnect the web interface; it must not be run on an existing member.

```bash
pvecm add "$DATTO_IP"
```

Enter the existing member's root password privately. For future joins, independently verify the displayed certificate fingerprint on the existing member **before** accepting (use the active TLS certificate; in this installation it was the default node certificate):

```bash
# Existing Datto shell, not the 7040
openssl x509 -in /etc/pve/local/pve-ssl.pem -noout -fingerprint -sha256
```

The actual join succeeded: API login, join request, local database backup, quorum, node files and certificate generation, SSH-key merge and service restart. In this session the fingerprint was accepted before independent comparison; a later comparison on Datto matched exactly. Never publish the fingerprint. If the shell disconnects, inspect membership from a healthy existing node before retrying; do not blindly rerun or reboot other nodes. Escalate partial-join recovery and use the documented Proxmox removal procedure if required.

### 7. Integrate shared backup storage

On the 7040, `pvesm status` initially reported `nas-backups` inactive and NFS access denied. TrueNAS's backup export authorized only the original two nodes.

In TrueNAS, opened **Shares → UNIX (NFS) Shares → Proxmox VM Backups → Edit** for `/mnt/backups/proxmox`. Added only the 7040's reserved management address under **Hosts**, retaining both existing entries and all other settings; saved with approval. Did not modify the Docker media or Immich exports, or open the backup export to the entire LAN. Rollback: remove only the added host and save, then recheck access from the original members.

The 7040 subsequently mounted the NFS 4.2 share read/write and listed all four backup archives. Both original nodes still listed the same archives. A write test from the 7040 was not performed.

## Verification

**Host:** each Proxmox node.

```bash
pvecm status
pvecm nodes
pvesm status
pvesm list nas-backups --content backup
systemctl --failed
```

Final independent quorum checks from all three nodes reported:

```text
Name: Enterprise-Lab
Config Version: 3
Transport: knet
Secure auth: on
Nodes: 3
Quorate: Yes
Expected votes: 3
Total votes: 3
Quorum: 2
```

Node IDs were 1 (Datto), 2 (7070), 3 (7040). The existing two-node design required both votes; the new three-node design can maintain quorum with two members, assuming communication remains healthy. No controlled failure test was conducted.

**Host:** Datto and 7070, respectively.

```bash
qm list
# Datto only:
findmnt --mountpoint /mnt/nas-restore
```

VM 100 and VM 200 were both running. Datto's VM process ID was unchanged from before the join. The current Docker media mount remained NFS 4.2, and the four VM archives remained visible from all three nodes. The 7070 and 7040 reported zero failed systemd units; Datto reported zero during pre-join checks.

**Guest:** Ubuntu Docker VM 100.

```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}"
docker exec jellyfin sh -c 'ls -1 /data/media/movies | head -5'
```

Observed 20 running containers, including Jellyfin, Home Assistant, media automation services, Portainer and monitoring tools. Four reported healthy: Jellyfin, Homepage, Uptime Kuma and cAdvisor. Two stopped containers were already stopped beforehand. Jellyfin listed media files successfully; file names are intentionally not published. Container state and unchanged VM uptime support continuity but are not a continuous SLA measurement. Immich's VM was running; application login, photo access and backups were not retested.

## Screenshots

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

## Troubleshooting

| Symptom | Diagnosis and resolution | Evidence |
| --- | --- | --- |
| Datto unreachable during physical equipment movement | Restarted host; exact cause not established. Verified VM, NFS mounts, container state and Jellyfin access before continuing. | Failed initial ping; subsequent host and guest checks passed. |
| Candidate IPv4 address already responding | Rejected candidate. Reserved the actual DHCP lease for the new NIC instead of relying on an unanswered ping. | Reservation confirmed and 7040 connectivity passed. |
| Installer fields would not accept typing | Keyboard was connected to the wrong host. Moved it to the 7040. | Installation summary accepted. |
| Enterprise-only repositories on fresh install | Backed up configuration, disabled unused subscription sources and added the correct Trixie no-subscription source. | APT refreshed successfully, 242 updates available; updated system booted. |
| NFS mount denied on new cluster member | Backup export contained only original hosts. Added the new host individually. | Active NFS 4.2 mount and archive enumeration from all three nodes. |
| Legacy `media` storage inactive on Datto | Retired USB mount entry remains. VM 100 uses local VM disk plus VirtioFS; current NFS mount is healthy. Left legacy configuration intact pending dependency audit. | `pvesm status` warned; Jellyfin file listing succeeded. |

## Security Considerations

- Keep IPs, MACs, WAN addresses, credentials, certificate fingerprints, serials, UUIDs and original configuration archives out of the public repository.
- Use the private inventory to resolve command variables; expose no management port on the internet. Remote access remains the existing Tailscale/SSH design; not retested here.
- Limit NFS export to individual approved hosts. A read/write mount is not evidence of successful writes or authenticated encryption.
- Verify the peer certificate before accepting future joins. The post-join fingerprint comparison matched in this session.
- Verify the shell and physical disk before destructive operations. Preserve old backups and review package sources and signed metadata.
- Do not publish a raw cluster configuration archive or backup file; both can include secrets.

## Lessons Learned

- Check DHCP assignments instead of assuming a silent ping means an address is available.
- Host, guest, container and NAS export checks test different layers of the system.
- Cluster configuration is shared automatically; host-specific NFS authorization still has to be updated.
- Three votes improve quorum resilience, not workload availability. Single LAN link, local disks, NAS dependency, PCI passthrough and VirtioFS complicate failover.
- Backup existence and compression integrity do not prove recoverability. Test restoring VM and application data together.
- Establish checkpoints and preserve evidence before risky changes; verify production after each change.

## Next Steps

1. Create scheduled Proxmox backups with retention consistent with the 150 GiB quota and verify successful jobs.
2. Refresh VM 200 backup; verify Immich application, photo storage and independent database/library backup.
3. Test restore of the new VM 100 archive in isolation and protect the external TrueNAS data; retain an independent off-NAS copy.
4. Investigate Datto's connectivity interruption and single Corosync link; baseline sustained network performance.
5. Review VM 100 automatic startup (`onboot: 0` observed) and storage dependencies before changing it.
6. Audit the retired `media` entry and clean it up only after all dependencies are checked.
7. Verify 7040 backup writes when a lab guest exists; plan VLANs and hardwired Wi-Fi/camera expansion separately.
8. Build the isolated cybersecurity lab on the empty 7040; evaluate HA requirements rather than enabling HA by assumption.

## Suggested Commit

```text
docs(proxmox): document three-node cluster expansion and NFS verification
```
