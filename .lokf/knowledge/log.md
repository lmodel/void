# Change Log

## 2027-01-02

* **Changed**: the librarian's schedule is a daily cron at 05:17 UTC gated to one weekday per repository, not a weekly Monday run, and the workflow now has six jobs (earlier, refresh, apply, publish, record, keep); the skill installs from the pin in `.lokf/pyproject.toml`, not a `TRUST_LADDER_SKILLS_REF` variable, which the current file no longer names.
* **Changed**: the registrar's schedule reads 06:17 UTC, and its `validate` job also checks the run records, as `.github/workflows/knowledge-registrar.yaml` now has it.
* **Changed**: the knowledge release also writes an evidence table and, once `KNOWLEDGE_M365_ENABLED` is true, a Copilot skill zip, with a provenance attestation file beside them, as `.github/workflows/knowledge-release.yaml`'s `pack` job now has it.
* **Changed**: the sync workflow runs daily, not weekly; its cron line (`10 4 * * *`) and header comment both say each day.
* **Changed**: dropped the Influences claim and retitled the concept Scope and mappings; README.md no longer has an Influences section, and no source names an lmodel/slsa influence.
* **Changed**: added the `tests/test_schema_rules.py` shared-name check and the open `lokf #169` request for a `--beside` option, which README's KTL section names.
* **Changed**: added the example-file naming convention and the invalid example's `# Fails at:` first line, as CONTRIBUTING.md's checklist now states them.
* **Changed**: the baseline tag carries no signing requirement, and CONTRIBUTING.md's own wording for the knowledge release's assets is the schema copy and the bundle, not a named Copilot skill zip; both now match CONTRIBUTING.md's Releasing section.
* **Changed**: attributed the CC BY 4.0 claim to README's License section, which states it; README does not attribute it to `index.md`.
* **Changed**: the knowledge release attaches two assets, not three - SECURITY.md names no Copilot skill zip among them - and the surface table now names `scorecard.yml`, `codeql.yml`, `knowledge-release.yaml` itself and the bundle's read-as-content row, matching SECURITY.md's current table.
* **Changed**: dropped the specific redirect target; `scripts/check_upstream_release.py`'s docstring names only 'a host that no longer answers', and `http://vocab.deri.ie/void` appears elsewhere, in `scripts/extract_void_terms.py`, as an RDF subject for a date lookup, not as a stated redirect target.
* **Changed**: added the release pages under `changelog/` and the figures under `assets/`, and named the schema pages' second address at `elements/<Name>/`, as `website/README.md`'s table now has them.
* **Changed**: `.github/workflows/` now holds eleven files, not nine; added `workflows/codeql` and `workflows/scorecard` as concepts so the count matches.
* **Added**: CodeQL (codeql.yml), a workflow in `.github/workflows/` with no concept until now.
* **Added**: Scorecard (scorecard.yml), a workflow in `.github/workflows/` with no concept until now.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The documentation site and the generated artefacts describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `void.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-31

* **Changed**: the security policy says the upstream watch follows a redirect only over https to W3C's host or the GitHub API, as `scripts/check_upstream_release.py` and SECURITY.md now say.
* **Prose**: reworded 8 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: the linkset and partition entries' descriptions follow their bodies, in the schema's own words rather than the Note's.
* **Changed**: the linkset and partition entries describe each term from the schema's own descriptions, which no longer follow the Note's wording.
* **Changed**: the security policy says the upstream watch's token can write issues, as `upstream-watch.yaml` grants and SECURITY.md now says, not that it is read-only.
* **Changed**: validating data says the Pydantic models now check the form of an identifier or a reference, which the schema holds to an IRI or a CURIE, and leave only an address's form unchecked.
* **Changed**: the schema concept says identifiers and references read as an IRI or a CURIE, and that each element cites its section of the Note, as `src/void/schema/void.yaml` now does.
* **Prose**: reworded 13 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: void LinkML schema.
* **Added**: Generated artefacts.
* **Added**: The schema's OWL rendering.
* **Added**: Example data.
* **Added**: Upstream term lists.
* **Added**: Neighbours' adapt copies.
* **Added**: Describing Linked Datasets with the VoID Vocabulary.
* **Added**: VoID's vocabulary file.
* **Added**: VoID.
* **Added**: Linkset.
* **Added**: Partition.
* **Added**: Adapt copy.
* **Added**: Names and IRIs.
* **Added**: Scope, influences and mappings.
* **Added**: Regenerate and test after a schema change.
* **Added**: Validate data against the void schema.
* **Added**: Update the upstream pins.
* **Added**: Release a version.
* **Added**: Security policy.
* **Added**: Licence and attribution.
* **Added**: AI covenant.
* **Added**: Documentation site.
* **Added**: Build and test (main.yaml).
* **Added**: Lint & docs (lint-and-docs.yaml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Knowledge Registrar (knowledge-registrar.yaml).
* **Added**: Knowledge Librarian (knowledge-librarian.yaml).
* **Added**: Knowledge Release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge sources map.
* **Removal**: the sidecar's two placeholder services, which real concepts now replace.
* **Initialization**: Scaffolded the LOKF bundle for void with placeholder
  services. Real concepts to follow.
