# Change Log

## 2027-01-02

* **Changed**: `datasets/example-purpose.md` now cites `.lokf/justfile` for the `lokf validate` claim. README.md's Knowledge Trust Ladder section never mentions `lokf validate`; it only names `just lokf-adapt` and `just lokf-adapt-check`, so the old citation named the wrong source.
* **Changed**: `explanations/terms-as-records.md` drops the clause "and enforced only `id`". CHANGELOG.md's current 0.1.0 entry states only that the 973 classes held no slots of their own; it no longer says the schema enforced only `id`.
* **Changed**: the `.lokf/scripts` exclusion reason now says the daily sync replaces it. `.github/workflows/knowledge-sync.yaml` runs on `cron: "10 4 * * *"`, each day, not weekly.
* **Changed**: `knowledge-sync.yaml` runs daily, not weekly. Its own header says "Each day it reads the ktl pin..." and its trigger is `cron: "10 4 * * *"`. `CONTRIBUTING.md` still calls the same pull request weekly; that line is now stale but is host text this skill never edits.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The sources map re-checks the documentation site with the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `dpv.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-05

* **Prose**: reworded 10 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: the note on the contributor rule names it in words.
* **Changed**: the example data names the catalogue and the schema it exercises.
* **Changed**: the covenant names the schema it governs and the vocabulary it renders.
* **Changed**: the security policy names the workflows it describes.
* **Changed**: the librarian workflow names the source map it follows.
* **Changed**: the registrar workflow names the domain schema it validates against.
* **Changed**: the sync workflow names the librarian workflow whose pin it reads.
* **Changed**: the lint workflow names the policy whose word budget it holds.
* **Changed**: a resource names the module that holds its class.
* **Added**: Data Privacy Vocabulary (DPV).
* **Added**: The DPV repository.
* **Added**: The DPV LinkML schema.
* **Added**: The core module.
* **Added**: The terms module.
* **Added**: The kinds' modules.
* **Added**: The catalogue.
* **Added**: The examples as data.
* **Added**: Where DPV's examples leave a property's usual classes.
* **Added**: The contributors.
* **Added**: DPV's own mappings as SSSOM.
* **Added**: The copy of DPV's files.
* **Added**: The adapt copy.
* **Added**: The neighbours' copies.
* **Added**: The example data.
* **Added**: The generated artefacts.
* **Added**: Marketing.
* **Added**: A process with a purpose.
* **Added**: Why terms are records.
* **Added**: How kinds and slots get their names.
* **Added**: What stays open.
* **Added**: What the records leave out.
* **Added**: What the data shows.
* **Added**: The mappings.
* **Added**: Term.
* **Added**: Kind.
* **Added**: Resource.
* **Added**: Namespace family.
* **Added**: Departure.
* **Added**: Adapt copy.
* **Added**: Regenerate and test.
* **Added**: Validate a file of the catalogue.
* **Added**: Describe a use case.
* **Added**: Update the upstream pins.
* **Added**: Cut a release.
* **Added**: AI covenant.
* **Added**: Licence and attribution.
* **Added**: Security policy.
* **Added**: The converter.
* **Added**: Documentation site.
* **Added**: Build and test (main.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge sources map.
* **Initialization**: Scaffolded the LOKF bundle for dpv with placeholder
  services. Real concepts to follow.
