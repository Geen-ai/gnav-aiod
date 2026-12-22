# G-NAV modules for the AI-on-Demand Platform

Public documentation of the open modules that **Geen.ai S.r.l.** builds for the
AI-on-Demand (AIoD) Platform within the project **G-NAV**
(DeployAI Open Call 1, Stage 2).

G-NAV is a health and social navigation engine: it tells a person, or the operator who
receives them, which service handles a need, how to get there and which documents to bring,
and it shows the sources behind the answer. It does not diagnose. The navigation engine
runs as a service on Geen's EU infrastructure. The modules below are the open building
blocks that others can reuse on their own documents.

| Module | What it does | Version | Licence |
| --- | --- | --- | --- |
| [gnav-corpus-ner](docs/gnav-corpus-ner.md) | Extracts health entities from institutional documents, each with its position in the text and its source | 0.2.1 | Apache-2.0 |
| [gnav-kg-builder](docs/gnav-kg-builder.md) | Turns those extractions into knowledge-graph fragments where every node and relation names its source | 0.2.1 | Apache-2.0 |
| [gnav-kg-memory](docs/gnav-kg-memory.md) | Knowledge-graph memory with sources for agents built with the AI-Builder LLM-Connector (MCP tool node) | 0.1.1 | Apache-2.0 |

A fourth module, **gnav-navigator**, an adapter to the Geen navigation service, follows in
January 2027.

## How the modules fit together

```
documents ──► gnav-corpus-ner ──► gnav-kg-builder ──► graph (Neo4j, or dry run)
                    │                                        │
         optional EU-hosted LLM                     gnav-kg-memory ◄──► LLM-Connector
     (AIoD European Model Hub)                      (agent memory with sources)
```

1. **gnav-corpus-ner** reads a document and returns the entities it mentions (symptoms,
   conditions, specialties, services, needs, alarm signs), each with its span in the text,
   a confidence value and its provenance.
2. **gnav-kg-builder** turns that extraction into a graph fragment. Every node and every
   relation carries the document, the source URL, the position in the text, the method and
   the date. It writes to a database only when the operator enables it.
3. **gnav-kg-memory** gives an agent a memory in which every fact has a source, and from
   which everything a source contributed can be removed.

In the AI-Builder Design Studio, the output port of gnav-corpus-ner connects directly to
the input port of gnav-kg-builder.

## Where the modules run

All three are containers in the **AI-Builder / Eclipse Graphene format**: a gRPC service on
port 8061 (gnav-kg-memory: the AI-Builder MCP tunnel on 8061), CPU-only, run as a non-root
user. gnav-corpus-ner and gnav-kg-builder also serve a small web page and a health check on
port 8062. Every image is signed with cosign and comes with a CycloneDX SBOM.

| | Status (22 December 2026) |
| --- | --- |
| AI-Builder | Versions 0.2.1, 0.2.1 and 0.1.1 onboarded on 11 December 2026 and published in the public AI-Builder catalogue on 17 December 2026. |
| AI-Runner | gnav-corpus-ner and gnav-kg-builder have been deployed on AI-Runner for tests and demos since 16 November 2026, with a request limit on public demos. Since 21 December 2026 the chained gnav-corpus-ner → gnav-kg-builder pipeline and a gnav-kg-memory demo also run there. |
| AIoD Metadata Catalogue | Public since 15 December 2026: [gnav-corpus-ner](https://catalogue.aiodp.eu/api-metadata/v3/services/srvc_jERJ2Lc1pEhhxU7wrV6tei5A), [gnav-kg-builder](https://catalogue.aiodp.eu/api-metadata/v3/services/srvc_hQ9gunUUJ24lVQDqV6282NxD), [gnav-kg-memory](https://catalogue.aiodp.eu/api-metadata/v3/services/srvc_iIkWcRVt2hZM0zvonpglLIAe). |
| AIoD Business Navigator | [Geen.ai S.r.l.](https://business-navigator.aiodp.ai/explore/org/geenai-srl) listed since 14 December 2026. |
| AIoD Marketplace | G-NAV listing being imported; the link will be added here. |
| Source code | Published under Apache-2.0 by the end of Stage 2 (January 2027). Until then the images are distributed from a private registry and this repository documents their interfaces and use. |

To try a module on your own machine, see the [quickstart](docs/quickstart.md). An open
Italian lexicon for gnav-corpus-ner, built from Wikidata (CC0), is in [`rules.open/`](rules.open/).

## Data protection by design

- **EU-hosted models only.** The only module that can call a language model,
  gnav-corpus-ner, calls by default only the AIoD European Model Hub (hosted in the EU).
  Any other endpoint must be allowed explicitly by the operator.
- **Personal identifiers masked** before any text leaves the module.
- **Knowledge, not people.** The modules are meant for institutional documents (care
  pathways, guidelines, regional acts). gnav-kg-memory stores knowledge from sources, never
  data about people.
- **Logs hold counts and timings**, never document text.
- **No writes by default.** Database writes are an explicit opt-in, separated by owner.

## Synthetic examples only

All examples in this documentation use synthetic texts written by Geen.ai. They are not
clinical advice and contain no data about real people.

## Licence of this documentation

This documentation is licensed under the [Creative Commons Attribution 4.0 International
licence (CC BY 4.0)](LICENSE). The modules it describes, and the lexicon in `rules.open/`,
are licensed under Apache-2.0.

## Contact

Geen.ai S.r.l., Milan, Italy, [geenapp.it](https://www.geenapp.it). For questions on the
modules, open an issue in this repository.

This work is funded by the DeployAI project (European Union, Digital Europe Programme)
through its Open Call 1.
