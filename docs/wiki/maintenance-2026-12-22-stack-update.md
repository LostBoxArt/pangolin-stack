---
title: "Stack maintenance — 2026-12-22"
slug: maintenance-2026-12-22-stack-update
type: maintenance
status: active
tags: ["homelab", "maintenance", "containers"]
aliases: ["2026-12-22 stack updates"]
entities:
  primary: maintenance-2026-12-22-stack-update
  mentions: ["cloudnode", "rammus"]
related: ["./index.md", "./runbooks/backup-recovery.md", "./maintenance-2026-12-20-stack-update.md"]
sources: ["docs/wiki/maintenance-workflow.md"]
confidence: high
audience_level: operator
last_ingested: 2026-12-22
last_lint: 2026-12-22
---

# Stack maintenance — 2026-12-22

This dated record describes the reviewed update candidates; versions are observations, not a guarantee of current upstream freshness. Targeted services were recreated individually. No whole-stack deployment was performed.

## Results

- CloudNode: Pocket ID 3.2.0 → 3.3.0. SearXNG was already running the current rolling image at deployment time; its local JSON endpoint was checked without recreation.
- Rammus: Plex image ls338 → ls339; qBittorrent image ls494 → ls495; arr-mcp 2.10.0 → 2.11.0; Scryer 0.23.3 → 0.24.0; dashdot 7.0.0 → 8.0.0. The LinuxServer image rebuilds did not change their application version strings.
- All 24 configured service probes were up after the maintenance. The request service and Pocket ID discovery returned HTTP 200; qBittorrent retained its prior torrent hashes and was seeding; arr-mcp's Prowlarr, qBittorrent and Plex read-only calls succeeded.
- Pocket ID's coordinated export was imported into a matching old-image isolated canary and migrated to a healthy candidate; a fresh stopped-state export and database backup were also checked. A fresh interactive passkey login was not tested.
- Plex and qBittorrent were backed up stopped with extracted-file manifest checks. The healer timer was restored to its active, enabled state. Plex database snapshots passed the matching application's SQLite checks, but full restored application boot and actual Plex playback or hardware transcoding were not tested.
- Scryer's stopped database backup included its WAL and SHM. Old- and new-image isolated restore canaries reached readiness; the latter also passed authenticated GraphQL and MCP tests. Its 0.24 release rebuilds wanted decisions and search indexes and tightens script schedule validation. Backup and configuration must be retained for rollback across the migration.
- The Scryer update exposed compatibility endpoints that made retired Sonarr and Radarr arr-mcp adapters return misleading data. Those two unused adapters were removed; Prowlarr, qBittorrent and Plex checks succeeded afterward. The retired services were not started.
- dashdot 8 changed storage-mount matching. Existing generated settings were preserved and mounted persistently; candidate and rollback image canaries passed HTTP checks, and root and EFI storage were visible afterward.

## Follow-up and boundaries

- The locally built qBittorrent proxy was not rebuilt; a newer Node base exists and its applicability requires review. Its Docker health and the monitoring alert disagreed, so investigate telemetry separately before treating it as an outage.
- NASUS node-exporter telemetry was unavailable during this pass; readable NFS alone does not establish current RAID health.
- Private backups and matching old images were retained. Extracting archives and checking database integrity do not prove a full application restore. The docs-only repository push does not synchronize live Compose changes; reconcile deployment sources before a future redeploy.
