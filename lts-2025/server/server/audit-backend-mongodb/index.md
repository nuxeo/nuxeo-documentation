---
"ft:title": "MongoDB Audit Backend"
"ft:originId": "nuxeo_nxdoc_audit-backend-mongodb_index"
---
<!-- source: nxdoc\audit-backend-mongodb\index.html -->

The MongoDB Audit Backend stores log entries in a MongoDB collection.

## Installation

Install the `nuxeo-audit-mongodb` Marketplace Package.

It deploys the `mongodb-audit` template, which sets `nuxeo.audit.backend.default.factory` to `org.nuxeo.audit.mongodb.MongoDBAuditBackendFactory` and contributes a default `audit/default` MongoDB connection.

By default the entries are stored in the `audit` collection, fed by the `audit` database (the connection inherits the `nuxeo.mongodb.*` properties).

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
<td><code>…MongoDBAuditBackendFactory</code></td>
<td>Factory class used by the default backend.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.enabled</code></td>
<td><code>true</code></td>
<td>Enables/disables the default MongoDB backend.</td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.collection.name</code></td>
<td><code>${nuxeo.mongodb.audit.collection.name:=audit}</code></td>
<td>Name of the MongoDB collection storing log entries.</td>
</tr>
</tbody>
</table>

### Connection

The MongoDB Audit Backend uses a dedicated `audit/default` MongoDB connection. By default each property falls back to the corresponding `nuxeo.mongodb.*` property already configured for the repository.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Falls back to</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.server</code></td>
<td><code>nuxeo.mongodb.server</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.dbname</code></td>
<td><code>nuxeo.mongodb.dbname</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.ssl</code></td>
<td><code>nuxeo.mongodb.ssl</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.truststore.path</code></td>
<td><code>nuxeo.mongodb.truststore.path</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.truststore.password</code></td>
<td><code>nuxeo.mongodb.truststore.password</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.truststore.type</code></td>
<td><code>nuxeo.mongodb.truststore.type</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.keystore.path</code></td>
<td><code>nuxeo.mongodb.keystore.path</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.keystore.password</code></td>
<td><code>nuxeo.mongodb.keystore.password</code></td>
</tr>
<tr>
<td><code>nuxeo.audit.backend.default.mongodb.keystore.type</code></td>
<td><code>nuxeo.mongodb.keystore.type</code></td>
</tr>
</tbody>
</table>

Set any of those properties in `nuxeo.conf` to point the audit to a separate MongoDB cluster than the repository.

## Learn More

- [Audit](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index)
- [Audit Router](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index)
- [MongoDB Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_mongodb_index)
