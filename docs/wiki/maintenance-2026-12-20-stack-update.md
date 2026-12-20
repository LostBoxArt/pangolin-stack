---
title: "Stack maintenance — 2026-12-20"
slug: maintenance-2026-12-20-stack-update
type: maintenance
status: active
tags: ["homelab", "maintenance", "containers"]
aliases: ["2026-12-20 stack updates"]
entities:
  primary: maintenance-2026-12-20-stack-update
  mentions: ["cloudnode", "rammus"]
related: ["./index.md", "./runbooks/backup-recovery.md"]
sources: ["docs/wiki/maintenance-workflow.md"]
confidence: high
audience_level: operator
last_ingested: 2026-12-20
last_lint: 2026-12-20
---

# Stack maintenance — 2026-12-20

The operator updated individual services sequentially and checked their running image, health and relevant endpoints. This is a dated record, not a claim that the listed versions remain current.

## Completed

- CloudNode: landing nginx Alpine image refreshed (nginx 1.31.11); CrowdSec Web UI 2026.12.3 → 2026.12.11; Prometheus agent 3.16.0 → 3.17.0; Dockhand 1.0.61 → 1.0.62; Pocket ID 3.0.0 → 3.2.0; Traefik 3.8.1 → 3.8.3; Homarr 2.16.0 → 2.17.1; Gerbil 1.6.0 → 1.6.1.
- Rammus: arr-mcp 2.8.1 → 2.10.0; Prowlarr 3.1.0.5799 image ls170 → ls173; qBittorrent 5.3.1 image ls492 → ls494; Prometheus 3.16.0 → 3.17.0; Traefik 3.7.21 → 3.8.3; dashdot 6.3.4 → 7.0.0; Plex image ls337 → ls338; Newt 1.22.1 → 1.22.2.
- All 24 configured service probes were up after the changes. The Prometheus agent resumed remote write. Prowlarr still listed four enabled indexers; qBittorrent still reported 27 torrents. These checks do not prove every authenticated user workflow.
- Pocket ID's coordinated export was imported into an isolated old-image canary and checked before the upgrade; interactive passkey login was not tested. Reload browser sessions after identity-provider changes if necessary.
- Dashdot 7 accepted the existing legacy environment settings; they are deprecated upstream, and its generated configuration is not persisted outside the container. Review explicit YAML persistence before relying on future environment-compatibility behavior.

## Recovery checks and follow-up

- Homarr's database migration was first checked on an isolated copy; production database integrity and board, application, integration and widget counts were checked afterward. Authenticated login, visual layouts, widgets and live integrations were not tested.
- Plex was backed up while quiescent with database integrity and independent archive-manifest verification. Its healer timer was restored and enabled afterward. Plex API and libraries responded; actual playback and hardware transcoding were not tested.
- Before changing Gerbil and Newt, detached host-local rollback timers were exercised on disposable Compose stacks. Gerbil's test included forced recreation of its namespace-dependent container. Gerbil and then Newt were upgraded; Traefik was recreated against Gerbil's new namespace. The tunnel-backed public route returned 200 after reconnecting, and both timers were cancelled. These local recovery timers do not protect against a host or Docker failure; an independent out-of-band route was not established.
- NASUS node-exporter was unreachable while independent ping and NFS probes were reachable. A subsequent direct read of all five RAID arrays showed `degraded=0` and `clean`; one single-member RAID1 array has no redundancy despite being clean. The most recent NAS off-site backup attempt had failed; verify recovery before relying on it.
- A qBittorrent proxy monitoring alert remained firing; check the proxy directly and confirm telemetry freshness before treating it as a live outage.

Rollbacks must use matching pre-upgrade data snapshots and image versions. Preserve private backups, credentials and encryption keys outside the public repository. Live Compose edits are separate from this documentation-only record and must be reconciled with the actual deployment source before a later redeploy.
