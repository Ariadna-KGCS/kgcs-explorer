# Contributing to kgcs-explorer

Thanks for looking at KGCS. This repo is in **private preview** (launched
2026-07-27) — expect things to move.

## What this repo actually is

`kgcs-explorer` is a **single self-contained HTML artifact**
(`artifact/kgcs-explorer.html`), not a conventional app with a build pipeline. It
queries a live Neo4j instance through the local `kgcs-neo4j` MCP server (read-only)
every time it's opened — no server of its own, no credentials in code, no write
path to the graph. Read [`README.md`](README.md) first for how it connects, then
[`IMPLEMENTATION.md`](IMPLEMENTATION.md) if you're changing or rebuilding it — it's
the self-contained implementation guide (verified graph facts, query templates, the
artifact API contract, and the acceptance checklist the MVP was built against).

## Before anything else

- **The causal chain is non-negotiable.** All Cypher is parameterized and
  template-based; the traversal order `CPE → CVE/CVSS → CWE → CAPEC → ATT&CK →
  {D3FEND, CAR, SHIELD, ENGAGE}` is preserved with no shortcut edges. This applies to
  every query template added to the artifact, not just the existing ones.
- **Instance data is always consumed as aggregates**, never as raw node dumps — see
  `README.md`'s Features section for what that means for the context panel.

## Reporting a bug or friction point

Open a GitHub issue. Include: what you clicked/searched, what you expected vs. what
happened, and — if it's a query/data issue — the entity ID involved (e.g.
`CVE-2021-44228`, `CWE-79`, `T1059`) so it's reproducible against the reference graph.

## Proposing a change

1. Open an issue first — changes here usually touch either a query template or the
   schema-first navigation model, both worth discussing before writing code.
2. Read `IMPLEMENTATION.md` §7-8 (acceptance checklist and known deviations) before
   changing behavior that checklist already covers.
3. Verify against a loaded KGCS graph (see [`kgcs-server`'s quickstart](https://github.com/Ariadna-KGCS/kgcs-server/blob/main/docs/mcp/quickstart.md) if you don't have one yet) — this artifact can't be meaningfully tested without a live graph behind it.
4. Update `FUTURE-FEATURES.md` if your change closes or supersedes a tracked item.

## What this repo is not (yet)

- Not a build pipeline — there's no bundler/framework here, deliberately. Keep
  changes to the single-file artifact unless you're proposing a structural change
  (open an issue for that first).
- Not connected to a shared/hosted graph — every private-preview user runs their own
  local Neo4j; there's no shared instance to file data issues against.

## Windows note

If you're on Windows and this repo lives on a mounted/network drive, you may see
every tracked file listed as `modified` after a plain `git status`, with
`old mode 100644` / `new mode 100755` diffs and no content change. That mount
reports all files as executable regardless of content; Git faithfully tracks it
if `core.filemode` is on. Fix once per clone:

```bash
git config core.filemode false
```

## License

Apache 2.0 ([`LICENSE`](LICENSE)). By contributing, you agree your contribution is
licensed under the same terms.
