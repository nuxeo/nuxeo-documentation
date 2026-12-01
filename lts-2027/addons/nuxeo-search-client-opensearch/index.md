---
"ft:title": "Nuxeo Search Client OpenSearch"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2025"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_nuxeo-search-client-opensearch_index"
---
<!-- source: nxdoc\nuxeo-search-client-opensearch\index.html -->

Since Nuxeo LTS 2025, you have to explicitly choose and install a SearchClient package. By default, the SearchService will be configured with a Repository SearchClient that is using the underlying repository data store (VCS or DBS) with limited capabilities regarding fulltext search, aggregation and scalability. Therefore, we provide 2 OpenSearch packages to rely on this external search engine:

- For OpenSearch 1.x, install the `nuxeo-search-client-opensearch1` package.
- For OpenSearch 2.x, install the `nuxeo-search-client-opensearch2` package.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

## Configuration

For configuration of the OpenSearch 1.x / Elasticsearch 7–8 client, see **[Search setup for OpenSearch 1.x and Elasticsearch 7.x–8.x](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index)** and the shared procedures on [Search setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) (`opensearch1` examples). For OpenSearch 2.x, see **[Search setup for OpenSearch 2.x](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch2_index)** and reuse those shared steps with the `opensearch2` namespace.
