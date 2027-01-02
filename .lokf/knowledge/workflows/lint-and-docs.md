---
type: Service
id: https://w3id.org/lmodel/dpv/knowledge/workflows/lint-and-docs
genre: reference
title: Lint and docs (lint-and-docs.yaml)
description: "The static checks on pull requests and on `main`: ShellCheck, actionlint, the governance files' word budgets, markdownlint, lychee and codespell."
resource: .github/workflows/lint-and-docs.yaml
sources:
  - id: contributing.md
    resource: CONTRIBUTING.md
    title: Before opening a pull request
  - resource: .github/workflows/lint-and-docs.yaml
generated:
  by: process:ktl-librarian
  at: "2026-11-05T14:59:07Z"
status: draft
references:
  - https://w3id.org/lmodel/dpv/knowledge/policies/security-policy
verified:
  - by: process:ktl-librarian
    at: "2027-01-02T12:34:19Z"
---

# Lint and docs (lint-and-docs.yaml)

`CONTRIBUTING.md` names what the workflow runs, and the workflow holds `SECURITY.md` and `CONTRIBUTING.md` to their word budgets.[^contributing.md]

[^contributing.md]: CONTRIBUTING.md, Before opening a pull request
