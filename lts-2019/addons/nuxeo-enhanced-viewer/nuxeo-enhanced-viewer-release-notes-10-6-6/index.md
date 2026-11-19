---
"ft:title": "NEV 10.6.6"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-6-6_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-6-6\index.html -->

## What's new in NEV 10.6.6

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.6.6</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.4.2.NX1.5</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>September 22nd 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

### Improvements

#### Introduce Pool Management for the HTTP Connections

In order to improve performances and support more simultaneous requests, we implemented a pool mechanism for the HTTP connections.

New properties have been added to configure connection pool in the rendition server side :

```
#By default the connection pool is disabled
arender.rest.connection.pool.use=false
#The following properties are taken into account if the connection pool is enabled
arender.rest.connection.pool.max.total=100
arender.rest.connection.pool.max.per.route=20
```

The environment variables would be:

```
ARENDERSRV_ARENDER_REST_CONNECTION_POOL_USE=false
ARENDERSRV_ARENDER_REST_CONNECTION_POOL_MAX_TOTAL=100
ARENDERSRV_ARENDER_REST_CONNECTION_POOL_MAX_PER_ROUTE=20
```

### Major Fixes

#### Opening Not Supported and Corrupted Files Should Stop Immediately

Previously, unsupported and corrupted files were included in the default workflow, meaning the application tried and retried to open the file until the timeout. This was occurring a poor user experience (failure after waiting until the timeout) and resources used for nothing.

We now detect those cases and go directly to an error message.
