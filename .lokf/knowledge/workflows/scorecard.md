---
type: Service
id: https://w3id.org/lmodel/void/knowledge/workflows/scorecard
genre: reference
title: Scorecard (scorecard.yml)
description: "The Scorecard workflow, `.github/workflows/scorecard.yml`: on a push to `main`, Tuesdays at 05:17 UTC and by hand, it runs the OpenSSF Scorecard on this repository and publishes the result the README's badge shows, and adds each finding to the code scanning alerts."
resource: .github/workflows/scorecard.yml
sources:
  - id: scorecard.yml
    resource: .github/workflows/scorecard.yml
    title: the header comment, the on key and the job
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:36:21Z"
status: draft
---

# Scorecard (scorecard.yml)

`.github/workflows/scorecard.yml` runs on a push to `main`, on Tuesdays at 05:17 UTC and by hand. A manual run goes ahead only on the default branch. Its one job, `analysis`, holds `security-events: write` and `id-token: write`, runs `ossf/scorecard-action` to publish the result, then uploads the findings to code scanning.[^scorecard.yml]

[^scorecard.yml]: .github/workflows/scorecard.yml, the header comment, the on key and the job
