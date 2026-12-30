# Proxmox VE & Ceph Operations — read-only checks and gated cluster runbooks

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![GitHub](https://img.shields.io/github/stars/ZQM-Computing/proxmox-ceph-operations?style=social)

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

[![Validate scripts](https://github.com/ZQM-Computing/proxmox-ceph-operations/actions/workflows/validate.yml/badge.svg)](https://github.com/ZQM-Computing/proxmox-ceph-operations/actions/workflows/validate.yml)

Operational runbooks and scripts for **Proxmox VE virtualization and Ceph storage**: cluster health checks, backup and restore planning, cloud-init VM templates, Ceph OSD replacement, and upgrade checklists. The material is for administrators operating hyperconverged infrastructure who need ordered procedures, preflight gates, rollback considerations, and failure-mode awareness; test commands in a lab and confirm version-specific behavior before using them on production clusters.

No theory-first filler: every procedure states its order of operations, the checks that gate each step, and the failure it exists to prevent.

## Purpose and scope

Operational runbooks and read-only scripts for small Proxmox VE and Ceph clusters. The scripts observe; the runbooks may mutate cluster/storage state and require explicit preflight and recovery review.

## Status

**Status:** Active, public.

**What this repository is:** Proxmox VE + Ceph operations material — cluster health-check routines, backup and restore discipline, cloud-init VM templates, OSD replacement procedure, and upgrade checklists.

**What it contributes:** Part of the ZQM Computing engineering portfolio. This repository focuses on infrastructure operations for small Proxmox VE and Ceph clusters; it is related to, but not itself a geospatial cookbook. The geospatial cookbook index is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Validation scope:** CI checks the scripts and documentation configured in this repository. Passing checks do not certify a live cluster, validate every runbook against every supported version, or substitute for a tested restore procedure. Verify all commands against the installed Proxmox VE and Ceph versions before use.

## Who this is for

Homelabbers graduating to a second node and wondering what "operating Ceph" actually involves day to day; small-shop and consultancy admins running Proxmox in production without a dedicated infrastructure team; and anyone evaluating hyperconverged storage who wants the operational truth — quorum is a network property, replication is not backup, and nearfull is a planning failure — before the purchase order, not after the first outage.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Bash on the relevant Proxmox VE or Ceph node.
- `ceph` CLI for `ceph_health_check.sh`.
- Proxmox VE CLI tools (`pvecm`, `qm`, `pct`, `pvesm`) for `pve_node_report.sh`.
- A directory containing vzdump archives for `backup_freshness.sh`; it does not query PBS APIs or reconcile missing guests automatically.

## Quickstart

Start with the read-only reports before following any state-changing runbook. Run on the appropriate Proxmox/Ceph node with the documented CLI prerequisites:

```bash
bash scripts/ceph_health_check.sh
bash scripts/pve_node_report.sh
bash scripts/backup_freshness.sh /path/to/backup/directory
```

The Ceph health script exits 0 only for HEALTH_OK; the Proxmox node report inventories quorum, nodes, guests, storage, and host load. The backup freshness script requires a directory containing vzdump archive files and does not query PBS APIs or reconcile missing guests automatically. These scripts are observational; runbooks can change cluster/storage state and require their own preflight and recovery review.

### Usage

The scripts are observational and read-only; the runbooks include commands
that change cluster state or storage. Review each procedure's preflight gates,
version-specific notes, and recovery path before executing any mutating step.
Start with the cluster health runbook for routine checks.

### Script prerequisites

- Bash on a Proxmox VE node or Ceph monitor/admin node, as appropriate.
- `ceph` CLI for `ceph_health_check.sh`.
- Proxmox VE command-line tools (`pvecm`, `qm`, `pct`, `pvesm`) for `pve_node_report.sh`.
- A directory containing vzdump archive files for `backup_freshness.sh`; it does not query PBS APIs or reconcile missing guests automatically.

### Getting the scripts

No installation — clone the repository; scripts run directly with bash.

## Examples / Patterns

**Runbooks** ([`runbooks/`](runbooks/))

| Runbook | Covers |
| --- | --- |
| [Cluster health](runbooks/cluster-health.md) | Daily/weekly/monthly checks, quorum, PG states, red-state first moves |
| [Backup discipline](runbooks/backups.md) | PBS + archive tiers, verification, freshness monitoring, restore drills — and why Ceph replication is not a backup |
| [OSD replacement](runbooks/osd-replacement.md) | Graceful drain vs. dead-disk path, backfill throttling, Proxmox `pveceph` notes |
| [VM templates](runbooks/vm-templates.md) | Cloud-init template builds, clone-and-personalize, template hygiene |
| [Upgrade checklist](runbooks/upgrade-checklist.md) | Sequenced Proxmox + Ceph upgrades with health gates and the `noout` discipline |

**Scripts** ([`scripts/`](scripts/)) — all read-only; they report, they never mutate:

| Script | What it does |
| --- | --- |
| `ceph_health_check.sh` | Health summary + detail; exits nonzero unless `HEALTH_OK` (cron/monitoring friendly, `--json` mode) |
| `pve_node_report.sh` | One-shot snapshot: quorum, nodes, guests, storage, load |
| `backup_freshness.sh` | Reports the newest discovered vzdump archive per guest and flags stale archives; guests with no matching archive are not listed and must be reconciled against the VM/container inventory |

**Design notes** ([`docs/design-notes.md`](docs/design-notes.md)) — failure domains, pool layout by workload (including the raster-vs-database tiering call for geospatial data), cluster networking, and capacity posture for 3–8 node clusters.

## Design principles

1. **Read-only by default.** Every script here only observes. Procedures that mutate are written as runbooks with explicit gates, not hidden inside automation.
2. **Order is the safety mechanism.** Upgrade and OSD procedures specify the sequence and the health checks between steps; the steps themselves are easy.
3. **Restore is the product.** Backup guidance is organized around verification and timed restore drills, not capture settings.
4. **Small-cluster honest.** Advice is scoped to 3–8 nodes and says where it stops applying, instead of pretending enterprise patterns shrink for free.

## Repository layout

```text
.
├── runbooks/   # health, backups, OSD replacement, templates, upgrades
├── scripts/    # read-only health/report/freshness scripts (bash)
├── docs/       # design notes for small hyperconverged clusters
└── .github/    # CI: shellcheck + bash syntax on the scripts
```

## Validation

The validate.yml workflow runs bash -n scripts/*.sh and ShellCheck when it is available on the self-hosted runner. If ShellCheck is absent, the workflow reports that it was skipped after syntax validation. CI does not connect to Proxmox VE or Ceph, execute runbooks, verify backup/restore, test quorum behavior, or validate any live cluster version. A green workflow is a script syntax/lint check, not operational certification.

## Coordinate reference systems and spatial semantics

This repository documents Proxmox VE and Ceph infrastructure operations. It does not process geographic coordinates, spatial geometry, map projections, or geofences; CRS/SRID, axis order, and spatial units are not applicable to its scope.

## Data provenance and licensing

Examples and runbooks describe infrastructure commands and operational procedures; do not copy private cluster hostnames, addresses, topology, configuration, credentials, or backup contents into public examples. Repository code and documentation are MIT-licensed as stated in the License section; Proxmox VE, Ceph, and third-party tools retain their own terms.

## Performance and operational limits

The health and node-report scripts gather bounded status snapshots; they are not continuous monitors or performance benchmarks. The backup freshness script scans a supplied directory for recognized vzdump filenames, reports the newest found archive per guest, and does not list guests with no matching archive. Reconcile its output against the VM/container inventory and validate actual restore procedures. The runbooks are scoped to small 3–8 node clusters and state where assumptions stop applying.

## Security

The scripts are read-only by design, but runbooks include commands that change cluster state, storage, OSD placement, and upgrade posture. Review every preflight gate, version-specific note, and rollback/recovery path before execution. Run only with the minimum required administrative access and on the intended cluster. Protect backup archives and configuration output; do not publish hostnames, addresses, secrets, or cluster topology from private deployments. Test restore paths in a controlled environment before relying on them.

## Relationships

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line examples for conversion, reprojection, clipping, and mosaicking
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for ZQM Computing geospatial cookbooks

## Maintenance

Maintained independently by ZQM Computing. CI validates Bash syntax and runs ShellCheck only when installed on the runner. Recheck Proxmox VE, Ceph, and CLI versions against the target cluster before applying procedures. Keep scripts observational; any mutating automation requires a separate explicit runbook, approval gate, and recovery plan.

Maintained by [ZQM Computing](https://github.com/ZQM-Computing). Validate procedures against the deployed Proxmox VE and Ceph versions and test recovery steps in a controlled environment before relying on them.

## Contributing

Corrections from your own cluster scars are the most valuable contributions here — especially version-specific behavior. See [`CONTRIBUTING.md`](CONTRIBUTING.md). Scripts must stay read-only and pass shellcheck.

## License

MIT — see [`LICENSE`](LICENSE).

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Play more. Plan less.</em><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->
