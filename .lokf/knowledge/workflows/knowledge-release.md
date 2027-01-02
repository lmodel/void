---
type: Service
id: https://w3id.org/lmodel/void/knowledge/workflows/knowledge-release
genre: reference
title: Knowledge Release (knowledge-release.yaml)
description: "The Knowledge Release workflow, `.github/workflows/knowledge-release.yaml`, from the KTL sidecar: on a published release once `KNOWLEDGE_RELEASE_ENABLED` is `true`, or by hand, it validates and packs the bundle and attaches the bundle zip, the schema copy `schema-<tag>-void.yaml`, an evidence table and, once `KNOWLEDGE_M365_ENABLED` is `true`, a Copilot skill zip, each with its `.sha256` and, on a public repository, a build-provenance attestation file."
resource: .github/workflows/knowledge-release.yaml
sources:
  - id: knowledge-release.yaml
    resource: .github/workflows/knowledge-release.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:36:21Z"
status: draft
---

# Knowledge Release (knowledge-release.yaml)

`.github/workflows/knowledge-release.yaml` runs on a published release once `KNOWLEDGE_RELEASE_ENABLED` is `true`, and when dispatched. Its `pack` job reads the checkout, validates the bundle and packs it, and says whether the bundle or the schema changed since the last release. The `pack` job also writes an evidence table, one row for each concept's `generated` record and `verified` event, and, once `KNOWLEDGE_M365_ENABLED` is `true`, a Copilot skill zip. Its `attach` job then attaches every asset `pack` wrote, each with its `.sha256` and, on a public repository, a build-provenance attestation file named `provenance-<tag>-<name>.intoto.jsonl`, and runs no third-party package.[^knowledge-release.yaml]

[^knowledge-release.yaml]: .github/workflows/knowledge-release.yaml, the header comment, the on key and the jobs
