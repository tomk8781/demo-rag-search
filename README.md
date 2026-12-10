# demo-rag-search — Hybrid RAG retrieval, built to scale flat

A dependency-free hybrid retrieval stack (keyword + dense fusion) that I built and
stress-tested as part of a larger self-improving memory system. This repo is the
**proof-of-capability**: real architecture, real benchmarks, no frameworks.

## What it does

Given a corpus of facts/documents, answer queries three ways — and pick the right
path per query shape:

| Path | Mechanism | Measured (see BENCHMARKS.txt) | Scales to |
|---|---|---|---|
| `--fast` | SQLite FTS5 + BM25 → rescored (recency/importance/relevance) | ~175 ms end-to-end | **500k facts → 0.19 s (flat)** |
| line-scan | weighted ranking in node | ~170 ms at 108 facts | degrades O(n) past ~10k |
| fused semantic | keyword + dense embeddings, RRF fusion (k=60) | ~450 ms warm | bounded by embedding latency |

Key engineering decisions (all live-verified, not theoretical):

1. **FTS5 as the structural speedup.** BM25 inverted index via SQLite; the index
   rebuilds *incrementally* (append-only, O(new)) and self-heals when the source
   corpus changes. At 500k facts a query is 0.19 s including node startup — the
   line-scan path that is competitive at 108 facts degrades linearly.
2. **Embedding cache.** Query-text embeddings cached in SQLite keyed by
   `sha256(model + text)`, so a model switch invalidates automatically. Cold
   semantic query 0.84 s → warm 0.17 s (5×). Known texts work offline.
3. **RRF fusion** of keyword and dense ranks (k=60) for the default path.
4. **Add-only data floor.** Fact contents are never overwritten, only
   strengthened/condensed — evidence (including failures) is preserved as data.

## Why this matters for your project

- **It runs locally, on your hardware.** No data leaves the machine — clean
  GDPR posture for internal knowledge search over docs/wikis/onboarding material.
- **It scales flat.** The indexing pattern is the same one behind every search
  engine worth its name; the difference is it's tuned and measured here, not
  claimed.
- **The system around it learns.** Retrieval quality has an Ebbinghaus-style
  memory per search engine; failed lookups become test genes that the system
  breeds against ("SYSTEMOGENESE"). That loop is the actual moat — not the search.

## Benchmarks (measured, reproducible)

See `BENCHMARKS.txt` in this repo — generated on the dev machine, not edited by hand.

## Scope & honesty

Every capability claim here has a live gate behind it in the parent system
(evidence log with PASS *and* FAIL rows; FAILs are preserved as breeding
material). If you want the numbers for *your* corpus, that's the first milestone
of any engagement: **measure, then promise.**

## Update 2026-12-10

**Was jetzt live ist:**
- Multi-Tenant-Konzept (`tenant` organ): Isolation per Design, jeder Mandant eigene MEMORY_DIR
- Cross-Lingual Ingestion: DE-Wiki komplett (1.85M Artikel), EN-Wiki-Artikel werden extrahiert
- Beweis-Dashboard: `proof` (CLI) + `proof-html` (GitHub Pages ready, siehe index.html)
- Speed-Layer: FTS5+BM25 (268ms, skaliert flach), Embedding-Cache (5x schneller)

**Was als nächstes folgt:**
- L14 Cross-lingual DE-EN Beweis (die richtigen EN-Artikel werden gerade extrahiert)
- Volle EN-Wiki-Ingestion (26GB, im Hintergrund)
- StackOverflow-Ingestion (19GB) als nächster Korpus
