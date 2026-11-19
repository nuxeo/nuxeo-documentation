---
"ft:title": "OpenSearch 1.x / Elasticsearch 7-8 Audit Backend"
"ft:originId": "nuxeo_nxdoc_audit-backend-opensearch1_index"
---
<!-- source: nxdoc\audit-backend-opensearch1\index.html -->

The OpenSearch 1.x Audit Backend stores log entries in an OpenSearch 1.x or Elasticsearch 7.x – 8.x cluster. This package replaces the legacy Elasticsearch-based audit backend.

## Installation

Install the `nuxeo-audit-opensearch1` Marketplace Package.

It deploys the `opensearch1-audit` template, which sets `nuxeo.audit.backend.default.factory` to `org.nuxeo.audit.opensearch1.OpenSearchAuditBackendFactory` and contributes a default `audit/default` OpenSearch client and index.

!!! Caution
    Make sure you read the [Backing Up and Restoring the Audit Elasticsearch Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_backup-and-restore_index) section.


For more information about the global Elasticsearch / OpenSearch setup, see [OpenSearch 1.x Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index).

## Configuration

The audit backend reuses the OpenSearch 1.x infrastructure deployed by `nuxeo-opensearch1`. When the `nuxeo-opensearch1-embed` Marketplace Package is installed alongside, the audit backend reuses the embedded OpenSearch node deployed by that package (controlled internally by the `nuxeo.opensearch1.embed.enabled` flag). The embed package is intended for development only and is not supported in production.

### Backend

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.audit.backend.default.factory</code></td>
<td><code>…opensearch1.OpenSearchAuditBackendFactory</code></td>
<td>Factory class used by the default backend.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.enabled</code></td>
<td><code>true</code></td>
<td>Enables/disables the default OpenSearch 1.x backend.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.index.name</code></td>
<td><code>${audit.elasticsearch.indexName:=${elasticsearch.indexName:=nuxeo}-audit}</code></td>
<td>Index name. Replaces the legacy <code>audit.elasticsearch.indexName</code> property.</td>
</tr>
<tr>
<td><code>nuxeo.audit.opensearch1.latestLogId.afterDate</code></td>
<td><code>now-14d/d</code></td>
<td>Elastic date math used by <code>getLatestLogId</code> to bound the lookup window. Improves performance on large indices.</td>
</tr>
</tbody>
</table>

### Client

The audit ingestion uses a dedicated `audit/default` OpenSearch client. Each property falls back to its `nuxeo.opensearch1.*` equivalent and then to the legacy `elasticsearch.restClient.*` property.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.server</code></td>
<td></td>
<td>Comma-separated list of node URLs.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.connectionTimeout</code></td>
<td><code>30s</code></td>
<td>Connection timeout.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.socketTimeout</code></td>
<td><code>121000ms</code></td>
<td>Socket timeout.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.sslCertificateVerification</code></td>
<td><code>true</code></td>
<td>Whether to verify the SSL certificate.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.username</code></td>
<td></td>
<td>Basic auth username.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.password</code></td>
<td></td>
<td>Basic auth password.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.trustStore.path</code></td>
<td></td>
<td>Path to a truststore.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.trustStore.password</code></td>
<td></td>
<td>Truststore password.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.trustStore.type</code></td>
<td></td>
<td>Truststore type (for example, <code>JKS</code>).</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.keyStore.path</code></td>
<td></td>
<td>Path to a keystore.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.keyStore.password</code></td>
<td></td>
<td>Keystore password.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.client.keyStore.type</code></td>
<td></td>
<td>Keystore type.</td>
</tr>
</tbody>
</table>

### Index settings

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.settings.indexTranslogDurability</code></td>
<td><code>request</code></td>
<td>Index translog durability.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.settings.numberOfShards</code></td>
<td><code>5</code></td>
<td>Number of primary shards.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.settings.numberOfReplicas</code></td>
<td><code>1</code></td>
<td>Number of replicas.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.opensearch1.settings.ignoreMalformed</code></td>
<td><code>true</code></td>
<td>Ignore malformed values during indexing.</td>
</tr>
</tbody>
</table>

## Learn More

- [Audit](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index)
- [Audit Router](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index)
- [OpenSearch 1.x Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index)
