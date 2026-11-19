---
"ft:title": "Persistence Architecture"
"ft:originId": "nuxeo_nxdoc_2021_persistence-architecture_index"
---
<!-- source: nxdoc\2021\persistence-architecture\index.html -->

The persistence layer of the Nuxeo Platform repository is configurable. Several options can be chosen depending on your scalability, integration, and performance constraints.

The repository stores:

- **Documents** For the documents, you can either choose the [VCS repository implementation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_vcs_index) that stores the data on an RDBMS, or the [DBS - MongoDB implementation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_dbs_index), that stores the data on a MongoDB document-based system.
- **Binaries** The[binary store documentation page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_file-storage_index) describes the options available for storing binaries: file system, cloud-based, encrypted.
