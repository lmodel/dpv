---
type: Service
id: https://w3id.org/lmodel/dpv/knowledge/workflows/knowledge-registrar
genre: reference
title: Knowledge registrar (knowledge-registrar.yaml)
description: "The gate on the bundle: it validates the bundle on each pull request that touches it, and checks who vouched for what."
resource: .github/workflows/knowledge-registrar.yaml
sources:
  - id: contributing.md
    resource: CONTRIBUTING.md
    title: Before opening a pull request
generated:
  by: process:ktl-librarian
  at: "2026-11-05T14:59:07Z"
status: draft
references:
  - https://w3id.org/lmodel/dpv/knowledge/datasets/adapt-copy
verified:
  - by: process:ktl-librarian
    at: "2027-01-02T12:34:19Z"
---

# Knowledge registrar (knowledge-registrar.yaml)

The workflow runs on any pull request that touches `.lokf/`.[^contributing.md]

[^contributing.md]: CONTRIBUTING.md, Before opening a pull request
