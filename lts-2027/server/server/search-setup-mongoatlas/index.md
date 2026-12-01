---
"ft:title": "MongoDB Atlas Search"
"ft:originId": "nuxeo_nxdoc_search-setup-mongoatlas_index"
---
<!-- source: nxdoc\search-setup-mongoatlas\index.html -->

Install the MongoDB Atlas Search client when the repository runs on MongoDB Atlas; search uses the same Mongo connection as the repository.

## Overview

The `nuxeo-search-client-mongoatlas` module integrates [MongoDB Atlas Search](https://www.mongodb.com/docs/atlas/atlas-search/). Unlike the other **Elasticsearch-based** search clients, documents are **indexed automatically from the MongoDB repository** via change streams, without indexing writer. That is **simpler to operate** but comes with **stricter limitations**. For instance, indexing is **eventually consistent**: there is no way to wait for indexing to complete. A document that was just created or updated **may not appear in search results immediately**.

Atlas Search is **Lucene-based** and **more static** than Elasticsearch: **operators and facets need explicit field mappings**, and there are **fewer aggregate types** than on OpenSearch/Elasticsearch. The sections below cover configuration, mappings, supported operators and aggregates, and known limits.

## Prerequisites and Nuxeo configuration

### Repository on MongoDB Atlas

This search client applies only when the **document repository is stored on [MongoDB Atlas](https://www.mongodb.com/atlas)**. A self-hosted MongoDB instance without Atlas Search is not sufficient. Install the `nuxeo-search-client-mongoatlas` package and use the MongoDB template as usual for the repository ([MongoDB](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_mongodb_index) configuration).

### Local testing with Docker

For local development and testing you can use the official `mongodb/mongodb-atlas-local` Docker image. That image is useful for development and tests but **does not replicate full Atlas infrastructure**: some behaviors differ from cloud Atlas (for example **no dynamic mapping** and other gaps). Treat it as a convenience, not a substitute for validating behavior against a real Atlas deployment.

### Connection and access

Nuxeo does not use a separate set of Atlas connection properties for search. Access to the cluster (URI, credentials, TLS, and so on) is the **same as for the MongoDB repository**; the search client reuses that connection for Atlas Search operations.

Typical `nuxeo.conf` defaults include the name of the atlas index for the repository:

```
nuxeo.search.client.default.mongoatlas.index.name=nuxeo
```

## Search operators

Atlas Search requires **explicit field mappings** for each operator you want to use on a given field. Nuxeo provides a default mapping that covers the most common system and Dublin Core fields. If you query a field that is not mapped, the search returns an empty result with `INDEX_MAPPING` in `getLimitations()`.

The index uses `lucene.keyword` as the default analyzer; `keywordLowercase` and `fulltext` are also provided.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Operator</th>
<th>Required mapping</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>equals</code>, <code>in</code>, <code>range</code></td>
<td><code>token</code> (stores whole value as one term)</td>
<td><code>dc:nature = &#x27;article&#x27;</code>, <code>dc:subjects IN (&#x27;art/culture&#x27;, &#x27;art/comics&#x27;)</code></td>
</tr>
<tr>
<td><code>LIKE</code>, <code>NOT LIKE</code></td>
<td>Index default <code>lucene.keyword</code> (whole-field match)</td>
<td><code>dc:title LIKE &#x27;testfile%&#x27;</code> — matches documents whose entire title starts with &quot;testfile&quot;</td>
</tr>
<tr>
<td><code>ILIKE</code>, <code>NOT ILIKE</code></td>
<td><code>multi.lowercase</code> with <code>keywordLowercase</code> analyzer</td>
<td><code>dc:title ILIKE &#x27;%report%&#x27;</code></td>
</tr>
<tr>
<td><code>ecm:fulltext.field</code></td>
<td><code>multi.fulltext</code> with <code>fulltext</code> analyzer</td>
<td><code>ecm:fulltext.dc:title = &#x27;search term&#x27;</code> — tokenized, analyzed search</td>
</tr>
</tbody>
</table>

### Custom field mapping example

If you need to search or filter on a field that is not covered by the default mapping (for example a field from a custom schema), you must add a mapping for it. The mapping defines which operators are available for that field.

To enable all operators on `dc:description`:

```
{
  "dc:description": [
    {
      "type": "string",
      "multi": {
        "fulltext": {
          "type": "string",
          "analyzer": "fulltext",
          "searchAnalyzer": "fulltext"
        },
        "lowercase": {
          "type": "string",
          "analyzer": "keywordLowercase",
          "searchAnalyzer": "keywordLowercase"
        }
      }
    },
    {
      "type": "token"
    }
  ]
}
```

### Fulltext analyzer

The `fulltext` analyzer uses standard tokenizer, englishPossessive, lowercase, stopword (English), and [kStemming](https://www.mongodb.com/docs/atlas/atlas-search/analyzers/token-filters/#kstemming). Fulltext search on the entire document uses multi-path search (for example `ecm:fulltext` queries both `ecm:fulltextBinary` and `ecm:fulltextSimple`). There is no single combined field for document-wide fulltext.

### Search limitations

- **STARTSWITH**: Only supported for `ecm:path` (translated to `ecm:ancestorIds`). Queries on other fields (for example `dc:coverage STARTSWITH 'foo/bar'`) return an empty result with `OPERATOR_NOT_SUPPORTED` in `getLimitations()`.
- **ecm:path@level, ecm:path@depth**: Not available (materialized by the indexing writer in other backends).
- **Fulltext**: Cannot be limited (`nuxeo.search.default.fulltext.size.max`) or externalized to a blob (`nuxeo.vcs.fulltext.storedInBlob`). Fulltext comes from whatever MongoDB storage puts in the document.
- **Correlated list wildcards** (`/*1`, `/*2`, …) on complex properties (see [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index) — complex properties) are **not** supported — the same limitation as the OpenSearch/Elasticsearch search clients.
- **Match-any wildcards** (`/*`) in complex properties are **not** supported.

### NXQL hints

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Hint</th>
<th>Supported</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>INDEX(field)</code></td>
<td>Yes</td>
<td>Restricts search to specified field(s). <code>dc:title.fulltext</code> maps to multi path <code>{ value: &quot;dc:title&quot;, multi: &quot;fulltext&quot; }</code>.</td>
</tr>
<tr>
<td><code>INDEX(field^boost)</code></td>
<td>Yes</td>
<td>Field with boost for fulltext (for example <code>INDEX(dc:title.fulltext^3,dc:description.fulltext)</code>).</td>
</tr>
<tr>
<td><code>ANALYZER(name)</code></td>
<td>No</td>
<td>Search analyzer is fixed in the index mapping per field.</td>
</tr>
<tr>
<td><code>OPERATOR(...)</code></td>
<td>No</td>
<td>Not supported.</td>
</tr>
</tbody>
</table>

## Aggregates

Aggregates use MongoDB Atlas Search facet collectors. Counts are computed over the full base result set in a single `$search` operation.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Aggregate</th>
<th>Required mapping</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>terms</code></td>
<td><code>token</code> or <code>stringFacet</code></td>
<td><code>dc:source</code>, <code>dc:nature</code>, <code>dc:coverage</code> — string facet buckets</td>
</tr>
<tr>
<td><code>range</code></td>
<td><code>number</code> or <code>numberFacet</code></td>
<td><code>common:size</code> — numeric range buckets (for example 0–1KB, 1KB–1MB)</td>
</tr>
<tr>
<td><code>date_range</code></td>
<td><code>date</code> or <code>dateFacet</code></td>
<td><code>dc:modified</code> — date range buckets</td>
</tr>
<tr>
<td><code>histogram</code></td>
<td><code>number</code> or <code>numberFacet</code></td>
<td><code>content.length</code> — numeric histogram with fixed interval</td>
</tr>
<tr>
<td><code>date_histogram</code></td>
<td><code>date</code> or <code>dateFacet</code></td>
<td><code>dc:created</code> — date histogram (by year, month, and so on)</td>
</tr>
</tbody>
</table>

### Mapping example for a string facet

```
{
  "dc:source": [
    {
      "type": "token"
    },
    {
      "type": "stringFacet"
    }
  ]
}
```

### Aggregate limitations

- **No cross-aggregate filtering**: Selecting a bucket (for example `dc:source = foo`) filters results correctly, but aggregate counts do not narrow; all counts reflect the full base result set.
- **Unsupported**: `sum`, `avg`, `min`, `max`, `count`, `cardinality`, `missing`, `significant_terms`. When requested, search succeeds but unsupported aggregates keep empty buckets; `UNSUPPORTED` is reported in `getLimitations()`.
- **Terms order/exclude**: Atlas string facets support `numBuckets` only; `order` and `exclude` are applied client-side.
- **"other" bucket**: Atlas returns an "other" bucket for documents outside range boundaries. It is filtered out in the response.

## Other limitations

### Indexing

Documents are indexed asynchronously via change streams. The search client has no reliable way to wait for indexing to complete. A document that was just created or updated may not appear in the next search immediately.

When Nuxeo performs a full reindex, the Atlas index is dropped and recreated with the Nuxeo mapping. This can be used to apply a new mapping (see Custom field mapping example).

### MongoAtlasCoreSearchFeature (testing)

Because there is no way to know when indexing is done, the test feature waits a fixed delay and hopes it is enough.

## See also

### MongoDB Atlas Documentation

- [Atlas Search overview](https://www.mongodb.com/docs/atlas/atlas-search/)
- [Define field mappings](https://www.mongodb.com/docs/atlas/atlas-search/define-field-mappings/)
- [Create and manage search indexes](https://www.mongodb.com/docs/atlas/atlas-search/create-index/)
- [String type](https://www.mongodb.com/docs/atlas/atlas-search/field-types/string-type/)
- Aggregates — [Facet collectors](https://www.mongodb.com/docs/atlas/atlas-search/facet/)

### Nuxeo Documentation

- [Nuxeo Search Client MongoDB Atlas](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-search-client-mongoatlas_index) — Marketplace package overview.
- [MongoDB](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_mongodb_index) — database and repository configuration.
- [Search setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) — shared documentation (oriented toward OpenSearch/Elasticsearch); use the sections that apply to your stack.
- [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index) — query language reference.
