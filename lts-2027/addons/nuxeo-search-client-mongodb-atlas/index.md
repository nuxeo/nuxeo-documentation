---
"ft:title": "Nuxeo Search Client MongoDB Atlas"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2025"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_nuxeo-search-client-mongoatlas_index"
---
<!-- source: nxdoc\nuxeo-search-client-mongoatlas\index.html -->

Since Nuxeo LTS 2025, you have to explicitly choose and install a SearchClient package. By default, the SearchService is configured with a Repository SearchClient that uses the underlying repository data store with limited capabilities regarding fulltext search and aggregation. For **MongoDB Atlas Search** with a **MongoDB Atlas** document repository, install the `nuxeo-search-client-mongoatlas` package.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

## Configuration

For repository requirements, connection and index settings, field mappings, supported operators and aggregates, and known limitations, see **[MongoDB Atlas Search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-mongoatlas_index)** and the shared procedures on [Search setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) (use the `mongoatlas` property namespace where other guides show `opensearch1`, `opensearch2`, or `elasticsearch9`).
