# Changelog

Versions are the container image versions. AI-Builder shows its own revision numbers, which
differ from these.

## 22 December 2026

- gnav-corpus-ner: open lexicon in [`rules.open/`](rules.open/), about 3,000 Italian terms
  (specialties, symptoms, conditions) from Wikidata (CC0), with the licence check of every
  source considered. It works with image 0.2.1 by mounting the folder; image versions after
  0.2.1 include it.

## 15 December 2026

- Documentation: versions 0.2.1 / 0.2.1 / 0.1.1, quickstart, security policy, contributing
  guide.

## gnav-corpus-ner 0.2.1 · gnav-kg-builder 0.2.1 · gnav-kg-memory 0.1.1 (11 December 2026)

- gnav-corpus-ner:
  - configurable limit on the size of a document (`MAX_TEXT_CHARS`), shown on `/health`;
  - longer inputs are refused (gRPC `INVALID_ARGUMENT`, HTTP 413);
  - faster lexicon matching.
- gnav-kg-builder:
  - the pipeline input carries the document title, language and jurisdiction (upgrade
    gnav-corpus-ner and gnav-kg-builder together);
  - `KG_PIPELINE_TENANT` binds the pipeline input to one owner;
  - the first database write creates uniqueness constraints on owner and id.
- gnav-kg-memory: on Neo4j, one provenance record per source document. Storing the same
  document again updates its record instead of adding a second one.
- All three modules:
  - proto files with comments outside the service block, for the AI-Builder onboarding parser;
  - images signed before they are tagged.

## gnav-corpus-ner 0.2.0 · gnav-kg-builder 0.2.0 · gnav-kg-memory 0.1.0 (8 December 2026)

- Request limit for public demos (`RATE_LIMIT_PER_MINUTE`, `RATE_LIMIT_PER_DAY`).
- gnav-corpus-ner → gnav-kg-builder pipeline in the AI-Builder Design Studio (`extractNext` →
  `buildFromNer`).
- First release of gnav-kg-memory, an MCP tool node for the AI-Builder LLM-Connector.
- Signed images with CycloneDX SBOM attestations.
