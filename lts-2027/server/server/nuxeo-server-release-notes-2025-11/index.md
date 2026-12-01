---
"ft:title": "LTS 2025.11 / LTS 2025-HF11"
"ft:originId": "nuxeo_nxdoc_nuxeo-server-release-notes-2025-11_index"
---
<!-- source: nxdoc\nuxeo-server-release-notes-2025-11\index.html -->

## What's New in LTS 2025.11 / LTS 2025-HF11

### Provide Uninterrupted Service During Full Reindex

It's now possible to reindex repository without downtime. For ways to re-index repository without downtime across different search clusters and implementations, see [https://doc.nuxeo.com/nxdoc/search-setup/#reindexing](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index).

### Fix SAML Logout When No Login Page Is Configured

Don't save SAML logout request when logging out.

### Support Nuxeo Retention on Azure Storage

Azure Blob Provider can now be used for storing record blobs for Retention.

### NoSuchFileException in LocalBlobStore.writeBlobGeneric()

Files being written to LocalBlobStore are now ignored by the garbage collector.

### Create a D2 (Declarative Diagramming) Introspection Stream Export

It's now possible to view the [cluster state as D2 diagram](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_stream-endpoint_index).

### Deprecate PropertyBasedConfiguration's getProperties Methods With a Default-Value Parameter

Use Optional-based methods instead of getProperties methods with a default-value parameter.

### Address Regression in Hotfix 2023.38 of Library Quartz 2.5.1 in a Nuxeo Cluster Using PostgreSQL

Address a regression in Quartz for PostgreSQL.
