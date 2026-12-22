# gnav-corpus-ner

**Version 0.2.1 · Apache-2.0 · AI-Builder container · CPU-only**

gnav-corpus-ner extracts health entities from institutional documents: care pathways,
clinical guidelines, fee schedules, regional acts. For every entity it returns what it is,
where it is in the text and where it comes from. It is the first step of a
document-to-knowledge-graph pipeline. It does not diagnose and it decides nothing.

## Intended use

- Comparing care pathways for the same condition across hospitals or regions, with each
  element linked to the sentence it comes from.
- Feeding a knowledge graph (with [gnav-kg-builder](gnav-kg-builder.md)) from official
  documents.
- Use it on **institutional or synthetic texts only**, never on texts with personal or
  health data about people.

## What it returns

For each document:

- **entities**, each with:
  - its kind: symptom, condition, specialty, subspecialty, service, setting, need, alarm sign, prerequisite or population;
  - the surface form and a normalised form;
  - its position in the text (start and end offset);
  - the section where it appears;
  - a confidence value;
  - optional attributes;
- the **document kind** (care pathway, guideline, organisational act, fee schedule, administrative, other);
- the **provenance**: document id, source URL, extractor and version, method, model (if any), time of extraction;
- a **status text** that says how the extraction was made (for example "lexicon only" when no model is configured).

## How it works, in short

- A **lexicon** finds known terms with their exact position. It works offline. The image
  ships with a small example lexicon; operators can load their own, or the open lexicon
  below.
- An optional **language-model pass** through an EU-hosted, OpenAI-compatible endpoint (in
  AIoD, the European Model Hub) proposes more entities. Every proposed entity is checked
  against the text. One that cannot be found there is marked as not aligned, with no
  position. The model never adds anything silently.
- Without a model the module still works, with the lexicon only, and says so.

## Open lexicon

[`rules.open/`](../rules.open/) holds an Italian lexicon of about 3,000 terms (specialties,
symptoms and conditions) built only from openly licensed data, Wikidata (CC0). To use it,
mount the folder and set `GNAV_RULES_DIR` to it:

```sh
docker run --rm -d -p 8061:8061 -p 8062:8062 \
  -v "$PWD/rules.open":/lexicon:ro -e GNAV_RULES_DIR=/lexicon \
  ghcr.io/geen-ai/gnav-corpus-ner@sha256:ea8a58afafebd5bf5f0941ff7d9374b6f7732e62b6135c567f2cd080fa511451
```

`/health` then reports `"lexicon_terms":"3048"`. [`rules.open/SOURCES.md`](../rules.open/SOURCES.md)
explains how the terms were selected and records the licence check of every source
considered. The open lexicon has no services, settings or needs yet, and some symptoms are
typed as conditions (for example *dolore toracico*), as they are in the source.

## Interface (gRPC, port 8061)

| Method | Input → output | Use |
| --- | --- | --- |
| `extract` | `Document` → `Extraction` | Entities of one document (text, title, source URL, jurisdiction, language) |
| `extractNext` | `Empty` → `Extraction` | **Pipeline start** in the Design Studio: extracts the next document of the configured folder. Each `.txt` file needs a sibling `.json` with its source URL. Answers `NOT_FOUND` when no document is left |
| `health` | `Empty` → `HealthStatus` | Version, number of lexicon terms, model configuration |

The full message definitions are in the `model.proto` file onboarded on AI-Builder. A web
page with a form and a health check are served on port 8062.

## Hello world on AI-Runner

1. Log in to AI-Builder and open **gnav-corpus-ner** in the catalogue.
2. Open its deployment on AI-Runner and click its web page.
3. Paste `Accesso al pronto soccorso per dolore toracico.` and run the extraction.
4. You get two entities, **pronto soccorso** (service) and **dolore toracico** (symptom),
   each with its position in the text and its provenance.

## Configuration

| Variable | Purpose |
| --- | --- |
| `LLM_BASE_URL`, `LLM_MODEL` | OpenAI-compatible endpoint and model. For AIoD: `https://genai.aiodp.ai/v2`. Empty = lexicon only |
| `LLM_AUTH`, `LLM_API_KEY` | Authentication (a key from the AIoD Model Hub). Same names as the AI-Builder LLM nodes |
| `LLM_ALLOWED_HOSTS` | Extra endpoints allowed besides the AIoD gateway. Listing a host declares that it runs in the EU |
| `RATE_LIMIT_PER_MINUTE`, `RATE_LIMIT_PER_DAY` | Request limit for public demos. Over the limit the module answers `RESOURCE_EXHAUSTED` (gRPC) or `429` (HTTP) |
| `GNAV_DOCS_DIR`, `GNAV_DOCS_LANGUAGE` | Folder and language of the documents read by `extractNext` |

Indicative resources: 1 vCPU, 256 MB.

## Data protection

- The model is called only on allowed hosts: by default the AIoD gateway, hosted in the EU.
  A host that is not allowed gets no call, and the module says why.
- Before any text goes to the model, e-mail addresses, phone numbers, Italian tax codes,
  IBANs, health card numbers and long digit sequences are replaced by placeholders.
  Positions are still computed on the original text. Names are not recognised, which is one
  more reason to use the module on institutional texts only.
- Documents are not stored. Logs hold counts and timings only.

## Limitations

- The example lexicon is small and in Italian; the open lexicon is larger but covers only
  specialties, symptoms and conditions. Coverage depends on the lexicon you load and on the
  model you use.
- Entities proposed by the model have lower confidence than lexicon matches, and need human
  review.
- One document per call.

## Licence

Apache-2.0. The source code is published by the end of Stage 2 (January 2027).
