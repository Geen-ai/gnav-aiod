# Quickstart: run gnav-corpus-ner and gnav-kg-builder on your machine

This takes about 15 minutes. You need Docker and `curl`. The example uses a synthetic text
written by Geen.ai: it contains no data about real people and is not clinical advice.

> **Access to the images.** Until the source code is published, the images are distributed
> from a private registry. Beta testers receive read access with their invitation; log in
> once with `docker login ghcr.io` using the credentials you received.
>
> **Architecture.** The images are built for `linux/amd64`. On Apple silicon or other ARM
> machines, add `--platform linux/amd64` to each `docker run` (Docker emulates the
> architecture; the modules are light, so this works).

## 1. Start gnav-corpus-ner

Use the digest, so that you run exactly the signed image:

```sh
docker run --rm -d --name gnav-corpus-ner -p 8061:8061 -p 8062:8062 \
  ghcr.io/geen-ai/gnav-corpus-ner@sha256:ea8a58afafebd5bf5f0941ff7d9374b6f7732e62b6135c567f2cd080fa511451
curl -s localhost:8062/health
```

Expected:

```json
{"status":"ok","version":"0.2.1","lexicon_terms":"77","llm":"not configured (LLM_BASE_URL not set: lexicon-only extraction)","rate_limit":"none","max_text_chars":2000000}
```

With no language model configured, the module uses only its example lexicon. That is
enough for this quickstart.

## 2. Extract entities from a sample document

Save this as `sample.json`:

```json
{
  "doc_id": "demo:01-chest-pain-pathway",
  "title": "01-chest-pain-pathway (synthetic sample)",
  "source_url": "https://example.org/gnav-synthetic/01-chest-pain-pathway.txt",
  "jurisdiction": "IT",
  "language": "it",
  "text": "Percorso di esempio (testo sintetico, nessun dato reale). In caso di dolore toracico la persona accede al pronto soccorso; in caso di sospetto scompenso cardiaco è prevista la presa in carico da parte della cardiologia con impegnativa del medico di medicina generale."
}
```

The `example.org` address is a placeholder, not an institutional source.

```sh
curl -s -X POST localhost:8062/extract -H 'content-type: application/json' \
  --data-binary @sample.json > extraction.json
```

Expected: 7 entities, each with its position in the text and the provenance of the
document (`extractor: "gnav-corpus-ner@0.2.1"`, `method: "lexicon"`).

| Kind | Text | Span |
| --- | --- | --- |
| symptom | dolore toracico | 69–84 |
| service | pronto soccorso | 106–121 |
| condition | scompenso cardiaco | 143–161 |
| need | presa in carico | 176–191 |
| specialty | cardiologia | 207–218 |
| prerequisite | impegnativa | 223–234 |
| specialty | medico di medicina generale | 239–266 |

The web page at http://localhost:8062 does the same through a form.

## 3. Build a graph fragment with gnav-kg-builder

```sh
docker run --rm -d --name gnav-kg-builder -p 9061:8061 -p 9062:8062 \
  ghcr.io/geen-ai/gnav-kg-builder@sha256:73ac3662756724f60d87f060b14beb41cb8aaf3330c0dc54cc2957ceeef8c4d9
curl -s localhost:9062/health
curl -s -X POST localhost:9062/build -H 'content-type: application/json' \
  --data-binary @extraction.json > fragment.json
```

Expected health: `{"status":"ok","version":"0.2.1","mapping_kinds":"10","write":"dry_run","rate_limit":"none"}`

Expected fragment:
- 8 nodes: one Document and seven concepts;
- 30 relations: `CO_OCCURS_WITH`, `MENTIONED_IN` and `SUGGESTS_SPECIALTY`;
- every node and relation carries `source_doc_id`, `source_url`, the extractor, the method and the position in the text;
- `"write_status": "dry_run"`: nothing is written to a database;
- `cypher_preview` shows the statements that would be run if writing were enabled.

Run the same request twice: you get the same node ids. The builder is deterministic.

## 4. Stop

```sh
docker stop gnav-corpus-ner gnav-kg-builder
```

## Verify the signature (optional)

```sh
cosign verify ghcr.io/geen-ai/gnav-corpus-ner@sha256:ea8a58afafebd5bf5f0941ff7d9374b6f7732e62b6135c567f2cd080fa511451 \
  --certificate-identity 'https://github.com/Geen-ai/geen-engine/.github/workflows/gnav-supply-chain.yml@refs/heads/staging' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## gnav-kg-memory

gnav-kg-memory is an MCP tool node. It is used from an agent, such as the AI-Builder
LLM-Connector, not with `curl`. See [gnav-kg-memory](gnav-kg-memory.md). A demo with the
LLM-Connector runs on AI-Runner.

## Something did not work?

Open an issue in this repository with the command you ran and the output. Do not paste
documents that contain personal data.
