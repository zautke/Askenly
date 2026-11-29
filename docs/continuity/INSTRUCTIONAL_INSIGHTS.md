# Instructional Insights

## 2026-11-29 — Separate index inventory from live retrieval

Record the DocMunch index name, source directory, file count, and embedding count as provenance. Treat successful live retrieval and launcher health as separate acceptance evidence; do not infer either from an index inventory. Keep planning publication distinct from SDK conformance, app behavior, and physical-device proof.

### 2026-11-29 evidence

The semantic query `--proof` run passed with 47/47 embedded, zero stale, and the expected transcript ranked first in both unfiltered and scoped retrieval. The connector's bare exit code was 0 but its provider environment was required; retain the query result as retrieval proof and do not promote the connector exit into a launcher-health claim.
