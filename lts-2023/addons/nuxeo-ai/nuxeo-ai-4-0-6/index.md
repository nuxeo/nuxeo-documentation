---
"ft:title": "Nuxeo AI 4.0.6"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-ai-4-0-6_index"
---
<!-- source: nxdoc\nuxeo-ai-4-0-6\index.html -->

## What's New in Nuxeo AI (version 4.0.6)

Nuxeo AI 4.0.6 (Nuxeo Server LTS 2023) is a maintenance release. It resolves an issue that caused Content Intelligence to return outdated results after a configuration change.

## Bug Fixes

### Content Intelligence Now Respects Configuration Changes

Previously, if you changed an enrichment setting (for example, lowering `maxWordCount` to get shorter summaries) and re-enriched the same file, the `nuxeo-ai-content-intelligence` addon returned the earlier cached result instead of calling the service again with your new settings.

Enrichment results are now cached per configuration. Changing settings such as the enrichment actions, `maxWordCount`, or similar-metadata options triggers a fresh enrichment, while repeat enrichments with an unchanged configuration continue to be served from the cache. <br>

## Upgrade Notes

- No configuration changes are required to benefit from this fix.

## Installation

Install the `nuxeo-ai-core` package first, then the `nuxeo-ai-aws` package, and restart the server:

```
nuxeoctl mp-install nuxeo-ai-core
nuxeoctl mp-install nuxeo-ai-aws
```

## Requirements

- Nuxeo Server LTS 2023
- `nuxeo-ai-content-intelligence`: valid Hyland Content Innovation Cloud credentials
