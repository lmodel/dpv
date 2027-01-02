---
type: Policy
id: https://w3id.org/lmodel/dpv/knowledge/policies/security-policy
genre: reference
title: Security policy
description: How to report a vulnerability, what this repository releases, what executes here and what holds each surface. A report goes through GitHub's private vulnerability reporting, and only the latest release receives fixes.
resource: SECURITY.md
sources:
  - id: security
    resource: SECURITY.md
    title: Reporting a vulnerability, What this repository releases and Not covered
generated:
  by: process:ktl-librarian
  at: "2026-11-05T14:59:07Z"
status: draft
references:
  - https://w3id.org/lmodel/dpv/knowledge/workflows/semantic-release
  - https://w3id.org/lmodel/dpv/knowledge/workflows/knowledge-release
verified:
  - by: process:ktl-librarian
    at: "2027-01-02T12:34:19Z"
---

# Security policy

Use GitHub's private vulnerability reporting. Only the latest release receives fixes.[^security]

The repository's text and DPV's are data: tests validate the catalogue, and nothing executes or renders it.[^security]

A problem in DPV itself belongs with the Community Group.[^security]

[^security]: SECURITY.md, Reporting a vulnerability, What this repository releases and Not covered
