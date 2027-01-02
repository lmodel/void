---
type: Service
id: https://w3id.org/lmodel/void/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`, from the KTL sidecar: a scheduled run goes ahead on one weekday of this repository's own, from a daily cron at 05:17 UTC, once `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`; it runs the ktl-librarian skill pinned in `.lokf/pyproject.toml` in a read-only `refresh` job, applies the patch on a clean runner in `apply`, opens a review pull request in `publish`, and writes a run record in `record` and `keep`."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:36:21Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` fires daily at 05:17 UTC, one cron line per weekday, and by hand. A scheduled run goes ahead on one weekday of this repository's own: `KNOWLEDGE_LIBRARIAN_DAY` when it is set, else the day the repository's numeric ID picks. A run a person starts goes ahead on any day.[^knowledge-librarian.yaml]

Six jobs, for least privilege. Its `earlier` job reads what became of the earlier pull requests this workflow opened, under a token that can read pull requests and nothing else, and runs no agent. Its `refresh` job runs the agent in the `knowledge-librarian` Environment with no write token, installing the ktl-librarian skill from the pin `.lokf/pyproject.toml` names, not a `TRUST_LADDER_SKILLS_REF` variable. Its `apply` job, on a clean runner the agent never shared, applies the agent's patch file with the default branch's pen and toolkit. Its `publish` job runs no agent, opens the review pull request, and refuses a change outside the bundle or to a person's record. Its `record` job writes a run record from what the other jobs report, and its `keep` job commits that record to the branch `knowledge-run-records`, under `.lokf/runs/`.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
