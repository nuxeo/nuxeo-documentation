---
"ft:title": "LTS 2023.24 / LTS 2023-HF24"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-24_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-24\index.html -->

## What's New in LTS 2023.24 / LTS 2023-HF24

### setRetainUntil Can't Set Indeterminate Dates

When setting a document under indeterminate retention, retainable blobs are put under legal hold in S3. This legal hold is then removed whenever the document has a determinate retention date.
