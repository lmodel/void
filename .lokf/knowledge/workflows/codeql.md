---
type: Service
id: https://w3id.org/lmodel/void/knowledge/workflows/codeql
genre: reference
title: CodeQL (codeql.yml)
description: "The CodeQL workflow, `.github/workflows/codeql.yml`: on every pull request, a push to `main`, Wednesdays at 03:41 UTC and by hand, it scans this repository's Python, JavaScript and workflows with GitHub's CodeQL, with no build step, and adds each finding to the code scanning alerts."
resource: .github/workflows/codeql.yml
sources:
  - id: codeql.yml
    resource: .github/workflows/codeql.yml
    title: the header comment, the on key and the job
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:36:21Z"
status: draft
---

# CodeQL (codeql.yml)

`.github/workflows/codeql.yml` runs on every pull request, on a push to `main`, on Wednesdays at 03:41 UTC and by hand. Its one job, `analyze`, reads the checkout under a read-only token beside the `security-events: write` its upload needs, and scans three languages without building or running them (`build-mode: none`): `actions`, `javascript-typescript` and `python`. Each finding becomes a code scanning alert.[^codeql.yml]

[^codeql.yml]: .github/workflows/codeql.yml, the header comment, the on key and the job
