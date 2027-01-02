---
type: Explanation
id: https://w3id.org/lmodel/void/knowledge/explanations/scope-and-influences
genre: explanation
title: Scope and mappings
description: "What the void schema models and leaves out, and its mappings: `sd:Dataset` and `sd:Graph` as narrow and `dcat:Dataset` as broad for `Dataset`, `foaf:Document` for `DatasetDescription`, and `void:Dataset` for the partitions."
sources:
  - id: readme.md
    resource: README.md
    title: the What it models, Influences, Mappings and Not modelled here sections
  - id: void.yaml
    resource: src/void/schema/void.yaml
    title: the mappings and their notes
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:36:21Z"
status: draft
---

# Scope and mappings

The schema models VoID's four classes and 27 properties, the Dublin Core and FOAF terms the Note uses in a description, and the label, comment and see-also of a technical feature. It leaves out the agents a description names (FOAF describes them), the Waiver vocabulary's terms, the SPARQL Service Description's own terms and `dcterms:date`.[^readme.md]

The schema borrows from no other vocabulary, and its mappings say only what VoID or the meaning of the terms states:[^void.yaml]

- `Dataset` names `sd:Dataset` and `sd:Graph` in `narrow_mappings`, as the Note's section 6.5 says, and `dcat:Dataset` in `broad_mappings`, since DCAT's dataset is any collection of data and VoID's holds RDF;
- `DatasetDescription` names `foaf:Document` in `broad_mappings`, as the vocabulary file states;
- the two partition classes name `void:Dataset` in `broad_mappings`.

[^readme.md]: README.md, the What it models and Not modelled here sections
[^void.yaml]: src/void/schema/void.yaml, the mappings and their notes
