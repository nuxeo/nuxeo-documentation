---
"ft:title": "Elasticsearch 9.x"
"ft:originId": "nuxeo_nxdoc_search-setup-elasticsearch9_index"
---
<!-- source: nxdoc\search-setup-elasticsearch9\index.html -->

Install the Elasticsearch 9.x search client packages, then apply the same configuration steps as on Search setup for OpenSearch 1.x, using the `elasticsearch9` property namespace.

In order to use an Elasticsearch 9.x cluster, you need to install the `nuxeo-search-client-elasticsearch9` and `nuxeo-audit-elasticsearch9` packages.

Note that it's not possible to run an Elasticsearch 9 server in the same JVM as Nuxeo Platform.

For cluster sizing and operations, see [Search setup for OpenSearch 1.x and Elasticsearch 7.x–8.x](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index) where concepts align (your cluster runs Elasticsearch 9 instead). Then use the same configuration workflow as on [Search setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index), starting with [Configuring Nuxeo to Access the Search Cluster](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) and the following sections there (reindex, mappings, multi-repository, troubleshooting). In every `nuxeo.conf` property name, replace the `opensearch1` segment with the client key for your search stack (see the example below).

For instance, you will have to use:

```
nuxeo.elasticsearch9.client.server=http://somenode:9200,https://anothernode:443
nuxeo.elasticsearch9.client.username=your_username
...
nuxeo.search.client.default.elasticsearch9.index.name=nuxeo
...
```

## See also

- [Search setup for OpenSearch 1.x and Elasticsearch 7.x–8.x](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index) — related cluster guidance.
- [Search setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) — shared sections ([configuring access](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index), reindex, mappings, multi-repository, troubleshooting) illustrated with `opensearch1`; use `elasticsearch9` in property names when following those steps with this client.
- [Nuxeo Search Client Elasticsearch](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-search-client-elasticsearch_index) — Marketplace packages overview.
