---
"ft:title": "LTS 2023.50 / LTS 2023-HF50"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-50_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-50\index.html -->

## What's New in LTS 2023.50 / LTS 2023-HF50

### Refactor PublicationJsonEnricher to Use a Page Provider

PublicationJsonEnricher now uses the SearchService. The 2025 branch use `SearchService.search()` directly. A new page provider plugged into the Elasticsearch backend has been introduced for the 2023 branch. For additional information, see Upgrade notes.

### Take Into Account the Search Pattern on LDAP Directories

The `UserGroup.Suggestion` operation now honors the directory's `substringMatchType (subinitial, subany, subfinal)`, so LDAP user/group suggestions return infix and suffix matches when configured to do so.

### Security Fixes

This release also contains security fixes.
