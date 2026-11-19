---
"ft:title": "NEV 10.6.5"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-6-5_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-6-5\index.html -->

## What's new in NEV 10.6.5

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.6.5</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.4.2.NX1.4</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>September 17th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

### Major Fixes

#### Synchronization of the Logs Into Elasticsearch Highly Degrades the Application Performances

The optional push of the logs into Elasticsearch was highly degrading the application performances.

We replaced the previous behavior by an asynchronous mechanism which remove this operation from the critical path.

#### Delete Authorized Client Based on a TTL

In order to better manage the user session expiration, we added a TTL to handle the authorized client deletion.

See [NEV-466](https://jira.nuxeo.com/browse/NEV-466)
