# Security policy

## Reporting a vulnerability

Write to **segnalazioni@geenapp.it**. Please do not open a public issue for a security
problem. The same address covers privacy issues and concerns about how a module behaves.

- Say which module and version (or image digest) you used, what you did and what happened.
- Do not include personal or health data of real people. Synthetic examples are enough.
- We acknowledge within 2 working days and keep you informed until the issue is closed.
- Good-faith research that respects these rules will not be pursued legally.

## Supported versions

| Module | Supported |
| --- | --- |
| gnav-corpus-ner | 0.2.1 |
| gnav-kg-builder | 0.2.1 |
| gnav-kg-memory | 0.1.1 |

Earlier versions are superseded and receive no fixes.

## How the images are protected

- Every image is built in CI, signed with cosign (keyless, GitHub Actions identity, recorded
  in the public Rekor transparency log) and tagged only after it is signed.
- A CycloneDX SBOM is attached to each image as a signed attestation.
- The containers run as a non-root user and need no GPU.
- Database writes (gnav-kg-builder, gnav-kg-memory) are off by default and need an explicit
  opt-in.
- The gRPC port of the AI-Builder containers has no authentication of its own: run the
  modules only inside a trusted pipeline or network.

To verify an image, see the "Verify the signature" section of the
[quickstart](docs/quickstart.md).
