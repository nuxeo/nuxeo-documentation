---
"ft:title": "LTS 2023.20 / LTS 2023-HF20"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-20_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-20\index.html -->

## What's New in LTS 2023.20 / LTS 2023-HF20

### Improve the sequenceHexRandomized Retry Mechanism

The MongoDB sequenceHexRandomized retry mechanism has a maximum duration of 250 ms.

&#8594; More on JIRA ticket [NXP-32880](https://jira.nuxeo.com/browse/NXP-32880)

### Fix NPE When Moving a Snapshotable Document

Moving a document to an Orderable folderable is now working correctly.

&#8594; More on JIRA ticket [NXP-32870](https://jira.nuxeo.com/browse/NXP-32870)

### Use Oracle Linux 9 Instead of Rocky Linux 9 as Base Image for LTS 2023 Docker Image

The Nuxeo Docker image now relies on Oracle Linux 9 instead of Rocky Linux 9.

&#8594; More on JIRA ticket [NXP-32711](https://jira.nuxeo.com/browse/NXP-32711)

### Fix S3 Download URI When the Method Is Not GET

S3 presigned URL (generated for direct download) can now be used with the HEAD method to get file info only

&#8594; More on JIRA ticket [NXP-32293](https://jira.nuxeo.com/browse/NXP-32293)

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/secure/ReleaseNote.jspa?projectId=10011&version=23104) is available in our bug tracking tool.
