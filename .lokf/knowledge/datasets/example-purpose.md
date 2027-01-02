---
type: DpvPurpose
id: https://w3id.org/lmodel/dpv/knowledge/datasets/example-purpose
genre: reference
title: Marketing
description: The purpose `dpv:Marketing` of DPV 2.3, written as a concept of type `DpvPurpose` in the adapt copy's keys. It shows that the domain schema admits a term of a kind.
resource: src/dpv/data/dpv-2.3-core.yaml
prefLabel: Marketing
broader:
  - dpv:Purpose
term_status: accepted
derivedFrom:
  - https://w3id.org/lmodel/dpv/knowledge/datasets/catalogue
sources:
  - id: justfile
    resource: .lokf/justfile
    title: schema
  - id: test_catalogue.py
    resource: tests/test_catalogue.py
    title: test_a_record_holds_what_the_turtle_says
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:34:19Z"
status: draft
---

# Marketing

This concept shows how a host writes a DPV term in its bundle: its `type` is a kind, and its relations name DPV's terms by their CURIEs. `lokf validate` checks it against `.lokf/schema/dpv.yaml`.[^justfile]

The catalogue's own record of `dpv:Marketing` holds the same label and the same broader term.[^test_catalogue.py]

[^justfile]: .lokf/justfile, the `schema` line
[^test_catalogue.py]: tests/test_catalogue.py, test_a_record_holds_what_the_turtle_says
