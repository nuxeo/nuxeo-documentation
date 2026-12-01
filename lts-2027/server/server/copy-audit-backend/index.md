---
"ft:title": "Copy an Audit Backend"
"ft:originId": "nuxeo_nxdoc_copy-audit-backend_index"
---
<!-- source: nxdoc\copy-audit-backend\index.html -->

!!! Caution
    **Available since 2025.19:** The audit scroller, the `copyAudit` bulk action and the related Management REST API endpoints are introduced in Nuxeo 2025.19.


Copying log entries between two Audit Backends is the cornerstone of a **Blue/Green Audit migration** — for instance when upgrading from OpenSearch 1.x to OpenSearch 2.x, or when moving the audit out of SQL backend. Nuxeo provides a generic scroller, a `copyAudit` Bulk Action and Management REST endpoints to trigger and verify the copy.

## Audit Scroll

The `audit` scroll is a [Bulk Action Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_bulk-action-framework_index) scroller backed by the Audit `QueryBuilder` API. It scrolls log entry identifiers from one [Audit Backend](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index) based on a valid NXQL query whose `FROM` clause states the source backend.

Constraints can be expressed on the `LogEntry` fields (`eventId`, `logDate`, `category`, …) like the Audit Page Provider already proposes; an `ORDER BY` clause is also supported. When no order is provided, the scroller orders by `id ASC` to keep the scroll deterministic.

Example NXQL — scroll the `default` backend, oldest first:

```
SELECT * FROM default ORDER BY logDate ASC
```

The scroll only supports one backend per request — the audit `FROM` clause expects exactly one backend name.

## copyAudit Bulk Action

The `copyAudit` bulk action consumes the `audit` scroll and writes every scrolled `LogEntry` to a target backend. It is exclusive between two backends — a second copy from the same source to the same target is rejected as long as a previous one is still running.

Default action configuration:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>nuxeo.bulk.action.copyAudit.defaultConcurrency</code></td>
<td><code>2</code></td>
</tr>
<tr>
<td><code>nuxeo.bulk.action.copyAudit.defaultPartitions</code></td>
<td><code>4</code></td>
</tr>
</tbody>
</table>

The action also tolerates failures: it retries up to 3 times with an exponential back-off (`500ms` → `10s`) before giving up.

## Management REST API

Three Management endpoints expose the copy / verification flow:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Endpoint</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>POST /management/audit/copy</code></td>
<td>Trigger a <code>copyAudit</code> bulk action between two backends.</td>
</tr>
<tr>
<td><code>GET  /management/audit/checkSearch</code></td>
<td>Run the same NXQL on several backends and compare results.</td>
</tr>
<tr>
<td><code>GET  /management/audit/introspection</code></td>
<td>Get a PlantUML view of the live audit routing.</td>
</tr>
</tbody>
</table>

## Typical Blue/Green Migration

1. Deploy a secondary Audit Backend — referred to as the green backend, the live one being the `default` backend — see the [Audit Router](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index) page.
2. Contribute a [route](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index) to start mirroring live ingestion to the `green` backend.
3. Trigger `POST /management/audit/copy?from=default&to=green` to copy the historical entries.
4. Monitor the bulk command status using the [Bulk Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-endpoint_index).
5. Validate using `GET /management/audit/checkSearch?backend=default&backend=green`.
6. Promote the `green` backend as the new default — this is a repackaging step that registers the `green` backend as the `default` backend and the previous default configuration can be removed.
7. (Optional) Delete the contents of the previous backend once you no longer need to keep its historical data.

!!! Tip
    **Going further — Purging Audit:** The same building blocks (audit scroll, routes, bulk actions) are reused by the **Audit Purge** mechanism to archive or drop a subset of the log entries — see [Purge an Audit Backend](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_purge-audit-backend_index).


## Learn More

- [Audit](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index)
- [Audit Router](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index)
- [Purge an Audit Backend](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_purge-audit-backend_index)
- [Audit Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_audit-endpoint_index)
- [Bulk Action Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_bulk-action-framework_index)
- [Migrating Search Technology](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-migration_index)
