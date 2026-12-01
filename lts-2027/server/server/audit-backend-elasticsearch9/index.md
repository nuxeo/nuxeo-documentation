---
"ft:title": "Elasticsearch 9.x Audit Backend"
"ft:originId": "nuxeo_nxdoc_audit-backend-elasticsearch9_index"
---
<!-- source: nxdoc\audit-backend-elasticsearch9\index.html -->

The Elasticsearch 9.x Audit Backend stores log entries in an Elasticsearch 9.x cluster.

## Installation

Install the `nuxeo-audit-elasticsearch9` Marketplace Package.

It deploys the `elasticsearch9-audit` template, which sets `nuxeo.audit.backend.default.factory` to `org.nuxeo.audit.elasticsearch9.ElasticsearchAuditBackendFactory` and contributes a default `audit/default` Elasticsearch client and index named `nuxeo-audit`.

!!! Caution
    Make sure you read the [Backing Up and Restoring the Audit Elasticsearch Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_backup-and-restore_index) section.


## Configuration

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
<td><code>…elasticsearch9.ElasticsearchAuditBackendFactory</code></td>
<td>Factory class used by the default backend.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.enabled</code></td>
<td><code>true</code></td>
<td>Enables/disables the default Elasticsearch 9.x backend.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.index.name</code></td>
<td><code>nuxeo-audit</code></td>
<td>Index name.</td>
</tr>
<tr>
<td><code>nuxeo.audit.elasticsearch9.latestLogId.afterDate</code></td>
<td><code>now-14d/d</code></td>
<td>Elastic date math used by <code>getLatestLogId</code>.</td>
</tr>
</tbody>
</table>

### Client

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
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.server</code></td>
<td></td>
<td>Comma-separated list of node URLs.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.connectionTimeout</code></td>
<td><code>30s</code></td>
<td>Connection timeout.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.socketTimeout</code></td>
<td><code>121000ms</code></td>
<td>Socket timeout.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.sslCertificateVerification</code></td>
<td><code>true</code></td>
<td>Whether to verify the SSL certificate.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.username</code></td>
<td></td>
<td>Basic auth username.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.password</code></td>
<td></td>
<td>Basic auth password.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.trustStore.path</code></td>
<td></td>
<td>Path to a truststore.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.trustStore.password</code></td>
<td></td>
<td>Truststore password.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.trustStore.type</code></td>
<td></td>
<td>Truststore type (for example, <code>JKS</code>).</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.keyStore.path</code></td>
<td></td>
<td>Path to a keystore.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.keyStore.password</code></td>
<td></td>
<td>Keystore password.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.client.keyStore.type</code></td>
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
<td><code>nuxeo.audit.backend.default.elasticsearch9.settings.indexTranslogDurability</code></td>
<td><code>request</code></td>
<td>Index translog durability.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.settings.numberOfShards</code></td>
<td><code>5</code></td>
<td>Number of primary shards.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.settings.numberOfReplicas</code></td>
<td><code>1</code></td>
<td>Number of replicas.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.elasticsearch9.settings.ignoreMalformed</code></td>
<td><code>true</code></td>
<td>Ignore malformed values during indexing.</td>
</tr>
</tbody>
</table>

## Migrating From Another Backend

To move existing audit entries from another backend to this one — for instance when upgrading from OpenSearch 1.x — copy the audit backend instead of copying the index at cluster level. See [Copy an Audit Backend](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_copy-audit-backend_index) and [Migrating Search Technology](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-migration_index).

## Learn More

- [Audit](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index)
- [Audit Router](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index)
- [Elasticsearch 9.x Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-elasticsearch9_index)
