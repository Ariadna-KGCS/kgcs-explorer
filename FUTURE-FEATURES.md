# kgcs-explorer — Future features

Candidate features beyond v1. **v1 shipped 2026-07-12** (see `IMPLEMENTATION.md` §8 and `artifact/kgcs-explorer.html`); nothing here blocks it. Grouped by dependency, since several items need upstream work before the explorer can surface them.

## Graph version awareness

The gap that motivated this list: the explorer should always make explicit *which* KGCS it is exploring.

- ~~**v1 (in scope)**: static header label — "kgcs-spec 1.0.0 (frozen) · built by kgcs-pipeline".~~ ✅ **Shipped in v1** (probe confirmed no build-metadata node exists in the graph).
- **Dynamic version detection**: `kgcs-pipeline` writes a `BuildMetadata` node at load time (`specVersion`, `buildTimestamp`, `pipelineCommit`, `sourceSnapshots`: NVD feed date, ATT&CK/CWE/CAPEC/KEV/EPSS catalog versions; spec module `build-metadata-v1.0.owl`, tag v1.1.0); the explorer reads and displays it, and can warn when the build is stale. *Pipeline side exists; the explorer does not read it yet. Depends on: explorer only.*
- **Version picker at startup**: initial configuration screen asking which KGCS to explore (e.g. v1.0 baseline vs a future KGCS 2.0 build, or dev/pre/pro environments), remembered in `localStorage`; the rest of the UI carries the selected version as a persistent header badge. *Depends on: one MCP endpoint per database, or database parameter support in kgcs-neo4j.*

## Update control plane

The portal stays strictly read-only towards the graph — loads are `kgcs-pipeline` territory (constraints first, causal-chain order, idempotent MERGE). But it can *orchestrate* updates without writing a single node:

- **Freshness diff vs official sources**: compare the graph build against upstream (NVD modified feed, ATT&CK/CWE/CAPEC release versions) and show "N CVEs modified upstream since this build". The artifact CSP cannot fetch arbitrary URLs, so the check needs a helper: an MCP tool that fetches source metadata, or a scheduled task that stores the result where the portal can read it. *Depends on: helper MCP or scheduled task.*
- **One-click update trigger**: an "Update KGCS" button calling `window.cowork.runScheduledTask(taskId)` wired to a Cowork scheduled task that runs the `kgcs-pipeline` incremental load; the portal then shows before/after stats. The graph write path stays entirely inside the pipeline. *Depends on: kgcs-pipeline incremental/update mode + a configured scheduled task.*

## Explorer-only (no upstream changes)

- **Semantic zoom into standards** — ✅ **base version shipped in v1** (post-MVP addition): clicking a standard zooms the canvas into its internal labels with live counts and intra-standard relationships (MATCHES_PLATFORM, HAS_CONFIGURATION/HAS_NODE/REFERENCES, CHILD_OF self-loop, SUBTECHNIQUE_OF, PART_OF); external edges listed as text; back button returns to the 9-layer chain. Remaining beyond v1:
  - **Hierarchy drill-down**: expand CHILD_OF / SUBTECHNIQUE_OF into navigable trees with counts per level, instead of a single aggregated edge.
  - **Cross-standard edges drawn in zoom**: render the external edges graphically (grayed stubs) instead of the current text list.
  - **Coverage-gap overlay**: the expanded view also renders, as dashed edges, relationships that the official source files define but the current KGCS build does not load yet (e.g. CWE PeerOf/CanPrecede, CAPEC↔ATT&CK mappings beyond IMPLEMENTS, richer intra-ATT&CK relations). Present-vs-missing doubles as a visual coverage roadmap for KGCS 2.0. *Depends on: the coverage matrix in `kgcs-spec/mappings/` as the authoritative catalog of official-schema relationships; loading the missing edges themselves is kgcs-spec 2.0 + kgcs-pipeline work.*
- **Chain completeness funnel**: per-layer attrition metrics — % of CVEs with CWE, % of CWEs reaching CAPEC, % reaching ATT&CK — rendered as a funnel; quantifies where the causal chain thins out.
- **Data freshness indicator**: latest CVE published/modified date in the graph vs today (probe `Vulnerability` date properties first).
- **Saved explorations**: recent searches and pinned entities in `localStorage`.
- **Entity comparison**: two entities side by side with their downstream chains (e.g. two CWEs, two techniques).
- **Neighborhood subgraph view**: 1–2 hop subgraph around an entity rendered with Mermaid (allowed CDN), respecting chain direction.
- **Result export**: download any ranking or entity list as CSV/JSON.
- **Language toggle**: Catalan / English UI.

## Discovered during v1 implementation (see `IMPLEMENTATION.md` §8 deviations)

- **Name search over CVEs**: v1 restricts free-text search to the small labels (CWE→ENGAGE) because the graph has no full-text indexes and `Vulnerability` has no name property; CVEs resolve by exact id only. A useful upgrade would search `Reference.referenceUrl` or a future description property. *Depends on: kgcs-pipeline loading CVE descriptions and/or creating full-text indexes.*
- **Exact vendor ranking**: v1 derives the vendor from the CPE string in `PlatformConfiguration.criteria` because the full `AFFECTS → MATCHES_PLATFORM` traversal exceeds the MCP transaction timeout. Exact resolution against `Platform.vendor` (covering version-range matches without explicit criteria vendor) needs either a precomputed aggregate written by the pipeline or a configurable timeout in the kgcs-neo4j MCP. *Depends on: kgcs-pipeline aggregate node or MCP timeout config.*

## Needs upstream (kgcs-spec 2.0 / kgcs-pipeline)

- **Decision-layer overlays**: KEV flag, EPSS score and percentile, SSVC decision points on entity cards; new rankings (top CVE by EPSS, KEV coverage per platform). The decision leaves (`KevEntry`, `EpssScore`, `SsvcDecision`, edges `HAS_KEV_ENTRY`, `HAS_EPSS`, `HAS_SSVC`) shipped in kgcs-spec 1.2.0 and the pipeline loads them (build `kgcs-2026-11`: 1,765 / 398,784 / 210,258 leaves). *Depends on: explorer work and a graph built at spec ≥ 1.2.0; no 2.0 needed.*
- **VEX-aware views**: filter affected configurations by VEX statements. *Depends on: KGCS 2.0 deltas landing in spec and pipeline (VEX is not mapped in spec 1.2).*
- **Scheduled digest**: weekly Cowork scheduled task that snapshots global stats and reports deltas (new CVEs loaded, growth per layer) — most useful once the pipeline reloads regularly.

## Needs kgcs-server

- **"Ask the agents" mode**: free-text questions routed through the orchestrator (`/ask`) or the kgcs-server MCP (Roadmap v3 · F3) instead of raw templates — grounded natural-language answers with the agents' confidence and provenance, replacing the v1 `askClaude` summary button.
- **Provenance/confidence display**: render source-separated provenance and confidence scores exactly as the agent response contracts define them.
