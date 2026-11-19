---
"ft:title": "LTS 2023.6 / LTS 2023-HF06"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-server-release-notes-2023-6_index"
---
<!-- source: nxdoc\2023\nuxeo-server-release-notes-2023-6\index.html -->

## What's New in LTS 2023.6 / LTS 2023-HF06

### Aded Byte-Range Support to GoogleStorageBlobProvider

GoogleStorageBlobProvider supports byte-range

&#8594; More on JIRA ticket [NXP-32197](https://jira.nuxeo.com/browse/NXP-32197)

### Test LTS Instance Upgrade From N-1 Minor Version (Hotfix)

Nuxeo LTS is now continuously tested on minor version upgrade.

&#8594; More on JIRA ticket [NXP-32058](https://jira.nuxeo.com/browse/NXP-32058)

### Provide a GoogleBlobProvider Extending BlobProvider

A new Google Storage Blob Provider that supports the new Full GC implementation is available

This new implementation is not enabled by default, you must define:

```
nuxeo.core.binarymanager=org.nuxeo.ecm.core.storage.gcp.GoogleStorageBlobProvider
```

to activate it.

&#8594; More on JIRA ticket [NXP-31991](https://jira.nuxeo.com/browse/NXP-31991)

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/secure/ReleaseNote.jspa?projectId=10011&version=22648) is available in our bug tracking tool.
