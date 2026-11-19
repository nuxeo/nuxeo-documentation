---
"ft:title": "NEV 2021.1.1"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-enhanced-viewer-release-notes-2021-1-1_index"
---
<!-- source: nxdoc\2021\nuxeo-enhanced-viewer-release-notes-2021-1-1\index.html -->

## What's new in NEV 2021.1.1

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>2021.1.1</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.2.0.NX1.4</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>February 25th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

### Improvements

#### Download with FDF Annotations

The "Download with FDF annotations" action allows downloading a document as a PDF with annotations in the Forms Data Format (FDF). Then, you can for instance open the document in Adobe Reader and see the annotations as if you have created them into Adobe Reader.

See [NEV-323](https://jira.nuxeo.com/browse/NEV-323).

### Major Fixes

#### ARender Broker and Renderer stability improvement

ARender Broker and Renderer services were crashing and restart at the same time due to healthcheck probes instability.

See [NEV-381](https://jira.nuxeo.com/browse/NEV-381).

#### Slowness and Preview Failures With High Volume of Users

Deadlocks on the Document File Storage micro-service involved slowness and rendering failures.

See [NEV-399](https://jira.nuxeo.com/browse/NEV-399).

#### Share the OkHttp ConnectionPool to Avoid Thread Leak

We improved the OkHttp ConnectionPool management to avoid thread leak and slowness for the users.

See [NEV-401](https://jira.nuxeo.com/browse/NEV-401).

#### Upgrade Java From 12-ea+29 to at Least 12+33

We upgraded the Java version on ARender containers as the previous version has a bug for some Intel CPUs, see [https://bugs.openjdk.java.net/browse/JDK-8219151](https://bugs.openjdk.java.net/browse/JDK-8219151).

See [NEV-395](https://jira.nuxeo.com/browse/NEV-395).
