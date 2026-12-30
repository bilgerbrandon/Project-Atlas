# Phase 08 — Monitoring and Security

## Goal

Provide useful visibility into host health, storage, containers, service uptime, logs, and security events.

## Completed milestones — 2026-12-29

- [Atlas Home wall dashboard](Atlas-Home-Wall-Dashboard.md): 3D-printed wall mount, local live doorbell stream, weather, lighting, entertainment controls, and fullscreen tablet presentation.
- [Doorbell tablet automation](Atlas-Doorbell-Tablet-Automation.md): physical doorbell press opens the enlarged camera feed on the registered tablet and closes automatically after 30 seconds. Native Reolink phone alert confirmed.

Permanent camera installation, recording, retention, mobile dashboard, and long-duration stability are still in progress. The wall tablet is a display and control surface, not a substitute for validated surveillance recording.

## Planned Components

- Wazuh
- Uptime monitoring
- Metrics collection
- Grafana dashboards
- Centralized logs
- Storage health alerts
- Proxmox notifications
- Docker health checks

## Monitoring Priorities

1. Host availability
2. RAID and disk health
3. Storage capacity
4. VM and container state
5. Backup success
6. High CPU, memory, or temperature
7. Authentication failures
8. Unexpected exposed ports

## Documentation Requirements

- What is monitored
- Alert threshold
- Alert destination
- Expected response
- False-positive notes
- Recovery procedure

---

[← Return to Project Atlas](https://github.com/bilgerbrandon/Project-Atlas/blob/main/README.md) · [Documentation index](../README.md)
