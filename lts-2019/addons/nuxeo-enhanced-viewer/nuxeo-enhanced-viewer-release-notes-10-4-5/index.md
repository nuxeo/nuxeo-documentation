---
"ft:title": "NEV 10.4.5"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-4-5_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-4-5\index.html -->

## What's new in NEV 10.4.5

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.4.5</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.2.0.NX1.6</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>March 19th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

This new version is dedicated to bug fixing.

### Major Fixes

#### Slowness and Preview Failures With High Volume of Users

Deadlocks on the Document File Storage micro-service involved slowness and rendering failures.

See [NEV-399](https://jira.nuxeo.com/browse/NEV-399).

#### Share the OkHttp ConnectionPool to Avoid Thread Leak

We improved the OkHttp ConnectionPool management to avoid thread leak and slowness for the users.

See [NEV-401](https://jira.nuxeo.com/browse/NEV-401).

#### Upgrade Java From 12-ea+29 to at Least 12+33

We upgraded the Java version on ARender containers as the previous version has a bug for some Intel CPUs, see [https://bugs.openjdk.java.net/browse/JDK-8219151](https://bugs.openjdk.java.net/browse/JDK-8219151).

See [NEV-395](https://jira.nuxeo.com/browse/NEV-395).
