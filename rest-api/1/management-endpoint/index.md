---
"ft:title": "Management Endpoint"
"ft:originId": "nuxeo_rest-api_1_management-endpoint_index"
---
<!-- source: rest-api\1\management-endpoint\index.html -->

The Nuxeo Management REST API is a set of endpoints allowing the management of the Nuxeo Platform.

## Configuration

### Authentication

The Management REST API is accessible for any administrator user.

Furthermore, a "technical" user can be configured to access the Management REST API in `nuxeo.conf`:

```
nuxeo.management.api.user=transient/technical_user
```

The user does not need to exist in Nuxeo, and **must** start with `transient/` as we are relying on the transient user feature.

!!! Tip
    **Since 2025.16:** Every call made to the Management REST API fires a `managementApiAccess` event. By contributing an Audit [route](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index) and the appropriate [extended info](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index) mappings on this event, you can persist who called what, when and how to the [Audit](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index) service to enable full traceability of the Management REST API. See the [worked example](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit-router_index) on the Audit Router page.


Once you have created the user, configure a JWT secret in `nuxeo.conf`:

```
nuxeo.jwt.secret=abracadabra
```

Then, to use the Management REST API:

- Share the JWT secret (`abracadabra` here) between the Nuxeo Server and the client calling the Management REST API,
- Generate a JWT token with the user (`transient/technical_user` here) as claim subject,
- Call the API using the `Authorization: Bearer JWT_TOKEN` header.

### Deploy the Management REST API on a Separate HTTP Port

For security reasons, it is recommended to deploy the Management REST API on a different port from the regular Nuxeo application one.

For instance, to configure the HTTP port to `9090`, in `nuxeo.conf` add:

```
nuxeo.management.api.http.port=9090
```

## Endpoints

Here are the endpoints provided by the Management REST API.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Endpoint</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_audit-endpoint_index">Audit</a></td>
<td><strong>/audit</strong></td>
<td>Audit Router introspection and Blue/Green Audit migration.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_binaries-endpoint_index">Binaries</a></td>
<td><strong>/binaries</strong></td>
<td>Binaries management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_blobs-endpoint_index">Blobs</a></td>
<td><strong>/blobs</strong></td>
<td>Blobs management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_bulk-endpoint_index">Bulk</a></td>
<td><strong>/bulk</strong></td>
<td>Bulk actions management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_configuration-endpoint_index">Configuration</a></td>
<td><strong>/configuration</strong></td>
<td>Configuration information.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_connect-endpoint_index">Connect</a></td>
<td><strong>/connect</strong></td>
<td>Connect information.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_distribution-endpoint_index">Distribution</a></td>
<td><strong>/distribution</strong></td>
<td>Distribution information.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_elasticsearch-endpoint_index">Elasticsearch</a></td>
<td><strong>/elasticsearch</strong></td>
<td>Elasticsearch management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_fulltext-endpoint_index">Fulltext</a></td>
<td><strong>/fulltext</strong></td>
<td>Fulltext management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_migration-endpoint_index">Migration</a></td>
<td><strong>/migration</strong></td>
<td>Migrations management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_oauth2-endpoint_index">OAuth2</a></td>
<td><strong>/oauth2</strong></td>
<td>OAuth2 management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_page-providers-endpoint_index">PageProviders</a></td>
<td><strong>/page-providers</strong></td>
<td>Page Providers information.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_pictures-endpoint_index">Pictures</a></td>
<td><strong>/pictures</strong></td>
<td>Picture views recomputation.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_probes-endpoint_index">Probes</a></td>
<td><strong>/probes</strong></td>
<td>Probes information.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_scheduler-endpoint_index">Scheduler</a></td>
<td><strong>/scheduler</strong></td>
<td>Scheduler Management.</td>
</tr>
<tr>
<td>Search</td>
<td><strong>/search</strong></td>
<td>Nuxeo Search Management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_stream-endpoint_index">Streams</a></td>
<td><strong>/stream</strong></td>
<td>Nuxeo Stream Management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_thumbnails-endpoint_index">Thumbnails</a></td>
<td><strong>/thumbnails</strong></td>
<td>Thumbnails recomputation.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_versions-endpoint_index">Versions</a></td>
<td><strong>/versions</strong></td>
<td>Versions management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_workflows-endpoint_index">Workflows</a></td>
<td><strong>/workflows</strong></td>
<td>Workflows management.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_workmanager-endpoint_index">WorkManager</a></td>
<td><strong>/work-manager</strong></td>
<td>Works in failure reprocessing.</td>
</tr>
</tbody>
</table>
