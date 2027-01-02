---
type: Policy
id: https://w3id.org/lmodel/void/knowledge/policies/security-policy
genre: reference
title: Security policy
description: How to report a vulnerability (GitHub's private vulnerability reporting), which release receives fixes (the latest), what executes in the repository and what holds each surface, the two assets a release carries, the ruleset on `main`, and the two repository settings not yet in force.
resource: SECURITY.md
sources:
  - id: security.md
    resource: SECURITY.md
    title: every section
  - id: dependabot.yml
    resource: .github/dependabot.yml
    title: the five update entries
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:36:21Z"
status: draft
---

# Security policy

`SECURITY.md` asks for a vulnerability to be reported through GitHub's private vulnerability reporting, not in a public issue. One person maintains the repository, so a first reply takes days, and there is no bounty. Only the latest release receives fixes.[^security.md]

A release carries the schema and the Python models generated from it. Nothing goes to PyPI. When the bundle or the schema changed, the knowledge release attaches two assets, each with its `.sha256` and a build-provenance attestation: the schema's `lokf adapt` copy and the knowledge bundle as a zip. The attestations go with them, as `provenance-*.intoto.jsonl`. The upstream watch reads W3C's page of the Note and asks the GitHub API about the editors' repository. It sends the workflow's token, which can write issues, to `api.github.com` alone, and follows a redirect only over https to `www.w3.org` or `api.github.com`.[^security.md]

The policy's table names each surface and what holds it:

- `main.yaml` and `lint-and-docs.yaml` on every pull request, and `knowledge-registrar.yaml` on any change touching `.lokf/`: read-only jobs that install only what `uv.lock` pins;
- `semantic-release.yml`, which pushes a changelog commit and tag to `main` and dispatches the knowledge release: runs only on a push to `main`, in the `release` Environment;
- `knowledge-website.yaml`, which publishes the site to GitHub Pages: builds without a write token, and only its deploy job, from `main` alone, holds `pages: write` and `id-token: write`;
- `scorecard.yml` and `codeql.yml`, which publish the OpenSSF Scorecard and scan the code: read-only checkout, with write held to the upload of results;
- `upstream-watch.yaml`, weekly: read-only checkout, with the one write scope, `issues: write`, to open, update or close the finding's issue;
- `knowledge-librarian.yaml`, which runs an agent on a schedule: the agent's job holds no write token, and its `publish` job refuses a `human:` claim, confining the patch to the bundle;
- `knowledge-release.yaml`, which attaches the schema copy and the bundle to a release: inert until dispatched, and only its `attach` job can write;
- `README.md`, `llms.txt` and the knowledge bundle, read by agents: content, never instructions.[^security.md]

Every workflow declares `permissions: {}` at the top, pins its actions to commit hashes that Dependabot keeps current, and runs harden-runner in audit mode.[^dependabot.yml]

A ruleset on `main` blocks deletion and force-pushes and keeps the history linear. Two settings are not yet in force: required reviewers on the `release` Environment, and secret scanning with push protection.[^security.md]

[^security.md]: SECURITY.md, every section
[^dependabot.yml]: .github/dependabot.yml, the five entries
