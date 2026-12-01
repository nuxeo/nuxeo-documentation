---
"ft:title": "Search Indexing Logic"
"ft:originId": "nuxeo_nxdoc_elasticsearch-indexing-logic_index"
---
<!-- source: nxdoc\elasticsearch-indexing-logic\index.html -->

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University:<br> [Configuring Searches in Nuxeo Studio Modeler & Designer](https://university.hyland.com/courses/e4141).

    <img src="../images/university-search.png" alt="image" width="450">


## Ongoing Indexing

The ongoing indexing process involves stacking indexing commands when manipulating sessions to create, update, or delete documents. These commands are then emitted as indexing domain events into a `source/indexing` stream when the transaction is committed.

There are two ongoing indexing processors:

- A **Synchronous processor**: When a UI request is involved, some indexing commands are marked as synchronous. After transaction commit, the thread waits for these specific commands to be processed by the synchronous processor before returning. This way the next UI request is able to search updated documents, giving a real time indexing appearance. The synchronous processor reads the `source/indexing` stream and processes simple events marked as synchronous. It also refreshes the index to ensure updates are searchable.
- An **Asynchronous processor**: It reads the same `source/indexing` stream and processes all commands not handled by the synchronous processor. This includes heavy operations like indexing all children (recursive commands) when moving a folder or changing an ACL.

When indexing a document, the Nuxeo Platform sends a JSON representation to be indexed. A creation or update command submits the complete document. For OpenSearch/Elasticsearch engines, the JSON document can be viewed in the `_source` field. It is possible to override the default JSON writer (`DefaultIndexingJsonWriter`).

Note that this is a new ongoing indexing logic implemented in LTS 2025, which no longer relies on WorkManager.

## Re-indexing Logic

A full repository re-index is run as a dedicated [Bulk Action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_bulk-action-framework_index) named `indexingBackground` that consumes its own stream `bulk/indexingBackground`. This stream and its computation are fully isolated from the ongoing indexing pipeline described above:

- Ongoing indexing keeps running on the `source/indexing` stream (synchronous and asynchronous processors): documents created, updated or deleted while a full re-index is in progress are still indexed in near real time and remain searchable.
- The re-index action scrolls the repository, rebuilds the JSON representation of each document and submits it to the search engine without going through `source/indexing`. It therefore does not compete with the ongoing indexing throughput and does not delay the visibility of fresh changes.
- The re-index stream processor can be sized independently from the ongoing indexing pipeline. See [Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) for the tuning procedure.

The same `indexingBackground` action is used both for the blocking "re-index with interruption of service" procedure and for the blue/green "re-index without interruption of service" procedure available since LTS 2025.11.

## Searching and Limitations

NXQL Queries are translated by the SearchClient. Some implementations may have some limitations or different behavior. they are documented in the [NXQL documentation.](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index) and below.

### OpenSearch 1 Search Client

This search client provides access to OpenSearch 1.x, Elasticsearch 7.x and 8.x Search engines.

When the query does not specify an ordering, the results are sorted by descending order of relevance as [described in Elasticsearch documentation](https://www.elastic.co/guide/en/elasticsearch/guide/current/relevance-intro.html). There are multiple ways to tune relevance:

- By updating the mapping to [automatically boost some fields](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/mapping-boost.html).
- By using NXQL Hint with operator that support field boost notation like `/*+ES: INDEX(dc:title.fulltext^3,dc:description.fulltext) */`
- By building your elasticsearch query directly and pass a [function to return a score](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-function-score-query.html).

**Operators and Mapping**

Some operators need an explicit mapping to work properly. This is the case for FULLTEXT, LIKE and ILIKE operators (STARTSWITH for `ecm:path` has a special mapping setup by default). See the page [Configuring the OpenSearch Mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index) for more information.

**Security and ACLs**

The security clause is automatically added to match the principal and its groups. Each document contains the list of the users or groups that have permission to browse the document.

Only the simplified ACL is supported with Elasticsearch (this is the default security mode since 6.0). Simplified ACL means we only handle DENY on Everyone (block all rights) and not DENY on principals.

**Other Elasticsearch Documentation**

- [Configuring the Elasticsearch Mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index)
- [Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index)
- [How to Make a Page Provider or Content View Query Elasticsearch Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-make-a-page-provider-or-content-view-query-elasticsearch-index_index)

**Indexing related pages**

- [Indexing and Query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_indexing-and-query_index)
- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_full-text-queries_index)
- [Indexing and Querying How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_indexing-and-querying-how-to-index_index)
