# gnav-kg-builder

**Version 0.2.0 · Apache-2.0 · AI-Builder container · CPU-only · no language model**

gnav-kg-builder turns the entities extracted by [gnav-corpus-ner](gnav-corpus-ner.md)
into **knowledge-graph fragments**. Every node and every relation carries its source. It is
deterministic: the same input always gives the same fragment, so a revised document can be
processed again without creating duplicates.

## Intended use

- Building a graph of care pathways, services and specialties from official documents,
  where a click on any link leads back to the sentence that supports it.
- Running the second step of an AI-Builder pipeline after gnav-corpus-ner.
- The input is extractions from institutional documents. It contains no personal data.

## What it returns

For each extraction, a **graph fragment** with:

- **nodes**: the document, and the concepts it mentions (symptoms, conditions,
  specialties, services, needs, …), with their properties;
- **relations** between the concepts and the document, and between related concepts;
- **provenance on every node and relation**: document id, source URL, position in the
  text, extraction method, model (if any), date, confidence;
- the **database statements** the module would run, always shown for review;
- a **write status** that says what happened: dry run, written, skipped (with the reason)
  or error.

## Interface (gRPC, port 8061)

| Method | Input → output | Use |
| --- | --- | --- |
| `buildFromNer` | `Extraction` → `GraphFragment` | **Pipeline input**: the message is identical to the output of gnav-corpus-ner, so the two ports connect directly in the Design Studio |
| `build` | `KgExtraction` → `GraphFragment` | The same build, with optional codes (e.g. ICD-10), document metadata and options (owner, write mode, confidence threshold) |
| `health` | `Empty` → `HealthStatus` | Version and write mode |

The full message definitions are in the `model.proto` file onboarded on AI-Builder. A web
page with a form and a health check are served on port 8062.

## Writing to a database is opt-in

By default the module **writes nowhere** (dry run): it returns the fragment and the
statements. To write to Neo4j, the operator must:

- set `KG_WRITE=neo4j` and the database connection;
- give each request an owner (tenant), so that the data of different owners stay separate;
- for writes over HTTP, configure a write token.

An unreachable database does not fail the call: the fragment and the statements are
still returned, and the write status says why nothing was written. For a public demo,
leave writing off.

## Configuration

| Variable | Purpose |
| --- | --- |
| `KG_WRITE` | `neo4j` to enable writes; unset = dry run |
| `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`, `NEO4J_DATABASE` | Database connection (credentials are never logged) |
| `KG_WRITE_TOKEN` | Shared secret required to write over HTTP |
| `RATE_LIMIT_PER_MINUTE`, `RATE_LIMIT_PER_DAY` | Request limit for public demos |

Indicative resources: 1 vCPU, 256 MB.

## Hello world on AI-Runner

1. In the Design Studio, add **gnav-corpus-ner** and **gnav-kg-builder** and connect the
   output of the first to the input of the second.
2. Deploy the pipeline on AI-Runner.
3. Run it on the synthetic sample documents. For each document you get the extracted
   concepts and a graph fragment in which every node and relation names its source.

## Limitations

- Concepts are matched by their normalised form or code. Synonyms meet on the same node
  only if the extraction already normalised them, or if they carry the same code.
- Relations between concepts in the same section are a structural signal, not a semantic
  one.
- One document per call. No batching, no queue.

## Licence

Apache-2.0. The source code is published by the end of Stage 2 (January 2027).
