# Open lexicon for gnav-corpus-ner: sources and licences

`lexicon/corpus-ner.json` is an Italian lexicon for [gnav-corpus-ner](../docs/gnav-corpus-ner.md)
built only from sources whose licence allows redistribution under Apache-2.0. It holds
2,076 concepts and 3,048 terms: 105 specialties, 211 symptoms and 1,760 conditions.
`BUILD.json` records the build date, the exact queries and the counts, including how many
candidate terms each selection rule left out.

Every entry carries `source` and `source_id` (the Wikidata item), so the entries of one
source can be traced or removed. Entries carry no specialty, urgency or routing attributes:
those belong to the adopter's own rules. The lexicon finds terms in a text; it does not
decide anything about them.

## Use

The lexicon is a rules folder: mount it and point `GNAV_RULES_DIR` at it. This works with
the published image 0.2.1.

```sh
docker run --rm -d --name gnav-corpus-ner -p 8061:8061 -p 8062:8062 \
  -v "$PWD/rules.open":/lexicon:ro -e GNAV_RULES_DIR=/lexicon \
  ghcr.io/geen-ai/gnav-corpus-ner@sha256:ea8a58afafebd5bf5f0941ff7d9374b6f7732e62b6135c567f2cd080fa511451
curl -s localhost:8062/health      # "lexicon_terms":"3048"
```

Image versions after 0.2.1 also include the folder at
`/app/packages/gnav-corpus-ner/rules.open`, so `-e GNAV_RULES_DIR=/app/packages/gnav-corpus-ner/rules.open`
is enough there. The default lexicon stays the small example one. To combine the open
lexicon with your own terms, merge the `entries` arrays into one
`lexicon/corpus-ner.json`; when two entries share a term, the first one wins.

## How it is built

The terms come from three queries to the Wikidata SPARQL endpoint, all in `BUILD.json`:

- **symptoms**: items that are instances of *symptom* (Q169872) or *clinical sign* (Q1441305);
- **conditions**: items that have an ICD-10 code (P494). The code is used only to select
  the item and is not copied;
- **specialties**: items that are instances of *medical specialty* (Q930752).

Only items with an article on the Italian Wikipedia are kept, as a coarse quality filter.
From each item the builder takes the Italian label and the Italian aliases of more than
one word, then applies the selection rules: minimum length, no short acronyms, no digits
except type, grade or stage numbers, no labels identical to the English one, and a reviewed list
of excluded terms that are too generic or misleading in Italian (for example
*medicina generale*, which in Italy means general practice). A concept listed under more
than one kind keeps one, in the order specialty, symptom, condition, and each term is used
once.

The builder is part of the gnav-corpus-ner source code, which is published under
Apache-2.0 by the end of Stage 2 (January 2027). Wikidata changes every day, so two builds
on different dates can differ.

## Licence check (22 December 2026)

Each candidate source was checked for redistribution under Apache-2.0, including commercial
use and modification (term selection, added variants). This is a record of the check, not
legal advice.

| Source | Licence | Verdict | In this build |
| --- | --- | --- | --- |
| [Wikidata](https://www.wikidata.org/), Italian labels and aliases of items | CC0 1.0 for structured data in the main namespace, labels and aliases included ([Wikidata:Copyright](https://www.wikidata.org/wiki/Wikidata:Copyright)) | Compatible. Identifiers of third-party schemes stored on items (ICD, ATC, LOINC) keep their own terms: they are used only to select concepts and are not copied. | Yes |
| DPCM 12 January 2017 (LEA), allegati 7 (rare diseases) and 8 (chronic conditions), and the specialist fee schedules published in the Gazzetta Ufficiale | Official acts of the State: no copyright (art. 5, law 633/1941) | Compatible, on a strong but untested reading of art. 5 | No: no machine-readable release found |
| dati.salute.gov.it datasets (e.g. hospital beds by discipline, for specialty names) | IODL 2.0 (attribution: "Ministero della Salute, dati.salute.gov.it") | Compatible with attribution | No: not yet read |
| AIFA open data | CC BY 4.0 (attribution: AIFA) | Compatible with attribution for AIFA's own data; ATC codes and descriptions remain under WHOCC terms | No |
| ICD-9-CM, Italian version 2007 (Ministero della Salute) | No open-data licence; rights in the upstream classifications unclear | Unclear: needs a legal opinion | No |
| ATC classification (WHO Collaborating Centre for Drug Statistics Methodology) | Copyright WHOCC: no commercial distribution, no modification | Not compatible. Drugs are also not an entity kind of the module | No |
| ICPC-2 (WONCA) | Copyright WONCA, licence on request | Not compatible without a licence | No |
| ICPC-3 | CC BY-ND, plus an official licence for use in information systems | Not compatible (no derivatives) | No |
| LOINC, including the Italian linguistic variant | LOINC licence: free, but field contents may not be changed and a notice is required | Not suitable for a lexicon with selected terms and added variants | No |
| SNOMED CT | Separate licence; not used here | — | No |

The lexicon is built from classification and reference data only: no clinical documents,
no evaluation sets and no data about people.

## Licence and attribution

The files in this folder are part of gnav-corpus-ner and are licensed under
[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0), unlike the documentation of
this repository (CC BY 4.0). They contain data from Wikidata, available under CC0 1.0. No
attribution is required; it is given as good practice.
