# POLIS

**Location registry infrastructure for state and local government.**

Every address gets a permanent identity. Every change is tracked. Every version is verifiable. Every difference is computable in milliseconds.

---

## The Problem

A typical county maintains 6 to 10 copies of address data across different systems — E-911, permitting, tax roll, utility billing, elections — each drifting independently. There is no authoritative source of truth. There is no version history. There is no efficient way to detect what changed, verify that two systems agree, or trace a record back to its source.

GIS analysts spend 20–40% of their time investigating discrepancies that shouldn't exist. Nightly ETL jobs move hundreds of megabytes regardless of whether anything changed. Downstream systems diverge silently.

## The Approach

Polis applies proven patterns from software infrastructure — content addressing, Merkle trees, immutable snapshots, deterministic pipelines — to spatial data.

**Locations, not records.** Every physical place gets a stable LocationId that persists across data updates, format changes, and source system migrations. A location can have multiple address representations, multiple source links, and a position in a spatial hierarchy.

**Content-addressed features.** Every location has a BLAKE3 content hash computed from its geometry and attributes. Diff two snapshots by comparing hashes — identify exactly which records changed out of 400,000 in milliseconds.

**Full provenance.** Every source record is linked to every location with a complete decision trace: matching tier, confidence score, parcel alignment, geographic distance, parse quality. The 30-second investigation that replaces the multi-day detective project.

**Open formats.** The registry is stored as Apache Parquet files, queryable by DuckDB in-process with no server. No enterprise geodatabase, no SQL Server license, no vendor lock-in. The same files work on a laptop, a server, or cloud object storage.

## Tiered Quality Model

Polis is designed to be useful the moment you upload your first dataset, and to improve incrementally as additional layers become available.

| Tier | Name         | You Provide        | You Get                                                                                            |
| ---- | ------------ | ------------------ | -------------------------------------------------------------------------------------------------- |
| 1    | **Identity** | Address points     | Stable LocationIds, version history, source provenance, deduplication, content-addressed snapshots |
| 2    | **Anchored** | + Parcels          | Parcel-linked identities, high-confidence spatial dedup, site-to-unit hierarchy                    |
| 3    | **Routable** | + Road centerlines | Dispatch-quality access points computed from parcel-road geometry                                  |

No need to coordinate three departments before seeing value. Start with what you have.

## Architecture

```
Source Data (Shapefile, GeoJSON, CSV, Feature Service)
    │
    ▼
┌─────────────────────────────────────────────┐
│  Pipeline (Rust)                            │
│  S1 Parse ─▶ S2 Validate ─▶ S3 Dedup       │
│  S5 Resolve Identities ─▶ S8 Publish       │
│  Deterministic: same input = same output    │
└─────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────┐
│  Snapshot (Parquet)                         │
│  locations.parquet                          │
│  address_versions.parquet                   │
│  source_links.parquet                       │
│  access_points.parquet                      │
│  manifest.json (Merkle root, metadata)      │
└─────────────────────────────────────────────┘
    │
    ▼
  DuckDB reads Parquet natively ─▶ Dashboard, API, Export
```

**Key properties:**

- **Deterministic** — same input produces byte-identical output, every time
- **Content-addressed** — per-feature BLAKE3 hashing with Merkle root per snapshot
- **Incremental** — downstream consumers sync only the delta, not the full dataset
- **Portable** — Parquet files on local disk, NFS, or S3. DuckDB reads all of them.

## Current Status

The core pipeline is operational and processing real-world data. Identity resolution, spatial deduplication, parcel linkage, content hashing, Merkle tree computation, and Parquet snapshot publishing are working and producing deterministic results.

The governance UI (dashboard, search, location detail, review queue) is in active development.

We are looking for **pilot jurisdictions** willing to run their address data through the pipeline. If you can share an address point layer, we can run it and show you the results. [Get in touch →](mailto:hello@polis.dev)

## Documentation

- [Landing page](https://polis-dev.github.io/polis-dev) — overview and interactive demo
- [White paper (PDF)](./polis-whitepaper.pdf) — full technical introduction

---

_Polis · Location Registry Infrastructure · DuckDB + Parquet + BLAKE3_
