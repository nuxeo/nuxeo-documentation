---
"ft:title": "Search Setup"
"ft:originId": "nuxeo_nxdoc_search-setup_index"
---
<!-- source: nxdoc\search-setup\index.html -->

This page provides several configuration use cases for [Elasticsearch](https://www.nuxeo.com/partners/technology/elasticsearch/) and [Opensearch](https://opensearch.org/docs/1.3/install-and-configure/install-opensearch/index/).

Pick the guide that matches your search stack (packages, optional embedded server, cluster install). Then use this page for shared Nuxeo configuration Configuring Nuxeo to Access the Search Cluster for reindex, mappings, multi-repository, and troubleshooting. Examples below use the `opensearch1` property namespace in `nuxeo.conf`. Replace that segment with `opensearch2` or `elasticsearch9` when you use another client. For `mongoatlas`, the search client reuses the MongoDB repository connection, so the search-cluster access section does not apply; refer to the [MongoDB Atlas Search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-mongoatlas_index) dedicated page instead.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Search stack</th>
<th><code>nuxeo.conf</code> namespace</th>
<th>Main package</th>
<th>Dedicated setup</th>
</tr>
</thead>
<tbody>
<tr>
<td>OpenSearch 1.x, Elasticsearch 7.x or 8.x</td>
<td><code>opensearch1</code></td>
<td><code>nuxeo-search-client-opensearch1</code></td>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index">Search setup for OpenSearch 1.x and Elasticsearch 7.x–8.x</a></td>
</tr>
<tr>
<td>OpenSearch 2.x</td>
<td><code>opensearch2</code></td>
<td><code>nuxeo-search-client-opensearch2</code></td>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch2_index">Search setup for OpenSearch 2.x</a></td>
</tr>
<tr>
<td>Elasticsearch 9.x</td>
<td><code>elasticsearch9</code></td>
<td><code>nuxeo-search-client-elasticsearch9</code></td>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-elasticsearch9_index">Search setup for Elasticsearch 9.x</a></td>
</tr>
<tr>
<td>MongoDB Atlas Search (repository on MongoDB Atlas)</td>
<td><code>mongoatlas</code></td>
<td><code>nuxeo-search-client-mongoatlas</code></td>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-mongoatlas_index">MongoDB Atlas Search</a></td>
</tr>
</tbody>
</table>

If you are changing the search technology of an existing instance, see [Migrating Search Technology](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-migration_index) for what has to be migrated and which procedure applies to each part.

Audit and optional embedded packages are listed on each guide where they apply. For a Marketplace-oriented overview, see [Nuxeo Search Client OpenSearch](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-search-client-opensearch_index), [Nuxeo Search Client Elasticsearch](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-search-client-elasticsearch_index), and [Nuxeo Search Client MongoDB Atlas](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-search-client-mongoatlas_index).

## Configuring Nuxeo to Access the Search Cluster

Nuxeo uses the Rest client protocol, you have to configure the access:

```
nuxeo.opensearch1.client.server=http://somenode:9200,https://anothernode:443
```

Where:

- `nuxeo.opensearch1.client.server` is a comma separated list of URLs.

This property supersedes `elasticsearch.addressList`.

### Basic Authentication

If you have chosen to configure Basic Authentication then you can setup Nuxeo using `nuxeo.conf` with the follow properties:

```
nuxeo.opensearch1.client.username=your_username
nuxeo.opensearch1.client.password=your_password
```

These properties supersede `elasticsearch.restClient.username` and `elasticsearch.restClient.password`.

### TLS/SSL Configuration

If you have chosen to configure [Elasticsearch TLS/SSL](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/security-basic-setup.html#security-basic-setup) or [OpenSearch TLS/SSL](https://opensearch.org/docs/1.3/security/configuration/tls/) then you can set up Nuxeo using `nuxeo.conf` with the following properties:

```
nuxeo.opensearch1.client.trustStore.path
nuxeo.opensearch1.client.trustStore.password
nuxeo.opensearch1.client.trustStore.type
nuxeo.opensearch1.client.keyStore.path
nuxeo.opensearch1.client.keyStore.password
nuxeo.opensearch1.client.keyStore.type
```

These properties supersede all `elasticsearch.restClient.*` properties.

!!! Caution
    If you are using TLS/SSL then the `nuxeo.opensearch1.client.server` will need to be updated to include `https`.


See the [Trust Store and Key Store Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_trust-store-and-key-store-configuration_index) page for more.

### Index Names

Nuxeo manages 3 Elasticsearch indexes:

- The repository index used to index document content, this index can be rebuild from scratch by extracting content from the repository.
- The audit logs index to store audit entries, this index is a primary storage and can not be rebuild.
- A sequence index used to serve unique value that can be used as primary keys, this index is also a primary storage.

To make the connection between the Nuxeo Platform instance and the Search cluster, check the following options in the `nuxeo.conf` file and edit if you need to change the default value:

```
nuxeo.search.client.default.opensearch1.index.name=nuxeo
nuxeo.search.client.default.opensearch1.settings.numberOfReplicas=0
nuxeo.audit.backend.default.opensearch1.index.name=nuxeo-audit
nuxeo.audit.backend.default.opensearch1.settings.numberOfReplicas=0
nuxeo.uidsequencer.default.opensearch1.index.name=nuxeo-uidgen
```

Where

- `nuxeo.search.client.default.opensearch1.index.name` is the name of the OpenSearch index for the default document repository.
- `nuxeo.search.client.default.opensearch1.settings.numberOfReplicas` is the number of replicas. By default [you have 1 shard and 1 replica](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/index-modules.html). If you have a single node in your cluster you should set the `indexNumberOfReplicas`to `0`. Visit the [Elasticsearch Scalability documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/scalability.html) for more information on shards and replicas.
- `nuxeo.audit.backend.default.opensearch1.index.name` is the name of the OpenSearch index for audit logs.
- `nuxeo.uidsequencer.default.opensearch1.index.name` is the name of the OpenSearch index for the uid sequencer, extensively used for audit logs.

You can find all the available options in the [nuxeo.defaults](https://github.com/nuxeo/nuxeo/blob/master/server/nuxeo-nxr-server/src/main/resources/templates/common-base/nuxeo.defaults).

These properties supersede: `elasticsearch.indexName`, `elasticsearch.indexNumberOfReplicas`, `audit.elasticsearch.indexName`, `seqgen.elasticsearch.indexName`.

!!! Caution
    Nuxeo LTS 2025 is no longer managing OpenSearch/Elasticsearch aliases like in LTS 2023. It still can accept an alias instead of an index for the repository. In this case, it must be managed externally. Nuxeo will fail to reindex a repository on an alias, but it’s possible to do blue/green reindex, blue being an alias, green must be a true index. The alias swap to the new index have to be managed externally.


### Translog Tuning

To reduce disk IO you should consider changing the default [translog](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/index-modules-translog.html) durability from `request` to `async`. This can be done from `nuxeo.conf`:

```
nuxeo.search.client.default.opensearch1.settings.indexTranslogDurability=async
nuxeo.audit.backend.default.opensearch1.settings.indexTranslogDurability=async
nuxeo.uidsequencer.default.opensearch1.settings.indexTranslogDurability=async
```

These properties supersede the `elasticsearch.index.translog.durability`.

If your indexes are already created you need some manual operation to change the translog:

```
curl -H "Content-Type: application/json" -XPUT "http://localhost:9200/nuxeo-uidgen/_settings" -d '{
  "index.translog.durability" : "async"
}'

curl -H "Content-Type: application/json" -XPUT "http://localhost:9200/nuxeo-audit/_settings" -d '{
  "index.translog.durability" : "async"
}'

curl -H "Content-Type: application/json" -XPUT "http://localhost:9200/nuxeo/_settings" -d '{
  "index.translog.durability" : "async"
}'
```

## Disabling OpenSearch/Elasticsearch

Simply don't install any `nuxeo-search-client-*` or `nuxeo-audit-*` package.

## Rebuilding the Repository Index

The repository re-indexing runs on a dedicated [Bulk Action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_bulk-action-framework_index) named `indexingBackground` with its own stream processor. As described in [Search Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_elasticsearch-indexing-logic_index), this isolates the full re-index from the ongoing indexing pipeline, so ongoing document changes keep being indexed in near real time during a re-index.

The throughput of a full re-index can be tuned independently from the ongoing indexing by adjusting two properties in `nuxeo.conf`:

- `nuxeo.search.stream.reindexing.defaultConcurrency` (default: `4`) — the number of threads used by the re-indexing stream processor on each Nuxeo node.
- `nuxeo.search.stream.reindexing.defaultPartitions` (default: `8`) — the number of stream partitions for the re-indexing action. Caps the maximum parallelism of a full re-index across the cluster.

Increase these values to speed up a full re-index on large repositories, at the cost of additional load on the search cluster and on the Nuxeo workers. See [Configuration Parameters Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuration-parameters-index-nuxeoconf_index) for the complete list of related properties.

If you need to reindex the whole repository, you have different possibilities:

### Re-index Repository with interruption of service

This is the easiest method for reconstructing indexes associated with a repository by dropping the existing index, creating a new index structure, and reindexing all repository content using a Bulk Command operation.

During this process, the user interface and search results will only display documents that have been indexed, resulting in incomplete search functionality until the operation completes. It is strongly recommended to schedule a maintenance window and interrupt user access during the reindexing process.

Use the management API to re-index the repository, the command id is returned:

```
curl -X POST -u Administrator:<PASSWORD> "<SERVER_URL>/nuxeo/api/v1/management/search/reindex"

{"commandId": "21aeaea1-0ef0-4a89-a92d-fa8f679361de"}
```

At any time, you can request the status of the re-indexing using the previous command id:

```
curl -X GET -u Administrator:<PASSWORD> "<SERVER_URL>/nuxeo/api/v1/management/bulk/21aeaea1-0ef0-4a89-a92d-fa8f679361de"
{
  "entity-type": "bulkStatus",
  "commandId": "21aeaea1-0ef0-4a89-a92d-fa8f679361de",
  "state": "RUNNING",
  "processed": 200,
  "error": false,
  "errorCount": 0,
  "total": 42932,
  "action": "index",
  "username": "Administrator",
  "submitted": "2020-11-16T15:26:50.346Z",
  "scrollStart": "2020-11-16T15:26:50.432Z",
  "scrollEnd": "2020-11-16T15:26:50.446Z",
  "processingStart": null,
  "processingEnd": null,
  "completed": null,
  "processingMillis": 0
}
```

### Re-index Repository Without Service Interruption

!!! Note
    **Available Since:** This feature is available since LTS 2025.11.


Since LTS 2025.11, it is possible to reindex the repository without downtime. This enables you to:

- Appy new settings/mappings
- Migrate to a different search cluster
- Migrate to different search implementations (e.g., OpenSearch to Elasticsearch)

#### Blue/Green Deployment Strategy

The approach follows the blue/green deployment pattern:

- **Blue index:** The current operational index serving all search requests
- **Green index:** The new target index being populated

The process involves creating a new index, populating it with repository content, testing the new index, and then swapping to it when ready.

During the repository indexing, both indexes —the blue and the green— are populated with ongoing indexing activity. Since the current blue index remains fully operational, no service interruption is required.

#### Procedure for OpenSearch1

Here is the complete procedure to reindex without interruption on an OpenSearch1 cluster:

**Step 1: Rolling restart with green index configuration**

Update `nuxeo.conf` to activate the `enhanced-green` index:

```
# Activate a green configuration for OpenSearch1
nuxeo.append.templates.green=opensearch1-green-search-client
# OpenSearch index to create, associated with the `enhanced-green` index
nuxeo.search.client.green.opensearch1.index.name=nuxeo-2025-11
# For reference, the OpenSearch index associated with the current blue `enhanced` index
nuxeo.search.client.default.opensearch1.index.name=nuxeo
```

Perform a rolling restart of your Nuxeo cluster.

**Step 2: Launch the reindexing**

Trigger a full reindex on the `enhanced-green` index using the management API:

```
curl -XPOST -u Administrator:Administrator \
    "http://localhost:8080/nuxeo/api/v1/management/search/reindex?index=enhanced-green"
```

The response returns a `commandId` that you can use to track progress.

**Step 3: Test the new index**

Verify the new index using the management search endpoint:

```
curl -XGET -u Administrator:Administrator \
  --data-urlencode "nxql=SELECT * FROM Document" \
  --data-urlencode "pageSize=10" \
  --data-urlencode "queryParams=SELECT * FROM Document" \
  "http://localhost:8080/nuxeo/api/v1/management/search/checkSearch"
```

You can also test a specific Page Provider by adding `index=enhanced-green` parameter, for instance:

```
curl -XGET -u Administrator:Administrator \
  "http://localhost:8080/nuxeo/api/v1/search/pp/nxql_search/execute?index=enhanced-green&queryParams=SELECT%20%2A%20FROM%20Document&currentPageIndex=0&offset=0"
```

**Step 4: Switch to the new index**

!!! Caution
    **Finish the migration before restarting:**

    Do not switch to the green index until the re-indexing launched in Step 2 has completed. Check the bulk command status and wait for its state to be `COMPLETED`:

        curl -XGET -u Administrator:Administrator \
          "http://localhost:8080/nuxeo/api/v1/management/bulk/<commandId>"

    If you swap the index and perform the rolling restart while the re-indexing is still running, a partially populated green index becomes the index serving all search requests, and documents that have not been indexed yet are missing from search results.


Update `nuxeo.conf` to swap to the new index:

```
# Deactivate the green configuration
# nuxeo.append.templates.green=opensearch1-green-search-client
# Use the new OpenSearch index for the default `enhanced` index
nuxeo.search.client.default.opensearch1.index.name=nuxeo-2025-11
```

Perform a rolling restart of your Nuxeo cluster to activate the changes.

!!! Tip
    **Important Notes:**

    - **Old index cleanup:** The old blue index is not automatically deleted. You can safely remove it after verifying the new green index is working correctly.
    - **Monitoring reindexing progress:** Use the bulk status API to monitor the reindexing progress: `GET /nuxeo/api/v1/management/bulk/<commandId>`
    - **Disk space:** Ensure you have sufficient disk space on your search cluster, as both indexes will exist simultaneously during the migration.
    - **Rollback:** If issues occur after switching to the new index, you can quickly rollback by reverting the configuration changes and performing another rolling restart.


#### Reindexing to a Different Search Cluster

Since the green configuration can be fully customized, it is possible to point to a different search cluster by overriding the `default` properties with `green` properties.

For example, to reindex to a new OpenSearch cluster:

```
nuxeo.search.client.green.opensearch1.index.name=nuxeo-2025-11
nuxeo.search.client.green.opensearch1.client.server=https://new-search-cluster:9200/
nuxeo.search.client.green.opensearch1.client.username=<username>
nuxeo.search.client.green.opensearch1.client.password=<password>
```

Then follow the same 4-step procedure described above.

#### Cross-Implementation Reindexing

You can perform reindexing without interruption across different search implementations:

!!! Caution
    **This covers the repository index only:** The procedures below migrate the repository index. The audit logs index is a primary storage that cannot be rebuilt from the repository, so it has to be migrated separately by [copying the audit backend](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_copy-audit-backend_index). See [Migrating Search Technology](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-migration_index) for the full picture.


##### OpenSearch1 to OpenSearch2 Migration

This migration reindexes from a blue index in OpenSearch1 to a green index in OpenSearch2.

**Step 1: Install OpenSearch2 package**

1. Install the `nuxeo-search-client-opensearch2` package
2. Remove the `nuxeo-search-client-opensearch1` package

**Note:** The OpenSearch2 search client is compatible with OpenSearch 1.x clusters.

**Step 2: Configure default blue and green indexes**

Update `nuxeo.conf` to configure both OpenSearch2 indexes:

```
# Copy your default OpenSearch1 configuration as OpenSearch2
nuxeo.search.client.default.opensearch2.index.name=nuxeo
nuxeo.search.client.default.opensearch2.client.server=https://search-cluster:9200/
nuxeo.search.client.default.opensearch2.client.username=<username>
nuxeo.search.client.default.opensearch2.client.password=<password>
# Activate the green index
nuxeo.append.templates.green=opensearch2-green-search-client
nuxeo.search.client.green.opensearch2.index.name=nuxeo-2025-11
```

**Step 3: Complete the migration**

Perform a rolling restart and proceed with Steps 2-4 of the reindexing procedure described above.

##### OpenSearch1 to Elasticsearch9 Migration

This migration reindexes from a blue index in OpenSearch1 to a green index in Elasticsearch9.

**Step 1: Install Elasticsearch9 package**

Install the `nuxeo-search-client-elasticsearch9` package in addition to the `nuxeo-search-client-opensearch1` package.

**Step 2: Configure the Elasticsearch9 green index**

Update `nuxeo.conf` to add an Elasticsearch9 green index:

```
nuxeo.append.templates.green=elasticsearch9-green-search-client
nuxeo.search.client.green.elasticsearch9.index.name=nuxeo-2025-11
nuxeo.search.client.green.elasticsearch9.client.server=https://elasticsearch-cluster:9200/
nuxeo.search.client.green.elasticsearch9.client.username=<username>
nuxeo.search.client.green.elasticsearch9.client.password=<password>
# Disable the default Elasticsearch9 "enhanced" index during migration
nuxeo.search.client.default.elasticsearch9.index.name=
```

**Step 3: Reindex and test**

Perform a rolling restart and proceed with Steps 2-3 of the reindexing procedure (launch reindexing and test).

**Step 4: Complete the migration**

After successful testing, remove the `nuxeo-search-client-opensearch1` package and update the configuration:

```
# Remove the green template
# nuxeo.append.templates.green=elasticsearch9-green-search-client
# Use the new index as default
nuxeo.search.client.default.elasticsearch9.index.name=nuxeo-2025-11
```

Perform a final rolling restart to complete the migration.

## Changing Mappings and Settings of Indexes

### Updating Repository Index Configuration

Nuxeo comes with a default mapping that sets the locale for full-text and declares some fields as being date or numeric.

!!! Note
    For fields that are not explicitly defined in the mapping, Elasticsearch will try to guess the type the first time it indexes the field. If the field is empty it will be treated as a String field. This is why most of the time you need to explicitly set the mapping for your custom fields that are of type date, numeric or full-text. Also fields that are used to sort and that could be empty need to be defined to prevent an unmapped field error.


The default mapping is located in the `${NUXEO_HOME}/templates/opensearch1-search-client/nxserver/config/opensearch1-search-client-config.xml.nxftl`.

**To override and tune the default mapping:**

Instead of overriding the extension point you can simply override the default mapping or settings JSON files:

1. [Create a custom template](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuration-templates_index) like `myapp` with a `nuxeo.defaults` file that contains:

         myapp.target=.

2. In this custom template create a file named `{NUXEO_HOME}/templates/myapp/nxserver/config/opensearch1-doc-mapping.json` to override the mapping. You can create a file named `{NUXEO_HOME}/templates/myapp/nxserver/config/opensearch1-doc-settings.json.nxftl` to override the settings.<br> **Important**: You must add your custom mapping/settings to the existing one. You cannot just set your custom mapping in the file as Nuxeo does not merge your mapping with the default one. So, you must *duplicate* the original file and modify the copy.
3. Update the `nuxeo.conf` to use your custom template.

         nuxeo.templates=default,opensearch1-search-client,myapp

4. Restart and re-index the entire repository (see previous section). A re-indexing is needed to apply the new settings and mapping.

For mapping customization examples, see the page [Configuring the Elasticsearch Mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index).

### Updating the Audit Logs Index Configuration

Here the index is a primary storage and you cannot rebuild it. So we need a tool that will extract the `_source` of documents from one index and submit it to a new index that have been setup with the new configuration.

This procedure applies when you keep the same search implementation and only need to apply a new mapping or new settings. To move the audit to a different implementation or a different cluster, copy the audit backend instead — see [Migrating Search Technology](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-migration_index).

!!! Caution
    **Finish the migration before restarting:** The audit index is a primary storage: unlike the repository index, it cannot be rebuilt from the repository. Once you stop the Nuxeo Platform to copy the entries, do not start it again — and do not delete the source index — until the `_reindex` request has completed and both indexes report the same document count. Audit entries that were not copied are lost permanently.


1. Update the mappings or settings configuration by overriding the `{NUXEO_HOME}/templates/opensearch1-audit/nxserver/config/opensearch1-audit-config.xml.nxftl`(follow the same procedure as the section above for the repository index)
2. Use a new name for the `nuxeo.audit.backend.default.opensearch1.index.name` (like `nuxeo-audit2`)
3. Start the Nuxeo Platform.<br> The new index is created with the new mapping.
4. Stop the Nuxeo Platform
5. Copy the audit logs entries in the new index using the `_reindex` endpoint. Here we copy `nuxeo-audit` to `nuxeo-audit2`.

         curl -X POST http://localhost:9200/_reindex -H 'Content-Type: application/json' -d '{
         "source": {
         "index": "nuxeo-audit"
         },
         "dest": {
         "index": "nuxeo-audit2"
         }
         }'

    On a large audit index, send the request asynchronously and poll the returned task instead of waiting on the call:

         curl -X POST "http://localhost:9200/_reindex?wait_for_completion=false" \
           -H 'Content-Type: application/json' -d '{
         "source": {
         "index": "nuxeo-audit"
         },
         "dest": {
         "index": "nuxeo-audit2"
         }
         }'

         # poll the task id returned by the request above
         curl "http://localhost:9200/_tasks/<taskId>?pretty"

6. Wait for the `_reindex` request to complete, then refresh the new index and check that both indexes hold the same number of entries.

         curl -X POST "http://localhost:9200/nuxeo-audit2/_refresh"

         curl "http://localhost:9200/nuxeo-audit/_count?pretty"
         curl "http://localhost:9200/nuxeo-audit2/_count?pretty"

    The destination index is not refreshed automatically when `_reindex` finishes, so counts taken straight after the copy can be stale and look mismatched even though every entry was copied.

7. Start the Nuxeo Platform.

## Configuration for Multi Repositories

You need to define an index for each repository. This is done by adding an `elasticSearchIndex` contribution.

1. Create a custom template as described in the above section "Changing the mapping of the index".
2. Add the following contribution:

         <extension target="org.nuxeo.ecm.core.search" point="searchIndex">
           <searchIndex name="enhanced-repo2" searchClient="opensearch" repository="repo2" default="true" />
         </extension>

         <extension target="org.nuxeo.ecm.core.search.client.opensearch1" point="searchClient">
           <searchClient name="opensearch">
             <searchIndex name="enhanced-repo2" technicalName="nuxeo-repo2" />
           </searchClient>
         </extension>

         <extension target="org.nuxeo.runtime.opensearch1.OpenSearchComponent" point="index">
           <index name="nuxeo-repo2">
             <client id="search/default" />
           </index>
         </extension>

    Where `repo2` is the name of the second repository and `nuxeo-repo2` the OpenSearch index name.


!!! Caution
    It is not possible to disable contribution to an `elasticSearchIndex` for a specific repository. Each repository requires a dedicated index. You can still use a custom `DefaultIndexingJsonWriter` to remove fields or schemas depending on the repository.


## Investigating and Reporting Problems

### Activate Traces

To understand why a document is not present in search results or not indexed, you can activate a debug trace to print OpenSearch/Elasticsearch requests and responses.

The first step, not mandatory, is to create a dedicated appender where all the traces will be printed. In `lib/log4j2.xml`, add this code

```
    <!-- Search logging -->
    <File name="SEARCH" fileName="${sys:nuxeo.log.dir}/search.log" append="false">
      <PatternLayout pattern="${fileLayout}" />
    </File>
```

Then add the logger which corresponds to the Search engine you configured in Nuxeo:

- Opensearch 1.x (with `nuxeo-search-client-opensearch1` package):

        <Logger name="org.nuxeo.runtime.opensearch1" level="trace">
        <AppenderRef ref="SEARCH" />
        </Logger>

- Opensearch 2.x (with `nuxeo-search-client-opensearch2` package):

        <Logger name="org.nuxeo.runtime.opensearch2" level="trace">
        <AppenderRef ref="SEARCH" />
        </Logger>

- Elasticsearch 9.x (with `nuxeo-search-client-elasticsearch9` package):

        <Logger name="org.nuxeo.runtime.elasticsearch9" level="trace">
        <AppenderRef ref="SEARCH" />
        </Logger>

    !!! Caution
        Do not include the `<AppenderRef ref="SEARCH" />` code if you've not defined the appender at the first step.



### Reporting Settings and Mapping

It is also important to report the current settings and mapping of an Elasticsearch index (here called `nuxeo`)

```
curl localhost:9200/nuxeo/_settings?pretty > /tmp/nuxeo-settings.json
curl localhost:9200/nuxeo/_mapping?pretty > /tmp/nuxeo-mapping.json
# misc info and stats on Elasticsearch
curl localhost:9200 > /tmp/es-info.txt
curl localhost:9200/_cluster/stats?pretty >> /tmp/es-info.txt
curl localhost:9200/_nodes/stats?pretty >> /tmp/es-info.txt
curl localhost:9200/_cat/health?v >> /tmp/es-info.txt
curl localhost:9200/_cat/nodes?v >> /tmp/es-info.txt
curl localhost:9200/_cat/indices?v >> /tmp/es-info.txt
```

### Testing an Analyzer

To test the full-text analyzer:

```
curl -s -X GET "localhost:9200/nuxeo/_analyze" -H 'Content-Type: application/json' -d' {
  "analyzer" : "fulltext",
  "text" : "This is a text for testing, file_name/1-foos-BAR.jpg"
}'
```

To test an analyzer derived from the mapping:

```
curl -s -X GET "localhost:9200/nuxeo/_analyze" -H 'Content-Type: application/json' -d' {
  "field" : "ecm:path.children",
  "text" : "workspaces/main folder/sub-folder"
}'
```

### Viewing Indexed Terms for Document Field

This can be done using tool like [Luke](https://github.com/DmitryKey/luke) to analyze at the Lucene index level. It is also possible to use aggregate on fields that are not text or text with `fielddata` option:

```
# view indexed tokens for dc:title.fulltext of document 3d50118c-7472-4e99-9cc9-321deb4fe053
curl -XGET 'localhost:9200/nuxeo/doc/_search?pretty' -H 'Content-Type: application/json' -d'{
 "query" : {"ids" : { "values" : ["3d50118c-7472-4e99-9cc9-321deb4fe053"] }},
 "aggs": {"my_aggs": {"terms": {"field": "dc:title", "order" : { "_count" : "desc" }, "size": 1000}}}}'
```

You may need to change the `size` parameter to get more or less indexed terms.

### Explain and Profile OpenSearch/Elasticsearch Queries

When trace level logs are active, Elasticsearch curl command will be present in the server log file. Getting more details on what is happening during the query execution, can either be done using [explain](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-explain.html) or [profile](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-profile.html#search-profile-api-example). Those two approaches will help to understand the mapping and the field scoring, it can also gives inputs about unmapped fields for example.

**Other Elasticsearch Documentation**

- [Configuring the Elasticsearch Mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuring-the-elasticsearch-mapping_index)
- [Search Indexing Logic](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_elasticsearch-indexing-logic_index)
- [How to Make a Page Provider or Content View Query Elasticsearch Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-make-a-page-provider-or-content-view-query-elasticsearch-index_index)

**Other Related Documentation**

- [Full-Text Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_full-text-queries_index)
- [Indexing and Query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_indexing-and-query_index)
- [Nuxeo Architecture Components - Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-architecture-components_index)
