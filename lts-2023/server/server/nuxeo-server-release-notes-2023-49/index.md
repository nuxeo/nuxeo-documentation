---
"ft:title": "LTS 2023.49 / LTS 2023-HF49"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-49_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-49\index.html -->

## What's New in LTS 2023.49 / LTS 2023-HF49

### Gracefully Handle Errors During Big CSV Import

Introduced the new `nuxeo.csv.importer.max.lines` configuration property for Nuxeo CSV importer that defines the configuration for rejecting CSV files exceeding the desired limit. Default is `-1` (unlimited).

### Fix Duplicate ACEs in 'Acls' Enricher's Response

ACEs are no more duplicated in 'acls' enricher's response.

### DefaultBlobDispatcher Should Support Ecm:mixinType as a Dispatch Criterion

The blob dispatcher now supports dispatching based on document facets using the ecm:mixinType pseudo-property in dispatch rules.

### Security Fixes

This release also contains security fixes.
