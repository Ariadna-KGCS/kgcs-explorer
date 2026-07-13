# KGCS Explorer — Implementation Guide (v1, as built)

> **Status: v1 shipped 2026-07-12.** This document served as the build contract and now describes the artifact as built. Source of truth for the code: `artifact/kgcs-explorer.html`. The build log, verified properties per label and deviations are in **§8**. Everything below was verified against the live graph on **2026-07-12**; if the graph is reloaded, re-verify §4 and the §5.4.1 fixture.

## 1. Goal

A Cowork **artifact** (persistent HTML page created with `mcp__cowork__create_artifact`) that explores the KGCS Neo4j graph live through the `kgcs-neo4j` MCP server. Four sections in one page: Schema explorer, Entity search, Chain traversal, Top-N rankings. Design closed 2026-07-12 — the v2 schema-first mockup (metrics top, schema canvas, right context panel, version badge in header) was validated by the user — and built the same day. Three UX additions were requested and accepted post-MVP within v1 scope: per-section counts on entity cards, per-layer schema zoom, and a light/dark switch (details in §8).

## 2. Hard constraints (from repo CLAUDE.md)

1. Read-only, parameterized Cypher templates only. No free-text query construction, no string-built Cypher.
2. Preserve the causal chain `CPE → CVE/CVSS → CWE → CAPEC → ATT&CK → {D3FEND, CAR, SHIELD, ENGAGE}`. No shortcut edges in queries or UI (no direct CVE→Technique).
3. CVSS versions stay separate — never merge versioned scores.
4. Provenance stays source-separated (don't mix identifiers across taxonomies).
5. The sandbox cannot reach localhost — the `kgcs-neo4j` MCP is the only route to Neo4j.

## 2b. Graph version

The graph being explored is the database built by `kgcs-pipeline` from **kgcs-spec 1.0.0 (frozen)** — the only KGCS database in Neo4j today. v1 shows this as a **static label** in the header ("kgcs-spec 1.0.0 · kgcs-pipeline"). The §7.1 probe (`MATCH (m) WHERE any(l IN labels(m) WHERE l CONTAINS 'Meta') RETURN m LIMIT 5`) confirmed **no build-metadata node exists**, so the static label shipped as planned; dynamic detection remains a future feature (`FUTURE-FEATURES.md`).

## 3. Artifact API contract

- Create with `mcp__cowork__create_artifact`, listing the Neo4j tool in `mcp_tools`.
- In-page calls: `window.cowork.callMcpTool(toolName, { query, params })` → returns `{ content, structuredContent, isError }`. Parse with `r.structuredContent ?? JSON.parse(r.content[0].text)`. **Verified with the §7.3 probe artifact**: the artifact-side tool name is identical to the chat-side name (`mcp__kgcs-neo4j__read_neo4j_cypher`), and this MCP returns **no `structuredContent`** — the effective parse is `JSON.parse(r.content[0].text)`.
- `window.cowork.askClaude(prompt, data[])` → quick Haiku inference; use for the "natural-language summary" button on entity cards. Nothing else uses an LLM.
- Reads are transparently cached per page load; the host header already has a Reload button — do not build a refresh button.
- `localStorage` persists across reloads — as built it stores active tab, preferred N, selected ranking and theme choice.
- CDN: only Chart.js, Grid.js, Mermaid allowed (use Chart.js; everything else inline).
- Deliverable copy: save the final HTML source to `kgcs-explorer/artifact/kgcs-explorer.html` and update the Status section of `kgcs-explorer/README.md`.

## 4. Verified graph facts (2026-07-12)

Totals: **6,007,052 nodes**, **37,477,865 relationships**, 16 labels, 17 relationship types. No multi-label nodes (label counts sum exactly to the total).

### Node labels

| Label | Count | Standard |
|---|---:|---|
| Platform | 1,766,927 | CPE |
| VulnerabilityConfigurationNode | 1,189,728 | CVE |
| Reference | 790,103 | CVE |
| VulnerabilityConfiguration | 749,698 | CVE |
| PlatformConfiguration | 641,706 | CPE |
| Score | 502,532 | CVSS |
| Vulnerability | 363,492 | CVE |
| Weakness | 969 | CWE |
| AttackPattern | 615 | CAPEC |
| SubTechnique | 540 | ATT&CK |
| Technique | 378 | ATT&CK |
| DefensiveTechnique | 145 | D3FEND |
| DetectionAnalytic | 102 | CAR |
| EngagementConcept | 45 | ENGAGE |
| Tactic | 39 | ATT&CK |
| DeceptionTechnique | 33 | SHIELD |

### Relationship types (with verified endpoints)

| Type | Count | Direction |
|---|---:|---|
| MATCHES_PLATFORM | 27,903,637 | PlatformConfiguration → Platform |
| MATCHES_CRITERIA | 3,118,007 | VulnerabilityConfigurationNode → PlatformConfiguration |
| AFFECTS | 2,506,204 | Vulnerability → PlatformConfiguration |
| REFERENCES | 1,193,001 | Vulnerability → Reference |
| HAS_NODE | 1,189,728 | VulnerabilityConfiguration → VulnerabilityConfigurationNode |
| HAS_CONFIGURATION | 749,698 | Vulnerability → VulnerabilityConfiguration |
| HAS_SCORE | 502,532 | Vulnerability → Score |
| CAUSED_BY | 307,362 | Vulnerability → Weakness |
| MITIGATED_BY | 3,010 | Technique, SubTechnique → DefensiveTechnique |
| DEMONSTRATED_BY | 1,212 | Weakness → AttackPattern |
| PART_OF | 1,054 | Technique → Tactic |
| DISRUPTS | 593 | EngagementConcept → Technique |
| SUBTECHNIQUE_OF | 540 | SubTechnique → Technique |
| CHILD_OF | 519 | AttackPattern → AttackPattern |
| DETECTED_BY | 278 | Technique, SubTechnique → DetectionAnalytic |
| COUNTERED_BY | 255 | Technique → DeceptionTechnique |
| IMPLEMENTS | 235 | AttackPattern → Technique |

### Known properties

- `Weakness`: `cweId` (e.g. "CWE-79"), `name`, `abstraction` (Base | Class | Compound | …).
- All other labels: **verified 2026-07-12** — the complete property list per label is in **§8** ("Probed properties"). Do NOT assume `id`; every label uses its own source-specific key (`cveId`, `scoreId`, `capecId`, `attackId`, `d3fendId`, `analyticId`, `techniqueId`, `activityId`, …).
- Indexes (verified via `SHOW INDEXES`): uniqueness constraints on every primary id; RANGE on `Vulnerability.published`, `Score.version`, `Tactic.phaseName`. **No full-text indexes** — free-text name search must stay on the small labels (see §5.2).

### Color mapping (standard → hex, used in all prior session visuals — keep consistent)

CPE `#378ADD` · CVE/CVSS `#E24B4A` · CWE `#D85A30` · CAPEC `#D4537E` · ATT&CK `#7F77DD` · D3FEND `#1D9E75` · CAR `#639922` · SHIELD `#888780` · ENGAGE `#EF9F27`

## 5. Sections and query templates

All templates parameterized (`$param`). Every template below was tested in chat via the MCP before embedding (§7.2); the exact final versions live in the `Q` object of `artifact/kgcs-explorer.html`.

### 5.1 Schema explorer (Overview)

**Design principle (agreed 2026-07-12): this is a *schema* explorer, not a graph-instance explorer.** The schema diagram is the map and the primary navigation surface; instance data surfaces only as aggregates contextual to the schema element in focus.

Layout: metric cards across the top; causal-chain schema canvas (inline SVG, layers colored by standard, live counts injected after load) center-left; **selection-driven context panel on the right**:

- No selection → global lens: sankey of edge volumes across the whole chain.
- Click a layer (standard) → distributions for that layer (e.g. Score → CVSS version × severity heatmap; ATT&CK → tactic × defensive-coverage matrix; CWE → abstraction breakdown + top-N).
- Click an edge → how that relationship distributes (e.g. CAUSED_BY → sankey of CVE volume into top weaknesses).

Clicking through from the panel can still jump to Rankings pre-filtered to that standard.

As built, clicking a layer additionally **zooms the schema canvas into that standard** (internal labels as nodes with live counts, intra-standard relationships with counts, external edges listed as text, back button to the full chain) — post-MVP addition, see §8.

> Rendering constraint: artifacts may only load Chart.js, Grid.js, Mermaid from CDN — no Chart.js sankey/matrix plugins. Build heatmaps as CSS grids and sankeys as hand-laid inline SVG (few nodes, deterministic layout); bars stay Chart.js.

Overview count queries:

```cypher
MATCH (n) WITH labels(n) AS ls UNWIND ls AS label RETURN label, count(*) AS nodes ORDER BY nodes DESC
MATCH ()-[r]->() RETURN type(r) AS relType, count(*) AS rels ORDER BY rels DESC
```

Both full-graph counts take a few seconds each — acceptable on load, cached afterwards.

### 5.2 Entity search

ID auto-detection as built covers the full chain: `CVE-\d{4}-\d+`, `CWE-\d+`, `CAPEC-\d+`, `TA\d{4}` (tactic), `T\d{4}(\.\d{3})?` (technique/subtechnique), `D3-*`, `CAR-\d{4}-\d{2}-\d{3}`, `DTE\d{4}` (SHIELD), `EAC\d{4}` (ENGAGE); otherwise name search (CONTAINS restricted to the small labels Weakness → EngagementConcept; Vulnerability resolves by exact id only — no full-text index and no name property, see §4).

Entity card: properties + 1-hop neighbors following chain direction only, with a live count next to every section heading (`· N`, `N+` when capped by a collect limit). Reference template for a CVE (the shipped version returns explicit fields instead of whole nodes — see `Q.cveCard`):

```cypher
MATCH (v:Vulnerability {cveId: $id})
OPTIONAL MATCH (v)-[:HAS_SCORE]->(s:Score)
OPTIONAL MATCH (v)-[:CAUSED_BY]->(w:Weakness)
OPTIONAL MATCH (v)-[:AFFECTS]->(pc:PlatformConfiguration)
RETURN v, collect(DISTINCT s) AS scores, collect(DISTINCT w) AS weaknesses, count(DISTINCT pc) AS affectedConfigs
```

Render CVSS scores grouped by version, one badge per version — never averaged or merged. `askClaude` button generates a short summary from the card data.

### 5.3 Chain traversal

Input: CVE ID. Execute one query per hop (not one giant path query), render step chips with counts, expandable to entity lists. Show explicitly where the chain breaks (e.g. CVE without CWE, CWE without CAPEC).

```cypher
MATCH (v:Vulnerability {cveId: $id})-[:CAUSED_BY]->(w:Weakness) RETURN w.cweId AS cweId, w.name AS name
MATCH (w:Weakness) WHERE w.cweId IN $cweIds MATCH (w)-[:DEMONSTRATED_BY]->(ap:AttackPattern) RETURN DISTINCT ap
MATCH (ap:AttackPattern) WHERE <id filter> MATCH (ap)-[:IMPLEMENTS]->(t:Technique) RETURN DISTINCT t
// ATT&CK step: include SUBTECHNIQUE_OF children of matched techniques
MATCH (t:Technique) WHERE <filter> OPTIONAL MATCH (st:SubTechnique)-[:SUBTECHNIQUE_OF]->(t) ...
// Defensive layers — query Technique AND SubTechnique for MITIGATED_BY / DETECTED_BY; COUNTERED_BY only on Technique; DISRUPTS points INTO Technique
```

### 5.4 Top-N rankings (N adjustable, default 10)

1. Top CWE by CVE count — verified, sanity fixture: CWE-79 → 45,147; CWE-89 → 19,716; CWE-787 → 14,253 (top-10 sum 151,938 of 307,362 CAUSED_BY).
   ```cypher
   MATCH (v:Vulnerability)-[:CAUSED_BY]->(w:Weakness)
   WITH w, count(v) AS n ORDER BY n DESC LIMIT $n
   RETURN w.cweId AS cweId, w.name AS name, w.abstraction AS abstraction, n
   ```
2. Top AttackPattern by Weakness links (DEMONSTRATED_BY, incoming).
3. Top Technique/SubTechnique by mitigations (MITIGATED_BY).
4. Top Technique/SubTechnique by detections (DETECTED_BY).
5. CVSS severity distribution grouped by version and severity band — as built, bands are **version-aware** (CVSS 2.0 has no CRITICAL; `baseSeverity` is empty in 2.0 data so bands derive from `baseScore`; deviation 2 in §8).
6. Top vendors by affected CVEs — **adapted (deviation 1 in §8)**: the full `AFFECTS → MATCHES_PLATFORM` traversal exceeds the transaction timeout; the shipped query extracts the vendor from the CPE string instead (~5 s):
   ```cypher
   MATCH (v:Vulnerability)-[:AFFECTS]->(pc:PlatformConfiguration)
   WITH split(pc.criteria, ':')[3] AS vendor, v
   WITH vendor, count(DISTINCT v) AS n ORDER BY n DESC LIMIT $n
   RETURN vendor, n
   ```
7. Tactics by technique count (PART_OF).
8. Defensive coverage gaps: techniques with no MITIGATED_BY and no DETECTED_BY.

Render as horizontal Chart.js bars colored by standard (see §4 colors), `barThickness` ~16–18, custom HTML legend, `toLocaleString('ca-ES')` for numbers. Theming as built: CSS variables switched via `data-theme` on `<html>`, driven by a header light/dark switch (initialized from `prefers-color-scheme`, persisted); charts re-render on theme change. Ranking 8 (coverage gaps) renders as a table with a summary count instead of bars.

## 6. UI notes

- One page, four tab pills; sections toggled by JS after load (tabs are fine in artifacts — no streaming constraint applies there).
- UI language: Catalan. Code/comments: English.
- Keep RETURN clauses lean — the MCP truncates large outputs. Prefer counts + top-N over full lists; paginate entity neighbor lists.
- Escape user input only into `params`, never into the query string.

## 7. Verification checklist — executed in order, 2026-07-12

1. ✅ Probed property keys for every label in §4; results recorded in §8. No build-metadata node found (§2b).
2. ✅ Ran every query template in chat; fixture confirmed (CWE-79 → 45,147; top-3 CWE match §5.4.1). §5.4.6 timed out and was adapted (deviation 1 in §8); everything else within seconds.
3. ✅ Minimal probe artifact (`kgcs-probe`): one `callMcpTool` round-trip confirmed tool name and parse shape (§3) — user validated the on-screen result before the full build.
4. ✅ Full artifact built and tested by the user across all four sections and both themes; MVP acceptance criteria met (search: CVE-2021-44228 / CWE-79 / T1059; chain reaches the defensive layers with thinning indicator; 8/8 rankings; dark mode). Chain guardrail audited: every query in the `Q` object follows chain order, no CVE→Technique shortcut exists.
5. ✅ HTML source saved to `kgcs-explorer/artifact/kgcs-explorer.html`; README Status updated to "MVP v1 shipped".

## 8. Implementation log — MVP built 2026-07-12

Checklist §7 executed in order; all five MVP acceptance criteria verified against the live graph (fixture CWE-79 → 45,147 confirmed; CVE-2021-44228 chain reaches 47 D3FEND / 11 CAR / 6 SHIELD / 10 ENGAGE). Probe results (§7.1): no build-metadata node exists → static version badge, as planned.

### Probed properties (now verified, no longer *probe*)

- `Vulnerability`: `cveId`, `published`, `lastModified`, `source` (no description property).
- `Score`: `scoreId`, `cveId`, `version` ("2.0" | "3.0" | "3.1" | "4.0"), `baseScore`, `baseSeverity` (empty string for 2.0), `vectorString`.
- `Platform`: `cpeUri`, `cpeNameId`, `vendor`, `product`, `part`, `version`, `deprecated`, `lastModified`.
- `PlatformConfiguration`: `matchCriteriaId`, `criteria` (CPE 2.3 string), `configStatus`, version-range fields.
- `AttackPattern`: `capecId`, `name`, `status`. `Technique`/`SubTechnique`: `attackId`, `name`, `domains`, `description`. `Tactic`: `attackId`, `name`, `phaseName`, `domains` (tactics are duplicated across enterprise/mobile/ics domains with distinct TA ids).
- `DefensiveTechnique`: `d3fendId`, `name`, `fragment`. `DetectionAnalytic`: `analyticId`, `title`, `platform`, `description`. `DeceptionTechnique`: `techniqueId`, `name`, `description`. `EngagementConcept`: `activityId`, `name`, `description`.
- Indexes: uniqueness constraints on every primary id; RANGE on `Vulnerability.published`, `Score.version`, `Tactic.phaseName`. **No full-text indexes** → name search restricted to small labels (CWE→ENGAGE), CVE lookup by exact id only.

### Deviations from the original templates

1. **§5.4.6 Top vendors**: the full `AFFECTS → MATCHES_PLATFORM` traversal exceeds the Neo4j transaction timeout. Adapted: vendor is extracted client-agnostically in Cypher via `split(pc.criteria, ':')[3]` on `PlatformConfiguration` (CPE 2.3 field position), aggregating `count(DISTINCT v)` over AFFECTS only (~5 s). Validated top-3: microsoft 14,371 · google 14,285 · linux 14,140.
2. **CVSS severity bands**: computed bands are version-aware — CVSS 2.0 has no CRITICAL band (HIGH ≥ 7.0); 3.x/4.0 use CRITICAL ≥ 9.0. `baseSeverity` is empty in v2.0 data, so bands are derived from `baseScore`.
3. **Artifact response shape**: `callMcpTool` returns no `structuredContent` for this MCP; parse is `JSON.parse(r.content[0].text)`. Tool name inside the artifact is identical to the chat-side name (`mcp__kgcs-neo4j__read_neo4j_cypher`).

### Post-MVP UX additions (user-requested, same session)

- Counts next to every section heading in entity cards ("`· N`", "`N+`" when capped by collect limits).
- Clicking a standard in the schema canvas zooms into that layer: internal labels as nodes with live counts and internal relationships (`MATCHES_PLATFORM`, `HAS_CONFIGURATION`/`HAS_NODE`/`REFERENCES`, `CHILD_OF` self-loop, `SUBTECHNIQUE_OF`/`PART_OF`), external edges listed below; "← Cadena completa" returns to the full chain.
- Light/dark switch in the header (initialized from system preference, persisted in `localStorage`, charts re-render on toggle).
