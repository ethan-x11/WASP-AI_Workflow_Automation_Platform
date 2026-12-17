# ADR-017: Two-Tier RAG Document Parsing & Native Per-Store Hybrid RRF Retrieval

- **Status**: Accepted
- **Date**: 2026-12-14
- **Extends**: SDD `ADR-005` (`REQ-017`)
- **Reference**: [WASP - Development Guide.md](../WASP%20-%20Development%20Guide.md) (§2, Wave 2.3)

## Context

Bundling PyTorch/OCR document parsers directly into `retrieval-service` bloats the core image to ~3 GB and slows deploys, while naïve post-filtered vector search violates SDD `ADR-005`.

## Decision

Put document extraction behind a `DocumentParser` port in `retrieval-service`:
1. Lean pure-Python default (`pypdf`, `python-docx`, `markdown-it-py`, HTML, CSV/JSON) keeping `retrieval-service` `<300 MB`.
2. Optional `docling-worker` container (`rag-ocr` compose profile) for complex PDF tables and OCR.

Implement hybrid dense+sparse/BM25 retrieval natively per vector store with Reciprocal Rank Fusion (RRF) and mandatory index-level `SecurityContext` pre-filtering:
- **`pgvector` (`0.8.0+`)**: RLS on `tenant_id` + GIN `allowed_groups && $groups` + `SET LOCAL hnsw.iterative_scan = strict_order` + Postgres `tsvector` GIN RRF.
- **`Qdrant`**: Strict Mode payload indexes (`tenant_id` tenant index + `allowed_groups` keyword index; fail-closed `ACL_INDEX_MISSING`) + dense/sparse RRF.
- **`Pinecone`**: physical `namespace = tenant_id` + sparse-dense vectors + group-compressed `$in` (`<=10,000` ceiling).
- **`Weaviate`**: native multi-tenancy shards + `hybrid` BM25/vector with `acorn`/`pathseer` pre-filtering.

## Consequences

- Lean default images and zero unauthorized document leakage by construction across all 4 vector adapters.
