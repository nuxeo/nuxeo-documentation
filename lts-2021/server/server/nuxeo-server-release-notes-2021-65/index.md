---
"ft:title": "LTS 2021.65 / LTS 2021-HF65"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-65_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-65\index.html -->

## What's New in LTS 2021.65 / LTS 2021-HF65

### setRetainUntil Can't Set Indeterminate Dates

When setting a document under indeterminate retention, retainable blobs are put under legal hold in S3. This legal hold is then removed whenever the document has a determinate retention date.
